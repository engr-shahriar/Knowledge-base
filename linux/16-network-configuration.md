# Module 16: Network Configuration — netplan, NetworkManager, sysconfig, ifupdown

[⬅ পূর্ববর্তী: Networking Fundamentals](15-networking-fundamentals.md) | [Course home](README.md) | [পরবর্তী: iptables in Depth ➡](17-iptables-in-depth.md)

**Level:** Intermediate → Advanced · **সময়:** ৪ ঘণ্টা · **Hands-on:** হ্যাঁ (console access রাখুন! ভুল config-এ SSH কেটে যাবে)

---

## 16.1 কোন distro-তে কোন পদ্ধতি? (মানচিত্র) ⭐

| Distro | Config tool | Config file | পেছনে কে চালায় (renderer/backend) |
|---|---|---|---|
| **Ubuntu Server 18.04+** | **netplan** | `/etc/netplan/*.yaml` | `systemd-networkd` |
| **Ubuntu Desktop** | netplan → NetworkManager | `/etc/netplan/*.yaml` + NM | `NetworkManager` |
| **Debian (classic)** | **ifupdown** | `/etc/network/interfaces` | `ifup`/`ifdown` |
| **RHEL/Rocky/Alma 9, 10** | **NetworkManager** (`nmcli`, `nmtui`) | `/etc/NetworkManager/system-connections/*.nmconnection` (keyfile) | `NetworkManager` |
| **RHEL 7 / 8 (legacy)** | NetworkManager + **sysconfig** | `/etc/sysconfig/network-scripts/ifcfg-*` | NM (ifcfg-rh plugin) |
| **Fedora** | NetworkManager | keyfile | NM |
| **Cloud image (সব)** | cloud-init প্রথম boot-এ উপরেরগুলো লেখে | `/etc/cloud/cloud.cfg.d/` | — |

> 🔴 **RHEL timeline:** RHEL 7/8-এ `ifcfg-*` file ছিল প্রধান পদ্ধতি। RHEL 9-এ নতুন profile keyfile format-এ যায় (ifcfg deprecated, তবে পড়া যায়)। **RHEL 10-এ ifcfg-এর support সরানো হয়েছে**: সব কিছু keyfile বা `nmcli`। পুরনো file রূপান্তর: `sudo nmcli connection migrate`।

### আমার system কী ব্যবহার করছে?

```bash
ls /etc/netplan/ 2>/dev/null                  # আছে → netplan (Ubuntu)
systemctl is-active NetworkManager systemd-networkd
nmcli general status 2>/dev/null              # NM চললে উত্তর দেবে
networkctl 2>/dev/null                        # networkd চললে
cat /etc/network/interfaces 2>/dev/null       # Debian ifupdown
```

⚠️ **একই interface দুটো manager দিয়ে চালাবেন না** (যেমন NM ও networkd দুটোই ens33-কে নিয়ন্ত্রণ করলে অদ্ভুত সমস্যা হয়)।

---

## 16.2 netplan (Ubuntu) ⭐

netplan নিজে network চালায় না। এটা একটা **YAML অনুবাদক**: আপনার YAML পড়ে systemd-networkd বা NetworkManager-এর config বানিয়ে দেয়।

```
/etc/netplan/50-cloud-init.yaml  ──netplan generate──►  /run/systemd/network/*.network
                                                         (বা NetworkManager config)
```

### DHCP

```yaml
# /etc/netplan/01-netcfg.yaml
network:
  version: 2
  renderer: networkd          # বা NetworkManager
  ethernets:
    ens33:
      dhcp4: true
```

### Static IP (সবচেয়ে প্রচলিত কাজ)

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens33:
      dhcp4: false
      addresses:
        - 192.168.56.10/24          # একাধিক IP দেওয়া যায়
      routes:
        - to: default               # ⭐ পুরনো "gateway4:" deprecated, এখন routes
          via: 192.168.56.1
      nameservers:
        addresses: [1.1.1.1, 8.8.8.8]
        search: [example.local]
```

YAML-এর নিয়ম: **space দিয়ে indent (tab নয়!)**, একই স্তরে একই সংখ্যক space। `-` = list-এর item।

### প্রয়োগ করা (নিরাপদ পদ্ধতি) ⭐

```bash
sudo chmod 600 /etc/netplan/*.yaml   # নতুন version-এ permission খোলা থাকলে সতর্কতা দেয়
sudo netplan generate                 # শুধু syntax যাচাই ও config বানাও
sudo netplan try                      # ⭐ প্রয়োগ করে, ১২০ সেকেন্ডে Enter না চাপলে আগের অবস্থায় ফেরত
sudo netplan apply                    # স্থায়ী প্রয়োগ
netplan status                        # (নতুন version) বর্তমান অবস্থা
ip -br a && ip r
```

`netplan try` = remote server-এ দড়ি-সহ লাফ। SSH কেটে গেলে Enter চাপতে পারবেন না, তাই স্বয়ংক্রিয় rollback হবে।

### Static route যোগ

```yaml
      routes:
        - to: default
          via: 192.168.56.1
        - to: 10.20.0.0/16
          via: 192.168.56.254
          metric: 100
```

### একাধিক NIC: শুধু একটায় default gateway

```yaml
  ethernets:
    ens33:
      addresses: [203.0.113.10/24]
      routes: [{to: default, via: 203.0.113.1}]
    ens34:
      addresses: [10.0.0.10/24]      # শুধু internal, কোনো default route নয়
```

### Cloud-init সাবধানতা

Cloud VM-এ `50-cloud-init.yaml` cloud-init বানায় ও reboot-এ আবার লিখতে পারে। স্থায়ী পরিবর্তনের জন্য:

```bash
echo "network: {config: disabled}" | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
```

তারপর নিজের yaml লিখুন।

---

## 16.3 NetworkManager: `nmcli` in depth ⭐ (RHEL-এর প্রধান tool)

### দুটো ধারণা

| শব্দ | মানে |
|---|---|
| **Device** | আসল interface (`ens33`) |
| **Connection (profile)** | settings-এর একটা সংকলন, যা device-এ প্রয়োগ হয়। একটা device-এর একাধিক profile থাকতে পারে (যেমন "office", "home"), একসাথে একটা active |

```bash
nmcli general status
nmcli device status             # ⭐ device ও কোন connection লাগানো
nmcli connection show           # সব profile (nmcli con show)
nmcli connection show ens33     # একটা profile-এর সব setting
nmcli -f ipv4 con show ens33    # শুধু IPv4 অংশ
```

💡 `nmcli`-তে abbreviation চলে: `connection` = `con` = `c`, `device` = `dev` = `d`, `modify` = `mod`। Tab completion আছে।

### Static IP (বিদ্যমান profile বদলানো)

```
sudo nmcli con mod ens33  ipv4.method manual  ipv4.addresses 192.168.56.20/24 \
           │       │       │                   │
           │       │       │                   └─ IP/prefix (কমা দিয়ে একাধিক)
           │       │       └─ manual = static, auto = DHCP
           │       └─ কোন profile
           └─ modify
     ipv4.gateway 192.168.56.1  ipv4.dns "1.1.1.1 8.8.8.8"  ipv4.dns-search example.local \
     connection.autoconnect yes
sudo nmcli con up ens33          # ⭐ পরিবর্তন প্রয়োগ (profile আবার চালু করলেই কার্যকর হয়)
```

| Property | মানে |
|---|---|
| `ipv4.method` | `auto` (DHCP), `manual`, `disabled`, `link-local`, `shared` |
| `ipv4.addresses` | IP/prefix |
| `ipv4.gateway` | default gateway |
| `ipv4.dns` | DNS server |
| `ipv4.ignore-auto-dns yes` | DHCP-র দেওয়া DNS উপেক্ষা |
| `+ipv4.addresses` | ⭐ `+` = বিদ্যমানের সাথে যোগ; `-` = সরাও |
| `ipv4.routes` | static route: `"10.20.0.0/16 192.168.56.254"` |
| `ipv4.route-metric` | route priority |
| `ipv6.method` | `disabled` দিয়ে IPv6 বন্ধ |
| `connection.autoconnect` | boot-এ চালু |

### নতুন profile বানানো

```bash
sudo nmcli con add type ethernet con-name office ifname ens34 \
     ipv4.method manual ipv4.addresses 10.0.0.20/24 ipv4.gateway 10.0.0.1 ipv4.dns 10.0.0.2
sudo nmcli con up office
```

### দরকারি কাজ

```bash
sudo nmcli con mod ens33 +ipv4.addresses 192.168.56.21/24    # দ্বিতীয় IP যোগ
sudo nmcli con mod ens33 +ipv4.routes "10.20.0.0/16 192.168.56.254"
sudo nmcli con mod ens33 ipv4.method auto ipv4.addresses "" ipv4.gateway ""   # DHCP-তে ফেরত
sudo nmcli con down ens33 / up ens33
sudo nmcli con reload                    # হাতে file বদলালে NM-কে আবার পড়াও
sudo nmcli con delete office
sudo nmcli dev disconnect ens34
nmcli dev wifi list ; sudo nmcli dev wifi connect "SSID" password "pass"   # Wi-Fi
sudo nmcli general hostname web01.example.com
```

### `nmtui`: menu-ভিত্তিক (নতুনদের জন্য দারুণ)

```bash
sudo nmtui
```

Arrow key ও Enter দিয়ে "Edit a connection" → পরিবর্তন → OK → "Activate a connection" দিয়ে আবার চালু।

### Keyfile format (RHEL 9/10)

```ini
# /etc/NetworkManager/system-connections/ens33.nmconnection   (permission 600)
[connection]
id=ens33
type=ethernet
interface-name=ens33
autoconnect=true

[ipv4]
method=manual
address1=192.168.56.20/24,192.168.56.1
dns=1.1.1.1;8.8.8.8;
route1=10.20.0.0/16,192.168.56.254

[ipv6]
method=disabled
```

হাতে edit করলে: `sudo chmod 600 file && sudo nmcli con reload && sudo nmcli con up ens33`। তবে nmcli ব্যবহার করাই ভালো।

---

## 16.4 Legacy sysconfig: `ifcfg-*` (RHEL 7/8, CentOS 7)

এখনও অনেক পুরনো production server-এ পাবেন, তাই চেনা জরুরি।

```bash
# /etc/sysconfig/network-scripts/ifcfg-ens33
TYPE=Ethernet
BOOTPROTO=none            # none/static = static, dhcp = DHCP
NAME=ens33
DEVICE=ens33
ONBOOT=yes                # boot-এ চালু
IPADDR=192.168.56.20
PREFIX=24                 # বা NETMASK=255.255.255.0
GATEWAY=192.168.56.1
DNS1=1.1.1.1
DNS2=8.8.8.8
DEFROUTE=yes
```

Static route: `/etc/sysconfig/network-scripts/route-ens33`:

```
10.20.0.0/16 via 192.168.56.254 dev ens33
```

প্রয়োগ:

```bash
sudo nmcli con reload && sudo nmcli con up ens33      # RHEL 8
sudo systemctl restart network                         # RHEL 7 (পুরনো network service)
```

অন্যান্য sysconfig file: `/etc/sysconfig/network` (global: `GATEWAY`, `HOSTNAME` পুরনো দিনে)।

**Migration (RHEL 9):** `sudo nmcli connection migrate` → সব ifcfg profile keyfile-এ রূপান্তর। RHEL 10-এ upgrade করার আগে এটা বাধ্যতামূলক।

---

## 16.5 Debian classic: `/etc/network/interfaces` (ifupdown)

```bash
# /etc/network/interfaces
auto lo
iface lo inet loopback

auto ens33
iface ens33 inet static
    address 192.168.56.30/24
    gateway 192.168.56.1
    dns-nameservers 1.1.1.1 8.8.8.8      # resolvconf package থাকলে কাজ করে
    up ip route add 10.20.0.0/16 via 192.168.56.254

# DHCP উদাহরণ
# iface ens34 inet dhcp
```

```bash
sudo ifdown ens33 && sudo ifup ens33     # একসাথে চালান (SSH-এ এক লাইনে!)
sudo systemctl restart networking
```

`auto` = boot-এ চালু, `allow-hotplug` = device আসলে চালু।

---

## 16.6 systemd-networkd সরাসরি (expert, container host/minimal)

```ini
# /etc/systemd/network/10-ens33.network
[Match]
Name=ens33

[Network]
Address=192.168.56.40/24
Gateway=192.168.56.1
DNS=1.1.1.1
```

```bash
sudo systemctl enable --now systemd-networkd
networkctl                 # সব link-এর অবস্থা
networkctl status ens33
sudo networkctl reload
```

---

## 16.7 Bonding, VLAN, Bridge (Advanced) ⭐

### Bonding: দুটো NIC এক করে redundancy/গতি

| Mode | নাম | কাজ | Switch config লাগে? |
|---|---|---|---|
| 0 | balance-rr | পালাক্রমে | হ্যাঁ |
| 1 | **active-backup** | একটা চলে, নষ্ট হলে অন্যটা | ❌ না (সবচেয়ে সহজ) |
| 4 | **802.3ad (LACP)** | দুটো একসাথে, গতি + redundancy | ✅ হ্যাঁ, LACP |
| 6 | balance-alb | adaptive load balance | না |

**nmcli (RHEL):**

```bash
sudo nmcli con add type bond con-name bond0 ifname bond0 bond.options "mode=active-backup,miimon=100" \
     ipv4.method manual ipv4.addresses 192.168.56.50/24 ipv4.gateway 192.168.56.1
sudo nmcli con add type ethernet con-name bond0-p1 ifname ens34 master bond0
sudo nmcli con add type ethernet con-name bond0-p2 ifname ens35 master bond0
sudo nmcli con up bond0
cat /proc/net/bonding/bond0           # ⭐ অবস্থা: কোন slave active
```

> RHEL-এ **team** driver (`teamd`) RHEL 9-এ deprecated, RHEL 10-এ সরানো: bond ব্যবহার করুন।

**netplan (Ubuntu):**

```yaml
network:
  version: 2
  ethernets:
    ens34: {}
    ens35: {}
  bonds:
    bond0:
      interfaces: [ens34, ens35]
      parameters:
        mode: active-backup
        mii-monitor-interval: 100
      addresses: [192.168.56.50/24]
      routes: [{to: default, via: 192.168.56.1}]
```

### VLAN: এক তারে একাধিক আলাদা network

```bash
# nmcli: ens33-এর উপর VLAN 100
sudo nmcli con add type vlan con-name vlan100 dev ens33 id 100 \
     ipv4.method manual ipv4.addresses 10.100.0.10/24
```

```yaml
# netplan
  vlans:
    vlan100:
      id: 100
      link: ens33
      addresses: [10.100.0.10/24]
```

Switch port "trunk" হতে হবে।

### Bridge: VM/container-কে আসল network-এ যুক্ত করা (KVM host)

```bash
sudo nmcli con add type bridge con-name br0 ifname br0 \
     ipv4.method manual ipv4.addresses 192.168.56.60/24 ipv4.gateway 192.168.56.1 ipv4.dns 1.1.1.1
sudo nmcli con add type ethernet con-name br0-port ifname ens33 master br0
sudo nmcli con up br0
bridge link            # কোন port bridge-এ আছে
```

```yaml
# netplan
  bridges:
    br0:
      interfaces: [ens33]
      addresses: [192.168.56.60/24]
      routes: [{to: default, via: 192.168.56.1}]
      parameters: {stp: false}
```

---

## 16.8 পাশাপাশি তুলনা: একই static IP, চার উপায়

| | netplan | nmcli | ifcfg (legacy) | interfaces |
|---|---|---|---|---|
| IP | `addresses: [IP/24]` | `ipv4.addresses IP/24` | `IPADDR=` `PREFIX=` | `address IP/24` |
| Gateway | `routes: [{to: default, via: GW}]` | `ipv4.gateway GW` | `GATEWAY=` | `gateway GW` |
| DNS | `nameservers: addresses:` | `ipv4.dns` | `DNS1=` | `dns-nameservers` |
| Static | `dhcp4: false` | `ipv4.method manual` | `BOOTPROTO=none` | `inet static` |
| প্রয়োগ | `netplan try/apply` | `nmcli con up` | `nmcli con reload; up` | `ifdown; ifup` |

---

## 16.9 অন্যান্য network setting

```bash
# IP forwarding (router/NAT/Kubernetes)
echo "net.ipv4.ip_forward = 1" | sudo tee /etc/sysctl.d/90-forward.conf
sudo sysctl --system

# Interface নাম পুরনো ধাঁচে (eth0) চান? kernel arg: net.ifnames=0 biosdevname=0 (সাধারণত দরকার নেই)

# MTU
sudo nmcli con mod ens33 802-3-ethernet.mtu 9000    # jumbo frame
# netplan: mtu: 9000
```

---

## 16.10 Troubleshooting চেকলিস্ট

| লক্ষণ | দেখুন |
|---|---|
| Config দিলাম, কাজ করছে না | প্রয়োগ করেছেন? (`netplan apply`, `nmcli con up`) |
| netplan: "Invalid YAML" | tab ব্যবহার করেছেন? indent মিলছে? `netplan generate --debug` |
| reboot-এ setting হারায় | cloud-init overwrite করছে? `ip` দিয়ে অস্থায়ী setting দিয়েছিলেন? |
| দুটো default route | `ip r` → একটার gateway সরান বা metric দিন |
| DNS কাজ করে না, ping IP-তে কাজ করে | `resolvectl status` / `cat /etc/resolv.conf` / `ipv4.ignore-auto-dns` |
| NM interface ধরছে না | `nmcli dev status`-এ "unmanaged"? `/etc/NetworkManager/conf.d/` বা netplan renderer দেখুন |
| Log | `journalctl -u NetworkManager -b`, `journalctl -u systemd-networkd` |

---

## ✅ Checkpoint

- [ ] কোন distro কোন network stack ব্যবহার করে, নিজে বের করতে
- [ ] netplan YAML লিখে `netplan try` দিয়ে নিরাপদে প্রয়োগ
- [ ] `nmcli con mod/add/up`, `+ipv4.addresses`, `nmtui`
- [ ] ifcfg file পড়তে ও RHEL 9-এ migrate করতে
- [ ] Debian `/etc/network/interfaces`
- [ ] Bond (active-backup), VLAN, bridge বানাতে

## 🧪 Practice (console খোলা রেখে!)

1. Ubuntu VM-এ netplan দিয়ে static IP, দুটো DNS ও একটা static route দিন; `netplan try` ব্যবহার করুন।
2. Rocky VM-এ `nmcli` দিয়ে একই কাজ করুন, তারপর `.nmconnection` file খুলে দেখুন কী লেখা হলো।
3. Rocky-তে দুটো extra NIC যোগ করে `active-backup` bond বানান; একটা NIC `nmcli dev disconnect` করে `/proc/net/bonding/bond0`-এ failover দেখুন।
4. একটা VLAN interface বানান (VM-এ traffic না গেলেও config-এর অভ্যাস হবে)।
5. একটা ifcfg file হাতে লিখে (RHEL 9-এ) `nmcli connection migrate` দিয়ে রূপান্তর করুন।

---

[⬅ পূর্ববর্তী: Networking Fundamentals](15-networking-fundamentals.md) | [Course home](README.md) | [পরবর্তী: iptables in Depth ➡](17-iptables-in-depth.md)
