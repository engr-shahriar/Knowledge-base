# Module 33: Tool: Prometheus + Grafana Monitoring

[⬅ পূর্ববর্তী: Homer 11 ও HEP (SIP-এর CCTV recording)](32-homer-and-hep.md) | [Course home](README.md) | [পরবর্তী: FreePBX (Asterisk-এর Web GUI) ➡](34-freepbx.md)

**Level:** Expert · **সময়:** ৩–৪ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 33.1 গ্রাহক জানানোর আগে জানা

| Tool | কাজ | উপমা |
|---|---|---|
| **Prometheus** | প্রতি ১৫ সেকেন্ডে সংখ্যা তুলে জমায় | Nurse, প্রতি ঘণ্টায় জ্বর মাপে |
| **Grafana** | Graph | রোগীর chart |
| **Alertmanager** | বিপদে খবর দেয় | জরুরি ঘণ্টা |

```
Asterisk /metrics :8088 ◄── scrape ── Prometheus ──► Grafana
node_exporter :9100    ◄──────────────    │
                                          └─► Alertmanager ──► Telegram / Email
```

---

## 33.2 Asterisk-এ metrics চালু ⭐

`http.conf`-এ HTTP চালু থাকতে হবে। `prometheus.conf`:

```ini
[general]
enabled = yes
uri = metrics
auth_username = prom
auth_password = LongRandomPass
```

```bash
sudo asterisk -rx 'module reload res_prometheus.so'
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8088/metrics        # 401 = password চাইছে ✅
curl -s -u prom:LongRandomPass http://127.0.0.1:8088/metrics | grep -v '^#'
```

```
asterisk_channels_count{eid="02:fc:00:00:00:01"} 2
asterisk_calls_sum{eid="02:fc:00:00:00:01"} 4
asterisk_endpoints_state{...,id="PJSIP/2001",resource="2001",tech="PJSIP"} 2
asterisk_core_uptime_seconds{...} 154
```

| Metric | মানে |
|---|---|
| `asterisk_channels_count` | এখন কত channel |
| `asterisk_calls_count` | এখন কত call |
| `asterisk_calls_sum` | চালু হওয়ার পর মোট call (বাড়তেই থাকে) |
| `asterisk_endpoints_state` ⭐ | 0 = unknown, 1 = offline, **2 = online** |
| `asterisk_endpoints_channels_count` | প্রতি endpoint-এ কত channel |
| `asterisk_channels_duration_seconds` | প্রতি channel কতক্ষণ |
| `asterisk_bridges_count` | কত bridge |
| `asterisk_pjsip_outbound_registration_status` ⭐ | Trunk registration |
| `asterisk_core_uptime_seconds`, `asterisk_core_last_reload_seconds` | কতক্ষণ চালু, শেষ reload |

⚠️ হাজার endpoint/channel হলে label অনেক বাড়ে। `channels_detail_metrics_enabled = no`, `bridges_detail_metrics_enabled = no` দিন (নতুন version-এ আছে; না থাকলে config help দেখুন)।

⚠️ 8088-কে `127.0.0.1`-এ রেখেছেন? Prometheus অন্য server-এ থাকলে VPN IP-তে bind করুন, বা nginx দিয়ে HTTPS। কখনো খোলা internet-এ নয়: metrics-এ সব extension-এর নাম আছে।

---

## 33.3 Prometheus

`/etc/prometheus/prometheus.yml`:

```yaml
global:
  scrape_interval: 15s
rule_files:
  - asterisk.rules.yml
scrape_configs:
  - job_name: asterisk
    metrics_path: /metrics
    basic_auth:
      username: prom
      password_file: /etc/prometheus/asterisk.pass    # password file-এ, config-এ নয়
    static_configs:
      - targets: ["10.8.0.10:8088"]
        labels: { pbx: pbx1 }
  - job_name: node                     # CPU, RAM, disk
    static_configs:
      - targets: ["10.8.0.10:9100"]
        labels: { pbx: pbx1 }
alerting:
  alertmanagers:
    - static_configs: [{ targets: ["127.0.0.1:9093"] }]
```

### Alert rule ⭐: `/etc/prometheus/asterisk.rules.yml`

```yaml
groups:
  - name: asterisk
    rules:
      - alert: AsteriskDown
        expr: up{job="asterisk"} == 0
        for: 1m
        labels: { severity: critical }
        annotations: { summary: "{{ $labels.pbx }}: Asterisk-এর metrics আসছে না" }

      - alert: TrunkOffline
        expr: asterisk_endpoints_state{resource=~"itsp-.*"} != 2
        for: 2m
        labels: { severity: critical }
        annotations: { summary: "{{ $labels.resource }} trunk offline" }

      - alert: TooManyChannels               # toll fraud বা ধারণক্ষমতা
        expr: asterisk_channels_count > 200
        for: 5m
        labels: { severity: warning }

      - alert: AsteriskRestarted
        expr: asterisk_core_uptime_seconds < 300
        labels: { severity: warning }

      - alert: NoCallsInBusinessHours        # ⭐ "সব সবুজ, কিন্তু call আসছে না"
        expr: rate(asterisk_calls_sum[30m]) == 0 and on() (hour() >= 3 and hour() < 12)
        for: 10m
        labels: { severity: warning }

      - alert: DiskFilling
        expr: node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"} < 0.15
        for: 10m
        labels: { severity: warning }
```

| অংশ | মানে |
|---|---|
| `expr` | কখন সত্যি |
| `for: 2m` ⭐ | টানা ২ মিনিট সত্যি থাকলে তবেই; এক ঝলকের জন্য রাতে ঘুম ভাঙে না |
| `rate(x[30m])` | গত ৩০ মিনিটে সেকেন্ডে গড় বৃদ্ধি |
| `=~ "itsp-.*"` | Regex মিল |
| `hour()` | **UTC** ঘণ্টা: ৩–১২ UTC = ঢাকার ৯টা–১৮টা |

Trunk endpoint-এ `qualify_frequency` না দিলে state ঠিক বোঝা যায় না; AOR-এ দিন।

```bash
promtool check config /etc/prometheus/prometheus.yml      # rule-ও যাচাই করে ⭐
sudo systemctl reload prometheus
```

---

## 33.4 PromQL: Grafana-র graph

| Panel | Query |
|---|---|
| চলমান call | `asterisk_calls_count` |
| প্রতি মিনিটে নতুন call | `rate(asterisk_calls_sum[5m]) * 60` |
| Offline ফোনের সংখ্যা | `count(asterisk_endpoints_state == 1)` |
| কোন কোন ফোন offline | `asterisk_endpoints_state == 1` (Table) |
| Trunk-এ চলমান call | `asterisk_endpoints_channels_count{resource=~"itsp-.*"}` |
| ৭ দিনের সর্বোচ্চ | `max_over_time(asterisk_calls_count[7d])` |
| CPU % | `100 - avg by(pbx)(rate(node_cpu_seconds_total{mode="idle"}[5m]))*100` |
| UDP ফেলে দেওয়া | `rate(node_netstat_Udp_RcvbufErrors[5m])` |

Grafana → Connections → Prometheus → `http://localhost:9090` → Dashboard → New panel। ⚠️ Homer-এর default 9090 port-এর সঙ্গে ধাক্কা লাগতে পারে, একই server-এ হলে বদলান।

---

## 33.5 যা built-in metrics-এ নেই: নিজের metric

Queue-তে কতজন, আজ কত call ব্যর্থ, এসব নেই। `node_exporter`-এর **textfile collector**:

```bash
#!/usr/bin/env bash
# /usr/local/bin/ast-metrics.sh, systemd timer-এ প্রতি মিনিটে
set -euo pipefail
OUT=/var/lib/node_exporter/textfile/asterisk_extra.prom
A() { timeout 5 asterisk -rx "$1"; }
{
  A 'queue show' | awk '/has [0-9]+ calls/ {printf "asterisk_queue_waiting{queue=\"%s\"} %d\n", $1, $3}'
  printf 'asterisk_registrations_bad %d\n' \
    "$(A 'pjsip show registrations' | grep -cE 'Rejected|Unregistered' || true)"
} > "$OUT.tmp"
mv "$OUT.tmp" "$OUT"            # একবারে বদলাও, আধা-লেখা file যেন কেউ না পড়ে
```

node_exporter চালান `--collector.textfile.directory=/var/lib/node_exporter/textfile` দিয়ে।

CDR থেকে ASR (answer-এর হার) ও ACD (গড় সময়) Grafana সরাসরি MariaDB datasource দিয়ে আঁকতে পারে:

```sql
SELECT $__timeGroupAlias(start,'1h'),
       100*SUM(disposition='ANSWERED')/COUNT(*) AS asr_percent,
       AVG(NULLIF(billsec,0)) AS acd_seconds
FROM cdr WHERE $__timeFilter(start) AND dstchannel LIKE 'PJSIP/itsp-a%'
GROUP BY 1 ORDER BY 1;
```

**ASR হঠাৎ ৬০% থেকে ২০%** = trunk বা route-এ সমস্যা, কোনো error ছাড়াই ধরা পড়ে। ⭐

---

## 33.6 আসল call দিয়ে পরীক্ষা (synthetic)

সব metric সবুজ হলেও call নাও যেতে পারে। প্রতি ৫ মিনিটে [SIPp](31-sipp-load-testing.md)-র একটা call দিয়ে exit code দেখুন, ব্যর্থ হলে alert। এটাই সবচেয়ে সৎ পরীক্ষা।

---

## 33.7 Troubleshooting

| লক্ষণ | কারণ |
|---|---|
| `/metrics` 404 | `enabled=no` বা module নেই: `module show like prometheus` |
| Module load হয় না | `auth_username` আছে, `auth_password` নেই |
| Target DOWN, "connection refused" | `http.conf` `bindaddr=127.0.0.1` |
| Endpoint state সবসময় 1 | Registered নয় বা `qualify_frequency=0` |
| Alert আসে না | Prometheus → Alerts: Pending/Firing? Alertmanager log |

---

## ✅ Checkpoint

- [ ] `/metrics` password-সহ, internet থেকে বন্ধ
- [ ] Trunk offline, Asterisk down, disk-এর alert
- [ ] Alert সত্যিই আসে কিনা **পরীক্ষা করেছি**
- [ ] ASR graph

## 🧪 Practice

1. Trunk-এর IP firewall-এ বন্ধ করে দেখুন কত মিনিটে alert আসে।
2. "Offline ফোন" table panel বানান।
3. `ast-metrics.sh`-এ চলমান recording file-এর সংখ্যা যোগ করুন।

---

[⬅ পূর্ববর্তী: Homer 11 ও HEP (SIP-এর CCTV recording)](32-homer-and-hep.md) | [Course home](README.md) | [পরবর্তী: FreePBX (Asterisk-এর Web GUI) ➡](34-freepbx.md)
