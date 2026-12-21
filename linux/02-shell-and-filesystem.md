# Module 02: Shell, Command-এর গঠন ও Filesystem

[⬅ পূর্ববর্তী: Linux পরিচিতি](01-introduction-and-lab-setup.md) | [Course home](README.md) | [পরবর্তী: File, Link, find ও Archive ➡](03-files-links-find-archives.md)

**Level:** Beginner · **সময়:** ২–৩ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 2.1 Prompt পড়া

```
rahim@web01:/var/log$
```

| অংশ | মানে |
|---|---|
| `rahim` | বর্তমান user |
| `web01` | hostname |
| `/var/log` | বর্তমান folder (working directory) |
| `$` | সাধারণ user। `#` হলে আপনি **root**, সাবধান! |

---

## 2.2 Command-এর গঠন (Anatomy) — সবচেয়ে জরুরি পাঠ

Linux-এর প্রতিটা command একই ব্যাকরণ মানে:

```
command   [options]          [arguments]
  ls      -l -h --sort=size  /var/log
  │        │  │     │          │
  │        │  │     │          └─ argument: কিসের উপর কাজ করবে
  │        │  │     └─ long option, মান সহ (= দিয়ে)
  │        │  └─ short option: -h = human-readable (KB, MB)
  │        └─ short option: -l = long listing (বিস্তারিত)
  └─ command: কী কাজ করবে
```

**নিয়মগুলো:**

| নিয়ম | উদাহরণ |
|---|---|
| Short option এক hyphen, এক অক্ষর | `-l`, `-a` |
| Short option জোড়া লাগানো যায় | `ls -l -a -h` = `ls -lah` |
| Long option দুই hyphen, পুরো শব্দ | `--all`, `--human-readable` |
| কিছু option মান নেয় | `-n 20`, `--lines=20` |
| `--` এর পরে সব argument, option নয় | `rm -- -weirdfile` |
| Linux **case-sensitive** | `File.txt` আর `file.txt` আলাদা file; `-r` আর `-R` আলাদা option হতে পারে |

### উদাহরণ: `ls -lah /etc` এর output ভেঙে দেখা

```
-rw-r--r--  1 root root  2.9K Jan 10 10:20 passwd
│└──┬───┘   │ │    │      │      │           └─ নাম
│   │       │ │    │      │      └─ শেষ পরিবর্তনের সময়
│   │       │ │    │      └─ size (-h এর কারণে 2.9K)
│   │       │ │    └─ group owner
│   │       │ └─ user owner
│   │       └─ hard link সংখ্যা
│   └─ permission (Module 09-এ বিস্তারিত)
└─ type: - = file, d = directory, l = symlink
```

---

## 2.3 সাহায্য কোথায় পাবেন? (Expert-রাও সবসময় দেখে)

| উপায় | উদাহরণ | কখন |
|---|---|---|
| `--help` | `ls --help` | দ্রুত option তালিকা |
| `man` | `man ls` | পুরো manual |
| `man -k` / `apropos` | `man -k partition` | command-এর নাম মনে নেই, কাজ জানি |
| `tldr` | `tldr tar` | উদাহরণ-ভিত্তিক সারসংক্ষেপ (install: `apt/dnf install tldr`) |
| `info` | `info coreutils` | GNU-র বিস্তারিত ডক |
| `type` / `which` | `type cd`, `which python3` | command কোথায়/কী ধরনের |

### `man` page-এর ভেতরে চলাফেরা

| Key | কাজ |
|---|---|
| `Space` / `b` | এক পাতা নিচে / উপরে |
| `/word` | "word" খোঁজো, `n` = পরেরটা, `N` = আগেরটা |
| `g` / `G` | শুরুতে / শেষে |
| `q` | বের হও |

**Man section নম্বর:** `man 5 passwd` (file format) বনাম `man 1 passwd` (command)। প্রধান section: 1 = user command, 5 = config file format, 8 = admin command।

---

## 2.4 Filesystem Hierarchy Standard (FHS)

Windows-এ `C:\`, `D:\`। Linux-এ সবকিছু এক মূল **`/`** থেকে শুরু, আর অন্য disk গুলো কোনো folder-এ "mount" হয়ে যুক্ত হয়।

```
/
├── bin, sbin   → command (এখন /usr/bin, /usr/sbin-এর link)
├── boot        → kernel, initramfs, GRUB
├── dev         → device file (/dev/sda, /dev/null)
├── etc         → ⭐ সব configuration file
├── home        → সাধারণ user-দের home (/home/rahim)
├── root        → root user-এর home
├── lib, lib64  → shared library
├── media, mnt  → USB / অস্থায়ী mount
├── opt         → third-party software
├── proc        → kernel/process-এর লাইভ তথ্য (virtual)
├── sys         → hardware/driver তথ্য (virtual)
├── run         → runtime ডেটা (PID file, socket)
├── srv         → service ডেটা (web, ftp)
├── tmp         → অস্থায়ী file (reboot-এ মুছে যেতে পারে)
├── usr         → installed program ও library
└── var         → ⭐ পরিবর্তনশীল ডেটা: log, cache, database, mail
    ├── log     → ⭐ log file
    ├── lib     → application state (database ইত্যাদি)
    └── spool   → print/mail/cron queue
```

**Admin-এর তিনটা সোনার folder:** `/etc` (config), `/var/log` (log), `/home` (user ডেটা)।

### "Everything is a file"

Linux-এ disk (`/dev/sda`), terminal (`/dev/tty1`), এমনকি process তথ্যও (`/proc/1234/`) file হিসেবে দেখা যায়:

```bash
cat /proc/cpuinfo | grep "model name" | head -1   # CPU model
cat /proc/meminfo | head -3                       # RAM তথ্য
echo "hello" > /dev/null                          # "কালো গর্ত", যা দেবেন হারিয়ে যাবে
```

---

## 2.5 চলাফেরা: `pwd`, `cd`, `ls`

```bash
pwd                 # print working directory: আমি কোথায়?
cd /etc             # absolute path (/ দিয়ে শুরু)
cd ssh              # relative path (বর্তমান folder থেকে)
cd ..               # এক ধাপ উপরে
cd ~   বা শুধু cd    # নিজের home-এ
cd -                # আগের folder-এ ফেরত (খুব কাজের!)
```

| Path চিহ্ন | মানে |
|---|---|
| `/` | root, সবকিছুর শুরু |
| `~` | আমার home (`/home/rahim`) |
| `~sara` | sara-র home |
| `.` | বর্তমান folder |
| `..` | parent folder |

### `ls`-এর দরকারি option

| Command | কাজ |
|---|---|
| `ls -l` | বিস্তারিত তালিকা |
| `ls -a` | লুকানো file সহ (`.` দিয়ে শুরু হয়, যেমন `.bashrc`) |
| `ls -h` | size মানুষের ভাষায় (-l এর সাথে) |
| `ls -t` | সময় অনুযায়ী সাজাও (নতুন আগে) |
| `ls -r` | উল্টো ক্রমে |
| `ls -S` | size অনুযায়ী |
| `ls -R` | sub-folder সহ |
| `ls -d */` | শুধু folder |
| `ls -i` | inode নম্বর |

**বাস্তব উদাহরণ:** `/var/log`-এ সবচেয়ে সদ্য পরিবর্তিত ৫টা log:

```bash
ls -lt /var/log | head -6
```

---

## 2.6 Shell-এর কাজের কৌশল (Productivity)

| Shortcut | কাজ |
|---|---|
| `Tab` | নাম auto-complete, দুইবার চাপলে সব বিকল্প |
| `↑` / `↓` | আগের command |
| `Ctrl + R` | history-তে খোঁজো (লিখতে থাকুন, আবার Ctrl+R = আরও পুরনো) |
| `Ctrl + C` | চলমান command থামাও |
| `Ctrl + L` | screen পরিষ্কার |
| `Ctrl + A` / `Ctrl + E` | লাইনের শুরু / শেষে |
| `Ctrl + U` / `Ctrl + K` | cursor-এর আগে / পরে সব মুছো |
| `Ctrl + W` | আগের শব্দ মুছো |
| `Alt + .` | আগের command-এর শেষ argument বসাও |
| `!!` | আগের পুরো command (`sudo !!` = আগেরটা sudo দিয়ে) |
| `!$` | আগের command-এর শেষ argument |

```bash
history | tail -20      # শেষ ২০টা command
!125                    # history-র ১২৫ নম্বর command আবার চালাও
```

### Alias ও environment variable

```bash
alias ll='ls -lah'          # শর্টকাট বানাও
echo $HOME $USER $PATH      # কিছু গুরুত্বপূর্ণ variable
export EDITOR=vim           # variable সেট করে child process-কে দাও
```

স্থায়ী করতে `~/.bashrc`-এ লিখে `source ~/.bashrc` চালান।

**`$PATH` কী?** Shell কোন কোন folder-এ command খুঁজবে তার তালিকা (`:` দিয়ে আলাদা)। `ls` লিখলে shell `/usr/local/bin`, `/usr/bin`... ক্রমানুসারে খুঁজে `/usr/bin/ls` পায়।

---

## 2.7 Quoting ও বিশেষ চিহ্ন

| চিহ্ন | মানে | উদাহরণ |
|---|---|---|
| `*` | যেকোনো সংখ্যক অক্ষর | `ls *.log` |
| `?` | ঠিক একটা অক্ষর | `ls file?.txt` |
| `[abc]` | এর যেকোনো একটা | `ls file[12].txt` |
| `{a,b}` | brace expansion | `mkdir -p app/{logs,conf,data}` |
| `"..."` | variable কাজ করে | `echo "Home: $HOME"` → Home: /home/rahim |
| `'...'` | সব হুবহু | `echo 'Home: $HOME'` → Home: $HOME |
| `$(...)` | command-এর output বসাও | `echo "Today: $(date +%F)"` |
| `\` | পরের অক্ষরের বিশেষ মানে বাদ | `touch my\ file.txt` |
| `;` | পরপর চালাও | `cd /tmp; ls` |
| `&&` | আগেরটা সফল হলে পরেরটা | `apt update && apt upgrade` |
| `\|\|` | আগেরটা ব্যর্থ হলে পরেরটা | `ping -c1 host \|\| echo "down"` |

---

## ✅ Checkpoint

- [ ] যেকোনো command-কে command / option / argument-এ ভাঙতে
- [ ] `man`, `--help`, `tldr`, `man -k` দিয়ে নিজে উত্তর খুঁজতে
- [ ] FHS-এর প্রধান folder গুলোর কাজ বলতে
- [ ] Absolute ও relative path ব্যবহার করতে
- [ ] Tab, Ctrl+R, `!!`, `cd -` দিয়ে দ্রুত কাজ করতে
- [ ] Single ও double quote-এর পার্থক্য বলতে

## 🧪 Practice

1. `man -k "list directory"` চালিয়ে দেখুন কোন command আসে।
2. `ls -l /etc/passwd`-এর output-এর প্রতিটা column কী, কাগজে লিখুন।
3. `mkdir -p ~/lab/{web,db}/{conf,logs}` চালিয়ে `ls -R ~/lab` দেখুন। কয়টা folder হলো?
4. `echo "I am $USER on $(hostname), today $(date +%A)"` চালান। এবার single quote দিয়ে চালান। পার্থক্য ব্যাখ্যা করুন।
5. `~/.bashrc`-এ `alias ll='ls -lah'` যোগ করে স্থায়ী করুন।

---

[⬅ পূর্ববর্তী: Linux পরিচিতি](01-introduction-and-lab-setup.md) | [Course home](README.md) | [পরবর্তী: File, Link, find ও Archive ➡](03-files-links-find-archives.md)
