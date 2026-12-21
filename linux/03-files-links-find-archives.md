# Module 03: File, Directory, Link, find ও Archive

[⬅ পূর্ববর্তী: Shell ও Filesystem](02-shell-and-filesystem.md) | [Course home](README.md) | [পরবর্তী: Text দেখা, Pipe ও nano ➡](04-text-viewing-pipes-nano.md)

**Level:** Beginner · **সময়:** ৩ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 3.1 তৈরি, copy, move, delete

| Command | কাজ | উদাহরণ |
|---|---|---|
| `touch` | খালি file বানাও / সময় update করো | `touch notes.txt` |
| `mkdir` | folder বানাও | `mkdir -p /srv/app/logs` |
| `cp` | copy | `cp nginx.conf nginx.conf.bak` |
| `mv` | move বা rename | `mv old.txt new.txt` |
| `rm` | file মুছো | `rm file.txt` |
| `rmdir` | খালি folder মুছো | `rmdir emptydir` |

### Option গুলো ভেঙে দেখা

```
mkdir -p /srv/app/logs
      └─ -p = --parents: মাঝের folder না থাকলে সেটাও বানাও, আর আগে থাকলে error দিও না
```

```
cp  -a  /etc/nginx  /backup/nginx-2026-12-21
    └─ -a = --archive: permission, owner, সময়, symlink সব অক্ষত রেখে recursive copy
```

| `cp` option | কাজ |
|---|---|
| `-r` | folder সহ (recursive) |
| `-a` | archive mode (backup-এর জন্য সেরা) |
| `-i` | overwrite-এর আগে জিজ্ঞেস করো |
| `-v` | কী করছে দেখাও (verbose) |
| `-u` | শুধু নতুন/পরিবর্তিত হলে copy |

| `rm` option | কাজ |
|---|---|
| `-r` | folder ও তার ভেতরের সব |
| `-f` | জিজ্ঞেস করো না, error চেপে যাও |
| `-i` | প্রতিটা file-এ জিজ্ঞেস করো |
| `-I` | ৩টার বেশি হলে একবার জিজ্ঞেস করো |

⚠️ **Linux-এ Recycle Bin নেই।** `rm -rf` দিয়ে মুছলে ফেরত আনা প্রায় অসম্ভব। `rm -rf / path` (মাঝে space!) এর মতো এক অক্ষরের ভুলে পুরো server মুছে যেতে পারে। Variable দিয়ে মুছলে সবসময় নিরাপত্তা দিন: `rm -rf "${DIR:?}/"*` (DIR খালি হলে command চলবেই না)।

---

## 3.2 Inode, Hard link ও Symbolic link

**Inode** হলো file-এর "পরিচয়পত্র": এতে owner, permission, size, disk-এ ডেটা কোথায় সব থাকে, শুধু নামটা থাকে না। নাম থাকে directory-তে, যা নামকে inode নম্বরের সাথে জুড়ে দেয়।

**উপমা:** Inode = একটা বাড়ি। নাম = বাড়ির ঠিকানা লেখা কাগজ।
- **Hard link** = একই বাড়ির আরেকটা ঠিকানার কাগজ। একটা কাগজ ছিঁড়লেও বাড়ি থাকে।
- **Symbolic (soft) link** = একটা নোট, যাতে লেখা "আসল ঠিকানা অমুক কাগজে আছে"। আসল কাগজ হারালে নোট অকেজো (broken link)।

```bash
echo "data" > original.txt
ln original.txt hard.txt          # hard link
ln -s original.txt soft.txt       # symbolic link (-s = symbolic)
ls -li                            # -i = inode দেখাও
```

```
1311 -rw-r--r-- 2 rahim rahim 5 hard.txt
1311 -rw-r--r-- 2 rahim rahim 5 original.txt     ← একই inode 1311, link count 2
1315 lrwxrwxrwx 1 rahim rahim 12 soft.txt -> original.txt
```

| বিষয় | Hard link | Symlink |
|---|---|---|
| Inode | একই | আলাদা |
| অন্য filesystem/partition-এ | ❌ | ✅ |
| Directory-র জন্য | ❌ | ✅ |
| আসল মুছলে | ডেটা থাকে | link ভেঙে যায় |
| বাস্তব ব্যবহার | backup tool (rsnapshot) | `/etc/nginx/sites-enabled/` → `sites-available/`, version switch |

**বাস্তব উদাহরণ (Debian-এর nginx/apache):**

```bash
sudo ln -s /etc/nginx/sites-available/myapp /etc/nginx/sites-enabled/myapp
```

---

## 3.3 `find`: Admin-এর গোয়েন্দা

গঠন:

```
find  /var/log  -name "*.log"  -size +100M  -mtime +7  -exec ls -lh {} \;
 │      │          │             │            │          │
 │      │          │             │            │          └─ প্রতিটা ফলাফলে command চালাও
 │      │          │             │            └─ ৭ দিনের বেশি পুরনো (modification time)
 │      │          │             └─ ১০০MB-এর বড়
 │      │          └─ নাম pattern (quote দিতে ভুলবেন না)
 │      └─ কোথা থেকে খোঁজা শুরু
 └─ command
```

| Test | মানে | উদাহরণ |
|---|---|---|
| `-name` / `-iname` | নাম (case-sensitive / না) | `-iname "*.JPG"` |
| `-type f/d/l` | file / directory / symlink | `-type d` |
| `-size +N/-N` | বড় / ছোট (`k`, `M`, `G`) | `-size +1G` |
| `-mtime -N/+N` | N দিনের মধ্যে / আগে পরিবর্তিত | `-mtime -1` (শেষ ২৪ ঘণ্টা) |
| `-mmin -N` | N মিনিটের মধ্যে | `-mmin -30` |
| `-user` / `-group` | owner | `-user www-data` |
| `-perm` | permission | `-perm -4000` (SUID file, security audit) |
| `-empty` | খালি | `-type f -empty` |
| `-maxdepth N` | কত গভীরে যাবে | `-maxdepth 1` |
| `-not` / `!` | উল্টো | `-not -name "*.gz"` |
| `-o` | অথবা | `\( -name "*.log" -o -name "*.txt" \)` |

| Action | কাজ |
|---|---|
| `-print` | দেখাও (default) |
| `-delete` | মুছো (সাবধান! আগে -delete ছাড়া চালিয়ে দেখুন) |
| `-exec cmd {} \;` | প্রতিটার জন্য আলাদা করে চালাও (`{}` = file-এর নাম) |
| `-exec cmd {} +` | অনেকগুলো একসাথে দিয়ে একবার চালাও (দ্রুত) |

### বাস্তব উদাহরণ

```bash
# ১. Disk ভরে গেছে: ৫০০MB-এর বড় file খোঁজো
sudo find / -xdev -type f -size +500M -exec ls -lh {} + 2>/dev/null
#            └─ -xdev = অন্য mounted filesystem-এ ঢুকো না

# ২. ৩০ দিনের পুরনো compressed log মুছো
sudo find /var/log -name "*.gz" -mtime +30 -delete

# ৩. শেষ ১০ মিনিটে /etc-তে কী পরিবর্তন হলো?
sudo find /etc -mmin -10 -type f

# ৪. Security audit: সব SUID file
sudo find / -perm -4000 -type f 2>/dev/null

# ৫. Web folder-এর সব folder 755, file 644
find /var/www/html -type d -exec chmod 755 {} +
find /var/www/html -type f -exec chmod 644 {} +

# ৬. কোনো owner নেই এমন file (user মুছে ফেলার পরে)
sudo find / -nouser -o -nogroup 2>/dev/null
```

### `locate`: দ্রুত, কিন্তু database থেকে

```bash
sudo apt install plocate    # Debian/Ubuntu
sudo dnf install plocate    # RHEL 9+ (পুরনোতে mlocate)
sudo updatedb               # database update
locate sshd_config
```

`find` লাইভ disk খোঁজে (ধীর কিন্তু সঠিক), `locate` database খোঁজে (খুব দ্রুত কিন্তু নতুন file দেখাবে না)। আধুনিক বিকল্প `fd` (Module 24)।

### অন্যান্য দরকারি command

```bash
file mystery.bin        # file-টা আসলে কী ধরনের (extension নয়, ভেতর দেখে)
stat /etc/passwd        # inode-এর সব তথ্য, তিন রকম সময় (atime, mtime, ctime)
du -sh /var/log         # folder কত জায়গা নিচ্ছে (-s summary, -h human)
du -h --max-depth=1 /var | sort -h   # কোন sub-folder সবচেয়ে বড়
```

---

## 3.4 Archive ও compression: `tar`, `gzip`, `zip`

**Archive** = অনেক file এক file-এ বাঁধা (যেমন বস্তা)। **Compression** = আকার ছোট করা (বস্তায় চাপ দেওয়া)। `tar` বাঁধে, gzip/bzip2/xz/zstd চাপে।

```
tar  -c  -z  -v  -f  backup.tar.gz  /etc
      │   │   │   │       │           └─ কী archive করবে
      │   │   │   │       └─ archive file-এর নাম
      │   │   │   └─ -f = file (এর ঠিক পরে নাম দিতে হয়)
      │   │   └─ -v = verbose
      │   └─ -z = gzip দিয়ে compress
      └─ -c = create (নতুন বানাও)
```

| কাজ | Command |
|---|---|
| বানাও (gzip) | `tar -czvf backup.tar.gz /etc` |
| ভেতরে কী আছে দেখো | `tar -tzvf backup.tar.gz` |
| খোলো (extract) | `tar -xzvf backup.tar.gz` |
| নির্দিষ্ট folder-এ খোলো | `tar -xzvf backup.tar.gz -C /tmp/restore` |
| একটা file শুধু খোলো | `tar -xzvf backup.tar.gz etc/hosts` |
| কিছু বাদ দিয়ে | `tar -czvf site.tgz --exclude='*.log' /var/www` |

**মনে রাখার কৌশল:** **c**reate, e**x**tract, lis**t**; **z** = gzip, **j** = bzip2, **J** = xz, `--zstd` = zstd।

| Compression | Extension | গতি | ছোট করা |
|---|---|---|---|
| gzip | `.gz` | দ্রুত | ভালো |
| bzip2 | `.bz2` | ধীর | আরও ভালো |
| xz | `.xz` | খুব ধীর | সবচেয়ে ভালো |
| zstd | `.zst` | খুব দ্রুত | খুব ভালো (আধুনিক পছন্দ) |

```bash
gzip big.log            # big.log.gz বানায়, মূলটা মুছে দেয়
gunzip big.log.gz       # উল্টো
zcat big.log.gz | grep ERROR    # না খুলেই পড়ো
zip -r site.zip /var/www/html   # Windows user-দের জন্য
unzip site.zip -d /tmp/site
```

**Backup-এর ভালো অভ্যাস:** নামের সাথে তারিখ দিন:

```bash
sudo tar -czf /backup/etc-$(hostname)-$(date +%F).tar.gz /etc
```

---

## ✅ Checkpoint

- [ ] `cp -a`, `rm -rf`, `mkdir -p`-এর option ব্যাখ্যা করতে
- [ ] Hard link ও symlink-এর পার্থক্য উদাহরণসহ বলতে
- [ ] `find` দিয়ে নাম, size, সময়, permission অনুযায়ী খুঁজতে ও `-exec` চালাতে
- [ ] `du` দিয়ে বড় folder খুঁজতে
- [ ] `tar` দিয়ে backup বানাতে, দেখতে ও restore করতে

## 🧪 Practice

1. `/tmp/lab`-এ `fallocate -l 200M big1.img` ও `fallocate -l 5M small.img` বানান। `find` দিয়ে ১০০MB-এর বড় file বের করুন।
2. একটা file-এর hard link ও symlink বানান, মূল file মুছে দেখুন দুটোর কী হলো।
3. `/etc`-এর tar.gz backup বানিয়ে `/tmp/restore`-এ শুধু `etc/hostname` extract করুন।
4. `du -h --max-depth=1 / 2>/dev/null | sort -h | tail` দিয়ে সবচেয়ে বড় top-level folder খুঁজুন।
5. Security audit: আপনার VM-এর সব SUID file-এর তালিকা একটা file-এ save করুন।

---

[⬅ পূর্ববর্তী: Shell ও Filesystem](02-shell-and-filesystem.md) | [Course home](README.md) | [পরবর্তী: Text দেখা, Pipe ও nano ➡](04-text-viewing-pipes-nano.md)
