# Module 18: Modern Firewall — nftables, firewalld ও ufw

[⬅ পূর্ববর্তী: iptables in Depth](17-iptables-in-depth.md) | [Course home](README.md) | [পরবর্তী: SSH, Remote Admin ও Backup ➡](19-ssh-remote-backup.md)

**Level:** Advanced · **সময়:** ৪ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 18.1 কে কার উপর বসে?

```
   ufw (Ubuntu)        firewalld (RHEL, Fedora, SUSE)        আপনার হাতে লেখা rule
        │                        │                                   │
        │ (iptables-nft দিয়ে)     │ (nftables backend)                 │ nft / iptables
        └────────────┬───────────┴───────────────┬───────────────────┘
                     ▼                           ▼
             nftables (nf_tables kernel subsystem)  ←  Netfilter hooks (kernel)
```

| Tool | কার জন্য | ধরন |
|---|---|---|
| **nftables (`nft`)** | সব distro, expert, আধুনিক script | নিম্নস্তর, পূর্ণ ক্ষমতা |
| **firewalld** (`firewall-cmd`) | 🔴 RHEL/Rocky/Alma/Fedora-র default | zone-ভিত্তিক, dynamic (connection না কেটে বদলায়) |
| **ufw** | 🟠 Ubuntu-র default (install থাকে, বন্ধ অবস্থায়) | সবচেয়ে সহজ |

⚠️ **একটাই বেছে নিন।** firewalld ও ufw বা হাতে লেখা iptables একসাথে চালালে rule একে অপরকে মুছে দেবে বা বিভ্রান্তি তৈরি করবে।

---

## 18.2 nftables: পরবর্তী প্রজন্ম

### iptables-এর চেয়ে ভালো কেন?

| বিষয় | iptables | nftables |
|---|---|---|
| Tool | iptables, ip6tables, arptables, ebtables আলাদা | এক `nft` |
| IPv4 + IPv6 একসাথে | ❌ | ✅ `inet` family |
| Table/chain | আগে থেকে বানানো | আপনি নিজে বানান (খালি শুরু) |
| Set/map | ipset আলাদা লাগে | built-in ⭐ |
| একাধিক কাজ এক rule-এ | ❌ | ✅ (যেমন log + drop) |
| Atomic update | সীমিত | পুরো ruleset একবারে |
| Syntax | flag-ভিত্তিক | পড়ার মতো ভাষা |

### গঠন

```
table  <family>  <name>
  └─ chain <name> { type <filter|nat|route> hook <input|output|forward|prerouting|postrouting> priority <n>; policy <accept|drop>; }
       └─ rule: <match> <statement>
```

| Family | কী |
|---|---|
| `ip` | IPv4 |
| `ip6` | IPv6 |
| `inet` | ⭐ IPv4 + IPv6 একসাথে |
| `arp`, `bridge`, `netdev` | বিশেষ |

### দেখা

```bash
sudo nft list ruleset                  # ⭐ সব কিছু
sudo nft list tables
sudo nft list table inet filter
sudo nft -a list chain inet filter input   # -a = handle নম্বর (মুছতে লাগে)
```

### Command line থেকে ধাপে ধাপে

```bash
sudo nft add table inet filter
sudo nft add chain inet filter input '{ type filter hook input priority 0; policy drop; }'
sudo nft add rule inet filter input iif lo accept
sudo nft add rule inet filter input ct state established,related accept
sudo nft add rule inet filter input tcp dport 22 accept
sudo nft add rule inet filter input tcp dport { 80, 443 } accept     # anonymous set
sudo nft insert rule inet filter input ip saddr 198.51.100.23 drop   # শুরুতে
sudo nft delete rule inet filter input handle 7                      # handle দিয়ে মুছো
sudo nft flush ruleset                                               # ⚠️ সব মুছো
```

### ⭐ সেরা পদ্ধতি: config file (`/etc/nftables.conf` বা `/etc/sysconfig/nftables.conf`)

```nft
#!/usr/sbin/nft -f
flush ruleset

define OFFICE = 203.0.113.0/24
define WEB_PORTS = { 80, 443 }

table inet filter {

    set blocklist {                       # named set — পরে লাইভ IP যোগ করা যাবে
        type ipv4_addr
        flags interval, timeout
        elements = { 198.51.100.0/24 }
    }

    chain input {
        type filter hook input priority filter; policy drop;

        iif "lo" accept
        ct state established,related accept
        ct state invalid drop

        ip saddr @blocklist drop

        ip protocol icmp icmp type echo-request limit rate 5/second accept
        ip6 nexthdr ipv6-icmp accept      # IPv6-এর জন্য অপরিহার্য

        tcp dport 22 ip saddr $OFFICE ct state new accept comment "SSH from office"
        tcp dport $WEB_PORTS ct state new accept

        # SSH brute-force রোধ: প্রতি IP মিনিটে ৪টা নতুন connection
        tcp dport 22 ct state new meter ssh_meter { ip saddr limit rate over 4/minute } drop

        limit rate 5/minute log prefix "NFT-DROP: " level warn
        reject with icmpx type admin-prohibited
    }

    chain forward {
        type filter hook forward priority filter; policy drop;
    }

    chain output {
        type filter hook output priority filter; policy accept;
    }
}

table ip nat {
    chain prerouting {
        type nat hook prerouting priority dstnat;
        tcp dport 8080 dnat to 10.0.0.50:80          # port forward
    }
    chain postrouting {
        type nat hook postrouting priority srcnat;
        oifname "ens33" ip saddr 10.0.0.0/24 masquerade
    }
}
```

```bash
sudo nft -c -f /etc/nftables.conf     # ⭐ -c = check only (syntax যাচাই, প্রয়োগ নয়)
sudo nft -f /etc/nftables.conf        # প্রয়োগ (atomic: সব বা কিছুই না)
sudo systemctl enable --now nftables  # boot-এ load
```

| Config file | Distro |
|---|---|
| `/etc/nftables.conf` | 🟠 Debian/Ubuntu |
| `/etc/sysconfig/nftables.conf` (include করে `/etc/nftables/*.nft`) | 🔴 RHEL |

### Set-এ লাইভ যোগ/বাদ

```bash
sudo nft add element inet filter blocklist { 203.0.113.99 }
sudo nft add element inet filter blocklist { 192.0.2.5 timeout 1h }    # ১ ঘণ্টা পরে নিজেই সরবে
sudo nft delete element inet filter blocklist { 203.0.113.99 }
```

### iptables → nftables অনুবাদ

```bash
iptables-translate -A INPUT -p tcp --dport 22 -s 10.0.0.0/8 -j ACCEPT
# nft 'add rule ip filter INPUT ip saddr 10.0.0.0/8 tcp dport 22 counter accept'
iptables-save > old.rules && iptables-restore-translate -f old.rules > new.nft
```

### iptables ↔ nft দ্রুত তুলনা

| iptables | nft |
|---|---|
| `-p tcp --dport 22` | `tcp dport 22` |
| `-s 10.0.0.0/8` | `ip saddr 10.0.0.0/8` |
| `-i ens33` | `iifname "ens33"` |
| `-m conntrack --ctstate ESTABLISHED` | `ct state established` |
| `-m multiport --dports 80,443` | `tcp dport { 80, 443 }` |
| `-j ACCEPT` | `accept` |
| `-j LOG --log-prefix X` | `log prefix "X"` |
| `-m limit --limit 5/min` | `limit rate 5/minute` |
| `-j MASQUERADE` | `masquerade` |
| `-m comment --comment X` | `comment "X"` |
| `-L -n -v` | `nft list ruleset` (counter-এর জন্য rule-এ `counter` লিখুন) |

---

## 18.3 firewalld (RHEL পরিবার) in depth ⭐

### Zone ধারণা

**Zone** = বিশ্বাসের স্তর। প্রতিটা interface (বা source IP) একটা zone-এ থাকে, আর zone-এর নিয়ম তার উপর প্রয়োগ হয়।

| Zone | বিশ্বাস | default আচরণ |
|---|---|---|
| `drop` | সবচেয়ে কম | সব আসা packet ফেলে দেয়, উত্তরও দেয় না |
| `block` | — | reject করে |
| `public` | ⭐ default | শুধু নির্বাচিত service (ssh, dhcpv6-client, cockpit) |
| `external` | — | masquerade চালু (router-এর বাইরের দিক) |
| `dmz` | — | — |
| `work`, `home`, `internal` | মাঝারি | আরও কিছু service খোলা |
| `trusted` | পূর্ণ | সব খোলা |

### Runtime বনাম Permanent ⭐⭐ (সবচেয়ে বড় বিভ্রান্তি)

| | Runtime | Permanent |
|---|---|---|
| কখন কার্যকর | এখনই | `--reload` বা reboot-এর পরে |
| Reboot-এ | হারায় | থাকে |
| Option | (কিছু না) | `--permanent` |

**তিনটা কৌশল:**
1. `--permanent` দিয়ে যোগ করে `firewall-cmd --reload` ⭐ (সবচেয়ে প্রচলিত)
2. দুবার চালান: একবার `--permanent` ছাড়া, একবার সহ
3. Runtime-এ পরীক্ষা করে ঠিক থাকলে `firewall-cmd --runtime-to-permanent`

### Command cheat-sheet

```bash
sudo systemctl enable --now firewalld
sudo firewall-cmd --state
sudo firewall-cmd --get-default-zone
sudo firewall-cmd --get-active-zones           # কোন interface কোন zone-এ
sudo firewall-cmd --list-all                   # ⭐ default zone-এর সব
sudo firewall-cmd --list-all --zone=internal
sudo firewall-cmd --get-services               # পূর্বনির্ধারিত service তালিকা
```

```
sudo firewall-cmd  --permanent  --zone=public  --add-service=http
                        │            │              └─ কী যোগ (service নাম /usr/lib/firewalld/services/http.xml থেকে)
                        │            └─ কোন zone (না দিলে default)
                        └─ স্থায়ী (reload লাগবে)
sudo firewall-cmd --reload
```

| কাজ | Command |
|---|---|
| Service খোলো | `--add-service=https` |
| Service বন্ধ | `--remove-service=cockpit` |
| Port খোলো | `--add-port=8080/tcp`, `--add-port=5000-5010/udp` |
| Port বন্ধ | `--remove-port=8080/tcp` |
| নির্দিষ্ট source-কে zone-এ | `--zone=trusted --add-source=10.0.0.0/24` ⭐ |
| Interface-এর zone বদলাও | `--zone=internal --change-interface=ens34` |
| Default zone | `--set-default-zone=public` |
| Masquerade (NAT) | `--zone=external --add-masquerade` |
| Port forward | `--add-forward-port=port=8080:proto=tcp:toport=80:toaddr=10.0.0.50` |
| অস্থায়ী খোলা (৫ মিনিট) | `--add-service=http --timeout=300` |
| Panic mode (সব বন্ধ!) | `--panic-on` / `--panic-off` |

### Rich rule: সূক্ষ্ম নিয়ন্ত্রণ

```bash
# SSH শুধু অফিস থেকে (আর public zone থেকে ssh সরিয়ে দিন)
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="203.0.113.0/24" service name="ssh" accept'
sudo firewall-cmd --permanent --remove-service=ssh

# নির্দিষ্ট IP block
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="198.51.100.23" drop'

# PostgreSQL শুধু app server থেকে, log সহ
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.0.1.20" port port="5432" protocol="tcp" log prefix="PG " level="info" limit value="5/m" accept'

# Rate limit
sudo firewall-cmd --permanent --add-rich-rule='rule service name="http" limit value="100/s" accept'

sudo firewall-cmd --reload
sudo firewall-cmd --list-rich-rules
```

### নিজের service বানানো

```bash
sudo firewall-cmd --permanent --new-service=myapp
sudo firewall-cmd --permanent --service=myapp --add-port=9000/tcp --set-description="My API"
sudo firewall-cmd --permanent --add-service=myapp && sudo firewall-cmd --reload
```

### ipset (firewalld)

```bash
sudo firewall-cmd --permanent --new-ipset=blacklist --type=hash:net
sudo firewall-cmd --permanent --ipset=blacklist --add-entry=198.51.100.0/24
sudo firewall-cmd --permanent --zone=drop --add-source=ipset:blacklist
sudo firewall-cmd --reload
```

### Config file কোথায়?

| | Path |
|---|---|
| System default (হাত দেবেন না) | `/usr/lib/firewalld/` |
| Admin-এর পরিবর্তন | `/etc/firewalld/zones/public.xml` ইত্যাদি |
| Main config | `/etc/firewalld/firewalld.conf` (`FirewallBackend=nftables`, `LogDenied=all`) |

`LogDenied=all` দিলে বাতিল হওয়া packet log হয়: `journalctl -k -g "REJECT"`।
GUI: `firewall-config`, web: **Cockpit** (Module 24)।

---

## 18.4 ufw (Ubuntu) — Uncomplicated Firewall

```bash
sudo ufw status verbose
sudo ufw default deny incoming       # default policy
sudo ufw default allow outgoing
sudo ufw allow OpenSSH               # ⚠️ enable-এর আগে SSH খোলা নিশ্চিত করুন!
sudo ufw enable
```

### Rule-এর ধরন

```bash
sudo ufw allow 80/tcp
sudo ufw allow 'Nginx Full'                       # app profile (ufw app list)
sudo ufw allow 6000:6007/tcp                      # port range
sudo ufw allow from 203.0.113.0/24 to any port 22 proto tcp   # ⭐ নির্দিষ্ট source থেকে
sudo ufw allow in on ens34 to any port 5432       # নির্দিষ্ট interface
sudo ufw deny from 198.51.100.23
sudo ufw reject 23/tcp
sudo ufw limit ssh                                # ⭐ brute-force রোধ: ৩০ সেকেন্ডে ৬টার বেশি হলে block
sudo ufw insert 1 deny from 192.0.2.5             # সবার উপরে
```

### দেখা ও মুছা

```bash
sudo ufw status numbered
sudo ufw delete 3                    # নম্বর দিয়ে
sudo ufw delete allow 80/tcp         # rule লিখে
sudo ufw reset                       # সব মুছে নতুন শুরু
sudo ufw logging on                  # log: /var/log/ufw.log
```

### ufw-এর পেছনে

- Rule file: `/etc/ufw/user.rules`, `user6.rules` (IPv6 আপনাআপনি, `/etc/default/ufw`-এ `IPV6=yes`)
- Custom iptables-স্তরের rule (NAT ইত্যাদি): `/etc/ufw/before.rules`
- Forwarding: `/etc/default/ufw`-এ `DEFAULT_FORWARD_POLICY`, `/etc/ufw/sysctl.conf`

⚠️ **Docker + ufw:** Docker-এর published port ufw rule উপেক্ষা করে (iptables-এর FORWARD পথে যায়)। সমাধান: container-কে `127.0.0.1:8080:80` দিয়ে bind করুন বা `DOCKER-USER` chain-এ rule দিন।

---

## 18.5 তিনটার পাশাপাশি তুলনা: একই কাজ

| কাজ | nft | firewalld | ufw |
|---|---|---|---|
| HTTP খোলো | `nft add rule inet filter input tcp dport 80 accept` | `firewall-cmd --permanent --add-service=http && firewall-cmd --reload` | `ufw allow 80/tcp` |
| SSH শুধু 10.0.0.0/8 থেকে | `... ip saddr 10.0.0.0/8 tcp dport 22 accept` | rich rule (উপরে) | `ufw allow from 10.0.0.0/8 to any port 22` |
| IP block | set-এ element যোগ | rich rule `drop` বা `drop` zone-এ source | `ufw deny from IP` |
| তালিকা | `nft list ruleset` | `firewall-cmd --list-all` | `ufw status numbered` |
| স্থায়ী | config file + `systemctl enable nftables` | `--permanent` | স্বয়ংক্রিয় |

---

## 18.6 Cloud firewall-এর স্তর

Cloud-এ (AWS Security Group, Azure NSG, GCP firewall) **আরেকটা** firewall থাকে, যা VM-এ পৌঁছানোর আগেই packet আটকায়। "আমি firewalld-এ port খুলেছি, তবু কাজ করছে না" — cloud console-এর security group দেখুন। Defense in depth: দুটোই ব্যবহার করুন।

---

## 18.7 Firewall troubleshooting প্রবাহ

1. Service আসলে শুনছে? `ss -tlnp | grep :PORT` (আর `127.0.0.1` নয় তো?)
2. Local firewall: `firewall-cmd --list-all` / `ufw status` / `nft list ruleset`
3. Packet আসছে কি? Server-এ `tcpdump -i any -nn port PORT`
4. আসছে কিন্তু উত্তর নেই → local firewall বা SELinux
5. আসছেই না → cloud security group, পথের firewall, routing
6. Log: firewalld `LogDenied=all`, ufw `/var/log/ufw.log`, nft `log prefix`

---

## ✅ Checkpoint

- [ ] nftables-এর table/chain/hook/priority/policy নিজে লিখতে
- [ ] `inet` family, named set, `define`, `nft -c -f`
- [ ] firewalld-এর zone, runtime বনাম permanent, service/port/rich rule/source
- [ ] ufw-এর default policy, `allow from ... to any port`, `limit`, numbered delete
- [ ] কোন distro-তে কোনটা, আর কেন একসাথে দুটো নয়

## 🧪 Practice

1. **Rocky:** firewalld দিয়ে: http/https খোলা, SSH শুধু host-only network থেকে (rich rule), `cockpit` সরানো, 8080/tcp ৫ মিনিটের জন্য খোলা। reboot করে যাচাই।
2. **Rocky:** `trusted` zone-এ অন্য VM-এর IP source হিসেবে যোগ করুন, পরীক্ষা করুন সব port খোলা কিনা।
3. **Ubuntu:** ufw দিয়ে default deny, `limit ssh`, 'Nginx Full' খুলুন। `ufw status numbered` থেকে একটা rule মুছুন।
4. **যেকোনো VM:** firewalld/ufw বন্ধ করে উপরের `/etc/nftables.conf` প্রয়োগ করুন। `blocklist` set-এ অন্য VM-এর IP ২ মিনিটের timeout দিয়ে যোগ করে ping পরীক্ষা করুন।
5. Module 17-এর iptables script `iptables-restore-translate` দিয়ে nft-এ অনুবাদ করে তুলনা করুন।

---

[⬅ পূর্ববর্তী: iptables in Depth](17-iptables-in-depth.md) | [Course home](README.md) | [পরবর্তী: SSH, Remote Admin ও Backup ➡](19-ssh-remote-backup.md)
