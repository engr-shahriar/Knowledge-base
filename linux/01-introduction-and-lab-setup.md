# Module 01: Linux পরিচিতি ও Lab তৈরি

[Course home](README.md) | [পরবর্তী: Shell ও Filesystem ➡](02-shell-and-filesystem.md)

**Level:** Beginner · **সময়:** ২ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 1.1 Linux আসলে কী?

**Linux** হলো একটা **kernel**: operating system-এর সেই মূল অংশ যেটা CPU, RAM, disk, network card-এর সাথে সরাসরি কথা বলে। আমরা যেটাকে সাধারণভাবে "Linux" বলি, সেটা আসলে kernel + হাজারো tool (GNU coreutils, bash, systemd ইত্যাদি) মিলে একটা **distribution (distro)**।

**উপমা:** গাড়ির কথা ভাবুন।
- **Kernel** = engine। চোখে পড়ে না, কিন্তু সবকিছু চালায়।
- **Shell** (bash, zsh) = steering wheel আর pedal। আপনি এটা দিয়ে engine-কে নির্দেশ দেন।
- **Distro** (Ubuntu, RHEL) = গাড়ির brand ও model। engine একই ধরনের, কিন্তু dashboard, সিট আর সার্ভিসিং আলাদা।

### Linux Administrator কী করেন?

একজন **Linux System Administrator (sysadmin)** server গুলোকে সুস্থ, নিরাপদ ও চালু রাখেন:

| কাজ | উদাহরণ |
|---|---|
| User ও access দেখা | নতুন developer-এর account খোলা, sudo দেওয়া |
| Software install/update | `apt upgrade`, `dnf update`, security patch |
| Storage | নতুন disk যোগ, LVM বাড়ানো, disk full সমস্যা সমাধান |
| Network | IP দেওয়া, DNS ঠিক করা, firewall rule লেখা |
| Service চালানো | nginx, database, systemd service দেখা |
| Monitoring ও troubleshooting | "server slow কেন?", "website down কেন?" |
| Security | SSH hardening, SELinux, fail2ban, audit |
| Automation | Bash script, cron, Ansible |

এই course শেষে আপনি এই সবগুলো কাজ আত্মবিশ্বাসের সাথে করতে পারবেন।

---

## 1.2 Distro পরিবার: Debian বনাম Red Hat

এটা এই course-এর সবচেয়ে গুরুত্বপূর্ণ ধারণাগুলোর একটা। প্রায় সব server-distro দুই পরিবারের একটায় পড়ে:

| বিষয় | **Debian পরিবার** | **Red Hat (RHEL) পরিবার** |
|---|---|---|
| উদাহরণ | Debian, Ubuntu, Linux Mint, Kali | RHEL, Rocky Linux, AlmaLinux, CentOS Stream, Fedora, Oracle Linux, Amazon Linux |
| Package format | `.deb` | `.rpm` |
| Low-level tool | `dpkg` | `rpm` |
| High-level tool | `apt` | `dnf` (পুরনো: `yum`) |
| Admin group | `sudo` | `wheel` |
| Network config | **netplan** (Ubuntu), `/etc/network/interfaces` (Debian) | **NetworkManager** (`nmcli`), পুরনো: `/etc/sysconfig/network-scripts/ifcfg-*` |
| Default firewall | **ufw** (Ubuntu) / nftables | **firewalld** |
| Mandatory access control | **AppArmor** | **SELinux** |
| System log file | `/var/log/syslog`, `/var/log/auth.log` | `/var/log/messages`, `/var/log/secure` |
| Default filesystem | ext4 | XFS |
| Web server package | `apache2` | `httpd` |
| Service config folder | `/etc/default/` | `/etc/sysconfig/` |

💡 এই পুরো course-এ যেখানেই দুই পরিবারে পার্থক্য আছে, সেখানে এমন একটা box দেখবেন:

> 🔴 **RHEL** vs 🟠 **Debian/Ubuntu** — পার্থক্য এখানে লেখা থাকবে।

### ২০২৬ সালের প্রধান version (ডিসেম্বর ২০২৬ অনুযায়ী)

| Distro | Version | মন্তব্য |
|---|---|---|
| Ubuntu Server | **26.04 LTS** (এপ্রিল ২০২৬), 24.04 LTS | LTS = Long Term Support, ৫ বছর+ support। 25.10 থেকে `sudo`-র জায়গায় Rust-এ লেখা `sudo-rs` default |
| Debian | **13 "trixie"** (২০২৫) | খুব stable, সাধারণ |
| RHEL | **10** (২০২৫), 9 | Enterprise, paid support। RHEL 10-এ পুরনো `ifcfg` network file আর চলে না |
| Rocky / AlmaLinux | 10, 9 | RHEL-এর বিনামূল্যের binary-compatible clone |
| Fedora | সর্বশেষ | RHEL-এর "ভবিষ্যৎ", নতুন feature আগে আসে |

💡 **শেখার পরামর্শ:** দুটো VM বানান: একটা **Ubuntu Server 24.04/26.04**, আরেকটা **Rocky Linux 9/10** (বা AlmaLinux)। প্রতিটা command দুটোতেই চালান। এভাবেই একজন সত্যিকারের "দুই-পরিবারের" admin তৈরি হয়।

---

## 1.3 Lab তৈরি: কোথায় practice করবেন?

| উপায় | কার জন্য | সুবিধা | অসুবিধা |
|---|---|---|---|
| **VirtualBox / VMware Workstation** | Windows/Mac user | পুরো OS, disk/network সব practice করা যায় | RAM লাগে (প্রতি VM 2GB) |
| **WSL2** (Windows) | দ্রুত শুরু | এক command-এ Ubuntu | systemd/network/disk practice সীমিত |
| **Multipass** (Ubuntu VM) | দ্রুত Ubuntu VM | `multipass launch` ব্যস | শুধু Ubuntu |
| **Cloud VM** (AWS, Azure, DigitalOcean) | বাস্তব server অভিজ্ঞতা | আসল public IP | টাকা লাগতে পারে |
| **Vagrant** | অনেক VM বারবার বানানো | Code দিয়ে VM | একটু শিখতে হয় |

### Option A: WSL2 (Windows, ৫ মিনিটে)

PowerShell (Administrator) খুলে:

```powershell
wsl --install -d Ubuntu-24.04
```

| অংশ | মানে |
|---|---|
| `wsl` | Windows Subsystem for Linux tool |
| `--install` | install করো |
| `-d Ubuntu-24.04` | `-d` = `--distribution`, কোন distro |

তালিকা দেখতে: `wsl --list --online`। Rocky Linux-ও WSL-এ পাওয়া যায় (Microsoft Store বা image import করে)।

### Option B: VirtualBox-এ দুটো VM (প্রস্তাবিত)

1. VirtualBox install করুন।
2. ISO download করুন: Ubuntu Server (ubuntu.com/download/server) ও Rocky Linux (rockylinux.org)।
3. নতুন VM: 2 CPU, 2GB RAM, 20GB disk।
4. **Network:** Adapter 1 = NAT (internet), Adapter 2 = Host-only (আপনার PC থেকে SSH)।
5. Install-এর সময় "OpenSSH server" tick দিন।
6. **পরে Module 13-এর জন্য:** প্রতিটা VM-এ আরও ২-৩টা ছোট (5GB) disk যোগ করে রাখুন। Storage, LVM, RAID practice-এ লাগবে।

💡 **Snapshot নিন!** নতুন কিছু ভাঙার আগে VM-এর snapshot নিলে এক click-এ আগের অবস্থায় ফেরা যায়। এটা আপনাকে নির্ভয়ে experiment করার স্বাধীনতা দেবে।

---

## 1.4 প্রথম login ও কয়েকটা "আমি কোথায়?" command

```bash
whoami            # আমি কোন user?
hostname          # এই machine-এর নাম কী?
cat /etc/os-release   # কোন distro, কোন version?
uname -r          # kernel version
uptime            # কতক্ষণ চালু, load কত
```

`cat /etc/os-release`-এর উদাহরণ output:

```
NAME="Rocky Linux"
VERSION="9.5 (Blue Onyx)"
ID="rocky"
ID_LIKE="rhel centos fedora"
```

👉 `ID_LIKE` লাইনটা দেখুন। এটাই বলে দেয় distro কোন পরিবারের। Ubuntu-তে লেখা থাকবে `ID_LIKE=debian`।

### `uname -a` ভেঙে দেখা

```
uname   -a
│       └── option: -a = --all, সব তথ্য দেখাও
└── command: "unix name", system-এর তথ্য
```

| Option | কী দেখায় |
|---|---|
| `-s` | kernel-এর নাম (Linux) |
| `-r` | kernel release (যেমন 6.8.0-45-generic) |
| `-m` | hardware architecture (x86_64, aarch64) |
| `-n` | hostname |
| `-a` | সব একসাথে |

### Script-এ distro চেনার কৌশল

```bash
. /etc/os-release
echo "এটা $NAME, পরিবার: $ID_LIKE"
```

`.` (বা `source`) file-টাকে বর্তমান shell-এ পড়ে নেয়, ফলে তার ভেতরের `NAME`, `ID` variable হয়ে যায়।

---

## 1.5 Admin হওয়ার মানসিকতা (২০ বছরের অভিজ্ঞতা থেকে)

1. **আগে পড়ুন, পরে চালান।** অচেনা command internet থেকে copy করে root হিসেবে চালাবেন না।
2. **Backup ছাড়া config বদলাবেন না:** `cp file file.bak.$(date +%F)`।
3. **এক সময়ে একটা পরিবর্তন।** দশটা জিনিস একসাথে বদলালে কোনটায় ভাঙল বোঝা যায় না।
4. **Log আপনার সবচেয়ে বড় বন্ধু।** "কাজ করছে না" বলার আগে log দেখুন।
5. **Root হয়ে বসে থাকবেন না।** সাধারণ user হিসেবে কাজ করুন, দরকারে `sudo`।
6. **যা করলেন, লিখে রাখুন।** ছয় মাস পরে আপনি নিজেই ভুলে যাবেন।
7. **Production-এ শুক্রবার বিকেলে পরিবর্তন নয়।** 😄

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] Kernel, shell ও distro-র পার্থক্য বলতে
- [ ] Debian ও RHEL পরিবারের মূল ১০টা পার্থক্য বলতে
- [ ] একটা Linux lab (VM বা WSL) চালু করতে
- [ ] `/etc/os-release` পড়ে distro ও পরিবার চিনতে

## 🧪 Practice

1. দুটো VM বানান (Ubuntu + Rocky/Alma)। দুটোতেই `cat /etc/os-release` ও `uname -r` চালিয়ে পার্থক্য লিখে রাখুন।
2. দুটো VM-এ ২টা করে extra 5GB disk যোগ করুন (পরে লাগবে)।
3. দুটো VM-এর snapshot নিন, নাম দিন "fresh-install"।
4. ছোট একটা "lab notebook" (Markdown file) শুরু করুন, যেখানে প্রতিটা module-এ যা শিখলেন লিখবেন।

---

[Course home](README.md) | [পরবর্তী: Shell ও Filesystem ➡](02-shell-and-filesystem.md)
