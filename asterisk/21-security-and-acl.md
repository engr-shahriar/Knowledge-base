# Module 21: Security ও ACL in Depth

[⬅ পূর্ববর্তী: AI Voice ও Media Streaming: WebSocket, AudioSocket, External Media](20-ai-voice-and-media-streaming.md) | [Course home](README.md) | [পরবর্তী: Firewall ও fail2ban ➡](22-firewall-and-fail2ban.md)

**Level:** Expert · **সময়:** ৪ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 21.1 আক্রমণ দেখতে কেমন

Port 5060 internet-এ খুললে কয়েক মিনিটেই `friendly-scanner`, `sipvicious`, `pplsip` আসে।

```
১. Scan          OPTIONS পাঠিয়ে SIP server খোঁজা
২. Enumerate     100, 101, 1001... কোন extension আছে
৩. Brute force   1001/1001, 1001/1234...
৪. Toll fraud    রাত ২টায় প্রিমিয়াম international নম্বরে ৩০টা একসাথে call
```

এক রাতে লাখ টাকার bill বাস্তব ঘটনা, আর provider সাধারণত মাফ করে না।

### প্রতিরক্ষার স্তর (একটাই যথেষ্ট নয়)

```
[ Firewall/VPN ] → [ fail2ban ] → [ SIP ACL ] → [ শক্ত password/TLS ] → [ Dialplan সীমা ] → [ Provider-এ খরচের সীমা ] → [ Alert ]
```

---

## 21.2 ACL-এর নিয়ম ⭐⭐ (সবাই এখানে ভুল করে)

iptables-এ **প্রথম** মেলা rule জেতে। **Asterisk ACL-এ উল্টো: শেষ মেলা rule জেতে।**

```ini
deny=0.0.0.0/0.0.0.0             ; সবাই নিষেধ
permit=192.168.10.0/24           ; তবে এরা চলবে
```

`192.168.10.5` এলে: ১ম লাইন মেলে (deny), ২য় লাইনও মেলে (permit) → শেষেরটা জেতে → **অনুমতি**।
`8.8.8.8` এলে: শুধু ১ম মেলে → **নিষেধ**।

| ভুল | ফল |
|---|---|
| ক্রম উল্টো (`permit` আগে, `deny all` পরে) | **সবাই** নিষেধ |
| শুধু `permit=192.168.10.0/24` (deny নেই) | **সবাই অনুমোদিত!** কিছু না মিললে default = permit ⚠️ |
| `/24`-এর বদলে `/2` | প্রায় এক-চতুর্থাংশ internet |

সংক্ষিপ্ত রূপ: `permit=10.0.0.0/8,!10.5.0.0/16` (`!` = উল্টো)।

---

## 21.3 Named ACL (`acl.conf`)

```ini
[office]
deny=0.0.0.0/0.0.0.0
deny=::/0                         ; ⭐ IPv6 ভুলবেন না
permit=127.0.0.1/32
permit=192.168.10.0/24
permit=10.8.0.0/24                ; VPN

[itsp]
deny=0.0.0.0/0.0.0.0
deny=::/0
permit=203.0.113.10/32
permit=203.0.113.11/32
```

```
CLI> module reload acl
CLI> acl show
CLI> acl show office
ACL: office
---------------------------------------------
  0:  deny - 0.0.0.0/0.0.0.0
  1: allow - 127.0.0.1/255.255.255.255
  2: allow - 192.168.10.0/255.255.255.0
```

একাধিক ACL দিলে (`acl=office,vpn`) **সবগুলোতে পাস** করতে হয় (AND), যেকোনো একটাতে নয়! "office অথবা vpn" চাইলে একটা ACL-এই দুটো permit লিখুন।

---

## 21.4 কোথায় কোথায় ACL বসে ⭐

| জায়গা | Config | কী ঠেকায় |
|---|---|---|
| **সব SIP** | `pjsip.conf` → `type=acl` | Auth-এর **আগেই**, সবচেয়ে শক্ত |
| **এক endpoint** | endpoint-এ `acl=` / `deny`/`permit` | ১০০১ শুধু অফিস থেকে |
| **Contact** | endpoint-এ `contact_acl=` | Contact header-এর IP |
| **AMI user** | `manager.conf` | [Module 18](18-ami.md) |
| **ARI user** | `ari.conf`-এ `permit/deny` | [Module 19](19-ari.md) |
| **HTTP path** | `http.conf` → `[/ari] type=restriction` | `/ari`, `/metrics`, `/ws` আলাদা |
| **RTP ICE/STUN** | `rtp.conf` → `ice_deny`, `stun_deny` | কোন IP বিজ্ঞাপন হবে |
| **chan_sip** | peer-এ `deny/permit`, `contactdeny` | পুরনো system |

```ini
; pjsip.conf
[acl-global]
type=acl
acl=office-and-itsp              ; ফোন ও trunk সবার IP এখানে থাকতে হবে

[1001](phone)
acl=office                       ; বাড়তি: ১০০১ শুধু অফিস থেকে
```

⚠️ `type=acl` সব SIP-এ লাগে, **trunk-সহ**। Provider-এর IP ভুলে গেলে incoming বন্ধ।

### ACL-এ আটকালে কী দেখবেন (আসল log)

```
NOTICE  acl.c: SIP ACL: Rejecting '127.0.0.2' due to a failure to pass ACL 'office'
WARNING res_pjsip_acl.c: Incoming SIP message from 127.0.0.2:5093 did not pass ACL test
```

অপর পক্ষ পায় `403 Forbidden`।

### ACL-এর Troubleshooting ধাপ

1. `acl show NAME`: ক্রম ঠিক? deny আগে?
2. Log-এ `Rejecting 'IP'`: IP-টা কি আপনি যা ভেবেছেন সেটাই? NAT-এর পেছন থেকে public IP আসে।
3. `config show help res_pjsip acl`
4. Reload করেছেন? `module reload acl` + `module reload res_pjsip.so`।
5. একাধিক ACL কি AND হয়ে সবাইকে আটকাচ্ছে?

---

## 21.5 SIP hardening checklist

```ini
[global]
type=global
user_agent=PBX                               ; version লুকান
endpoint_identifier_order=ip,username        ; anonymous বাদ
unidentified_request_count=5                 ; অচেনা থেকে ৫টা
unidentified_request_period=5                ;   ৫ সেকেন্ডে হলে security event
```

| ✔ | নিয়ম |
|---|---|
| ☐ | Password ≥ ১৬ অক্ষর, এলোমেলো; username ≠ extension হলে আরও ভালো (`auth_username` দিয়ে) |
| ☐ | `[anonymous]` endpoint নেই |
| ☐ | `modules.conf`-এ অদরকারি `noload` (`chan_iax2`, `chan_unistim`, `pbx_dundi`, `res_phoneprov`...) |
| ☐ | AMI/ARI/HTTP শুধু `127.0.0.1` |
| ☐ | Asterisk root নয় |
| ☐ | `asterisk.conf`: `live_dangerously=no` (default): AMI/ARI থেকে `SHELL()`-এর মতো function বন্ধ |
| ☐ | `/etc/asterisk` `o-rwx` |
| ☐ | Security release-এর mailing list-এ subscribe; মাসে একবার update |
| ☐ | ফোনের web admin password বদলানো |

দূরের ফোনের জন্য সেরা সমাধান: 5060 না খুলে **WireGuard/VPN**, বা TLS + SRTP + fail2ban।

---

## 21.6 Dialplan-এর security

```ini
; ১. Injection
Set(N=${FILTER(0-9+,${EXTEN})})           ; ⭐ বাইরের data ছেঁকে নিন

; ২. একজনের একসাথে call-এর সীমা
Set(GROUP(user)=${CHANNEL(endpoint)})
GotoIf($[${GROUP_COUNT(${CHANNEL(endpoint)}@user)} > 2]?limit)

; ৩. সর্বোচ্চ সময়: ৬০ মিনিট, ১ মিনিট বাকি থাকতে সতর্ক
Dial(PJSIP/${N}@itsp-a,45,L(3600000:60000))

; ৪. অফিসের বাইরে international বন্ধ
GotoIfTime(9:00-18:00,sun-thu,*,*?ok:closed)
```

- `from-trunk` → outgoing context: **কখনো নয়**
- Trunk-এর caller-কে `T` transfer নয়
- DISA এড়ান; লাগলে PIN + ACL + সময়সীমা
- **Provider-এর panel-এ দৈনিক খরচের সীমা দিন।** সব ব্যর্থ হলে এটাই শেষ ভরসা।

---

## 21.7 Security log পড়া ⭐

`logger.conf`: `security.log => security`

```
SecurityEvent="InvalidAccountID",...,AccountID="9999",...,RemoteAddress="IPV4/UDP/127.0.0.1/5092"
SecurityEvent="ChallengeResponseFailed",...,AccountID="1001",...,RemoteAddress="IPV4/UDP/127.0.0.1/5091",...
SecurityEvent="SuccessfulAuth",...,AccountID="1001",...
```

| Event | মানে |
|---|---|
| `ChallengeSent` | 401 পাঠানো হয়েছে (স্বাভাবিক) |
| `SuccessfulAuth` | ঢুকেছে |
| `ChallengeResponseFailed` | Password ভুল |
| `InvalidAccountID` | এই user নেই → scanner |
| `InvalidPassword` | AMI/ARI password ভুল |
| `FailedACL` | ACL-এ আটকেছে (AMI ইত্যাদি) |

সবচেয়ে সক্রিয় আক্রমণকারী:

```bash
grep -E 'InvalidAccountID|ChallengeResponseFailed' /var/log/asterisk/security.log \
 | grep -oP 'RemoteAddress="[^/]+/[^/]+/\K[^/]+' | sort | uniq -c | sort -rn | head
```

| অংশ | কাজ |
|---|---|
| `grep -oP '...\K[^/]+'` | শুধু IP বের করো (`\K` = আগেরটুকু ফেলে দাও) |
| `sort \| uniq -c \| sort -rn` | গুনে বেশি থেকে কম |

⭐ আরও জরুরি: ব্যর্থতার পর **সফল** হওয়া IP খুঁজুন। একই IP-তে ৫০টা fail তারপর `SuccessfulAuth` মানে password ভেঙেছে।

---

## 21.8 Fraud ধরার alert

```sql
SELECT src, COUNT(*) n, ROUND(SUM(billsec)/60) mins FROM cdr
WHERE start >= NOW() - INTERVAL 15 MINUTE AND dst LIKE '00%'
GROUP BY src HAVING n > 10 OR mins > 60;
```

প্রতি ৫ মিনিটে চালিয়ে ফল এলে Telegram/SMS/email।

### Hack হলে, প্রথম ১০ মিনিট

1. `channel request hangup all`
2. International route বন্ধ (dialplan comment → reload), দরকারে trunk endpoint সরান
3. আক্রান্ত extension: `pjsip set maintenance on 1001`, password বদল
4. Provider-কে ফোন: call ও খরচ আটকান
5. CDR, `security.log`, `full.log` **copy করে রাখুন** (মুছবেন না)
6. কীভাবে ঢুকল? দুর্বল password / forward / voicemail / AMI / FreePBX web
7. Server-এ ঢুকলে (cron, web shell) পরিষ্কার নয়, **নতুন করে বানান**

---

## 21.9 STIR/SHAKEN এক প্যারায়

আমেরিকা/কানাডায় Caller ID জাল ঠেকাতে call-এ digital signature। Asterisk-এ `stir_shaken.conf` + endpoint-এ `stir_shaken_profile=`। বাংলাদেশে বাধ্যতামূলক নয়; US-এ call পাঠালে provider সাধারণত নিজেই sign করে।

---

## ✅ Checkpoint

- [ ] Asterisk ACL-এ শেষ মেলা জেতে
- [ ] deny ছাড়া permit অর্থহীন
- [ ] একাধিক named ACL = AND
- [ ] ৭ স্তরের প্রতিরক্ষা
- [ ] Hack হলে প্রথম ১০ মিনিট

## 🧪 Practice

1. ১০০২-কে শুধু এক IP থেকে অনুমতি দিন, অন্য IP থেকে চেষ্টা করে log দেখুন।
2. ইচ্ছা করে permit আগে, deny পরে লিখে ফল দেখুন।
3. নিজের lab server-এ (শুধু নিজের!) `svmap`/`svwar` (sipvicious) চালিয়ে `security.log`-এ কেমন দেখায় দেখুন।

---

[⬅ পূর্ববর্তী: AI Voice ও Media Streaming: WebSocket, AudioSocket, External Media](20-ai-voice-and-media-streaming.md) | [Course home](README.md) | [পরবর্তী: Firewall ও fail2ban ➡](22-firewall-and-fail2ban.md)
