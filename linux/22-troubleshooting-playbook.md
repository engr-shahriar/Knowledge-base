# Module 22: Troubleshooting Playbook — বাস্তব সমস্যা, ধাপে ধাপে সমাধান

[⬅ পূর্ববর্তী: Log ও Monitoring](21-logs-and-monitoring.md) | [Course home](README.md) | [পরবর্তী: Bash Scripting for Admins ➡](23-bash-scripting-for-admins.md)

**Level:** Advanced · **সময়:** ৪ ঘণ্টা (তারপর সারাজীবন) · **Hands-on:** হ্যাঁ

---

## 22.1 Expert-এর troubleshooting পদ্ধতি

২০ বছরে শেখা সবচেয়ে বড় শিক্ষা: **অনুমান নয়, প্রমাণ।**

```
① লক্ষণ স্পষ্ট করো    → "ধীর" মানে কী? কার জন্য? কখন থেকে? সবসময় নাকি মাঝে মাঝে?
② কী বদলেছে?          → deploy, update, config, traffic, certificate মেয়াদ? (dnf history, apt history, git log, last)
③ Data জোগাড়         → log, metric, tool (অনুমান না করে)
④ Hypothesis          → সম্ভাব্য কারণ, সবচেয়ে সম্ভাব্য আগে
⑤ পরীক্ষা             → এক সময়ে একটা পরিবর্তন
⑥ সমাধান + যাচাই       → সত্যিই ঠিক হয়েছে?
⑦ লিখে রাখো           → postmortem, runbook, monitoring যোগ
```

**বিভাজন কৌশল (divide and conquer):** request-এর পথ ভাগ করুন: DNS → network → firewall → load balancer → web server → app → database। কোন অংশ পর্যন্ত ঠিক আছে বের করুন।

---

## 22.2 Scenario 1: "Website খুলছে না" ⭐

```bash
# ক. Client দিক থেকে
curl -v https://site.com             # কোথায় আটকায়? DNS? connect? TLS? HTTP code?
dig +short site.com                  # সঠিক IP?

# খ. Server-এ: service চলছে?
systemctl status nginx
journalctl -u nginx -n 50 --no-pager
sudo nginx -t                        # config ভুল? (apache: apachectl configtest)

# গ. শুনছে? কোন address-এ?
sudo ss -tlnp | grep -E ':80|:443'

# ঘ. Local থেকে কাজ করে?
curl -I http://127.0.0.1

# ঙ. Firewall
sudo firewall-cmd --list-all  /  sudo ufw status  /  sudo nft list ruleset
# + cloud security group!

# চ. Packet আসছে?
sudo tcpdump -i any -nn port 443

# ছ. SELinux (RHEL)
sudo ausearch -m AVC -ts recent

# জ. Error log
sudo tail -f /var/log/nginx/error.log

# ঝ. Backend (502 Bad Gateway = nginx চলছে, backend নয়)
curl -I http://127.0.0.1:8000        # app server
```

| HTTP code | সম্ভাব্য অর্থ |
|---|---|
| Connection refused | কেউ শুনছে না / REJECT |
| Timeout | firewall DROP, routing, service আটকে |
| 403 | permission, SELinux label, index নেই |
| 404 | ভুল root path |
| 502 | backend down / SELinux `httpd_can_network_connect` |
| 504 | backend ধীর (timeout) |
| SSL error | certificate মেয়াদ/নাম ভুল: `openssl s_client` |

---

## 22.3 Scenario 2: "Disk full" ⭐

```bash
df -h                                    # কোন filesystem?
df -i                                    # inode শেষ? (অনেক ছোট file)
sudo du -xh / --max-depth=1 2>/dev/null | sort -h | tail
sudo du -xh /var --max-depth=2 | sort -h | tail
sudo find / -xdev -type f -size +500M -exec ls -lh {} + 2>/dev/null

# du আর df মেলে না? মুছে ফেলা কিন্তু খোলা file
sudo lsof +L1

# প্রচলিত অপরাধী
sudo journalctl --disk-usage            # → sudo journalctl --vacuum-size=500M
sudo du -sh /var/log/* | sort -h
sudo du -sh /var/lib/docker             # → docker system prune
sudo du -sh /var/cache/{apt,dnf} 2>/dev/null    # → apt clean / dnf clean all
ls /boot                                # পুরনো kernel
```

**তাৎক্ষণিক রক্ষা:** বড় log truncate (`truncate -s 0`), LVM থাকলে `lvextend -r`। **দীর্ঘমেয়াদি:** logrotate, monitoring alert।

---

## 22.4 Scenario 3: "Server খুব ধীর"

```bash
uptime                          # load কত, বাড়ছে না কমছে?
top                             # কে CPU/MEM খাচ্ছে; wa, st দেখো
vmstat 1 5                      # si/so (swap)? b (IO blocked)?
iostat -xz 1 3                  # disk await/util
free -h                         # available
dmesg -T | tail -30             # OOM, disk error, hung task
ss -s                           # অস্বাভাবিক connection সংখ্যা?
ps -eo pid,stat,cmd | awk '$2 ~ /D/'   # D-state process (IO/NFS আটকে)
```

| পাওয়া গেল | পরের ধাপ |
|---|---|
| এক process ১০০% CPU | `pidstat -p PID 1`, `strace -p PID -c`, `perf top -p PID`, app log |
| `wa` উঁচু | `iotop` → কোন process; disk নষ্ট? (`dmesg`, `smartctl -a /dev/sda`) |
| swap si/so | memory leak? `ps --sort=-rss`, RAM বাড়ান, সীমা দিন |
| `st` উঁচু | cloud instance বদলান/বড় করুন |
| D-state + NFS | NFS server/network দেখুন |
| অনেক TIME_WAIT/connection | traffic spike / DDoS / connection leak |

### `strace`: process আসলে কী করছে?

```bash
sudo strace -p 1234 -f -tt              # লাইভ system call (-f child সহ, -tt সময়)
sudo strace -p 1234 -c                  # সারাংশ: কোন syscall-এ সবচেয়ে বেশি সময়
strace -e trace=openat ./myapp 2>&1 | grep -v ENOENT    # কোন file খুলছে
strace -e trace=network curl -s example.com >/dev/null
```

"app চালু হচ্ছে না, কোনো error নেই" — `strace` প্রায়ই দেখিয়ে দেয় কোন file/permission নিয়ে আটকে আছে।

---

## 22.5 Scenario 4: "Service চালু হচ্ছে না"

```bash
systemctl status myapp                  # exit code, শেষ log
journalctl -u myapp -b --no-pager | tail -50
systemctl cat myapp                     # unit file ঠিক আছে?
sudo -u myapp /opt/myapp/bin/start      # service user হিসেবে হাতে চালিয়ে দেখো ⭐
namei -l /opt/myapp/config.yml          # path-এ permission
ss -tlnp | grep :8080                   # port কেউ আগে থেকে দখল করে রেখেছে?
ausearch -m AVC -ts recent              # SELinux
systemd-analyze verify myapp.service
```

| Exit status | মানে |
|---|---|
| `status=203/EXEC` | ExecStart-এর path ভুল / executable নয় / SELinux |
| `status=217/USER` | User নেই |
| `status=200/CHDIR` | WorkingDirectory নেই |
| `status=1/FAILURE` | app নিজেই error দিয়ে বন্ধ — app log দেখুন |
| `start-limit-hit` | বারবার crash → `systemctl reset-failed myapp` তারপর আসল কারণ খুঁজুন |

---

## 22.6 Scenario 5: "SSH-এ ঢুকতে পারছি না"

| লক্ষণ | কারণ ও সমাধান |
|---|---|
| `Connection timed out` | network/firewall/security group; server চালু? |
| `Connection refused` | sshd চলছে না বা অন্য port-এ: console থেকে `systemctl status sshd` |
| `Permission denied (publickey)` | key ভুল, `authorized_keys` permission (700/600), owner ভুল, SELinux label (`restorecon -Rv ~/.ssh`), `PasswordAuthentication no` |
| `Host key verification failed` | server বদলেছে: `ssh-keygen -R host` (আগে নিশ্চিত হোন!) |
| Login হয়েই বের হয়ে যায় | shell `/sbin/nologin`, home নেই, disk full |
| ধীর login | DNS reverse lookup: `UseDNS no`; GSSAPI: `GSSAPIAuthentication no` |

**Debug:**

```bash
ssh -vvv user@host                       # client দিক বিস্তারিত
sudo journalctl -u sshd -f               # server দিক (🟠 -u ssh)
sudo /usr/sbin/sshd -d -p 2223           # debug mode-এ আলাদা port-এ চালিয়ে পরীক্ষা
```

---

## 22.7 Scenario 6: DNS সমস্যা

```bash
getent hosts site.com                    # system কী পাচ্ছে
dig site.com                             # default DNS server কী বলছে
dig @8.8.8.8 site.com                    # বাইরের DNS কী বলছে (তুলনা!)
cat /etc/resolv.conf ; resolvectl status
grep hosts /etc/nsswitch.conf
cat /etc/hosts                           # কেউ override করেছে?
sudo resolvectl flush-caches             # 🟠 cache পরিষ্কার
```

"ping IP-তে যায়, নামে যায় না" = ১০০% DNS।

---

## 22.8 Scenario 7: Boot হচ্ছে না

Module 12 দেখুন। সংক্ষেপে:
1. GRUB আসে? না → firmware/disk/GRUB reinstall (Live ISO + chroot)
2. Kernel panic → পুরনো kernel বেছে নিন, initramfs regenerate
3. Emergency mode → `journalctl -xb`, প্রায়ই fstab
4. Login-এর পরে সমস্যা → SELinux relabel, disk full, `/home` mount

---

## 22.9 Scenario 8: সময়/তারিখ সংক্রান্ত অদ্ভুত error

TLS "certificate not yet valid", Kerberos/AD login ব্যর্থ, log-এর সময় এলোমেলো:

```bash
timedatectl                              # System clock synchronized: no?
chronyc tracking ; chronyc sources
sudo systemctl restart chronyd && sudo chronyc makestep
```

---

## 22.10 Scenario 9: "Too many open files"

```bash
ulimit -n                                # এই shell-এর সীমা
cat /proc/$(pidof nginx | awk '{print $1}')/limits | grep "open files"
ls /proc/PID/fd | wc -l                  # এখন কতগুলো খোলা
cat /proc/sys/fs/file-nr                 # সারা system
```

সমাধান: systemd service-এ `LimitNOFILE=65535` (`systemctl edit`), user-এর জন্য `/etc/security/limits.d/`। তারপর খুঁজুন কেন এত file খোলা (leak?)।

---

## 22.11 Scenario 10: Server হ্যাক হয়েছে বলে সন্দেহ

1. **শান্ত থাকুন, প্রমাণ নষ্ট করবেন না।** সম্ভব হলে network থেকে বিচ্ছিন্ন করুন, reboot করবেন না (memory-র প্রমাণ হারাবে)।
2. দেখুন:

```bash
last ; lastb | head ; who
sudo ss -tunap                           # অচেনা connection/listening port
ps auxf                                  # অদ্ভুত process (/tmp থেকে চলছে? নাম kworker কিন্তু user www-data?)
sudo ls -la /tmp /var/tmp /dev/shm
crontab -l ; sudo ls /etc/cron.* /var/spool/cron
sudo find / -mtime -2 -type f -perm -u+x 2>/dev/null | grep -v proc    # সম্প্রতি নতুন executable
cat ~/.ssh/authorized_keys /root/.ssh/authorized_keys                 # অচেনা key?
rpm -Va | grep '^..5'                    # 🔴 package binary বদলানো?
debsums -c                               # 🟠
```

3. **সমাধান:** কয়েকটা জিনিস মুছে "পরিষ্কার" মনে করবেন না। বিশ্বস্ত backup বা নতুন install থেকে পুনর্নির্মাণ, সব credential/key বদলান, কীভাবে ঢুকেছে খুঁজে বন্ধ করুন।

---

## 22.12 Troubleshooting toolbox (এক পাতায়)

| স্তর | Tool |
|---|---|
| System overview | `uptime`, `top`/`htop`/`btop`, `vmstat`, `dmesg -T`, `journalctl -p err -b` |
| CPU | `mpstat`, `pidstat`, `perf top` |
| Memory | `free`, `vmstat`, `smem`, `/proc/meminfo` |
| Disk | `df -h/-i`, `du`, `iostat -xz`, `iotop`, `lsof +L1`, `smartctl` |
| Network | `ip`, `ss`, `ping`, `mtr`, `dig`, `curl -v`, `tcpdump`, `nc` |
| Process | `ps auxf`, `strace`, `lsof -p`, `/proc/PID/` |
| Service | `systemctl status`, `journalctl -u`, `systemd-analyze` |
| Security | `ausearch -m AVC`, `aa-status`, `last`, `fail2ban-client` |
| পরিবর্তনের ইতিহাস | `dnf history`, `/var/log/apt/history.log`, `rpm -qa --last \| head` |

---

## ✅ Checkpoint

- [ ] ৭ ধাপের troubleshooting পদ্ধতি
- [ ] "Website down"-এর স্তরভিত্তিক তদন্ত
- [ ] Disk full-এর ৫টা সম্ভাব্য কারণ
- [ ] ধীর server-এ `wa`, `st`, swap, D-state চিহ্নিত করা
- [ ] systemd exit status পড়া, service user হিসেবে হাতে চালানো
- [ ] `strace` দিয়ে লুকানো সমস্যা

## 🧪 Practice: "ভাঙো ও সারাও" (বন্ধুকে ভাঙতে বলুন, আপনি সারান!)

1. nginx config-এ একটা `;` মুছে দিন → service চালু হবে না। খুঁজে ঠিক করুন।
2. Rocky-তে web root-এর SELinux label ভুল করুন → 403।
3. `fallocate -l` দিয়ে `/` প্রায় ভরে দিন, তারপর একটা প্রক্রিয়া খোলা রেখে file মুছে দিন। `df` বনাম `du` রহস্য সমাধান।
4. `/etc/resolv.conf`-এ ভুল nameserver দিন (Rocky-তে nmcli দিয়ে) → নাম resolve হবে না।
5. myapp.service-এ `User=` একটা অস্তিত্বহীন user দিন → exit status পড়ে বের করুন।
6. firewall-এ port 80 বন্ধ করুন, client থেকে timeout হবে, server-এ tcpdump দিয়ে প্রমাণ করুন।
7. প্রতিটা সমস্যার জন্য ছোট "runbook" লিখুন: লক্ষণ → কারণ → সমাধান → প্রতিরোধ।

---

[⬅ পূর্ববর্তী: Log ও Monitoring](21-logs-and-monitoring.md) | [Course home](README.md) | [পরবর্তী: Bash Scripting for Admins ➡](23-bash-scripting-for-admins.md)
