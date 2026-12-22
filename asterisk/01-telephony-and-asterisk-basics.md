# Module 01: Telephony, VoIP ও Asterisk পরিচিতি

[Course home](README.md) | [পরবর্তী: Lab তৈরি ও Asterisk Installation ➡](02-lab-and-installation.md)

**Level:** Beginner · **সময়:** ২–৩ ঘণ্টা · **Hands-on:** না, শুধু ধারণা

---

## 1.1 সবচেয়ে সহজ গল্প দিয়ে শুরু

ধরুন আপনার অফিসে ২০ জন মানুষ। সবার টেবিলে ফোন আছে। Rahim ১০০১ চাপলে Karim-এর ফোন বাজে না, বাজে ১০০১-এর ফোন। বাইরে থেকে কেউ অফিসের নম্বরে call করলে শোনে, "Sales-এর জন্য ১ চাপুন"।

এই কাজগুলো কে করে? একটা **PBX** (Private Branch Exchange), অর্থাৎ অফিসের নিজস্ব ছোট telephone exchange। আগে এটা ছিল দামি একটা লোহার বাক্স। **Asterisk** হলো সেই বাক্সের কাজ করা একটা **free, open source software**, যা সাধারণ Linux server-এ চলে।

> **এক লাইনে:** Asterisk = "telephone exchange বানানোর LEGO"। নিজে কোনো তৈরি PBX নয়, বরং যেকোনো ফোন-ব্যবস্থা (PBX, IVR, call center, voicemail, conference, AI voice bot) বানানোর toolkit।

### Asterisk দিয়ে কী কী বানানো যায়

| ব্যবহার | উদাহরণ |
|---|---|
| Office PBX | Extension থেকে extension call, transfer, voicemail |
| IVR | "বাংলার জন্য ১, English-এর জন্য ২" |
| Call center | Queue, agent, recording, report |
| Gateway | পুরনো PSTN/E1 line ↔ SIP |
| Conference | ৩০ জনের audio meeting |
| Click-to-call | Website-এর button চাপলে browser থেকে call (WebRTC) |
| Auto dialer / alert | Server down হলে ফোন করে জানানো |
| AI voice agent | Call-এর audio কোনো AI service-এ stream করা |

---

## 1.2 যে শব্দগুলো প্রতিদিন শুনবেন

| শব্দ | সহজ মানে | উদাহরণ |
|---|---|---|
| **PSTN** | সাধারণ সরকারি/কোম্পানির ফোন network | Mobile, landline |
| **VoIP** | Internet/network-এর উপর দিয়ে কথা | WhatsApp call-ও VoIP |
| **SIP** | Call শুরু, বাজানো, শেষ করার ভাষা (signaling) | "১০০২-কে call দাও" |
| **RTP** | আসল কণ্ঠস্বর বহনকারী packet (media) | "হ্যালো" শব্দটা |
| **Codec** | কণ্ঠকে digital-এ বদলানো ও চাপানোর নিয়ম | alaw, ulaw, g729, opus |
| **Extension** | একটা নম্বর বা ঠিকানা | 1001 |
| **Endpoint** | যে device call করে/ধরে | IP phone, softphone, trunk |
| **Trunk** | বাইরের দুনিয়ার সাথে সংযোগ | IPTSP/provider-এর SIP line |
| **DID / DDI** | বাইরের লোক যে নম্বরে call করে | 09612-345678 |
| **CLI / Caller ID** | কে call করছে | 01711... |
| **IVR** | কথা বলা মেনু | "১ চাপুন" |
| **DTMF** | Keypad চাপলে যে সংকেত যায় | 1, 2, *, # |
| **Channel** | Asterisk-এর ভেতরে একটা call-এর **একটা পা** (leg) | `PJSIP/1001-0000001a` |
| **Bridge** | দুই বা বেশি channel-কে জোড়া লাগানো | কথা বলা শুরু |

### সবচেয়ে গুরুত্বপূর্ণ ধারণা ⭐: Channel ও Bridge

```
 Rahim (1001)                    Asterisk                     Karim (1002)
     │                      ┌──────────────┐                       │
     │   channel A          │              │        channel B      │
     ├─────────────────────►│   BRIDGE     │──────────────────────►│
     │ PJSIP/1001-00000001  │  (জোড়া)      │ PJSIP/1002-00000002   │
     │                      └──────────────┘                       │
```

একটা সাধারণ call মানে **দুটো channel**। Rahim থেকে Asterisk পর্যন্ত এক channel (**A-leg**), Asterisk থেকে Karim পর্যন্ত আরেক channel (**B-leg**)। Karim ধরলে Asterisk দুটোকে **bridge** করে।

এজন্য Asterisk-কে বলে **B2BUA** (Back-to-Back User Agent): সে মাঝখানে বসে দুই পাশের সাথে আলাদা আলাদা call চালায়। Troubleshooting-এর সময় সবসময় আগে জিজ্ঞেস করবেন, **"সমস্যাটা A-leg-এ, না B-leg-এ?"**

---

## 1.3 একটা call-এ কী কী ঘটে (পাখির চোখে)

1. Rahim-এর ফোন আগেই Asterisk-কে বলে রেখেছে, "আমি ১০০১, আমার ঠিকানা 192.168.10.21"। এটা **registration**।
2. Rahim ১০০২ dial করল। ফোন Asterisk-কে SIP message **INVITE** পাঠাল।
3. Asterisk পরিচয় যাচাই করল (password), তারপর **dialplan** দেখল: "১০০২ এলে কী করব?"
4. Dialplan বলল `Dial(PJSIP/1002)`। Asterisk Karim-এর ফোনে নতুন INVITE পাঠাল।
5. Karim-এর ফোন বাজল (**180 Ringing**), Karim ধরল (**200 OK**)।
6. **RTP** শুরু, দুজনের কণ্ঠ যাওয়া-আসা।
7. একজন রেখে দিল (**BYE**)। Asterisk একটা হিসাব লিখল (**CDR**): কে, কাকে, কতক্ষণ।

> 💡 **Signaling আর media আলাদা পথে চলে।** এজন্যই "ফোন বাজে কিন্তু কথা শোনা যায় না" সমস্যাটা এত পরিচিত: SIP ঠিক আছে, RTP আটকে গেছে।

---

## 1.4 Asterisk-এর ভেতরের গঠন

```
┌───────────────────────── Asterisk ─────────────────────────┐
│  Channel driver      Core                 Application       │
│  chan_pjsip    ──►  Channel, Bridge  ──►  Dial, Queue,      │
│  chan_iax2          Dialplan (PBX)        VoiceMail, ...     │
│  chan_websocket     Codec translation                       │
│                                                             │
│  Interface: AMI (TCP 5038) · ARI (HTTP) · AGI (script)      │
│  Data:      CDR · CEL · AstDB · ODBC/Realtime · Log         │
└─────────────────────────────────────────────────────────────┘
```

| অংশ | কাজ | এই course-এর module |
|---|---|---|
| **Channel driver** | বাইরের protocol-এর সাথে কথা বলে | 08, 09 |
| **Dialplan** | Call-এর মগজ: কোন নম্বরে কী হবে | 06, 07 |
| **Application** | একেকটা কাজ (Dial, Playback, Queue) | 06, 11, 12 |
| **Function** | তথ্য পড়া/লেখা, যেমন `${CALLERID(num)}` | 07 |
| **AMI / ARI / AGI** | বাইরের program থেকে Asterisk নিয়ন্ত্রণ | 17–19 |
| **CDR / CEL** | Call-এর হিসাব ও ঘটনাপঞ্জি | 16 |

সব কিছু **module** (`.so` file) আকারে আসে। যা দরকার নেই তা load না করলেও চলে।

---

## 1.5 কোন version ব্যবহার করবেন

Asterisk-এ দুই ধরনের release আছে:
- **LTS** (Long Term Support): মোট প্রায় ৫ বছর। **Production-এ সবসময় LTS।**
- **Standard**: প্রায় ২ বছর। নতুন feature পরীক্ষার জন্য।

| Version | ধরন | End of life | `chan_sip` আছে? | কখন নেবেন |
|---|---|---|---|---|
| 18 | LTS | **শেষ** (অক্টোবর ২০২৫) | আছে | নেবেন না, upgrade করুন |
| 20 | LTS | ১৯ অক্টোবর ২০২৭ | আছে, কিন্তু default-এ build হয় না | শুধু পুরনো chan_sip system-এর জন্য |
| 21 | Standard | **শেষ** (অক্টোবর ২০২৬) | নেই | নেবেন না |
| **22** | **LTS** | ১৬ অক্টোবর ২০২৯ | নেই | ⭐ **এই course-এর মূল version**, পরিণত ও স্থিতিশীল |
| 23 | Standard | ১৫ অক্টোবর ২০২৭ | নেই | বিশেষ কারণ ছাড়া নয় |
| **24** | **LTS** | ১৫ অক্টোবর ২০৩১ | নেই | নতুন (24.0.0)। Lab-এ চালান, production-এ কয়েকটা point release পর |

সর্বশেষ তালিকা: <https://docs.asterisk.org/About-the-Project/Asterisk-Versions/>

> ⚠️ **chan_sip Asterisk 21 থেকে পুরোপুরি বাদ।** তবু এই course-এ আছে ([Module 09](09-chan-sip-and-migration.md)), কারণ হাজার হাজার পুরনো server এখনও `sip.conf`-এ চলছে, আর আপনাকেই একদিন সেগুলো migrate করতে হবে।

### Asterisk বনাম আশেপাশের software

| Software | কী | Asterisk-এর সাথে সম্পর্ক |
|---|---|---|
| **FreePBX** | Asterisk-এর উপর web GUI | ভেতরে Asterisk-ই ([Module 34](34-freepbx.md)) |
| **FreeSWITCH** | আরেকটা media/softswitch engine | বিকল্প |
| **Kamailio / OpenSIPS** | শুধু SIP proxy (কণ্ঠ ধরে না), অত্যন্ত দ্রুত | Asterisk-এর **সামনে** বসে ([Module 35](35-kamailio-rtpengine-ha.md)) |
| **RTPengine** | শুধু RTP relay | Kamailio-র সাথী |

---

## 1.6 Expert হওয়ার মানসিকতা

২০ বছরের অভিজ্ঞতা থেকে তিনটা অভ্যাস:

1. **Log ও SIP trace আগে, অনুমান পরে।** যে প্রথমে `sngrep` খোলে, সে ৫ মিনিটে ধরে; যে config বদলাতে থাকে, সে ৫ ঘণ্টায়ও পারে না।
2. **একবারে একটাই পরিবর্তন।** বদলান, test করুন, লিখে রাখুন।
3. **Default deny।** ফোন system hack হলে রাতারাতি লাখ টাকার international bill আসে। Security শেষ অধ্যায় নয়, প্রথম দিনের অভ্যাস।

---

## ✅ Checkpoint

- [ ] PBX, trunk, extension, endpoint কী, নিজের ভাষায় বলতে পারি
- [ ] SIP আর RTP-র পার্থক্য
- [ ] Channel, bridge, A-leg, B-leg
- [ ] কেন LTS, এবং কেন নতুন কাজে chan_sip নয়

## 🧪 Practice

1. আপনার অফিস/পরিচিত কোনো কোম্পানির ফোন ব্যবস্থা কাগজে আঁকুন: extension, trunk, IVR কোথায় কোথায়?
2. কোনো ব্যাংকের hotline-এ call করে IVR-এর পুরো মেনু গাছের মতো এঁকে ফেলুন। [Module 11](11-ivr-voicemail-features-confbridge.md)-এ এটাই বানাবেন।

---

[Course home](README.md) | [পরবর্তী: Lab তৈরি ও Asterisk Installation ➡](02-lab-and-installation.md)
