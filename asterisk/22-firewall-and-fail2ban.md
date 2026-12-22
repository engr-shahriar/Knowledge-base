# Module 22: Tool: Firewall ও fail2ban

[⬅ পূর্ববর্তী: Security ও ACL in Depth](21-security-and-acl.md) | [Course home](README.md) | [পরবর্তী: SIP over TLS ও SIPS ➡](23-tls-and-sips.md)

**Level:** Expert · **সময়:** ৩ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 22.1 কোন port কার জন্য

| Port | কী | কাদের জন্য খুলবেন |
|---|---|---|
| UDP/TCP 5060 | SIP | LAN, VPN, provider-এর IP |
| TCP 5061 | SIP TLS | দূরের ফোন (fail2ban সহ) |
| UDP 10000–20000 | RTP | সাধারণত সবার জন্য (কণ্ঠ যেকোনো IP থেকে আসে) |
| TCP 8089 | WSS (WebRTC) | Browser user |
| TCP 8088 | HTTP/ARI | ❌ শুধু 127.0.0.1 |
| TCP 5038 | AMI | ❌ শুধু 127.0.0.1 |
| UDP 4569 | IAX2 | লাগলে নির্দিষ্ট IP |

---

## 22.2 nftables: পূর্ণ উদাহরণ ⭐

`/etc/nftables.conf`:

```
#!/usr/sbin/nft -f
table inet pbx
delete table inet pbx

table inet pbx {
  set trusted {
    type ipv4_addr; flags interval
    elements = { 192.168.10.0/24, 10.8.0.0/24 }
  }
  set itsp {
    type ipv4_addr
    elements = { 203.0.113.10, 203.0.113.11 }
  }
  set sip_flood {
    type ipv4_addr; flags dynamic,timeout; timeout 1h
  }

  chain input {
    type filter hook input priority filter; policy drop;
    ct state established,related accept
    ct state invalid drop
    iif "lo" accept
    ip protocol icmp accept
    meta l4proto ipv6-icmp accept

    ip saddr @trusted tcp dport 22 accept
    ip saddr @trusted meta l4proto { tcp, udp } th dport { 5060, 5061 } accept
    ip saddr @itsp udp dport 5060 accept

    # অচেনা scanner: পরিচিত User-Agent
    udp dport 5060 @th,64,56 0x4f5054494f4e53 limit rate over 5/second drop comment "OPTIONS flood"

    # দূরের ফোন ও WebRTC: প্রতি IP মিনিটে ৩০ নতুন connection
    tcp dport { 5061, 8089 } ct state new add @sip_flood { ip saddr limit rate over 30/minute } drop
    tcp dport { 5061, 8089 } accept

    udp dport 10000-20000 accept
    limit rate 5/minute log prefix "pbx-drop: "
  }
}
```

| অংশ | মানে |
|---|---|
| `table inet` | IPv4 + IPv6 একসাথে |
| `delete table` (আগে খালি table) | বারবার চালালেও শুধু নিজেরটা বদলায়, fail2ban/Docker-এর rule ছোঁয় না |
| `policy drop` | না মিললে ফেলো |
| `set ... flags interval` | CIDR রাখা যায় |
| `th dport` | TCP/UDP দুটোর port |
| `add @set { ip saddr limit rate over ... }` | প্রতি IP আলাদা হিসাব |
| `@th,64,56 0x4f50...` | UDP payload-এর প্রথম ৭ byte = "OPTIONS" |

```bash
sudo nft -c -f /etc/nftables.conf      # -c = শুধু যাচাই, প্রয়োগ নয় ⭐
sudo nft -f /etc/nftables.conf
sudo nft list table inet pbx
sudo systemctl enable nftables
```

⚠️ দূর থেকে করলে নিরাপত্তা জাল: `echo 'nft delete table inet pbx' | sudo at now + 5 minutes`। ঠিক থাকলে `sudo atrm <নম্বর>`।

nftables/iptables/firewalld-এর ভিত্তি: [Linux course, Module 17–18](../linux/18-nftables-firewalld-ufw.md)।

### Conntrack ও RTP

ব্যস্ত server-এ হাজার RTP stream conntrack table ভরে ফেলে (`nf_conntrack: table full, dropping packet`): `sysctl -w net.netfilter.nf_conntrack_max=262144`।

---

## 22.3 fail2ban কী করে

```
security.log ──► filter (regex) ──► jail (৫ মিনিটে ৫ বার?) ──► action (IP ban)
```

```bash
sudo apt install -y fail2ban            # 🟠
sudo dnf install -y epel-release && sudo dnf install -y fail2ban     # 🔴
```

`/etc/fail2ban/jail.d/asterisk.local`:

```ini
[asterisk]
enabled  = true
backend  = auto
logpath  = /var/log/asterisk/security.log
port     = 5060,5061,8089
maxretry = 5
findtime = 10m
bantime  = 1d
bantime.increment = true
bantime.maxtime   = 30d
ignoreip = 127.0.0.1/8 ::1 192.168.10.0/24 10.8.0.0/24 203.0.113.10 203.0.113.11
banaction = nftables-allports
```

| Option | কাজ |
|---|---|
| `logpath` | ⚠️ **নিচের ফাঁদ পড়ুন** |
| `findtime` + `maxretry` | ১০ মিনিটে ৫ বার ব্যর্থ |
| `bantime.increment` | বারবার এলে শাস্তি বাড়ে |
| `ignoreip` ⭐ | অফিস ও **provider** কখনো ban নয় |
| `banaction=nftables-allports` | সব port বন্ধ; UDP-ও |

### ⚠️ Lab-এ ধরা পড়া তিনটা ফাঁদ

1. **Default logpath ভুল।** fail2ban-এর jail.conf-এ asterisk-এর `logpath = /var/log/asterisk/messages`, কিন্তু আধুনিক Asterisk লেখে `messages.log`-এ। File নেই, তাই jail কিছুই ধরে না।
2. **ACL-এ আটকানো IP ধরে না।** তৈরি filter-এ `did not pass ACL test` লাইনের regex নেই। চাইলে নিজের filter লাগবে (নিচে)।
3. **তারিখের format।** `logger.conf`-এ `dateformat=%F %T.%3q` ঠিক চলে; অদ্ভুত format দিলে fail2ban সময় বোঝে না।

### নিজের filter: ACL scanner

`/etc/fail2ban/filter.d/asterisk-acl.conf`:

```ini
[Definition]
failregex = WARNING\[\d+\](?:\[C-[\da-f]+\])? res_pjsip_acl\.c: Incoming SIP message from <HOST>:\d+ did not pass ACL test
ignoreregex =
```

`<HOST>` = IP যেখানে থাকে, fail2ban সেটাই ধরে। Jail:

```ini
[asterisk-acl]
enabled  = true
filter   = asterisk-acl
logpath  = /var/log/asterisk/messages.log
maxretry = 10
findtime = 10m
bantime  = 7d
banaction = nftables-allports
```

---

## 22.4 যাচাই ⭐ (চালু করলেই শেষ নয়)

```bash
sudo fail2ban-regex /var/log/asterisk/security.log asterisk
# Lines: 19 lines, 0 ignored, 13 matched, 6 missed     ← lab-এর আসল ফল
sudo fail2ban-client -t                               # config ঠিক?
sudo systemctl restart fail2ban
sudo fail2ban-client status asterisk
```

`0 matched`, অথচ log-এ ব্যর্থ login আছে? Filter/format সমস্যা। (`6 missed` এখানে স্বাভাবিক: `ChallengeSent`, `SuccessfulAuth`।)

আসল পরীক্ষা: অন্য machine থেকে ভুল password-এ ৬ বার register করে দেখুন ban হয় কিনা।

| Command | কাজ |
|---|---|
| `fail2ban-client status asterisk` | কারা ban |
| `fail2ban-client set asterisk unbanip 1.2.3.4` | মুক্তি ⭐ |
| `fail2ban-client set asterisk banip 1.2.3.4` | হাতে ban |
| `fail2ban-client get asterisk ignoreip` | সাদা তালিকা |
| `tail -f /var/log/fail2ban.log` | কী ঘটছে |

---

## 22.5 Troubleshooting

| লক্ষণ | কারণ |
|---|---|
| অফিসের সব ফোন হঠাৎ মৃত | এক ফোনে পুরনো password, পুরো অফিসের public IP ban → `ignoreip` |
| Ban হয়েছে, তবু packet আসছে | UDP conntrack আগেরটা চলছে: `conntrack -D -s 1.2.3.4`; বা action শুধু TCP |
| `Have not found any log file for asterisk jail` | logpath ভুল |
| আগে `sudo asterisk -rx "logger rotate"`-এর পর থামে | File বদলেছে; `backend=auto` নিজেই ধরে, নয়তো reload |

💡 আরও আধুনিক বিকল্প: **CrowdSec**, যা দুনিয়া জুড়ে ধরা পড়া আক্রমণকারীর তালিকা ভাগ করে। Asterisk-এর collection আছে।

---

## ✅ Checkpoint

- [ ] কোন port কার জন্য
- [ ] `nft -c -f` আগে
- [ ] fail2ban-এর logpath ফাঁদ
- [ ] `fail2ban-regex` দিয়ে প্রমাণ

## 🧪 Practice

1. উপরের nftables config আপনার IP দিয়ে বদলে প্রয়োগ করুন (console খোলা রেখে)।
2. ভুল password-এ নিজেকে ban করান, তারপর unban।
3. ACL filter বসিয়ে `fail2ban-regex` দিয়ে match প্রমাণ করুন।

---

[⬅ পূর্ববর্তী: Security ও ACL in Depth](21-security-and-acl.md) | [Course home](README.md) | [পরবর্তী: SIP over TLS ও SIPS ➡](23-tls-and-sips.md)
