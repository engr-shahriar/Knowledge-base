# Asterisk Administrator: শূন্য থেকে Expert

> ২০ বছরের অভিজ্ঞ একজন Asterisk Architect-এর দৃষ্টিভঙ্গি থেকে লেখা ধাপে ধাপে একটি পূর্ণাঙ্গ course।
> Telephony সম্পর্কে কিছুই জানার দরকার **নেই**। প্রতিটি command-এর অংশ ও option কী করে, উদাহরণ দিয়ে সহজ ভাষায় ব্যাখ্যা করা হয়েছে। মূল config-গুলো আসল Asterisk 22 server-এ call করে পরীক্ষা করা, আর সেখানে ধরা পড়া ফাঁদগুলোও লেখা আছে।

---

## এই course কীভাবে ব্যবহার করবেন

1. **একটা VM বানান** (Debian 12/13 বা Ubuntu 24.04) আর দুটো softphone নিন ([Module 02](02-lab-and-installation.md))।
2. **ক্রমানুসারে এগোন।** প্রতিটি module আগেরটার উপর দাঁড়িয়ে।
3. **টাইপ করে শিখুন**, অন্তত প্রথমবার copy-paste নয়।
4. প্রতিটি module-এর শেষে **Checkpoint ও Practice** করুন।
5. কাজের সময় **[Cheatsheet](38-cheatsheet.md)** আর সমস্যায় **[Troubleshooting Playbook](37-troubleshooting-playbook.md)** খোলা রাখুন।
6. Linux নতুন হলে আগে [Linux course](../linux/README.md)-এর Beginner অংশ দেখে নিন।

### চিহ্নগুলোর মানে

| চিহ্ন | মানে |
|---|---|
| `*CLI>` | Asterisk console-এ টাইপ করুন (`sudo asterisk -rvvv`) |
| `;` | Asterisk config-এ comment |
| 🔴 / 🟠 | Red Hat পরিবার / Debian-Ubuntu পরিবার |
| ⭐ | খুব গুরুত্বপূর্ণ / প্রতিদিন লাগে |
| 💡 / ⚠️ | অভিজ্ঞতার টিপস / সতর্কতা |
| 🧪 | হাতে-কলমে অনুশীলন |

উদাহরণের `203.0.113.x`, `example.com`, `itsp-a` ও password সবই কাল্পনিক; নিজেরটা বসান।

---

## Roadmap

### Level 1: Beginner (কিছুই না জানা → নিজের PBX-এ call)

| # | Module | যা শিখবেন |
|---|---|---|
| 01 | [Telephony, VoIP ও Asterisk পরিচিতি](01-telephony-and-asterisk-basics.md) | PBX, VoIP, SIP/RTP-র ছবি, version ও LTS, পুরো course-এর মানচিত্র |
| 02 | [Lab তৈরি ও Asterisk Installation](02-lab-and-installation.md) | VM, package বনাম source, প্রতিটি build option, systemd, প্রথম পরীক্ষা |
| 03 | [Asterisk CLI, Config File ও Module](03-cli-config-and-modules.md) | CLI, config-এর নিয়ম, template, module load/reload, নিজের সাহায্য নিজে খোঁজা |
| 04 | [SIP ও RTP: শূন্য থেকে গভীরে](04-sip-and-rtp-fundamentals.md) | প্রতিটি SIP message ও header, SDP, call flow, RTP, response code |
| 05 | [PJSIP: প্রথম Extension ও প্রথম Call](05-pjsip-and-first-call.md) | endpoint/auth/aor, softphone, প্রথম call, ভুল হলে কী দেখবেন |
| 06 | [Dialplan: Asterisk-এর মগজ](06-dialplan-basics.md) | Context, extension, pattern, Dial-এর option, variable, include |
| 07 | [Dialplan Advanced: Function, শর্ত, Gosub ও Hangup Handler](07-dialplan-advanced.md) | Function, GotoIf, Gosub, loop, hangup handler, DIALSTATUS |

### Level 2: Intermediate (পূর্ণ অফিস PBX ও call center)

| # | Module | যা শিখবেন |
|---|---|---|
| 08 | [PJSIP in Depth: Trunk, Registration, Identify, Wizard](08-pjsip-in-depth.md) | Trunk, registration, identify, transport, qualify, wizard, BLF |
| 09 | [chan_sip ও PJSIP-এ Migration](09-chan-sip-and-migration.md) | sip.conf-এর সব দরকারি option, CLI, chan_sip → PJSIP migration |
| 10 | [NAT, Codec ও Audio Quality](10-nat-codec-and-audio-quality.md) | external address, local_net, SIP ALG, codec, jitter, QoS, one-way audio |
| 11 | [IVR, Voicemail, Transfer, Parking ও Conference](11-ivr-voicemail-features-confbridge.md) | IVR, বাংলা শব্দ, voicemail, transfer, parking, ConfBridge |
| 12 | [Queue ও Call Center](12-queue-and-call-center.md) | Strategy, agent login/pause, announcement, queue_log, SLA report |
| 13 | [Call Recording: নামকরণ, Rotation, Retention](13-call-recording-rotation-retention.md) | MixMonitor, নামকরণ, compress, rotation, archive ও retention script |

### Level 3: Advanced (Database, API ও programming)

| # | Module | যা শিখবেন |
|---|---|---|
| 14 | [AstDB: Asterisk-এর নিজের ছোট Database](14-astdb.md) | family/key/value, blacklist, call forward, CLI ও SQL, backup |
| 15 | [External Database: ODBC, func_odbc, Realtime](15-external-database-odbc-realtime.md) | MariaDB, unixODBC, func_odbc, realtime endpoint, আক্রমণ থেকে সুরক্ষা |
| 16 | [CDR ও CEL: Call-এর হিসাব ও ঘটনাপঞ্জি](16-cdr-and-cel.md) | CDR field, custom field, DB-তে CDR, CEL event, report SQL |
| 17 | [AGI ও FastAGI: Dialplan থেকে নিজের Program](17-agi-and-fastagi.md) | AGI protocol, Python AGI, FastAGI server |
| 18 | [AMI: Asterisk Manager Interface](18-ami.md) | manager.conf permission, event, Originate, asyncio client, security |
| 19 | [ARI: নিজের Telephony Application](19-ari.md) | Stasis, REST, WebSocket event, bridge, Python IVR app |
| 20 | [AI Voice ও Media Streaming: WebSocket, AudioSocket, External Media](20-ai-voice-and-media-streaming.md) | chan_websocket, AudioSocket, External Media, STT → LLM → TTS bot |

### Level 4: Expert (Security, TLS, SRTP, WebRTC)

| # | Module | যা শিখবেন |
|---|---|---|
| 21 | [Security ও ACL in Depth](21-security-and-acl.md) | Hacker কীভাবে ভাবে, acl.conf, PJSIP ACL, toll fraud, checklist |
| 22 | [Tool: Firewall ও fail2ban](22-firewall-and-fail2ban.md) | nftables ruleset, rate limit, fail2ban jail ও নিজের filter |
| 23 | [SIP over TLS ও SIPS](23-tls-and-sips.md) | Certificate, TLS transport, sips:, Let's Encrypt, handshake debug |
| 24 | [SRTP: কণ্ঠ Encryption](24-srtp.md) | SDES বনাম DTLS, 488, encryption প্রমাণ করা |
| 25 | [WebRTC: Browser থেকে Call (SIP over WebSocket)](25-webrtc-and-wss.md) | HTTPS/WSS, ICE/STUN/TURN, JsSIP phone, ধাপে ধাপে troubleshoot |

### Level 5: Operations ও Tool (log, debug, monitoring, HA)

| # | Module | যা শিখবেন |
|---|---|---|
| 26 | [Logging গভীরভাবে: logger.conf, Rotation, Retention](26-logging-in-depth.md) | logger.conf-এর প্রতিটি option, call-id, JSON, logrotate, নিরাপদ debug |
| 27 | [Remote Logging: rsyslog (TLS) ও Grafana Loki](27-remote-logging.md) | rsyslog TLS + disk queue, Loki + Alloy, LogQL, retention |
| 28 | [SIP Debugging গভীরভাবে](28-sip-debugging-in-depth.md) | pjsip logger/history/pcap, SIP code ও Q.850 সারণি, বাস্তব case |
| 29 | [Tool: sngrep (প্রতিদিনের সেরা বন্ধু)](29-sngrep.md) | Call flow ছবিতে, filter, diff, দুই leg একসাথে |
| 30 | [Tool: tcpdump, Wireshark, tshark](30-tcpdump-wireshark-tshark.md) | BPF, ring buffer, Wireshark-এ কণ্ঠ শোনা, tshark one-liner |
| 31 | [Tool: SIPp দিয়ে Test ও Load Testing](31-sipp-load-testing.md) | Login সহ scenario, CPS, ধারণক্ষমতা মাপা, smoke test |
| 32 | [Tool: Homer 11 ও HEP (SIP-এর CCTV recording)](32-homer-and-hep.md) | পুরনো call খোঁজা, HEP, heplify, command line search |
| 33 | [Tool: Prometheus + Grafana Monitoring](33-prometheus-grafana-monitoring.md) | Metrics, alert rule, PromQL, ASR/ACD graph |
| 34 | [Tool: FreePBX (Asterisk-এর Web GUI)](34-freepbx.md) | FreePBX 17, fwconsole, custom file, ভেতরে উঁকি |
| 35 | [Tool: Kamailio, rtpengine ও High Availability](35-kamailio-rtpengine-ha.md) | SIP proxy, dispatcher, media proxy, keepalived, failover |
| 36 | [Docker, Ansible, Backup ও Upgrade](36-docker-ansible-backup-upgrade.md) | Git-এ config, Dockerfile, Ansible, backup/restore, upgrade, runbook |

### Level 6: Mastery (Troubleshoot, Cheatsheet, Capstone)

| # | Module | যা শিখবেন |
|---|---|---|
| 37 | [Troubleshooting Playbook: সমস্যা → ধাপে ধাপে সমাধান](37-troubleshooting-playbook.md) | লক্ষণ → কারণ → সমাধান: register, call, কণ্ঠ, কাটা, hack |
| 38 | [Cheatsheet: এক জায়গায় সব](38-cheatsheet.md) | Command, option, code, port, config নমুনা, check script |
| 39 | [Expert হওয়ার পথ: Capstone, Interview, Roadmap](39-expert-path.md) | Design, capstone project, ২০ interview প্রশ্ন, ৯০ দিনের roadmap |

---

## বিশেষ বিষয় কোথায় পাবেন

| বিষয় | Module |
|---|---|
| AMI | [Module 18](18-ami.md) |
| ARI | [Module 19](19-ari.md) |
| AGI / FastAGI | [Module 17](17-agi-and-fastagi.md) |
| CEL ও CDR | [Module 16](16-cdr-and-cel.md) |
| AstDB | [Module 14](14-astdb.md) |
| External DB (MySQL/MariaDB, ODBC, Realtime) | [Module 15](15-external-database-odbc-realtime.md) |
| chan_sip | [Module 09](09-chan-sip-and-migration.md) |
| PJSIP | [Module 05](05-pjsip-and-first-call.md), [Module 08](08-pjsip-in-depth.md) |
| Logging | [Module 26](26-logging-in-depth.md) |
| Remote server-এ log | [Module 27](27-remote-logging.md) |
| Log rotation ও retention | [Module 26](26-logging-in-depth.md), [Module 27](27-remote-logging.md) |
| Recording, rotation, retention | [Module 13](13-call-recording-rotation-retention.md) |
| ACL | [Module 21](21-security-and-acl.md) |
| SIP debugging | [Module 28](28-sip-debugging-in-depth.md), [Module 29](29-sngrep.md), [Module 30](30-tcpdump-wireshark-tshark.md) |
| SIPS / SIP over TLS | [Module 23](23-tls-and-sips.md) |
| SRTP | [Module 24](24-srtp.md) |
| WebRTC, WebSocket (WSS) | [Module 25](25-webrtc-and-wss.md) |
| AI voice bot | [Module 20](20-ai-voice-and-media-streaming.md) |
| প্রতিদিনের tool | [Module 29](29-sngrep.md), [Module 30](30-tcpdump-wireshark-tshark.md), [Module 31](31-sipp-load-testing.md), [Module 32](32-homer-and-hep.md), [Module 33](33-prometheus-grafana-monitoring.md) |
| সমস্যা → সমাধান | [Module 37](37-troubleshooting-playbook.md) |
| Cheatsheet | [Module 38](38-cheatsheet.md) |

---

## Version নিয়ে নোট

Command ও version ডিসেম্বর ২০২৬-এ যাচাই করা। Course-এর ভিত্তি **Asterisk 22 LTS** (security fix ২০২৯ পর্যন্ত)। সর্বশেষ LTS হলো ২৪। chan_sip অংশ **Asterisk 20**-এর জন্য, কারণ ২১ থেকে chan_sip নেই; ২০-এর মেয়াদ অক্টোবর ২০২৭-এ শেষ। আপনার version-এ কোনো option আলাদা মনে হলে `core show help`, `core show application X` আর `config show help` দিয়ে মিলিয়ে নিন।

শুরু করুন: **[Module 01: Telephony, VoIP ও Asterisk পরিচিতি](01-telephony-and-asterisk-basics.md)** 🚀
