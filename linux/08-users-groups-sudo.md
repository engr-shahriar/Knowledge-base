# Module 08: User, Group ও sudo

[⬅ পূর্ববর্তী: sed, awk](07-sed-awk-text-processing.md) | [Course home](README.md) | [পরবর্তী: Permission ও ACL ➡](09-permissions-acl.md)

**Level:** Beginner → Intermediate · **সময়:** ২–৩ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 8.1 User-এর ধরন

| ধরন | UID | উদাহরণ | কাজ |
|---|---|---|---|
| **root** | 0 | root | সর্বশক্তিমান admin |
| **System user** | 1–999 | `www-data`, `nginx`, `mysql`, `sshd` | service চালায়, login করে না |
| **Normal user** | 1000+ | rahim, sara | মানুষ |

> 🔴 **RHEL:** web server user `apache` (httpd) / `nginx`। 🟠 **Debian/Ubuntu:** `www-data`।

---

## 8.2 চারটা গুরুত্বপূর্ণ file

### `/etc/passwd` — user তালিকা (সবাই পড়তে পারে)

```
rahim:x:1001:1001:Rahim Uddin,,,:/home/rahim:/bin/bash
  │   │  │    │        │             │          └─ 7. login shell
  │   │  │    │        │             └─ 6. home directory
  │   │  │    │        └─ 5. GECOS (পুরো নাম, মন্তব্য)
  │   │  │    └─ 4. primary GID
  │   │  └─ 3. UID
  │   └─ 2. password (x = আসলটা /etc/shadow-এ)
  └─ 1. username
```

Shell `/usr/sbin/nologin` বা `/sbin/nologin` = এই user login করতে পারবে না (service account)।

### `/etc/shadow` — encrypted password (শুধু root পড়তে পারে)

```
rahim:$y$j9T$abc...:20078:0:90:7:14::
  │        │          │   │ │  │ └─ 7. মেয়াদ শেষের কত দিন পরে account বন্ধ
  │        │          │   │ │  └─ 6. মেয়াদ শেষের কত দিন আগে সতর্কতা
  │        │          │   │ └─ 5. সর্বোচ্চ কত দিন password বৈধ
  │        │          │   └─ 4. পরিবর্তনের মধ্যে ন্যূনতম দিন
  │        │          └─ 3. শেষ পরিবর্তন (১৯৭০ থেকে দিন)
  │        └─ 2. hash ($y$ = yescrypt, $6$ = SHA-512; ! বা * = locked)
  └─ 1. username
```

### `/etc/group` ও `/etc/gshadow`

```
developers:x:1050:rahim,sara
     │     │  │      └─ secondary member
     │     │  └─ GID
     │     └─ password (প্রায় অব্যবহৃত)
     └─ group নাম
```

```bash
id rahim          # uid, gid ও সব group
groups rahim      # শুধু group
getent passwd rahim   # LDAP/AD সহ সব উৎস থেকে খোঁজে (শুধু file নয়) ⭐
```

---

## 8.3 User তৈরি ও পরিবর্তন

### `useradd` (সব distro-তে একই, low-level)

```
sudo useradd  -m  -s /bin/bash  -c "Sara Khan"  -G developers,docker  -e 2027-06-30  sara
               │   │             │               │                     │              └─ username
               │   │             │               │                     └─ account মেয়াদ শেষ
               │   │             │               └─ secondary group
               │   │             └─ comment (পুরো নাম)
               │   └─ login shell
               └─ -m = home directory বানাও
sudo passwd sara      # password দাও
```

| Option | কাজ |
|---|---|
| `-m` / `-M` | home বানাও / বানিও না |
| `-d /path` | ভিন্ন home path |
| `-u 1500` | নির্দিষ্ট UID |
| `-g group` | primary group |
| `-G g1,g2` | secondary group |
| `-s shell` | shell |
| `-r` | system user |
| `-e YYYY-MM-DD` | মেয়াদ |

> 🟠 **Debian/Ubuntu**-তে `adduser sara` আছে: interactive, home/shell/password সব নিজেই জিজ্ঞেস করে। মানুষের জন্য সহজ।
> 🔴 **RHEL**-এ `adduser` আসলে `useradd`-এর link, এবং RHEL-এ `useradd` default-এ home বানায় (`/etc/login.defs`-এ `CREATE_HOME yes`)।

**Service account বানানো (best practice):**

```bash
sudo useradd -r -s /usr/sbin/nologin -d /opt/myapp -M myapp
```

### `usermod` — পরিবর্তন

```bash
sudo usermod -aG docker rahim     # ⭐ -a = append! -a ছাড়া -G দিলে অন্য সব group মুছে যাবে
sudo usermod -s /bin/zsh rahim    # shell বদলাও
sudo usermod -L rahim             # lock (password-এর আগে ! বসায়)
sudo usermod -U rahim             # unlock
sudo usermod -l newname oldname   # নাম বদলাও
sudo usermod -d /new/home -m rahim   # home সরাও (-m = ফাইলসহ)
```

⚠️ `usermod -G docker rahim` (−a ছাড়া) = rahim সব পুরনো group (sudo সহ!) হারাবে। এটা সবচেয়ে প্রচলিত ভুলগুলোর একটা।

💡 নতুন group-এর সদস্যপদ কাজ করতে **logout করে আবার login** করতে হয় (বা `newgrp docker`)।

### `userdel`

```bash
sudo userdel sara        # account মুছো, home রাখো
sudo userdel -r sara     # home ও mail spool সহ মুছো
```

💡 বাস্তবে কর্মী চলে গেলে আগে **lock** করুন (`usermod -L`, `chage -E 0`), ডেটা archive করুন, পরে মুছুন।

### Group

```bash
sudo groupadd developers
sudo groupadd -g 2000 ops         # নির্দিষ্ট GID
sudo gpasswd -a sara developers   # group-এ যোগ
sudo gpasswd -d sara developers   # group থেকে বাদ
sudo groupdel developers
```

---

## 8.4 Password নীতি: `chage`

```bash
sudo chage -l rahim               # বর্তমান নীতি দেখো
sudo chage -M 90 -m 1 -W 7 rahim  # সর্বোচ্চ ৯০ দিন, ন্যূনতম ১, ৭ দিন আগে সতর্কতা
sudo chage -d 0 rahim             # ⭐ পরের login-এ password বদলাতে বাধ্য করো
sudo chage -E 2027-01-31 rahim    # account মেয়াদ
```

নতুন user-দের default: `/etc/login.defs` (`PASS_MAX_DAYS`, `UID_MIN`)। Password জটিলতা: `/etc/security/pwquality.conf` (`minlen = 12`, `dcredit = -1`)।

---

## 8.5 `su` বনাম `sudo`

| | `su` | `sudo` |
|---|---|---|
| কার password? | **target** user-এর (root-এর) | **নিজের** |
| কতক্ষণ? | shell বন্ধ না করা পর্যন্ত | এক command (১৫ মিনিট cache) |
| Log | কম | প্রতিটা command log হয় ⭐ |
| নিয়ন্ত্রণ | সব বা কিছুই না | কে কী চালাতে পারবে, সূক্ষ্মভাবে |

```bash
su - sara           # sara হয়ে যাও (- = তার পুরো login environment)
sudo -i             # root shell (login)
sudo -u postgres psql   # অন্য user হিসেবে command
sudo -l             # আমি sudo দিয়ে কী কী চালাতে পারি?
sudo -k             # cache করা password ভুলে যাও
```

### Admin বানানো

```bash
sudo usermod -aG sudo rahim      # 🟠 Debian/Ubuntu
sudo usermod -aG wheel rahim     # 🔴 RHEL পরিবার
```

---

## 8.6 `/etc/sudoers` in depth

⚠️ **কখনো সরাসরি edit নয়।** সবসময় `visudo` (syntax ভুল হলে save করতে দেয় না, নইলে sudo পুরো ভেঙে যেতে পারে)।

```bash
sudo visudo                               # মূল file
sudo visudo -f /etc/sudoers.d/devteam     # ⭐ আলাদা drop-in file (পরিষ্কার, automation-বান্ধব)
```

### Rule-এর গঠন

```
rahim    ALL=(ALL:ALL)   ALL
  │       │    │   │      └─ কোন command
  │       │    │   └─ কোন group হিসেবে চালাতে পারবে
  │       │    └─ কোন user হিসেবে চালাতে পারবে
  │       └─ কোন host-এ (সাধারণত ALL)
  └─ কে (user; group হলে %groupname)
```

### উদাহরণ

```bash
# ১. Group-কে পূর্ণ admin
%sudo   ALL=(ALL:ALL) ALL          # Debian
%wheel  ALL=(ALL)     ALL          # RHEL

# ২. Password ছাড়া (automation/CI user)
deploy  ALL=(ALL) NOPASSWD: ALL

# ৩. শুধু নির্দিষ্ট command (least privilege) ⭐
%webops ALL=(root) NOPASSWD: /usr/bin/systemctl restart nginx, /usr/bin/systemctl reload nginx

# ৪. Alias দিয়ে সাজানো
Cmnd_Alias SVC = /usr/bin/systemctl status *, /usr/bin/journalctl *
%support ALL=(root) SVC
```

⚠️ সবসময় **পূর্ণ path** দিন (`/usr/bin/systemctl`), `which systemctl` দিয়ে দেখুন। আর `vim`, `less`, `find`-এর মতো command sudo-তে দেওয়া বিপজ্জনক, এগুলো থেকে shell খোলা যায় (`:!bash`)। Editing-এর জন্য `sudoedit` ব্যবহার করান।

### sudo log কোথায়?

```bash
sudo journalctl _COMM=sudo           # সব distro
sudo grep sudo /var/log/auth.log     # 🟠 Debian/Ubuntu
sudo grep sudo /var/log/secure       # 🔴 RHEL
```

> 🟠 **Ubuntu 25.10+/26.04:** default `sudo` হলো **sudo-rs** (Rust-এ লেখা, বেশি memory-safe)। দৈনন্দিন ব্যবহার একই, কিছু বিরল option নেই। পুরনো sudo দরকার হলে `sudo.ws` নামে পাওয়া যায়।

---

## 8.7 কে login আছে? কে কী করেছে?

| Command | কাজ |
|---|---|
| `who` / `w` | এখন কে login আছে (`w` কী করছে সেটাও) |
| `last` | login ইতিহাস (`/var/log/wtmp`) |
| `last reboot` | কবে reboot হয়েছে |
| `lastb` | ব্যর্থ login (root লাগে) |
| `lastlog` | প্রতিটা user শেষ কবে login করেছে (নতুন distro-তে `lastlog2`) |
| `loginctl` | systemd session তালিকা/বন্ধ |

```bash
sudo pkill -KILL -u sara     # sara-র সব process মেরে জোর করে logout
```

---

## 8.8 Enterprise: কেন্দ্রীয় user (এক নজরে)

শত শত server-এ আলাদা user বানানো অসম্ভব। বাস্তবে:

- **FreeIPA / Red Hat IdM** (RHEL পরিবারে জনপ্রিয়) বা **Active Directory**-এর সাথে join
- **SSSD** service user lookup করে; `realm join ad.company.com` দিয়ে AD-তে যোগ
- `getent passwd user@company.com` দিয়ে যাচাই

---

## ✅ Checkpoint

- [ ] `/etc/passwd` ও `/etc/shadow`-এর প্রতিটা field ব্যাখ্যা
- [ ] `useradd`, `usermod -aG`, `userdel -r`, `chage` সঠিক option-সহ
- [ ] `su -` ও `sudo -i`-এর পার্থক্য
- [ ] `visudo -f /etc/sudoers.d/...` দিয়ে least-privilege rule লেখা
- [ ] Debian (`sudo` group, `adduser`) বনাম RHEL (`wheel`)

## 🧪 Practice

1. `developers` group বানান। `alice` ও `bob` user বানান (home, bash, developers group-এ)।
2. `alice`-কে admin বানান (আপনার distro-র সঠিক group)। `bob`-কে শুধু `systemctl restart nginx` চালানোর অনুমতি দিন। `sudo -l -U bob` দিয়ে যাচাই।
3. `bob`-এর password ৬০ দিনে মেয়াদোত্তীর্ণ ও পরের login-এ বদলাতে বাধ্য করুন।
4. `/opt/myapp`-এর জন্য nologin service account বানান।
5. `alice` lock করে login চেষ্টা করুন, তারপর unlock।
6. `awk` দিয়ে `/etc/passwd` থেকে UID 0 আছে এমন সব account বের করুন (root ছাড়া আর থাকলে সেটা security alarm!)।

---

[⬅ পূর্ববর্তী: sed, awk](07-sed-awk-text-processing.md) | [Course home](README.md) | [পরবর্তী: Permission ও ACL ➡](09-permissions-acl.md)
