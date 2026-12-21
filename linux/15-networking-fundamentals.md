# Module 15: Networking Fundamentals ও Network Tool

[⬅ পূর্ববর্তী: LVM, RAID](14-lvm-raid-network-storage.md) | [Course home](README.md) | [পরবর্তী: Network Configuration ➡](16-network-configuration.md)

**Level:** Intermediate · **সময়:** ৩–৪ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 15.1 এক পাতায় network তত্ত্ব

### IP address ও subnet

`192.168.1.25/24` মানে:
- **IP** = বাড়ির ঠিকানা
- **/24** (CIDR) = প্রথম ২৪ bit হলো "এলাকা" (network), বাকি ৮ bit "বাড়ি নম্বর" (host)
- Subnet mask `/24` = `255.255.255.0`

| CIDR | Mask | Host সংখ্যা | উদাহরণ |
|---|---|---|---|
| /32 | 255.255.255.255 | 1 (একক host) | firewall rule-এ একটা IP |
| /30 | 255.255.255.252 | 2 | point-to-point link |
| /24 | 255.255.255.0 | 254 | সাধারণ LAN |
| /16 | 255.255.0.0 | 65,534 | বড় network, cloud VPC |
| /8 | 255.0.0.0 | ১.৬ কোটি | 10.0.0.0/8 |

**Private range (internet-এ route হয় না):** `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`। `127.0.0.1` = নিজে (loopback)।

### গুরুত্বপূর্ণ শব্দ

| শব্দ | মানে | উপমা |
|---|---|---|
| **Gateway** | অন্য network-এ যাওয়ার দরজা (router) | এলাকার প্রধান ফটক |
| **DNS** | নাম → IP (`google.com` → `142.250.x.x`) | ফোনবুক |
| **MAC address** | network card-এর hardware ঠিকানা | গাড়ির chassis নম্বর |
| **ARP** | IP → MAC খোঁজা (একই LAN-এ) | "১৯২.১৬৮.১.১ কে? হাত তোলো" |
| **Port** | একই machine-এ কোন service (22 SSH, 80 HTTP, 443 HTTPS) | ভবনের ফ্ল্যাট নম্বর |
| **TCP** | নির্ভরযোগ্য, connection-ভিত্তিক (web, SSH, DB) | রেজিস্ট্রি ডাক |
| **UDP** | দ্রুত, নিশ্চয়তা নেই (DNS, NTP, video) | সাধারণ চিঠি |
| **DHCP** | স্বয়ংক্রিয় IP দেওয়া | হোটেলের রিসেপশন রুম নম্বর দেয় |
| **NAT** | অনেক private IP এক public IP দিয়ে বাইরে | অফিসের একটা ফোন নম্বর, ভেতরে extension |

### দরকারি port মুখস্থ রাখুন

| Port | Service | Port | Service |
|---|---|---|---|
| 22 | SSH | 53 | DNS (UDP/TCP) |
| 25/587 | SMTP | 80 / 443 | HTTP / HTTPS |
| 123 | NTP (UDP) | 3306 | MySQL |
| 5432 | PostgreSQL | 6379 | Redis |
| 2049 | NFS | 445 | SMB |
| 389/636 | LDAP/LDAPS | 6443 | Kubernetes API |

### TCP 3-way handshake (troubleshoot-এ কাজে লাগে)

```
Client  ── SYN ──────►  Server     "কথা বলতে পারি?"
Client  ◄── SYN-ACK ──  Server     "হ্যাঁ, পারো"
Client  ── ACK ──────►  Server     "ঠিক আছে, শুরু করলাম"
```

SYN পাঠালেন, উত্তর নেই = firewall চুপচাপ ফেলে দিচ্ছে (DROP)। উত্তরে RST = port বন্ধ (কেউ শুনছে না) বা REJECT।

---

## 15.2 `ip` command: আধুনিক network-এর সুইস ছুরি

পুরনো `ifconfig`, `route`, `arp` (net-tools) deprecated। এখন সবকিছু **`ip`** (iproute2)।

| পুরনো | নতুন |
|---|---|
| `ifconfig` | `ip addr` / `ip a` |
| `ifconfig eth0 up` | `ip link set eth0 up` |
| `route -n` | `ip route` / `ip r` |
| `arp -n` | `ip neigh` |
| `netstat -tulpn` | `ss -tulpn` |

```bash
ip -br a              # ⭐ brief: এক লাইনে প্রতিটা interface (-br = brief)
ip a show ens33       # একটা interface বিস্তারিত
ip -c a               # রঙিন
ip link               # শুধু layer 2 (MAC, UP/DOWN, MTU)
ip -s link show ens33 # packet/error statistics
ip r                  # routing table
ip r get 8.8.8.8      # ⭐ এই IP-তে যেতে কোন পথ/interface ব্যবহার হবে
ip neigh              # ARP table
```

### `ip a` output পড়া

```
2: ens33: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP
    link/ether 00:0c:29:3e:5a:1b brd ff:ff:ff:ff:ff:ff
    inet 192.168.56.10/24 brd 192.168.56.255 scope global noprefixroute ens33
    inet6 fe80::20c:29ff:fe3e:5a1b/64 scope link
```

| অংশ | মানে |
|---|---|
| `ens33` | interface নাম (predictable naming: `en` = ethernet, `s33` = slot) |
| `UP,LOWER_UP` | interface চালু, তার/link সংযুক্ত (LOWER_UP না থাকলে cable/link সমস্যা) |
| `mtu 1500` | সর্বোচ্চ packet আকার |
| `link/ether` | MAC |
| `inet` | IPv4 / prefix |
| `inet6 fe80::` | IPv6 link-local |

### অস্থায়ী পরিবর্তন (reboot-এ হারাবে, testing-এর জন্য)

```bash
sudo ip addr add 192.168.56.50/24 dev ens33
sudo ip addr del 192.168.56.50/24 dev ens33
sudo ip link set ens33 down / up
sudo ip route add 10.10.0.0/16 via 192.168.56.1
sudo ip route add default via 192.168.56.1
sudo ip route del 10.10.0.0/16
```

স্থায়ী করতে পরের module (netplan/nmcli)।

---

## 15.3 Connectivity পরীক্ষা: স্তর ধরে ধরে

### `ping`

```bash
ping -c 4 8.8.8.8        # -c = count (না দিলে অনন্ত, Ctrl+C)
ping -c 4 google.com     # DNS-ও পরীক্ষা হয়
ping -I ens34 10.0.0.1   # নির্দিষ্ট interface দিয়ে
ping -s 1472 -M do 10.0.0.1   # MTU সমস্যা ধরতে (fragment করবে না)
```

⚠️ ping না যাওয়া মানেই host বন্ধ নয়, অনেক firewall ICMP আটকায়।

### `traceroute` / `tracepath` / `mtr`

```bash
traceroute google.com     # প্রতিটা router (hop) দেখায়
tracepath google.com      # root ছাড়া, MTU-ও দেখায়
mtr google.com            # ⭐ ping + traceroute লাইভ; কোন hop-এ packet loss
mtr -rwc 100 google.com   # report mode, ১০০ packet
```

### Port খোলা কিনা

```bash
nc -zv 192.168.56.10 22         # -z = শুধু scan, -v = verbose
nc -zv db01 5432
timeout 3 bash -c '</dev/tcp/db01/5432' && echo open   # nc না থাকলে bash কৌশল
curl -v telnet://db01:5432
```

### HTTP পরীক্ষা: `curl`

```bash
curl -I https://example.com             # শুধু header
curl -v https://example.com             # পুরো আলাপ (TLS handshake সহ)
curl -o /dev/null -s -w "%{http_code} %{time_total}s\n" https://example.com   # status ও সময়
curl --resolve example.com:443:10.0.0.5 https://example.com   # DNS বাদ দিয়ে নির্দিষ্ট IP-তে
curl -k https://self-signed.local       # certificate যাচাই বাদ (শুধু test-এ)
```

---

## 15.4 `ss`: কে কোন port-এ শুনছে ⭐

```
ss  -t  -u  -l  -p  -n
     │   │   │   │   └─ numeric: নাম নয়, নম্বর দেখাও (দ্রুত)
     │   │   │   └─ process: কোন program
     │   │   └─ listening socket
     │   └─ UDP
     └─ TCP
```

```bash
sudo ss -tulpn                      # ⭐ সব listening port ও program
sudo ss -tlnp | grep :80            # port 80-এ কে?
ss -tn state established            # চলমান connection
ss -s                               # সারাংশ
ss -tn dst 10.0.0.5                 # নির্দিষ্ট host-এর সাথে connection
sudo lsof -i :443                   # বিকল্প
```

Output:

```
Netid State  Local Address:Port  Peer Address:Port Process
tcp   LISTEN 0.0.0.0:22          0.0.0.0:*         users:(("sshd",pid=812))
tcp   LISTEN 127.0.0.1:3306      0.0.0.0:*         users:(("mysqld",pid=990))
```

💡 `0.0.0.0:22` = সব interface-এ শুনছে (বাইরে থেকে আসা যায়)। `127.0.0.1:3306` = শুধু local (বাইরে থেকে connect হবে না, firewall খুলেও না!) — খুব প্রচলিত troubleshooting কারণ।

---

## 15.5 DNS in depth

### Resolution-এর ক্রম

1. `/etc/hosts` (local override)
2. DNS server (`/etc/resolv.conf`)

ক্রম ঠিক করে `/etc/nsswitch.conf`-এর `hosts:` লাইন।

```bash
cat /etc/resolv.conf
resolvectl status          # 🟠 Ubuntu (systemd-resolved) — আসল DNS server এখানে দেখুন
getent hosts google.com    # ⭐ system যেভাবে resolve করে সেভাবে (hosts file সহ)
```

> 🟠 **Ubuntu:** `/etc/resolv.conf`-এ `nameserver 127.0.0.53` দেখবেন = local systemd-resolved stub। আসল server `resolvectl status`-এ। এই file সরাসরি edit করবেন না, netplan-এ DNS দিন।
> 🔴 **RHEL:** NetworkManager `/etc/resolv.conf` লেখে। nmcli দিয়ে DNS দিন।

### `dig`: DNS-এর microscope

```bash
dig google.com                 # A record
dig +short google.com          # শুধু উত্তর
dig google.com MX              # mail server
dig google.com NS              # name server
dig -x 8.8.8.8                 # reverse (IP → নাম)
dig @1.1.1.1 example.com       # নির্দিষ্ট DNS server-কে জিজ্ঞেস করো ⭐
dig +trace example.com         # root থেকে পুরো পথ
host google.com                # সহজ বিকল্প
nslookup google.com
```

> `dig` package: 🔴 `bind-utils`, 🟠 `dnsutils` (বা `bind9-dnsutils`)।

| Record | মানে |
|---|---|
| A / AAAA | নাম → IPv4 / IPv6 |
| CNAME | alias (এক নাম → আরেক নাম) |
| MX | mail server |
| TXT | যাচাই, SPF, DKIM |
| NS | কোন server এই domain-এর দায়িত্বে |
| PTR | reverse (IP → নাম) |

---

## 15.6 Hostname

```bash
hostnamectl                            # দেখো
sudo hostnamectl set-hostname web01.example.com
```

`/etc/hosts`-এ নিজের নাম যোগ করুন: `127.0.1.1 web01.example.com web01` (Debian রীতি)।

---

## 15.7 Packet capture: `tcpdump` (expert tool)

```
sudo tcpdump  -i ens33  -nn  port 443 and host 10.0.0.5  -c 50  -w cap.pcap
                 │        │       └─ filter (BPF)               │     └─ file-এ লেখো (Wireshark-এ খুলুন)
                 │        └─ নাম/port নাম resolve করবে না        └─ ৫০টা packet
                 └─ interface (any = সব)
```

```bash
sudo tcpdump -i any -nn icmp                       # ping আসছে কি?
sudo tcpdump -i ens33 -nn 'tcp[tcpflags] & tcp-syn != 0'   # শুধু SYN
sudo tcpdump -i ens33 -nn -A port 80               # -A = ASCII content
sudo tcpdump -i ens33 -nn udp port 53              # DNS query
```

💡 **Troubleshooting-এর সোনার কৌশল:** client থেকে connect করুন আর server-এ tcpdump চালান। Packet server-এ পৌঁছলে সমস্যা server/firewall-এ; না পৌঁছলে পথে।

অন্যান্য: `nmap` (port scan, শুধু নিজের/অনুমোদিত network-এ!), `iftop`/`nload` (bandwidth), `ethtool ens33` (link speed, duplex), `iperf3` (throughput test)।

---

## 15.8 Troubleshooting পদ্ধতি: নিচ থেকে উপরে

| ধাপ | প্রশ্ন | Command |
|---|---|---|
| 1. Link | cable/interface UP? | `ip -br link`, `ethtool ens33` |
| 2. IP | সঠিক IP আছে? | `ip -br a` |
| 3. Gateway | gateway-তে ping যায়? | `ip r`, `ping <gw>` |
| 4. Internet | বাইরের IP-তে যায়? | `ping 8.8.8.8` |
| 5. DNS | নাম resolve হয়? | `dig google.com`, `getent hosts` |
| 6. Port | service শুনছে? সঠিক address-এ? | `ss -tlnp` |
| 7. Firewall | local/remote firewall আটকাচ্ছে? | `nft list ruleset`, `firewall-cmd --list-all` |
| 8. Application | app log কী বলে? | `journalctl -u app`, `curl -v` |

---

## ✅ Checkpoint

- [ ] CIDR (/24, /16) ও private range
- [ ] `ip -br a`, `ip r`, `ip r get`, `ip neigh`
- [ ] `ss -tulpn` পড়ে `0.0.0.0` বনাম `127.0.0.1` বোঝা
- [ ] `dig @server`, `getent hosts`, `resolvectl`
- [ ] `mtr`, `nc -zv`, `curl -v`, `tcpdump` দিয়ে সমস্যা চিহ্নিত করা
- [ ] নিচ-থেকে-উপর ৮ ধাপের troubleshooting

## 🧪 Practice

1. দুই VM-এর `ip -br a` ও `ip r` থেকে IP, gateway লিখুন। একটা থেকে আরেকটায় ping করুন।
2. Ubuntu VM-এ `python3 -m http.server 8080 --bind 127.0.0.1` চালান। অন্য VM থেকে connect হচ্ছে না কেন, `ss` দিয়ে প্রমাণ করুন। তারপর `0.0.0.0` দিয়ে চালিয়ে আবার দেখুন।
3. `/etc/hosts`-এ `1.2.3.4 google.com` লিখে `ping google.com` ও `dig google.com` তুলনা করুন (কেন আলাদা?)। পরে লাইন মুছুন।
4. Server-এ `tcpdump -i any -nn port 8080` চালিয়ে client থেকে `curl` করুন, handshake দেখুন।
5. `mtr -rwc 20 8.8.8.8` এর report ব্যাখ্যা করুন।

---

[⬅ পূর্ববর্তী: LVM, RAID](14-lvm-raid-network-storage.md) | [Course home](README.md) | [পরবর্তী: Network Configuration ➡](16-network-configuration.md)
