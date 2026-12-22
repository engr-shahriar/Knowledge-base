# Module 27: Remote Logging: rsyslog (TLS) ও Grafana Loki

[⬅ পূর্ববর্তী: Logging গভীরভাবে: logger.conf, Rotation, Retention](26-logging-in-depth.md) | [Course home](README.md) | [পরবর্তী: SIP Debugging গভীরভাবে ➡](28-sip-debugging-in-depth.md)

**Level:** Expert · **সময়:** ৪–৫ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 27.1 Log অন্য server-এ কেন

| কারণ | উদাহরণ |
|---|---|
| **প্রমাণ রক্ষা** | Hacker ঢুকলে প্রথমেই স্থানীয় log মোছে; দূরের কপি মুছতে পারে না |
| **Server মরলে** | Disk নষ্ট, তবু কেন মরল জানা যায় |
| **এক জায়গায় ৫টা PBX** | এক search-এ সব |
| **Retention** | PBX-এ ১৪ দিন, central-এ ১ বছর |

```
 pbx1 ┐
 pbx2 ┼── TLS 6514 ──► rsyslog central ──► /var/log/remote/<host>/...   (আর্কাইভ, প্রমাণ)
 pbx3 ┘
 pbx* ──── Alloy ─────► Loki ──► Grafana                                 (খোঁজা, graph, alert)
```

| পদ্ধতি | সুবিধা | কখন |
|---|---|---|
| **rsyslog** | সব Linux-এ আছে, হালকা, disk queue | সবার আগে এটা |
| **Loki + Alloy** ⭐ | Browser-এ খোঁজা, graph, alert | ২+ PBX বা team |

⚠️ পুরনো tutorial-এ **Promtail** পাবেন। ওটা ২০২৬-এর মার্চে শেষ (EOL)। নতুন কাজে **Grafana Alloy**।

---

## 27.2 ধাপ ১: Asterisk → local syslog

`logger.conf`:

```ini
[logfiles]
syslog.local0 => notice,warning,error,security
```

`local0` হলো **facility**: syslog-এর খামের গায়ে লেখা বিভাগ। `local0`–`local7` নিজের কাজের জন্য খালি রাখা। অন্য কোনো program `local0` নিচ্ছে কিনা দেখে নিন।

```bash
sudo asterisk -rx 'logger reload'
sudo journalctl -t asterisk -f            # পৌঁছাচ্ছে কিনা
```

💡 `verbose` syslog-এ পাঠাবেন না, খুব বেশি। Verbose দরকার হলে file থেকে পড়ান (27.5 বা Loki)।

---

## 27.3 ধাপ ২: Certificate (নিজের CA)

Log-এ নম্বর ও IP থাকে, তাই plain UDP 514 দিয়ে internet-এ পাঠানো যাবে না।

```bash
sudo apt install -y rsyslog-gnutls        # 🟠   🔴 dnf install rsyslog-gnutls
mkdir -p ~/logca && cd ~/logca
# CA
openssl req -x509 -newkey rsa:4096 -nodes -days 3650 -keyout ca.key -out ca.crt -subj "/CN=PBX Log CA"
# Server ও প্রতিটি PBX-এর জন্য
for h in log.example.com pbx1.example.com; do
  openssl req -newkey rsa:2048 -nodes -keyout "$h.key" -out "$h.csr" -subj "/CN=$h"
  openssl x509 -req -in "$h.csr" -CA ca.crt -CAkey ca.key -CAcreateserial -days 825 -out "$h.crt" \
          -extfile <(echo "subjectAltName=DNS:$h")
done
```

প্রতি machine-এ `/etc/rsyslog.d/tls/`-এ রাখুন: `ca.crt`, নিজের `.crt`, নিজের `.key` (`chmod 600`, মালিক 🟠 `syslog`, 🔴 `root`)। **`ca.key` কোথাও পাঠাবেন না।**

---

## 27.4 ধাপ ৩: Central server (rsyslog)

`/etc/rsyslog.d/10-remote.conf` (log.example.com):

```
global(
  defaultNetstreamDriver="gtls"
  defaultNetstreamDriverCAFile="/etc/rsyslog.d/tls/ca.crt"
  defaultNetstreamDriverCertFile="/etc/rsyslog.d/tls/log.example.com.crt"
  defaultNetstreamDriverKeyFile="/etc/rsyslog.d/tls/log.example.com.key"
)
module(load="imtcp"
       StreamDriver.Name="gtls" StreamDriver.Mode="1" StreamDriver.AuthMode="x509/name"
       PermittedPeer=["pbx1.example.com","pbx2.example.com"])

template(name="PerHost" type="string"
         string="/var/log/remote/%HOSTNAME%/%programname%-%$YEAR%-%$MONTH%-%$DAY%.log")

ruleset(name="remote") {
  action(type="omfile" dynaFile="PerHost" fileCreateMode="0640" dirCreateMode="0750")
}
input(type="imtcp" port="6514" ruleset="remote")
```

| অংশ | মানে |
|---|---|
| `Mode="1"` | শুধু TLS (0 = খোলা) |
| `AuthMode="x509/name"` | Certificate-এর নাম মিলতে হবে |
| `PermittedPeer` ⭐ | শুধু এই PBX-রা পাঠাতে পারবে |
| `dynaFile` | নাম template থেকে: প্রতি host, প্রতি দিন আলাদা file |
| `ruleset="remote"` | দূরের log নিজের `/var/log/syslog`-এ মেশে না |

```bash
sudo mkdir -p /var/log/remote && sudo chown syslog:adm /var/log/remote   # 🟠
sudo rsyslogd -N1                 # config যাচাই ⭐
sudo systemctl restart rsyslog
sudo ss -ltnp | grep 6514
```

🔴 SELinux: `sudo semanage port -a -t syslogd_port_t -p tcp 6514` (আগে থেকেই থাকলে "already defined" বলবে)। Firewall-এ শুধু PBX-দের IP-কে 6514 দিন।

---

## 27.5 ধাপ ৪: PBX থেকে পাঠানো, queue সহ ⭐

`/etc/rsyslog.d/30-asterisk-forward.conf` (pbx1):

```
global(
  defaultNetstreamDriver="gtls"
  defaultNetstreamDriverCAFile="/etc/rsyslog.d/tls/ca.crt"
  defaultNetstreamDriverCertFile="/etc/rsyslog.d/tls/pbx1.example.com.crt"
  defaultNetstreamDriverKeyFile="/etc/rsyslog.d/tls/pbx1.example.com.key"
)

if $syslogfacility-text == "local0" then {
  action(type="omfwd" target="log.example.com" port="6514" protocol="tcp"
         StreamDriver="gtls" StreamDriverMode="1"
         StreamDriverAuthMode="x509/name" StreamDriverPermittedPeers="log.example.com"
         queue.type="LinkedList" queue.filename="ast_fwd" queue.maxDiskSpace="1g"
         queue.saveOnShutdown="on"
         action.resumeRetryCount="-1" action.resumeInterval="10")
  stop
}
```

| অংশ | কাজ |
|---|---|
| `queue.type="LinkedList"` + `queue.filename` ⭐ | Memory-র সারি, ভরে গেলে disk-এ |
| `queue.maxDiskSpace` | সর্বোচ্চ ১ GB জমা |
| `queue.saveOnShutdown` | rsyslog বন্ধ হলেও জমা থাকে |
| `action.resumeRetryCount="-1"` ⭐ | Server মরলে **অনন্তকাল** চেষ্টা; না দিলে log ফেলে দেয় |
| `stop` | স্থানীয় `/var/log/syslog`-এ আবার লিখো না |

> Lab-এ central server বন্ধ করে ৩টা log পাঠানো হয়েছিল। Server চালু হওয়ার পর ৩টাই নিজে থেকে পৌঁছেছে। এটাই queue-র কাজ।

### File (full.log) পাঠাতে: `imfile`

```
module(load="imfile")
input(type="imfile" File="/var/log/asterisk/full.log" Tag="asterisk-full"
      Severity="info" Facility="local0" reopenOnTruncate="on")
```

### পরীক্ষা

```bash
sudo rsyslogd -N1 && sudo systemctl restart rsyslog
logger -p local0.notice -t asterisk "remote test $(date +%T)"     # -p = facility.severity, -t = tag
# Central-এ:
sudo tail /var/log/remote/pbx1/asterisk-$(date +%F).log
```

### Central-এ retention

`/etc/logrotate.d/`-এ নয়, কারণ নামে তারিখ আছেই। systemd timer বা cron-এ:

```bash
find /var/log/remote -name '*.log' -mtime +1 -exec gzip -q {} \;     # ১ দিনের পুরনো → compress
find /var/log/remote -name '*.log.gz' -mtime +365 -delete            # ১ বছরের পুরনো → মুছো
```

---

## 27.6 Loki: log-এর Google

**Loki** log জমায় কিন্তু শুধু **label** index করে (host, level)। তাই Elasticsearch-এর চেয়ে অনেক সস্তা। **Alloy** হলো পিয়ন: file পড়ে, label লাগায়, Loki-তে পাঠায়। **Grafana** হলো জানালা।

### Loki server: `/etc/loki/config.yml`

```yaml
auth_enabled: false
server:
  http_listen_port: 3100
common:
  path_prefix: /var/lib/loki
  replication_factor: 1
  ring:
    instance_addr: 127.0.0.1
    kvstore: { store: inmemory }
  storage:
    filesystem:
      chunks_directory: /var/lib/loki/chunks
      rules_directory: /var/lib/loki/rules
schema_config:
  configs:
    - from: 2025-01-01
      store: tsdb
      object_store: filesystem
      schema: v13
      index: { prefix: index_, period: 24h }
limits_config:
  retention_period: 720h                       # সাধারণ log ৩০ দিন
  retention_stream:
    - selector: '{job="asterisk-security"}'    # security log ১ বছর ⭐
      priority: 1
      period: 8760h
compactor:
  working_directory: /var/lib/loki/compactor
  retention_enabled: true                      # ⭐ এটা না দিলে কিছুই মোছে না
  delete_request_store: filesystem
```

```bash
# Grafana-র apt repo যোগ করার পর (grafana.com/docs/loki/latest/setup/install)
sudo apt install -y loki alloy grafana
loki -config.file=/etc/loki/config.yml -verify-config
sudo systemctl enable --now loki grafana-server
curl -s localhost:3100/ready                    # "ready" (প্রথম ~১৫ সেকেন্ড "not ready" স্বাভাবিক)
```

⚠️ `auth_enabled: false` মানে যে কেউ port 3100-এ পড়তে-লিখতে পারে। Firewall-এ শুধু PBX ও Grafana, অথবা সামনে TLS + password-সহ nginx।

### PBX-এ Alloy: `/etc/alloy/config.alloy`

```
local.file_match "asterisk" {
	path_targets = [
		{__path__ = "/var/log/asterisk/full.log", job = "asterisk", host = "pbx1"},
		{__path__ = "/var/log/asterisk/security.log", job = "asterisk-security", host = "pbx1"},
	]
}

loki.source.file "asterisk" {
	targets    = local.file_match.asterisk.targets
	forward_to = [loki.process.asterisk.receiver]
}

loki.process "asterisk" {
	// নতুন লাইন শুরু হয় [2026-... দিয়ে; বাকিগুলো আগের message-এর অংশ (যেমন SIP message)
	stage.multiline {
		firstline = "^\\[\\d{4}-\\d{2}-\\d{2}"
	}

	stage.regex {
		expression = "^\\[(?P<ts>[^\\]]+)\\] (?P<level>[A-Z]+)\\[\\d+\\](\\[(?P<callid>C-[0-9a-f]+)\\])?"
	}

	stage.timestamp {
		source   = "ts"
		format   = "2006-01-02 15:04:05.000"
		location = "Asia/Dhaka"
	}

	stage.labels {
		values = {level = ""}
	}

	stage.structured_metadata {
		values = {callid = ""}
	}
	forward_to = [loki.write.central.receiver]
}

loki.write "central" {
	endpoint {
		url = "http://log.example.com:3100/loki/api/v1/push"
	}
}
```

| অংশ | কেন |
|---|---|
| `stage.multiline` ⭐ | ৩০ লাইনের SIP message যেন ৩০টা আলাদা log না হয় |
| `format = "2006-01-02 ..."` | Go ভাষার অদ্ভুত নিয়ম: নমুনা তারিখটাই format |
| `location` | Log-এর timezone; ভুল হলে log ৬ ঘণ্টা আগে-পরে দেখায় |
| `stage.labels` → `level` | মাত্র ৫–৬টা মান, তাই label ঠিক আছে |
| `structured_metadata` → `callid` ⭐ | প্রতি call-এ নতুন মান। Label বানালে Loki ভেঙে পড়ে ("high cardinality") |

```bash
sudo usermod -aG asterisk alloy              # log পড়ার permission
alloy fmt /etc/alloy/config.alloy            # syntax যাচাই
sudo systemctl enable --now alloy
sudo journalctl -u alloy -f
```

### LogQL: Grafana → Explore-এ খোঁজা

```logql
{job="asterisk", host="pbx1", level="WARNING"}
```
pbx1-এর সব WARNING।

```logql
{job="asterisk"} | callid="C-0000000c"
```
একটা call-এর পুরো গল্প। ⭐

```logql
{job="asterisk"} |= "01711223344" != "OPTIONS"
```
`|=` আছে, `!=` নেই, `|~` regex।

```logql
sum by (level) (count_over_time({job="asterisk"}[5m]))
```
প্রতি ৫ মিনিটে কোন level কত: graph।

```logql
topk(10, sum by (ip) (count_over_time(
  {job="asterisk-security"} |~ "InvalidPassword|InvalidAccountID|ChallengeResponseFailed"
  | regexp "RemoteAddress=\"IPV4/\\w+/(?P<ip>[0-9.]+)" [1h])))
```
গত এক ঘণ্টার শীর্ষ ১০ আক্রমণকারী IP।

**Alert:** Grafana → Alerting → New rule → শেষ query-র মান > 50 হলে Telegram/Email।

---

## 27.7 Troubleshooting

| লক্ষণ | পরীক্ষা | কারণ |
|---|---|---|
| Central-এ কিছু নেই | `logger -p local0...` দিয়ে test; `ss -tnp \| grep 6514` | Firewall, port |
| `peer name not authorized` | Certificate-এর SAN | `PermittedPeer`-এর নাম মেলে না |
| `certificate ... expired` | `openssl x509 -enddate -noout -in x.crt` | নতুন certificate |
| `/var/log/remote/localhost/` | PBX-এর `hostname` | `hostnamectl set-hostname pbx1` |
| Loki-তে "entry too far behind" / "timestamp too old" | Timezone | `location` ঠিক করুন, chrony |
| Loki-তে retention হয় না | `compactor.retention_enabled` | `true` + `delete_request_store` |
| Alloy "permission denied" | `sudo -u alloy head -1 /var/log/asterisk/full.log` | Group / `create 640` |
| Rotate-এর পর Alloy থামে | `logrotate`-এ `copytruncate`? | rename + `logger reload` ব্যবহার করুন |

```bash
openssl s_client -connect log.example.com:6514 -CAfile ca.crt \
        -cert pbx1.example.com.crt -key pbx1.example.com.key </dev/null | grep -E 'Verify|subject'
```

---

## ✅ Checkpoint

- [ ] NOTICE+ ও SECURITY log অন্য server-এ যায়, TLS দিয়ে
- [ ] Central বন্ধ থাকলেও log হারায় না (disk queue পরীক্ষিত)
- [ ] Central-এ retention চালু
- [ ] `callid` দিয়ে এক call-এর log বের করতে পারি

## 🧪 Practice

1. Central rsyslog বন্ধ করে `logger -p local0.notice -t asterisk x1` ৫ বার দিন, চালু করে দেখুন ৫টাই এলো কিনা।
2. ভুল নামের certificate দিয়ে সংযোগ করে error message চিনুন।
3. Grafana-য় "প্রতি ৫ মিনিটে WARNING" graph বানিয়ে ২০-এর বেশি হলে alert দিন।

---

[⬅ পূর্ববর্তী: Logging গভীরভাবে: logger.conf, Rotation, Retention](26-logging-in-depth.md) | [Course home](README.md) | [পরবর্তী: SIP Debugging গভীরভাবে ➡](28-sip-debugging-in-depth.md)
