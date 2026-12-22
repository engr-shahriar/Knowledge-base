# Module 03: Linux Administration (Server চালানোর দক্ষতা)

[⬅ পূর্ববর্তী: Linux-এর মূল কথা](02-linux-basics.md) | [Course home](README.md) | [পরবর্তী: Bash Scripting ➡](04-bash-scripting.md)

**Level:** Beginner · **সময়:** ৩ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 3.1 User, group ও `sudo`

Linux একসাথে অনেক মানুষ ও program চালায়, তাই কে কী করতে পারবে সেটা ঠিক করা জরুরি।

- **User** = একজন মানুষ বা একটা service (যেমন `nginx`, `postgres` নিজস্ব user হিসেবে চলে)
- **Group** = user-দের দল (যেমন `devs`, `docker`)
- **root** = সর্বশক্তিমান admin (UID 0)
- **`sudo`** = "superuser do": সাধারণ user হয়েও একটা command root ক্ষমতায় চালানো

**উপমা:** অফিসে root হলো মালিক যার কাছে সব চাবি আছে। `sudo` হলো ম্যানেজারের কাছ থেকে নির্দিষ্ট কাজের জন্য সাময়িক চাবি নেওয়া। সারাদিন মালিকের চাবি পকেটে নিয়ে ঘোরা (root হিসেবে login) বিপজ্জনক।

```bash
whoami                          # আমি কে?
id                              # আমার UID, GID ও সব group
sudo apt update                 # root ক্ষমতায় একটা command
sudo -i                         # root shell-এ ঢোকা (exit দিয়ে বের হোন) – কম ব্যবহার করুন

sudo adduser karim              # নতুন user (Ubuntu-তে interactive, password চাইবে)
sudo useradd -m -s /bin/bash karim   # সব distro-তে কাজ করে: -m = home বানাও, -s = shell
sudo passwd karim               # password set/বদল
sudo usermod -aG sudo karim     # karim-কে sudo group-এ যোগ (RHEL-এ group-টির নাম wheel)
sudo usermod -aG docker karim   # docker group-এ যোগ
sudo groupadd devs              # নতুন group
sudo deluser karim              # user মুছে ফেলা (RHEL: sudo userdel -r karim)
```

⚠️ `usermod -aG`-এ `-a` (append) **ভুলবেন না**। শুধু `-G` দিলে user-কে অন্য সব group থেকে বের করে দেয়। এটা আমি production-এ মানুষকে sudo হারাতে দেখেছি।

User-রা কোথায় লেখা থাকে: `/etc/passwd` (user list), `/etc/group` (group list), `/etc/shadow` (password-এর hash, শুধু root পড়তে পারে)।

---

## 3.2 Permission: কে পড়তে, লিখতে, চালাতে পারবে

```
-rwxr-xr--  1 rahim devs  deploy.sh
 │  │  │
 │  │  └── others (বাকি সবাই): r-- = শুধু পড়তে পারে
 │  └───── group (devs): r-x = পড়তে ও চালাতে পারে
 └──────── owner (rahim): rwx = পড়া, লেখা, চালানো সব
```

| অক্ষর | File-এ মানে | Folder-এ মানে | সংখ্যা |
|---|---|---|---|
| `r` (read) | পড়া | ভেতরের তালিকা দেখা | 4 |
| `w` (write) | বদলানো | ভেতরে file তৈরি/মোছা | 2 |
| `x` (execute) | Program হিসেবে চালানো | ভেতরে ঢোকা (`cd`) | 1 |

### সংখ্যায় permission (octal)

প্রতিটি দলের সংখ্যা যোগ করুন: `rwx` = 4+2+1 = **7**, `r-x` = 4+1 = **5**, `r--` = **4**।

| সংখ্যা | মানে | কখন ব্যবহার |
|---|---|---|
| `755` | মালিক সব, বাকিরা পড়া+চালানো | Script, folder |
| `644` | মালিক পড়া+লেখা, বাকিরা শুধু পড়া | সাধারণ file, config |
| `600` | শুধু মালিক পড়া+লেখা | SSH private key, secret |
| `700` | শুধু মালিক সব | `~/.ssh` folder |
| `777` | সবাই সব | ⚠️ প্রায় কখনোই না! |

```bash
chmod 755 deploy.sh          # সংখ্যায়
chmod +x deploy.sh           # সবাইকে execute যোগ
chmod u+x,g-w file           # u=user(owner), g=group, o=others; + যোগ, - বাদ
chmod -R 755 /var/www/site   # -R = folder-এর ভেতরে সব
sudo chown nginx:nginx /var/www/site -R   # মালিক:group বদলাও
```

**বাস্তব উদাহরণ:** SSH করতে গেলে error: `Permissions 0644 for 'id_rsa' are too open`। সমাধান:

```bash
chmod 600 ~/.ssh/id_ed25519
chmod 700 ~/.ssh
```

SSH নিরাপত্তার কারণে অন্যরা পড়তে পারে এমন private key ব্যবহার করতে অস্বীকার করে।

💡 **নিয়ম:** "Permission denied" পেলে `chmod 777` করবেন না। প্রথমে `ls -l` দিয়ে দেখুন মালিক কে, তারপর সঠিক মালিক (`chown`) বা ন্যূনতম permission দিন। একে বলে **principle of least privilege**।

---

## 3.3 Package management: software install করা

```bash
# Ubuntu / Debian
sudo apt update                 # কোন package-এর কোন version আছে তার তালিকা নতুন করো (কিছু install করে না)
sudo apt upgrade -y             # install করা সবকিছু update (-y = সব প্রশ্নে yes)
sudo apt install nginx git curl # install
sudo apt remove nginx           # সরাও
apt search redis                # খোঁজো
apt list --installed | grep nginx

# RHEL / Rocky / Amazon Linux
sudo dnf install nginx
sudo dnf update
sudo dnf remove nginx
```

💡 `apt update` আর `apt upgrade` আলাদা: **update** = দোকানের নতুন price list আনা, **upgrade** = আসলে নতুন জিনিস কেনা।

---

## 3.4 Process: কী চলছে, কে কত খাচ্ছে

প্রতিটি চলমান program একটি **process**, যার একটি নম্বর আছে: **PID**।

```bash
ps aux                       # সব process (a=সব user, u=বিস্তারিত, x=terminal ছাড়াগুলোও)
ps aux | grep nginx          # nginx-এর process খোঁজা
pgrep -a python              # নাম দিয়ে PID
top                          # জীবন্ত দৃশ্য (q দিয়ে বের হন, M = memory অনুযায়ী সাজাও, P = CPU)
htop                         # top-এর রঙিন, সহজ সংস্করণ (sudo apt install htop)
kill 1234                    # PID 1234-কে ভদ্রভাবে বন্ধ হতে বলো (SIGTERM)
kill -9 1234                 # জোর করে মেরে ফেলো (SIGKILL) – শেষ উপায়
pkill -f "python app.py"     # নাম মিলিয়ে বন্ধ
```

⚠️ `kill -9` program-কে পরিষ্কার করার (file save, connection বন্ধ) সুযোগ দেয় না। আগে সাধারণ `kill`, ১০ সেকেন্ড অপেক্ষা, তারপর দরকার হলে `-9`।

### Background-এ চালানো

```bash
python3 -m http.server 8000 &     # & = background-এ চালাও
jobs                              # background job তালিকা
fg %1                             # job 1-কে সামনে আনো
nohup ./long-task.sh > task.log 2>&1 &   # terminal বন্ধ হলেও চলতে থাকবে
```

---

## 3.5 System resource: CPU, memory, disk

```bash
uptime            # কতক্ষণ চলছে + load average (১, ৫, ১৫ মিনিটের গড় চাপ)
free -h           # memory (RAM): total, used, available
df -h             # disk কতটা ভরা (প্রতিটি partition)
du -sh /var/log/* # কোন folder কত জায়গা নিচ্ছে (-s = সারাংশ)
nproc             # কয়টা CPU core
lscpu             # CPU বিস্তারিত
lsblk             # disk ও partition-এর গাছ
```

**Load average পড়া:** ৪ core-এর machine-এ load `4.0` মানে CPU পুরো ব্যস্ত। `8.0` মানে কাজ জমে যাচ্ছে।

### বাস্তব সমস্যা: "Disk full!" (সবচেয়ে সাধারণ production incident)

```bash
df -h                                  # কোন partition 100%?  ধরুন / ভরা
sudo du -xh / --max-depth=1 2>/dev/null | sort -rh | head   # কোন folder বড়?
sudo du -sh /var/log/* | sort -rh | head                   # /var/log বড়? কোন log?
sudo journalctl --vacuum-size=500M     # systemd-এর পুরনো log কমিয়ে ৫০০MB রাখো
sudo truncate -s 0 /var/log/myapp/huge.log   # চলমান app-এর log খালি করো (rm না করে)
```

💡 চলমান program যে log file-এ লিখছে সেটা `rm` করলে disk জায়গা ফেরত আসে না (program তখনো file-টা ধরে রাখে)। তাই `truncate` ব্যবহার করুন। দীর্ঘমেয়াদি সমাধান হলো **logrotate**।

---

## 3.6 systemd: service চালানো, বন্ধ করা, boot-এ চালু রাখা

আধুনিক প্রায় সব Linux-এ **systemd** হলো প্রথম process (PID 1), যে বাকি সব service চালায়। আর এটা নিয়ন্ত্রণ করার command হলো **`systemctl`**।

```bash
sudo systemctl status nginx      # চলছে কিনা, শেষ log লাইন
sudo systemctl start nginx       # চালু করো
sudo systemctl stop nginx        # বন্ধ করো
sudo systemctl restart nginx     # বন্ধ করে আবার চালু
sudo systemctl reload nginx      # config আবার পড়ো, connection না কেটে (সমর্থন করলে)
sudo systemctl enable nginx      # boot-এ নিজে চালু হবে
sudo systemctl enable --now nginx   # enable + এখনই start
sudo systemctl disable nginx
systemctl list-units --type=service --state=failed   # কোন service fail করেছে?
```

### নিজের app-কে service বানানো (খুব দরকারি)

ধরুন আপনার একটা Python web app আছে `/opt/myapp/app.py`। চাই এটা boot-এ চালু হোক আর crash করলে নিজে restart হোক।

`/etc/systemd/system/myapp.service` file বানান:

```ini
[Unit]
Description=My Shop Web App
After=network.target            # network চালু হওয়ার পরে শুরু করো

[Service]
User=myapp                      # root হিসেবে না চালিয়ে নিজস্ব user
WorkingDirectory=/opt/myapp
ExecStart=/usr/bin/python3 /opt/myapp/app.py
Restart=always                  # crash করলে নিজে আবার চালু
RestartSec=5                    # ৫ সেকেন্ড অপেক্ষা করে
Environment=PORT=8080

[Install]
WantedBy=multi-user.target      # সাধারণ boot-এ চালু হবে
```

তারপর:

```bash
sudo systemctl daemon-reload        # systemd-কে নতুন file-এর কথা জানাও
sudo systemctl enable --now myapp
sudo systemctl status myapp
```

---

## 3.7 Log পড়া: `journalctl` ও `/var/log`

```bash
journalctl -u nginx                 # -u = unit: শুধু nginx-এর log
journalctl -u myapp -f              # follow (tail -f এর মতো)
journalctl -u myapp --since "1 hour ago"
journalctl -p err -b                # -p err = শুধু error, -b = এই boot থেকে
journalctl --disk-usage             # log কত জায়গা নিচ্ছে
```

| File | কী থাকে |
|---|---|
| `/var/log/syslog` (Ubuntu) বা `/var/log/messages` (RHEL) | সাধারণ system log |
| `/var/log/auth.log` (Ubuntu) বা `/var/log/secure` (RHEL) | Login, sudo, SSH চেষ্টা |
| `/var/log/nginx/` | Nginx-এর access ও error log |
| `/var/log/dmesg` বা `dmesg` command | Kernel ও hardware বার্তা |

**উদাহরণ:** কেউ কি SSH দিয়ে ঢোকার চেষ্টা করছে?

```bash
sudo grep "Failed password" /var/log/auth.log | tail
```

---

## 3.8 Cron: নির্দিষ্ট সময়ে কাজ চালানো

```bash
crontab -e      # নিজের cron schedule edit
crontab -l      # তালিকা দেখাও
```

Format: `মিনিট ঘণ্টা দিন মাস সপ্তাহের-দিন command`

```
# ┌─ মিনিট (0-59)
# │ ┌─ ঘণ্টা (0-23)
# │ │ ┌─ মাসের দিন (1-31)
# │ │ │ ┌─ মাস (1-12)
# │ │ │ │ ┌─ সপ্তাহের দিন (0-7, 0 ও 7 = রবিবার)
  0 2 * * *   /opt/scripts/backup.sh >> /var/log/backup.log 2>&1    # প্রতিদিন রাত ২টায়
*/5 * * * *   /opt/scripts/health-check.sh                         # প্রতি ৫ মিনিটে
  0 9 * * 1   /opt/scripts/weekly-report.sh                        # প্রতি সোমবার সকাল ৯টায়
```

💡 সময়ের হিসাব মেলাতে [crontab.guru](https://crontab.guru) সাইটে লিখে দেখে নিন। Cron script-এ সবসময় **পূর্ণ path** দিন, কারণ cron-এর PATH খুব ছোট।

---

## 3.9 SSH: দূরের server-এ নিরাপদে ঢোকা

```bash
ssh rahim@203.0.113.10                  # user@server-ip
ssh -i ~/.ssh/aws-key.pem ubuntu@ec2-ip  # -i = নির্দিষ্ট key file দিয়ে
ssh -p 2222 rahim@server                # ভিন্ন port
```

### Password-এর বদলে key (সবসময় এটা করুন)

```bash
ssh-keygen -t ed25519 -C "rahim@laptop"     # key জোড়া বানাও (-t = ধরন, -C = মন্তব্য)
ssh-copy-id rahim@203.0.113.10              # public key server-এ পাঠাও
ssh rahim@203.0.113.10                       # এখন password ছাড়াই ঢুকবে
```

এটা তৈরি করে দুটো file: `~/.ssh/id_ed25519` (**private**, কাউকে দেবেন না) আর `~/.ssh/id_ed25519.pub` (**public**, server-এ রাখা হয়)। উপমা: public key হলো তালা (যেকোনো দরজায় লাগানো যায়), private key হলো চাবি (শুধু আপনার পকেটে)।

### `~/.ssh/config`: লম্বা command মনে রাখার দরকার নেই

```
Host web1
    HostName 203.0.113.10
    User ubuntu
    IdentityFile ~/.ssh/aws-key.pem
```

এখন শুধু `ssh web1` লিখলেই হবে।

### File পাঠানো

```bash
scp app.tar.gz web1:/tmp/              # local → server
scp web1:/var/log/app.log ./           # server → local
rsync -avz ./site/ web1:/var/www/site/ # শুধু পরিবর্তিত অংশ পাঠায় (deploy-এর জন্য দারুণ)
```

`rsync` flag: `-a` = archive (permission, সময় সব রাখো), `-v` = verbose, `-z` = compress।

### Server hardening: SSH নিরাপদ করা

`/etc/ssh/sshd_config`-এ:

```
PermitRootLogin no            # root সরাসরি ঢুকতে পারবে না
PasswordAuthentication no     # শুধু key, password না
```

তারপর `sudo systemctl restart ssh` (RHEL-এ `sshd`)। ⚠️ **এটা করার আগে নিশ্চিত হোন key দিয়ে login কাজ করছে**, আর একটা পুরনো session খোলা রাখুন। নাহলে নিজেকেই বাইরে তালা দিয়ে দেবেন।

---

## 3.10 Firewall ও environment variable

```bash
sudo ufw allow OpenSSH     # Ubuntu-র সহজ firewall: SSH খোলা রাখো (আগে এটা!)
sudo ufw allow 80,443/tcp  # web
sudo ufw enable
sudo ufw status numbered
# RHEL: sudo firewall-cmd --add-service=http --permanent && sudo firewall-cmd --reload
```

**Environment variable** = program-কে বাইরে থেকে তথ্য দেওয়ার উপায় (DevOps-এ সবখানে ব্যবহার হয়)।

```bash
echo $HOME $USER $PATH
export APP_ENV=production       # এই session-এ variable set
env | grep APP                  # দেখো
echo 'export APP_ENV=production' >> ~/.bashrc   # স্থায়ী করো
source ~/.bashrc                # এখনই নতুন করে পড়ো
```

**`PATH`** হলো folder-এর তালিকা যেখানে shell command খোঁজে। `command not found` পেলে প্রায়ই PATH-এ সেই folder নেই।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] User ও group তৈরি করে sudo দিতে
- [ ] `rwxr-xr--` পড়ে বুঝতে ও `chmod`/`chown` দিয়ে ঠিক permission দিতে
- [ ] apt/dnf দিয়ে software install ও update করতে
- [ ] Process খুঁজে নিরাপদে বন্ধ করতে
- [ ] Disk full সমস্যা খুঁজে সমাধান করতে
- [ ] নিজের app-এর জন্য systemd service বানাতে ও `journalctl` দিয়ে log পড়তে
- [ ] Cron দিয়ে কাজ schedule করতে
- [ ] SSH key বানিয়ে password ছাড়া server-এ ঢুকতে ও hardening করতে

## 🧪 Practice

1. `deployer` নামে একটা user বানান, তাকে `sudo` group-এ যোগ করুন, `su - deployer` দিয়ে তার হয়ে `sudo whoami` চালান (উত্তর হবে `root`)।
2. `~/lab/secret.txt` বানিয়ে এমন permission দিন যাতে শুধু আপনি পড়তে-লিখতে পারেন। `ls -l` দিয়ে যাচাই করুন (`-rw-------`)।
3. `nginx` install করুন, `systemctl status` দেখুন, `curl -I localhost` দিয়ে `200 OK` পান, তারপর stop করে আবার curl করুন। কী error আসে?
4. `python3 -m http.server 9000` চালানো একটা systemd service `demo-web` বানান, `Restart=always` দিয়ে। `sudo kill <PID>` করে দেখুন ৫ সেকেন্ড পরে নিজে নিজে আবার চালু হয় কিনা।
5. প্রতি মিনিটে `date >> ~/lab/cron-test.log` চালানোর cron job বানান। ৩ মিনিট পর file দেখুন, তারপর job মুছে ফেলুন।

---

[⬅ পূর্ববর্তী: Linux-এর মূল কথা](02-linux-basics.md) | [Course home](README.md) | [পরবর্তী: Bash Scripting ➡](04-bash-scripting.md)
