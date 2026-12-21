# Module 20: Security Hardening — SELinux, AppArmor, fail2ban, auditd

[⬅ পূর্ববর্তী: SSH ও Backup](19-ssh-remote-backup.md) | [Course home](README.md) | [পরবর্তী: Log ও Performance Monitoring ➡](21-logs-and-monitoring.md)

**Level:** Advanced · **সময়:** ৪–৫ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 20.1 নিরাপত্তার স্তর (Defense in Depth)

```
① Network firewall / cloud security group
② Host firewall (firewalld/ufw/nftables)
③ SSH hardening, key login, fail2ban
④ User/sudo least privilege, password নীতি
⑤ Patch/update (সবচেয়ে কার্যকর!)
⑥ MAC: SELinux / AppArmor (app হ্যাক হলেও ক্ষতি সীমিত)
⑦ Audit ও log monitoring (auditd, AIDE)
⑧ Backup (ransomware-এর শেষ ভরসা)
```

একটা স্তর ভাঙলেও বাকিগুলো রক্ষা করে।

---

## 20.2 DAC বনাম MAC

- **DAC (Discretionary Access Control)** = সাধারণ `rwx` permission। Owner নিজে ঠিক করে, root সব পারে।
- **MAC (Mandatory Access Control)** = system-এর কেন্দ্রীয় নীতি, যা root-কেও আটকায়।

**উপমা:** DAC = বাড়ির মালিক নিজে ঠিক করেন কাকে চাবি দেবেন। MAC = বিল্ডিং-এর নিরাপত্তা নীতি: "রান্নাঘরের কর্মী শুধু রান্নাঘরে যাবে", মালিক চাবি দিলেও না।

nginx হ্যাক হলো? DAC অনুযায়ী nginx user যা পড়তে পারে সব পড়বে। SELinux থাকলে nginx শুধু web content-এ (`httpd_sys_content_t`) পৌঁছাবে, `/etc/shadow` বা `/home`-এ নয়।

| | 🔴 SELinux | 🟠 AppArmor |
|---|---|---|
| Distro | RHEL, Rocky, Alma, Fedora | Ubuntu, Debian, SUSE |
| ভিত্তি | **label** (প্রতিটা file/process-এ context) | **path** (profile-এ file path) |
| জটিলতা | বেশি, অনেক শক্তিশালী | সহজ |

---

## 20.3 SELinux in depth 🔴 ⭐

> ⚠️ **সবচেয়ে প্রচলিত ভুল:** "কিছু কাজ করছে না → SELinux বন্ধ করে দাও।" Expert-রা কখনো এটা করে না। এই section শেষে আপনি ঠিক করতে পারবেন, বন্ধ করতে হবে না।

### Mode

| Mode | মানে |
|---|---|
| **Enforcing** | নীতি প্রয়োগ করে, অমান্য আটকায় ও log করে |
| **Permissive** | আটকায় না, শুধু log করে (troubleshooting-এ) |
| **Disabled** | পুরো বন্ধ (এড়িয়ে চলুন) |

```bash
getenforce                     # Enforcing
sestatus                       # বিস্তারিত
sudo setenforce 0              # অস্থায়ী permissive (reboot-এ ফেরত)
sudo setenforce 1
# স্থায়ী: /etc/selinux/config → SELINUX=enforcing
```

### Context (label) পড়া

```bash
ls -Z /var/www/html/index.html
# unconfined_u:object_r:httpd_sys_content_t:s0  index.html
#     │           │          │              └─ level (MLS/MCS)
#     │           │          └─ ⭐ TYPE — ৯৯% ক্ষেত্রে শুধু এটাই গুরুত্বপূর্ণ
#     │           └─ role
#     └─ user

ps -eZ | grep nginx        # process-এর context: httpd_t
id -Z                      # আমার context
```

**নিয়ম (type enforcement):** `httpd_t` type-এর process `httpd_sys_content_t` type-এর file পড়তে পারে। অন্য type হলে আটকে যাবে।

### ক্লাসিক সমস্যা ১: file সরানো (mv) হলে ভুল label

```bash
echo hi > ~/index.html
sudo mv ~/index.html /var/www/html/        # mv পুরনো label (user_home_t) সাথে নিয়ে যায়!
curl localhost        # 403 Forbidden 😱
ls -Z /var/www/html/index.html             # user_home_t ← ভুল

sudo restorecon -Rv /var/www/html/          # ⭐ নীতি অনুযায়ী সঠিক label ফিরিয়ে দাও
```

💡 `cp` নতুন file বানায় তাই গন্তব্যের label পায়; `mv` পুরনো label রাখে।

### ক্লাসিক সমস্যা ২: নন-স্ট্যান্ডার্ড folder

Web content `/srv/mysite`-এ রাখতে চান:

```bash
sudo semanage fcontext -a -t httpd_sys_content_t "/srv/mysite(/.*)?"
#                       │  │                       └─ regex: folder ও ভেতরের সব
#                       │  └─ type
#                       └─ -a = add (নীতিতে স্থায়ীভাবে যোগ)
sudo restorecon -Rv /srv/mysite              # নীতি প্রয়োগ
```

⚠️ `chcon -t ...` দিয়েও label বদলানো যায়, কিন্তু সেটা অস্থায়ী: পরের relabel-এ হারাবে। সবসময় `semanage fcontext` + `restorecon`।

লেখার অনুমতি দরকার (upload folder): type `httpd_sys_rw_content_t`।

### ক্লাসিক সমস্যা ৩: নন-স্ট্যান্ডার্ড port

```bash
sudo semanage port -l | grep http_port_t      # http_port_t  tcp  80, 81, 443, 488, 8008, 8009, 8443, 9000
sudo semanage port -a -t http_port_t -p tcp 8888     # nginx-কে 8888-এ শুনতে দাও
sudo semanage port -a -t ssh_port_t -p tcp 2222      # SSH-এর জন্য
```

### ক্লাসিক সমস্যা ৪: Boolean (on/off সুইচ)

```bash
getsebool -a | grep httpd
sudo setsebool -P httpd_can_network_connect on     # ⭐ nginx reverse proxy backend-এ connect করবে
#               └─ -P = persistent (স্থায়ী)
sudo setsebool -P httpd_can_network_connect_db on  # web app → database
sudo setsebool -P httpd_enable_homedirs on         # ~/public_html
semanage boolean -l | grep -i nfs                  # ব্যাখ্যা সহ
```

### Troubleshooting প্রবাহ ⭐⭐

```bash
# ১. সত্যিই SELinux? অস্থায়ী permissive করে পরীক্ষা
sudo setenforce 0 ; (পরীক্ষা) ; sudo setenforce 1

# ২. Denial (AVC) খোঁজো
sudo ausearch -m AVC -ts recent
sudo journalctl -t setroubleshoot      # setroubleshoot-server install থাকলে

# ৩. মানুষের ভাষায় ব্যাখ্যা ও সমাধান ⭐
sudo sealert -a /var/log/audit/audit.log
```

AVC message পড়া:

```
type=AVC msg=audit(...): avc:  denied  { read } for  pid=1234 comm="nginx"
  name="index.html" scontext=system_u:system_r:httpd_t:s0
  tcontext=unconfined_u:object_r:user_home_t:s0 tclass=file permissive=0
```

| অংশ | মানে |
|---|---|
| `denied { read }` | কী কাজ আটকানো হয়েছে |
| `comm="nginx"` | কোন program |
| `scontext=...httpd_t` | source (process) type |
| `tcontext=...user_home_t` | target (file) type ← সমস্যা এখানে |
| `tclass=file` | কী ধরনের object |

সমাধানের অগ্রাধিকার: **(১) label ঠিক করুন (`restorecon`/`semanage fcontext`) → (২) boolean → (৩) port → (৪) শেষ উপায়: custom module**

```bash
# শেষ উপায় (বুঝে তবেই!)
sudo ausearch -m AVC -ts recent | audit2allow -M mypolicy
sudo semodule -i mypolicy.pp
```

পুরো system relabel: `sudo touch /.autorelabel && sudo reboot`।

---

## 20.4 AppArmor 🟠

```bash
sudo aa-status                     # কোন profile কোন mode-এ
# profiles are in enforce mode: /usr/sbin/mysqld, /usr/sbin/cupsd ...
```

| Mode | মানে |
|---|---|
| enforce | আটকায় |
| complain | শুধু log (SELinux-এর permissive-এর মতো) |

```bash
sudo apt install apparmor-utils
ls /etc/apparmor.d/                       # profile (path দিয়ে নাম: usr.sbin.mysqld)
sudo aa-complain /usr/sbin/mysqld         # complain mode
sudo aa-enforce /usr/sbin/mysqld
sudo aa-disable /etc/apparmor.d/usr.sbin.mysqld
sudo journalctl -k -g apparmor            # DENIED message
sudo aa-genprof /usr/local/bin/myapp      # নতুন profile তৈরি (interactive)
sudo aa-logprof                           # log দেখে profile update
sudo apparmor_parser -r /etc/apparmor.d/usr.sbin.mysqld   # profile reload
```

**উদাহরণ সমস্যা:** MySQL-এর data `/data/mysql`-এ সরালেন, চালু হচ্ছে না। কারণ AppArmor profile শুধু `/var/lib/mysql` অনুমোদন করে। সমাধান: `/etc/apparmor.d/local/usr.sbin.mysqld`-এ যোগ করুন:

```
/data/mysql/ r,
/data/mysql/** rwk,
```

তারপর `sudo apparmor_parser -r /etc/apparmor.d/usr.sbin.mysqld`।

---

## 20.5 fail2ban: brute-force রোধ

Log পড়ে, বারবার ব্যর্থ login দেখলে সেই IP firewall-এ block করে।

```bash
sudo apt install fail2ban          # 🟠
sudo dnf install epel-release && sudo dnf install fail2ban   # 🔴
```

**কখনো `jail.conf` edit করবেন না**, `jail.local` বানান:

```ini
# /etc/fail2ban/jail.local
[DEFAULT]
bantime  = 1h
findtime = 10m
maxretry = 5
ignoreip = 127.0.0.1/8 203.0.113.0/24    # নিজের অফিস কখনো block নয়
banaction = nftables-multiport           # 🔴 firewalld হলে: firewallcmd-rich-rules
backend = systemd

[sshd]
enabled = true
port    = ssh,2222

[nginx-http-auth]
enabled = true
```

```bash
sudo systemctl enable --now fail2ban
sudo fail2ban-client status
sudo fail2ban-client status sshd                 # কতজন banned
sudo fail2ban-client set sshd unbanip 1.2.3.4    # unban
```

| শব্দ | মানে |
|---|---|
| `findtime` | এই সময়ের মধ্যে |
| `maxretry` | এতবার ব্যর্থ হলে |
| `bantime` | এতক্ষণ block (`-1` = স্থায়ী) |

---

## 20.6 auditd: কে কী করল?

Kernel-স্তরের audit: file কে খুলল, কে কোন command চালাল।

```bash
sudo systemctl enable --now auditd       # 🔴 default চালু; 🟠 apt install auditd
```

```bash
# /etc/passwd-এ কেউ লিখলে/attribute বদলালে record করো
sudo auditctl -w /etc/passwd -p wa -k passwd_changes
#              │              │     └─ key (খোঁজার জন্য নাম)
#              │              └─ permission: w write, a attribute, r read, x execute
#              └─ watch

sudo auditctl -w /etc/sudoers -p wa -k sudoers
sudo auditctl -l                                 # চলমান rule
sudo ausearch -k passwd_changes -i               # -i = মানুষের ভাষায়
sudo aureport --summary
sudo aureport -au                                # authentication report
```

স্থায়ী rule: `/etc/audit/rules.d/hardening.rules` → `sudo augenrules --load`।

**AIDE** (file integrity): `sudo aide --init` → baseline; পরে `sudo aide --check` → কোন system file বদলেছে দেখায়।

---

## 20.7 Hardening চেকলিস্ট (production server) ⭐

| # | কাজ | Command/জায়গা |
|---|---|---|
| 1 | নিয়মিত update, স্বয়ংক্রিয় security patch | Module 10 |
| 2 | SSH: key-only, root নয়, AllowUsers | Module 19 |
| 3 | Firewall: default deny | Module 17-18 |
| 4 | SELinux enforcing / AppArmor চালু | এই module |
| 5 | অপ্রয়োজনীয় service বন্ধ | `systemctl list-unit-files --state=enabled`, `ss -tulpn` |
| 6 | অপ্রয়োজনীয় package মুছুন | `dnf remove telnet-server rsh` |
| 7 | fail2ban | এই module |
| 8 | `/tmp` noexec, nosuid | fstab বা `tmp.mount` |
| 9 | Password নীতি, account lockout | `pwquality.conf`, `faillock` (`/etc/security/faillock.conf`) |
| 10 | sudo log ও least privilege | Module 08 |
| 11 | kernel hardening sysctl | নিচে |
| 12 | auditd + কেন্দ্রীয় log | Module 21 |
| 13 | SUID audit, world-writable file | `find / -perm -4000`, `find / -xdev -perm -0002 -type f` |
| 14 | Time sync | chrony |
| 15 | Backup + restore পরীক্ষা | Module 19 |

### Kernel network hardening (`/etc/sysctl.d/99-hardening.conf`)

```ini
net.ipv4.conf.all.rp_filter = 1                 # spoofed packet ফেলো
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.tcp_syncookies = 1                     # SYN flood রোধ
net.ipv4.icmp_echo_ignore_broadcasts = 1
kernel.kptr_restrict = 2
kernel.dmesg_restrict = 1
fs.protected_symlinks = 1
fs.protected_hardlinks = 1
```

`sudo sysctl --system` দিয়ে প্রয়োগ।

### স্বয়ংক্রিয় audit tool

| Tool | কাজ |
|---|---|
| **Lynis** | `sudo lynis audit system` → hardening score ও পরামর্শ ⭐ |
| **OpenSCAP** (🔴) | CIS/STIG benchmark স্ক্যান ও স্বয়ংক্রিয় ঠিক: `oscap xccdf eval --profile cis ...` |
| **Ubuntu Pro USG** (🟠) | CIS hardening: `usg audit cis_level1_server` |
| `rkhunter`, `chkrootkit` | rootkit খোঁজা |

### Certificate (HTTPS) — Let's Encrypt

```bash
sudo apt install certbot python3-certbot-nginx     # 🔴 dnf (EPEL)
sudo certbot --nginx -d example.com
sudo certbot renew --dry-run                       # নবায়ন পরীক্ষা (timer স্বয়ংক্রিয়)
openssl x509 -in cert.pem -noout -dates            # মেয়াদ দেখো
openssl s_client -connect example.com:443 -servername example.com </dev/null   # TLS পরীক্ষা
```

---

## ✅ Checkpoint

- [ ] DAC বনাম MAC, SELinux বনাম AppArmor
- [ ] SELinux mode, context পড়া, `restorecon`, `semanage fcontext/port`, `setsebool -P`
- [ ] AVC log পড়ে সঠিক সমাধান বাছাই (`sealert`)
- [ ] AppArmor profile complain/enforce, local override
- [ ] fail2ban jail.local
- [ ] auditd watch rule ও `ausearch`
- [ ] ১৫-দফা hardening চেকলিস্ট

## 🧪 Practice

1. **Rocky:** nginx install করুন। `~`-এ index.html বানিয়ে `mv` করে 403 তৈরি করুন, `ausearch`/`sealert` দিয়ে কারণ বের করে `restorecon` দিয়ে ঠিক করুন।
2. **Rocky:** nginx-কে `/srv/mysite` থেকে port 8888-এ serve করান (fcontext + port + firewalld)। SELinux enforcing রেখেই!
3. **Rocky:** nginx reverse proxy বানিয়ে backend-এ connect না হওয়ার সমস্যা boolean দিয়ে সমাধান করুন।
4. **Ubuntu:** `aa-status` দেখুন, একটা profile complain mode-এ নিয়ে আবার enforce করুন।
5. দুই VM-এ fail2ban চালু করে অন্য VM থেকে ভুল password দিয়ে ban হয়ে দেখুন, তারপর unban।
6. `/etc/passwd`-এ audit watch দিয়ে `useradd test` চালান, `ausearch -k` দিয়ে খুঁজুন।
7. `lynis audit system` চালিয়ে score লিখুন, ৫টা পরামর্শ ঠিক করে আবার চালান।

---

[⬅ পূর্ববর্তী: SSH ও Backup](19-ssh-remote-backup.md) | [Course home](README.md) | [পরবর্তী: Log ও Performance Monitoring ➡](21-logs-and-monitoring.md)
