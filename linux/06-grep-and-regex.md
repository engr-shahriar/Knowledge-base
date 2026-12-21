# Module 06: grep ও Regular Expression in Depth

[⬅ পূর্ববর্তী: Vim](05-vim-in-depth.md) | [Course home](README.md) | [পরবর্তী: sed, awk ও Text Processing ➡](07-sed-awk-text-processing.md)

**Level:** Beginner → Intermediate · **সময়:** ৩ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 6.1 grep কী?

**grep** = **g**lobal **r**egular **e**xpression **p**rint। লাইন ধরে ধরে পড়ে, যে লাইনে pattern মেলে সেটা দেখায়। Admin দিনে শতবার grep চালায়: log-এ error খোঁজা, config-এ setting খোঁজা, process খোঁজা।

```
grep  -i  -n  "error"  /var/log/syslog
       │   │     │         └─ কোন file-এ (অনেক file বা folder দেওয়া যায়)
       │   │     └─ pattern (quote দিন)
       │   └─ -n = লাইন নম্বর দেখাও
       └─ -i = case-insensitive (Error, ERROR সব)
```

---

## 6.2 সবচেয়ে দরকারি option

| Option | কাজ | উদাহরণ |
|---|---|---|
| `-i` | বড়/ছোট হাতের অক্ষর এক | `grep -i failed` |
| `-v` | উল্টো: যেখানে মেলে **না** | `grep -v "^#"` (comment বাদ) |
| `-n` | লাইন নম্বর | `grep -n Listen httpd.conf` |
| `-c` | শুধু সংখ্যা গোনো | `grep -c 404 access.log` |
| `-l` | শুধু file-এর নাম যেখানে মিলেছে | `grep -l "password" *.conf` |
| `-L` | যেখানে মেলেনি সেই file | — |
| `-r` / `-R` | folder-এর ভেতর recursive (`-R` symlink-ও অনুসরণ করে) | `grep -r "8080" /etc` |
| `-w` | পুরো শব্দ | `grep -w root` (rootkit নয়) |
| `-x` | পুরো লাইন হুবহু | `grep -x "PermitRootLogin no"` |
| `-o` | শুধু মিলে যাওয়া অংশ | IP বের করা |
| `-E` | Extended regex (`+ ? \| () {}`) | `grep -E "error\|fail"` |
| `-F` | Fixed string, regex নয় (দ্রুত, বিশেষ চিহ্ন নিরাপদ) | `grep -F "a.b*c"` |
| `-P` | Perl regex (`\d`, lookahead) | `grep -P "\d{3}"` |
| `-A N` | মিলের পরে N লাইন (After) | `grep -A 5 "Traceback"` |
| `-B N` | আগে N লাইন (Before) | `grep -B 3 "Killed process"` |
| `-C N` | আগে-পরে N লাইন (Context) | `grep -C 2 error` |
| `-m N` | প্রথম N মিলের পরে থামো | `grep -m1` |
| `-h` / `-H` | file-এর নাম লুকাও / দেখাও | — |
| `--include` / `--exclude` | কোন file খুঁজবে | `grep -r --include="*.conf" ssl /etc` |
| `--color=auto` | মিল রঙিন | (বেশিরভাগ distro-তে alias আগেই) |
| `-e` | একাধিক pattern | `grep -e error -e warn` |
| `-f file` | pattern গুলো file থেকে | `grep -f badips.txt access.log` |
| `-q` | কিছু দেখিও না, শুধু exit code (script-এ) | নিচে দেখুন |

---

## 6.3 Regular Expression (Regex): ধাপে ধাপে

Regex হলো pattern বর্ণনার ভাষা। শুরু করি সহজ থেকে।

### Level 1: নোঙর (Anchor)

| চিহ্ন | মানে | উদাহরণ | মেলে |
|---|---|---|---|
| `^` | লাইনের শুরু | `^root` | `root:x:0:0...` |
| `$` | লাইনের শেষ | `bash$` | `.../bin/bash` |
| `^$` | খালি লাইন | `grep -v '^$'` | খালি লাইন বাদ |
| `\<` `\>` বা `\b` | শব্দের সীমানা | `\<cat\>` | "cat" কিন্তু "concat" না |

### Level 2: অক্ষর শ্রেণি

| চিহ্ন | মানে | উদাহরণ |
|---|---|---|
| `.` | যেকোনো একটা অক্ষর | `h.t` → hat, hot, h9t |
| `[abc]` | a বা b বা c | `gr[ae]y` → gray, grey |
| `[0-9]` | যেকোনো অঙ্ক | `[0-9][0-9]` |
| `[a-zA-Z]` | যেকোনো অক্ষর | — |
| `[^0-9]` | অঙ্ক **ছাড়া** যেকোনো কিছু (`[` এর ভেতরে `^` = না) | — |
| `[[:digit:]]` | POSIX: অঙ্ক | `[[:space:]]`, `[[:alpha:]]`, `[[:upper:]]` |
| `\d \w \s` | অঙ্ক / শব্দ-অক্ষর / space (শুধু `-P`-তে নিশ্চিত) | `grep -P '\d+'` |
| `\.` | আসল বিন্দু | `192\.168` |

### Level 3: কতবার (Quantifier)

| চিহ্ন | মানে | Basic (grep) | Extended (grep -E) |
|---|---|---|---|
| `*` | ০ বা তার বেশি বার | `ab*c` | `ab*c` |
| `+` | ১ বা তার বেশি | `ab\+c` | `ab+c` |
| `?` | ০ বা ১ বার (ঐচ্ছিক) | `colou\?r` | `colou?r` |
| `{n}` | ঠিক n বার | `[0-9]\{3\}` | `[0-9]{3}` |
| `{n,m}` | n থেকে m বার | `\{2,4\}` | `{2,4}` |
| pipe চিহ্ন | অথবা | `error\\|fail` | `error\|fail` |
| `( )` | দল (group) | `\(ab\)*` | `(ab)*` |

💡 **পরামর্শ:** সবসময় `grep -E` ব্যবহার করুন। backslash কম লাগে, পড়া সহজ।

### `.*` মানে কী?

`.` = যেকোনো অক্ষর, `*` = যতবার খুশি। তাই `.*` = "যা কিছু, যত লম্বা"। `^Port.*` = "Port দিয়ে শুরু, তারপর যা কিছু"।

---

## 6.4 বাস্তব উদাহরণ (প্রতিদিনের)

```bash
# ১. Config-এর আসল setting দেখো: comment ও খালি লাইন বাদ ⭐⭐⭐
grep -Ev '^\s*(#|$)' /etc/ssh/sshd_config
#        │  │   │ └─ খালি লাইন
#        │  │   └─ অথবা
#        │  └─ শুরুতে কিছু space থাকতে পারে
#        └─ লাইনের শুরু

# ২. একাধিক শব্দ একসাথে খোঁজো
grep -Ei 'error|fail|critical' /var/log/syslog

# ৩. IP address বের করো
grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}' access.log | sort -u

# ৪. Email বের করো
grep -oE '[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}' users.txt

# ৫. nginx access log-এ 5xx error
grep -E '" 5[0-9]{2} ' /var/log/nginx/access.log

# ৬. কোন config file-এ "8080" আছে?
sudo grep -rn --include="*.conf" 8080 /etc/

# ৭. OOM killer কোন process মেরেছিল, আগের ৫ লাইন সহ
sudo grep -B5 -i "killed process" /var/log/messages

# ৮. Process খোঁজো, কিন্তু grep নিজেকে বাদ দাও
ps aux | grep '[n]ginx'      # [n] কৌশল: grep-এর নিজের লাইনে "[n]ginx" লেখা, যা মেলে না
# অথবা আধুনিক উপায়:
pgrep -a nginx

# ৯. login shell আছে এমন user
grep -E '(bash|zsh|sh)$' /etc/passwd | cut -d: -f1

# ১০. নির্দিষ্ট সময়ের log (১৪:০০–১৪:৫৯)
grep 'Dec 21 14:' /var/log/syslog
```

### Script-এ grep: exit code

```bash
if grep -q "^PermitRootLogin no" /etc/ssh/sshd_config; then
    echo "✅ Root login বন্ধ"
else
    echo "⚠️ Root login চালু থাকতে পারে!"
fi
```

| Exit code | মানে |
|---|---|
| 0 | মিল পাওয়া গেছে |
| 1 | মিল পাওয়া যায়নি |
| 2 | error (file নেই ইত্যাদি) |

---

## 6.5 grep পরিবার ও আধুনিক বিকল্প

| Tool | কাজ |
|---|---|
| `zgrep` | `.gz` compressed log-এ সরাসরি grep: `zgrep error syslog.2.gz` |
| `egrep` / `fgrep` | পুরনো, deprecated: এখন `grep -E` / `grep -F` লিখুন |
| `journalctl -g` | systemd journal-এ grep: `journalctl -u nginx -g "error"` |
| **`ripgrep` (`rg`)** | আধুনিক, অনেক দ্রুত, `.gitignore` মানে, default-এ recursive |

### ripgrep (rg) — modern pick

```bash
sudo apt install ripgrep      # Ubuntu/Debian
sudo dnf install ripgrep      # Fedora; RHEL/Rocky-তে EPEL লাগে
```

| grep | rg সমতুল্য |
|---|---|
| `grep -rn "TODO" .` | `rg TODO` |
| `grep -rni --include="*.py" x .` | `rg -i -t py x` |
| `grep -rl x .` | `rg -l x` |
| লুকানো file সহ | `rg --hidden x` |
| `.gitignore` উপেক্ষা করে সব | `rg -uu x` |

---

## 6.6 Regex পরীক্ষা করার অভ্যাস

1. ছোট নমুনা file বানান, তাতে pattern পরীক্ষা করুন।
2. `grep --color=always` দিয়ে দেখুন ঠিক কোন অংশ মিলছে।
3. জটিল pattern ধাপে ধাপে বানান: আগে `[0-9]+`, তারপর `[0-9]+\.`, তারপর পুরোটা।
4. regex101.com-এ (flavor: PCRE) চোখে দেখে বোঝা যায়।

---

## ✅ Checkpoint

- [ ] grep-এর ২০টা option-এর মধ্যে অন্তত `-i -v -n -c -r -w -o -E -A -B -C -l -q` মুখস্থ
- [ ] `^ $ . * + ? [] {} | ()` এর মানে উদাহরণসহ
- [ ] Basic আর Extended regex-এর পার্থক্য
- [ ] Config থেকে comment/খালি লাইন বাদ দিয়ে আসল setting দেখা
- [ ] Script-এ `grep -q` দিয়ে শর্ত পরীক্ষা

## 🧪 Practice

নমুনা log বানান:

```bash
cat > /tmp/app.log <<'EOF'
2026-12-21 10:01:02 INFO  user=rahim ip=10.0.0.5 login ok
2026-12-21 10:02:15 ERROR user=sara ip=203.0.113.9 login failed
2026-12-21 10:03:40 WARN  disk usage 91% on /var
2026-12-21 10:05:00 ERROR user=root ip=198.51.100.23 login failed
2026-12-21 10:06:12 INFO  backup completed in 120s
2026-12-21 10:07:55 ERROR db timeout after 30s
EOF
```

1. শুধু ERROR লাইন, লাইন নম্বর সহ।
2. কতগুলো "login failed"?
3. সব IP address আলাদা করে বের করুন (`-o`)।
4. INFO বাদে সব লাইন।
5. যেসব লাইনে সংখ্যার পরে `s` (সেকেন্ড) আছে (`[0-9]+s\b`)।
6. "disk" লাইন ও তার পরের ১ লাইন।
7. আপনার server-এর `/etc` থেকে `grep -rl` দিয়ে "Listen" বা "listen" আছে এমন file খুঁজুন।

---

[⬅ পূর্ববর্তী: Vim](05-vim-in-depth.md) | [Course home](README.md) | [পরবর্তী: sed, awk ও Text Processing ➡](07-sed-awk-text-processing.md)
