# Module 09: Permission, Ownership, Special Bit ও ACL

[⬅ পূর্ববর্তী: User, Group ও sudo](08-users-groups-sudo.md) | [Course home](README.md) | [পরবর্তী: Package Management ➡](10-package-management.md)

**Level:** Beginner → Intermediate · **সময়:** ২–৩ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 9.1 Permission পড়া

```
-rwxr-x---  1 rahim developers  2048 Dec 21 10:00 deploy.sh
│└┬┘└┬┘└┬┘     │       │
│ │  │  │      │       └─ group owner
│ │  │  │      └─ user owner
│ │  │  └─ others (বাকি সবাই): --- = কিছুই না
│ │  └─ group: r-x = পড়া ও চালানো
│ └─ user (owner): rwx = পড়া, লেখা, চালানো
└─ type: - file, d directory, l link, b block device, c char device, s socket, p pipe
```

### r, w, x-এর মানে: file আর directory-তে আলাদা! ⭐

| Permission | File-এ | Directory-তে |
|---|---|---|
| `r` (read) | ভেতরের লেখা পড়া | ভেতরের নামের তালিকা দেখা (`ls`) |
| `w` (write) | লেখা বদলানো | ভেতরে file **তৈরি, মুছা, rename** |
| `x` (execute) | program/script হিসেবে চালানো | ভেতরে **ঢোকা** (`cd`) ও file access |

💡 **গুরুত্বপূর্ণ:** কোনো file মুছতে file-এর নয়, **folder-এর** `w` লাগে। আর folder-এ `x` না থাকলে ভেতরের file-এ `r` থাকলেও পড়া যায় না।

---

## 9.2 সংখ্যায় Permission (Octal)

| Permission | মান |
|---|---|
| r | 4 |
| w | 2 |
| x | 1 |
| — | 0 |

যোগ করুন: `rwx` = 4+2+1 = **7**, `r-x` = **5**, `rw-` = **6**, `r--` = **4**।

| Octal | মানে | কোথায় ব্যবহার |
|---|---|---|
| `755` | rwxr-xr-x | script, program, সাধারণ folder |
| `644` | rw-r--r-- | সাধারণ file, config, web page |
| `700` | rwx------ | ব্যক্তিগত folder (`~/.ssh`) |
| `600` | rw------- | গোপন file (`~/.ssh/id_ed25519`, password file) |
| `640` | rw-r----- | config যা group পড়বে কিন্তু সবাই না |
| `775` | rwxrwxr-x | team-এর shared folder |
| `777` | সবার সব | ❌ প্রায় কখনো না! security ঝুঁকি |

---

## 9.3 `chmod`: Permission বদলানো

### Octal পদ্ধতি

```bash
chmod 755 deploy.sh
chmod 600 ~/.ssh/id_ed25519
chmod -R 750 /srv/app      # -R = recursive (সাবধানে!)
```

### Symbolic পদ্ধতি

```
chmod  u+x,g-w,o=  file
        │ │  │    └─ others: = খালি মানে সব বাদ
        │ │  └─ group থেকে w সরাও
        │ └─ যোগ করো
        └─ u = user (owner), g = group, o = others, a = all
```

| উদাহরণ | কাজ |
|---|---|
| `chmod +x script.sh` | সবাইকে execute দাও |
| `chmod u+x script.sh` | শুধু owner |
| `chmod go-rwx secret.txt` | group ও others থেকে সব সরাও |
| `chmod a=r file` | সবার জন্য শুধু read |
| `chmod -R g+rwX /shared` | বড় `X` = শুধু folder-এ (বা আগে থেকে executable হলে) x দাও ⭐ |

💡 বড় `X` খুব কাজের: `chmod -R 755` দিলে সব file-ও executable হয়ে যায় (ভুল)। `chmod -R u=rwX,go=rX` দিলে folder 755, file 644।

---

## 9.4 `chown` ও `chgrp`: মালিকানা

```bash
sudo chown sara file.txt                # owner বদলাও
sudo chown sara:developers file.txt     # owner ও group একসাথে
sudo chown :developers file.txt         # শুধু group (= chgrp developers file.txt)
sudo chown -R www-data:www-data /var/www/myapp    # 🟠 Debian
sudo chown -R nginx:nginx /usr/share/nginx/html   # 🔴 RHEL (nginx)
sudo chown --reference=a.txt b.txt      # a-র মতো মালিকানা b-তে
```

শুধু root owner বদলাতে পারে।

---

## 9.5 `umask`: নতুন file-এর default permission

নতুন file শুরুতে `666`, folder `777` পায়, তারপর **umask** বাদ যায়।

| umask | নতুন file | নতুন folder | কোথায় |
|---|---|---|---|
| `0022` | 644 | 755 | বেশিরভাগ distro-র default |
| `0002` | 664 | 775 | user-private-group distro-তে সাধারণ user |
| `0027` | 640 | 750 | hardened server |
| `0077` | 600 | 700 | খুব গোপন |

```bash
umask          # বর্তমান মান
umask 027      # এই shell-এর জন্য বদলাও
```

স্থায়ী: `~/.bashrc` (একজনের জন্য), `/etc/login.defs` বা `/etc/profile` (সবার জন্য)। systemd service-এর জন্য unit file-এ `UMask=0027`।

---

## 9.6 Special permission: SUID, SGID, Sticky bit

| Bit | Octal | File-এ | Directory-তে | `ls`-এ দেখায় |
|---|---|---|---|---|
| **SUID** | 4000 | চালালে **owner**-এর ক্ষমতায় চলে | (প্রভাব নেই) | `rws` (user x-এর জায়গায় s) |
| **SGID** | 2000 | group owner-এর ক্ষমতায় চলে | ভেতরের নতুন file folder-এর **group পায়** ⭐ | `rws` group-এ |
| **Sticky** | 1000 | — | শুধু **নিজের** file মুছতে পারবে | `rwt` others-এ |

### উদাহরণ

```bash
ls -l /usr/bin/passwd
# -rwsr-xr-x root root  → SUID: সাধারণ user passwd চালালে root হিসেবে /etc/shadow-এ লেখে

ls -ld /tmp
# drwxrwxrwt  → sticky: সবাই লিখতে পারে, কিন্তু অন্যের file মুছতে পারে না
```

### Team-এর shared folder (বাস্তব রেসিপি) ⭐

```bash
sudo mkdir /srv/projects
sudo chgrp developers /srv/projects
sudo chmod 2770 /srv/projects
#          │└┬┘
#          │ └─ owner ও group rwx, others কিছু না
#          └─ 2 = SGID: ভেতরে যে-ই file বানাক, group হবে developers
```

এবং sticky যোগ করতে চাইলে (কেউ অন্যের file মুছতে পারবে না): `chmod 3770`।

⚠️ **Security:** অপ্রয়োজনীয় SUID file আক্রমণকারীর privilege escalation-এর পথ। নিয়মিত audit: `find / -perm -4000 -type f 2>/dev/null`।

---

## 9.7 ACL (Access Control List): সূক্ষ্ম নিয়ন্ত্রণ

সাধারণ permission-এ শুধু একজন owner, একটা group। যদি বলেন "sara পড়তে পারবে, rahim লিখতে পারবে, qa group শুধু পড়বে" — তখন **ACL**।

```bash
# দেখো
getfacl /srv/reports

# sara-কে read+execute দাও
setfacl -m u:sara:rx /srv/reports
#        │  │  │   └─ permission
#        │  │  └─ কে
#        │  └─ u = user, g = group, o = other, m = mask
#        └─ -m = modify (যোগ/বদল)

# qa group-কে read
setfacl -m g:qa:r /srv/reports/summary.txt

# Default ACL: ভবিষ্যতে ভেতরে নতুন file-ও এই নিয়ম পাবে ⭐
setfacl -d -m g:developers:rwx /srv/projects

# Recursive
setfacl -R -m u:sara:rX /srv/reports

# সরাও
setfacl -x u:sara /srv/reports     # একটা entry সরাও
setfacl -b /srv/reports            # সব ACL মুছো
```

ACL থাকলে `ls -l`-এ permission-এর শেষে **`+`** দেখায়: `drwxrwx---+`।

**Mask:** ACL-এর সর্বোচ্চ সীমা। `getfacl`-এ `#effective:r--` দেখলে বুঝবেন mask কিছু permission আটকে দিচ্ছে।

> ext4 ও XFS দুটোতেই ACL default চালু। `acl` package না থাকলে: `apt install acl` / `dnf install acl`।

---

## 9.8 File attribute: `chattr` (root-কেও আটকায়)

```bash
sudo chattr +i /etc/resolv.conf   # immutable: কেউ (root-ও) বদলাতে/মুছতে পারবে না
lsattr /etc/resolv.conf           # ----i---------
sudo chattr -i /etc/resolv.conf   # সরাও
sudo chattr +a /var/log/audit.log # append-only: শুধু শেষে যোগ করা যাবে
```

💡 "root হয়েও file মুছতে পারছি না, Operation not permitted!" — প্রথমে `lsattr` দেখুন। (আরেকটা কারণ হতে পারে SELinux, Module 20।)

---

## 9.9 Troubleshooting: "Permission denied" চেকলিস্ট

1. `ls -l file` — file-এর permission ও owner
2. `namei -l /full/path/to/file` — ⭐ পথের **প্রতিটা** folder-এর permission একসাথে দেখায় (কোন ধাপে `x` নেই?)
3. `id` — আমি কোন group-এ আছি? (নতুন group-এর পরে logout/login করেছেন?)
4. `getfacl file` — ACL আছে কি?
5. `lsattr file` — immutable?
6. `mount | grep noexec` — filesystem `noexec` দিয়ে mount করা? (script চলছে না)
7. SELinux/AppArmor: `ls -Z`, `ausearch -m avc` (Module 20)

---

## ✅ Checkpoint

- [ ] file ও directory-তে r/w/x-এর আলাদা মানে
- [ ] Octal ↔ symbolic রূপান্তর মুখে মুখে (750, 640, 2770)
- [ ] `chmod`, `chown`, বড় `X`, `umask`
- [ ] SUID, SGID (folder-এ), sticky-র বাস্তব ব্যবহার
- [ ] `setfacl`/`getfacl` ও default ACL
- [ ] `namei -l` দিয়ে "Permission denied" খুঁজে বের করা

## 🧪 Practice

1. `/srv/projects` shared folder বানান যেখানে `developers` group-এর সবাই লিখতে পারে, নতুন file-এর group সবসময় `developers`, আর কেউ অন্যের file মুছতে পারবে না। alice ও bob দিয়ে পরীক্ষা করুন।
2. `/srv/reports`-এ `qa` group-কে শুধু পড়ার ACL দিন, default ACL সহ। নতুন file বানিয়ে `getfacl` দিয়ে যাচাই।
3. একটা file `chattr +i` করে root হিসেবে মুছার চেষ্টা করুন।
4. `/home/alice/private/doc.txt`-এ bob কেন ঢুকতে পারছে না, `namei -l` দিয়ে দেখান।
5. umask 027 সেট করে file ও folder বানিয়ে permission যাচাই।

---

[⬅ পূর্ববর্তী: User, Group ও sudo](08-users-groups-sudo.md) | [Course home](README.md) | [পরবর্তী: Package Management ➡](10-package-management.md)
