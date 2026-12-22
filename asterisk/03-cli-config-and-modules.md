# Module 03: Asterisk CLI, Config File ও Module

[⬅ পূর্ববর্তী: Lab তৈরি ও Asterisk Installation](02-lab-and-installation.md) | [Course home](README.md) | [পরবর্তী: SIP ও RTP: শূন্য থেকে গভীরে ➡](04-sip-and-rtp-fundamentals.md)

**Level:** Beginner · **সময়:** ২–৩ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 3.1 CLI-তে ঢোকা

```bash
sudo asterisk -rvvv
```

| অংশ | কাজ |
|---|---|
| `-r` | চলমান Asterisk-এ যুক্ত হও |
| `-v` (×৩) | Verbose level 3, call-এর প্রতিটা ধাপ দেখা যায় |

**CLI থেকে বের হওয়া:** `exit` বা `Ctrl+C`। এতে Asterisk **বন্ধ হয় না**, শুধু আপনার console।

⚠️ `core stop now` দিলে Asterisk-ই বন্ধ হয়ে যাবে, সব call কেটে।

### CLI-এর ভেতরে চলাফেরা

| Key / command | কাজ |
|---|---|
| `Tab` | ⭐ বাকি অংশ পূরণ/বিকল্প দেখাও। `pjsip show <Tab>` |
| `↑` / `Ctrl+R` | আগের command |
| `core show help` | সব command |
| `core show help pjsip show` | এই দিয়ে শুরু হওয়া সব |
| `!df -h` | CLI থেকে Linux command |

### Command-এর গঠন

```
pjsip     show     endpoint     1001
  │         │          │          └─ কোনটা (argument)
  │         │          └─ কী ধরনের জিনিস
  │         └─ কাজ: show / set / reload / send
  └─ কোন module
```

প্রায় সব command এই ছাঁচে: **module → কাজ → জিনিস → নাম**।

---

## 3.2 প্রতিদিনের ২০টা command ⭐

| Command | কী দেখায় |
|---|---|
| `core show version` / `core show uptime` | Version, কতক্ষণ ধরে চলছে |
| `core show channels` | চলমান channel ও মোট call |
| `core show channels concise` | Script-এ পড়ার মতো, `!` দিয়ে আলাদা |
| `core show channel PJSIP/1001-0000001a` | একটা channel-এর সব তথ্য |
| `channel request hangup PJSIP/1001-0000001a` | একটা call কাটা (`all` দিলে সব) |
| `pjsip show endpoints` | সব endpoint ও অবস্থা |
| `pjsip show endpoint 1001` | একটার সব setting |
| `pjsip show contacts` | কে কোথা থেকে register, RTT |
| `pjsip show registrations` | Provider-এ আমাদের registration |
| `pjsip set logger on` / `off` | SIP message দেখাও ([Module 28](28-sip-debugging-in-depth.md)) |
| `dialplan show internal` | একটা context-এর dialplan |
| `dialplan show 1002@internal` | এই নম্বর কোথায় মিলবে |
| `dialplan reload` | extensions.conf আবার পড়ো |
| `queue show support` | Queue-র অবস্থা |
| `core show hints` | Extension-এর BLF অবস্থা |
| `core show application Dial` | Application-এর পূর্ণ help |
| `core show function CALLERID` | Function-এর help |
| `module show like odbc` | নামে `odbc` আছে এমন module |
| `core set verbose 5` / `core set debug 3` | Log-এর বিস্তারিত মাত্রা |
| `logger show channels` | কোন log কোন file-এ |

> 💡 **`core show application X` আর `core show function Y` হলো Asterisk-এর man page।** আপনার version-এর জন্য ১০০% সঠিক, Google-এর পুরনো blog-এর চেয়ে নির্ভরযোগ্য।

Terminal থেকে সরাসরি (script-এ):

```bash
sudo asterisk -rx "core show channels concise" | awk -F'!' '{print $1, $5, $6}'
#                                                      │          │   │   └─ application
#                                                      │          │   └─ state
#                                                      │          └─ channel নাম
#                                                      └─ field আলাদা করার চিহ্ন !
```

---

## 3.3 Config file-এর ব্যাকরণ

সব config `/etc/asterisk/*.conf`-এ, একই নিয়মে:

```ini
; এটা comment (সেমিকোলন)। # নয়!
[general]                 ; section বা category
bindaddr = 0.0.0.0        ; key = value
exten => 100,1,Answer()   ; => আর = একই কাজ করে, => শুধু রীতি

;--
এভাবে একাধিক লাইনের
comment
--;
```

⚠️ **সাধারণ ভুল:** Password-এ `;` থাকলে তার পর থেকে সব comment হয়ে যায়। `\;` লিখুন, অথবা password-এ `;` রাখবেন না।

### Template: একই কথা ৫০ বার না লেখা ⭐

```ini
[phone](!)                ; (!) = এটা template, নিজে কোনো endpoint নয়
type=endpoint
context=internal
disallow=all
allow=alaw

[1001](phone)             ; phone-এর সব setting পেল
callerid=Rahim <1001>

[1002](phone)
callerid=Karim <1002>
allow=!all,g722           ; আলাদা কিছু চাইলে নিচে লিখুন
```

| চিহ্ন | মানে |
|---|---|
| `[name](!)` | Template সংজ্ঞা |
| `[name](tpl)` | tpl থেকে উত্তরাধিকার |
| `[name](t1,t2)` | দুটো template, ক্রম অনুযায়ী |
| `[name](+)` | আগের একই নামের section-এ যোগ করো |

### File ভাগ করা

```ini
#include "pjsip.d/*.conf"         ; folder-এর সব file
#tryinclude "local_secret.conf"   ; না থাকলেও error নয়
```

Professional layout:

```
/etc/asterisk/
├── pjsip.conf              → #include "pjsip.d/*.conf"
├── pjsip.d/
│   ├── 00-transports.conf
│   ├── 10-templates.conf
│   ├── 20-phones.conf
│   └── 30-trunks.conf
├── extensions.conf         → #include "extensions.d/*.conf"
└── extensions.d/...
```

---

## 3.4 Reload বনাম Restart ⭐

| কাজ | Command | চলমান call? |
|---|---|---|
| শুধু dialplan | `dialplan reload` | নিরাপদ |
| PJSIP endpoint/auth/aor | `module reload res_pjsip.so` (বা alias `pjsip reload`) | নিরাপদ |
| **PJSIP transport** | restart লাগে (`allow_reload=yes` না দিলে) | কাটে |
| Queue | `queue reload all` | নিরাপদ |
| Log | `logger reload` | নিরাপদ |
| AMI | `manager reload` | নিরাপদ |
| HTTP/ARI | `module reload http` / `module reload res_ari.so` | নিরাপদ |
| RTP range | `module reload res_rtp_asterisk.so` | নতুন call-এ |
| সব | `core reload` | সাধারণত নিরাপদ |
| Call শেষ হলে restart | `core restart when convenient` ⭐ | কাটে না |
| নতুন call নেওয়া বন্ধ করে restart | `core restart gracefully` | কাটে না |
| এখনই | `core restart now` | **সব কাটে** |

`core restart when convenient` দিয়ে মত বদলালে: `core abort shutdown`।

> 💡 `core reload` না দিয়ে নির্দিষ্ট module reload করার অভ্যাস করুন। অন্য কেউ অর্ধেক-লেখা config রেখে গেলে `core reload` সেটাও চালু করে দেয়।

---

## 3.5 Module

```
CLI> module show like res_odbc
Module            Description               Use Count  Status     Support Level
res_odbc.so       ODBC resource             3          Running    core
```

| Column | মানে |
|---|---|
| Use Count | এখন কতজন ব্যবহার করছে (0 হলে নিরাপদে unload করা যায়) |
| Status | `Running` ভালো; `Not Running` মানে load হয়েছে কিন্তু config ভুল/নেই |

```
module load app_queue.so
module unload app_queue.so
module reload res_pjsip.so
```

`modules.conf`:

```ini
[modules]
autoload=yes                 ; সব module load
noload => chan_iax2.so       ; এগুলো বাদ (কম module = কম আক্রমণের জায়গা)
noload => res_phoneprov.so
require => chan_pjsip.so     ; এটা load না হলে Asterisk চালুই হবে না ⭐
```

`require` দারুণ: PJSIP ছাড়া নীরবে চালু হয়ে "সব ফোন মৃত" থাকার চেয়ে সাথে সাথে ব্যর্থ হওয়া ভালো।

---

## 3.6 CLI-কে নিজের মতো করা

`/etc/asterisk/cli_aliases.conf`:

```ini
[general]
template = my_aliases

[my_aliases]
ep  = pjsip show endpoints
ch  = core show channels verbose
con = pjsip show contacts
```

এখন CLI-তে শুধু `ep` লিখলেই চলবে (`module reload res_clialiases.so` দিয়ে চালু করুন)।

⚠️ **`pjsip reload` নিজে কোনো আসল command নয়, এটাও একটা alias!** Asterisk-এর নমুনা `cli_aliases.conf`-এ `friendly` template-এ থাকে। আপনার server-এ `No such command 'pjsip reload'` এলে `[general]`-এ `template = friendly`-ও দিন আর নিচেরটা রাখুন:

```ini
[friendly]
pjsip reload = module reload res_pjsip.so res_pjsip_authenticator_digest.so res_pjsip_endpoint_identifier_ip.so res_pjsip_mwi.so res_pjsip_outbound_registration.so
```

এই course-এ `pjsip reload` লেখা থাকলে এই alias-টাই বোঝানো হয়েছে।

`/etc/asterisk/cli.conf`-এ CLI খোলার সাথে সাথে যা চলবে:

```ini
[startup_commands]
core set verbose 3 = yes
```

---

## 3.7 Config git-এ রাখুন ⭐

```bash
cd /etc/asterisk
sudo git init
sudo git add -A && sudo git commit -m "Initial Asterisk config"
# প্রতিবার বদলের আগে-পরে:
sudo git diff                      # কী বদলালাম?
sudo git commit -am "Add extension 1003"
sudo git checkout -- pjsip.conf    # ভুল হলে শেষ commit-এ ফেরত
```

⚠️ এখানে password আছে, তাই **কখনো public repository-তে push নয়**।

---

## 3.8 Troubleshooting

| লক্ষণ | কারণ ও সমাধান |
|---|---|
| Reload দিলাম, বদল হলো না | ভুল file edit করেছেন? `core show settings` দিয়ে config directory দেখুন; file permission দেখুন (`sudo -u asterisk cat file`) |
| `No such command 'pjsip ...'` | `chan_pjsip`/`res_pjsip` load হয়নি: `module show like pjsip` |
| `Unable to load module ... undefined symbol` | পুরনো version-এর `.so` পড়ে আছে; modules folder সরিয়ে আবার `make install` |
| CLI-তে কিছুই ভাসে না | `core set verbose 3`; `logger.conf`-এ `console` লাইনে `verbose` আছে তো? |

---

## ✅ Checkpoint

- [ ] `asterisk -rvvv` আর `asterisk -rx` কখন কোনটা
- [ ] Template `(!)` দিয়ে config ছোট করা
- [ ] কোন বদলে reload, কোনটায় restart
- [ ] `core show application` দিয়ে নিজে help পড়া

## 🧪 Practice

1. `core show application Dial` পড়ে `t`, `T`, `m`, `g` option-এর মানে খাতায় লিখুন।
2. `ep` ও `ch` alias বানান।
3. `/etc/asterisk`-কে git repo বানিয়ে একটা ইচ্ছাকৃত ভুল করুন, তারপর `git checkout` দিয়ে ফেরান।
4. `module unload app_milliwatt.so`, তারপর `load` করে Status দেখুন।

---

[⬅ পূর্ববর্তী: Lab তৈরি ও Asterisk Installation](02-lab-and-installation.md) | [Course home](README.md) | [পরবর্তী: SIP ও RTP: শূন্য থেকে গভীরে ➡](04-sip-and-rtp-fundamentals.md)
