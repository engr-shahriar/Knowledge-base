# Module 19: SSH, Remote Administration, File Transfer ও Backup

[⬅ পূর্ববর্তী: nftables, firewalld, ufw](18-nftables-firewalld-ufw.md) | [Course home](README.md) | [পরবর্তী: Security Hardening ➡](20-security-hardening.md)

**Level:** Intermediate → Advanced · **সময়:** ৩–৪ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 19.1 SSH মৌলিক

**SSH (Secure Shell)** = network দিয়ে encrypted ভাবে অন্য machine-এ command চালানো। Port 22।

```
ssh  -p 2222  -i ~/.ssh/id_ed25519  rahim@192.168.56.10
      │         │                     │     └─ server
      │         │                     └─ remote user
      │         └─ কোন private key
      └─ port (default 22)
```

| Service নাম | 🟠 Ubuntu/Debian: `ssh` | 🔴 RHEL: `sshd` |
|---|---|---|
| Package | `openssh-server` | `openssh-server` |
| Server config | `/etc/ssh/sshd_config` + `/etc/ssh/sshd_config.d/*.conf` | একই |

প্রথম connect-এ "fingerprint" জিজ্ঞেস করবে: server-এর পরিচয় `~/.ssh/known_hosts`-এ save হয়। পরে fingerprint বদলালে বড় সতর্কতা দেখাবে (server বদলেছে বা কেউ মাঝে বসেছে)। নিশ্চিত হয়ে পুরনোটা মুছুন: `ssh-keygen -R 192.168.56.10`।

---

## 19.2 Key-based authentication ⭐

Password-এর চেয়ে অনেক নিরাপদ ও সুবিধাজনক।

**উপমা:** Public key = তালা (যত খুশি server-এ লাগান)। Private key = চাবি (শুধু আপনার কাছে, কখনো কাউকে দেবেন না)।

```bash
# ১. Key বানাও (আপনার নিজের PC-তে)
ssh-keygen -t ed25519 -C "rahim@laptop"
#           │          └─ comment
#           └─ type: ed25519 = আধুনিক, ছোট, দ্রুত (পুরনো system-এর জন্য: -t rsa -b 4096)
# passphrase দিন! (key চুরি হলেও রক্ষা)

ls ~/.ssh/
# id_ed25519      ← private (permission 600) 🔒
# id_ed25519.pub  ← public

# ২. Server-এ public key পাঠাও
ssh-copy-id rahim@192.168.56.10
# (হাতে করলে: server-এর ~/.ssh/authorized_keys-এ .pub-এর লাইন যোগ)

# ৩. এখন password ছাড়াই
ssh rahim@192.168.56.10
```

### Permission (না মিললে key কাজ করবে না!)

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
```

🔴 RHEL-এ SELinux: home অন্য জায়গায় থাকলে `restorecon -Rv ~/.ssh`।

### ssh-agent: passphrase বারবার না দিতে

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
ssh-add -l
```

---

## 19.3 `~/.ssh/config`: জীবন সহজ করুন ⭐

```
Host web01
    HostName 192.168.56.10
    User rahim
    Port 2222
    IdentityFile ~/.ssh/id_ed25519

Host db-*
    User dbadmin
    ProxyJump bastion            # bastion হয়ে যাও

Host bastion
    HostName bastion.example.com
    User rahim

Host *
    ServerAliveInterval 60       # connection জীবিত রাখো
    AddKeysToAgent yes
```

এখন শুধু: `ssh web01`, `scp file web01:/tmp/`, `ssh db-prod1`।

---

## 19.4 SSH server hardening ⭐

Distro-র মূল file না ছুঁয়ে drop-in বানান: `/etc/ssh/sshd_config.d/99-hardening.conf`

```
Port 2222                          # (ঐচ্ছিক) bot-এর শব্দ কমায়, নিরাপত্তা নয়
PermitRootLogin no                 # ⭐ root সরাসরি নয়
PasswordAuthentication no          # ⭐ শুধু key (আগে key কাজ করছে নিশ্চিত করুন!)
KbdInteractiveAuthentication no
PubkeyAuthentication yes
AllowUsers rahim sara              # শুধু এরা (বা AllowGroups sshusers)
MaxAuthTries 3
LoginGraceTime 30
ClientAliveInterval 300
ClientAliveCountMax 2
X11Forwarding no
AllowTcpForwarding no              # tunnel দরকার না হলে
```

```bash
sudo sshd -t                       # ⭐ syntax পরীক্ষা (ভুল থাকলে restart করবেন না!)
sudo sshd -T | grep -i permitroot  # কার্যকর মান দেখো
sudo systemctl reload sshd         # 🔴  (🟠 ssh)
```

⚠️ **Golden rule:** পুরনো SSH session খোলা রেখে **নতুন terminal থেকে** login পরীক্ষা করুন। কাজ না করলে পুরনো session দিয়ে ঠিক করুন।

### Port বদলালে

```bash
# 🔴 RHEL: SELinux ও firewalld দুটোকেই জানাতে হবে
sudo semanage port -a -t ssh_port_t -p tcp 2222
sudo firewall-cmd --permanent --add-port=2222/tcp && sudo firewall-cmd --reload

# 🟠 Ubuntu 22.10+: ssh socket-activated হতে পারে → port systemd socket-এ
sudo systemctl daemon-reload && sudo systemctl restart ssh.socket
sudo ufw allow 2222/tcp
```

---

## 19.5 SSH tunnel (port forwarding)

| ধরন | Command | ব্যবহার |
|---|---|---|
| **Local** `-L` | `ssh -L 5433:localhost:5432 web01` | Server-এর শুধু-local DB আপনার PC-র 5433-এ |
| **Remote** `-R` | `ssh -R 8080:localhost:3000 web01` | আপনার PC-র app server-এর 8080-এ দেখাও |
| **Dynamic** `-D` | `ssh -D 1080 web01` | SOCKS proxy |
| **Jump** `-J` | `ssh -J bastion db01` | bastion হয়ে ভেতরের server-এ |

`-N` = command চালাবে না (শুধু tunnel), `-f` = background।

```bash
ssh -fN -L 5433:10.0.1.20:5432 bastion    # bastion হয়ে ভেতরের DB-তে পৌঁছাও
psql -h localhost -p 5433 -U app
```

---

## 19.6 File transfer: scp, sftp, rsync

```bash
scp file.txt web01:/tmp/                  # পাঠাও
scp web01:/var/log/app.log .              # আনো
scp -r ./site web01:/var/www/             # folder
scp -P 2222 file user@host:/path          # ⚠️ scp-তে বড় হাতের -P = port
sftp web01                                # interactive (put, get, ls, cd)
```

> নতুন OpenSSH-এ `scp` ভেতরে SFTP protocol ব্যবহার করে। বড়/বারবার transfer-এ **rsync** সেরা।

### rsync ⭐ (admin-এর প্রিয়)

শুধু পরিবর্তিত অংশ পাঠায়, বাধা পেলে আবার চালালে যেখানে থেমেছিল সেখান থেকে।

```
rsync  -avzP  --delete  --exclude='*.log'  /var/www/  web02:/var/www/
         ││││     │            │             │          └─ গন্তব্য
         ││││     │            │             └─ উৎস (শেষে / = ভেতরের জিনিস; / না দিলে folder-টাই)
         ││││     │            └─ বাদ দাও
         ││││     └─ উৎসে নেই এমন file গন্তব্য থেকে মুছো (হুবহু mirror) ⚠️
         │││└─ -P = progress + আংশিক file রাখো
         ││└─ -z = পাঠানোর সময় compress
         │└─ -v = verbose
         └─ -a = archive: permission, owner, সময়, symlink রাখো, recursive
```

⚠️ **Trailing slash-এর পার্থক্য:**
- `rsync -a src/ dst/` → src-এর **ভেতরের** জিনিস dst-এ
- `rsync -a src dst/` → dst-এর ভেতরে `src` folder তৈরি হবে

```bash
rsync -avn --delete src/ dst/            # ⭐ -n = dry-run: কী হবে দেখাও, কিছু করো না
rsync -av -e "ssh -p 2222" src/ web01:/backup/
rsync -aHAX src/ dst/                    # hard link, ACL, xattr (SELinux label) সহ — পূর্ণ system copy
rsync -av --bwlimit=10m src/ dst/        # bandwidth সীমা
```

---

## 19.7 Backup কৌশল

### 3-2-1 নিয়ম ⭐

- **3** কপি ডেটা
- **2** ভিন্ন মাধ্যমে
- **1** কপি অন্য জায়গায় (offsite/cloud)

আর: **যে backup restore পরীক্ষা করা হয়নি, সেটা backup নয়।**

### কী backup করবেন?

| কী | কোথায় |
|---|---|
| Config | `/etc` |
| User data | `/home`, `/srv`, `/var/www` |
| Database | dump করে (`mysqldump`, `pg_dump`) — চলমান DB-র file সরাসরি copy নয় |
| Package তালিকা | `dpkg --get-selections` / `rpm -qa` |
| Cron, systemd unit | `/var/spool/cron`, `/etc/systemd/system` |

### সহজ backup script

```bash
#!/bin/bash
set -euo pipefail
DEST=/backup/$(hostname)
DATE=$(date +%F)
mkdir -p "$DEST"

tar -czf "$DEST/etc-$DATE.tar.gz" /etc
pg_dump -U postgres appdb | gzip > "$DEST/appdb-$DATE.sql.gz"
rsync -a --delete /var/www/ "$DEST/www/"

# ১৪ দিনের পুরনো মুছো
find "$DEST" -name "*.gz" -mtime +14 -delete

# Offsite
rsync -az "$DEST/" backup@offsite.example.com:/backups/$(hostname)/
```

### আধুনিক backup tool

| Tool | বৈশিষ্ট্য |
|---|---|
| **restic** ⭐ | encrypted, deduplicated, S3/B2/SFTP-তে, snapshot | 
| **BorgBackup** | encrypted, deduplicated, খুব দক্ষ |
| **rsnapshot** | rsync + hard link দিয়ে সময়ভিত্তিক snapshot |
| **Bacula / Bareos** | enterprise, কেন্দ্রীয় |
| **Timeshift** | desktop system snapshot |

```bash
# restic উদাহরণ
restic -r sftp:backup@nas:/restic init
restic -r sftp:backup@nas:/restic backup /etc /srv
restic -r sftp:backup@nas:/restic snapshots
restic -r sftp:backup@nas:/restic restore latest --target /tmp/restore
restic -r ... forget --keep-daily 7 --keep-weekly 4 --prune
```

---

## 19.8 অনেক server-এ একসাথে কাজ

```bash
for h in web01 web02 web03; do ssh "$h" 'hostname; uptime'; done
pssh -h hosts.txt -i 'df -h /'          # parallel-ssh
```

বড় পরিসরে: **Ansible** (Module 24)।

---

## 19.9 সময় সঠিক রাখা: chrony

Log মেলানো, TLS certificate, Kerberos/AD — সবকিছুর জন্য সঠিক সময় জরুরি।

```bash
timedatectl                                  # সময়, timezone, NTP sync হয়েছে কিনা
sudo timedatectl set-timezone Asia/Dhaka
chronyc sources -v                           # কোন NTP server থেকে সময় নিচ্ছে
chronyc tracking                             # কতটা পার্থক্য
```

| | 🔴 RHEL | 🟠 Ubuntu |
|---|---|---|
| Default | `chronyd` (`/etc/chrony.conf`) | `systemd-timesyncd` (সরল) বা chrony (`/etc/chrony/chrony.conf`) |

---

## ✅ Checkpoint

- [ ] ed25519 key বানিয়ে `ssh-copy-id`, permission ঠিক রাখা
- [ ] `~/.ssh/config` দিয়ে alias ও ProxyJump
- [ ] sshd hardening drop-in + `sshd -t` + নতুন session-এ পরীক্ষা
- [ ] RHEL-এ SSH port বদলাতে SELinux ও firewalld
- [ ] `-L`, `-R`, `-J` tunnel
- [ ] rsync-এর `-a`, `--delete`, `-n`, trailing slash
- [ ] 3-2-1 backup ও restore পরীক্ষা

## 🧪 Practice

1. আপনার PC থেকে দুই VM-এ key-based login চালু করুন, `~/.ssh/config`-এ alias দিন।
2. Rocky VM-এ SSH port 2222 করুন (SELinux + firewalld সহ), password login বন্ধ করুন, root login বন্ধ।
3. Ubuntu VM-কে bastion বানিয়ে Rocky VM-এ `ssh -J` দিয়ে যান।
4. Rocky VM-এ শুধু `127.0.0.1`-এ শোনা একটা service-এ local tunnel দিয়ে আপনার PC থেকে পৌঁছান।
5. Backup script বানিয়ে systemd timer দিয়ে প্রতিদিন চালান, তারপর অন্য folder-এ **restore** করে যাচাই করুন।
6. `rsync -avn --delete` দিয়ে dry-run-এর অভ্যাস করুন।

---

[⬅ পূর্ববর্তী: nftables, firewalld, ufw](18-nftables-firewalld-ufw.md) | [Course home](README.md) | [পরবর্তী: Security Hardening ➡](20-security-hardening.md)
