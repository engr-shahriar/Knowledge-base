# Module 07: sed, awk ও Text Processing in Depth

[⬅ পূর্ববর্তী: grep ও Regex](06-grep-and-regex.md) | [Course home](README.md) | [পরবর্তী: User, Group ও sudo ➡](08-users-groups-sudo.md)

**Level:** Intermediate · **সময়:** ৩–৪ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 7.1 তিন ভাই: grep, sed, awk

| Tool | এক কথায় | উপমা |
|---|---|---|
| `grep` | **খোঁজে** | চালনি: যা মেলে রাখে |
| `sed` | **বদলায়** (stream editor) | কাঁচি-আঠা: লাইন ধরে কাটে, বদলায় |
| `awk` | **column ধরে হিসাব করে** | ক্যালকুলেটর-সহ spreadsheet |

---

## 7.2 sed: Stream Editor

sed প্রতিটা লাইন পড়ে, নির্দেশ অনুযায়ী বদলায়, তারপর output দেয়। **Default-এ মূল file বদলায় না**, শুধু screen-এ দেখায়।

### Substitute: সবচেয়ে বেশি ব্যবহৃত

```
sed  -i.bak  's/old/new/g'  file.conf
      │       ││   │   │└─ flag: g = লাইনের সব মিল
      │       ││   │   └─ নতুন
      │       ││   └─ পুরনো (regex)
      │       │└─ delimiter (/ বা # বা | যেকোনো)
      │       └─ s = substitute command
      └─ -i = in-place: file-টাই বদলাও; .bak = আগে backup রাখো ⭐
```

| Flag | কাজ |
|---|---|
| `g` | সব মিল |
| `2` | শুধু দ্বিতীয় মিল |
| `i` / `I` | case-insensitive (GNU sed) |
| `p` | বদলানো লাইন print (সাধারণত `-n`-এর সাথে) |

| Option | কাজ |
|---|---|
| `-n` | স্বয়ংক্রিয় print বন্ধ (শুধু `p` দিয়ে যা চাই) |
| `-i` | in-place edit |
| `-i.bak` | in-place, কিন্তু আগে `.bak` backup |
| `-E` / `-r` | extended regex |
| `-e` | একাধিক command |

### Address: কোন লাইনে কাজ করবে

| Address | মানে | উদাহরণ |
|---|---|---|
| `5` | ৫ নম্বর লাইন | `sed '5d'` |
| `$` | শেষ লাইন | `sed '$d'` |
| `2,10` | ২ থেকে ১০ | `sed '2,10d'` |
| `/regex/` | যে লাইনে মেলে | `sed '/^#/d'` |
| `/start/,/end/` | এক pattern থেকে আরেক pattern পর্যন্ত | `sed -n '/BEGIN/,/END/p'` |
| `addr!` | উল্টো (মেলে না এমন) | `sed '/^#/!s/a/b/'` |

### Command

| Command | কাজ | উদাহরণ |
|---|---|---|
| `p` | print | `sed -n '10,20p' file` (১০–২০ লাইন দেখাও) |
| `d` | delete | `sed '/^$/d'` (খালি লাইন মুছো) |
| `s` | substitute | উপরে |
| `i\` | আগে লাইন ঢোকাও | `sed '3i\new line'` |
| `a\` | পরে লাইন ঢোকাও | `sed '/^\[mysqld\]/a\max_connections=500'` |
| `c\` | পুরো লাইন বদলে দাও | `sed '/^Port/c\Port 2222'` |
| `y` | অক্ষর-অক্ষর অনুবাদ | `sed 'y/abc/ABC/'` |
| `=` | লাইন নম্বর দেখাও | `sed -n '/error/='` |

### Admin-এর বাস্তব sed রেসিপি

```bash
# ১. SSH-এ root login বন্ধ (commented হোক বা না হোক)
sudo sed -i.bak -E 's/^#?\s*PermitRootLogin\s+.*/PermitRootLogin no/' /etc/ssh/sshd_config

# ২. SELinux permissive করা
sudo sed -i 's/^SELINUX=enforcing/SELINUX=permissive/' /etc/selinux/config

# ৩. Path-এ / আছে? delimiter বদলান
sed 's#/var/www/html#/srv/web#g' site.conf

# ৪. Comment ও খালি লাইন বাদ দিয়ে দেখাও
sed -e '/^\s*#/d' -e '/^\s*$/d' /etc/fstab

# ৫. নির্দিষ্ট লাইন দেখাও (বড় file-এর মাঝখান)
sed -n '1500,1520p' huge.log

# ৬. Windows line ending (\r) মুছো
sed -i 's/\r$//' script.sh

# ৭. প্রতিটা লাইনের শেষে "," বসাও
sed 's/$/,/' list.txt

# ৮. Capture group: "user=rahim" → "rahim"
echo "user=rahim id=42" | sed -E 's/.*user=([a-z]+).*/\1/'
#                                          └─ ( ) দিয়ে ধরো   └─ \1 দিয়ে বসাও

# ৯. তারিখ format বদলাও: 2026-12-21 → 21/12/2026
echo 2026-12-21 | sed -E 's/([0-9]{4})-([0-9]{2})-([0-9]{2})/\3\/\2\/\1/'

# ১০. মিলে যাওয়া অংশ পুরোটা: & 
echo "port 80" | sed 's/[0-9]\+/[&]/'      # → port [80]
```

> ⚠️ **GNU vs BSD sed:** Linux-এ GNU sed। macOS-এ `-i`-এর পরে খালি string লাগে: `sed -i '' 's/a/b/' f`। Script portable করতে চাইলে মনে রাখুন।

💡 **নিরাপদ অভ্যাস:** আগে `-i` ছাড়া চালিয়ে output দেখুন, ঠিক থাকলে তারপর `-i.bak`।

---

## 7.3 awk: Column-এর রাজা

awk প্রতিটা লাইনকে **field (column)**-এ ভাগ করে: `$1`, `$2`... `$0` = পুরো লাইন। Default-এ space/tab দিয়ে ভাগ।

```
awk  -F:  '$3 >= 1000 { print $1, $6 }'  /etc/passwd
      │     │            │
      │     │            └─ action: কী করবে
      │     └─ pattern: কোন লাইনে (৩য় field ১০০০ বা বেশি = সাধারণ user)
      └─ -F = field separator ":"
```

Output: সাধারণ user-দের নাম ও home folder।

### Built-in variable

| Variable | মানে |
|---|---|
| `$0` | পুরো লাইন |
| `$1, $2...` | field |
| `$NF` | শেষ field (NF = Number of Fields) |
| `$(NF-1)` | শেষের আগেরটা |
| `NR` | বর্তমান লাইন নম্বর (Number of Record) |
| `FS` / `OFS` | input / output field separator |
| `FILENAME` | file-এর নাম |

### Pattern-এর ধরন

| Pattern | উদাহরণ |
|---|---|
| Regex | `awk '/error/ {print}'` |
| তুলনা | `awk '$9 == 404'` |
| Field-এ regex | `awk '$1 ~ /^192\.168/'`, না মিললে `!~` |
| লাইন range | `awk 'NR>=10 && NR<=20'` |
| `BEGIN` | শুরুর আগে একবার (header, setup) |
| `END` | সব লাইন শেষে একবার (মোট দেখানো) |

### বাস্তব awk রেসিপি

```bash
# ১. Disk ৮০%-এর বেশি ভরা partition
df -h | awk 'NR>1 && $5+0 > 80 {print $6, $5}'
#             └─ header বাদ  └─ "85%"+0 = 85 সংখ্যা

# ২. সবচেয়ে বেশি memory খাওয়া ৫টা process (RSS MB-তে)
ps aux --sort=-rss | awk 'NR>1 && NR<=6 {printf "%-20s %6.1f MB\n", $11, $6/1024}'

# ৩. nginx log: প্রতিটা status code কয়বার
awk '{count[$9]++} END {for (c in count) print c, count[c]}' /var/log/nginx/access.log
#     └─ associative array: key = status code, মান = গণনা

# ৪. মোট bandwidth (১০ম field = bytes)
awk '{sum += $10} END {printf "Total: %.2f MB\n", sum/1024/1024}' access.log

# ৫. প্রতি IP মোট request, বেশি থেকে কম
awk '{ip[$1]++} END {for (i in ip) print ip[i], i}' access.log | sort -rn | head

# ৬. CSV-র ২য় column-এর গড়
awk -F, 'NR>1 {s+=$2; n++} END {print "Average:", s/n}' data.csv

# ৭. নির্দিষ্ট column-এর ক্রম বদলাও, OFS দিয়ে
awk -F: 'BEGIN{OFS=" | "} {print $1, $7}' /etc/passwd

# ৮. শেষ field (যেমন path থেকে file-এর নাম)
echo /var/log/nginx/error.log | awk -F/ '{print $NF}'    # error.log

# ৯. Duplicate লাইন বাদ (sort ছাড়া, ক্রম ঠিক রেখে) ⭐
awk '!seen[$0]++' file.txt

# ১০. `ss` থেকে listening port
ss -tlnH | awk '{print $4}' | awk -F: '{print $NF}' | sort -nu
```

### `if`, loop, `printf`

```bash
awk -F: '{
  if ($3 == 0)          print $1, "→ ⚠️ root UID!"
  else if ($3 < 1000)   print $1, "→ system user"
  else                  print $1, "→ normal user"
}' /etc/passwd
```

`printf` format: `%s` string, `%d` integer, `%.2f` দশমিক ২ ঘর, `%-10s` বামে ১০ ঘর।

---

## 7.4 অন্যান্য text tool (এক নজরে)

| Tool | কাজ | উদাহরণ |
|---|---|---|
| `sort -t: -k3 -n` | `:` দিয়ে ভাগ, ৩য় column সংখ্যা ধরে সাজাও | `/etc/passwd` UID অনুযায়ী |
| `sort -u` | সাজাও ও duplicate বাদ | — |
| `uniq -d` | শুধু duplicate দেখাও | — |
| `cut -c1-10` | প্রথম ১০ অক্ষর | — |
| `paste a b` | দুটো file পাশাপাশি জোড়া | — |
| `join` | common column ধরে জোড়া (SQL join-এর মতো) | — |
| `diff -u a b` | দুটো file-এর পার্থক্য | config তুলনা |
| `comm -13 a b` | শুধু b-তে আছে এমন লাইন (দুটোই sorted) | — |
| `tr -s ' '` | একাধিক space কে এক করো | — |
| `rev` | লাইন উল্টাও | — |
| `fold -w 80` | লম্বা লাইন ভাঙো | — |
| `envsubst` | template-এ `$VAR` বসাও | config template |
| `jq` | JSON-এর জন্য sed/awk (Module 24) | `curl ... \| jq .name` |

### `diff` বোঝা

```bash
diff -u nginx.conf.bak nginx.conf
```

```
--- nginx.conf.bak
+++ nginx.conf
@@ -10,3 +10,3 @@
-    listen 80;
+    listen 8080;
```

`-` লাইন = পুরনো file-এ ছিল, `+` = নতুনে এসেছে। পরিবর্তনের আগে-পরে সবসময় এভাবে যাচাই করুন।

---

## 7.5 কখন কোনটা?

| প্রয়োজন | Tool |
|---|---|
| শুধু খোঁজা | `grep` |
| খুঁজে বদলানো, লাইন মুছা/ঢোকানো | `sed` |
| Column, হিসাব, গণনা, শর্ত | `awk` |
| জটিল logic, JSON/YAML, ১০+ লাইন awk | Python |

---

## ✅ Checkpoint

- [ ] `sed -i.bak 's///g'` নিরাপদে চালাতে, address ও capture group (`\1`) ব্যবহার
- [ ] sed দিয়ে লাইন মুছা (`d`), দেখানো (`-n p`), ঢোকানো (`a\`, `i\`), বদলানো (`c\`)
- [ ] awk-এ `-F`, `$1`, `$NF`, `NR`, `BEGIN/END`, array দিয়ে গণনা
- [ ] `diff -u` পড়তে

## 🧪 Practice

1. `/etc/passwd` থেকে awk দিয়ে UID ≥ 1000 user-দের নাম, UID ও shell টেবিল আকারে দেখান।
2. `df -h`-এর output থেকে ব্যবহার ৫০%-এর বেশি এমন mount point বের করুন।
3. `sshd_config`-এর কপিতে sed দিয়ে: `Port` 2222, `PasswordAuthentication no`, `X11Forwarding no` করুন। `diff -u` দিয়ে যাচাই।
4. Module 06-এর `/tmp/app.log` থেকে awk দিয়ে প্রতিটা level (INFO/ERROR/WARN) কয়বার এসেছে গুনুন।
5. sed দিয়ে `/tmp/app.log`-এর তারিখ `21/12/2026` format-এ বদলান।

---

[⬅ পূর্ববর্তী: grep ও Regex](06-grep-and-regex.md) | [Course home](README.md) | [পরবর্তী: User, Group ও sudo ➡](08-users-groups-sudo.md)
