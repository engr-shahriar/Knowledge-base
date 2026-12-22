# Module 04: SIP ও RTP: শূন্য থেকে গভীরে

[⬅ পূর্ববর্তী: Asterisk CLI, Config File ও Module](03-cli-config-and-modules.md) | [Course home](README.md) | [পরবর্তী: PJSIP: প্রথম Extension ও প্রথম Call ➡](05-pjsip-and-first-call.md)

**Level:** Beginner · **সময়:** ৩–৪ ঘণ্টা · **Hands-on:** হ্যাঁ (পড়া + দেখা)

---

> এই module-টা সবচেয়ে গুরুত্বপূর্ণ। SIP message পড়তে পারলে VoIP-এর ৮০% সমস্যা আপনি নিজেই ধরতে পারবেন।

## 4.1 SIP হলো HTTP-র মতো লেখা-ভিত্তিক ভাষা

SIP = **Session Initiation Protocol**। কাজ তিনটা: call **শুরু**, **বদল** (hold, transfer), **শেষ**। কণ্ঠ বহন করে না।

| Transport | Port | কথা |
|---|---|---|
| UDP | 5060 | সবচেয়ে প্রচলিত, হালকা; বড় message ভেঙে যেতে পারে |
| TCP | 5060 | বড় message ও mobile-এ ভালো |
| TLS | 5061 | Encrypted ([Module 23](23-tls-and-sips.md)) |
| WS / WSS | 8088 / 8089 (Asterisk) | Browser-এর জন্য ([Module 25](25-webrtc-and-wss.md)) |

### Request (কাজ করতে বলা)

| Method | সহজ মানে |
|---|---|
| `REGISTER` | "আমি ১০০১, আমাকে এই ঠিকানায় পাবে" |
| `INVITE` | "Call শুরু করতে চাই" (call চলাকালে আবার এলে re-INVITE: hold/codec বদল) |
| `ACK` | "তোমার চূড়ান্ত উত্তর পেয়েছি" (শুধু INVITE-এর জন্য) |
| `BYE` | "চলমান call শেষ" |
| `CANCEL` | "এখনও ধরেনি, বাদ দাও" |
| `OPTIONS` | "বেঁচে আছো?" (qualify) |
| `REFER` | "Call-টা ওকে দাও" (transfer) |
| `SUBSCRIBE` / `NOTIFY` | "খবর দিও" / "এই নাও খবর" (BLF, voicemail বাতি) |
| `INFO` | Call-এর মাঝে বাড়তি তথ্য (পুরনো DTMF) |
| `UPDATE` | Call ধরার আগেই session বদল |
| `PRACK` | 18x-এর নিশ্চিতকরণ (100rel) |
| `MESSAGE` | Text message |

### Response (উত্তর)

| শ্রেণি | মানে | চেনা উদাহরণ |
|---|---|---|
| 1xx | চলছে | `100 Trying`, `180 Ringing`, `183 Session Progress` |
| 2xx | সফল | `200 OK` |
| 3xx | অন্য ঠিকানায় যাও | `302 Moved Temporarily` |
| 4xx | তোমার (caller-এর) দিকে সমস্যা | `401`, `403`, `404`, `486 Busy`, `488` |
| 5xx | Server-এ সমস্যা | `500`, `503 Service Unavailable` |
| 6xx | কোথাও হবে না | `603 Decline` |

সব code-এর কারণ ও সমাধান: [Module 28](28-sip-debugging-in-depth.md)।

---

## 4.2 Registration ধাপে ধাপে

```
Phone 1001                                Asterisk
   │ REGISTER (password ছাড়া)               │
   │───────────────────────────────────────►│
   │ 401 Unauthorized (nonce="abc...")      │   ← "আগে প্রমাণ দাও"
   │◄───────────────────────────────────────│
   │ REGISTER + Authorization: Digest ...    │
   │───────────────────────────────────────►│
   │ 200 OK  (Contact ... ;expires=3600)     │   ← ঠিকানা লিখে রাখা হলো
   │◄───────────────────────────────────────│
```

⭐ **প্রথম 401 কোনো error নয়!** এটা স্বাভাবিক প্রশ্ন। সমস্যা তখনই, যখন Authorization সহ দ্বিতীয় REGISTER-এর পরেও আবার 401 আসে (password ভুল)।

**Digest auth:** Password কখনো সরাসরি যায় না। Server একটা এলোমেলো `nonce` দেয়, ফোন password + nonce দিয়ে hash বানিয়ে পাঠায়।

---

## 4.3 একটা পূর্ণ call-এর ladder ⭐⭐

```
 1001                    Asterisk                    1002
  │  INVITE (SDP offer)     │                          │
  │────────────────────────►│                          │
  │  401 Unauthorized       │                          │
  │◄────────────────────────│                          │
  │  ACK                    │                          │
  │────────────────────────►│                          │
  │  INVITE + Authorization │                          │
  │────────────────────────►│                          │
  │  100 Trying             │                          │
  │◄────────────────────────│   INVITE (নতুন call!)    │
  │                         │─────────────────────────►│
  │                         │   180 Ringing            │
  │  180 Ringing            │◄─────────────────────────│
  │◄────────────────────────│                          │
  │                         │   200 OK (SDP answer)    │
  │                         │◄─────────────────────────│
  │  200 OK (SDP answer)    │   ACK                    │
  │◄────────────────────────│─────────────────────────►│
  │  ACK                    │                          │
  │────────────────────────►│                          │
  │◄═══════ RTP ═══════════►│◄═══════ RTP ════════════►│
  │  BYE                    │                          │
  │────────────────────────►│   BYE                    │
  │  200 OK                 │─────────────────────────►│
  │◄────────────────────────│   200 OK                 │
```

খেয়াল করুন: দুই পাশে **দুটো আলাদা Call-ID**। বাঁ পাশ আর ডান পাশ আলাদা SIP call, কারণ Asterisk B2BUA।

---

## 4.4 একটা INVITE লাইন ধরে ধরে পড়া

```
INVITE sip:1002@192.168.10.10 SIP/2.0
Via: SIP/2.0/UDP 192.168.10.21:5060;rport;branch=z9hG4bK776asdhds
Max-Forwards: 70
From: "Rahim" <sip:1001@192.168.10.10>;tag=1928301774
To: <sip:1002@192.168.10.10>
Call-ID: a84b4c76e66710@192.168.10.21
CSeq: 2 INVITE
Contact: <sip:1001@192.168.10.21:5060>
Allow: INVITE,ACK,BYE,CANCEL,OPTIONS,REFER,UPDATE
User-Agent: Linphone/5.2
Content-Type: application/sdp
Content-Length: 236
```

| অংশ | মানে | Debug-এ কী দেখবেন |
|---|---|---|
| **Request-URI** (`sip:1002@...`) | আসল গন্তব্য। Dialplan-এর `${EXTEN}` এখান থেকে | নম্বরের format ঠিক? `+880` নাকি `01`? |
| **Via** | উত্তর কোন পথে ফিরবে | Private IP থাকলে NAT |
| `branch` | এই transaction-এর ID | Retransmit-এ একই থাকে |
| `rport` | "আমার আসল port-এ উত্তর দাও" | NAT-এ দরকারি |
| **From** + `tag` | কে করছে | Endpoint চেনা হয় From username দিয়ে |
| **To** | কাকে | `tag` থাকলে dialog চলছে |
| **Call-ID** ⭐ | পুরো call-এর একক ID | Log/pcap-এ খোঁজার চাবি |
| **CSeq** | ক্রমিক নম্বর + method | কোন request-এর উত্তর |
| **Contact** | এরপর আমাকে সরাসরি এখানে পাঠাও | ভুল হলে ACK/BYE হারায় |
| **Max-Forwards** | কত hop; 0 হলে `483` | Loop ধরা |

---

## 4.5 SDP: কণ্ঠ কোথায়, কোন codec-এ

INVITE ও 200 OK-র body-তে থাকে **SDP**। এক পক্ষ **offer** দেয়, আরেক পক্ষ **answer**।

```
v=0
o=1001 2890844526 2890844526 IN IP4 192.168.10.21
s=Talk
c=IN IP4 192.168.10.21                ← ⭐ কণ্ঠ এই IP-তে পাঠাও
t=0 0
m=audio 7078 RTP/AVP 8 0 101          ← ⭐ এই port-এ; codec পছন্দের ক্রম 8, 0
a=rtpmap:8 PCMA/8000                  ← 8 = alaw
a=rtpmap:0 PCMU/8000                  ← 0 = ulaw
a=rtpmap:101 telephone-event/8000     ← DTMF (RFC 4733)
a=fmtp:101 0-16
a=ptime:20                            ← প্রতি packet-এ ২০ ms কণ্ঠ
a=sendrecv                            ← দুই দিকেই
```

| লাইন | Debug-এর প্রশ্ন |
|---|---|
| `c=` | এখানে `192.168.x.x` বা `10.x` লেখা, অথচ অপর পক্ষ internet-এ? তাহলে **one-way audio** নিশ্চিত |
| `m=audio PORT` | Port `0` মানে "এই media চাই না" |
| `RTP/AVP` | সাধারণ RTP; `RTP/SAVP` = SRTP; `UDP/TLS/RTP/SAVPF` = WebRTC |
| `a=sendonly` / `inactive` | Hold |

**Codec না মিললে** → `488 Not Acceptable Here`।

---

## 4.6 RTP ও RTCP

কণ্ঠ যায় **RTP** packet-এ, সাধারণত UDP `10000–20000` port-এ (`rtp.conf`)।

- alaw/ulaw-এ প্রতি ২০ ms-এ ১টা packet, মানে **সেকেন্ডে ৫০টা**, প্রতি দিকে
- প্রতি packet-এ থাকে **sequence number** (হারানো ধরা), **timestamp**, **SSRC** (stream-এর ID), **payload type** (codec)
- **RTCP**: মান-রিপোর্ট (loss, jitter, RTT)

### কণ্ঠের মান নষ্ট হয় তিন কারণে

| শব্দ | মানে | সহনীয় সীমা | কানে কেমন লাগে |
|---|---|---|---|
| **Latency** | পৌঁছাতে দেরি (এক দিকে) | < 150 ms | দুজন একসাথে কথা বলে ফেলে |
| **Jitter** | দেরির ওঠানামা | < 30 ms | রোবটের মতো, কাটা কাটা |
| **Packet loss** | হারানো | < 1% | শব্দ/অক্ষর গায়েব |

### Bandwidth হিসাব

| Codec | কণ্ঠ | IP সহ প্রতি দিকে (২০ ms) | ১০০ call-এ |
|---|---|---|---|
| alaw/ulaw (G.711) | 64 kbps | ~80–87 kbps | ~8.7 Mbps |
| G.722 (HD) | 64 kbps | ~80–87 kbps | ~8.7 Mbps |
| G.729 | 8 kbps | ~24–31 kbps | ~3.1 Mbps |
| Opus | 6–510 kbps | ভিন্ন ভিন্ন | নির্ভর করে |

> 💡 বাংলাদেশসহ দক্ষিণ এশিয়া ও ইউরোপে **alaw**, উত্তর আমেরিকা ও জাপানে **ulaw**।

---

## 4.7 DTMF: keypad চাপার তিন উপায়

| উপায় | PJSIP `dtmf_mode` | কথা |
|---|---|---|
| RFC 4733 (আগে 2833) | `rfc4733` ⭐ | RTP-র মধ্যে আলাদা packet। সবসময় এটা |
| SIP INFO | `info` | SIP message-এ |
| Inband | `inband` | আসল "পি" শব্দ। শুধু alaw/ulaw-এ কাজ করে |

IVR-এ চাপ ধরছে না? দুই পাশে DTMF mode আলাদা, এটাই প্রথম সন্দেহ।

---

## ✅ Checkpoint

- [ ] Register ও call-এর ladder না দেখে আঁকতে পারি
- [ ] প্রথম 401 কেন স্বাভাবিক
- [ ] SDP-র `c=` ও `m=` দেখে কণ্ঠের গন্তব্য বলতে পারি
- [ ] Latency, jitter, loss-এর সীমা

## 🧪 Practice

1. উপরের INVITE-টা দেখে বলুন: কে, কাকে, কোন IP থেকে, কোন codec-এ, কণ্ঠ কোন port-এ চায়?
2. ৩০টা একসাথে চলা call-এ alaw হলে upload + download কত Mbps লাগবে হিসাব করুন।
3. [Module 05](05-pjsip-and-first-call.md)-এর call করার সময় `pjsip set logger on` দিয়ে এই ladder-টা নিজের চোখে মিলিয়ে নিন।

---

[⬅ পূর্ববর্তী: Asterisk CLI, Config File ও Module](03-cli-config-and-modules.md) | [Course home](README.md) | [পরবর্তী: PJSIP: প্রথম Extension ও প্রথম Call ➡](05-pjsip-and-first-call.md)
