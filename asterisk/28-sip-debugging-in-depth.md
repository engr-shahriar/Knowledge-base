# Module 28: SIP Debugging গভীরভাবে ⭐

[⬅ পূর্ববর্তী: Remote Logging: rsyslog (TLS) ও Grafana Loki](27-remote-logging.md) | [Course home](README.md) | [পরবর্তী: sngrep (প্রতিদিনের সেরা বন্ধু) ➡](29-sngrep.md)

**Level:** Expert · **সময়:** ৫–৬ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 28.1 ডাক্তারের মতো ভাবুন

তাড়াহুড়ো করে config বদলাবেন না। ক্রম:

```
১. অভিযোগ স্পষ্ট করুন → কে, কাকে, কখন, কী হলো, সবসময় নাকি মাঝে মাঝে?
২. কোন অংশে?         → Registration | Call তৈরি (SIP) | কণ্ঠ (RTP) | শেষ হওয়া
৩. SIP message দেখুন  → কে শেষ কথা বলেছে? কোন code?
৪. একটা অনুমান, একটা বদল, আবার test
৫. ঠিক হলে লিখে রাখুন
```

| অভিযোগ | অংশ | প্রথম হাতিয়ার |
|---|---|---|
| "ফোন offline" | Registration | `pjsip show contacts`, SIP logger |
| "Call যায় না" | SIP signaling | SIP logger / sngrep |
| "রিং হয়, কথা নেই" | RTP | `rtp set debug`, `pjsip show channelstats` |
| "৩০ সেকেন্ডে কাটে" | ACK / session timer | SIP logger |

---

## 28.2 PJSIP logger ⭐

```
*CLI> pjsip set logger on                       ; সব SIP message দেখাও
*CLI> pjsip set logger host 203.0.113.10        ; শুধু এই IP
*CLI> pjsip set logger add 192.168.10.51        ; আরেকটা IP যোগ
*CLI> pjsip set logger method INVITE            ; শুধু INVITE transaction
*CLI> pjsip set logger methodadd REGISTER       ; REGISTER-ও
*CLI> pjsip set logger verbose off              ; message দেখিও না (pcap-এর সঙ্গে কাজে লাগে)
*CLI> pjsip set logger pcap /tmp/case1.pcap     ; ⭐ file-এ রাখো, Wireshark-এ খোলো
*CLI> pjsip set logger off
```

⭐ **`pcap` কেন অসাধারণ:** TLS/WSS call-এ tcpdump শুধু হিজিবিজি দেখে। Asterisk নিজে খোলা message-টাই pcap-এ লেখে।

দেখতে কেমন:

```
<--- Received SIP request (412 bytes) from UDP:192.168.10.51:5060 --->
INVITE sip:1002@192.168.10.10 SIP/2.0
...
<--- Transmitting SIP response (480 bytes) to UDP:192.168.10.51:5060 --->
SIP/2.0 401 Unauthorized
```

`Received` = এসেছে, `Transmitting` = Asterisk পাঠিয়েছে। **প্রথম পরীক্ষা:** শুধু Transmitting দেখলে, কোনো Received নেই → উত্তর আসছে না → network/firewall।

স্থায়ীভাবে চালু (`pjsip.conf`): `[global]`-এ `debug=203.0.113.10` বা `yes`।

---

## 28.3 PJSIP history: memory-তে ধরে রাখা

Console-এ বন্যা না বইয়ে পরে খোঁজা:

```
*CLI> pjsip set history on
   ... call করুন ...
*CLI> pjsip show history
No.   Timestamp  (Dir) Address                  SIP Message
===== ========== ============================== ===================================
00000 1797904063 * <== 127.0.0.1:5081           INVITE sip:600@127.0.0.1:5060 SIP/2.0
00001 1797904063 * ==> 127.0.0.1:5081           SIP/2.0 401 Unauthorized
00002 1797904063 * <== 127.0.0.1:5081           ACK sip:600@127.0.0.1:5060 SIP/2.0
00003 1797904063 * <== 127.0.0.1:5081           INVITE sip:600@127.0.0.1:5060 SIP/2.0
00004 1797904063 * ==> 127.0.0.1:5081           SIP/2.0 100 Trying
00005 1797904063 * ==> 127.0.0.1:5081           SIP/2.0 200 OK
00006 1797904063 * <== 127.0.0.1:5081           ACK sip:127.0.0.1:5060 SIP/2.0
*CLI> pjsip show history entry 0                 ; পুরো message
*CLI> pjsip show history where sip.msg.request.method = "INVITE"
*CLI> pjsip show history where number > 5 and addr = "192.168.0.3:5060"
*CLI> pjsip set history clear
*CLI> pjsip set history off
```

`<==` এসেছে, `==>` গেছে। এই তালিকা উপর থেকে পড়লেই call-এর গল্প।

⚠️ Memory খায়; কাজ শেষে `clear` ও `off`।

---

## 28.4 এক INVITE পড়া: কোথায় চোখ রাখবেন

```
INVITE sip:01711223344@203.0.113.10 SIP/2.0        ← ① Request-URI: নম্বরের format ঠিক?
Via: SIP/2.0/UDP 192.168.10.10:5060;rport;branch=… ← ② private IP? NAT সমস্যা
From: "Office" <sip:8801700000000@203.0.113.10>    ← ③ provider এই নম্বর মানে?
To: <sip:01711223344@203.0.113.10>
Contact: <sip:asterisk@192.168.10.10:5060>         ← ④ ⭐ private হলে ACK/BYE হারাবে
Call-ID: 8a3f…                                     ← ⑤ এক call-এর পরিচয়
CSeq: 102 INVITE                                   ← ⑥ একই CSeq বারবার = retransmission
...
c=IN IP4 192.168.10.10                             ← ⑦ ⭐ private হলে one-way audio
m=audio 14522 RTP/AVP 8 0 101                      ← ⑧ RTP port ও codec
a=sendrecv                                         ← ⑨ sendonly/inactive = hold
```

**৮০% trunk সমস্যা ①③④⑦-এ।** ④ আর ⑦-এ private IP দেখলে transport-এ `external_signaling_address`, `external_media_address`, `local_net` ([Module 10](10-nat-codec-and-audio-quality.md))।

---

## 28.5 কে শেষ কথা বলেছে

| দৃশ্য | মানে | করণীয় |
|---|---|---|
| INVITE → (কিছু নেই) → INVITE → INVITE | পৌঁছায়নি বা উত্তর আসতে পারছে না | Firewall, IP, `tcpdump` |
| INVITE → 401 → ACK → (থামল) | ফোন password পাঠাল না | ফোনের auth username |
| INVITE → 401 → INVITE → 401 | Password ভুল | auth section |
| INVITE → 401 → INVITE → 403 | চেনা কিন্তু অনুমতি নেই | ACL, provider নীতি |
| 200 OK → 200 OK → 200 OK … → BYE (৩২ s) ⭐ | **ACK আসছে না** | Contact-এ private IP, SIP ALG |
| 200 OK → ACK → BYE সঙ্গে সঙ্গে | Codec/SRTP, বা dialplan শেষ | `full.log`-এ call-id |
| BYE → 481 | অন্য পাশ dialog ভুলে গেছে | Restart হয়েছে? Proxy? |

### ৩২ সেকেন্ডের রহস্য

UDP-তে 200 OK হারাতে পারে, তাই Asterisk ACK না পেলে ০.৫, ১, ২, ৪, ৪… সেকেন্ড পর আবার পাঠায়। T1 × 64 = ৫০০ ms × ৬৪ = **৩২ সেকেন্ড** পর হাল ছেড়ে BYE। তাই "৩০ সেকেন্ডে কাটে" শুনলেই ACK খুঁজুন।

১৫ বা ৩০ **মিনিটে** কাটলে: session timer (`timers=no` দিয়ে পরীক্ষা) বা firewall-এর UDP timeout।

---

## 28.6 SIP Response code: কারণ ও সমাধান ⭐

### 1xx, 2xx, 3xx

| Code | মানে | মন্তব্য |
|---|---|---|
| 100 Trying | পেয়েছি, দেখছি | না এলে network |
| 180 Ringing | রিং হচ্ছে | Caller নিজে রিং বানায় |
| 183 Session Progress | Early media | Provider-এর ঘোষণা শোনা যায়; one-way হলে NAT |
| 200 OK | গৃহীত | ACK এলো কিনা দেখুন |
| 302 Moved | অন্য নম্বরে যাও | ফোনে forward চালু |

### 4xx: "তোমার request-এ সমস্যা"

| Code | সাধারণ কারণ | সমাধান |
|---|---|---|
| **401 / 407** | Login চাইছে (প্রথমবার স্বাভাবিক) | বারবার হলে username/password/realm |
| **403 Forbidden** | IP allow নেই, balance নেই, caller ID মানা নয়, ACL | Provider-কে Call-ID দিন; `fromuser`/`from_user`, ACL |
| **404 Not Found** | নম্বর বা extension নেই | `dialplan show <ext>@<context>`; নম্বর format |
| **405** | এই method মানি না | যেমন PUBLISH; module load |
| **407** | Proxy login চায় | `outbound_auth` |
| **408 Timeout** | উত্তর নেই | Network; qualify |
| **415** | Content-Type মানি না | |
| **420 Bad Extension** | `Require:` header মানি না | `100rel=no`, `timers=no` |
| **422** | Session timer খুব ছোট | `timers_min_se` |
| **423 Interval Too Brief** | Register-এর মেয়াদ খুব ছোট | `expiration` বাড়ান; AOR-এর `minimum_expiration` |
| **480 Temporarily Unavailable** | Registered নয়, DND | `pjsip show contacts` |
| **481** | এই call চিনি না | Restart, ভুল Contact |
| **482 Loop** | Call ঘুরে নিজের কাছে | Dialplan / trunk loop |
| **483 Too Many Hops** | একই, বহু ঘুরে | |
| **484 Address Incomplete** | নম্বর অসম্পূর্ণ | ফোনের digit map |
| **486 Busy** | ব্যস্ত, DND, `device_state_busy_at` | |
| **487 Request Terminated** | Caller আগেই কেটেছে | স্বাভাবিক |
| **488 Not Acceptable Here** ⭐ | Codec মেলে না, বা SRTP এক পাশে | `allow=`, `media_encryption` |
| **491 Request Pending** | দুজন একসাথে re-INVITE | সাধারণত নিজে ঠিক হয় |

### 5xx, 6xx: "আমার সমস্যা"

| Code | কারণ | সমাধান |
|---|---|---|
| **500** | অপর server-এর ভেতরের ভুল | Provider; নিজের হলে `full.log` |
| **501** | Method বানানো নেই | |
| **502** | Gateway-র পেছনে ভাঙা | Provider |
| **503 Service Unavailable** ⭐ | Provider-এর channel শেষ, overload, trunk down | Failover trunk; `pjsip show registrations` |
| **504** | Provider-এর পেছনে timeout | |
| **600 / 603** | সবখানে ব্যস্ত / প্রত্যাখ্যান | 603 = কেউ Reject চাপল |
| **604 / 606** | কোথাও নেই / media মেলে না | |

---

## 28.7 Q.850 cause: Asterisk কীভাবে অনুবাদ করে ⭐

SIP code Asterisk-এর ভেতরে `HANGUPCAUSE` নম্বরে বদলায় (নিচের সারণি Asterisk 22-এর `res_pjsip.c` থেকে):

| SIP code | HANGUPCAUSE | নাম |
|---|---|---|
| 404, 485, 604 | **1** | Unallocated number |
| 420 | **3** | No route to destination |
| (স্বাভাবিক BYE) | **16** | Normal clearing |
| 486, 600 | **17** | User busy |
| 408 | **18** | No user response |
| 480, 483 | **19** | No answer |
| 401, 403, 407, 603 | **21** | Call rejected |
| 410 | **22** | Number changed |
| 302 | **23** | Redirected |
| 502 | **27** | Destination out of order |
| 484 | **28** | Invalid number format |
| 501 | **29** | Facility rejected |
| 503 ও অজানা 5xx | **34** | Congestion / circuit নেই |
| 500 | **38** | Network out of order |
| 409 | **41** | Temporary failure |
| 488, 606 | **58** | Bearer capability নেই (codec) |
| 504 | **102** | Timer expiry |
| 487, 481, 482, অজানা 4xx | **127** | Interworking |

উল্টো দিকে `Hangup(21)` দিলে caller পায় 403, `Hangup(1)` → 404, `Hangup(17)` → 486, `Hangup(34)` → 503, `Hangup(58)` → 488 (call answer হওয়ার আগে)।

```ini
 same => n,Dial(PJSIP/${EXTEN}@itsp-a,45)
 same => n,NoOp(${DIALSTATUS} cause=${HANGUPCAUSE} sip=${HANGUPCAUSE(${HANGUPCAUSE_KEYS()},tech)})
```

`HANGUPCAUSE(<channel>,tech)` আসল SIP code দেয়, যেমন `SIP 503 Service Unavailable`। Provider-এর সঙ্গে কথা বলার সময় এটাই দরকার।

---

## 28.8 Registration debug

```
*CLI> pjsip show contacts             ; Avail / Unavail / NonQual
*CLI> pjsip show registrations        ; আমরা provider-এ: Registered / Rejected / Unregistered
*CLI> pjsip send register itsp-a      ; ⭐ অপেক্ষা না করে এখনই
*CLI> pjsip send unregister itsp-a
*CLI> pjsip qualify 1001              ; এখনই OPTIONS পাঠাও
```

| Log | মানে |
|---|---|
| `No matching endpoint found` | Username/IP কোনো endpoint-এ মেলেনি |
| `Failed to authenticate` | Password ভুল |
| `Registration attempt from endpoint ... will exceed max contacts of 1` | `max_contacts` ভরা, `remove_existing=yes` নেই |
| `Fatal response '403'` (registration) | Provider চিরতরে মানা করেছে, আর চেষ্টা করবে না। কারণ ঠিক করে `pjsip send register` |
| `There were no auth ids available` | `outbound_auth` নেই |

### Endpoint চেনা যাচ্ছে না

PJSIP ক্রমে খোঁজে: IP (`identify`) → username (`From`) → anonymous।

```
*CLI> pjsip show identifies               ; কোন IP কোন endpoint
*CLI> pjsip show identifiers              ; কোন পদ্ধতি, কোন ক্রমে
*CLI> pjsip show unidentified_requests    ; ⭐ অচেনা IP-র তালিকা
```

Trunk-এর incoming call-এ 401 গেলে প্রায় সবসময় `identify`-এ provider-এর নতুন IP নেই।

---

## 28.9 গভীরে: pjproject ও module debug

```
*CLI> pjproject set log level 4            ; নিচের PJSIP library-র কথা (0–6)
*CLI> pjproject set log level default
*CLI> core set debug 3 res_pjsip_session.so
*CLI> core set debug 3 res_pjsip_sdp_rtp.so       ; codec/SDP
*CLI> core set debug 3 res_pjsip_endpoint_identifier_ip.so
*CLI> pjsip show scheduled_tasks
*CLI> pjsip show channel PJSIP/1001-0000000c
```

⚠️ pjproject-এর log debug level-এ আসে, তাই `core set debug` ও কোনো file-এ `debug` level লাগবে ([Module 26](26-logging-in-depth.md)-এর নিরাপদ debug session)।

ভাঙা SIP message এলে:
`Dropping 525 bytes packet from UDP ... PJSIP syntax error exception when parsing '1001' header on line 8` → পাঠানো পাশের দোষ, ৮ নম্বর লাইন দেখুন।

---

## 28.10 RTP debug

```
*CLI> rtp set debug on                     ; প্রতি packet
*CLI> rtp set debug ip 192.168.10.51       ; শুধু এই IP
*CLI> rtcp set debug on
*CLI> pjsip show channelstats              ; ⭐ loss, jitter, RTT সব call-এর
```

```
Sent RTP packet to      192.168.10.51:11800 (type 08, seq 1234, ts 160, len 160)
Got  RTP packet from    192.168.10.51:11800 (type 08, seq 5678, ts 160, len 160)
```

| দেখলেন | মানে |
|---|---|
| Sent আছে, Got নেই | ওদের কণ্ঠ আসছে না: firewall, বা SDP-তে ভুল IP |
| Got আছে, Sent নেই | আমাদের দিকে সমস্যা: bridge, hold, codec |
| দুটোই আছে, তবু নীরব | ভুল codec, SRTP এক পাশে, বা ফোনের mic |
| `Sent ... to 192.168.x.x` অথচ ফোন বাইরে | `rtp_symmetric=yes` দিন |

⚠️ `direct_media=yes` হলে RTP Asterisk দিয়ে যায়ই না, কিছু দেখবেন না। Debug-এর সময় `no` করুন।

---

## 28.11 chan_sip-এর সমতুল্য command

| কাজ | PJSIP | chan_sip (Asterisk ≤ 20) |
|---|---|---|
| সব SIP দেখা | `pjsip set logger on` | `sip set debug on` |
| এক IP | `pjsip set logger host X` | `sip set debug ip X` |
| এক ফোন | (IP দিয়ে) | `sip set debug peer 1001` |
| বন্ধ | `pjsip set logger off` | `sip set debug off` |
| ফোনের তালিকা | `pjsip show endpoints` | `sip show peers` |
| বিস্তারিত | `pjsip show endpoint 1001` | `sip show peer 1001` |
| Trunk registration | `pjsip show registrations` | `sip show registry` |
| চলমান call | `pjsip show channels` | `sip show channels` |
| Call-এর ইতিহাস | `pjsip show history` | `sip set history on` + `sip show history <id>` |
| মান | `pjsip show channelstats` | `sip show channelstats` |
| Reload | `module reload res_pjsip.so` | `sip reload` |

---

## 28.12 তিনটা বাস্তব case

### Case 1: "সকাল থেকে বাইরের call যায় না"

1. `pjsip show registrations` → `Rejected`
2. `pjsip set logger host 203.0.113.10`, `pjsip send register itsp-a` → `403 Forbidden`
3. Header-এ `Warning: "Account suspended"` → bill বাকি। Config-এর দোষ ছিল না!

**শিক্ষা:** Response-এর `Reason:` ও `Warning:` header সবসময় পড়ুন।

### Case 2: "Provider বলে আমরা 401 পাঠাচ্ছি"

1. `pjsip show unidentified_requests` → `203.0.113.77` আসছে
2. `pjsip show identifies` → শুধু `203.0.113.10`
3. Provider নতুন server যোগ করেছে, জানায়নি → `match=203.0.113.77` যোগ, reload

### Case 3: "এক branch-এর call ঠিক ৩২ সেকেন্ডে কাটে"

1. `pjsip show history` → 200 OK সাতবার, ACK নেই
2. 200 OK-র `Contact: <sip:192.168.10.10:5060>` → private IP
3. Transport-এ `external_signaling_address` ছিল, কিন্তু branch-এর subnet ভুলে `local_net`-এ লেখা → সরিয়ে দিলে ঠিক

---

## ✅ Checkpoint

- [ ] Logger শুধু এক IP বা এক method-এ সীমিত করতে পারি
- [ ] TLS call-এর pcap বানাতে পারি
- [ ] "কে শেষ কথা বলেছে" দেখে দিক বলতে পারি
- [ ] 401, 403, 404, 408, 480, 486, 488, 503-এর কারণ মুখস্থ
- [ ] ৩২ সেকেন্ডের কারণ ব্যাখ্যা করতে পারি

## 🧪 Practice

1. ইচ্ছা করে ভুল password, ভুল extension, না-মেলা codec দিন। তিনটার SIP code ও log মিলিয়ে নিন।
2. `pjsip set logger pcap` দিয়ে TLS call ধরে Wireshark-এ Flow Graph দেখুন।
3. একটা endpoint-এর AOR-এ `max_contacts=1`, `remove_existing=no` দিয়ে দুই ফোন register করে log দেখুন।

---

[⬅ পূর্ববর্তী: Remote Logging: rsyslog (TLS) ও Grafana Loki](27-remote-logging.md) | [Course home](README.md) | [পরবর্তী: sngrep (প্রতিদিনের সেরা বন্ধু) ➡](29-sngrep.md)
