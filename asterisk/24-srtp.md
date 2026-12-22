# Module 24: SRTP: কণ্ঠ Encryption

[⬅ পূর্ববর্তী: SIP over TLS ও SIPS](23-tls-and-sips.md) | [Course home](README.md) | [পরবর্তী: WebRTC: Browser থেকে Call (SIP over WebSocket) ➡](25-webrtc-and-wss.md)

**Level:** Expert · **সময়:** ২–৩ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 24.1 ধারণা

SRTP = RTP + encryption + জালিয়াতি-রোধ (auth tag)। Header খোলা থাকে, কণ্ঠটা encrypted। সমস্যা একটাই: **চাবি (key) দুই পক্ষ কীভাবে জানবে?**

| | **SDES** | **DTLS-SRTP** |
|---|---|---|
| চাবি যায় | SDP-র `a=crypto` লাইনে, লেখা অবস্থায় | RTP port-এই আলাদা handshake |
| শর্ত | ⭐ Signaling **অবশ্যই TLS**-এ | Certificate fingerprint |
| কারা ব্যবহার করে | Desk phone, softphone, trunk | **WebRTC (বাধ্যতামূলক)** |
| PJSIP | `media_encryption=sdes` | `media_encryption=dtls` |
| SDP-তে চেনা | `RTP/SAVP` + `a=crypto` | `UDP/TLS/RTP/SAVPF` + `a=fingerprint`, `a=setup` |

---

## 24.2 SDES config

Module থাকতে হবে: `module show like res_srtp` (build-এ `libsrtp2-dev` লাগে)।

```ini
[2001](phone)
transport=transport-tls
media_encryption=sdes
media_encryption_optimistic=no        ; no = SRTP না হলে call-ই নয়
```

| Option | মানে |
|---|---|
| `media_encryption_optimistic=yes` | চেষ্টা করো, না পারলে খোলা RTP। Migration-এর সময় সুবিধা, কিন্তু চুপচাপ অনিরাপদ ⚠️ |
| `srtp_tag_32=yes` | ৩২-bit auth tag (পুরনো কিছু device) |

### SDP পড়া ⭐ (lab-এর call)

```
m=audio 10114 RTP/SAVP 8
a=crypto:1 AES_CM_128_HMAC_SHA1_80 inline:h3fmApwEvy4cdPGq9FWOKqLzZbxZ2+qhmnYR+ttp
         │  │                              └─ base64: master key + salt
         │  └─ cipher suite
         └─ tag: answer-এ একই নম্বর ফিরবে
```

দুই দিকে **আলাদা** key: প্রত্যেকে নিজের পাঠানোর key জানায়।

⚠️ Log/pcap/Homer-এ `a=crypto` থাকলে সেখান থেকে কণ্ঠ খোলা যায়। এগুলোকে password-এর মতো আগলে রাখুন, public forum-এ paste নয়।

---

## 24.3 DTLS config (WebRTC ছাড়াও)

```ini
[web101](phone)
media_encryption=dtls
dtls_auto_generate_cert=yes           ; নিজে অস্থায়ী certificate বানায় ⭐
dtls_verify=fingerprint               ; SDP-র fingerprint-এর সাথে মেলাও
dtls_setup=actpass
ice_support=yes
use_avpf=yes
```

`webrtc=yes` লিখলে এর প্রায় সবটা নিজেই বসে ([Module 25](25-webrtc-and-wss.md))।

---

## 24.4 একপাশে SRTP, অন্যপাশে RTP

```
২০০১ ══SRTP══► Asterisk ──RTP──► provider
```

Asterisk মাঝখানে decrypt/encrypt করে, কোনো সমস্যা নেই। তবে:
- মানে এটা **end-to-end নয়**; Asterisk-এ (recording-সহ) কণ্ঠ খোলা।
- `direct_media=no` রাখুন।
- Caller-এর leg encrypted কিনা dialplan-এ পরীক্ষা করে সিদ্ধান্ত নেওয়া যায়:

```ini
exten => _2XXX,1,Answer()                              ; media তৈরি না হলে মান পাওয়া যায় না
 same => n,NoOp(secure=${CHANNEL(rtp,secure,audio)})   ; 1 = SRTP, 0 = খোলা RTP
 same => n,GotoIf($["${CHANNEL(rtp,secure,audio)}" = "1"]?ok)
 same => n,Playback(custom/line-not-secure)
 same => n,Hangup(58)
 same => n(ok),Dial(PJSIP/${EXTEN},25)                 ; B-leg-এর endpoint-এ media_encryption=sdes রাখুন
```

(IAX2/chan_sip-এর `CHANNEL(secure_bridge_media)` PJSIP-এ কাজ করে না।)

---

## 24.5 প্রমাণ করুন encrypted

**১.** Logger-এ `RTP/SAVP` ও `a=crypto` দুই দিকেই।

**২.** Packet কান দিয়ে শোনা:

```bash
sudo tcpdump -i any -s0 -w /tmp/x.pcap udp portrange 10000-20000
```

Wireshark → Telephony → RTP → RTP Streams → Play: RTP হলে কথা শোনা যায়, SRTP হলে শুধু **শোঁ শোঁ**।

**৩.** নিজের call decrypt করে দেখা (শুধু অনুমোদিত debug-এ): Wireshark-এ SDES key সরাসরি দেওয়া যায় না; `libsrtp`-র `rtp_decoder` বা `srtp-decrypt` tool-এ `inline:`-এর base64 key দিয়ে খোলা হয়:

```bash
rtp_decoder -a -t 10 -e 128 -b 'h3fmApwEvy4c...' < one-direction.pcap
```

(`-a` auth, `-t 10` = 80-bit tag, `-e 128` = AES-128, `-b` = base64 key)। **সহজ পথ:** Asterisk-এ MixMonitor চালান, সেখানে কণ্ঠ আগেই খোলা।

---

## 24.6 Troubleshooting ⭐

| লক্ষণ | কারণ ও সমাধান |
|---|---|
| `488 Not Acceptable Here`, log-এ `Couldn't negotiate stream 0:audio-0:audio:sendrecv (nothing)` | এক পাশ SRTP, অন্য পাশ RTP চাইছে (lab-এ `media_encryption=sdes` endpoint-এ সাধারণ RTP পাঠিয়ে ঠিক এটাই পাওয়া গেছে)। দুই পাশ মেলান। Codec অমিলেও একই বার্তা আসে, তাই SDP-র `m=` লাইন দেখুন |
| Connect হয়, শুধু শোঁ শোঁ | Key/cipher অমিল, বা একপাশ encrypt করছে অন্যপাশ জানে না (মাঝের SBC/ALG SDP বদলেছে) |
| শুরুতে ঠিক, hold/transfer-এর পর নীরব | Re-INVITE-এ নতুন key/SSRC। `replay check failed (index too old)` → ফোনের bug; শেষ উপায় `rtp.conf`-এ `srtpreplayprotection=no` |
| `SRTP unprotect failed ... authentication failure` | ভুল key, বা পুরনো call-এর packet |
| `res_srtp` load হয় না | `libsrtp2` ছাড়া build |
| ~২২ মিনিট পর কেটে/নীরব হয় | Sequence ঘুরে যাওয়া (ROC) সামলাতে ফোনের bug; firmware update |
| ফোন "SRTP চালু" অথচ RTP | ফোনে "Optional"; "Mandatory" করুন, বা transport TLS নয় |

ধাপ: `m=` profile (AVP/SAVP) → `a=crypto` দুই দিকে? → suite একই? → transport TLS? → `srtp`-র log।

---

## ✅ Checkpoint

- [ ] SDES বনাম DTLS
- [ ] কেন SDES-এ TLS বাধ্যতামূলক
- [ ] `RTP/AVP`, `RTP/SAVP`, `UDP/TLS/RTP/SAVPF`
- [ ] 488-এর দুই কারণ আলাদা করা

## 🧪 Practice

1. ২০০১ (TLS+SRTP) থেকে ১০০১ (UDP+RTP)-এ call, দুই leg-এর SDP তুলনা।
2. RTP ও SRTP দুটো call-এর pcap Wireshark-এ শুনে পার্থক্য।
3. ২০০১-এর softphone-এ SRTP বন্ধ করে 488 তৈরি করুন, log মেলান।

---

[⬅ পূর্ববর্তী: SIP over TLS ও SIPS](23-tls-and-sips.md) | [Course home](README.md) | [পরবর্তী: WebRTC: Browser থেকে Call (SIP over WebSocket) ➡](25-webrtc-and-wss.md)
