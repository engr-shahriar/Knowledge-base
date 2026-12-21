# Module 23: Bash Scripting for Admins

[⬅ পূর্ববর্তী: Troubleshooting Playbook](22-troubleshooting-playbook.md) | [Course home](README.md) | [পরবর্তী: Modern Admin Toolbox ➡](24-modern-admin-toolbox.md)

**Level:** Intermediate → Advanced · **সময়:** ৪ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 23.1 প্রথম script ও নিরাপদ শুরু

```bash
#!/usr/bin/env bash
# ↑ shebang: কোন interpreter দিয়ে চালাবে
set -euo pipefail
# -e : কোনো command ব্যর্থ হলে থামো
# -u : অসংজ্ঞায়িত variable ব্যবহার করলে error (rm -rf "$DIR/" ভুলে খালি হলে বাঁচায়!)
# -o pipefail : pipe-এর মাঝের কোনো অংশ ব্যর্থ হলেও ধরো

echo "Hello from $(hostname)"
```

```bash
chmod +x hello.sh
./hello.sh
bash -x hello.sh        # ⭐ debug: প্রতিটা লাইন চালানোর আগে দেখায়
bash -n hello.sh        # শুধু syntax পরীক্ষা
```

💡 **ShellCheck** ব্যবহার করুন (`apt/dnf install ShellCheck`): `shellcheck hello.sh` প্রচলিত ভুল ধরে দেয়। Expert-দের অভ্যাস।

---

## 23.2 Variable

```bash
NAME="web01"                 # = এর দুপাশে space নয়!
echo "$NAME"                 # ⭐ সবসময় double quote দিন
echo "${NAME}-backup"        # {} দিয়ে সীমানা
TODAY=$(date +%F)            # command-এর output
readonly CONFIG=/etc/app.conf
export PATH="$PATH:/opt/bin" # child process-ও পাবে
```

### বিশেষ variable

| Variable | মানে |
|---|---|
| `$0` | script-এর নাম |
| `$1, $2...` | argument |
| `$#` | argument সংখ্যা |
| `"$@"` | সব argument (আলাদা আলাদা, নিরাপদ) |
| `$?` | শেষ command-এর exit code (0 = সফল) |
| `$$` | এই script-এর PID |
| `$!` | শেষ background process-এর PID |

### Parameter expansion (খুব কাজের)

| Syntax | কাজ | উদাহরণ (`F=/var/log/app.log`) |
|---|---|---|
| `${VAR:-default}` | খালি হলে default | `${PORT:-8080}` |
| `${VAR:?msg}` | খালি হলে error দিয়ে থামো | `${DIR:?DIR not set}` |
| `${#VAR}` | দৈর্ঘ্য | — |
| `${F##*/}` | শেষ `/`-এর পরে (basename) | `app.log` |
| `${F%/*}` | dirname | `/var/log` |
| `${F%.log}` | শেষ থেকে `.log` বাদ | `/var/log/app` |
| `${F/log/txt}` | প্রথম `log` → `txt` | — |
| `${VAR,,}` / `${VAR^^}` | ছোট / বড় হাতের | — |

---

## 23.3 Input ও argument

```bash
read -rp "Username দিন: " USERNAME
read -rsp "Password: " PASS; echo        # -s = লুকানো

if [[ $# -lt 1 ]]; then
    echo "ব্যবহার: $0 <hostname>" >&2    # >&2 = error stderr-এ
    exit 1
fi
HOST="$1"
```

### getopts: option সহ script

```bash
while getopts "u:p:v" opt; do
  case $opt in
    u) USER_NAME="$OPTARG" ;;
    p) PORT="$OPTARG" ;;
    v) VERBOSE=1 ;;
    *) echo "Usage: $0 -u user [-p port] [-v]"; exit 1 ;;
  esac
done
```

---

## 23.4 শর্ত (if, case)

```bash
if [[ -f /etc/redhat-release ]]; then
    PKG=dnf
elif [[ -f /etc/debian_version ]]; then
    PKG=apt
else
    echo "অচেনা distro"; exit 1
fi
```

| Test | মানে |
|---|---|
| `-f file` / `-d dir` / `-e path` | file / folder / যেকোনো কিছু আছে |
| `-r -w -x` | পড়া/লেখা/চালানো যায় |
| `-s file` | খালি নয় |
| `-z "$S"` / `-n "$S"` | string খালি / খালি নয় |
| `"$A" == "$B"` / `!=` | string সমান / না |
| `"$S" =~ ^[0-9]+$` | regex মিল (`[[ ]]`-এ) |
| `-eq -ne -lt -le -gt -ge` | সংখ্যা তুলনা |
| `(( N > 80 ))` | গাণিতিক তুলনা (সহজ) |
| `&&`, `\|\|`, `!` | এবং, অথবা, না |

💡 `[ ]`-এর চেয়ে `[[ ]]` ব্যবহার করুন: নিরাপদ, regex সমর্থন।

```bash
case "$ID" in
  ubuntu|debian)          apt-get install -y nginx ;;
  rhel|rocky|almalinux)   dnf install -y nginx ;;
  *)                      echo "Unsupported: $ID" ;;
esac
```

---

## 23.5 Loop

```bash
for h in web01 web02 db01; do
    ssh "$h" uptime
done

for f in /var/log/*.log; do
    echo "$f: $(wc -l < "$f") লাইন"
done

for i in {1..5}; do echo "$i"; done
for ((i=0; i<10; i++)); do echo "$i"; done

# file লাইন ধরে পড়া (⭐ সঠিক উপায়)
while IFS= read -r line; do
    echo "User: $line"
done < users.txt

# CSV পড়া
while IFS=, read -r user group shell; do
    useradd -m -G "$group" -s "$shell" "$user"
done < users.csv

# অপেক্ষা loop
until systemctl is-active --quiet nginx; do sleep 2; done
```

---

## 23.6 Function, exit code, error handling

```bash
log() { echo "[$(date '+%F %T')] $*" | tee -a /var/log/myscript.log; }
die() { log "ERROR: $*"; exit 1; }

check_root() {
    [[ $EUID -eq 0 ]] || die "root হিসেবে চালান"
}

backup_dir() {
    local src="$1" dest="$2"       # local = শুধু function-এর ভেতরে
    tar -czf "$dest/$(basename "$src")-$(date +%F).tgz" "$src" || return 1
}

check_root
backup_dir /etc /backup || die "backup ব্যর্থ"
log "সম্পন্ন"
```

### trap: পরিষ্কার করা

```bash
TMP=$(mktemp -d)                         # নিরাপদ অস্থায়ী folder
trap 'rm -rf "$TMP"' EXIT                # script যেভাবেই শেষ হোক, মুছবে
trap 'die "Line $LINENO-এ error"' ERR
```

### Lock: একই script দুবার একসাথে না চলে

```bash
exec 200>/var/lock/myscript.lock
flock -n 200 || die "ইতিমধ্যে চলছে"
```

---

## 23.7 Array

```bash
SERVERS=(web01 web02 db01)
echo "${SERVERS[0]}"           # প্রথমটা
echo "${#SERVERS[@]}"          # সংখ্যা
for s in "${SERVERS[@]}"; do ping -c1 -W1 "$s" >/dev/null && echo "$s UP" || echo "$s DOWN"; done

declare -A PORTS=([nginx]=80 [ssh]=22 [pg]=5432)    # associative
for svc in "${!PORTS[@]}"; do echo "$svc → ${PORTS[$svc]}"; done
```

---

## 23.8 বাস্তব admin script

### ১. Health check (দুই distro-তে চলে)

```bash
#!/usr/bin/env bash
set -uo pipefail
THRESHOLD=85
STATUS=0

echo "=== $(hostname) — $(date '+%F %T') ==="
. /etc/os-release; echo "OS: $PRETTY_NAME | Kernel: $(uname -r)"
echo "Uptime: $(uptime -p)"

# Disk
while read -r use mount; do
    use=${use%\%}
    if (( use > THRESHOLD )); then echo "⚠️  Disk $mount: ${use}%"; STATUS=1; fi
done < <(df -hP -x tmpfs -x devtmpfs | awk 'NR>1 {print $5, $6}')

# Memory
avail=$(awk '/MemAvailable/ {print int($2/1024)}' /proc/meminfo)
echo "Memory available: ${avail} MB"

# Failed service
failed=$(systemctl list-units --failed --no-legend | wc -l)
(( failed > 0 )) && { echo "⚠️  $failed failed unit:"; systemctl list-units --failed --no-legend; STATUS=1; }

# গুরুত্বপূর্ণ service
for svc in sshd ssh nginx; do
    systemctl list-unit-files "$svc.service" &>/dev/null || continue
    systemctl is-active --quiet "$svc" && echo "✅ $svc" || { echo "❌ $svc"; STATUS=1; }
done

exit $STATUS
```

### ২. CSV থেকে bulk user তৈরি

```bash
#!/usr/bin/env bash
set -euo pipefail
[[ $EUID -eq 0 ]] || { echo "root লাগবে"; exit 1; }
CSV=${1:?Usage: $0 users.csv}

while IFS=, read -r user fullname group; do
    [[ "$user" == "username" ]] && continue         # header বাদ
    getent group "$group" >/dev/null || groupadd "$group"
    if id "$user" &>/dev/null; then
        echo "skip: $user আগে থেকেই আছে"; continue
    fi
    useradd -m -c "$fullname" -G "$group" -s /bin/bash "$user"
    pass=$(openssl rand -base64 12)
    echo "$user:$pass" | chpasswd
    chage -d 0 "$user"                              # প্রথম login-এ বদলাতে হবে
    echo "created: $user / $pass"
done < "$CSV"
```

### ৩. Service watchdog (cron/timer থেকে)

```bash
#!/usr/bin/env bash
SVC=nginx
if ! systemctl is-active --quiet "$SVC"; then
    logger -t watchdog "$SVC down, restarting"
    systemctl restart "$SVC"
    sleep 3
    systemctl is-active --quiet "$SVC" || logger -p user.crit -t watchdog "$SVC restart FAILED"
fi
```

(আসলে systemd-এর `Restart=on-failure` এর জন্য যথেষ্ট, কিন্তু কৌশলটা শেখার মতো।)

---

## 23.9 কখন bash নয়?

| পরিস্থিতি | ভালো বিকল্প |
|---|---|
| ১০০+ লাইন, জটিল data structure | Python |
| JSON/YAML/API | Python বা `jq` |
| অনেক server-এ config management | Ansible (Module 24) |
| Idempotent infrastructure | Ansible, Terraform |

---

## ✅ Checkpoint

- [ ] `set -euo pipefail`, `bash -x`, ShellCheck
- [ ] Variable quoting, parameter expansion, special variable
- [ ] `[[ ]]` test, `case`, `for`/`while read`
- [ ] Function, `local`, `trap`, `mktemp`, `flock`
- [ ] Distro চিনে আলাদা কাজ করা script

## 🧪 Practice

1. Health check script-টা নিজের মতো বাড়ান: inode, load, NTP sync, শেষ ২৪ ঘণ্টার SSH ব্যর্থ login সংখ্যা যোগ করুন। দুই VM-এ চালান।
2. `users.csv` বানিয়ে bulk user script চালান, দ্বিতীয়বার চালালে কোনো ক্ষতি না হয় (idempotent) নিশ্চিত করুন।
3. একটা `install-web.sh` লিখুন যা distro চিনে nginx install করে, firewall (firewalld বা ufw) খোলে, service enable করে।
4. সব script-এ `shellcheck` চালিয়ে সব সতর্কতা ঠিক করুন।
5. Backup script-এ `flock` ও `trap` যোগ করে systemd timer দিয়ে চালান।

---

[⬅ পূর্ববর্তী: Troubleshooting Playbook](22-troubleshooting-playbook.md) | [Course home](README.md) | [পরবর্তী: Modern Admin Toolbox ➡](24-modern-admin-toolbox.md)
