# Module 21: Log Management ও Performance Monitoring

[⬅ পূর্ববর্তী: Security Hardening](20-security-hardening.md) | [Course home](README.md) | [পরবর্তী: Troubleshooting Playbook ➡](22-troubleshooting-playbook.md)

**Level:** Intermediate → Advanced · **সময়:** ৩–৪ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 21.1 Linux-এ log কোথা থেকে আসে?

```
Application / service / kernel
        │
        ▼
 systemd-journald  ───────►  journal (/var/log/journal, binary)  → journalctl
        │  (forward)
        ▼
    rsyslog  ───────►  text file (/var/log/messages, syslog...)  → less, grep
        │  (ঐচ্ছিক)
        ▼
 কেন্দ্রীয় log server (rsyslog/Loki/Elastic/Graylog)
```

### গুরুত্বপূর্ণ log file

| বিষয় | 🟠 Debian/Ubuntu | 🔴 RHEL |
|---|---|---|
| সাধারণ system | `/var/log/syslog` | `/var/log/messages` |
| Auth/SSH/sudo | `/var/log/auth.log` | `/var/log/secure` |
| Kernel | `/var/log/kern.log` | (`messages`-এ) / `journalctl -k` |
| Boot | `/var/log/boot.log` | `/var/log/boot.log` |
| Package | `/var/log/apt/`, `dpkg.log` | `/var/log/dnf.log` |
| Cron | `syslog`-এ | `/var/log/cron` |
| Audit | `/var/log/audit/audit.log` | `/var/log/audit/audit.log` |
| Web | `/var/log/nginx/`, `/var/log/apache2/` | `/var/log/nginx/`, `/var/log/httpd/` |
| Login ইতিহাস (binary) | `/var/log/wtmp`, `btmp` → `last`, `lastb` | একই |

> নতুন Debian 12+/13-এ rsyslog default-এ install নাও থাকতে পারে, তখন শুধু `journalctl`।

---

## 21.2 Syslog priority ও facility

| Priority | নম্বর | মানে |
|---|---|---|
| emerg | 0 | system অকেজো |
| alert | 1 | এখনই ব্যবস্থা নাও |
| crit | 2 | গুরুতর |
| err | 3 | error |
| warning | 4 | সতর্কতা |
| notice | 5 | উল্লেখযোগ্য স্বাভাবিক ঘটনা |
| info | 6 | তথ্য |
| debug | 7 | debug |

Facility: `auth`, `authpriv`, `cron`, `daemon`, `kern`, `mail`, `user`, `local0`–`local7`।

```bash
logger -p local0.warning "Backup শুরু হলো"       # নিজের script থেকে log লেখো ⭐
logger -t mybackup "সম্পূর্ণ"                     # tag সহ → journalctl -t mybackup
```

---

## 21.3 rsyslog

```bash
# /etc/rsyslog.d/30-myapp.conf
local0.*    /var/log/myapp.log            # local0-এর সব → নিজের file
:programname, isequal, "nginx"  /var/log/nginx-syslog.log
& stop                                     # আর কোথাও পাঠিও না
```

### কেন্দ্রীয় log server

**Server** (`/etc/rsyslog.d/10-server.conf`):

```
module(load="imtcp")
input(type="imtcp" port="514")
template(name="PerHost" type="string" string="/var/log/remote/%HOSTNAME%/%PROGRAMNAME%.log")
*.* ?PerHost
```

**Client:**

```
*.* @@logserver.example.com:514        # @@ = TCP, @ = UDP
```

```bash
rsyslogd -N1                           # config যাচাই
sudo systemctl restart rsyslog
```

আধুনিক stack: **Grafana Loki + Promtail/Alloy**, **ELK/OpenSearch**, **Graylog**।

---

## 21.4 logrotate: log যেন disk না খায়

```bash
cat /etc/logrotate.conf
ls /etc/logrotate.d/
```

```
# /etc/logrotate.d/myapp
/var/log/myapp/*.log {
    daily                   # প্রতিদিন ঘোরাও (weekly, monthly, বা size 100M)
    rotate 14               # ১৪টা পুরনো কপি রাখো
    compress                # gzip
    delaycompress           # সবচেয়ে নতুন পুরনোটা এখনই compress নয়
    missingok               # file না থাকলে error নয়
    notifempty              # খালি হলে ঘোরাবে না
    create 0640 myapp adm   # নতুন file-এর permission/owner
    sharedscripts
    postrotate
        systemctl reload myapp >/dev/null 2>&1 || true   # app-কে নতুন file খুলতে বলো
    endscript
}
```

```bash
sudo logrotate -d /etc/logrotate.d/myapp     # ⭐ debug/dry-run
sudo logrotate -f /etc/logrotate.d/myapp     # জোর করে এখনই
```

`postrotate` বা `copytruncate` না দিলে app পুরনো (মুছে যাওয়া) file-এ লিখতে থাকবে → Module 13-এর "লুকানো disk full"।

Journal-এর আকার সীমা: `/etc/systemd/journald.conf` → `SystemMaxUse=1G`।

---

## 21.5 Performance: চারটা সম্পদ (USE পদ্ধতি) ⭐

প্রতিটা সম্পদের জন্য দেখুন: **U**tilization (কতটা ব্যস্ত), **S**aturation (সারি/অপেক্ষা), **E**rrors।

| সম্পদ | প্রথম tool | গভীর tool |
|---|---|---|
| **CPU** | `uptime`, `top` | `mpstat -P ALL 1`, `pidstat 1`, `perf top` |
| **Memory** | `free -h` | `vmstat 1`, `/proc/meminfo`, `smem`, `ps --sort=-rss` |
| **Disk I/O** | `iostat -xz 1` | `iotop`, `pidstat -d 1`, `biolatency` (bcc) |
| **Network** | `ss -s`, `ip -s link` | `sar -n DEV 1`, `iftop`, `nload`, `nethogs` |

`iostat`, `mpstat`, `pidstat`, `sar` সব আসে **sysstat** package থেকে: `apt/dnf install sysstat`।

### প্রথম ৬০ সেকেন্ড (Netflix-খ্যাত চেকলিস্ট) ⭐

```bash
uptime                    # load average প্রবণতা
dmesg -T | tail           # kernel error, OOM
vmstat 1 5                # CPU, memory, swap, IO-র সারাংশ
mpstat -P ALL 1 3         # কোনো এক core কি ১০০%?
pidstat 1 3               # কোন process CPU খাচ্ছে
iostat -xz 1 3            # disk ব্যস্ততা ও latency
free -h                   # memory
sar -n DEV 1 3            # network throughput
sar -n TCP,ETCP 1 3       # TCP connection ও retransmit
top                       # সব একসাথে
```

---

## 21.6 CPU

```bash
nproc                     # core সংখ্যা
lscpu                     # CPU বিস্তারিত
mpstat -P ALL 1
```

| লক্ষণ | মানে |
|---|---|
| load > core সংখ্যা, `us` উঁচু | app CPU-bound → কোন process? `pidstat`, code profile |
| `sy` উঁচু | kernel-এ অনেক সময় (অনেক syscall, network/interrupt) |
| `wa` উঁচু | ⭐ CPU disk-এর অপেক্ষায় → সমস্যা আসলে disk |
| `st` উঁচু | VM-এ hypervisor CPU কেড়ে নিচ্ছে → cloud instance/host সমস্যা |
| load উঁচু কিন্তু CPU idle | D-state process (disk/NFS আটকে) |

---

## 21.7 Memory ⭐

```bash
free -h
```

```
               total        used        free      shared  buff/cache   available
Mem:           7.7Gi       2.1Gi       300Mi       50Mi       5.3Gi       5.2Gi
Swap:          2.0Gi          0B       2.0Gi
```

⚠️ **"free" কম দেখে আতঙ্কিত হবেন না!** Linux অব্যবহৃত RAM disk cache-এ (`buff/cache`) ব্যবহার করে, দরকার হলে সাথে সাথে ছেড়ে দেয়। আসল সূচক হলো **`available`**।

"Linux ate my RAM" = স্বাভাবিক ও ভালো।

```bash
vmstat 1
# procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
#  r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
#  1  0      0 300000  12000 5300000    0    0     5    20  200  400  5  2 92  1  0
```

| Column | সতর্কতা |
|---|---|
| `r` | চলার অপেক্ষায় process; core-এর বেশি হলে CPU saturation |
| `b` | D-state (IO অপেক্ষা) |
| `si`/`so` | ⭐ swap in/out — নিয়মিত ০-এর বেশি = memory কম |
| `wa` | iowait |

### OOM Killer

RAM ও swap শেষ হলে kernel একটা process মেরে ফেলে:

```bash
sudo dmesg -T | grep -i -E "out of memory|killed process"
sudo journalctl -k -g oom
```

রক্ষা: পর্যাপ্ত RAM/swap, app-এর memory সীমা (systemd: `MemoryMax=2G`), গুরুত্বপূর্ণ process-এ `OOMScoreAdjust=-500`।

---

## 21.8 Disk I/O

```bash
iostat -xz 1
```

```
Device   r/s   w/s   rkB/s   wkB/s  r_await w_await aqu-sz  %util
sda     5.0 250.0    80.0  9800.0     2.1    45.3   11.2   98.5
```

| Column | মানে | সতর্কতা |
|---|---|---|
| `r/s`, `w/s` | প্রতি সেকেন্ডে read/write (IOPS) | — |
| `r_await`, `w_await` | গড় latency (ms) | SSD-তে > 10ms, HDD-তে > 20-30ms = ধীর |
| `aqu-sz` | গড় সারি | > 1 ধারাবাহিক = saturation |
| `%util` | কতক্ষণ ব্যস্ত | HDD-তে ~100% = পূর্ণ (SSD/NVMe-তে বিভ্রান্তিকর) |

```bash
sudo iotop -oPa          # কোন process সবচেয়ে বেশি disk ব্যবহার করছে (-o শুধু সক্রিয়)
pidstat -d 1
```

---

## 21.9 `sar`: অতীতের performance ⭐

"গতকাল রাত ৩টায় server ধীর ছিল কেন?" — sar ইতিহাস রাখে।

```bash
sudo systemctl enable --now sysstat     # data collection চালু (প্রতি ১০ মিনিট)
sar -u                    # আজকের CPU
sar -r                    # memory
sar -b                    # IO
sar -n DEV                # network
sar -q                    # load/run queue
sar -u -f /var/log/sa/sa20            # 🔴 মাসের ২০ তারিখ
sar -u -f /var/log/sysstat/sa20       # 🟠
sar -u -s 02:00:00 -e 04:00:00        # নির্দিষ্ট সময়
```

---

## 21.10 Monitoring system (দীর্ঘমেয়াদি)

| Tool | ধরন |
|---|---|
| **Prometheus + node_exporter + Grafana** ⭐ | আধুনিক metrics standard, alert (Alertmanager) |
| **Zabbix** | all-in-one, enterprise-এ জনপ্রিয় |
| **Netdata** | এক command-এ সুন্দর real-time dashboard |
| **Nagios / Icinga** | পুরনো, check-ভিত্তিক |
| **Cockpit** | web UI, এক নজরে system (Module 24) |
| **Performance Co-Pilot (PCP)** 🔴 | RHEL-এর নিজস্ব, Cockpit-এ ইতিহাস দেখায় |

### কী alert করবেন? (ন্যূনতম)

- Disk > 85% (ও inode)
- Memory available < 10%, swap ব্যবহার বাড়ছে
- Load > core × 2 দীর্ঘ সময়
- Service down / systemd failed unit
- Certificate মেয়াদ < 14 দিন
- Backup ব্যর্থ
- NTP sync নেই

---

## ✅ Checkpoint

- [ ] দুই distro-র log file-এর অবস্থান
- [ ] `logger`, rsyslog rule ও কেন্দ্রীয় log
- [ ] logrotate config লিখে `-d` দিয়ে পরীক্ষা
- [ ] USE পদ্ধতি ও "প্রথম ৬০ সেকেন্ড"
- [ ] `free`-এর `available`, `vmstat`-এর `si/so`, `iostat`-এর `await/%util`
- [ ] OOM killer খুঁজে বের করা
- [ ] `sar` দিয়ে অতীত দেখা

## 🧪 Practice

1. `logger -p local0.err "test"` দিয়ে লিখে `/var/log/myapp.log`-এ পাঠানোর rsyslog rule বানান।
2. `/var/log/myapp/*.log`-এর জন্য logrotate config বানিয়ে `-f` দিয়ে ঘুরিয়ে দেখুন।
3. CPU চাপ দিন: `stress-ng --cpu 4 --timeout 60` (বা `yes > /dev/null &` ×4), `top`, `mpstat`, `pidstat` দিয়ে দেখুন।
4. Disk চাপ: `dd if=/dev/zero of=/tmp/test bs=1M count=2000 oflag=direct`, অন্য terminal-এ `iostat -xz 1` ও `iotop`।
5. Memory চাপ দিয়ে (`stress-ng --vm 1 --vm-bytes 90%`) `vmstat 1`-এ swap দেখুন। OOM হলে `dmesg`-এ খুঁজুন।
6. sysstat চালু করে পরের দিন `sar -u` দিয়ে গতকালের CPU দেখুন।

---

[⬅ পূর্ববর্তী: Security Hardening](20-security-hardening.md) | [Course home](README.md) | [পরবর্তী: Troubleshooting Playbook ➡](22-troubleshooting-playbook.md)
