# Module 04: Bash Scripting (কাজ automate করার প্রথম ধাপ)

[⬅ পূর্ববর্তী: Linux Administration](03-linux-administration.md) | [Course home](README.md) | [পরবর্তী: DevOps-এর জন্য Networking ➡](05-networking-for-devops.md)

**Level:** Beginner · **সময়:** ৩ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 4.1 Script কী, কেন?

ধরুন প্রতিদিন সকালে আপনি ১০টা command চালান: disk দেখা, log পরিষ্কার, backup নেওয়া। একদিন ভুলে যাবেন, আরেকদিন ভুল ক্রমে চালাবেন। **Script** হলো সেই ১০টা command একটা file-এ লিখে রাখা, যাতে এক command-এ সব চলে, প্রতিবার একইভাবে।

**উপমা:** Script হলো রান্নার রেসিপি। একবার লিখে রাখলে যে কেউ, যেকোনো দিন, একই স্বাদের খাবার বানাতে পারবে।

DevOps-এর মূলমন্ত্র: **"একই কাজ দুবার হাতে করলে, তৃতীয়বার script লিখুন।"**

---

## 4.2 প্রথম script

```bash
nano hello.sh
```

```bash
#!/usr/bin/env bash
# এটা একটা comment। # এর পরের সব কিছু bash উপেক্ষা করে।
echo "Hello, DevOps!"
echo "আজকের তারিখ: $(date +%F)"
echo "আমি চালাচ্ছি: $(whoami), server: $(hostname)"
```

```bash
chmod +x hello.sh     # চালানোর অনুমতি দাও
./hello.sh            # চালাও (./ মানে "এই folder-এর")
```

| অংশ | মানে |
|---|---|
| `#!/usr/bin/env bash` | **Shebang**: এই file কোন program দিয়ে চালাতে হবে (bash) |
| `$(command)` | **Command substitution**: command চালিয়ে তার output এখানে বসাও |
| `date +%F` | তারিখ `2026-12-21` format-এ |

---

## 4.3 Variable

```bash
#!/usr/bin/env bash
APP_NAME="myshop"              # = এর দুপাশে space দেবেন না!
VERSION=1.4
BACKUP_DIR="/backup/${APP_NAME}"

echo "Deploying $APP_NAME version $VERSION"
echo "Backup যাবে: ${BACKUP_DIR}/$(date +%F)"
```

⚠️ `NAME = "x"` (space সহ) লিখলে bash ভাববে `NAME` একটা command। এটা নতুনদের সবচেয়ে সাধারণ ভুল।

💡 Variable সবসময় **double quote**-এ রাখুন: `"$FILE"`। নাহলে file-এর নামে space থাকলে (যেমন `my file.txt`) script ভেঙে যাবে। `'single quote'`-এর ভেতরে variable কাজ করে না: `echo '$HOME'` ছাপবে `$HOME`।

### Script-কে input দেওয়া (argument)

```bash
#!/usr/bin/env bash
# ব্যবহার: ./deploy.sh staging 1.4.2
ENV=$1          # প্রথম argument
VERSION=$2      # দ্বিতীয় argument
echo "Script-এর নাম: $0"
echo "মোট argument: $#"
echo "সব argument: $@"
echo "Deploying $VERSION to $ENV"
```

### Default মান ও user-এর কাছ থেকে input

```bash
ENV=${1:-staging}            # argument না দিলে staging
read -p "Server-এর নাম দিন: " SERVER
read -sp "Password: " PASS   # -s = টাইপ করার সময় দেখাবে না
```

---

## 4.4 শর্ত: `if`

```bash
#!/usr/bin/env bash
DISK=$(df / --output=pcent | tail -1 | tr -dc '0-9')    # / partition কত % ভরা, শুধু সংখ্যা

if [ "$DISK" -ge 90 ]; then
    echo "🔴 CRITICAL: Disk ${DISK}% ভরা!"
elif [ "$DISK" -ge 75 ]; then
    echo "🟡 WARNING: Disk ${DISK}%"
else
    echo "🟢 OK: Disk ${DISK}%"
fi
```

### তুলনার চিহ্ন

| সংখ্যার জন্য | মানে | String-এর জন্য | মানে |
|---|---|---|---|
| `-eq` | সমান | `=` | সমান |
| `-ne` | সমান না | `!=` | সমান না |
| `-gt` / `-ge` | বড় / বড় বা সমান | `-z "$X"` | খালি |
| `-lt` / `-le` | ছোট / ছোট বা সমান | `-n "$X"` | খালি না |

| File পরীক্ষা | মানে |
|---|---|
| `-f file` | File আছে |
| `-d dir` | Folder আছে |
| `-x file` | চালানো যায় |
| `-s file` | File আছে ও খালি না |

```bash
if [ ! -d "/backup" ]; then     # ! = উল্টো: folder নেই হলে
    mkdir -p /backup
fi

[ -f config.yaml ] || { echo "config.yaml নেই!"; exit 1; }   # সংক্ষেপে
```

💡 আধুনিক bash-এ `[[ ... ]]` বেশি নিরাপদ ও শক্তিশালী: `[[ $ENV == prod* ]]` (pattern), `[[ $A -gt 5 && $B -lt 10 ]]`।

---

## 4.5 Exit code: সফল না ব্যর্থ?

প্রতিটি command শেষে একটা সংখ্যা ফেরত দেয়: **0 = সফল**, অন্য যেকোনো সংখ্যা = ব্যর্থ। `$?` তে শেষ command-এর exit code থাকে।

```bash
ping -c 1 google.com > /dev/null 2>&1
echo $?          # 0 = internet আছে

if ping -c 1 -W 2 10.0.0.5 > /dev/null 2>&1; then
    echo "Server জীবিত"
else
    echo "Server সাড়া দিচ্ছে না"
fi

mkdir /tmp/x && echo "তৈরি হয়েছে"      # && = আগেরটা সফল হলে পরেরটা
cd /nothere || echo "ঢুকতে পারলাম না"   # || = আগেরটা ব্যর্থ হলে পরেরটা
```

এটাই CI/CD pipeline-এর ভিত্তি: কোনো ধাপ non-zero দিলে pipeline থেমে যায়।

---

## 4.6 Loop: `for` ও `while`

```bash
# একাধিক server-এ একই কাজ
for SERVER in web1 web2 web3; do
    echo "== $SERVER =="
    ssh "$SERVER" "uptime"
done

# সংখ্যার loop
for i in {1..5}; do
    echo "চেষ্টা $i"
done

# প্রতিটি file নিয়ে কাজ
for FILE in /var/log/myapp/*.log; do
    gzip "$FILE"
done

# শর্ত সত্য থাকা পর্যন্ত: app চালু হওয়ার অপেক্ষা (খুব দরকারি pattern)
COUNT=0
until curl -sf http://localhost:8080/health > /dev/null; do
    COUNT=$((COUNT+1))
    if [ $COUNT -ge 30 ]; then echo "App চালু হলো না!"; exit 1; fi
    echo "অপেক্ষা... ($COUNT)"
    sleep 2
done
echo "App প্রস্তুত ✅"

# file লাইন ধরে পড়া
while read -r LINE; do
    echo "Server: $LINE"
done < servers.txt
```

`$((...))` হলো **arithmetic**: `$((5 * 3))` = 15। `curl -sf`: `-s` = চুপ, `-f` = HTTP error হলে fail (non-zero exit)।

---

## 4.7 Function

```bash
#!/usr/bin/env bash

log() {
    echo "[$(date '+%F %T')] [$1] $2"
}

check_service() {
    local SVC=$1                       # local = শুধু function-এর ভেতরে
    if systemctl is-active --quiet "$SVC"; then
        log INFO "$SVC চলছে"
    else
        log ERROR "$SVC বন্ধ! restart করছি..."
        sudo systemctl restart "$SVC"
    fi
}

for s in nginx ssh cron; do
    check_service "$s"
done
```

---

## 4.8 Production মানের script: নিরাপত্তা নিয়ম

২০ বছরে সবচেয়ে বেশি দুর্ঘটনা দেখেছি এমন script থেকে যেটা মাঝপথে error পেয়েও চলতে থাকে। প্রতিটি script-এর শুরুতে এটা লিখুন:

```bash
#!/usr/bin/env bash
set -euo pipefail
```

| Option | কাজ |
|---|---|
| `-e` | কোনো command fail করলে **সাথে সাথে থামো** |
| `-u` | Set না করা variable ব্যবহার করলে থামো (টাইপো ধরে) |
| `-o pipefail` | Pipe-এর মাঝের কোনো command fail করলেও fail ধরো |

**ভয়ংকর উদাহরণ যেটা `-u` বাঁচায়:**

```bash
rm -rf "$BUILD_DIR/"*
```

যদি টাইপো করে `$BUILDDIR` লেখেন আর `-u` না থাকে, variable খালি হয়ে command হয়ে যায় `rm -rf /*`। 😱 `-u` থাকলে script সাথে সাথে থেমে যাবে।

### আরও ভালো অভ্যাস

```bash
trap 'echo "Error at line $LINENO"; cleanup' ERR    # error হলে কী করবে
trap cleanup EXIT                                    # শেষে সবসময় পরিষ্কার করো

cleanup() { rm -f /tmp/deploy.lock; }
```

- **ShellCheck** দিয়ে script পরীক্ষা করুন: `sudo apt install shellcheck` তারপর `shellcheck deploy.sh`। এটা শত শত সাধারণ ভুল ধরে দেয়।
- Debug করতে: `bash -x script.sh` (প্রতিটি লাইন চালানোর আগে দেখায়)।

---

## 4.9 সম্পূর্ণ উদাহরণ: Backup script

```bash
#!/usr/bin/env bash
# backup.sh - একটা folder-এর তারিখসহ backup নেয়, ৭ দিনের পুরনো মুছে ফেলে
# ব্যবহার: ./backup.sh /var/www/site
set -euo pipefail

SOURCE="${1:?ব্যবহার: $0 <source-folder>}"    # argument না দিলে এই বার্তা দিয়ে থামবে
DEST="/backup"
KEEP_DAYS=7
STAMP=$(date +%F_%H%M)
NAME="$(basename "$SOURCE")_${STAMP}.tar.gz"

log() { echo "[$(date '+%F %T')] $*"; }

[ -d "$SOURCE" ] || { log "ERROR: $SOURCE নেই"; exit 1; }
mkdir -p "$DEST"

log "Backup শুরু: $SOURCE → $DEST/$NAME"
tar -czf "$DEST/$NAME" -C "$(dirname "$SOURCE")" "$(basename "$SOURCE")"
log "Size: $(du -h "$DEST/$NAME" | cut -f1)"

log "${KEEP_DAYS} দিনের পুরনো backup মুছছি"
find "$DEST" -name "*.tar.gz" -mtime +"$KEEP_DAYS" -print -delete

log "সম্পন্ন ✅"
```

নতুন জিনিস: `${1:?message}` = argument না থাকলে message দেখিয়ে থামো। `basename /var/www/site` = `site`, `dirname` = `/var/www`। Cron-এ যোগ করুন: `0 2 * * * /opt/scripts/backup.sh /var/www/site >> /var/log/backup.log 2>&1`।

---

## 4.10 সম্পূর্ণ উদাহরণ: Server health report

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "===== Health report: $(hostname) @ $(date '+%F %T') ====="
echo "Uptime/Load : $(uptime -p) | load $(cut -d' ' -f1-3 /proc/loadavg)"
echo "Memory      : $(free -h | awk '/Mem:/ {print $3 " used / " $2}')"
echo "Disk (/)    : $(df -h / | awk 'NR==2 {print $5 " used"}')"
echo "Top 3 CPU   :"
ps aux --sort=-%cpu | head -4 | awk 'NR>1 {printf "   %-10s %5s%%  %s\n", $1, $3, $11}'
echo "Failed svc  : $(systemctl list-units --state=failed --no-legend | wc -l)"
```

`awk '/Mem:/ {...}'` = যে লাইনে `Mem:` আছে শুধু সেখানে কাজ করো। `NR==2` = দ্বিতীয় লাইন। `printf` দিয়ে সুন্দর কলাম।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] Shebang সহ script লিখে চালাতে
- [ ] Variable, argument (`$1`, `$#`, `$@`) ও default মান ব্যবহার করতে
- [ ] `if`, `for`, `while/until` ও function লিখতে
- [ ] Exit code, `&&`, `||` দিয়ে সফল/ব্যর্থ সামলাতে
- [ ] `set -euo pipefail` কেন জরুরি ব্যাখ্যা করতে
- [ ] ShellCheck ও `bash -x` দিয়ে script debug করতে

## 🧪 Practice

1. `sysinfo.sh` লিখুন যা hostname, IP (`hostname -I`), OS (`/etc/os-release` থেকে `PRETTY_NAME`), CPU core ও RAM দেখায়।
2. `user-create.sh` লিখুন যা `users.txt` থেকে প্রতিটি নাম পড়ে user বানায়, আগে থেকে থাকলে (`id "$u" &>/dev/null`) skip করে।
3. `wait-for.sh <url> <timeout>` লিখুন যা URL `200` না দেওয়া পর্যন্ত অপেক্ষা করে, timeout হলে exit 1।
4. উপরের backup script-টা চালান, তারপর ইচ্ছে করে একটা টাইপো যোগ করে `shellcheck` চালান। কী warning দেয়?
5. চ্যালেঞ্জ: একটা `log-alert.sh` লিখুন যা শেষ ১০০০ লাইনে ১০টার বেশি `ERROR` পেলে একটা message দেখায় (পরে Slack-এ পাঠানো শিখবেন)।

---

[⬅ পূর্ববর্তী: Linux Administration](03-linux-administration.md) | [Course home](README.md) | [পরবর্তী: DevOps-এর জন্য Networking ➡](05-networking-for-devops.md)
