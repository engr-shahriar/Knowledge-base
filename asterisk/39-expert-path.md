# Module 39: Expert হওয়ার পথ: Capstone, Interview, Roadmap

[⬅ পূর্ববর্তী: Cheatsheet: এক জায়গায় সব](38-cheatsheet.md) | [Course home](README.md)

**Level:** Expert · **সময়:** ২–৪ সপ্তাহ · **Hands-on:** হ্যাঁ

---

## 39.1 Architect কীভাবে ভাবেন

নতুন PBX-এর design শুরু হয় config দিয়ে নয়, **প্রশ্ন** দিয়ে:

| প্রশ্ন | কেন |
|---|---|
| কত user, ব্যস্ততম ঘণ্টায় কত call? | Server, trunk channel |
| কোথায় বসে? অফিস, বাসা, browser? | NAT, TLS, WebRTC |
| এক ঘণ্টা বন্ধ থাকলে কত ক্ষতি? | HA-র খরচ যুক্তিযুক্ত কিনা |
| Recording লাগবে? কতদিন? | Disk, আইন |
| CRM বা AI-এর সঙ্গে জোড়া? | AMI/ARI |
| রাত ৩টায় কে দেখবে? | Monitoring, document, সরলতা |

> **২০ বছরের সবচেয়ে বড় শিক্ষা:** যে system আপনার ছুটির দিনে অন্য কেউ ঠিক করতে পারে, সেটাই ভালো design।

### Channel-এর হিসাব (Erlang)

```
Erlang = (ঘণ্টায় call × গড় সেকেন্ড) / 3600
২০০ call/ঘণ্টা × ১৮০ s = ১০ Erlang → ১% block-এ ~১৮ channel
```

সহজ নিয়ম: অফিসে ৫–৮ জনে ১ channel; call center-এ agent-প্রতি ১.২–১.৫ (সারিতে থাকা call-ও channel নেয়)।

---

## 39.2 তিনটা নমুনা design

**ছোট অফিস (৩০ user):** ১টা VM (২ vCPU, ৪ GB), PJSIP, এক trunk + মোবাইল failover, IVR, nightly backup। HA নয়, ভালো runbook।

**Call center (১০০ agent):** ২টা Asterisk (active/standby) + আলাদা MariaDB, WebRTC agent, দুই provider-এর trunk, recording → object storage, Homer, Grafana, ARI/AMI দিয়ে CRM popup।

**Provider / বহু branch (৫০০০+ user):** Kamailio ×2 + rtpengine ×2 + Asterisk ×N, realtime DB cluster, Ansible, central log, প্রতি branch-এ স্থানীয় failover।

---

## 39.3 🏆 Capstone: "ShebaTel" call center

সব module এক project-এ। Lab-এ বানান, GitHub-এ রাখুন, এটাই আপনার portfolio।

**চাহিদা:**

| # | কাজ | Module |
|---|---|---|
| ১ | Asterisk 22 source থেকে / Docker | 02, 36 |
| ২ | ৫ agent: ২টা softphone (TLS+SRTP), ৩টা browser (WebRTC) | 23–25 |
| ৩ | নকল provider হিসেবে দ্বিতীয় Asterisk, PJSIP trunk | 05, 08 |
| ৪ | বাংলা IVR: বিক্রয় / সেবা, অফিস সময়, ছুটির তালিকা AstDB-তে | 11, 14 |
| ৫ | Queue + VIP priority (MariaDB থেকে) | 12, 15 |
| ৬ | Recording: নাম, compress, ৯০ দিন retention | 13 |
| ৭ | CDR/CEL MariaDB-তে, Grafana-য় ASR ও queue graph | 16, 33 |
| ৮ | ARI বা AMI দিয়ে CRM popup / click-to-call | 18, 19 |
| ৯ | ACL, nftables, fail2ban, security checklist | 21, 22 |
| ১০ | Remote log + Homer | 27, 32 |
| ১১ | SIPp দিয়ে ৫০ concurrent call, ফলাফলের report | 31 |
| ১২ | Backup, restore-এর সময় মাপা, runbook | 36 |

**বোনাস:** AI voice bot দিয়ে "আমার order কোথায়?" ([Module 20](20-ai-voice-and-media-streaming.md)); chan_sip-এর পুরনো config migrate ([Module 09](09-chan-sip-and-migration.md))।

**পাশ করার শর্ত:** একজন অচেনা মানুষ আপনার README পড়ে একই জিনিস দাঁড় করাতে পারে।

---

## 39.4 Interview: ২০টা প্রশ্ন ও ছোট উত্তর

1. **SIP ও RTP-র তফাত?** SIP call বানায়-ভাঙে; RTP কণ্ঠ বহন করে। আলাদা port, প্রায়ই আলাদা পথ।
2. **One-way audio-র প্রথম সন্দেহ?** SDP-র `c=` লাইনে private IP, তারপর RTP firewall।
3. **Call ৩২ সেকেন্ডে কাটে?** 200 OK-র ACK আসছে না (T1×64)। Contact দেখব।
4. **Endpoint, AOR, auth?** কীভাবে কথা বলবে; কোথায় পাওয়া যাবে; কে সে প্রমাণ।
5. **`identify` কেন?** Trunk username দেয় না, IP দিয়ে চিনতে হয়।
6. **chan_sip কেন বাদ?** Single-thread, রক্ষণাবেক্ষণ ছিল না; Asterisk 21-এ সরানো, PJSIP নিয়েছে।
7. **`direct_media=yes`-এর ফল?** RTP সরাসরি যায়; CPU বাঁচে, কিন্তু recording/NAT-এ সমস্যা।
8. **AMI, AGI, ARI?** AMI = ঘটনা ও নিয়ন্ত্রণ (TCP); AGI = এক call-এর dialplan বাইরের script-এ; ARI = REST + WebSocket দিয়ে নিজের telephony app।
9. **CDR বনাম CEL?** সারাংশ বনাম প্রতিটা ঘটনা।
10. **AstDB না MySQL?** ছোট, স্থানীয়, দ্রুত flag → AstDB; report, relation, একাধিক server → DB।
11. **SIPS, TLS, SRTP?** TLS signaling ঢাকে, SRTP কণ্ঠ; `sips:` URI মানে পুরো পথেই TLS চাই।
12. **SRTP-তে SDES বনাম DTLS?** SDES key SDP-তে (TLS ছাড়া অর্থহীন); DTLS key media পথে, WebRTC-তে বাধ্যতামূলক।
13. **WebRTC-তে কী কী লাগে?** HTTPS, WSS, ICE, DTLS cert, rtcp-mux, Opus; প্রায়ই TURN।
14. **488 এলে?** Codec বা encryption মেলে না; দুই SDP পাশাপাশি দেখব।
15. **Toll fraud ঠেকানো?** লম্বা password, ACL, allowguest নেই, international আলাদা context, call limit, fail2ban, provider-এ খরচের সীমা।
16. **Jitter buffer?** এলোমেলো আসা packet সাজিয়ে সমান তালে বাজায়, বদলে সামান্য দেরি।
17. **Transcoding কেন এড়াব?** CPU ও মান দুটোই খায়; দুই পাশে একই codec দিই।
18. **১০০০ ফোনে scale?** Realtime DB, Kamailio সামনে, media rtpengine-এ, তারপর Asterisk বাড়াই।
19. **Upgrade-এর পরিকল্পনা?** UPGRADE.txt, test VM, SIPp, backup, rollback, কম ব্যস্ত সময়।
20. **শেষ বড় সমস্যাটা কীভাবে ধরেছিলেন?** নিজের গল্প তৈরি রাখুন: লক্ষণ → প্রমাণ (pcap) → কারণ → স্থায়ী সমাধান। ⭐

---

## 39.5 ৯০ দিনের roadmap

| সপ্তাহ | Module | ফল |
|---|---|---|
| ১–২ | 01–05 | দুই ফোনে কথা |
| ৩–৪ | 06–11 | নিজের অফিস PBX |
| ৫–৬ | 12–16 | Call center + report |
| ৭–৮ | 17–20 | নিজের telephony app |
| ৯–১০ | 21–25 | নিরাপদ, TLS/SRTP/WebRTC |
| ১১–১২ | 26–37 | Production চালানো ও সমস্যা ধরা |
| ১৩ | 39 | Capstone |

**প্রতিদিন ১৫ মিনিট:** একটা call-এর SIP flow sngrep-এ পড়ুন, প্রতিটা header-এর কারণ বলার চেষ্টা করুন। তিন মাস পর চোখ নিজেই ভুল ধরবে।

---

## 39.6 কোথায় শিখতে থাকবেন

| উৎস | কী |
|---|---|
| [docs.asterisk.org](https://docs.asterisk.org) | সরকারি document, version-ভিত্তিক |
| [community.asterisk.org](https://community.asterisk.org) | Forum; প্রশ্ন পড়া দারুণ অনুশীলন |
| [github.com/asterisk/asterisk](https://github.com/asterisk/asterisk) | Release, security advisory (Watch → Security alerts) ⭐ |
| "Asterisk: The Definitive Guide" (O'Reilly, 5th ed.) | ভিত্তির বই (কিছু অংশ পুরনো) |
| RFC 3261 (SIP), 3550 (RTP), 3711 (SRTP), 8866 (SDP) | মূল নিয়ম |
| AstriCon, Kamailio World, ClueCon | Conference talk |

### পাশাপাশি যা শিখলে দাম বাড়ে

Linux গভীরভাবে ([course](../linux/README.md)), Git ([course](../git-github/README.md)), Python + async, networking (VLAN, QoS), Kamailio, WebRTC, AI voice (STT/TTS/LLM)।

---

## 39.7 Expert-এর ১০ অভ্যাস

1. বদলের আগে backup, পরে commit।
2. একবারে **একটা** বদল।
3. অনুমান নয়, pcap।
4. `core show help`, `config show help`: internet-এর আগে নিজের version-এর সাহায্য।
5. Production-এ debug চালালে বন্ধ করার reminder।
6. প্রতি ঘটনার পর ৫ লাইনের বিবরণ।
7. প্রতি মাসে restore পরীক্ষা।
8. Security advisory-র email চালু।
9. Password কখনো ticket/chat-এ নয়।
10. "জানি না, দেখে বলছি" বলতে লজ্জা নেই।

---

## ✅ শেষ Checkpoint

- [ ] Capstone সম্পূর্ণ ও GitHub-এ
- [ ] ২০টা প্রশ্নের উত্তর নিজের ভাষায়
- [ ] Playbook-এর ৮টা ভাঙা system ১৫ মিনিটের মধ্যে ঠিক করেছি
- [ ] একজনকে SIP call flow বুঝিয়েছি

🎉 **অভিনন্দন!** এখানে পৌঁছে থাকলে আপনি শুধু Asterisk চালান না, বোঝেনও। এবার শেখান: শেখানোই শেষ module।

---

[⬅ পূর্ববর্তী: Cheatsheet: এক জায়গায় সব](38-cheatsheet.md) | [Course home](README.md)
