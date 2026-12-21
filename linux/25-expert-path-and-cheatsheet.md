# Module 25: Expert Path — Tuning, RHEL vs Debian Master Cheat Sheet, Certification ও Roadmap

[⬅ পূর্ববর্তী: Modern Admin Toolbox](24-modern-admin-toolbox.md) | [Course home](README.md)

**Level:** Expert · **সময়:** চলমান · **Hands-on:** হ্যাঁ (Capstone project)

---

## 25.1 Performance tuning: sysctl ও tuned

### sysctl: চলমান kernel-এর setting

```bash
sysctl -a | grep swappiness            # সব/নির্দিষ্ট মান
sysctl vm.swappiness                   # একটা দেখো
sudo sysctl -w vm.swappiness=10        # অস্থায়ী
# স্থায়ী: /etc/sysctl.d/99-custom.conf তারপর
sudo sysctl --system
```

`/proc/sys/vm/swappiness` = `vm.swappiness` (`/` → `.`)।

### সাধারণ tuning (বুঝে, পরিমাপ করে তবেই!)

| Parameter | কাজ | কখন বদলাবেন |
|---|---|---|
| `vm.swappiness` | swap প্রবণতা | DB server-এ কম (10) |
| `vm.dirty_ratio` / `dirty_background_ratio` | কত dirty page জমলে disk-এ লেখা শুরু | write-heavy workload |
| `net.core.somaxconn` | listen queue দৈর্ঘ্য | ব্যস্ত web server (4096+) |
| `net.ipv4.tcp_max_syn_backlog` | SYN queue | উচ্চ connection rate |
| `net.ipv4.ip_local_port_range` | outbound port range | অনেক outbound connection (proxy) |
| `net.ipv4.tcp_tw_reuse` | TIME_WAIT socket পুনর্ব্যবহার | অনেক ছোট outbound connection |
| `net.core.rmem_max` / `wmem_max` | socket buffer | উচ্চ bandwidth/latency link |
| `fs.file-max` | system-wide file সীমা | — |
| `fs.inotify.max_user_watches` | file watcher সীমা | IDE, Kubernetes node |
| `vm.max_map_count` | memory map সীমা | Elasticsearch/OpenSearch (262144) |
| `kernel.pid_max` | সর্বোচ্চ PID | অনেক container |

⚠️ **নিয়ম:** internet থেকে "সেরা ১০০ sysctl" copy করবেন না। একবারে একটা, আগে-পরে পরিমাপ।

### tuned: profile-ভিত্তিক tuning (🔴 RHEL-এ default, 🟠 Ubuntu-তে install করা যায়)

```bash
sudo dnf install tuned && sudo systemctl enable --now tuned
tuned-adm list
tuned-adm active
tuned-adm recommend
sudo tuned-adm profile throughput-performance
```

| Profile | কখন |
|---|---|
| `balanced` | সাধারণ |
| `throughput-performance` | server, batch |
| `latency-performance` | কম latency |
| `network-latency` / `network-throughput` | network-কেন্দ্রিক |
| `virtual-guest` / `virtual-host` | VM / hypervisor |
| `powersave` | ল্যাপটপ |

### অন্যান্য

- **I/O scheduler:** `cat /sys/block/sda/queue/scheduler` → NVMe-তে `none`, HDD-তে `mq-deadline`/`bfq`।
- **cgroups v2 / systemd resource control:** `systemctl set-property myapp.service CPUQuota=50% MemoryMax=2G` ⭐ — এক service যেন পুরো server না খায়।
- **Hugepages, NUMA (`numactl`), CPU governor** — database/HPC-তে।
- **Profiling:** `perf`, **eBPF/bcc/bpftrace** (`execsnoop`, `opensnoop`, `biolatency`, `tcpretrans`) — আধুনিক expert-এর অস্ত্র।

---

## 25.2 ⭐ RHEL বনাম Debian/Ubuntu: Master Cheat Sheet

| বিষয় | 🔴 RHEL / Rocky / Alma | 🟠 Debian / Ubuntu |
|---|---|---|
| **Package** | `dnf` / `rpm`, `.rpm` | `apt` / `dpkg`, `.deb` |
| Repo config | `/etc/yum.repos.d/*.repo` | `/etc/apt/sources.list.d/*.sources` |
| Extra repo | EPEL (+CRB) | universe, PPA |
| File → package | `rpm -qf FILE` | `dpkg -S FILE` |
| Command → package | `dnf provides '*/CMD'` | `apt-file search CMD` |
| Package-এর file | `rpm -ql PKG` | `dpkg -L PKG` |
| Update undo | `dnf history undo N` | (নেই; snapshot/backup) |
| Package lock | `dnf versionlock` | `apt-mark hold` |
| Auto security update | `dnf-automatic` | `unattended-upgrades` |
| Reboot দরকার? | `dnf needs-restarting -r` | `/var/run/reboot-required` |
| **Admin group** | `wheel` | `sudo` |
| User যোগ (সহজ) | `useradd` (home default) | `adduser` (interactive) |
| **Network** | NetworkManager: `nmcli`, `nmtui` | netplan (Ubuntu) / ifupdown (Debian) |
| Network file | `/etc/NetworkManager/system-connections/` (legacy: `/etc/sysconfig/network-scripts/ifcfg-*`) | `/etc/netplan/*.yaml` / `/etc/network/interfaces` |
| Apply | `nmcli con up X` | `netplan try/apply` / `ifup` |
| DNS দেখো | `nmcli dev show \| grep DNS` | `resolvectl status` |
| **Firewall** | `firewalld` (`firewall-cmd`) | `ufw` |
| **MAC** | SELinux (`getenforce`, `semanage`, `restorecon`) | AppArmor (`aa-status`) |
| **Log** | `/var/log/messages`, `/var/log/secure`, `/var/log/cron` | `/var/log/syslog`, `/var/log/auth.log` |
| Default FS | XFS | ext4 |
| Installer storage | LVM default | ext4 (LVM ঐচ্ছিক) |
| **GRUB config regen** | `grub2-mkconfig -o /boot/grub2/grub.cfg`; `grubby` | `update-grub` |
| initramfs | `dracut -f` | `update-initramfs -u` |
| Root password reset | `rd.break` + `touch /.autorelabel` | `init=/bin/bash` |
| **Service নাম** | `sshd`, `httpd`, `crond`, `chronyd` | `ssh`, `apache2`, `cron`, `chrony`/`systemd-timesyncd` |
| Web user | `apache`, `nginx` | `www-data` |
| Web root | `/var/www/html` (httpd), `/usr/share/nginx/html` | `/var/www/html` |
| nginx site config | `/etc/nginx/conf.d/*.conf` | `/etc/nginx/sites-available` → `sites-enabled` |
| Apache config | `/etc/httpd/conf/httpd.conf`, `conf.d/` | `/etc/apache2/`, `a2ensite`, `a2enmod` |
| Service default config | `/etc/sysconfig/` | `/etc/default/` |
| Time sync | `chronyd` (`/etc/chrony.conf`) | `systemd-timesyncd` বা chrony |
| sar data | `/var/log/sa/` | `/var/log/sysstat/` |
| Container | Podman (built-in) | Docker/Podman |
| Web admin | Cockpit (প্রায় built-in) | Cockpit (install করতে হয়) |
| Support/diagnostic | `sos report`, `insights-client` | `apport`, `ubuntu-bug` |
| Lifecycle | ~10 বছর (major), minor প্রতি ৬ মাস | Ubuntu LTS ৫ বছর (Pro-তে ১০+), Debian ~৫ বছর (LTS সহ) |
| Paid support | Red Hat subscription | Ubuntu Pro (Canonical) |

---

## 25.3 Certification পথ

| Certification | প্রতিষ্ঠান | ধরন | কেন |
|---|---|---|---|
| **RHCSA** (EX200) ⭐ | Red Hat | পুরো hands-on, live system-এ কাজ | Enterprise Linux admin-এর সবচেয়ে সম্মানিত entry-level |
| **RHCE** (EX294) | Red Hat | hands-on, **Ansible**-কেন্দ্রিক | automation |
| **LFCS** | Linux Foundation | hands-on, distro-নিরপেক্ষ/Ubuntu | সাশ্রয়ী, ব্যবহারিক |
| **LPIC-1 / 2 / 3** | LPI | MCQ-ভিত্তিক | distro-নিরপেক্ষ তত্ত্ব |
| **CompTIA Linux+** | CompTIA | MCQ + performance | সাধারণ |
| পরে: CKA (Kubernetes), AWS/Azure admin | CNCF, cloud | — | cloud-native |

### RHCSA-র বিষয় ↔ এই course

| RHCSA বিষয় | Module |
|---|---|
| মৌলিক tool, shell, grep, regex, archive, man | 02–07 |
| vi/vim দিয়ে edit | 05 |
| User, group, sudo, password নীতি | 08 |
| Permission, ACL, SGID shared folder | 09 |
| Package, repo, dnf | 10 |
| systemd, boot target, journal, cron/at, tuned | 11, 12, 25 |
| Root password reset, rescue | 12 |
| Partition, LVM, swap, fstab, NFS, autofs | 13, 14 |
| Network (nmcli), hostname, firewalld | 16, 18 |
| SELinux | 20 |
| SSH key, chrony | 19 |
| Shell script | 23 |
| Container (podman) | 24 |

💡 Exam-এ internet নেই, শুধু `man`। তাই `man`, `--help`, `/usr/share/doc` থেকে উত্তর বের করার অভ্যাস (Module 02) সোনার মতো দামী। Objective সবসময় Red Hat-এর অফিসিয়াল page থেকে মিলিয়ে নিন, version অনুযায়ী বদলায়।

---

## 25.4 Zero থেকে Expert: ৬ মাসের roadmap

| মাস | লক্ষ্য | Module | প্রতিদিন |
|---|---|---|---|
| **১** | Command line স্বাচ্ছন্দ্য | 01–07 | ১ ঘণ্টা; vimtutor; শুধু terminal |
| **২** | System admin মৌলিক | 08–12 | user/permission/service/boot lab |
| **৩** | Storage ও network | 13–16 | LVM, RAID, nmcli, netplan, প্রতিটা দুই distro-তে |
| **৪** | Security | 17–20 | firewall নিজে লিখুন, SELinux enforcing রেখে সব কাজ |
| **৫** | Operations | 21–24 | monitoring, "ভাঙো ও সারাও", script, Ansible |
| **৬** | Expert ও certification | 25 + capstone | RHCSA mock exam, capstone, blog/GitHub-এ লিখুন |

### Expert-এর পরের ধাপ (চাকরির বাজারে)

1. **Cloud:** AWS/Azure/GCP-তে VM, VPC, security group, IAM
2. **Container ও Kubernetes**
3. **Infrastructure as Code:** Ansible → Terraform
4. **Observability:** Prometheus, Grafana, Loki
5. **CI/CD ও Git** (এই knowledge base-এর Git ও DevOps course দেখুন)
6. **গভীর kernel/performance:** eBPF, perf, Brendan Gregg-এর বই "Systems Performance"

---

## 25.5 Capstone project: সব একসাথে ⭐

দুই VM (Rocky + Ubuntu) দিয়ে একটা ছোট production পরিবেশ বানান:

1. **Network:** দুই VM-এ static IP (nmcli ও netplan), hostname, `/etc/hosts`।
2. **User:** `ops` group, দুই admin, least-privilege sudo rule (drop-in)। Password login বন্ধ, key-only SSH, root login বন্ধ।
3. **Storage:** Rocky-তে দুই disk দিয়ে RAID 1 → তার উপর LVM → `/srv/web` (XFS) ও `/backup` (ext4), fstab-এ UUID।
4. **Web:** Rocky-তে nginx `/srv/web` থেকে, port 8443-এ HTTPS (self-signed), SELinux enforcing (fcontext + port)।
5. **Database:** Ubuntu-তে PostgreSQL, শুধু Rocky-র IP থেকে access (pg_hba + ufw)।
6. **Firewall:** Rocky firewalld (rich rule), Ubuntu ufw; এক VM-এ বিকল্প হিসেবে হাতে লেখা nftables।
7. **Security:** fail2ban, auditd watch (`/etc/passwd`, `/etc/sudoers`), Lynis score ৭৫+।
8. **Backup:** systemd timer দিয়ে প্রতিদিন: `/etc` tar, DB dump, web rsync → অন্য VM-এ; **restore পরীক্ষা**।
9. **Monitoring:** sysstat, health-check script (timer), Cockpit, (ঐচ্ছিক) Prometheus node_exporter + Grafana।
10. **Automation:** উপরের ১–৯-এর যতটা পারেন Ansible playbook-এ লিখুন, নতুন VM-এ এক command-এ পুনর্নির্মাণ করুন।
11. **Documentation:** README + runbook (৫টা সম্ভাব্য সমস্যা ও সমাধান), GitHub-এ রাখুন। এটাই আপনার portfolio।

---

## 25.6 Interview প্রশ্ন (নিজেকে যাচাই করুন)

1. `ls` command চাপার পর থেকে output আসা পর্যন্ত কী কী ঘটে?
2. Hard link ও symlink-এর পার্থক্য; inode কী?
3. Disk ৯৫% ভরা কিন্তু `du`-তে অনেক কম দেখায় — কেন ও কী করবেন?
4. Load average 8, CPU idle ৮০% — সম্ভাব্য কারণ?
5. `free`-এ free মাত্র 200MB, available 5GB — সমস্যা কি?
6. `kill -9` আর `kill -15`-এর পার্থক্য; zombie process কী?
7. Boot-এর ধাপগুলো বলুন। fstab ভুলে emergency mode থেকে কীভাবে উদ্ধার করবেন?
8. LVM-এ লাইভ অবস্থায় `/var` কীভাবে বড় করবেন? XFS ছোট করা যায়?
9. RAID 5 বনাম RAID 10; RAID কেন backup নয়?
10. iptables-এ packet INPUT বনাম FORWARD chain-এ কখন যায়? DROP বনাম REJECT?
11. firewalld-এ runtime বনাম permanent কী?
12. SELinux-এ nginx 403 দিচ্ছে, কীভাবে খুঁজবেন ও ঠিক করবেন (বন্ধ না করে)?
13. RHEL 10-এ ifcfg file কাজ করছে না কেন? কী করবেন?
14. netplan-এ `netplan try` কেন `apply`-এর চেয়ে নিরাপদ?
15. Website down — ধাপে ধাপে কীভাবে তদন্ত করবেন?
16. `sudo echo x >> /etc/file` কেন কাজ করে না?
17. SUID কী, কেন বিপজ্জনক হতে পারে?
18. cron বনাম systemd timer — কোনটা কখন?
19. `/etc/passwd`-এর ৭টা field।
20. Server হ্যাক হয়েছে সন্দেহ — প্রথম ১৫ মিনিটে কী করবেন?

উত্তর জানা না থাকলে সংশ্লিষ্ট module আবার পড়ুন। সব উত্তর এই course-এই আছে।

---

## 25.7 শেষ কথা (একজন পুরনো admin-এর কাছ থেকে)

- **Expert মানে সব মুখস্থ নয়।** Expert জানেন কোথায় খুঁজতে হবে (`man`, log, docs) আর কীভাবে চিন্তা করতে হবে।
- **ভাঙুন, সারান, লিখুন।** সবচেয়ে বেশি শিখবেন নিজের VM ভেঙে ঠিক করে।
- **দুই পরিবারই জানুন।** চাকরিতে দুটোই পাবেন।
- **Automation শিখুন।** যে কাজ তিনবার হাতে করেছেন, চতুর্থবার script/Ansible।
- **Production-কে সম্মান করুন:** backup, change window, rollback plan, একবারে একটা পরিবর্তন।
- **শেখা থামাবেন না।** Linux বদলায় (ifcfg → keyfile, iptables → nftables, sudo → sudo-rs)। Release note পড়ার অভ্যাস করুন।

শুভকামনা! 🐧

---

## ✅ Final Checkpoint

- [ ] sysctl ও tuned দিয়ে পরিমাপভিত্তিক tuning
- [ ] RHEL বনাম Debian cheat sheet না দেখে ৩০টা পার্থক্য বলতে
- [ ] Certification-এর পরিকল্পনা
- [ ] Capstone project সম্পন্ন ও GitHub-এ
- [ ] ২০টা interview প্রশ্নের উত্তর

---

[⬅ পূর্ববর্তী: Modern Admin Toolbox](24-modern-admin-toolbox.md) | [Course home](README.md)
