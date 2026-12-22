# Module 02: Linux-এর মূল কথা

[⬅ পূর্ববর্তী: DevOps কী?](01-what-is-devops.md) | [Course home](README.md) | [পরবর্তী: Linux Administration ➡](03-linux-administration.md)

**Level:** Beginner · **সময়:** ২–৩ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 2.1 কেন Linux?

পৃথিবীর প্রায় সব server, প্রায় সব cloud VM, সব Docker container আর সব Kubernetes node **Linux**-এ চলে। DevOps engineer-এর কাছে Linux হলো রাঁধুনির কাছে চুলার মতো। এটা না জানলে কিছুই রান্না হবে না।

**উপমা:** Linux হলো একটা বাড়ি।
- **Kernel** = বাড়ির ভিত ও বিদ্যুতের লাইন (hardware-এর সাথে কথা বলে)
- **Shell** (bash) = বাড়ির দারোয়ান, আপনি যা বলেন সেটা kernel-কে বুঝিয়ে দেয়
- **Terminal** = জানালা, যেখান দিয়ে আপনি দারোয়ানের সাথে কথা বলেন
- **Distribution (distro)** = বাড়ির ডিজাইন: Ubuntu, Debian, RHEL, Rocky, Amazon Linux, Alpine

| Distro পরিবার | উদাহরণ | Package manager |
|---|---|---|
| Debian পরিবার | Ubuntu, Debian | `apt` |
| Red Hat পরিবার | RHEL, Rocky, AlmaLinux, Fedora, Amazon Linux | `dnf` (পুরনোতে `yum`) |
| ছোট container distro | Alpine | `apk` |

💡 এই course-এ উদাহরণ Ubuntu-তে। Red Hat পরিবারে পার্থক্য থাকলে আলাদা করে দেখানো হবে।

---

## 2.2 Terminal খোলা ও prompt পড়া

Terminal খুললে এমন কিছু দেখবেন:

```
rahim@devbox:~$
```

| অংশ | মানে |
|---|---|
| `rahim` | আপনি কোন user |
| `devbox` | কম্পিউটারের নাম (hostname) |
| `~` | আপনি এখন কোথায় আছেন (`~` = আপনার home folder, `/home/rahim`) |
| `$` | সাধারণ user। `#` দেখলে আপনি **root** (সর্বশক্তিমান admin)। সাবধান! |

### Command-এর গঠন

```
ls    -l     -a     /etc
│     │      │      │
│     └──────┴── option/flag (কীভাবে করবে)
│                   └── argument (কিসের উপর করবে)
└── command (কী করবে)
```

Option একসাথে লেখা যায়: `ls -l -a` = `ls -la`। লম্বা option দুটো hyphen দিয়ে: `ls --all`।

---

## 2.3 Linux-এর ফোল্ডার কাঠামো (Filesystem Hierarchy)

Windows-এ `C:\`, `D:\` থাকে। Linux-এ সবকিছু একটা মূল থেকে শুরু হয়: **`/` (root)**।

```
/
├── bin, usr/bin   ◀ command গুলোর program (ls, cp...)
├── etc            ◀ সব configuration file (Nginx, SSH, user list)
├── home           ◀ সাধারণ user-দের folder (/home/rahim)
├── root           ◀ root user-এর home
├── var            ◀ পরিবর্তনশীল data: log (/var/log), website (/var/www)
├── tmp            ◀ অস্থায়ী file (restart-এ মুছে যেতে পারে)
├── opt            ◀ বাইরের software
├── dev            ◀ hardware device (disk: /dev/sda)
├── proc, sys      ◀ kernel-এর জীবন্ত তথ্য (CPU, memory, process)
└── mnt, media     ◀ অন্য disk/USB যুক্ত করার জায়গা
```

💡 DevOps-এ সবচেয়ে বেশি যাবেন: `/etc` (config বদলাতে), `/var/log` (সমস্যা খুঁজতে), `/home` (নিজের কাজ)।

---

## 2.4 চলাফেরা: কোথায় আছি, কোথায় যাব

```bash
pwd                 # print working directory: এখন কোথায় আছি?
ls                  # এখানে কী কী আছে?
ls -l               # long format: permission, মালিক, size, তারিখসহ
ls -la              # লুকানো file-ও (যাদের নাম . দিয়ে শুরু, যেমন .bashrc)
ls -lh /var/log     # -h = human readable size (4.0K, 12M)
cd /etc             # change directory: /etc-এ যাও
cd ..               # এক ধাপ উপরে (parent folder)
cd ~   বা শুধু cd    # home-এ ফিরে যাও
cd -                # আগের folder-এ ফিরে যাও
```

**Absolute vs relative path:**
- `/home/rahim/projects` = absolute (সবসময় `/` থেকে শুরু, যেখান থেকেই চালান কাজ করবে)
- `projects/app` = relative (এখন যেখানে আছেন সেখান থেকে)
- `.` = এই folder, `..` = উপরের folder

### `ls -l` output বোঝা

```
-rw-r--r-- 1 rahim devs 2048 Dec 21 10:30 notes.txt
drwxr-xr-x 2 rahim devs 4096 Dec 21 10:31 scripts
```

| অংশ | মানে |
|---|---|
| প্রথম অক্ষর `-` বা `d` | `-` = file, `d` = directory, `l` = link |
| `rw-r--r--` | Permission (Module 03-এ বিস্তারিত) |
| `rahim devs` | মালিক (user) ও group |
| `2048` | Size (byte) |
| `Dec 21 10:30` | শেষ পরিবর্তনের সময় |

---

## 2.5 File ও folder তৈরি, copy, move, delete

```bash
mkdir projects                  # একটা folder বানাও
mkdir -p app/src/utils          # -p = parents: মাঝের folder না থাকলে সেগুলোও বানাও
touch app.log                   # খালি file বানাও (থাকলে শুধু সময় update)
cp notes.txt backup.txt         # copy
cp -r app app-backup            # -r = recursive: পুরো folder copy
mv backup.txt old/              # move (অন্য folder-এ সরাও)
mv old.txt new.txt              # rename (Linux-এ rename-ও mv দিয়েই)
rm file.txt                     # file delete
rm -r app-backup                # folder ও তার ভেতরের সব delete
rm -i *.log                     # -i = interactive: প্রতিটির আগে জিজ্ঞেস করবে
```

⚠️ **Linux-এ Recycle Bin নেই।** `rm` দিয়ে মুছলে চিরতরে গেল। আর `rm -rf /` জাতীয় command কখনো চালাবেন না (`-f` = force, জিজ্ঞেস না করেই সব মুছে দেয়)। Production server-এ `rm -rf` চালানোর আগে **দুবার** `pwd` দেখে নিন।

### উদাহরণ: একটা project কাঠামো বানানো

```bash
cd ~
mkdir -p myshop/{frontend,backend,infra/{terraform,ansible}}
ls -R myshop
```

`{a,b}` হলো **brace expansion**: shell নিজেই একে `myshop/frontend myshop/backend ...` বানিয়ে দেয়। `ls -R` = recursive তালিকা। এক লাইনে ৫টা folder তৈরি!

---

## 2.6 File-এর ভেতর দেখা

```bash
cat /etc/os-release        # পুরো file দেখাও (ছোট file-এর জন্য)
less /var/log/syslog       # বড় file পাতায় পাতায় (Space = পরের পাতা, / = খোঁজা, q = বের হও)
head -n 20 app.log         # প্রথম ২০ লাইন
tail -n 50 app.log         # শেষ ৫০ লাইন
tail -f /var/log/nginx/access.log   # -f = follow: নতুন লাইন আসার সাথে সাথে দেখাও (Ctrl+C দিয়ে থামান)
wc -l app.log              # word count, -l = কত লাইন
```

💡 **`tail -f` হলো DevOps engineer-এর সেরা বন্ধু।** একটা terminal-এ `tail -f` চালু রেখে অন্যটায় app restart করুন, সাথে সাথে error দেখতে পাবেন।

### File edit করা: `nano` ও `vim`

```bash
nano config.txt     # সহজ editor। Ctrl+O = save, Ctrl+X = বের হও
vim config.txt      # শক্তিশালী editor (server-এ প্রায় সবসময় থাকে)
```

**Vim-এ বাঁচার জন্য ন্যূনতম জ্ঞান:**

| চাপুন | কাজ |
|---|---|
| `i` | Insert mode: লেখা শুরু |
| `Esc` | Normal mode-এ ফেরা |
| `:w` | Save |
| `:q` | বের হওয়া |
| `:wq` | Save করে বের হওয়া |
| `:q!` | Save না করে জোর করে বের হওয়া |
| `/word` | "word" খোঁজা |
| `dd` | একটা লাইন মুছে ফেলা |

---

## 2.7 খোঁজাখুঁজি: `find` ও `grep`

### `find`: file খোঁজা (নাম, size, সময় দিয়ে)

```bash
find /var/log -name "*.log"                # /var/log-এ যত .log file
find . -type d -name "node_modules"        # -type d = শুধু folder
find / -size +100M 2>/dev/null             # 100 MB-এর বড় file (disk ভরে গেলে কাজে লাগে)
find /tmp -mtime +7 -delete                # ৭ দিনের পুরনো file মুছে ফেলো
```

`2>/dev/null` মানে "error message (permission denied ইত্যাদি) ফেলে দাও"। এটা 2.9-এ বুঝবেন।

### `grep`: file-এর ভেতরে লেখা খোঁজা

```bash
grep "ERROR" app.log                 # যে লাইনে ERROR আছে
grep -i "error" app.log              # -i = ছোট/বড় হাতের পার্থক্য উপেক্ষা
grep -n "timeout" app.log            # -n = লাইন নম্বরসহ
grep -r "password" /etc/myapp/       # -r = folder-এর সব file-এ খোঁজো
grep -v "DEBUG" app.log              # -v = উল্টো: DEBUG নেই এমন লাইন
grep -c "500" access.log             # -c = কতগুলো লাইনে মিলল (count)
grep -E "ERROR|FATAL" app.log        # -E = extended regex: ERROR অথবা FATAL
```

**বাস্তব উদাহরণ:** রাত ২টায় alert এসেছে, website ধীর। আপনি করবেন:

```bash
grep -c " 500 " /var/log/nginx/access.log      # কতগুলো 500 error?
grep " 500 " /var/log/nginx/access.log | tail -5  # শেষ ৫টা দেখি
```

---

## 2.8 Pipe `|`: command জোড়া লাগানো

Linux-এর সবচেয়ে সুন্দর ধারণা: **ছোট ছোট command, প্রতিটি একটা কাজ ভালো করে, আর pipe দিয়ে জোড়া লাগাও।** `|` বাম দিকের command-এর output ডান দিকের command-এর input বানায়। ঠিক কারখানার conveyor belt-এর মতো।

```bash
cat access.log | grep "404" | wc -l
```

ধাপে ধাপে: file পড়ো → শুধু 404 লাইন রাখো → গুনে বলো কতগুলো।

### উদাহরণ: সবচেয়ে বেশি request পাঠানো ৫টি IP (একটি বিখ্যাত one-liner)

```bash
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -5
```

| ধাপ | কাজ |
|---|---|
| `awk '{print $1}'` | প্রতিটি লাইনের প্রথম কলাম (IP) বের করো |
| `sort` | IP গুলো সাজাও (একই IP পাশাপাশি আসে) |
| `uniq -c` | পাশাপাশি একই লাইন গুনে একবার দেখাও (`-c` = count) |
| `sort -rn` | সংখ্যা অনুযায়ী (`-n`) উল্টো ক্রমে (`-r`) সাজাও |
| `head -5` | প্রথম ৫টা |

Output:
```
   8421 203.0.113.50     ◀ সন্দেহজনক! হয়তো bot বা attack
    310 198.51.100.7
    ...
```

### আরও কিছু দরকারি text tool

```bash
cut -d: -f1 /etc/passwd          # ':' দিয়ে ভাগ করে ১ম কলাম (সব username)
sort -u names.txt                # সাজাও ও duplicate বাদ দাও
sed 's/http:/https:/g' file.txt  # প্রতিটি http: কে https: দিয়ে বদলাও (শুধু দেখায়)
sed -i 's/8080/9090/' app.conf   # -i = file-এর ভেতরেই বদলে দাও
awk -F, '{sum+=$3} END {print sum}' sales.csv   # CSV-এর ৩য় কলামের যোগফল
```

---

## 2.9 Redirection: output কোথায় যাবে

প্রতিটি command-এর তিনটি "নল" থাকে:

| নাম | নম্বর | মানে |
|---|---|---|
| stdin | 0 | Input (keyboard) |
| stdout | 1 | সাধারণ output (screen) |
| stderr | 2 | Error output (screen) |

```bash
echo "hello" > file.txt          # > = file-এ লেখো (আগের সব মুছে!)
echo "world" >> file.txt         # >> = শেষে যোগ করো (append)
ls /nothere 2> errors.txt        # শুধু error file-এ
./deploy.sh > out.log 2>&1       # output ও error দুটোই একই file-এ
./backup.sh > /dev/null 2>&1     # সব চুপচাপ ফেলে দাও (/dev/null = ব্ল্যাক হোল)
command | tee output.txt         # screen-এও দেখাও, file-এও লেখো
```

⚠️ `>` ভুলে `>>`-এর জায়গায় দিলে পুরো file মুছে যাবে। গুরুত্বপূর্ণ config-এ সাবধান।

---

## 2.10 সাহায্য পাওয়া

```bash
man ls          # manual page (q দিয়ে বের হন)
ls --help       # সংক্ষিপ্ত সাহায্য
tldr tar        # উদাহরণসহ সহজ সাহায্য (install: sudo apt install tldr)
type cd         # এটা কি built-in, alias, নাকি program?
which python3   # program-টা কোথায় আছে
history         # আগের সব command
```

### Keyboard shortcut যেগুলো সময় বাঁচায়

| চাপুন | কাজ |
|---|---|
| `Tab` | নাম auto-complete (দুবার চাপলে সব বিকল্প) |
| `↑` / `↓` | আগের command |
| `Ctrl+R` | পুরনো command খোঁজা (টাইপ করতে থাকুন) |
| `Ctrl+C` | চলমান command থামানো |
| `Ctrl+L` | Screen পরিষ্কার |
| `Ctrl+A` / `Ctrl+E` | লাইনের শুরুতে / শেষে |
| `!!` | আগের command আবার (`sudo !!` = আগেরটা sudo দিয়ে) |

---

## 2.11 Archive ও compress: `tar`, `zip`

```bash
tar -czvf backup.tar.gz myshop/      # বানাও
tar -xzvf backup.tar.gz              # খোলো
tar -tzvf backup.tar.gz              # ভেতরে কী আছে শুধু দেখো
tar -xzvf backup.tar.gz -C /opt/     # -C = নির্দিষ্ট folder-এ খোলো
```

Flag মনে রাখার উপায়: **c**reate / e**x**tract / lis**t**, **z** = gzip, **v** = verbose (দেখাও), **f** = file-এর নাম।

```bash
zip -r site.zip website/      # zip বানাও
unzip site.zip                # খোলো
```

---

## 2.12 Internet থেকে কিছু আনা: `curl` ও `wget`

```bash
curl https://example.com                     # page-এর HTML দেখাও
curl -I https://example.com                  # -I = শুধু header (status code দেখতে)
curl -o app.tar.gz https://example.com/app.tar.gz   # -o = file-এ save
curl -s https://api.github.com/users/octocat | jq .name   # API থেকে JSON, jq দিয়ে একটা field
wget https://example.com/file.zip            # সরাসরি download
```

💡 `jq` হলো JSON-এর জন্য grep। DevOps-এ সব API JSON দেয়, তাই `sudo apt install jq` করে রাখুন।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] Linux filesystem-এর প্রধান folder গুলোর কাজ বলতে (`/etc`, `/var/log`, `/home`)
- [ ] `cd`, `ls`, `pwd` দিয়ে চলাফেরা করতে
- [ ] File/folder তৈরি, copy, move ও নিরাপদে delete করতে
- [ ] `less`, `tail -f`, `grep` দিয়ে log পড়তে ও খুঁজতে
- [ ] Pipe দিয়ে কয়েকটি command জুড়ে প্রশ্নের উত্তর বের করতে
- [ ] `>`, `>>`, `2>&1` এর পার্থক্য বলতে
- [ ] `tar` দিয়ে backup বানাতে ও খুলতে

## 🧪 Practice

1. Home-এ `mkdir -p lab/{logs,configs,scripts}` দিয়ে কাঠামো বানান।
2. এই নমুনা log বানান:
   ```bash
   cd ~/lab/logs
   for i in $(seq 1 200); do echo "192.168.1.$((RANDOM%10)) GET /page$((RANDOM%5)) $(( (RANDOM%3==0) ? 500 : 200 ))"; done > access.log
   ```
3. বের করুন: (ক) কতগুলো 500 error? (খ) সবচেয়ে বেশি request কোন IP থেকে? (গ) কোন page সবচেয়ে বেশি দেখা হয়েছে?
4. `sed` দিয়ে সব `GET`-কে `POST` বানিয়ে নতুন file `access-post.log`-এ save করুন (মূল file অক্ষত রেখে)।
5. পুরো `lab` folder-এর `tar.gz` backup বানান, অন্য folder-এ খুলে যাচাই করুন।
6. `vim` খুলে একটা file-এ তিন লাইন লিখে save করে বের হন (হ্যাঁ, এটা প্রথমবার সবাইকে আটকায়!)।

---

[⬅ পূর্ববর্তী: DevOps কী?](01-what-is-devops.md) | [Course home](README.md) | [পরবর্তী: Linux Administration ➡](03-linux-administration.md)
