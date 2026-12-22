# Module 31: Tool: SIPp দিয়ে Test ও Load Testing

[⬅ পূর্ববর্তী: tcpdump, Wireshark, tshark](30-tcpdump-wireshark-tshark.md) | [Course home](README.md) | [পরবর্তী: Homer 11 ও HEP (SIP-এর CCTV recording) ➡](32-homer-and-hep.md)

**Level:** Expert · **সময়:** ৩–৪ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 31.1 SIPp কী

SIPp হলো নকল ফোনের কারখানা। XML-এ লেখা চিত্রনাট্য (scenario) ধরে শত শত call করে। তিন কাজ:

1. **পরীক্ষা:** upgrade-এর পর call চলে তো?
2. **Load:** এই server কত call নিতে পারে?
3. **অদ্ভুত অবস্থা বানানো:** ACK না পাঠালে কী হয়?

```bash
sudo apt install -y sip-tester       # 🟠 command-এর নাম sipp
sudo dnf install -y sipp             # 🔴 EPEL
```

⚠️ **শুধু নিজের server-এ।** অন্যের বা provider-এর server-এ চালানো আক্রমণ, বেআইনি ও account বন্ধ।

---

## 31.2 প্রথম test

```bash
sipp -sn uas -p 5070                                    # জানালা ১: call ধরে এমন server
sipp -sn uac 127.0.0.1:5070 -m 10 -r 2 -d 3000          # জানালা ২: ১০টা call
```

```
sipp -sn uac  192.168.10.10:5060  -s 600  -m 100  -r 5  -l 50  -d 10000
      │             │               │       │       │     │       └─ প্রতি call ১০,০০০ ms
      │             │               │       │       │     └─ একসাথে সর্বোচ্চ ৫০
      │             │               │       │       └─ সেকেন্ডে ৫টা নতুন call (CPS)
      │             │               │       └─ মোট ১০০ call, তারপর থামো
      │             │               └─ কোন extension
      │             └─ গন্তব্য
      └─ ভেতরের তৈরি scenario "caller"
```

| Option | কাজ |
|---|---|
| `-sf file.xml` | নিজের scenario |
| `-au 1001 -ap Pass` | SIP username, password |
| `-i IP -p port` | নিজের IP, port |
| `-min_rtp_port 7000` | RTP port কোথা থেকে |
| `-inf users.csv` | CSV থেকে তথ্য |
| `-trace_err` ⭐ | অপ্রত্যাশিত উত্তর `*_errors.log`-এ |
| `-trace_stat -fd 5` | প্রতি ৫ s-এ CSV |
| `-trace_screen` | শেষ পর্দা file-এ |
| `-rate_increase 5 -rate_max 50` | ধাপে ধাপে গতি বাড়াও |
| `-aa` | OPTIONS/NOTIFY-র জবাব নিজে দাও |
| `-t t1` / `l1` | TCP / TLS |
| `-bg` | পেছনে চালাও |

চলার সময় key: `+` `-` (CPS বাড়াও/কমাও), `p` pause, `q` নতুন call বন্ধ করে শেষ।

**Asterisk 22 login চায়**, তাই তৈরি `uac`-এ 401 আসবে। নিজের scenario লাগবে।

---

## 31.3 Login সহ scenario ⭐ (lab-এ পরীক্ষিত)

`uac_auth.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<scenario name="UAC with auth">
<send retrans="500"><![CDATA[
INVITE sip:[service]@[remote_ip]:[remote_port] SIP/2.0
Via: SIP/2.0/[transport] [local_ip]:[local_port];branch=[branch]
From: <sip:1001@[remote_ip]>;tag=[pid]T[call_number]
To: <sip:[service]@[remote_ip]>
Call-ID: [call_id]
CSeq: 1 INVITE
Contact: <sip:1001@[local_ip]:[local_port]>
Max-Forwards: 70
Content-Type: application/sdp
Content-Length: [len]

v=0
o=- 1 1 IN IP4 [local_ip]
s=-
c=IN IP4 [media_ip]
t=0 0
m=audio [media_port] RTP/AVP 8 101
a=rtpmap:8 PCMA/8000
a=rtpmap:101 telephone-event/8000
]]></send>

<recv response="100" optional="true"/>
<recv response="401" auth="true"/>

<send><![CDATA[
ACK sip:[service]@[remote_ip]:[remote_port] SIP/2.0
[last_Via:]
[last_From:]
[last_To:]
Call-ID: [call_id]
CSeq: 1 ACK
Max-Forwards: 70
Content-Length: 0

]]></send>

<send retrans="500"><![CDATA[
INVITE sip:[service]@[remote_ip]:[remote_port] SIP/2.0
Via: SIP/2.0/[transport] [local_ip]:[local_port];branch=[branch]
From: <sip:1001@[remote_ip]>;tag=[pid]T[call_number]
To: <sip:[service]@[remote_ip]>
Call-ID: [call_id]
CSeq: 2 INVITE
Contact: <sip:1001@[local_ip]:[local_port]>
[authentication]
Max-Forwards: 70
Content-Type: application/sdp
Content-Length: [len]

v=0
o=- 1 1 IN IP4 [local_ip]
s=-
c=IN IP4 [media_ip]
t=0 0
m=audio [media_port] RTP/AVP 8 101
a=rtpmap:8 PCMA/8000
a=rtpmap:101 telephone-event/8000
]]></send>

<recv response="100" optional="true"/>
<recv response="180" optional="true"/>
<recv response="183" optional="true"/>
<recv response="200" rrs="true" rtd="true"/>

<send><![CDATA[
ACK [next_url] SIP/2.0
Via: SIP/2.0/[transport] [local_ip]:[local_port];branch=[branch]
[routes]
From: <sip:1001@[remote_ip]>;tag=[pid]T[call_number]
[last_To:]
Call-ID: [call_id]
CSeq: 2 ACK
Max-Forwards: 70
Content-Length: 0

]]></send>

<pause/>

<send retrans="500"><![CDATA[
BYE [next_url] SIP/2.0
Via: SIP/2.0/[transport] [local_ip]:[local_port];branch=[branch]
[routes]
From: <sip:1001@[remote_ip]>;tag=[pid]T[call_number]
[last_To:]
Call-ID: [call_id]
CSeq: 3 BYE
Max-Forwards: 70
Content-Length: 0

]]></send>
<recv response="200"/>
</scenario>
```

```bash
sipp 192.168.10.10:5060 -sf uac_auth.xml -s 600 -au 1001 -ap 'Str0ngPass1001' \
     -i 192.168.10.20 -p 5081 -min_rtp_port 6100 -m 1 -d 3000 -trace_err
echo $?       # 0 = সব সফল, 1 = অন্তত একটা ব্যর্থ ⭐ (script-এ কাজে লাগে)
```

| XML অংশ | মানে |
|---|---|
| `<send retrans="500">` | উত্তর না এলে ৫০০ ms পর আবার |
| `<recv response="401" auth="true"/>` | 401 আশা করছি, challenge মনে রাখো |
| `[authentication]` | ওই challenge দিয়ে password-এর উত্তর বানাও |
| `optional="true"` | না এলেও চলবে |
| `rrs="true"` | Contact/Record-Route মনে রাখো → `[next_url]`, `[routes]` (মাঝে Kamailio থাকলে লাগে) |
| `rtd="true"` | এ পর্যন্ত কত সময় লাগল মাপো |
| `<pause/>` | `-d` যত ms, ততক্ষণ কথা |

### ⚠️ তিনটা ফাঁদ

1. `[authentication username=[field0] password=[field1]]` ধাঁচে field **খোলে না** (3.7-এ পরীক্ষিত)। Password `-au/-ap` দিয়ে দিন, অথবা CSV-র একটা column-এ পুরো `[authentication username=1001 password=...]` লিখে XML-এ শুধু `[field1]` দিন।
2. Asterisk আগে BYE দিলে (dialplan শেষ) SIPp call-টাকে ব্যর্থ গোনে, exit 1। Test extension-এ `Echo()` বা লম্বা `Wait()` রাখুন।
3. `-mp` option নতুন version-এ নেই; `-min_rtp_port` দিন।

---

## 31.4 Load test করার নিয়ম ⭐

**ধাপ ১. Test extension:**

```ini
exten => 600,1,Answer()
 same => n,Echo()                  ; RTP ফেরত
exten => 6001,1,Answer()
 same => n,Playback(demo-congrats) ; file পড়া + codec
```

**ধাপ ২. SIPp আলাদা machine-এ** চালান, নইলে নিজের CPU-ই মাপবেন।

**ধাপ ৩. ধাপে ধাপে বাড়ান:**

```bash
sipp 192.168.10.10:5060 -sf uac_auth.xml -s 600 -au 1001 -ap 'Str0ngPass1001' \
     -r 10 -l 200 -m 2000 -d 60000 -trace_stat -fd 5 -trace_err
```

**একসাথে call = CPS × সময়।** ১০ CPS × ৬০ s = ৬০০; `-l 200` তাই ২০০-তে থামায়।

**ধাপ ৪. Asterisk-এর দিকে নজর:**

```bash
watch -n2 "asterisk -rx 'core show channels count'; asterisk -rx 'core show taskprocessors' | sort -k4 -rn | head -5"
top -H -p $(pgrep -x asterisk)          # কোন thread CPU খাচ্ছে
vmstat 2; iostat -x 2
```

`core show taskprocessors`-এর "In Queue" বা "Max Depth" বাড়তে থাকা মানে Asterisk হাঁপাচ্ছে।

### কোথায় থামবেন

| মাপ | সীমা |
|---|---|
| CPU | ৬০–৭০% |
| ব্যর্থ call | ০.১% |
| Setup time (rtd) | < ২০০ ms |
| Taskprocessor queue | ০-র কাছে |

**নিরাপদ ধারণক্ষমতা = ভেঙে পড়ার সীমার ৬০%।**

### আমাদের lab-এর নমুনা

৪-core VM, G.711 Echo, ১০ CPS, ৫ s call, ১৫০ call: একসাথে ~৫১ call, CPU ~১.৫%, ব্যর্থ ০। (SIPp RTP পাঠায়নি, তাই আসল call-এ খরচ বেশি।)

### কী CPU খায় (কম → বেশি)

`direct_media` < G.711 passthrough < SRTP < Recording < **Transcoding (Opus/G.729)** < ConfBridge

⚠️ SIPp-এর সাধারণ scenario **RTP পাঠায় না**। RTP সহ মাপতে XML-এ `<nop><action><exec rtp_stream="file.wav,-1,8"/></action></nop>` বা `play_pcap_audio` (pcap support সহ build) দিন।

---

## 31.5 CI-তে SIPp: প্রতি বদলের পর স্বয়ংক্রিয় পরীক্ষা

`smoke.sh`:

```bash
#!/usr/bin/env bash
# config বদলের পর চালান; একটা ব্যর্থ হলেই থামবে
set -euo pipefail
PBX=${1:?ব্যবহার: smoke.sh PBX_IP}
: "${SIP_PASS:?SIP_PASS environment-এ দিন}"
for ext in 600 6001; do
  echo "== $ext"
  sipp "$PBX:5060" -sf uac_auth.xml -s "$ext" -au 1001 -ap "$SIP_PASS" \
       -m 1 -d 1000 -timeout 20s -trace_err >/dev/null
  echo "OK"
done
```

`${1:?...}` মানে প্রথম argument না দিলে এই বার্তা দেখিয়ে থামো।

---

## 31.6 Troubleshooting

| লক্ষণ | কারণ |
|---|---|
| `Unexpected message ... 403/404` | ACL; extension ওই context-এ নেই |
| 401 বারবার | `-au/-ap`; realm |
| 488 | SDP-র codec endpoint-এ নেই |
| সব call "Timeout" | `-i` ভুল IP; firewall |
| `Unable to bind` | Port ব্যস্ত; `-p` বদলান |
| `Max open files` | `ulimit -n 65535`, দুই পাশেই |
| fail2ban SIPp-এর IP ban করল | `ignoreip` 😀 |

---

## ✅ Checkpoint

- [ ] Login সহ call SIPp দিয়ে পারি
- [ ] CPS, concurrent, duration-এর সম্পর্ক বুঝি
- [ ] নিজের server-এর নিরাপদ সীমা জানি
- [ ] Upgrade-এর পর smoke test চালাই

## 🧪 Practice

1. ৫, ১০, ২০ CPS-এ ৩০ সেকেন্ড করে চালিয়ে CPU টুকে graph আঁকুন।
2. Scenario থেকে ACK বাদ দিন; ৩২ সেকেন্ডের আচরণ দেখুন।
3. `smoke.sh` দিয়ে ইচ্ছা করে ভাঙা config ধরুন।

---

[⬅ পূর্ববর্তী: tcpdump, Wireshark, tshark](30-tcpdump-wireshark-tshark.md) | [Course home](README.md) | [পরবর্তী: Homer 11 ও HEP (SIP-এর CCTV recording) ➡](32-homer-and-hep.md)
