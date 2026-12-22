# Module 30: Tool: tcpdump, Wireshark, tshark

[⬅ পূর্ববর্তী: sngrep (প্রতিদিনের সেরা বন্ধু)](29-sngrep.md) | [Course home](README.md) | [পরবর্তী: SIPp দিয়ে Test ও Load Testing ➡](31-sipp-load-testing.md)

**Level:** Expert · **সময়:** ৪ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 30.1 কে কী করে

| Tool | উপমা | কখন |
|---|---|---|
| `tcpdump` | CCTV-র recorder | Server-এ packet ধরা; সব Linux-এ আছে |
| **Wireshark** | Video editor | নিজের PC-তে pcap খুলে বিশ্লেষণ, **কণ্ঠ শোনা** |
| `tshark` | Wireshark-এর command line | Script, server-এ দ্রুত উত্তর |
| `dumpcap` | শুধু recorder, ring buffer সহ | দিনভর ধরে রাখা |

> **"Packet মিথ্যা বলে না।"** Provider বলছে "আমরা পাঠিয়েছি", আপনি বলছেন "পাইনি"। pcap-ই বিচারক।

---

## 30.2 tcpdump ⭐

```
sudo tcpdump  -i any  -nn  -s0  -w /tmp/call.pcap  'udp port 5060 or udp portrange 10000-20000'
               │       │    │     │                  └─ BPF filter: কোন packet
               │       │    │     └─ file-এ লেখো (পর্দায় নয়)
               │       │    └─ পুরো packet (কেটে নয়)
               │       └─ IP/port-কে নামে বদলিও না (দ্রুত, পরিষ্কার)
               └─ সব interface
```

| Option | কাজ |
|---|---|
| `-i eth0` / `any` | কোন card |
| `-nn` | নাম খোঁজা বন্ধ |
| `-A` | ASCII-তে পর্দায় (SIP পড়া যায়) |
| `-w` / `-r` | file-এ লেখা / file পড়া |
| `-c 100` | ১০০ packet পর থামো |
| `-C 100 -W 20` | ১০০ MB করে ২০টা file ঘুরিয়ে (ring) |
| `-G 3600 -w 'sip-%H.pcap'` | প্রতি ঘণ্টায় নতুন file; নামে `%H` থাকায় পরদিন একই নামের উপর লেখে |
| `-Z user` | File-এর মালিক |

### Filter-এর নমুনা

```bash
sudo tcpdump -nn -i any -A 'udp port 5060 and host 203.0.113.10'       # provider-এর SIP পড়া
sudo tcpdump -nn -i any 'host 192.168.10.51 and udp portrange 10000-20000'   # RTP আসছে তো?
sudo tcpdump -nn -i any 'icmp[icmptype] == icmp-unreach'               # "port unreachable" ⭐
sudo tcpdump -nn -i any 'tcp port 5061 and tcp[tcpflags] & (tcp-syn|tcp-rst) != 0'   # TLS connection শুরু/প্রত্যাখ্যান
```

### এক লাইনের RTP দিক পরীক্ষা ⭐

```bash
sudo timeout 5 tcpdump -nn -i any 'udp portrange 10000-20000' 2>/dev/null |
  grep -oE 'IP [0-9.]+ > [0-9.]+' | sort | uniq -c
```

```
    250 IP 192.168.10.10.14522 > 192.168.10.51.11800
    248 IP 192.168.10.51.11800 > 192.168.10.10.14522
```

৫ সেকেন্ডে প্রতি দিকে ~২৫০ (২০ ms-এ একটা = সেকেন্ডে ৫০)। **এক দিক শূন্য = one-way audio-র প্রমাণ।**

---

## 30.3 দিনভর ধরে রাখা: "মাঝে মাঝে হয়" সমস্যার ওষুধ

```bash
sudo dumpcap -i any -f 'udp port 5060' -b filesize:102400 -b files:50 -w /var/captures/sip.pcapng
```

| অংশ | মানে |
|---|---|
| `-f` | BPF filter (শুধু SIP; কণ্ঠ নয়) |
| `-b filesize:102400` | প্রতি file ১০০ MB (একক kB) |
| `-b files:50` | সর্বোচ্চ ৫০টা, তারপর সবচেয়ে পুরনোটা মুছে |

মোট ৫ GB-র বেশি কখনো নয়। systemd service বানিয়ে রাখুন। গ্রাহক কাল "গতকাল ৩টায় কেটেছে" বললে প্রমাণ হাতে।

```bash
editcap -A "2026-12-22 15:00:00" -B "2026-12-22 15:05:00" in.pcapng out.pcapng   # সময় ধরে কাটা
mergecap -w all.pcapng a.pcapng b.pcapng                                         # জোড়া
```

🔐 RTP ধরা মানে কথোপকথন record করা। অনুমতি ও আইন মানুন, কাজ শেষে মুছুন।

---

## 30.4 Wireshark: PC-তে বিশ্লেষণ

```powershell
scp admin@192.168.10.10:/tmp/call.pcap .        # Windows PowerShell / Linux দুটোতেই
```

### সবচেয়ে দরকারি menu ⭐

| Menu | কী পাবেন |
|---|---|
| **Telephony → VoIP Calls** | সব call; একটা বেছে **Flow Sequence** বা **Play Streams** |
| **Telephony → RTP → RTP Streams** | Loss, jitter, SSRC |
| **RTP Streams → Analyze** | প্রতি packet-এর delta, jitter graph |
| **Telephony → SIP Statistics** | কত 200, কত 503 |
| **Statistics → I/O Graph** | সময় ধরে traffic |

**কণ্ঠ শোনা:** VoIP Calls → call বাছুন → Play Streams → ▶। G.711 সরাসরি বাজে। **SRTP হলে শুধু শোঁ শোঁ**, এটা বরং প্রমাণ যে encryption কাজ করছে।

### Display filter

| Filter | কী |
|---|---|
| `sip` | সব SIP |
| `sip.Method == "INVITE"` | INVITE |
| `sip.Status-Code >= 400` ⭐ | সব ব্যর্থতা |
| `sip.Call-ID contains "8a3f"` | এক call |
| `sip.from.user == "1001"` | 1001-এর |
| `sip.r-uri.user contains "01711"` | এই নম্বরে |
| `sdp` | SDP-ওয়ালা message |
| `rtp.marker == 1` | কথার শুরু |
| `rtpevent` | DTMF ⭐ |
| `stun` / `dtls` | WebRTC |
| `icmp.type == 3` | Unreachable |

⚠️ দুই রকম filter গুলাবেন না: ধরার সময় **BPF** (`udp port 5060`), দেখার সময় **display filter** (`sip`)।

**RTP চেনে না?** SDP ছাড়া শুধু RTP ধরলে Wireshark "UDP" দেখায়। ডান click → Decode As → RTP।

---

## 30.5 RTP বিশ্লেষণের সংখ্যা

| মাপ | ভালো | খারাপ | মানে |
|---|---|---|---|
| Loss | < 1% | > 3% | Network drop |
| Max jitter | < 20 ms | > 50 ms | Congestion, QoS নেই, WiFi |
| Max delta | ~20 ms | > 200 ms | মাঝে বিরতি |
| Sequence error | 0 | > 0 | ক্রম উল্টো, দুই পথ |

**কোথায় loss হচ্ছে ধরা:** একই সময় PBX-এ ও ফোনের switch port-এ দুটো capture নিন। PBX-এ loss আছে কিন্তু ফোনের কাছে নেই → মাঝের network দোষী।

---

## 30.6 tshark: দ্রুত উত্তর ⭐

```bash
sudo apt install -y tshark

# সব SIP code ও method-এর গণনা
tshark -r call.pcap -q -z sip,stat

# সব RTP stream: loss, jitter
tshark -r call.pcap -o rtp.heuristic_rtp:TRUE -q -z rtp,streams

# ব্যর্থ call-এর তালিকা
tshark -r call.pcap -Y 'sip.CSeq.method=="INVITE" && sip.Status-Code>=400' \
  -T fields -E header=y -E separator=' | ' \
  -e frame.time -e ip.src -e sip.Status-Line -e sip.to.user -e sip.Call-ID

# DTMF: কোন key
tshark -r call.pcap -Y 'rtpevent.end_of_event==1' -T fields -e frame.time_relative -e ip.src -e rtpevent.event_id

# এক call আলাদা file-এ
tshark -r all.pcap -Y 'sip.Call-ID=="8a3f@192.168.10.51"' -w one.pcap
```

| Option | কাজ |
|---|---|
| `-r` | File পড়ো |
| `-Y '...'` | Display filter |
| `-T fields -e X` | শুধু এই field |
| `-E header=y -E separator=...` | Column-এর নাম ও বিভাজক |
| `-q -z X` | Packet না দেখিয়ে শুধু পরিসংখ্যান X |

আসল output (lab):

```
* SIP Status Codes in reply packets
  SIP 200 OK              :     3 Packets
  SIP 100 Trying          :     1 Packets
  SIP 401 Unauthorized    :     1 Packets
* List of SIP Request methods
  INVITE : 2   ACK : 2   OPTIONS : 3   BYE : 1
* Average setup time 2 ms
```

---

## 30.7 Network পরীক্ষার ছোট হাতিয়ার

```bash
mtr -rwzc 100 203.0.113.10        # -r report, -w চওড়া, -z AS নম্বর, -c 100 packet: কোন hop-এ loss
mtr -u -P 5060 -rwc 50 203.0.113.10   # UDP 5060 দিয়ে (ICMP বন্ধ থাকলে)
ss -lunp | grep asterisk          # কোন UDP port-এ শুনছে
ss -unap state all '( sport = :5060 )'
nstat -az | grep -E 'UdpRcvbufErrors|UdpInErrors'   # ⭐ kernel UDP ফেলছে?
ethtool -S eth0 | grep -iE 'drop|err' | grep -v ': 0'
```

`UdpRcvbufErrors` বাড়তে থাকলে server চাপে, packet kernel-এই পড়ে যাচ্ছে।

⚠️ mtr-এ মাঝের hop-এ loss কিন্তু **শেষ hop-এ ০%** হলে সমস্যা নেই; ওই router শুধু ICMP-কে কম গুরুত্ব দেয়।

---

## 30.8 Troubleshooting

| লক্ষণ | কারণ |
|---|---|
| `permission denied` (file লিখতে) | tcpdump নিজের user-এ নেমে যায়; `/tmp`-এ লিখুন বা `-Z root` |
| pcap ফাঁকা | ভুল interface বা VLAN: `-i any`, filter-এ `vlan and` |
| Checksum error সব packet-এ | Offload, স্বাভাবিক |
| `packets dropped by kernel` | Filter দিন, `-B 8192`, file-এ লিখুন |
| `nft`-এ drop, তবু tcpdump-এ আসে | tcpdump firewall-এর **আগে** দেখে। তাই "tcpdump-এ আছে, Asterisk-এ নেই" = firewall ⭐ |

---

## ✅ Checkpoint

- [ ] SIP + RTP একসাথে ধরে PC-তে আনতে পারি
- [ ] Wireshark-এ call শুনতে ও flow দেখতে পারি
- [ ] Loss/jitter পড়তে পারি
- [ ] "tcpdump-এ আছে, Asterisk-এ নেই" মানে জানি

## 🧪 Practice

1. একটা call ধরে Wireshark-এ শুনুন। তারপর SRTP চালু করে একই চেষ্টা।
2. IVR-এ key চাপুন, tshark দিয়ে `event_id` বের করুন।
3. `sudo tc qdisc add dev eth0 root netem loss 5% delay 80ms 30ms` দিয়ে network খারাপ করে RTP analysis দেখুন। শেষে `sudo tc qdisc del dev eth0 root`।

---

[⬅ পূর্ববর্তী: sngrep (প্রতিদিনের সেরা বন্ধু)](29-sngrep.md) | [Course home](README.md) | [পরবর্তী: SIPp দিয়ে Test ও Load Testing ➡](31-sipp-load-testing.md)
