# Module 10: NAT, Codec ও Audio Quality

[⬅ পূর্ববর্তী: chan_sip ও PJSIP-এ Migration](09-chan-sip-and-migration.md) | [Course home](README.md) | [পরবর্তী: IVR, Voicemail, Transfer, Parking ও Conference ➡](11-ivr-voicemail-features-confbridge.md)

**Level:** Intermediate · **সময়:** ৪ ঘণ্টা · **Hands-on:** হ্যাঁ

---

> VoIP support ticket-এর অর্ধেক এই module-এর বিষয়: "এক পাশে শোনা যায়", "৩০ সেকেন্ডে কেটে যায়", "কাটা কাটা শব্দ"।

## 10.1 NAT কেন SIP ভাঙে

বাড়ির router বাইরে যাওয়ার সময় packet-এর **বাইরের খামের** ঠিকানা বদলায় (`192.168.1.5` → `103.4.5.6`)। কিন্তু SIP ও SDP **চিঠির ভেতরেও** ঠিকানা লেখে:

```
খাম (IP header):  103.4.5.6 → 203.0.113.5      ✅ router বদলেছে
চিঠি (SDP):       c=IN IP4 192.168.1.5          ❌ router জানে না
```

অপর পক্ষ `192.168.1.5`-এ কণ্ঠ পাঠায়, কেউ পায় না। এটাই one-way audio।

---

## 10.2 তিন পরিস্থিতি, তিন সমাধান ⭐

### ক) Asterisk NAT-এর পেছনে (office router বা cloud VM)

```ini
[transport-udp]
type=transport
protocol=udp
bind=0.0.0.0:5060
external_media_address=203.0.113.5       ; SDP-তে এই IP লেখো
external_signaling_address=203.0.113.5   ; Via/Contact-এ এই IP
local_net=192.168.10.0/24                ; এদের সাথে private IP-ই ব্যবহার করো
local_net=10.8.0.0/24                    ; VPN থাকলে সেটাও
```

Router-এ port forward: UDP `5060` ও UDP `10000–20000` → Asterisk। AWS/GCP-র VM-ও এই দলে (public IP আসলে NAT)।

⚠️ Transport বদলেছেন, তাই restart। আর router-এর **SIP ALG বন্ধ করুন**। এটা "সাহায্য" করতে গিয়ে SIP নষ্ট করে, অদ্ভুত সমস্যার এক নম্বর উৎস।

### খ) ফোন NAT-এর পেছনে (বাসা থেকে কাজ)

Endpoint-এ:

```ini
direct_media=no
rtp_symmetric=yes       ; SDP-তে যা-ই লেখা থাক, যেখান থেকে RTP এসেছে সেখানেই পাঠাও
force_rport=yes
rewrite_contact=yes
```

aor-এ `qualify_frequency=30`, যেন router-এর ছিদ্র বন্ধ না হয় (UDP NAT ৩০–৬০ সেকেন্ডেই ভোলে)।

### গ) দুটোই

দুটো সমাধানই একসাথে। এটাই সবচেয়ে সাধারণ বাস্তব setup।

### ধাপে ধাপে প্রমাণ

```
CLI> pjsip set logger host <ফোনের public IP>
```

যাওয়া 200 OK/INVITE-এর SDP-তে `c=IN IP4` দেখুন:
- Public IP লেখা → ঠিক
- `192.168...` লেখা, অথচ ফোন বাইরে → `external_media_address` নেই, বা ফোনের IP ভুলে `local_net`-এ

---

## 10.3 RTP debug ⭐

```
CLI> rtp set debug on          ; সব (ব্যস্ত server-এ নয়)
CLI> rtp set debug ip 103.4.5.6
Got  RTP packet from    103.4.5.6:7078 (type 08, seq 011222, ts 160, len 160)
Sent RTP packet to      103.4.5.6:7078 (type 08, seq 004411, ts 160, len 160)
CLI> rtp set debug off
```

| যা দেখছেন | মানে |
|---|---|
| `Got` ও `Sent` দুটোই, একই IP:port | Asterisk-এর দিক ঠিক |
| শুধু `Sent` | ফোনের কণ্ঠ আসছে না: firewall / ভুল `external_media_address` |
| শুধু `Got` | অপর leg থেকে কিছু আসছে না, B-leg দেখুন |
| `Sent ... to 192.168.x.x` (ফোন বাইরে) | `rtp_symmetric` নেই |
| কিছুই না | RTP port firewall-এ বন্ধ, বা direct_media |

`rtp.conf`:

```ini
[general]
rtpstart=10000
rtpend=20000        ; প্রতি channel-এ ২টা port (RTP+RTCP); ১০,০০০ port ≈ ৫০০০ channel
strictrtp=yes       ; ⭐ চেনা source ছাড়া RTP নেবে না (RTP injection ঠেকায়)
icesupport=yes
stunaddr=stun.l.google.com:19302   ; শুধু দরকার হলে
```

Strict RTP-র বার্তা (`Strict RTP learning after remote address set to: ...`) স্বাভাবিক।

---

## 10.4 সময় দেখে রোগ চেনা ⭐

| কেটে যায় | কারণ | সমাধান |
|---|---|---|
| **~৩২ সেকেন্ডে** | 200 OK-র পর **ACK ফেরেনি**। ভুল Contact/NAT | `external_signaling_address`, `rewrite_contact`, SIP ALG |
| **১৫ মিনিটে / ৩০ মিনিটে** | Session timer refresh (re-INVITE/UPDATE) ব্যর্থ | `timers=no` দিয়ে পরীক্ষা, NAT ঠিক করুন |
| ঠিক ৬০ মিনিটে | Provider-এর সীমা বা firewall-এর session timeout | Provider/firewall |
| শব্দ থেমে গেলে | `rtp_timeout` | কোন পক্ষ RTP থামায় দেখুন |

---

## 10.5 Codec বাছাই

| Codec | মান | Bandwidth | CPU | কখন |
|---|---|---|---|---|
| **alaw** ⭐ | ভালো | বেশি | প্রায় শূন্য | Default, PSTN trunk (বাংলাদেশ) |
| ulaw | ভালো | বেশি | প্রায় শূন্য | উত্তর আমেরিকা |
| **g722** | HD | alaw-এর সমান | কম | অফিসের ভেতরে |
| **opus** | অসাধারণ, loss সহ্য করে | কম | বেশি | WebRTC, mobile |
| g729 | মোটামুটি | খুব কম | মাঝারি | দুর্বল link |
| gsm | খারাপ | কম | কম | এড়ান |

### Transcoding

দুই পাশের codec আলাদা হলে Asterisk অনুবাদ করে, CPU খরচ করে।

```
CLI> core show translation                      ; কত microsecond লাগে
CLI> core show channel PJSIP/1001-0000001a      ; ReadTranscode/WriteTranscode: Yes?
CLI> pjsip show channelstats
```

💡 সব জায়গায় alaw রাখলে একটা ছোট VM-এও শত শত call চলে। প্রতিটা opus ↔ alaw অনুবাদ অনেক বেশি CPU নেয়।

---

## 10.6 শব্দের মান মাপা ও ঠিক করা

```
CLI> pjsip show channelstats
                                             ...........Receive......... .........Transmit..........
 BridgeId ChannelId ........ UpTime.. Codec.   Count    Lost Pct  Jitter   Count    Lost Pct  Jitter RTT....
          web101-0000000e    00:00:06 opus      272       0    0   0.000    272       0    0   0.000   0.000
```

| Column | খারাপ যখন |
|---|---|
| Receive `Lost Pct` | > 1: ফোন → Asterisk পথে হারায় |
| Transmit `Lost Pct` | > 1: Asterisk → ফোন পথে (RTCP থেকে জানা) |
| `Jitter` | > 0.030 (৩০ ms) |
| `RTT` | > 0.300 |

### Jitter buffer

```ini
same => n,Set(JITTERBUFFER(adaptive)=default)
```

Conference বা recording-এ কাজে লাগে। সাধারণ call-এ ফোনের নিজের buffer-ই যথেষ্ট।

### QoS

`pjsip.conf`-এর endpoint-এ `tos_audio=ef`, transport-এ `tos=cs3`। Switch/router-কেও EF (DSCP 46) অগ্রাধিকার দিতে হবে, নইলে লাভ নেই। প্রমাণ: `sudo tcpdump -nvi any udp portrange 10000-20000 -c 3` → `tos 0xb8`।

### Echo

IP ফোনে echo সাধারণত **দূরের পক্ষের speaker/handset** থেকে। যে echo **শোনে**, সমস্যা তার **বিপরীত** পাশে।

---

## 10.7 এক-পাশে-শব্দ: ৫ মিনিটের পদ্ধতি

1. `core show channels verbose` → call চলছে, codec কী?
2. `pjsip show channelstats` → কোন leg-এর Receive Count **০**? সেই পাশ থেকে RTP আসছে না।
3. `sudo tcpdump -ni any udp portrange 10000-20000 -c 20` → packet server পর্যন্ত আসছে?
   - আসছে, কিন্তু Asterisk গুনছে না → strict RTP / ভুল port
   - আসছে না → firewall, router forward, বা SDP-তে ভুল IP
4. `pjsip set logger on` → দুই দিকের SDP-র `c=` লাইন পড়ুন।
5. ঠিক করুন, একটা একটা করে।

---

## ✅ Checkpoint

- [ ] SDP-র `c=` দেখে NAT সমস্যা ধরতে পারি
- [ ] তিন NAT পরিস্থিতির config
- [ ] ৩২ সেকেন্ডের নিয়ম
- [ ] channelstats পড়া

## 🧪 Practice

1. `external_media_address`-এ ইচ্ছা করে ভুল IP দিন, call করে দেখুন কোন পাশে শব্দ নেই, SDP-তে প্রমাণ করুন।
2. `sudo tc qdisc add dev eth0 root netem loss 5% delay 80ms 30ms` দিয়ে খারাপ network বানান, `channelstats` দেখুন, শুনুন। শেষে `sudo tc qdisc del dev eth0 root`।
3. এক ফোনে শুধু g722, অন্যটায় শুধু alaw দিয়ে transcoding প্রমাণ করুন।

---

[⬅ পূর্ববর্তী: chan_sip ও PJSIP-এ Migration](09-chan-sip-and-migration.md) | [Course home](README.md) | [পরবর্তী: IVR, Voicemail, Transfer, Parking ও Conference ➡](11-ivr-voicemail-features-confbridge.md)
