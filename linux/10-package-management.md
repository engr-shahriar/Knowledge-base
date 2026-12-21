# Module 10: Package Management — apt বনাম dnf

[⬅ পূর্ববর্তী: Permission ও ACL](09-permissions-acl.md) | [Course home](README.md) | [পরবর্তী: Process, systemd ও Scheduling ➡](11-processes-systemd-scheduling.md)

**Level:** Beginner → Intermediate · **সময়:** ২–৩ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 10.1 Package ও Repository কী?

**Package** = program + তার config + তথ্য ("আমার কী কী লাগবে") এক file-এ বাঁধা।
**Repository (repo)** = package-এর অনলাইন গুদাম, যেটা distro বানায় ও sign করে।
**Dependency** = একটা package চলতে অন্য যেসব package লাগে।

**উপমা:** Repository = বিশ্বস্ত সুপারশপ। Package manager = দোকানের কর্মচারী, যে আপনার চাওয়া জিনিসের সাথে লাগবে এমন সব জিনিসও (dependency) নিজেই এনে দেয়।

| স্তর | 🟠 Debian/Ubuntu | 🔴 RHEL/Rocky/Alma/Fedora |
|---|---|---|
| Package file | `.deb` | `.rpm` |
| Low-level (একক file, dependency দেখে না) | `dpkg` | `rpm` |
| High-level (repo, dependency সমাধান) | `apt` (পুরনো `apt-get`) | `dnf` (পুরনো `yum`; RHEL 8+ এ `yum` = `dnf`) |
| Repo config | `/etc/apt/sources.list.d/*.sources` | `/etc/yum.repos.d/*.repo` |
| Cache | `/var/cache/apt/archives/` | `/var/cache/dnf/` |
| Log | `/var/log/apt/history.log`, `/var/log/dpkg.log` | `/var/log/dnf.log`, `dnf history` |

---

## 10.2 পাশাপাশি command টেবিল ⭐ (মুখস্থ করার মতো)

| কাজ | 🟠 apt | 🔴 dnf |
|---|---|---|
| Repo তালিকা refresh | `sudo apt update` | `sudo dnf makecache` (dnf নিজেই প্রয়োজনে করে) |
| সব update দেখো | `apt list --upgradable` | `dnf check-update` |
| সব upgrade | `sudo apt upgrade` | `sudo dnf upgrade` |
| বড় upgrade (package মুছতেও পারে) | `sudo apt full-upgrade` | `sudo dnf upgrade` / `distro-sync` |
| শুধু security update | `sudo unattended-upgrade` | `sudo dnf upgrade --security` |
| Install | `sudo apt install nginx` | `sudo dnf install nginx` |
| নির্দিষ্ট version | `sudo apt install nginx=1.24.0-2ubuntu7` | `sudo dnf install nginx-1.24.0` |
| Remove | `sudo apt remove nginx` | `sudo dnf remove nginx` |
| Config সহ remove | `sudo apt purge nginx` | (dnf remove; `.rpmsave` রেখে যেতে পারে) |
| অপ্রয়োজনীয় dependency মুছো | `sudo apt autoremove` | `sudo dnf autoremove` |
| খোঁজো | `apt search nginx` | `dnf search nginx` |
| তথ্য | `apt show nginx` | `dnf info nginx` |
| Installed তালিকা | `apt list --installed` | `dnf list installed` |
| এই **file** কোন package দেয়? (installed) | `dpkg -S /usr/sbin/nginx` | `rpm -qf /usr/sbin/nginx` |
| এই **command** কোন package দেবে? (না থাকা) | `apt-file search bin/dig` (আগে `apt-file update`) | `dnf provides */dig` ⭐ |
| Package-এর ভেতরের file | `dpkg -L nginx` | `rpm -ql nginx` |
| Local file install | `sudo apt install ./pkg.deb` | `sudo dnf install ./pkg.rpm` |
| Cache পরিষ্কার | `sudo apt clean` | `sudo dnf clean all` |
| ইতিহাস / undo | `/var/log/apt/history.log` | `dnf history`, `sudo dnf history undo 15` ⭐ |
| Package lock (upgrade আটকাও) | `sudo apt-mark hold nginx` | `sudo dnf versionlock add nginx` (plugin) |
| Group install | `tasksel` / metapackage | `sudo dnf group install "Development Tools"` |
| Reinstall | `sudo apt reinstall nginx` | `sudo dnf reinstall nginx` |
| ভাঙা install ঠিক করো | `sudo dpkg --configure -a && sudo apt -f install` | `sudo rpm --rebuilddb`, `dnf check` |

### Command ভেঙে দেখা

```
sudo  apt  install  -y  --no-install-recommends  nginx
  │    │      │      │            │                └─ package
  │    │      │      │            └─ "recommended" extra package গুলো আনবে না (ছোট install)
  │    │      │      └─ -y = সব প্রশ্নে yes (script-এ)
  │    │      └─ sub-command
  │    └─ package manager
  └─ root ক্ষমতা লাগে
```

💡 `apt` মানুষের জন্য (সুন্দর output)। Script-এ `apt-get` ব্যবহার করুন, এর output স্থিতিশীল।

---

## 10.3 Repository সামলানো

### 🟠 Debian/Ubuntu

Ubuntu 24.04+ ও Debian 13 নতুন **deb822** format ব্যবহার করে:

```
# /etc/apt/sources.list.d/ubuntu.sources
Types: deb
URIs: http://archive.ubuntu.com/ubuntu
Suites: noble noble-updates noble-security
Components: main restricted universe multiverse
Signed-By: /usr/share/keyrings/ubuntu-archive-keyring.gpg
```

| Component (Ubuntu) | মানে |
|---|---|
| main | Canonical-সমর্থিত free software |
| universe | community-maintained |
| restricted | proprietary driver |
| multiverse | license সীমাবদ্ধ |

**Third-party repo যোগ (আধুনিক, নিরাপদ পদ্ধতি — Docker উদাহরণ):**

```bash
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo tee /etc/apt/keyrings/docker.asc >/dev/null
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release; echo $VERSION_CODENAME) stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt update
```

⚠️ পুরনো `apt-key add` deprecated: key সব repo-র জন্য বিশ্বস্ত হয়ে যেত। এখন প্রতিটা repo-র জন্য আলাদা `signed-by`।

**PPA** (Ubuntu): `sudo add-apt-repository ppa:ondrej/php` — ব্যক্তিগত repo, বিশ্বাস করে তবেই।

### 🔴 RHEL পরিবার

```ini
# /etc/yum.repos.d/myrepo.repo
[myrepo]
name=My Company Repo
baseurl=https://repo.company.com/el9/$basearch/
enabled=1
gpgcheck=1
gpgkey=https://repo.company.com/RPM-GPG-KEY
```

```bash
dnf repolist                       # চালু repo
dnf repolist all                   # সব
sudo dnf config-manager --set-enabled crb      # CRB (CodeReady Builder) চালু
sudo dnf install epel-release      # ⭐ EPEL: Fedora-র বানানো অতিরিক্ত package (htop, ripgrep...) 
sudo dnf --enablerepo=epel install htop   # এক বারের জন্য repo চালু
```

| RHEL repo | মানে |
|---|---|
| BaseOS | মূল OS |
| AppStream | application, language, database (একাধিক version) |
| CRB | developer library (EPEL-এর অনেক package-এর জন্য লাগে) |
| EPEL | community extra |

**RHEL subscription:** আসল RHEL-এ `sudo subscription-manager register` না করলে repo পাবেন না। Rocky/Alma-তে লাগে না। (Developer-দের জন্য Red Hat-এর বিনামূল্যের Developer Subscription আছে।)

**Module stream (RHEL 8/9):** `dnf module list nodejs`, `sudo dnf module enable nodejs:20`। RHEL 10-এ এই ধারণা অনেকটাই সরানো হয়েছে, version আলাদা package নামে আসে।

---

## 10.4 Low-level: dpkg ও rpm

```bash
# Debian
dpkg -l | grep nginx          # installed? (ii = ঠিকঠাক installed)
dpkg -i package.deb           # dependency ছাড়া install (তারপর apt -f install)
dpkg -s nginx                 # status
dpkg-reconfigure tzdata       # package-এর config wizard আবার চালাও

# RHEL
rpm -qa | grep nginx          # -q query, -a all
rpm -qi nginx                 # info
rpm -qc nginx                 # শুধু config file
rpm -qd nginx                 # documentation file
rpm -q --changelog openssl | head   # কোন CVE fix হয়েছে
rpm -V nginx                  # ⭐ verify: installed file বদলানো হয়েছে কি? (security/troubleshoot)
rpm -ivh pkg.rpm              # i install, v verbose, h progress (#) 
```

`rpm -V` output: `S.5....T.  c /etc/nginx/nginx.conf` → **S** size, **5** checksum, **T** সময় বদলেছে, **c** = config file। Binary-তে এটা দেখলে সন্দেহজনক!

---

## 10.5 Universal package: Snap, Flatpak, AppImage

| | Snap | Flatpak |
|---|---|---|
| পেছনে | Canonical (Ubuntu) | community (Fedora/Red Hat সমর্থিত) |
| ব্যবহার | Server ও desktop | মূলত desktop app |
| Command | `snap install lxd`, `snap list`, `snap refresh` | `flatpak install flathub org.gimp.GIMP` |

💡 Server-এ সাধারণত distro-র নিজের package (apt/dnf) বা container ভালো। Ubuntu-তে কিছু tool (lxd, certbot-এর একটা সংস্করণ) snap হিসেবে আসে।

**Source থেকে build (শেষ উপায়):** `./configure && make && sudo make install` → `/usr/local`-এ যায়, package manager জানে না, update হয় না। এড়িয়ে চলুন।

---

## 10.6 স্বয়ংক্রিয় security update

### 🟠 Ubuntu/Debian

```bash
sudo apt install unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
# config: /etc/apt/apt.conf.d/50unattended-upgrades
# log:    /var/log/unattended-upgrades/
```

### 🔴 RHEL পরিবার

```bash
sudo dnf install dnf-automatic
sudo vim /etc/dnf/automatic.conf     # upgrade_type = security, apply_updates = yes
sudo systemctl enable --now dnf-automatic.timer
```

### Reboot লাগবে কি?

```bash
[ -f /var/run/reboot-required ] && cat /var/run/reboot-required   # 🟠 Ubuntu
sudo dnf needs-restarting -r                                       # 🔴 RHEL
sudo needrestart                                                   # 🟠 কোন service restart লাগবে
```

**Kernel live patching** (reboot ছাড়া): Ubuntu Pro-র Livepatch, RHEL-এ `kpatch`।

---

## 10.7 Troubleshooting

| সমস্যা | সমাধান |
|---|---|
| `Could not get lock /var/lib/dpkg/lock-frontend` | অন্য apt চলছে (প্রায়ই unattended-upgrades)। `ps aux \| grep -i apt` দেখে অপেক্ষা করুন। lock file জোর করে মুছবেন না |
| `dpkg was interrupted` | `sudo dpkg --configure -a` |
| `Unmet dependencies` | `sudo apt -f install` |
| GPG / NO_PUBKEY error | repo-র key আবার যোগ করুন (`signed-by`) |
| dnf: `Error: GPG check FAILED` | key import: `sudo rpm --import URL` |
| Metadata/mirror error | `sudo dnf clean all && sudo dnf makecache` / `sudo apt clean && sudo apt update` |
| Upgrade-এর পরে সমস্যা (RHEL) | `dnf history` → `sudo dnf history undo <ID>` |
| `/boot` ভরা (পুরনো kernel) | Ubuntu: `sudo apt autoremove --purge`; RHEL: `/etc/dnf/dnf.conf`-এ `installonly_limit=3` |

---

## ✅ Checkpoint

- [ ] apt ↔ dnf সমতুল্য command টেবিল
- [ ] "এই command কোন package থেকে আসে" খুঁজে বের করা (`dnf provides`, `apt-file`)
- [ ] Third-party repo নিরাপদে (`signed-by`, gpgcheck) যোগ করা
- [ ] EPEL চালু করা ও কেন CRB লাগে
- [ ] `rpm -V`, `dnf history undo`, `apt-mark hold`
- [ ] স্বয়ংক্রিয় security update চালু করা

## 🧪 Practice

1. দুই VM-এ `htop`, `tree`, `bind-utils`/`dnsutils` install করুন। (নাম আলাদা! `dig` কোন package থেকে আসে, দুই distro-তে খুঁজুন।)
2. Rocky/Alma-তে EPEL চালু করে `ripgrep` install করুন।
3. Rocky-তে একটা package install করে `dnf history undo` দিয়ে ফেরত নিন।
4. Ubuntu-তে nginx install করে `apt-mark hold nginx` দিন, `apt list --upgradable`-এ কী দেখায়?
5. `/etc/nginx/nginx.conf`-এ একটা লাইন বদলে `rpm -V nginx` (RHEL) চালান, output ব্যাখ্যা করুন।
6. দুই VM-এ স্বয়ংক্রিয় security update চালু করুন।

---

[⬅ পূর্ববর্তী: Permission ও ACL](09-permissions-acl.md) | [Course home](README.md) | [পরবর্তী: Process, systemd ও Scheduling ➡](11-processes-systemd-scheduling.md)
