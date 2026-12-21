# Module 17: iptables in Depth

[⬅ পূর্ববর্তী: Network Configuration](16-network-configuration.md) | [Course home](README.md) | [পরবর্তী: nftables, firewalld ও ufw ➡](18-nftables-firewalld-ufw.md)

**Level:** Advanced · **সময়:** ৪–৫ ঘণ্টা · **Hands-on:** হ্যাঁ (⚠️ console access রাখুন, নিজেকে lock out করা খুব সহজ)

---

## 17.1 Netfilter, iptables ও আজকের বাস্তবতা

- **Netfilter** = Linux kernel-এর ভেতরের packet-ছাঁকনি ব্যবস্থা (আসল firewall)।
- **iptables** = সেই kernel-কে rule দেওয়ার পুরনো user-space tool (২০০১ থেকে)।
- **nftables** (`nft`) = নতুন প্রজন্মের tool ও kernel subsystem (Module 18)।

> **২০২৬-এর বাস্তবতা:** RHEL 9/10, Debian 11+, Ubuntu 20.10+ এ `iptables` command আসলে **`iptables-nft`**: একই পুরনো syntax, কিন্তু পেছনে nftables-এ rule লেখে। `iptables -V` চালালে দেখবেন `(nf_tables)`। পুরনো `(legacy)` backend ধীরে ধীরে বিদায় নিচ্ছে।

তাহলে iptables কেন গভীরভাবে শিখবেন?
1. Docker, Kubernetes (kube-proxy), fail2ban, অনেক script এখনও iptables syntax ব্যবহার করে।
2. হাজার হাজার পুরনো server, tutorial ও StackOverflow উত্তর iptables-এ।
3. Table/chain/hook-এর ধারণা nftables, firewalld সবকিছুর ভিত্তি। এটা বুঝলে বাকি সব সহজ।

---

## 17.2 মূল ধারণা: Table, Chain, Rule, Target

**উপমা:** একটা অফিস ভবনের নিরাপত্তা ব্যবস্থা।
- **Table** = নিরাপত্তার বিভাগ (তল্লাশি বিভাগ, ঠিকানা-বদল বিভাগ)
- **Chain** = চেকপয়েন্ট (প্রধান ফটক, বের হওয়ার দরজা, ভেতর দিয়ে পার হওয়া)
- **Rule** = চেকপয়েন্টের রক্ষীর তালিকার একটা নির্দেশ ("লাল ব্যাজ থাকলে ঢুকতে দাও")
- **Target** = সিদ্ধান্ত (ঢুকতে দাও, ফেরত পাঠাও, চুপচাপ সরিয়ে দাও)

### Table

| Table | কাজ | Chain |
|---|---|---|
| **filter** (default) | ⭐ packet ঢুকতে/বের হতে দেবে কিনা | INPUT, FORWARD, OUTPUT |
| **nat** | ঠিকানা বদল (NAT, port forward) | PREROUTING, OUTPUT, POSTROUTING (+INPUT) |
| **mangle** | packet-এর header বদল (TTL, mark, QoS) | সব পাঁচটা |
| **raw** | connection tracking থেকে বাদ দেওয়া | PREROUTING, OUTPUT |
| **security** | SELinux label | INPUT, FORWARD, OUTPUT |

### Built-in chain ও packet-এর পথ ⭐ (এই ছবিটা মুখস্থ করুন)

```
                         ┌──────────────── এই machine-এর নিজের process ───────────────┐
                         │                                                              │
                    ┌────┴────┐                                                  ┌──────┴────┐
                    │  INPUT  │                                                  │  OUTPUT   │
                    └────▲────┘                                                  └─────┬─────┘
                         │  (আমার জন্য)                                               │
 Network ─► PREROUTING ─► Routing ─────────────► FORWARD ─────────────► POSTROUTING ─► Network
 (আসছে)    (nat: DNAT)   সিদ্ধান্ত      (অন্যের জন্য, আমি router)      (nat: SNAT/MASQUERADE)  (যাচ্ছে)
```

| Packet-এর ধরন | পথ |
|---|---|
| বাইরে থেকে **আমার** service-এ (যেমন SSH) | PREROUTING → **INPUT** → process |
| **আমার** process থেকে বাইরে | OUTPUT → POSTROUTING |
| আমার **মধ্য দিয়ে** অন্যত্র (router/NAT/Docker) | PREROUTING → **FORWARD** → POSTROUTING |

### Target

| Target | কাজ |
|---|---|
| `ACCEPT` | যেতে দাও |
| `DROP` | চুপচাপ ফেলে দাও (sender কিছু জানে না, timeout হয়) |
| `REJECT` | ফেলে দাও ও "বন্ধ" বলে জানাও (ICMP/TCP RST) — দ্রুত error |
| `LOG` | kernel log-এ লেখো, তারপর **পরের rule চলতে থাকে** |
| `RETURN` | এই chain থেকে ফেরত (user chain-এ) |
| `DNAT` / `SNAT` / `MASQUERADE` / `REDIRECT` | nat table-এ ঠিকানা বদল |
| নিজের chain-এর নাম | সেই chain-এ লাফ দাও |

### Rule মিলানোর নিয়ম ⭐⭐

1. Chain-এর rule গুলো **উপর থেকে নিচে** একটা একটা পরীক্ষা হয়।
2. **প্রথম** যে rule মেলে এবং যার target চূড়ান্ত (ACCEPT/DROP/REJECT), সেখানেই থামে।
3. কোনোটা না মিললে chain-এর **policy** (default) প্রয়োগ হয়।

তাই **ক্রম সবকিছু**। `DROP all` উপরে থাকলে নিচের `ACCEPT ssh` কখনো পৌঁছাবে না।

---

## 17.3 Command-এর গঠন

```
iptables  -t filter  -A INPUT  -i ens33  -p tcp  -s 10.0.0.0/24  --dport 22  -m conntrack --ctstate NEW  -j ACCEPT
            │          │         │         │       │               │           │                            └─ target (jump)
            │          │         │         │       │               │           └─ match module (extension)
            │          │         │         │       │               └─ destination port
            │          │         │         │       └─ source address
            │          │         │         └─ protocol
            │          │         └─ in-interface
            │          └─ action: Append (শেষে যোগ) chain INPUT-এ
            └─ table (না দিলে filter)
```

### Action (chain-এর উপর কাজ)

| Option | কাজ |
|---|---|
| `-A CHAIN` | শেষে যোগ (append) |
| `-I CHAIN [n]` | শুরুতে বা n নম্বর অবস্থানে ঢোকাও (insert) ⭐ |
| `-D CHAIN n` বা `-D CHAIN rule` | মুছো |
| `-R CHAIN n rule` | n নম্বর বদলাও (replace) |
| `-L [CHAIN]` | তালিকা |
| `-S [CHAIN]` | ⭐ rule গুলো command আকারে দেখাও (copy-paste যোগ্য) |
| `-F [CHAIN]` | সব rule মুছো (flush) |
| `-P CHAIN TARGET` | policy সেট (শুধু built-in chain) |
| `-N name` / `-X name` | নিজের chain বানাও / মুছো |
| `-Z` | counter শূন্য |

### Match (শর্ত)

| Option | মানে | উদাহরণ |
|---|---|---|
| `-p` | protocol | `-p tcp`, `-p udp`, `-p icmp` |
| `-s` / `-d` | source / destination IP/network | `-s 192.168.1.0/24` |
| `-i` / `-o` | in / out interface | `-i lo`, `-o ens33` |
| `--sport` / `--dport` | port (`-p tcp/udp` লাগে) | `--dport 443` |
| `!` | উল্টো | `! -s 10.0.0.0/8` |
| `-m multiport --dports` | অনেক port | `--dports 80,443,8080:8090` |
| `-m conntrack --ctstate` | connection অবস্থা | `ESTABLISHED,RELATED` |
| `-m limit --limit` | হার সীমা | `--limit 5/min` |
| `-m recent` | সাম্প্রতিক IP মনে রাখা (brute-force রোধ) | নিচে |
| `-m iprange --src-range` | IP range | `10.0.0.5-10.0.0.20` |
| `-m comment --comment` | rule-এ মন্তব্য ⭐ | `"allow office ssh"` |
| `-m mac --mac-source` | MAC | — |
| `-m state --state` | পুরনো conntrack (একই কাজ) | — |
| `-m set --match-set` | ipset (হাজার IP দ্রুত) | নিচে |

### তালিকা দেখার সেরা উপায়

```bash
sudo iptables -L -n -v --line-numbers
#              │  │  │  └─ rule নম্বর (মুছতে/ঢোকাতে লাগে)
#              │  │  └─ verbose: packet/byte counter, interface
#              │  └─ numeric: DNS lookup করবে না (দ্রুত)
#              └─ list
sudo iptables -t nat -L -n -v       # nat table
sudo iptables -S                    # command আকারে
```

Counter (`pkts`) দেখে বোঝা যায় কোন rule আসলে মিলছে — troubleshooting-এর সোনার খনি।

---

## 17.4 Connection tracking (conntrack): stateful firewall-এর হৃদয়

Kernel প্রতিটা connection মনে রাখে:

| State | মানে |
|---|---|
| `NEW` | নতুন connection-এর প্রথম packet |
| `ESTABLISHED` | চলমান connection-এর packet (উত্তর সহ) |
| `RELATED` | সম্পর্কিত নতুন connection (FTP data, ICMP error) |
| `INVALID` | অর্থহীন packet — ফেলে দিন |

এই কারণেই একটা মাত্র rule দিয়ে "আমার পাঠানো সব request-এর উত্তর আসতে দাও" বলা যায়:

```bash
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

```bash
sudo conntrack -L | head          # চলমান connection (conntrack-tools package)
cat /proc/sys/net/netfilter/nf_conntrack_count /proc/sys/net/netfilter/nf_conntrack_max
```

⚠️ ব্যস্ত server-এ `nf_conntrack: table full, dropping packet` (dmesg-এ) দেখলে `nf_conntrack_max` বাড়ান।

---

## 17.5 ⭐ একটা পূর্ণ, নিরাপদ server firewall (ধাপে ধাপে)

⚠️ **Lock-out থেকে বাঁচার কৌশল আগে:**

```bash
# ৫ মিনিট পরে সব rule মুছে খোলা করে দেবে — যদি আপনি আটকে যান
echo "iptables -P INPUT ACCEPT; iptables -F" | sudo at now + 5 minutes
# সব ঠিক থাকলে বাতিল: sudo atq; sudo atrm <job>
```

অথবা `iptables-apply` (Debian) ব্যবহার করুন: নতুন rule প্রয়োগ করে নিশ্চিত না করলে ফেরত যায়।

### Script: `/root/fw.sh`

```bash
#!/bin/bash
IPT=iptables

# ১. পরিষ্কার শুরু
$IPT -F            # সব rule মুছো
$IPT -X            # নিজের chain মুছো
$IPT -t nat -F

# ২. Policy: INPUT ও FORWARD বন্ধ, OUTPUT খোলা ("default deny")
#    (policy DROP দেওয়ার আগেই SSH rule থাকা উচিত — এখানে script একবারে চলে, তাই ঠিক আছে)
$IPT -P INPUT DROP
$IPT -P FORWARD DROP
$IPT -P OUTPUT ACCEPT

# ৩. Loopback সবসময় খোলা (অনেক program localhost-এ কথা বলে)
$IPT -A INPUT -i lo -j ACCEPT

# ৪. চলমান connection-এর উত্তর আসতে দাও ⭐ (এটা না থাকলে apt update-ও চলবে না)
$IPT -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# ৫. অর্থহীন packet ফেলো
$IPT -A INPUT -m conntrack --ctstate INVALID -j DROP

# ৬. Ping (সীমিত হারে)
$IPT -A INPUT -p icmp --icmp-type echo-request -m limit --limit 5/s -j ACCEPT

# ৭. SSH শুধু অফিস network থেকে
$IPT -A INPUT -p tcp -s 203.0.113.0/24 --dport 22 -m conntrack --ctstate NEW \
     -m comment --comment "SSH from office" -j ACCEPT

# ৮. Web সবার জন্য
$IPT -A INPUT -p tcp -m multiport --dports 80,443 -m conntrack --ctstate NEW -j ACCEPT

# ৯. Database শুধু app server থেকে
$IPT -A INPUT -p tcp -s 10.0.1.20 --dport 5432 -j ACCEPT

# ১০. বাকি সব log করে ফেলে দাও (log সীমিত হারে, নইলে disk ভরবে)
$IPT -A INPUT -m limit --limit 5/min -j LOG --log-prefix "IPT-DROP: " --log-level 4
$IPT -A INPUT -j REJECT --reject-with icmp-host-prohibited
```

Log দেখা: `sudo journalctl -k -g IPT-DROP` বা `dmesg | grep IPT-DROP`।

### Rule ঢোকানো ও মুছা

```bash
sudo iptables -L INPUT -n --line-numbers
sudo iptables -I INPUT 5 -p tcp --dport 8080 -j ACCEPT     # ৫ নম্বর অবস্থানে ঢোকাও
sudo iptables -D INPUT 5                                    # ৫ নম্বর মুছো
sudo iptables -D INPUT -p tcp --dport 8080 -j ACCEPT        # হুবহু rule লিখে মুছো
sudo iptables -C INPUT -p tcp --dport 22 -j ACCEPT          # -C = আছে কিনা পরীক্ষা (script-এ)
```

---

## 17.6 আরও উদাহরণ (বাস্তব সমস্যা)

```bash
# নির্দিষ্ট IP block (সবার উপরে বসাতে -I)
sudo iptables -I INPUT -s 198.51.100.23 -j DROP

# SSH brute-force রোধ: ৬০ সেকেন্ডে ৪টার বেশি নতুন connection হলে ফেলে দাও
sudo iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -m recent --set --name SSH
sudo iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -m recent --update --seconds 60 --hitcount 4 --name SSH -j DROP

# Connection সংখ্যা সীমা: এক IP থেকে ২০টার বেশি একসাথে নয়
sudo iptables -A INPUT -p tcp --dport 80 -m connlimit --connlimit-above 20 -j REJECT

# Outbound: server থেকে শুধু DNS, HTTP/S ও NTP বের হতে দাও (egress filtering, hardened)
sudo iptables -P OUTPUT DROP
sudo iptables -A OUTPUT -o lo -j ACCEPT
sudo iptables -A OUTPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A OUTPUT -p udp -m multiport --dports 53,123 -j ACCEPT
sudo iptables -A OUTPUT -p tcp -m multiport --dports 53,80,443 -j ACCEPT
```

### নিজের chain: পরিষ্কার সংগঠন

```bash
sudo iptables -N WEB
sudo iptables -A WEB -p tcp --dport 80 -j ACCEPT
sudo iptables -A WEB -p tcp --dport 443 -j ACCEPT
sudo iptables -A WEB -j RETURN
sudo iptables -A INPUT -j WEB          # INPUT থেকে WEB-এ লাফ
```

### ipset: হাজার IP block (দ্রুত)

```bash
sudo ipset create blacklist hash:net
sudo ipset add blacklist 198.51.100.0/24
sudo ipset add blacklist 203.0.113.99
sudo iptables -I INPUT -m set --match-set blacklist src -j DROP
sudo ipset list blacklist
```

একটা rule-এ লক্ষ লক্ষ IP, hash lookup দিয়ে মুহূর্তে।

---

## 17.7 NAT: ঠিকানা বদল

### Masquerade: private network-কে internet দেওয়া (Linux router)

```bash
echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward          # (স্থায়ী: sysctl.d)
sudo iptables -t nat -A POSTROUTING -s 10.0.0.0/24 -o ens33 -j MASQUERADE
sudo iptables -A FORWARD -i ens34 -o ens33 -j ACCEPT
sudo iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

| | কখন |
|---|---|
| `MASQUERADE` | বাইরের IP dynamic (DHCP) |
| `SNAT --to-source 203.0.113.10` | বাইরের IP স্থির (একটু দ্রুত) |

### Port forwarding (DNAT): বাইরের port → ভেতরের server

```bash
# public IP-র 8080 → internal 10.0.0.50:80
sudo iptables -t nat -A PREROUTING -i ens33 -p tcp --dport 8080 -j DNAT --to-destination 10.0.0.50:80
sudo iptables -A FORWARD -p tcp -d 10.0.0.50 --dport 80 -j ACCEPT
```

### Redirect: একই machine-এর ভিন্ন port-এ

```bash
sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 8080
```

---

## 17.8 Rule স্থায়ী করা (reboot-এ হারায়!) ⭐

iptables rule শুধু kernel memory-তে থাকে।

| | 🟠 Debian/Ubuntu | 🔴 RHEL পরিবার |
|---|---|---|
| Package | `iptables-persistent` (`netfilter-persistent`) | `iptables-services` |
| Save | `sudo netfilter-persistent save` | `sudo service iptables save` বা `iptables-save > /etc/sysconfig/iptables` |
| File | `/etc/iptables/rules.v4`, `rules.v6` | `/etc/sysconfig/iptables`, `ip6tables` |
| Boot-এ load | `netfilter-persistent.service` | `sudo systemctl enable --now iptables` |
| বিরোধ | ufw বন্ধ রাখুন | ⚠️ `sudo systemctl disable --now firewalld` (দুটো একসাথে নয়) |

```bash
sudo iptables-save > /root/fw-backup.rules       # সব table, command আকারে
sudo iptables-restore < /root/fw-backup.rules    # একবারে, atomic ভাবে load
sudo iptables-restore -t < file                  # শুধু test (প্রয়োগ নয়)
```

`iptables-save` format:

```
*filter
:INPUT DROP [0:0]
:FORWARD DROP [0:0]
:OUTPUT ACCEPT [0:0]
-A INPUT -i lo -j ACCEPT
-A INPUT -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
-A INPUT -p tcp -m tcp --dport 22 -j ACCEPT
COMMIT
```

---

## 17.9 IPv6 ভুলবেন না!

IPv4-এর জন্য `iptables`, IPv6-এর জন্য আলাদা **`ip6tables`** (একই syntax)। শুধু IPv4 বন্ধ করে IPv6 খোলা রাখা = খোলা দরজা। ip6tables-এ ICMPv6 খুলতে হবে (neighbor discovery ছাড়া IPv6 চলে না): `ip6tables -A INPUT -p ipv6-icmp -j ACCEPT`।

---

## 17.10 Docker ও iptables (সাবধান!)

Docker নিজের chain বানায় (`DOCKER`, `DOCKER-USER`) ও nat rule যোগ করে। `-p 8080:80` দিয়ে publish করা container **আপনার INPUT rule bypass করে** (কারণ traffic FORWARD দিয়ে যায়)! Container-এ নিষেধাজ্ঞা দিতে **`DOCKER-USER`** chain ব্যবহার করুন:

```bash
sudo iptables -I DOCKER-USER -i ens33 ! -s 203.0.113.0/24 -j DROP
```

আর `iptables -F` চালালে Docker networking ভাঙবে (Docker restart লাগবে)।

---

## 17.11 Troubleshooting

| সমস্যা | কৌশল |
|---|---|
| কোন rule মিলছে? | `iptables -L -n -v --line-numbers` → `pkts` counter বাড়ছে কিনা (`-Z` দিয়ে শূন্য করে পরীক্ষা) |
| Packet কোথায় হারাচ্ছে? | `LOG` rule সন্দেহের জায়গায় বসান; `tcpdump` |
| গভীর trace | `iptables -t raw -A PREROUTING -p tcp --dport 80 -j TRACE` → `xtables-monitor --trace` (nft backend) |
| Lock out | console/cloud serial console → `iptables -P INPUT ACCEPT; iptables -F` |
| Backend কোনটা? | `iptables -V` → `nf_tables` বা `legacy`; দুটো মিশালে অদ্ভুত আচরণ |

---

## ✅ Checkpoint

- [ ] Table (filter/nat/mangle/raw) ও ৫টা chain-এর কাজ, packet-এর পথ
- [ ] প্রথম-মিল নিয়ম ও policy
- [ ] `-A -I -D -L -S -F -P` ও match option-গুলো
- [ ] conntrack-ভিত্তিক "default deny" firewall লিখতে
- [ ] MASQUERADE, DNAT, REDIRECT
- [ ] Rule স্থায়ী করা (Debian ও RHEL), IPv6 আলাদা
- [ ] Lock-out থেকে বাঁচার কৌশল

## 🧪 Practice (VM-এ, firewalld/ufw বন্ধ করে)

1. উপরের পূর্ণ firewall script চালান (আপনার host-only network থেকে SSH খোলা রেখে)। অন্য VM থেকে 22, 80, 3306-এ `nc -zv` দিয়ে পরীক্ষা করুন।
2. Counter শূন্য করে (`-Z`) কয়েকটা ping করুন, কোন rule-এর counter বাড়ল দেখুন।
3. SSH brute-force rule যোগ করে দ্রুত ৫ বার SSH connect করার চেষ্টা করুন।
4. একটা VM-কে router বানান: দ্বিতীয় VM-এর internet এই VM-এর মধ্য দিয়ে MASQUERADE করে দিন।
5. Rule স্থায়ী করে reboot করুন, `iptables -S` দিয়ে যাচাই।
6. `iptables -V` দিয়ে আপনার backend দেখুন, তারপর `sudo nft list ruleset` চালিয়ে দেখুন iptables rule গুলো nftables-এ কেমন দেখায়।

---

[⬅ পূর্ববর্তী: Network Configuration](16-network-configuration.md) | [Course home](README.md) | [পরবর্তী: nftables, firewalld ও ufw ➡](18-nftables-firewalld-ufw.md)
