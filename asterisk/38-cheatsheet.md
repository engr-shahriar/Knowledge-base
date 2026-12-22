# Module 38: Cheatsheet: এক জায়গায় সব

[⬅ পূর্ববর্তী: Troubleshooting Playbook: সমস্যা → ধাপে ধাপে সমাধান](37-troubleshooting-playbook.md) | [Course home](README.md) | [পরবর্তী: Expert হওয়ার পথ: Capstone, Interview, Roadmap ➡](39-expert-path.md)

**Level:** সব level · **সময়:** দরকারমতো · **Hands-on:** না

---

💡 এটা bookmark করুন। `$` = Linux shell, `*CLI>` = Asterisk console। Shell থেকে: `sudo asterisk -rx '<CLI command>'`।

## 38.1 প্রতিদিনের ১৫টা command ⭐

| কাজ | Command |
|---|---|
| Console | `$ sudo asterisk -rvvv` |
| চলছে কতক্ষণ | `core show uptime` |
| চলমান call | `core show channels` / `core show channels verbose` |
| ফোনের তালিকা | `pjsip show endpoints` |
| কে কোথায় register | `pjsip show contacts` |
| Trunk | `pjsip show registrations` |
| Call-এর মান | `pjsip show channelstats` |
| Dialplan খোঁজা | `dialplan show 1002@internal` |
| Dialplan reload | `dialplan reload` |
| PJSIP reload | `module reload res_pjsip.so` |
| SIP দেখা | `pjsip set logger on` / `off` |
| ছবিতে SIP | `$ sudo sngrep -c` |
| Queue | `queue show` |
| Log | `$ tail -F /var/log/asterisk/full.log` |
| Call কাটা | `channel request hangup <channel>` |

---

## 38.2 Core ও module

| Command | কাজ |
|---|---|
| `core show version` | Version |
| `core show settings` | সব setting ও path |
| `core show application Dial` | App-এর সাহায্য |
| `core show function CALLERID` | Function-এর সাহায্য |
| `core show help pjsip` | Command-এর সাহায্য |
| `config show help res_pjsip endpoint` ⭐ | PJSIP option-এর সাহায্য |
| `core show hints` | BLF অবস্থা |
| `core show translation` | Codec বদলের খরচ |
| `core show taskprocessors` | ভেতরের সারি |
| `module show like pjsip` | Module আছে? |
| `module load X.so` / `module unload X.so` / `module reload X.so` | |
| `core restart when convenient` | Call শূন্য হলে restart |
| `core stop gracefully` | নতুন call বন্ধ, পুরনো শেষ হলে থামো |
| `core abort shutdown` | উপরেরটা বাতিল |

---

## 38.3 PJSIP

| Command | কাজ |
|---|---|
| `pjsip show endpoint 1001` | সব setting |
| `pjsip show aor 1001` / `pjsip show auth 1001` | |
| `pjsip show transports` | কোন port |
| `pjsip show identifies` | IP → endpoint |
| `pjsip show unidentified_requests` | অচেনা IP |
| `pjsip show history` | জমানো SIP |
| `pjsip send register itsp-a` / `pjsip send unregister itsp-a` | |
| `pjsip qualify 1001` | এখনই OPTIONS |
| `pjsip set logger host 1.2.3.4` | এক IP |
| `pjsip set logger pcap /tmp/a.pcap` | pcap (TLS-ও) |
| `pjsip send notify <type> endpoint 1001` | ফোন reboot/resync |

### সবচেয়ে ছোট চালু config

```ini
[transport-udp]
type=transport
protocol=udp
bind=0.0.0.0:5060

[1001]
type=endpoint
context=internal
disallow=all
allow=opus,alaw,ulaw
auth=1001
aors=1001
direct_media=no
rtp_symmetric=yes
force_rport=yes
rewrite_contact=yes
[1001]
type=auth
auth_type=userpass
username=1001
password=LongRandomPassword
[1001]
type=aor
max_contacts=2
remove_existing=yes
qualify_frequency=60
```

### Trunk

```ini
[itsp-a]
type=registration
transport=transport-udp
outbound_auth=itsp-a
server_uri=sip:sip.provider.com
client_uri=sip:USER@sip.provider.com
retry_interval=60
[itsp-a]
type=auth
auth_type=userpass
username=USER
password=PASS
[itsp-a]
type=aor
contact=sip:sip.provider.com
qualify_frequency=30
[itsp-a]
type=endpoint
context=from-itsp
disallow=all
allow=alaw,ulaw
outbound_auth=itsp-a
aors=itsp-a
from_user=USER
direct_media=no
[itsp-a]
type=identify
endpoint=itsp-a
match=sip.provider.com
```

---

## 38.4 chan_sip → PJSIP

| chan_sip | PJSIP |
|---|---|
| `sip show peers` | `pjsip show endpoints` |
| `sip show registry` | `pjsip show registrations` |
| `sip set debug on` | `pjsip set logger on` |
| `sip reload` | `module reload res_pjsip.so` |
| `host=dynamic` | AOR + `max_contacts` |
| `host=1.2.3.4` | AOR `contact=` + `identify` |
| `secret=` | auth `password=` |
| `nat=force_rport,comedia` | `force_rport=yes` + `rtp_symmetric=yes` + `rewrite_contact=yes` |
| `directmedia=no` | `direct_media=no` |
| `qualify=yes` | `qualify_frequency=60` (aor) |
| `externaddr` / `localnet` | transport: `external_media_address`, `external_signaling_address` / `local_net` |
| `dtmfmode=rfc2833` | `dtmf_mode=rfc4733` |
| `Dial(SIP/1001)` | `Dial(PJSIP/1001)` |
| `Dial(SIP/trunk/017..)` | `Dial(PJSIP/017..@trunk)` |

---

## 38.5 Dialplan

```ini
[context]
exten => EXTEN,PRIORITY,App(args)
 same => n(label),App(args)
```

| Pattern | মেলে |
|---|---|
| `_X` | 0–9 |
| `_Z` | 1–9 |
| `_N` | 2–9 |
| `_[3-9]` | ৩ থেকে ৯ |
| `_.` | এক বা বেশি যেকোনো (⚠️) |
| `_!` | শূন্য বা বেশি, সাথে সাথে |
| `_01[3-9]XXXXXXXX` | বাংলাদেশি মোবাইল |

| বিশেষ exten | কখন |
|---|---|
| `s` | নম্বর ছাড়া ঢুকলে |
| `i` / `t` | ভুল key / সময় শেষ |
| `h` | Hangup-এর পর |

| Expression | উদাহরণ |
|---|---|
| শেষ/শুরু কাটা | `${EXTEN:1}`, `${EXTEN:-4}`, `${EXTEN:0:3}` |
| শর্ত | `GotoIf($["${X}"="1"]?yes:no)` |
| অঙ্ক | `$[${A} + 1]` |
| যদি-তবে মান | `${IF($[${A}>5]?big:small)}` |
| সময় | `GotoIfTime(09:00-18:00,sun-thu,*,*?open:closed)` |
| Subroutine | `Gosub(ctx,exten,prio(arg1,arg2))` … `Return()` |
| Global | `Set(GLOBAL(X)=1)`, `${GLOBAL(X)}` |

### Dial option

| | | | |
|---|---|---|---|
| `t` callee transfer | `T` caller transfer | `m` music বাজাও | `r` রিং শোনাও |
| `g` শেষে dialplan চলুক | `L(ms:warn:repeat)` সীমা | `U(sub)` ধরার পর Gosub | `b(ctx^s^1)` ডায়ালের আগে callee channel-এ |
| `h` / `H` `*` চেপে কাটা | `i` forward মানো না | `A(file)` callee-কে শোনাও | `K` / `k` park |

| DIALSTATUS | মানে |
|---|---|
| `ANSWER` `BUSY` `NOANSWER` `CANCEL` | |
| `CHANUNAVAIL` | Registered নয় / route নেই |
| `CONGESTION` | Trunk ব্যর্থ |

---

## 38.6 দরকারি variable ও function

`${EXTEN}` `${CONTEXT}` `${UNIQUEID}` `${CHANNEL}` `${EPOCH}` `${DIALSTATUS}` `${HANGUPCAUSE}` `${CALLERID(num)}` `${CALLERID(name)}` `${CDR(billsec)}` `${CHANNEL(endpoint)}` `${CHANNEL(audioreadformat)}` `${CHANNEL(rtp,dest)}` `${CHANNEL(rtp,secure,audio)}` `${CHANNEL(pjsip,call-id)}` `${PJSIP_HEADER(read,X-Foo)}` `${DEVICE_STATE(PJSIP/1001)}` `${DB(family/key)}` `${STRFTIME(${EPOCH},Asia/Dhaka,%F %T)}` `${FILTER(0-9,${X})}` `${SHELL(cmd)}` `${CURL(url)}` `${ODBC_NAME(arg)}`

---

## 38.7 Queue, voicemail, conference, AstDB

| Command | কাজ |
|---|---|
| `queue show support` | অবস্থা |
| `queue add member PJSIP/1001 to support` / `queue remove member PJSIP/1001 from support` | |
| `queue pause member PJSIP/1001 queue support reason Lunch` | |
| `queue reload all` | |
| `voicemail show users` | |
| `confbridge list` / `confbridge kick 5000 all` | |
| `database show` / `database get F K` / `database put F K V` / `database del F K` | |
| `database query "SELECT ..."` | SQL |

---

## 38.8 AMI, ARI, CDR, CEL, DB

| Command | কাজ |
|---|---|
| `manager show connected` / `manager show commands` | |
| `manager show command Originate` | |
| `http show status` | HTTP/WS ঠিকানা |
| `ari show users` / `ari show apps` | |
| `cdr show status` / `cel show status` | |
| `odbc show all` | DB সংযোগ |

```bash
curl -s -u app1:PASS http://127.0.0.1:8088/ari/channels | jq '.[].name'
curl -s -u app1:PASS -X DELETE "http://127.0.0.1:8088/ari/channels/<id>"
printf 'Action: Login\r\nUsername: u\r\nSecret: p\r\nEvents: off\r\n\r\nAction: CoreShowChannels\r\n\r\nAction: Logoff\r\n\r\n' | nc 127.0.0.1 5038
```

---

## 38.9 Log ও debug

| | |
|---|---|
| `logger show channels` / `logger reload` | |
| `logger add channel t.log verbose(5),debug` → `logger remove channel t.log` | সাময়িক |
| `core set verbose 5` / `core set debug 3 res_pjsip_session.so` / `core set debug 0` | |
| `rtp set debug on` / `rtp set debug ip 1.2.3.4` / `rtp set debug off` | |
| `$ grep -a 'C-0000000c' full.log` | এক call-এর গল্প |

---

## 38.10 SIP code → প্রথমে কী দেখবেন

| Code | দেখুন | Cause |
|---|---|---|
| 401/407 (বারবার) | password | 21 |
| 403 | ACL, caller ID, balance | 21 |
| 404 | নম্বর, context | 1 |
| 408 | network, firewall | 18 |
| 480 | register নেই | 19 |
| 486 | ব্যস্ত | 17 |
| 487 | caller কেটেছে | 127 |
| 488 | codec / SRTP | 58 |
| 500 | অপর server | 38 |
| 503 | trunk / channel শেষ | 34 |
| 603 | Reject চাপা | 21 |

---

## 38.11 Security, firewall

```bash
sudo fail2ban-client status asterisk
sudo fail2ban-client set asterisk unbanip 1.2.3.4
sudo nft -c -f /etc/nftables.conf && sudo nft -f /etc/nftables.conf
openssl s_client -connect pbx.example.com:5061 -servername pbx.example.com </dev/null | openssl x509 -noout -subject -enddate
openssl rand -base64 24                  # ভালো password
curl -sk https://pbx.example.com:8089/ws -o /dev/null -w '%{http_code}\n'      # 426 = WSS ঠিক
```

---

## 38.12 Network, pcap

```bash
sudo tcpdump -i any -nn -s0 -w /tmp/c.pcap 'udp port 5060 or udp portrange 10000-20000'
tshark -r c.pcap -q -z sip,stat
tshark -r c.pcap -o rtp.heuristic_rtp:TRUE -q -z rtp,streams
sngrep -I c.pcap
mtr -rwc 100 provider.com
ss -lunp | grep asterisk
```

---

## 38.13 File ও port

| Path | কী |
|---|---|
| `/etc/asterisk/` | Config |
| `/var/log/asterisk/` | Log |
| `/var/spool/asterisk/monitor/` | Recording |
| `/var/spool/asterisk/voicemail/` | Voicemail |
| `/var/spool/asterisk/outgoing/` | Call file |
| `/var/lib/asterisk/astdb.sqlite3` | AstDB |
| `/var/lib/asterisk/sounds/` | শব্দ |
| `/usr/lib/asterisk/modules/` 🟠, `/usr/lib64/…` 🔴 | Module |

| Port | কী |
|---|---|
| 5060 UDP/TCP | SIP |
| 5061 TCP | SIP TLS |
| 10000–20000 UDP | RTP |
| 5038 TCP | AMI |
| 8088 / 8089 TCP | HTTP / HTTPS (ARI, WS/WSS) |
| 4573 TCP | FastAGI |
| 4569 UDP | IAX2 |
| 9060 UDP | HEP |

---

## 38.14 Codec bandwidth (এক দিক, header সহ, ২০ ms)

| Codec | kbps | মান |
|---|---|---|
| G.711 (alaw/ulaw) | ~87 | ভালো |
| G.722 | ~87 | HD |
| G.729 | ~31 | চলনসই |
| Opus (voice) | ~৩০–৬০ | চমৎকার, loss সহ্য করে |

১০০ call × G.711 × দুই দিক = প্রতি দিকে ~৯ Mbps।

---

## 38.15 রাতের check script

```bash
#!/usr/bin/env bash
# /usr/local/bin/pbx-check.sh: সমস্যা থাকলেই শুধু কথা বলে
set -uo pipefail
A() { timeout 5 asterisk -rx "$1" 2>/dev/null; }
bad=0; say() { echo "❌ $*"; bad=1; }

A 'core show uptime' | grep -q uptime || say "Asterisk সাড়া দেয় না"
A 'pjsip show registrations' | grep -qE 'Rejected|Unregistered' && say "Trunk registered নয়"
for p in / /var /var/spool/asterisk; do
  u=$(df --output=pcent "$p" 2>/dev/null | tail -1 | tr -dc 0-9)
  [ "${u:-0}" -ge 85 ] && say "Disk $p ${u}%"
done
e=$(openssl x509 -enddate -noout -in /etc/asterisk/keys/pbx.crt 2>/dev/null | cut -d= -f2)
if [ -n "$e" ] && [ $(( ($(date -d "$e" +%s) - $(date +%s)) / 86400 )) -lt 14 ]; then
  say "Certificate ১৪ দিনের মধ্যে শেষ: $e"
fi
exit "$bad"
```

cron: `*/5 * * * * root /usr/local/bin/pbx-check.sh || /usr/local/bin/pbx-check.sh | mail -s "PBX alert $(hostname)" admin@example.com`

---

[⬅ পূর্ববর্তী: Troubleshooting Playbook: সমস্যা → ধাপে ধাপে সমাধান](37-troubleshooting-playbook.md) | [Course home](README.md) | [পরবর্তী: Expert হওয়ার পথ: Capstone, Interview, Roadmap ➡](39-expert-path.md)
