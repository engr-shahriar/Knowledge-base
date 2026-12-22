# Module 32: Tool: Homer 11 ও HEP (SIP-এর CCTV recording) ⭐

[⬅ পূর্ববর্তী: SIPp দিয়ে Test ও Load Testing](31-sipp-load-testing.md) | [Course home](README.md) | [পরবর্তী: Prometheus + Grafana Monitoring ➡](33-prometheus-grafana-monitoring.md)

**Level:** Expert · **সময়:** ৩–৪ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 32.1 Homer কেন

sngrep শুধু **এখন** যা ঘটছে তা দেখায়। গ্রাহক বলে "গতকাল বিকেল ৩টায় call কেটেছিল"। **Homer** সব SIP message জমিয়ে রাখে; নম্বর দিয়ে খুঁজলেই গতকালের call-এর flow চোখের সামনে।

```
 Asterisk ── HEP (UDP 9060) ──► Homer ──► Parquet file + DuckDB ──► Web UI :8080
 Kamailio ── HEP ────────────►
 heplify (packet ধরে) ─ HEP ─►
```

**HEP (Homer Encapsulation Protocol)** = SIP message-এর উপর একটা খাম, যাতে লেখা: কোন IP থেকে, কোন IP-তে, কখন, কোন server ধরেছে।

| পুরনো Homer 7 | **Homer 11** |
|---|---|
| ৩টা program + PostgreSQL | **একটাই binary**, database আলাদা লাগে না |
| | Data Parquet file-এ, S3-তেও রাখা যায় |

💡 Internet-এর বেশিরভাগ লেখা এখনও Homer 5/7 (heplify-server, homer-app) নিয়ে। নতুন install-এ ১১ নিন।

---

## 32.2 Install

GitHub Releases (`github.com/sipcapture/homer/releases`) থেকে:

```bash
VERSION=11.0.393          # releases page দেখে সর্বশেষটা দিন
curl -fsSLO "https://github.com/sipcapture/homer/releases/download/${VERSION}/homer-core_${VERSION}_amd64.deb"
sudo apt install "./homer-core_${VERSION}_amd64.deb"          # 🟠
# 🔴  homer-core_${VERSION}_amd64.rpm নামিয়ে: sudo dnf install ./homer-core_*.rpm
```

| `curl` option | কাজ |
|---|---|
| `-f` | HTTP error হলে ব্যর্থ হও |
| `-sS` | Progress চুপ, error দেখাও |
| `-L` | Redirect অনুসরণ |
| `-O` | মূল নামে save |

### Config: wizard

```bash
B=/usr/local/homer-core/bin/homer
sudo mkdir -p /usr/local/homer-core/etc /data/homer
sudo $B wizard --profile all-in-one --output /usr/local/homer-core/etc/homer.json
sudo chown -R homer: /data/homer
sudo systemctl enable --now homer-core
sudo journalctl -u homer-core | grep bootstrap_password      # ⭐ প্রথম admin password
```

> Lab-এ দেখা: প্রথমবার চালু হলে Homer নিজেই একবার-ব্যবহারের admin password বানিয়ে **log-এ** লেখে (`generated one-time bootstrap admin password`)। পুরনো guide-এর `admin / sipcapture` কাজ করে না।

খুলুন `http://homer-ip:8080`, user `admin`, ঢুকেই password বদলান।

### যে setting গুলো দেখবেন (`homer.json`)

| চাবি | মানে |
|---|---|
| `ingest.udp.port` = 9060 | HEP এখানে আসে |
| `ingest.tcp` | দূরের server হলে TCP/TLS |
| `storage.ducklake.data_path` | Data কোথায় |
| `storage.ducklake.compaction.retention_days` ⭐ | কতদিন রাখবে (wizard ৩০ দেয়) |
| `coordinator.http_server.port` = 8080 | Web ও API |

```bash
/usr/local/homer-core/bin/homer config show --config-path /usr/local/homer-core/etc/homer.json   # গোপন অংশ ঢাকা থাকে
```

⚠️ Wizard-এর config-এ 8080, 9080, 9090, 50051 সব interface-এ খোলে। Firewall-এ **9060 শুধু PBX-দের**, 8080 শুধু admin-দের।

---

## 32.3 পদ্ধতি ১: Asterisk নিজে পাঠাক ⭐

`/etc/asterisk/hep.conf`:

```ini
[general]
enabled = yes
capture_address = 10.0.0.9:9060      ; Homer
capture_id = 2001                    ; এই PBX-এর নম্বর (প্রতি server-এ আলাদা)
capture_name = pbx1
;capture_password = secret           ; Homer-এ বসালে
uuid_type = call-id                  ; ⭐ call-id = SIP Call-ID দিয়ে জোড়া; channel = channel-এর নাম
```

```
*CLI> module load res_hep.so
*CLI> module load res_hep_pjsip.so        ; SIP message
*CLI> module load res_hep_rtcp.so         ; মানের report (jitter, loss)
*CLI> module show like hep                ; তিনটাই Running?
```

| সুবিধা | অসুবিধা |
|---|---|
| **TLS/WSS call-ও পরিষ্কার দেখা যায়** ⭐ | Asterisk মরলে বা port-এ না পৌঁছালে কিছু নেই |
| আলাদা program নেই | শুধু PJSIP, chan_sip নয় |

`modules.conf`-এ `autoload=yes` থাকলে restart-এ নিজেই load হয়। `hep.conf` ছাড়া চালু হলে module "Not Running" দেখায়।

---

## 32.4 পদ্ধতি ২: heplify agent

Network থেকে packet ধরে, তাই যেকোনো কিছুর জন্য চলে: chan_sip, Kamailio, gateway।

```bash
VERSION=2.0.28
curl -fsSLO "https://github.com/sipcapture/heplify/releases/download/${VERSION}/heplify_${VERSION}_amd64.deb"
sudo apt install "./heplify_${VERSION}_amd64.deb"
sudoedit /etc/heplify/heplify.json
sudo systemctl enable --now heplify
```

`heplify.json`-এ বদলানোর অংশ:

```json
"socket": [{ "name": "default", "active": true, "device": "eth0",
             "capture_mode": ["SIP", "RTCP"] }],
"transport": [{ "name": "hepsocket", "active": true, "protocol": "HEPv3",
                "host": "10.0.0.9", "port": 9060, "transport": "udp" }]
```

⚠️ বাকি চাবিগুলো file-এ যেমন আছে রাখুন, শুধু মানগুলো বদলান। Default `transport` হলো `tcp` port `9062`; Homer-এর সঙ্গে মিলিয়ে নিন। পুরনো `heplify -hs ... -i ...` ধাঁচের বদলে v2-তে JSON file মূল পদ্ধতি।

**দুই পদ্ধতি একসাথে চালালে প্রতি message দুবার** দেখাবে।

ছোট বিকল্প: `sudo sngrep -NqH udp:10.0.0.9:9060 port 5060`।

---

## 32.5 খোঁজা

### Web
Search → From/To/Call-ID → সময় → call-এ click → **Flow**, Messages, RTCP graph, Export PCAP।

### Command line ⭐

```bash
H="/usr/local/homer-core/bin/homer search --host 127.0.0.1:8080 --user admin --pass $HOMER_PASS"
$H --from 2h --method INVITE --from-user 1001                      # গত ২ ঘণ্টা, 1001-এর call
$H --from 1d --call-id '1-537@127.0.0.1' --format callflow          # ছবি
$H --from 1d --call-id '1-537@127.0.0.1' --format pcap -o call.pcap # Wireshark-এর জন্য
```

Lab-এর আসল output:

```
             127.0.0.1:5081                127.0.0.1:5060
          ----------+----------         ----------+----------
  01:55:03.954      |           INVITE            |
                    |---------------------------->|
  01:55:03.956      |             401             |
                    |<----------------------------|
  01:55:03.957      |           INVITE            |
                    |---------------------------->|
  01:55:03.959      |             100             |
                    |<----------------------------|
  01:55:03.960      |             200             |
                    |<----------------------------|
  01:55:05.967      |             BYE             |
                    |---------------------------->|
```

| Option | কাজ |
|---|---|
| `--from 2h` / `--to` | সময়ের জানালা (default গত ১ ঘণ্টা) |
| `--method`, `--from-user`, `--to-user`, `--src-ip` | ছাঁকনি |
| `--format` | `table`, `callflow`, `pcap`, `json`, `csv`, `chart` |
| `--interactive` | Terminal UI |

`homer mcp` দিয়ে AI assistant-কেও খোঁজার ক্ষমতা দেওয়া যায় (MCP server)। তখন "গত এক ঘণ্টায় কোন trunk সবচেয়ে বেশি 503 দিয়েছে?" সরাসরি জিজ্ঞেস করা যায়।

---

## 32.6 জায়গার হিসাব

একটা call ≈ ১৫–২৫ message × ~৭০০ byte ≈ ১৫ KB (compress-এর আগে)। দিনে ৫০,০০০ call ≈ ৭৫০ MB, Parquet compress-এ অনেক কম। **OPTIONS ও REGISTER** প্রায়ই call-এর চেয়ে বেশি; দরকার না হলে `ingest.sip.discard_methods`-এ `["OPTIONS"]`।

🔐 SIP message-এ নম্বর ও নাম থাকে: retention ছোট রাখুন, 8080-এর সামনে HTTPS দিন।

---

## 32.7 Troubleshooting

| লক্ষণ | পরীক্ষা |
|---|---|
| Homer-এ কিছু নেই | PBX: `sudo tcpdump -nn -i any udp port 9060`; Homer-এও একই। এক পাশে আছে অন্য পাশে নেই = firewall |
| `res_hep` Not Running | `hep.conf` নেই বা `enabled=no` |
| সব message দুবার | HEP module ও heplify দুটোই চলছে |
| সময় মেলে না | দুই server-এ chrony |
| Search ফাঁকা | সময়ের জানালা; নতুন data লিখতে কয়েক সেকেন্ড লাগে |
| Password হারিয়েছে | `homer --help` → `--reset-admin-password` |
| `failed to load ducklake extension` | Service user-এর HOME ভুল; package-এর systemd unit দিয়েই চালান |

---

## ✅ Checkpoint

- [ ] Asterisk → Homer HEP চলছে
- [ ] নম্বর দিয়ে পুরনো call খুঁজে flow দেখেছি
- [ ] TLS call-ও Homer-এ দেখা যায়
- [ ] Retention ও firewall বসানো

## 🧪 Practice

1. ১০টা call করে `homer search --format callflow` দিয়ে একটা দেখুন।
2. TLS ফোনের call Homer-এ আর tcpdump-এ পাশাপাশি দেখুন।
3. Homer থেকে pcap নামিয়ে Wireshark-এ খুলুন।

---

[⬅ পূর্ববর্তী: SIPp দিয়ে Test ও Load Testing](31-sipp-load-testing.md) | [Course home](README.md) | [পরবর্তী: Prometheus + Grafana Monitoring ➡](33-prometheus-grafana-monitoring.md)
