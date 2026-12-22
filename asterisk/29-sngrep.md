# Module 29: Tool: sngrep (প্রতিদিনের সেরা বন্ধু) ⭐

[⬅ পূর্ববর্তী: SIP Debugging গভীরভাবে](28-sip-debugging-in-depth.md) | [Course home](README.md) | [পরবর্তী: tcpdump, Wireshark, tshark ➡](30-tcpdump-wireshark-tshark.md)

**Level:** Intermediate · **সময়:** ২ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 29.1 sngrep কী

sngrep terminal-এ SIP call-কে **ছবি** (তীর আঁকা flow) বানিয়ে দেখায়। SIP logger-এ হাজার লাইন পড়ার বদলে এক নজরে বোঝা যায় কে কী বলেছে। বেশিরভাগ VoIP admin দিনে সবচেয়ে বেশি এটাই খোলেন।

```bash
sudo apt install -y sngrep                       # 🟠
sudo dnf install -y epel-release && sudo dnf install -y sngrep   # 🔴 (EPEL-এ না থাকলে source থেকে)
sudo sngrep
```

---

## 29.2 Command line option

```
sudo sngrep  -d eth0   -c   -r   -O /tmp/a.pcap   '01711'   port 5060
              │        │    │     │                 │         └─ BPF filter: কোন packet ধরবে
              │        │    │     │                 └─ match: message-এ এই লেখা থাকলে
              │        │    │     └─ একই সাথে file-এ রাখো
              │        │    └─ RTP-ও ধরো
              │        └─ শুধু INVITE দিয়ে শুরু (call), REGISTER/OPTIONS বাদ
              └─ কোন network card (any = সব)
```

| Option | কাজ | উদাহরণ |
|---|---|---|
| `-c` ⭐ | শুধু call | `sudo sngrep -c` |
| `-r` | RTP সহ (কণ্ঠ শোনার জন্য pcap-এ) | `sudo sngrep -cr` |
| `-I file` | পুরনো pcap খোলো | `sngrep -I case.pcap` |
| `-O file` | pcap-এ লেখো | |
| `-N -q` | পর্দা ছাড়া, শুধু ধরো | `sudo sngrep -Nq -O /tmp/a.pcap port 5060` |
| `-l 5000 -R` | ৫০০০ dialog পর্যন্ত, তারপর পুরনো ফেলে ঘোরে | ব্যস্ত server-এ |
| `-i` | match-এ ছোট/বড় হাত সমান | |
| `-v` | match উল্টো | `sngrep -v 'OPTIONS'` |
| `-B 20` | Kernel buffer ২০ MB (packet drop কমায়) | |
| `-H udp:10.0.0.9:9060` | Homer-এ পাঠাও ([Module 32](32-homer-and-hep.md)) | |
| `-k key.pem` | RSA key দিয়ে TLS খোলা | ⚠️ আধুনিক TLS-এ কাজ করে না (29.6) |

### প্রতিদিনের নমুনা

```bash
sudo sngrep -c port 5060                         # সব call
sudo sngrep -c '01711223344'                     # এই নম্বরের call
sudo sngrep host 203.0.113.10                    # শুধু provider
sudo sngrep -c '1001' host 192.168.10.51 and port 5060
```

---

## 29.3 প্রথম পর্দা: call-এর তালিকা

```
     Idx  Method    SIP From           SIP To              Msgs  Source              Destination         Call State
[ ]  1    INVITE    1001@192.168.10.10 01711@192.168.10.10 14    192.168.10.51:5060  192.168.10.10:5060  COMPLETED
[ ]  2    INVITE    1002@192.168.10.10 1003@192.168.10.10  9     192.168.10.52:5060  192.168.10.10:5060  IN CALL
[ ]  3    INVITE    9999@pbx           900442…@pbx         3     45.x.x.x:5071       192.168.10.10:5060  REJECTED
```

| State | মানে |
|---|---|
| `CALL SETUP` | রিং হচ্ছে |
| `IN CALL` | কথা চলছে |
| `COMPLETED` | স্বাভাবিক শেষ |
| `CANCELLED` | ধরার আগে caller কেটেছে |
| `REJECTED` | প্রত্যাখ্যাত (4xx/5xx/6xx) |
| `BUSY` | 486 |
| `DIVERTED` | 3xx |

| Key | কাজ |
|---|---|
| `↑ ↓`, `j k` | চলা |
| **Enter** | এই call-এর flow |
| **Space** ⭐ | Call বাছাই (একাধিক), তারপর Enter = **দুই leg একসাথে** |
| `F4` / `x` ⭐ | Extended flow: সম্পর্কিত leg (`X-Call-ID`) সহ |
| `F7` / `f` | Filter (From, To, method, IP) |
| `F3` / `/` | তালিকায় খোঁজা |
| `F2` / `s` | pcap/txt হিসেবে save |
| `F6` / `r` | কাঁচা message |
| `F5` | তালিকা মোছা |
| `p` | Pause |
| `i` | পরিসংখ্যান |
| `<` `>` `z` | কোন column ধরে sort, উল্টো |
| `A` | নতুন call-এ autoscroll |
| `F10` / `t` | Column বাছাই |
| `F8` / `o` | Settings |
| `q` / Esc | পেছনে |
| `F1` / `h` | সাহায্য |

---

## 29.4 Flow পর্দা

```
        192.168.10.51:5060      192.168.10.10:5060        203.0.113.10:5060
          ──────┬─────            ──────┬─────              ──────┬─────
 10:15:03.01    │  INVITE (SDP)         │                         │
                │ ────────────────────► │                         │
 +0.002         │  401 Unauthorized     │                         │
                │ ◄──────────────────── │                         │
 +0.004         │  INVITE (SDP)         │                         │
                │ ────────────────────► │                         │
 +0.010         │                       │  INVITE (SDP)           │
                │                       │ ──────────────────────► │
 +0.210         │                       │  183 (SDP)              │
                │                       │ ◄────────────────────── │
```

| Key | কাজ |
|---|---|
| `↑ ↓` | এক message থেকে আরেক, ডানে পুরো message |
| **Enter** | Message বড় করে |
| **Space** (দুটোতে) ⭐ | দুই message-এর **পার্থক্য** (diff) পাশাপাশি |
| `d` / `F2` | SDP-র তথ্য (codec, IP:port) তীরের উপরে |
| `m` / `F3` | RTP stream দেখাও |
| `D` | শুধু SDP-ওয়ালা message |
| `w` | সময়: আগেরটা থেকে / প্রথমটা থেকে |
| `s` | (message পর্দায়) save |
| `c` | রঙের নিয়ম বদল (method, Call-ID, CSeq) |
| `9` / `0` | ডানের message অংশ বড়/ছোট |

---

## 29.5 পাঁচটা বাস্তব ব্যবহার ⭐

**১. দুই leg পাশাপাশি।** PBX এক call-এর জন্য দুটো Call-ID বানায় (ফোন→PBX, PBX→trunk)। তালিকায় দুটোতেই Space, তারপর Enter।

💡 sngrep নিজে থেকে মেলাতে পারে যদি trunk-এ `X-Call-ID` header যায়:

```ini
[add-xcid]
exten => s,1,Set(PJSIP_HEADER(add,X-Call-ID)=${ARG1})
 same => n,Return()

[internal]
exten => _01XXXXXXXXX,1,Set(CID=${CHANNEL(pjsip,call-id)})
 same => n,Dial(PJSIP/${EXTEN}@itsp-a,45,b(add-xcid^s^1(${CID})))
```

এবার `F4` চাপলেই পুরো পথ।

**২. One-way audio:** INVITE ও 200 OK-তে `d` চেপে IP দেখুন। কোনো একটায় `192.168.x.x` বাইরের দিকে গেছে? পেয়ে গেছেন।

**৩. কেন 401-এর পর আবার 401:** দুটো INVITE-এ Space দিয়ে diff; `Authorization` header-এ username দেখুন।

**৪. Password brute force:** `sudo sngrep` (‑c ছাড়া), `F7` → Method = REGISTER। এক IP থেকে শত REGISTER → fail2ban।

**৫. প্রমাণ পাঠানো:** Call-এ Space → `F2` → pcap save → provider-কে পাঠান।

---

## 29.6 TLS call দেখব কীভাবে

`-k` শুধু পুরনো RSA key exchange-এ কাজ করে। আজকের TLS (ECDHE, TLS 1.3) forward secrecy ব্যবহার করে, private key থাকলেও খোলা যায় না। বিকল্প:

1. `pjsip set logger pcap /tmp/tls.pcap`, তারপর `sngrep -I /tmp/tls.pcap` ⭐
2. HEP দিয়ে Homer-এ পাঠানো ([Module 32](32-homer-and-hep.md))

---

## 29.7 `~/.sngreprc`: নিজের মতো

```
set capture.device any
set capture.limit 10000
set capture.rotate on
set sip.calls on
set cf.sdpinfo on
set savepath /root/captures
```

যাচাই: `sngrep -D` (সব setting ও key ছাপায়)।

---

## 29.8 Troubleshooting

| লক্ষণ | কারণ |
|---|---|
| তালিকা ফাঁকা | ভুল interface (`-d any`); SIP TLS-এ যাচ্ছে; port 5060 নয় |
| `Couldn't open device` | `sudo` লাগবে |
| পুরনো call নেই | sngrep শুধু চালু থাকা অবস্থার packet দেখে। আগেরটার জন্য pcap বা Homer |
| অক্ষর ভাঙা | `export LANG=C.UTF-8`; `TERM=xterm-256color` |
| কিছু message নেই | Drop হচ্ছে: `-B 20`, BPF filter দিন |
| Docker-এ কিছু নেই | Host-এ `-d any`; container-এ `NET_RAW` |

⚠️ ব্যস্ত server-এ দিনভর `-r` দিয়ে খোলা রাখবেন না, memory ভরে।

---

## ✅ Checkpoint

- [ ] নম্বর দিয়ে call খুঁজে flow দেখতে পারি
- [ ] দুই leg একসাথে, দুই message-এর diff দেখতে পারি
- [ ] pcap save ও খোলা পারি
- [ ] TLS-এর বিকল্প জানি

## 🧪 Practice

1. একটা সফল, একটা busy ও একটা ভুল password call করুন। তালিকার state দেখে চিনুন।
2. `X-Call-ID` header বসিয়ে `F4` দিয়ে দুই leg দেখুন।
3. `sudo sngrep -Nq -O /tmp/t.pcap` চালিয়ে call করুন, তারপর `sngrep -I`।

---

[⬅ পূর্ববর্তী: SIP Debugging গভীরভাবে](28-sip-debugging-in-depth.md) | [Course home](README.md) | [পরবর্তী: tcpdump, Wireshark, tshark ➡](30-tcpdump-wireshark-tshark.md)
