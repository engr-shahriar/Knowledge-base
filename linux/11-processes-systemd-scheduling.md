# Module 11: Process, systemd, journalctl ও Scheduling

[⬅ পূর্ববর্তী: Package Management](10-package-management.md) | [Course home](README.md) | [পরবর্তী: Boot, GRUB ও Kernel ➡](12-boot-grub-kernel-rescue.md)

**Level:** Intermediate · **সময়:** ৩–৪ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 11.1 Process কী?

**Program** = disk-এ রাখা রেসিপি বই। **Process** = সেই রেসিপি দিয়ে এখন চলমান রান্না। প্রতিটা process-এর আছে:

| তথ্য | মানে |
|---|---|
| **PID** | Process ID (অনন্য নম্বর) |
| **PPID** | Parent-এর PID (কে চালিয়েছে) |
| **User** | কার নামে চলছে |
| **State** | R running, S sleeping, D disk-এর অপেক্ষায় (uninterruptible), Z zombie, T stopped |
| **Nice** | priority (-20 সর্বোচ্চ থেকে 19 সর্বনিম্ন) |

PID 1 = **systemd**, সব process-এর আদি পিতা।

---

## 11.2 Process দেখা

### `ps`

```bash
ps aux                  # সব process (BSD style)
#  │││
#  ││└─ x = terminal ছাড়া process-ও
#  │└─ u = user-বান্ধব column
#  └─ a = সব user-এর
ps -ef                  # সব process (UNIX style, PPID দেখায়)
ps -ef --forest         # গাছ আকারে (parent-child)
ps aux --sort=-%cpu | head    # সবচেয়ে বেশি CPU
ps aux --sort=-%mem | head    # সবচেয়ে বেশি RAM
ps -o pid,ppid,user,%cpu,%mem,stat,cmd -p 1234   # নিজের পছন্দের column
pstree -p               # সুন্দর গাছ
pgrep -a nginx          # নাম দিয়ে PID খোঁজো
pidof sshd
```

`ps aux` column: `USER PID %CPU %MEM VSZ RSS TTY STAT START TIME COMMAND`। **RSS** = আসলে কত RAM ব্যবহার করছে (KB)।

### `top` (লাইভ)

| Key | কাজ |
|---|---|
| `P` / `M` | CPU / memory অনুযায়ী সাজাও |
| `1` | প্রতিটা CPU core আলাদা |
| `k` | process মারো (PID দিয়ে) |
| `r` | renice |
| `c` | পুরো command দেখাও |
| `u` | নির্দিষ্ট user |
| `q` | বের হও |

উপরের সারাংশ পড়া:

```
load average: 0.52, 0.80, 1.10      ← ১, ৫, ১৫ মিনিটের গড় (CPU core-এর সংখ্যার সাথে তুলনা করুন)
%Cpu(s): 5.0 us, 2.0 sy, 0.0 ni, 92.0 id, 1.0 wa, 0.0 st
           │       │                │        │        └─ steal: VM-এ hypervisor CPU নিয়ে নিচ্ছে
           │       │                │        └─ iowait: disk-এর অপেক্ষা ⭐
           │       │                └─ idle
           │       └─ system (kernel)
           └─ user program
```

💡 4-core machine-এ load 4.0 = পুরো ব্যস্ত; 8.0 = সারি দ্বিগুণ লম্বা। আধুনিক বিকল্প: `htop`, `btop` (Module 24)।

---

## 11.3 Signal ও `kill`

| Signal | নম্বর | মানে |
|---|---|---|
| `SIGTERM` | 15 | ভদ্রভাবে "বন্ধ হও" (default) — process পরিষ্কার করে বন্ধ হয় |
| `SIGKILL` | 9 | জোর করে মেরে ফেলো, process কিছুই করতে পারে না (শেষ উপায়) |
| `SIGHUP` | 1 | "config আবার পড়ো" (অনেক daemon-এ reload) |
| `SIGINT` | 2 | Ctrl+C |
| `SIGSTOP` / `SIGCONT` | 19 / 18 | থামাও / আবার চালাও |

```bash
kill 1234              # SIGTERM
kill -9 1234           # SIGKILL
kill -HUP $(pidof nginx)   # reload
pkill -u sara          # sara-র সব process
pkill -f "python app.py"   # পুরো command line মিলিয়ে
killall nginx          # নাম দিয়ে
```

💡 **নিয়ম:** আগে `kill` (15), কয়েক সেকেন্ড অপেক্ষা, তারপর `kill -9`। সরাসরি `-9` দিলে অসম্পূর্ণ file, lock রয়ে যেতে পারে।

**Zombie (Z)** = মারা গেছে কিন্তু parent খোঁজ নেয়নি। Zombie মারা যায় না; parent-কে ঠিক করতে বা restart করতে হয়। **D state** অনেক = disk/NFS সমস্যা।

---

## 11.4 Foreground, background, nice

```bash
long_task &            # background-এ চালাও
jobs                   # background job তালিকা
fg %1                  # সামনে আনো
Ctrl+Z, তারপর bg       # চলমানটা থামিয়ে background-এ পাঠাও
nohup ./script.sh > out.log 2>&1 &    # logout করলেও চলবে
nice -n 10 tar czf big.tgz /data      # কম priority-তে চালাও
sudo renice -n 5 -p 1234              # চলমান process-এর priority বদলাও
ionice -c3 rsync ...                  # disk-এর জন্য idle priority
```

💡 দীর্ঘ কাজের জন্য `nohup`-এর চেয়ে ভালো `tmux` (Module 24) বা `systemd-run`।

---

## 11.5 systemd: আধুনিক Linux-এর হৃদয়

systemd হলো **init system ও service manager**: boot-এ সব চালু করে, service দেখাশোনা করে, crash হলে restart করে, log রাখে (journald), সময় মেলায় (timesyncd), DNS (resolved) ইত্যাদি।

**Unit** = systemd যা কিছু সামলায়:

| Unit type | কাজ | উদাহরণ |
|---|---|---|
| `.service` | daemon/program | `nginx.service` |
| `.socket` | socket activation | `sshd.socket` |
| `.timer` | নির্দিষ্ট সময়ে চালানো (cron-এর বিকল্প) | `logrotate.timer` |
| `.target` | unit-এর দল (পুরনো runlevel) | `multi-user.target` |
| `.mount` | mount point | `home.mount` |
| `.path` | file বদলালে চালাও | — |

### `systemctl` — পূর্ণ cheat-sheet

```
sudo  systemctl  restart  nginx.service
                   │        └─ unit (.service লেখা ঐচ্ছিক)
                   └─ action
```

| Command | কাজ |
|---|---|
| `systemctl status nginx` | অবস্থা + শেষ log লাইন ⭐ |
| `systemctl start / stop nginx` | এখন চালু / বন্ধ |
| `systemctl restart nginx` | বন্ধ করে চালু (connection কাটে) |
| `systemctl reload nginx` | config আবার পড়ো (connection না কেটে) ⭐ |
| `systemctl enable nginx` | boot-এ স্বয়ংক্রিয় চালু |
| `systemctl enable --now nginx` | enable + এখনই start ⭐ |
| `systemctl disable nginx` | boot-এ চালু হবে না |
| `systemctl mask nginx` | কোনোভাবেই চালু করা যাবে না (`/dev/null`-এ link) |
| `systemctl is-active / is-enabled nginx` | script-এ পরীক্ষা |
| `systemctl list-units --type=service` | চলমান service |
| `systemctl list-units --failed` | ⭐ ব্যর্থ unit (troubleshoot-এ প্রথম কাজ) |
| `systemctl list-unit-files --state=enabled` | boot-এ কী কী চালু হয় |
| `systemctl cat nginx` | unit file দেখাও |
| `systemctl edit nginx` | override বানাও (মূল file না ছুঁয়ে) ⭐ |
| `systemctl daemon-reload` | unit file বদলানোর পরে systemd-কে জানাও |
| `systemctl list-dependencies nginx` | dependency গাছ |
| `systemctl reboot / poweroff` | — |
| `systemctl get-default` / `set-default multi-user.target` | default target |

### `status` output পড়া

```
● nginx.service - A high performance web server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: disabled)
                         └─ unit file কোথায়                └─ boot-এ চালু হবে
     Active: active (running) since Sat 2026-12-21 10:00:01; 2h ago
   Main PID: 1234 (nginx)
     Memory: 8.5M
     CGroup: /system.slice/nginx.service
             ├─1234 "nginx: master process"
             └─1235 "nginx: worker process"
```

`Active: failed` দেখলে নিচের log লাইন পড়ুন, তারপর `journalctl -u nginx`।

### Service নামের পার্থক্য

| Service | 🟠 Debian/Ubuntu | 🔴 RHEL |
|---|---|---|
| SSH | `ssh` | `sshd` |
| Apache | `apache2` | `httpd` |
| Cron | `cron` | `crond` |
| Firewall | `ufw` | `firewalld` |
| Network | `systemd-networkd` (netplan) / NetworkManager | `NetworkManager` |
| Time | `systemd-timesyncd` / chrony | `chronyd` |

---

## 11.6 নিজের service বানানো

`/etc/systemd/system/myapp.service`:

```ini
[Unit]
Description=My Python API
After=network-online.target      # network চালু হওয়ার পরে
Wants=network-online.target

[Service]
Type=simple
User=myapp                       # root নয়! ⭐
Group=myapp
WorkingDirectory=/opt/myapp
EnvironmentFile=/etc/myapp/env   # KEY=value file
ExecStart=/opt/myapp/venv/bin/python app.py
Restart=on-failure               # crash হলে আবার চালাও
RestartSec=5
# Hardening (expert)
NoNewPrivileges=true
ProtectSystem=strict
ReadWritePaths=/var/lib/myapp
PrivateTmp=true

[Install]
WantedBy=multi-user.target       # enable করলে কোন target-এ যুক্ত হবে
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now myapp
systemctl status myapp
```

| Unit file-এর জায়গা | কার |
|---|---|
| `/usr/lib/systemd/system/` (Debian-এ `/lib/systemd/system/`ও) | package-এর দেওয়া — **হাত দেবেন না** |
| `/etc/systemd/system/` | admin-এর — এখানে লিখুন, এটা অগ্রাধিকার পায় |
| `/etc/systemd/system/nginx.service.d/override.conf` | `systemctl edit`-এর বানানো override |

💡 `systemd-analyze security myapp` — service কতটা hardened, ০–১০ score দেয়।

---

## 11.7 journalctl: systemd-এর log

```bash
journalctl -u nginx              # nginx-এর সব log
journalctl -u nginx -f           # লাইভ (tail -f)
journalctl -u nginx --since "1 hour ago"
journalctl --since "2026-12-21 09:00" --until "2026-12-21 10:00"
journalctl -b                    # এই boot-এর log
journalctl -b -1                 # আগের boot (crash-এর পরে ⭐) — persistent storage লাগে
journalctl -p err -b             # শুধু error ও তার চেয়ে গুরুতর (emerg..err)
journalctl -k                    # kernel message (dmesg-এর মতো)
journalctl -xe                   # শেষ দিক, ব্যাখ্যা সহ
journalctl -u ssh -g "Failed"    # grep
journalctl -o json-pretty -n 1   # JSON format
journalctl --disk-usage
sudo journalctl --vacuum-time=7d # ৭ দিনের পুরনো মুছো
```

| Option | মানে |
|---|---|
| `-u` | unit |
| `-f` | follow |
| `-b` | boot |
| `-p` | priority (0 emerg … 3 err, 4 warning … 7 debug) |
| `-n 50` | শেষ ৫০ লাইন |
| `-r` | উল্টো (নতুন আগে) |
| `--no-pager` | script-এ |

**Persistent journal:** কিছু distro-তে journal শুধু RAM-এ (`/run/log/journal`), reboot-এ হারায়। স্থায়ী করতে: `sudo mkdir -p /var/log/journal && sudo systemctl restart systemd-journald` (বা `/etc/systemd/journald.conf`-এ `Storage=persistent`)।

---

## 11.8 Scheduling: cron ও systemd timer

### cron

```bash
crontab -e          # নিজের crontab edit
crontab -l          # দেখো
sudo crontab -u sara -l
```

```
*  *  *  *  *   command
│  │  │  │  └─ সপ্তাহের দিন (0-7, 0 ও 7 = রবিবার)
│  │  │  └──── মাস (1-12)
│  │  └─────── মাসের তারিখ (1-31)
│  └────────── ঘণ্টা (0-23)
└───────────── মিনিট (0-59)
```

| উদাহরণ | কখন |
|---|---|
| `0 2 * * *` | প্রতিদিন রাত ২টায় |
| `*/15 * * * *` | প্রতি ১৫ মিনিটে |
| `0 9-17 * * 1-5` | সোম-শুক্র, ৯টা থেকে ৫টা প্রতি ঘণ্টায় |
| `30 3 1 * *` | প্রতি মাসের ১ তারিখ ৩:৩০ |
| `@reboot` | boot-এর পরে একবার |
| `@daily`, `@weekly` | শর্টকাট |

```
0 2 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1
```

⚠️ cron-এ `PATH` খুব ছোট: সবসময় **পূর্ণ path** দিন আর output log-এ পাঠান। crontab-এ `%` বিশেষ চিহ্ন, `date +%F` লিখতে `\%` লাগে।

System-wide: `/etc/crontab`, `/etc/cron.d/` (এখানে user field থাকে), `/etc/cron.daily/` ইত্যাদি। সাহায্য: crontab.guru।

### systemd timer (আধুনিক পছন্দ)

সুবিধা: journal-এ log, missed run পরে চালানো (`Persistent=true`), dependency, random delay।

`/etc/systemd/system/backup.service`:

```ini
[Unit]
Description=Nightly backup
[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup.sh
```

`/etc/systemd/system/backup.timer`:

```ini
[Unit]
Description=Run backup daily at 2am
[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true            # machine বন্ধ ছিল? চালু হলে চালাও
RandomizedDelaySec=10m
[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now backup.timer
systemctl list-timers               # সব timer, পরের run কখন
systemd-analyze calendar "Mon *-*-* 09:00"   # expression যাচাই
```

একবারের কাজ: `at` (`echo "reboot" | sudo at 03:00`) বা `systemd-run --on-active=30m /path/cmd`।

---

## ✅ Checkpoint

- [ ] `ps aux`, `top`-এর column ও load average পড়া
- [ ] SIGTERM বনাম SIGKILL, কখন কোনটা
- [ ] `systemctl` দিয়ে start/enable/reload/mask/edit/list-units --failed
- [ ] নিজের `.service` file লেখা, non-root user ও Restart সহ
- [ ] `journalctl -u -f -b -p --since`
- [ ] cron expression লেখা ও systemd timer বানানো

## 🧪 Practice

1. `sleep 1000 &` চালিয়ে `ps`, `pgrep` দিয়ে খুঁজুন, SIGSTOP/SIGCONT/SIGTERM পাঠান।
2. `python3 -m http.server 8000` চালায় এমন `myweb.service` বানান (আলাদা user দিয়ে), enable করে reboot-এর পরেও চলছে কিনা দেখুন।
3. সেই service-এর process `kill -9` করুন, `Restart=on-failure` কাজ করছে কিনা `journalctl -u myweb` দিয়ে দেখুন।
4. প্রতি ৫ মিনিটে `df -h / >> /tmp/disk.log` চালানোর cron ও একই কাজের systemd timer বানান। দুটো তুলনা করুন।
5. `journalctl -p err -b` দিয়ে আপনার VM-এর এই boot-এর error গুলো পড়ুন ও ব্যাখ্যা খুঁজুন।

---

[⬅ পূর্ববর্তী: Package Management](10-package-management.md) | [Course home](README.md) | [পরবর্তী: Boot, GRUB ও Kernel ➡](12-boot-grub-kernel-rescue.md)
