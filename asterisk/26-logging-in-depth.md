# Module 26: Logging গভীরভাবে: logger.conf, Rotation, Retention

[⬅ পূর্ববর্তী: WebRTC: Browser থেকে Call (SIP over WebSocket)](25-webrtc-and-wss.md) | [Course home](README.md) | [পরবর্তী: Remote Logging: rsyslog (TLS) ও Grafana Loki ➡](27-remote-logging.md)

**Level:** Expert · **সময়:** ৪ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 26.1 Log কেন, আর কোনটা কোথায়

Log হলো PBX-এর CCTV। ঘটনা ঘটার **আগে** ঠিকমতো বসানো না থাকলে পরে কিছুই দেখা যায় না।

| File (`/var/log/asterisk/`) | কী থাকে | কখন দেখবেন |
|---|---|---|
| `messages.log` | NOTICE, WARNING, ERROR | প্রতিদিন, সবার আগে |
| `full.log` ⭐ | উপরেরগুলো + VERBOSE (dialplan-এর প্রতি ধাপ) | "এই call-এর কী হয়েছিল?" |
| `security.log` | কে login করল, কে ব্যর্থ | আক্রমণ, fail2ban |
| `queue_log` | Queue-র ঘটনা | Call center report |
| `cdr-csv/Master.csv` | প্রতি call-এর সারাংশ | Bill, report |

> আলাদা কাজের আলাদা file রাখুন। সব একটাতে ঢাললে খোঁজা কঠিন, আর এক জিনিস ভরলে সব হারায়।

---

## 26.2 প্রস্তুত logger.conf ⭐

```ini
[general]
dateformat = %F %T.%3q           ; 2026-12-22 10:15:03.482
use_callids = yes                ; [C-0000000f] ট্যাগ
appendhostname = no
rotatestrategy = rotate
logger_queue_limit = 2000
custom_levels = billing          ; নিজের level (26.6-এ ব্যবহার)
queue_log = yes

[logfiles]
console      => notice,warning,error
messages.log => notice,warning,error
full.log     => notice,warning,error,verbose(3),dtmf,fax
security.log => security
billing.log  => billing
;full.json   => [json]notice,warning,error,verbose(3)
;syslog.local0 => notice,warning,error,security
```

```bash
sudo asterisk -rx 'logger reload'
sudo asterisk -rx 'logger show channels'
```

### `[logfiles]`-এর এক লাইনের অংশ

```
full.log   =>   [json]   notice,warning,error,verbose(3)
   │              │                │              └─ verbose-এর গভীরতা ৩ পর্যন্ত
   │              │                └─ কোন কোন level এই file-এ যাবে
   │              └─ (ঐচ্ছিক) formatter: কেমন দেখাবে
   └─ নাম = গন্তব্য: console | syslog.<facility> | file-এর নাম (বা /পূর্ণ/path)
```

---

## 26.3 Level: কোনটা কতটা গুরুত্বপূর্ণ

| Level | মানে | উদাহরণ | করণীয় |
|---|---|---|---|
| `ERROR` | কিছু একটা ভেঙেছে | `Unable to bind to port` | এখনই |
| `WARNING` | কাজ হলো না বা বিপদ আসছে | `Unable to create channel` | আজই |
| `NOTICE` | জানার মতো | `Call from ... rejected` | নজর রাখুন |
| `VERBOSE(n)` | Dialplan কী করছে | `Executing [1002@internal:1] Dial` | Debug-এর সময় |
| `DTMF` | কোন key চাপা হলো | `DTMF end '5' received` | IVR সমস্যা |
| `SECURITY` | Auth-এর ঘটনা | `InvalidPassword` | fail2ban |
| `FAX` | Fax session | | T.38 সমস্যা |
| `DEBUG` | Code-এর ভেতরের কথা | | অল্প সময়, নির্দিষ্ট module-এ |
| `TRACE` | আরও গভীর | | Developer |
| `*` | সব level | | ⚠️ production-এ নয় |

**VERBOSE বনাম DEBUG:** verbose হলো *আপনার dialplan কী করছে*; debug হলো *Asterisk-এর code কী করছে*। ৯৫% সমস্যায় verbose যথেষ্ট।

⚠️ `verbose` (সংখ্যা ছাড়া) লিখলে file-টা root console-এর বর্তমান verbose অনুসরণ করে। কেউ console-এ `core set verbose 0` দিলে আপনার log-ও ফাঁকা! তাই সবসময় `verbose(3)` লিখুন।

---

## 26.4 একটা log লাইন পড়া

```
[2026-12-22 10:15:03.482] WARNING[30825][C-0000000c] app_dial.c: Unable to create channel of type 'PJSIP' (cause 3 - No route to destination)
└─────────┬─────────────┘ └──┬──┘└──┬──┘└────┬─────┘ └───┬────┘  └──────────────────────────┬──────────────────────────────────┘
        সময়               level  thread   call-id     কোন file-এর code               আসল কথা
```

Console-এ (আর `[plain]` formatter-এ) সঙ্গে line নম্বর ও function-ও থাকে: `app_dial.c:2739 dial_exec_full:`।

**Call-ID (`C-0000000c`) আপনার সবচেয়ে বড় বন্ধু।** একই call-এর সব লাইনে একই ট্যাগ:

```bash
# ১. নম্বর দিয়ে call খুঁজুন
grep -a '01711223344' /var/log/asterisk/full.log | head -3
# ২. ট্যাগ পেলেন C-0000000c, এবার শুধু ওই call-এর পুরো গল্প
grep -a 'C-0000000c' /var/log/asterisk/full.log | less -R
```

| Option | কাজ |
|---|---|
| `grep -a` | File-এ binary/রঙের code থাকলেও text ধরো |
| `less -R` | রঙ ঠিকমতো দেখাও |

⚠️ Asterisk restart হলে call-id আবার `C-00000000` থেকে শুরু। তাই সময়টাও মিলিয়ে নিন।

---

## 26.5 Formatter: default, plain, json

| Formatter | কেমন | কখন |
|---|---|---|
| `[default]` | মানুষের পড়ার মতো | সাধারণ |
| `[plain]` | কোনো রঙের code নেই; function ও line সব level-এ (verbose-সহ) | Text parser-এর জন্য |
| `[json]` ⭐ | প্রতি লাইন একটা JSON | Loki, Elastic-এ পাঠাতে |

`[json]`-এর আসল লাইন (lab থেকে, সাজিয়ে):

```json
{
  "hostname": "",
  "timestamp": "2026-12-22 01:40:12.103",
  "identifiers": {"lwp": 30825, "callid": "[C-00000009]"},
  "logmsg": {
    "location": {"filename": "app_dial.c", "function": "dial_exec_full", "line": 2739},
    "level": "NOTICE",
    "message": "Unable to create channel of type 'PJSIP' (cause 3 - No route to destination)"
  }
}
```

`jq` দিয়ে ছাঁকা:

```bash
jq -rR 'fromjson? | select(.logmsg.level=="WARNING") | [.timestamp, .identifiers.callid, .logmsg.message] | @tsv' \
   /var/log/asterisk/full.json | tail -20
```

| অংশ | কাজ |
|---|---|
| `-r` | উদ্ধৃতি চিহ্ন ছাড়া সরল text |
| `-R` + `fromjson?` ⭐ | প্রতি লাইন text হিসেবে পড়ে JSON বানাও, না পারলে বাদ। লাগে কারণ file-এর **প্রথম লাইন JSON নয়** (`[...] Asterisk 22.12.0 built by ...`) |
| `select(...)` | শুধু মিলে যাওয়া লাইন |
| `[a, b, c] \| @tsv` | Tab দিয়ে আলাদা column |

---

## 26.6 Dialplan থেকে নিজের log

```ini
exten => _01[3-9]XXXXXXXX,1,Verbose(1,Outgoing ${CALLERID(num)} to ${EXTEN})
 same => n,Log(NOTICE,Outgoing call to ${EXTEN})
 same => n,Log(billing,start user=${CHANNEL(endpoint)} dst=${EXTEN} uid=${UNIQUEID})
 same => n,Dial(PJSIP/${EXTEN}@itsp-a,45)
```

| Application | কোথায় যায় |
|---|---|
| `NoOp(text)` | Verbose 3 ("Executing" লাইন হিসেবে) |
| `Verbose(1,text)` | Verbose level ১ |
| `Log(NOTICE,text)` | NOTICE level |
| `Log(billing,text)` ⭐ | নিজের `custom_levels`, আলাদা file-এ |

💡 `key=value` ধাঁচে লিখলে পরে খোঁজা ও graph করা সহজ।

---

## 26.7 চলমান system-এ log নিয়ন্ত্রণ

| CLI | কাজ |
|---|---|
| `logger show channels` | কোন file-এ কী যাচ্ছে |
| `logger show levels` | সব level (dynamic সহ) |
| `logger reload` | config পড়ে file আবার খোলো |
| `logger rotate` | এখনই rotate |
| `logger add channel tmp.log verbose(5),debug,warning` ⭐ | সাময়িক log file, restart-এ চলে যায় |
| `logger remove channel tmp.log` | সরাও |
| `logger set level DEBUG off` | শুধু **এই** console-এ বন্ধ |
| `logger mute` | এই console চুপ (আবার দিলে চালু) |
| `core set verbose 3` | Console-এর verbose |
| `core set debug 3 res_pjsip_session.so` ⭐ | শুধু এক module-এর debug |
| `core set debug 0` | সব debug বন্ধ |

### নিরাপদ debug session ⭐

Production-এ debug চালানোর ঠিক নিয়ম:

```bash
A='sudo asterisk -rx'
$A 'logger add channel case-4521.log debug,verbose(5),notice,warning,error'
$A 'core set debug 3 res_pjsip_session.so'
#  ... এখন সমস্যার call-টা করান ...
$A 'core set debug 0'
$A 'core set debug 0 res_pjsip_session.so'     # ⭐ module-এর debug আলাদা করে বন্ধ করতে হয়
$A 'logger remove channel case-4521.log'
```

File-টা থাকল প্রমাণ হিসেবে, `full.log` নোংরা হলো না।

### শুধু এক দলের call দেখা

ব্যস্ত PBX-এর console-এ বন্যা বয়ে যায়। শুধু নিজের test call দেখতে `LOG_GROUP()` function দিয়ে call-টাকে একটা দলে ফেলুন:

```ini
exten => 600,1,Set(LOG_GROUP()=mytest)      ; dialplan-এ এক লাইন
 same => n,Echo()
```

```
*CLI> logger filter changroup mytest on
*CLI> logger filter show
*CLI> logger filter reset          ; শেষে অবশ্যই ⭐
```

⚠️ Filter চালু থাকলে **file-এও** বাকি call-এর verbose লেখা হয় না। ভুলে রেখে দিলে log হারাবেন।

---

## 26.8 Rotation: file যেন অসীম না হয়

### Asterisk-এর নিজের rotation: `rotatestrategy`

`logger rotate` দিলে পুরনো file-এর নাম কী হবে:

| Strategy | ফল | মন্তব্য |
|---|---|---|
| `sequential` (default) | `full.log.0`, `.1`, `.2` … **নতুনটার সংখ্যা বড়** | সংখ্যা বাড়তেই থাকে |
| `rotate` | `.0` সবচেয়ে নতুন, বাকিরা সরে | Linux admin-এর পরিচিত ধারা |
| `timestamp` | `full.log.1797903994` | Epoch সময় নামে |
| `none` | নিজে rotate করে না, file শুধু নতুন করে খোলে | logrotate ব্যবহার করলে |

`exec_after_rotate = gzip -9 ${filename}` দিলে rotate-এর পর command চলে।

> Asterisk নিজে থেকে **সময় ধরে** rotate করে না, আর পুরনো file **মোছেও না**। তাই বাস্তবে সবাই **logrotate** ব্যবহার করে।

### logrotate ⭐

`/etc/logrotate.d/asterisk`:

```
/var/log/asterisk/full.log
/var/log/asterisk/messages.log
/var/log/asterisk/security.log
/var/log/asterisk/billing.log
/var/log/asterisk/queue_log
{
    daily
    maxsize 500M
    rotate 90
    maxage 90
    dateext
    dateformat -%Y%m%d-%s
    compress
    delaycompress
    missingok
    notifempty
    create 640 asterisk asterisk
    su asterisk asterisk
    sharedscripts
    postrotate
        /usr/sbin/asterisk -rx 'logger reload' >/dev/null 2>&1 || true
    endscript
}
```

| Option | কাজ |
|---|---|
| `daily` | দিনে একবার |
| `maxsize 500M` | ৫০০ MB পার হলে দিন শেষের আগেই (logrotate যতবার চলে ততবার যাচাই) |
| `rotate 90` | ৯০টা পুরনো কপি রাখো |
| `maxage 90` ⭐ | ৯০ দিনের বেশি পুরনো মুছো, এটাই **retention** |
| `dateext` | নামে তারিখ |
| `delaycompress` | সর্বশেষটা compress কোরো না, এখনই grep করা যাবে |
| `create 640 asterisk asterisk` | নতুন file-এর permission ও মালিক |
| `su asterisk asterisk` | এই user হয়ে কাজ করো (folder-এর মালিক root না হলে লাগে) |
| `sharedscripts` | সব file-এর জন্য postrotate একবারই |
| `postrotate … logger reload` ⭐ | Asterisk-কে নতুন file খুলতে বলা |

⚠️ **postrotate না দিলে:** Asterisk পুরনো (নাম বদলানো) file-এই লিখতে থাকে। নতুন `full.log` ফাঁকা পড়ে থাকে।

```bash
sudo logrotate -d /etc/logrotate.d/asterisk    # -d = debug: শুধু বলবে কী করত ⭐
sudo logrotate -f /etc/logrotate.d/asterisk    # -f = জোর করে এখনই
cat /var/lib/logrotate/status | grep asterisk  # শেষ কবে হয়েছে
```

⚠️ Source-এর `contrib/scripts/asterisk.logrotate`-এ আছে সাপ্তাহিক, ৫২ কপি, `create 640 root root`। Asterisk যদি `asterisk` user-এ চলে, এই `create` line-এ সে নতুন file-এ লিখতে পারবে না। মালিক বদলে নিন।

⚠️ **দুটো একসাথে নয়।** logrotate ব্যবহার করলে `logger rotate` cron-এ দেবেন না।

### cdr-csv

`Master.csv` প্রতি call-এ খোলে ও বন্ধ করে, তাই postrotate ছাড়াই আলাদা block-এ `monthly` rotate করা যায়।

---

## 26.9 Retention নীতি

| Log | স্থানীয় | Central server | কেন |
|---|---|---|---|
| `full.log` | ১৪–৩০ দিন | ৯০ দিন | Debug; বড় |
| `messages.log` | ৯০ দিন | ১ বছর | ছোট, দামি |
| `security.log` | ৯০ দিন | ১ বছর+ | তদন্ত, audit |
| `queue_log` | ৯০ দিন | DB-তে স্থায়ী | Report |
| CDR | DB | আইন ও tax অনুযায়ী | Bill |
| `debug` file | কাজ শেষে মুছুন | কখনো নয় | ব্যক্তিগত তথ্য থাকে |

**জায়গার আন্দাজ:** verbose(3)-এ একটা সাধারণ call ১০–৩০ KB লেখে। দিনে ২০,০০০ call = ২০০–৬০০ MB। gzip-এর পর ~১০ ভাগের ১ ভাগ।

🔐 Log-এ নম্বর, নাম, কখনো PIN (`dtmf` level!) থাকে। Banking IVR-এ `dtmf` log **বন্ধ** রাখুন। Permission `640`।

---

## 26.10 Log হারায় কেন: logger queue

সব message একটা সারিতে ঢোকে, একটা thread disk-এ লেখে। Disk ধীর হলে সারি ভরে (default ১০০০), তারপর WARNING/ERROR বাদে বাকি message **ফেলে দেওয়া হয়**। Log-এ তখন লেখা থাকে: `Log queue threshold (1000) exceeded. Discarding non-warning/error messages.`

করণীয়: debug বন্ধ করুন, `logger_queue_limit` বাড়ান, log আলাদা দ্রুত disk-এ রাখুন।

---

## 26.11 প্রতিদিনের log command ⭐

```bash
cd /var/log/asterisk
tail -F full.log                                              # -F = rotate হলেও অনুসরণ
grep -aE 'WARNING|ERROR' messages.log | tail -30
# সবচেয়ে বেশি কোন সমস্যা? সময় ও নম্বর বাদ দিয়ে গণনা
grep -a WARNING messages.log | sed -E 's/^\[[^]]*\] //; s/[0-9]+/N/g' | sort | uniq -c | sort -rn | head
# compress করা পুরনো file-এ খোঁজা
zgrep -a '01711223344' full.log-20261215*.gz
# দুই সময়ের মাঝের লাইন
awk '$0 >= "[2026-12-22 10:00" && $0 < "[2026-12-22 10:15"' full.log
# সবচেয়ে বেশি ব্যর্থ login কোন IP থেকে
grep -aE 'InvalidPassword|InvalidAccountID|ChallengeResponseFailed' security.log |
  grep -oP 'RemoteAddress="IPV4/\w+/\K[0-9.]+' | sort | uniq -c | sort -rn | head
```

---

## 26.12 Troubleshooting

| লক্ষণ | কারণ | সমাধান |
|---|---|---|
| File তৈরিই হয় না | Permission | `chown -R asterisk: /var/log/asterisk`; `ls -ld` |
| `full.log`-এ verbose নেই | `verbose` সংখ্যা ছাড়া | `verbose(3)` |
| Rotate-এর পর log থেমে যায় | postrotate নেই বা `create`-এর মালিক ভুল | 26.8 |
| `logger show channels`-এ file আছে, `Disabled` | লেখা যাচ্ছে না (disk ভরা / permission) | `df -h`, তারপর `logger reload` |
| Disk হঠাৎ ভরে গেল | কেউ debug চালু রেখে গেছে | `du -sh *`; `core set debug 0` |
| মোছার পরও disk খালি হয় না | Asterisk file ধরে রেখেছে | `lsof +L1`; `logger reload` |
| সময় মেলে না | Timezone / NTP | `timedatectl`; সব server-এ chrony |

---

## ✅ Checkpoint

- [ ] messages, full, security আলাদা file
- [ ] `verbose(3)` সংখ্যাসহ
- [ ] Call-id দিয়ে এক call-এর পুরো গল্প বের করতে পারি
- [ ] logrotate `-d` দিয়ে যাচাই, postrotate-এ `logger reload`
- [ ] Debug session শেষে সব বন্ধ করি

## 🧪 Practice

1. নিজের `billing` level বানিয়ে প্রতি বাইরের call-এর লাইন আলাদা file-এ লিখুন।
2. একটা call করুন, call-id বের করে শুধু সেই call-এর লাইন আলাদা file-এ রাখুন।
3. `logrotate -f` চালান। postrotate মুছে আবার চালিয়ে দেখুন কোন file-এ লেখা যাচ্ছে।
4. 26.7-এর debug session পুরোটা চালান, শেষে `logger show channels` দিয়ে নিশ্চিত হোন কিছু পড়ে নেই।

---

[⬅ পূর্ববর্তী: WebRTC: Browser থেকে Call (SIP over WebSocket)](25-webrtc-and-wss.md) | [Course home](README.md) | [পরবর্তী: Remote Logging: rsyslog (TLS) ও Grafana Loki ➡](27-remote-logging.md)
