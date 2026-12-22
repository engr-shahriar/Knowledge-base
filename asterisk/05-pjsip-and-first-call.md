# Module 05: PJSIP: প্রথম Extension ও প্রথম Call

[⬅ পূর্ববর্তী: SIP ও RTP: শূন্য থেকে গভীরে](04-sip-and-rtp-fundamentals.md) | [Course home](README.md) | [পরবর্তী: Dialplan: Asterisk-এর মগজ ➡](06-dialplan-basics.md)

**Level:** Beginner · **সময়:** ২–৩ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 5.1 PJSIP-এর চিন্তাধারা: এক ফোন, তিন টুকরা

পুরনো chan_sip-এ এক ফোনের সবকিছু এক section-এ থাকত। PJSIP-এ দায়িত্ব ভাগ করা:

```
            ┌─────────────┐
            │  endpoint   │  আচরণ: context, codec, NAT, encryption
            │   [1001]    │
            └──┬───────┬──┘
        auth=  │       │ aors=
         ┌─────▼──┐ ┌──▼─────┐
         │  auth  │ │  aor   │
         │ [1001] │ │ [1001] │
         └────────┘ └────────┘
       username/     ফোনটা এখন
       password      কোথায় (contact)

            transport: Asterisk কোন port-এ কান পাতে
```

| Object | উপমা | উদাহরণ |
|---|---|---|
| **transport** | অফিসের দরজা | UDP 5060 |
| **endpoint** | কর্মচারীর ফাইল | কোন বিভাগ, কী অনুমতি |
| **auth** | পরিচয়পত্র | username, password |
| **aor** (Address of Record) | এখন কোথায় বসে আছে | `sip:1001@192.168.10.21:5060` |

AOR আলাদা কেন? একই ১০০১ desk phone, mobile, laptop তিন জায়গায় register হতে পারে: এক aor-এ তিন contact।

---

## 5.2 প্রথম `pjsip.conf`

```ini
[global]
type=global
user_agent=MyPBX                ; version লুকান, hacker-কে তথ্য দেবেন না

[transport-udp]
type=transport
protocol=udp
bind=0.0.0.0:5060

;======== Template ========
[phone](!)
type=endpoint
context=internal                ; ⭐ এই ফোনের call কোন dialplan-এ ঢুকবে
disallow=all                    ; আগে সব codec বাদ
allow=alaw,ulaw,g722            ; তারপর এগুলো, পছন্দের ক্রমে
direct_media=no                 ; কণ্ঠ সবসময় Asterisk হয়ে যাবে
rtp_symmetric=yes               ; যেখান থেকে RTP আসে সেখানেই ফেরত (NAT)
force_rport=yes                 ; যেখান থেকে SIP আসে সেখানেই ফেরত (NAT)
rewrite_contact=yes             ; Contact-এ আসল IP:port বসাও (NAT)
dtmf_mode=rfc4733

[phone-auth](!)
type=auth
auth_type=digest

[phone-aor](!)
type=aor
max_contacts=2                  ; সর্বোচ্চ ২ device
remove_existing=yes             ; নতুন এলে পুরনো contact সরাও
qualify_frequency=60            ; প্রতি ৬০ সেকেন্ডে OPTIONS দিয়ে খোঁজ

;======== 1001 ========
[1001](phone)
auth=1001
aors=1001
callerid=Rahim <1001>
[1001](phone-auth)
username=1001
password=Kx7!mQ2vRt9pLw
[1001](phone-aor)

;======== 1002 ========
[1002](phone)
auth=1002
aors=1002
callerid=Karim <1002>
[1002](phone-auth)
username=1002
password=Zp4#nB8sWe3hYd
[1002](phone-aor)
```

⚠️ তিনটা সাধারণ ভুল:
1. **aor section-এর নাম ও register username এক হতে হবে।** ফোন `1001` হিসেবে register করলে `[1001] type=aor` লাগবে।
2. Endpoint-এ `aors=` (শেষে s), section-এ `type=aor` (s ছাড়া)।
3. পুরনো tutorial-এ `auth_type=userpass` লেখা। Asterisk 22-এ সঠিক নাম `digest`; `userpass` এখনও চলে, তবে deprecated।

> 💡 শক্ত password: `openssl rand -base64 15`। `1001/1001` ধরনের password কয়েক মিনিটেই ভাঙে।

---

## 5.3 ছোট্ট dialplan

`/etc/asterisk/extensions.conf`:

```ini
[general]
static=yes
writeprotect=yes

[internal]
exten => _10XX,1,NoOp(Call from ${CALLERID(num)} to ${EXTEN})
 same => n,Dial(PJSIP/${EXTEN},25)
 same => n,Hangup()

exten => 600,1,Answer()          ; Echo test: নিজের কথা নিজে শুনুন
 same => n,Playback(demo-echotest)
 same => n,Echo()
 same => n,Hangup()
```

`_10XX`-এর মানে ১০ দিয়ে শুরু যেকোনো ৪ অঙ্ক। পুরো ব্যাখ্যা পরের module-এ।

```bash
sudo asterisk -rx "pjsip reload"
sudo asterisk -rx "dialplan reload"
sudo asterisk -rx "pjsip show endpoints"
```

⚠️ Transport নতুন যোগ করলে `reload` যথেষ্ট নয়: `sudo systemctl restart asterisk`।

---

## 5.4 Softphone বসানো

| Field | মান |
|---|---|
| Username / Account name | `1001` |
| Password | `Kx7!mQ2vRt9pLw` |
| Domain / SIP server | `192.168.10.10` |
| Transport | UDP |

Register হলে:

```
CLI> pjsip show contacts

  Contact:  <Aor/ContactUri..............................> <Hash....> <Status> <RTT(ms)..>
==========================================================================================
  Contact:  1001/sip:1001@192.168.10.21:5060              4349601970 Avail         0.570
```

| Column | মানে |
|---|---|
| `Aor/ContactUri` | কোন aor, কোন ঠিকানা |
| `Status` | `Avail` = OPTIONS-এর উত্তর দিচ্ছে; `Unavail` = দিচ্ছে না; `NonQual` = qualify বন্ধ/এখনও হয়নি |
| `RTT` | যাওয়া-আসার সময় ms-এ |

### Endpoint-এর State

| State | মানে |
|---|---|
| `Unavailable` | কোনো contact register নেই |
| `Not in use` | প্রস্তুত, কথা বলছে না ✅ |
| `In use` | Call-এ |
| `Ringing` | বাজছে |

---

## 5.5 প্রথম call ও CLI পড়া ⭐

`sudo asterisk -rvvv` খুলে রেখে ১০০১ থেকে ১০০২-এ call দিন:

```
-- Executing [1002@internal:1] NoOp("PJSIP/1001-00000001", "Call from 1001 to 1002") in new stack
-- Executing [1002@internal:2] Dial("PJSIP/1001-00000001", "PJSIP/1002,25") in new stack
-- Called PJSIP/1002
-- PJSIP/1002-00000002 is ringing
-- PJSIP/1002-00000002 answered PJSIP/1001-00000001
-- Channel PJSIP/1002-00000002 joined 'simple_bridge' basic-bridge <...>
-- Channel PJSIP/1001-00000001 joined 'simple_bridge' basic-bridge <...>
```

`[1002@internal:2]` = **extension** `1002` @ **context** `internal` : **priority** `2`। কোন লাইন চলছে ঠিক জানা যায়।

---

## 5.6 কাজ না করলে: ৬ ধাপের পরীক্ষা

| ধাপ | Command | কী দেখবেন |
|---|---|---|
| ১ | `pjsip show transports` | UDP 5060 আছে? |
| ২ | `pjsip show endpoint 1001` | Config load হয়েছে? না থাকলে বানান/section ভুল |
| ৩ | `sudo ss -lunp \| grep 5060` | OS সত্যিই শুনছে? |
| ৪ | `sudo tcpdump -ni any udp port 5060` | ফোনের packet আসছে? না এলে firewall/IP |
| ৫ | `pjsip set logger on` | কী উত্তর যাচ্ছে? |
| ৬ | `tail -f /var/log/asterisk/messages.log` | কারণ |

Log-এর তিন সাধারণ বার্তা (আসল Asterisk 22 থেকে):

```
Request 'REGISTER' from '<sip:9999@...>' failed for '192.168.10.21:5060' (callid: ...) - No matching endpoint found
Request 'REGISTER' from '<sip:1001@...>' failed for '192.168.10.21:5060' (callid: ...) - Failed to authenticate
Unable to create channel of type 'PJSIP' (cause 3 - No route to destination)
```

| বার্তা | মানে | সমাধান |
|---|---|---|
| `No matching endpoint found` | এই নামে endpoint নেই | নাম/reload দেখুন |
| `Failed to authenticate` | Password বা username ভুল | auth section মেলান |
| `cause 3 - No route to destination` | যাকে call, সে register নেই | `pjsip show contacts` |

---

## ✅ Checkpoint

- [ ] transport, endpoint, auth, aor কার কী কাজ
- [ ] Template দিয়ে নতুন extension ৮ লাইনে যোগ করা
- [ ] CLI-তে `[exten@context:priority]` পড়া
- [ ] Register না হলে ৬ ধাপ

## 🧪 Practice

1. ১০০১ ও ১০০২ register করে call করুন, `600`-এ echo test করুন।
2. ১০০৩ যোগ করুন, শুধু template ব্যবহার করে।
3. ইচ্ছা করে ভুল password দিন। Log-এ বার্তাটা খুঁজে বের করুন।
4. ১০০২-এর softphone বন্ধ করে call দিন। কোন cause আসে?
5. একই ১০০১ দুই device-এ register করুন, তারপর ১০০২ থেকে call দিন। শুধু একটা বাজলে কেন? (উত্তর: `Dial(PJSIP/1001)` একটাই contact ধরে; সব বাজাতে `Dial(${PJSIP_DIAL_CONTACTS(1001)})`, [Module 07](07-dialplan-advanced.md)।)

---

[⬅ পূর্ববর্তী: SIP ও RTP: শূন্য থেকে গভীরে](04-sip-and-rtp-fundamentals.md) | [Course home](README.md) | [পরবর্তী: Dialplan: Asterisk-এর মগজ ➡](06-dialplan-basics.md)
