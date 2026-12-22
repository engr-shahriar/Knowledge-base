# Module 02: Lab তৈরি ও Asterisk Installation

[⬅ পূর্ববর্তী: Telephony, VoIP ও Asterisk পরিচিতি](01-telephony-and-asterisk-basics.md) | [Course home](README.md) | [পরবর্তী: Asterisk CLI, Config File ও Module ➡](03-cli-config-and-modules.md)

**Level:** Beginner · **সময়:** ৩–৪ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 2.1 Lab-এর নকশা

```
  Laptop (softphone 1001)  ──┐
  Mobile (softphone 1002)  ──┼── Wi-Fi/LAN 192.168.10.0/24 ──  Asterisk VM 192.168.10.10
  আরেকটা PC (sngrep, SIPp) ──┘
```

| জিনিস | প্রস্তাব |
|---|---|
| Asterisk server | VM: Ubuntu 24.04 LTS বা Debian 12/13, 2 vCPU, 2 GB RAM, 20 GB disk |
| VM network | **Bridged** mode (NAT mode-এ ফোন server-কে পাবে না, শুরুতেই এক-পাশে-শব্দ সমস্যা হবে) |
| Softphone | **Linphone** বা **MicroSIP** (Windows), Linphone/Zoiper (mobile) |

> 💡 পুরো course-এ server IP `192.168.10.10` ধরা হয়েছে। আপনারটা `ip -br addr` দিয়ে দেখে বদলে নিন।

---

## 2.2 তিনটা পথ, কোনটা নেবেন

| পথ | সুবিধা | অসুবিধা |
|---|---|---|
| **Source থেকে build** ⭐ | সর্বশেষ version, দরকারি module নিজে বাছা, professional-দের পথ | ১৫–৩০ মিনিট লাগে |
| `apt install asterisk` | ১ মিনিট | Version পুরনো হতে পারে; Debian 12-তে package নেই |
| Docker | দ্রুত পরীক্ষা | RTP port ও NAT নিয়ে বাড়তি ঝামেলা ([Module 36](36-docker-ansible-backup-upgrade.md)) |

---

## 2.3 Source থেকে install (Ubuntu/Debian ও RHEL)

### ধাপ ১: Source নামান

```bash
sudo apt update && sudo apt install -y wget tar          # 🟠 Debian/Ubuntu
sudo dnf install -y wget tar                             # 🔴 RHEL/Rocky/Alma

cd /usr/src
sudo wget https://downloads.asterisk.org/pub/telephony/asterisk/asterisk-22-current.tar.gz
sudo tar -xzvf asterisk-22-current.tar.gz
cd asterisk-22.*/
```

| অংশ | কাজ |
|---|---|
| `asterisk-22-current.tar.gz` | 22 শাখার সর্বশেষ release-এর স্থায়ী link (24 চাইলে `24`) |
| `tar -x` | extract (খোলো) |
| `-z` | gzip |
| `-v` | কী কী বের হলো দেখাও |
| `-f` | এই file থেকে |

### ধাপ ২: Dependency

```bash
sudo contrib/scripts/install_prereq install
```

এই script Debian ও RHEL দুটোই চেনে, দরকারি সব `-dev`/`-devel` package বসায়। 🔴 RHEL-এ আগে `sudo dnf install -y epel-release && sudo dnf config-manager --set-enabled crb` দিন।

### ধাপ ৩: configure

```bash
sudo ./configure --with-jansson-bundled --with-pjproject-bundled
```

| Option | কাজ |
|---|---|
| `./configure` | System-এ কী library আছে পরীক্ষা করে build-এর পরিকল্পনা বানায় |
| `--with-pjproject-bundled` | Asterisk-এর সাথে পরীক্ষিত PJSIP library নিজেই নামায় (এখন default) |
| `--with-jansson-bundled` | JSON library-ও একইভাবে (ARI-তে লাগে) |
| `--prefix=/opt/ast` | (ঐচ্ছিক) অন্য folder-এ install, দুই version পাশাপাশি রাখতে |

শেষে তারা (*) দিয়ে আঁকা Asterisk logo দেখলে সফল। `configure: error` এলে তার ঠিক আগের লাইনে কোন library নেই লেখা থাকে।

### ধাপ ৪: menuselect (কোন module বানাবেন)

```bash
sudo make menuselect           # তীর চিহ্ন + Space দিয়ে বাছাই, x চেপে save
```

GUI ছাড়া, script-এ ব্যবহারের মতো করে:

```bash
sudo make menuselect.makeopts
sudo menuselect/menuselect \
  --enable codec_opus \
  --enable CORE-SOUNDS-EN-ALAW \
  --enable CORE-SOUNDS-EN-G722 \
  --disable BUILD_NATIVE \
  menuselect.makeopts
```

| Option | কেন |
|---|---|
| `--enable codec_opus` | WebRTC-তে ভালো মানের audio (Sangoma-র binary নামায়) |
| `CORE-SOUNDS-EN-ALAW` | alaw format-এ sound, transcoding লাগবে না |
| `--disable BUILD_NATIVE` | ⭐ অন্য CPU-র server-এ copy করলেও চলবে। না দিলে "Illegal instruction" crash হতে পারে |

পর্দায় `XXX` চিহ্নিত module মানে তার dependency নেই। Module-টা select করলে নিচে লেখা থাকে কী লাগবে।

### ধাপ ৫: build ও install

```bash
sudo make -j"$(nproc)"       # -j = কয়টা কাজ একসাথে; $(nproc) = CPU সংখ্যা
sudo make install            # binary ও module বসায়
sudo make samples            # ⚠️ নমুনা config; আগে থেকে config থাকলে চালাবেন না, overwrite করে (.old রাখে)
sudo make config             # init/systemd service বসায়
sudo make install-logrotate  # /etc/logrotate.d/asterisk
sudo ldconfig                # নতুন library চিনিয়ে দেওয়া
```

> 💡 `make samples` হাজার লাইনের config দেয়, শেখার reference হিসেবে দারুণ, কিন্তু production-এ বিপজ্জনক (অচেনা demo dialplan চালু থাকে)। Lab-এ: `sudo make samples` চালিয়ে `sudo mv /etc/asterisk /etc/asterisk.samples`, তারপর `sudo make basic-pbx` দিয়ে ছোট পরিষ্কার config নিন অথবা এই course-এর config নিজে লিখুন।

---

## 2.4 আলাদা user দিয়ে চালান (root নয়) ⭐

Asterisk root হিসেবে চললে, একটা dialplan ভুলেই hacker পুরো server পাবে।

```bash
sudo groupadd --system asterisk
sudo useradd  --system --gid asterisk --home-dir /var/lib/asterisk --shell /usr/sbin/nologin asterisk
sudo chown -R asterisk:asterisk /etc/asterisk /var/lib/asterisk /var/log/asterisk /var/spool/asterisk
sudo chmod -R o-rwx /etc/asterisk          # config-এ password থাকে, অন্যরা পড়বে না
```

| অংশ | মানে |
|---|---|
| `--system` | মানুষ নয়, service-এর account |
| `--shell /usr/sbin/nologin` | এই user দিয়ে login করা যাবে না |
| `chown -R user:group` | folder-এর ভেতরের সবকিছুর মালিক বদলাও |
| `chmod o-rwx` | others-এর read/write/execute সরাও |

### নিজের systemd service

`/etc/systemd/system/asterisk.service`:

```ini
[Unit]
Description=Asterisk PBX
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
User=asterisk
Group=asterisk
RuntimeDirectory=asterisk
RuntimeDirectoryMode=0750
ExecStart=/usr/sbin/asterisk -f -C /etc/asterisk/asterisk.conf
ExecReload=/usr/sbin/asterisk -rx 'core reload'
Restart=on-failure
RestartSec=3
LimitNOFILE=65536
LimitCORE=infinity
AmbientCapabilities=CAP_NET_ADMIN CAP_NET_BIND_SERVICE

[Install]
WantedBy=multi-user.target
```

| লাইন | কেন |
|---|---|
| `-f` | foreground-এ থাকো, systemd-ই দেখাশোনা করবে |
| `RuntimeDirectory=asterisk` | `/run/asterisk` নিজে বানায় (control socket থাকে) |
| `Restart=on-failure` | Crash করলে ৩ সেকেন্ড পর আবার চালু |
| `LimitNOFILE=65536` | প্রতিটা call কয়েকটা file/socket খোলে; default 1024-এ কম call-এই শেষ |
| `LimitCORE=infinity` | Crash হলে core dump, কারণ খুঁজতে |
| `CAP_NET_ADMIN` | Packet-এ উচ্চ QoS (ToS/CoS) বসানোর অনুমতি |

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now asterisk      # এখনই চালু + প্রতি boot-এ
systemctl status asterisk --no-pager
```

> ⚠️ `make config` আগে চালিয়ে থাকলে পুরনো init script-ও আছে। উপরের unit file থাকলে systemd সেটাকেই অগ্রাধিকার দেয়।

---

## 2.5 কাজ করছে কিনা যাচাই

```bash
sudo asterisk -rx "core show version"
sudo asterisk -rx "core show uptime"
sudo asterisk -rx "module show like pjsip"
sudo ss -lunp | grep asterisk
```

| অংশ | মানে |
|---|---|
| `asterisk -r` | চলমান Asterisk-এর সাথে যুক্ত হও (remote console) |
| `-x "command"` | একটা command চালিয়ে বের হয়ে যাও |
| `ss -l -u -n -p` | listening, UDP, নম্বরে দেখাও, কোন process |

---

## 2.6 কোন folder-এ কী থাকে ⭐ (মুখস্থ)

| Path | কী থাকে | Backup? |
|---|---|---|
| `/etc/asterisk/` | সব config (`.conf`) | ✅ অবশ্যই |
| `/var/lib/asterisk/astdb.sqlite3` | AstDB (Module 14) | ✅ |
| `/var/lib/asterisk/sounds/` | Sound file; নিজেরটা `sounds/custom/` | ✅ custom |
| `/var/lib/asterisk/agi-bin/` | AGI script | ✅ |
| `/var/log/asterisk/` | Log, `cdr-csv/`, `queue_log` | দরকারমতো |
| `/var/spool/asterisk/monitor/` | Call recording | ✅ নীতি অনুযায়ী |
| `/var/spool/asterisk/voicemail/` | Voicemail | ✅ |
| `/var/spool/asterisk/outgoing/` | Call file (Module 18) | না |
| `/usr/lib/asterisk/modules/` | `.so` module | না |
| `/run/asterisk/asterisk.ctl` | CLI-এর control socket | না |

এই path গুলো `asterisk.conf`-এর `[directories]`-এ বদলানো যায়। বর্তমান মান: `asterisk -rx "core show settings"`।

---

## 2.7 Firewall (Lab-এর ন্যূনতম)

```bash
sudo ufw allow from 192.168.10.0/24 to any port 5060 proto udp comment 'SIP LAN'
sudo ufw allow from 192.168.10.0/24 to any port 10000:20000 proto udp comment 'RTP LAN'
sudo ufw allow OpenSSH && sudo ufw enable
```

🔴 RHEL: `sudo firewall-cmd --permanent --add-rich-rule='rule family=ipv4 source address=192.168.10.0/24 port port=5060 protocol=udp accept' && sudo firewall-cmd --reload`

⚠️ **5060 কখনো পুরো internet-এর জন্য খুলবেন না।** খোলার কয়েক মিনিটের মধ্যেই scanner আসে। বিস্তারিত [Module 21](21-security-and-acl.md)।

---

## 2.8 Troubleshooting

| লক্ষণ | কারণ | সমাধান |
|---|---|---|
| `configure: error: *** uuid support not found` | dev library নেই | `install_prereq install`, অথবা `apt install uuid-dev` |
| `Unable to connect to remote asterisk (does /var/run/asterisk/asterisk.ctl exist?)` | Asterisk চলছে না, বা আপনার permission নেই | `systemctl status asterisk`; `sudo` দিয়ে চালান |
| `Illegal instruction (core dumped)` | অন্য CPU-র জন্য build | `BUILD_NATIVE` বন্ধ করে rebuild |
| চালু হয়েই বন্ধ | Config ভুল বা permission | `sudo -u asterisk asterisk -cvvvg` চালিয়ে শেষ লাইনগুলো পড়ুন |
| `chan_pjsip.so` নেই | Build-এ বাদ গেছে | `make menuselect`-এ `XXX` কিনা দেখুন |
| Port 5060 দখল | আগের Asterisk বা অন্য কিছু চলছে | `sudo ss -lunp 'sport = :5060'` |

`asterisk -cvvvg`: `-c` console সহ চালাও, `-v` যত বেশি তত বিস্তারিত, `-g` crash হলে core dump।

---

## ✅ Checkpoint

- [ ] Source থেকে build-এর ৫ ধাপ (configure → menuselect → make → install → config)
- [ ] কেন আলাদা `asterisk` user
- [ ] গুরুত্বপূর্ণ folder গুলো না দেখে বলতে পারি

## 🧪 Practice

1. Asterisk 22 install করে `core show version` দেখান।
2. `ps -o user,cmd -C asterisk` দিয়ে প্রমাণ করুন যে root হিসেবে চলছে না।
3. ইচ্ছা করে `sudo pkill -9 asterisk` দিন। ৫ সেকেন্ড পর `systemctl status`-এ দেখুন নিজে ফিরে এসেছে কিনা।
4. VM-এর snapshot নিন, নাম দিন `clean-asterisk`।

---

[⬅ পূর্ববর্তী: Telephony, VoIP ও Asterisk পরিচিতি](01-telephony-and-asterisk-basics.md) | [Course home](README.md) | [পরবর্তী: Asterisk CLI, Config File ও Module ➡](03-cli-config-and-modules.md)
