# Module 04: Text দেখা, Redirection, Pipe ও nano

[⬅ পূর্ববর্তী: File, Link, find](03-files-links-find-archives.md) | [Course home](README.md) | [পরবর্তী: Vim in Depth ➡](05-vim-in-depth.md)

**Level:** Beginner · **সময়:** ২–৩ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 4.1 Text file দেখার tool

| Command | কাজ | কখন |
|---|---|---|
| `cat file` | পুরো file দেখাও | ছোট file |
| `cat -n file` | লাইন নম্বর সহ | config-এ লাইন খুঁজতে |
| `tac file` | উল্টো ক্রমে | — |
| `less file` | পাতায় পাতায়, scroll করে | বড় log |
| `head -n 20 file` | প্রথম ২০ লাইন | header দেখা |
| `tail -n 50 file` | শেষ ৫০ লাইন | সাম্প্রতিক log |
| `tail -f file` | লাইভ দেখো (follow) | log চলতে চলতে দেখা ⭐ |
| `tail -F file` | follow, file rotate হলেও | logrotate-এর পরেও কাজ করে |
| `wc -l file` | লাইন গোনো | কতগুলো error? |

### `less`-এর key (man page-এর মতোই)

| Key | কাজ |
|---|---|
| `/pattern` | সামনে খোঁজো, `n`/`N` পরের/আগের |
| `?pattern` | পেছনে খোঁজো |
| `G` / `g` | শেষে / শুরুতে |
| `F` | `tail -f`-এর মতো লাইভ (Ctrl+C দিয়ে থামাও) |
| `-N` (option) | `less -N file` = লাইন নম্বর |
| `-S` | লম্বা লাইন wrap করো না |

```bash
sudo tail -f /var/log/nginx/access.log          # লাইভ request দেখো
sudo tail -f /var/log/syslog /var/log/auth.log  # একসাথে দুটো
```

---

## 4.2 তিনটা Stream: stdin, stdout, stderr

প্রতিটা program-এর তিনটা "নল" থাকে:

| নাম | নম্বর (FD) | Default | উদাহরণ |
|---|---|---|---|
| **stdin** | 0 | keyboard | program যা পড়ে |
| **stdout** | 1 | screen | সাধারণ output |
| **stderr** | 2 | screen | error message |

### Redirection

| চিহ্ন | কাজ | উদাহরণ |
|---|---|---|
| `>` | stdout file-এ (overwrite) | `ls > list.txt` |
| `>>` | stdout file-এর শেষে যোগ | `echo "line" >> log.txt` |
| `2>` | stderr file-এ | `find / -name x 2> errors.txt` |
| `2>/dev/null` | error ফেলে দাও | `find / -name x 2>/dev/null` |
| `&>` বা `> file 2>&1` | দুটোই এক file-এ | `./backup.sh > backup.log 2>&1` |
| `<` | file থেকে stdin | `mysql db < dump.sql` |
| `<<EOF` | here-document | নিচে দেখুন |

`2>&1` এর মানে: "2 নম্বর (stderr)-কে সেখানে পাঠাও যেখানে 1 নম্বর (stdout) যাচ্ছে।" ক্রম গুরুত্বপূর্ণ: `> file 2>&1` ঠিক, `2>&1 > file` ভুল।

### Here-document: একাধিক লাইন file-এ লেখা

```bash
cat > /tmp/app.conf <<EOF
port=8080
user=$USER
EOF
```

### root-এর file-এ লেখা: `sudo` + `>` এর ফাঁদ

```bash
sudo echo "1.2.3.4 db01" >> /etc/hosts    # ❌ Permission denied!
```

কেন? `>>` redirection করে আপনার সাধারণ shell, sudo নয়। সমাধান `tee`:

```bash
echo "1.2.3.4 db01" | sudo tee -a /etc/hosts     # ✅ -a = append
```

`tee` = "T" আকৃতির নল: input নিয়ে screen-এও দেখায়, file-এও লেখে।

---

## 4.3 Pipe `|`: Linux-এর জাদু

Pipe একটা command-এর stdout-কে পরের command-এর stdin বানায়। ছোট ছোট tool জুড়ে বড় কাজ। এটাই Unix দর্শন।

```bash
cat /var/log/auth.log | grep "Failed password" | wc -l
#     └─ পড়ো            └─ ছাঁকো                └─ গোনো
```

### দরকারি "ছাঁকনি" (filter) command

| Command | কাজ | উদাহরণ |
|---|---|---|
| `sort` | সাজাও | `sort -n` (সংখ্যা), `-r` (উল্টো), `-h` (1K,2M), `-k2` (২য় column) |
| `uniq` | পাশাপাশি duplicate বাদ | `uniq -c` (গুনে দাও) — আগে `sort` লাগে! |
| `cut` | column কাটো | `cut -d: -f1 /etc/passwd` |
| `tr` | অক্ষর বদলাও/মুছো | `tr 'a-z' 'A-Z'`, `tr -d '\r'` |
| `wc` | গোনো | `-l` লাইন, `-w` শব্দ, `-c` byte |
| `head`/`tail` | প্রথম/শেষ | `head -5` |
| `column -t` | টেবিল করে সাজাও | `mount \| column -t` |
| `xargs` | input-কে argument বানাও | নিচে দেখুন |

### বাস্তব উদাহরণ: সবচেয়ে বেশি আক্রমণকারী IP

```bash
sudo grep "Failed password" /var/log/auth.log \
  | grep -oE '[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+' \
  | sort | uniq -c | sort -rn | head -10
```

ধাপে ধাপে:
1. `grep "Failed password"` → ব্যর্থ login লাইন
2. `grep -oE '...'` → শুধু IP অংশ (`-o` = শুধু মিলে যাওয়া অংশ, `-E` = extended regex)
3. `sort` → এক IP পাশাপাশি আনো
4. `uniq -c` → গুনে দাও
5. `sort -rn` → বেশি থেকে কম (`-r` reverse, `-n` numeric)
6. `head -10` → শীর্ষ ১০

> 🔴 **RHEL:** একই log `/var/log/secure`-এ। 🟠 **Debian/Ubuntu:** `/var/log/auth.log`। দুই জায়গাতেই কাজ করে: `journalctl -u sshd` (RHEL) / `journalctl -u ssh` (Ubuntu)।

### `cut` ভেঙে দেখা

```
cut  -d:  -f1,7  /etc/passwd
      │     └─ -f = field, ১ম ও ৭ম column
      └─ -d = delimiter, ":" দিয়ে column আলাদা
```

Output: `root:/bin/bash` — প্রতিটা user ও তার shell।

### `xargs`

```bash
# সব .tmp file মুছো (নামে space থাকলেও নিরাপদ)
find /tmp -name "*.tmp" -print0 | xargs -0 rm -f
#                          └─ null দিয়ে আলাদা  └─ null পড়ো

# প্রতিটা server-এ ping (একবারে ৪টা সমান্তরালে)
cat servers.txt | xargs -P4 -I{} ping -c1 {}
#                        │     └─ {} এর জায়গায় প্রতিটা লাইন
#                        └─ parallel
```

---

## 4.4 `nano`: সবচেয়ে সহজ editor

```bash
nano file.txt
sudo nano /etc/hosts
nano +25 file.conf      # সরাসরি ২৫ নম্বর লাইনে
nano -l file.conf       # লাইন নম্বর দেখাও
```

Screen-এর নিচে shortcut লেখা থাকে। `^` মানে **Ctrl**, `M-` মানে **Alt**।

| Shortcut | কাজ |
|---|---|
| `Ctrl + O`, তারপর Enter | Save (Write **O**ut) |
| `Ctrl + X` | বের হও (unsaved থাকলে জিজ্ঞেস করবে) |
| `Ctrl + W` | খোঁজো (**W**here is), `Alt + W` = পরেরটা |
| `Ctrl + \` | খুঁজে বদলাও (replace) |
| `Ctrl + K` | লাইন কাটো (cut) |
| `Ctrl + U` | paste (uncut) |
| `Alt + 6` | লাইন copy |
| `Ctrl + _` | নির্দিষ্ট লাইন নম্বরে যাও |
| `Alt + U` | undo |
| `Alt + E` | redo |
| `Ctrl + G` | help |
| `Alt + #` | লাইন নম্বর চালু/বন্ধ |

**Block select:** `Alt + A` চেপে mark শুরু, arrow দিয়ে বাছাই, তারপর `Ctrl + K` (cut) বা `Alt + 6` (copy)।

### স্থায়ী সেটিং (`~/.nanorc`)

```
set linenumbers
set autoindent
set tabsize 4
set tabstospaces
set mouse
include "/usr/share/nano/*.nanorc"
```

শেষ লাইনটা syntax highlighting চালু করে।

### Default editor পরিবর্তন

```bash
sudo update-alternatives --config editor     # Debian/Ubuntu
export EDITOR=nano VISUAL=nano               # সব distro (~/.bashrc-এ লিখুন)
```

`crontab -e`, `visudo`, `systemctl edit` এই editor-ই খুলবে।

💡 **Admin-এর পরামর্শ:** nano দিয়ে শুরু করুন, কিন্তু vim শিখতেই হবে। Minimal server, rescue mode আর container-এ প্রায়ই শুধু `vi` থাকে। পরের module-এ সেটাই।

---

## ✅ Checkpoint

- [ ] `less`, `tail -f` দিয়ে log পড়তে ও খুঁজতে
- [ ] `>`, `>>`, `2>`, `2>&1`, `&>`-এর পার্থক্য বলতে
- [ ] `sudo tee` কেন লাগে ব্যাখ্যা করতে
- [ ] `sort | uniq -c | sort -rn` pattern দিয়ে "শীর্ষ N" বের করতে
- [ ] nano-তে খুলে, খুঁজে, বদলে, save করে বের হতে

## 🧪 Practice

1. `/etc/passwd` থেকে শুধু username ও shell `column -t` দিয়ে সুন্দর টেবিলে দেখান।
2. কতজন user-এর shell `/bin/bash`? এক লাইনে বের করুন।
3. `find / -name "*.conf" > found.txt 2> errors.txt` চালিয়ে দুটো file-এর লাইন গুনুন।
4. `sudo tee` দিয়ে `/etc/motd`-এ একটা স্বাগত বার্তা লিখুন, নতুন login-এ দেখুন।
5. nano-তে `~/.nanorc` বানিয়ে উপরের সেটিং দিন, আবার কোনো config খুলে পার্থক্য দেখুন।

---

[⬅ পূর্ববর্তী: File, Link, find](03-files-links-find-archives.md) | [Course home](README.md) | [পরবর্তী: Vim in Depth ➡](05-vim-in-depth.md)
