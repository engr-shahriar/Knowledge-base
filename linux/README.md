# Linux Administrator: শূন্য থেকে Expert

> ২০ বছরের অভিজ্ঞ একজন Linux Architect-এর দৃষ্টিভঙ্গি থেকে লেখা ধাপে ধাপে একটি পূর্ণাঙ্গ course।
> শুরু করতে Linux সম্পর্কে কিছুই জানার দরকার **নেই**। প্রতিটি command-এর প্রতিটি অংশ ও option কী করে, উদাহরণ দিয়ে ব্যাখ্যা করা হয়েছে। প্রতিটি জায়গায় **Red Hat (RHEL, Rocky, Alma)** আর **Debian/Ubuntu** পরিবারের পার্থক্য আলাদা করে দেখানো হয়েছে।

---

## এই course কীভাবে ব্যবহার করবেন

1. **দুটো VM বানান:** একটা Ubuntu Server, একটা Rocky/AlmaLinux ([Module 01](01-introduction-and-lab-setup.md))। প্রতিটি command দুটোতেই চালান।
2. **ক্রমানুসারে এগোন।** প্রতিটি module আগেরটার উপর দাঁড়িয়ে।
3. **Copy-paste না করে টাইপ করুন**, অন্তত প্রথমবার।
4. **VM-এর snapshot নিন** ঝুঁকিপূর্ণ কাজের আগে (boot, storage, firewall)।
5. **প্রতিটি module-এর শেষে Checkpoint ও Practice করুন।** আসল শেখা সেখানেই।
6. কাজের সময় **[Master Cheat Sheet](25-expert-path-and-cheatsheet.md) (section 25.2)** খোলা রাখুন।

### চিহ্নগুলোর মানে

| চিহ্ন | মানে |
|---|---|
| `command` | Terminal-এ টাইপ করে Enter |
| `$` / `#` prompt | সাধারণ user / root (prompt টাইপ করবেন না) |
| 🔴 **RHEL** | Red Hat পরিবারে (RHEL, Rocky, Alma, Fedora, CentOS Stream) |
| 🟠 **Debian/Ubuntu** | Debian পরিবারে |
| ⭐ | খুব গুরুত্বপূর্ণ / প্রতিদিন লাগে |
| 💡 | অভিজ্ঞতা থেকে টিপস |
| ⚠️ | সতর্কতা: চালানোর আগে পড়ুন |
| 🧪 | হাতে-কলমে অনুশীলন |

---

## Roadmap

### Level 1: Beginner (কিছুই না জানা → command line-এ স্বচ্ছন্দ)

| # | Module | যা শিখবেন |
|---|---|---|
| 01 | [Linux পরিচিতি ও Lab তৈরি](01-introduction-and-lab-setup.md) | Kernel, distro, Debian বনাম RHEL পরিবার, VM/WSL lab |
| 02 | [Shell, Command-এর গঠন ও Filesystem](02-shell-and-filesystem.md) | Command anatomy, man/tldr, FHS, চলাফেরা, shortcut, quoting |
| 03 | [File, Link, find ও Archive](03-files-links-find-archives.md) | cp/mv/rm, inode, hard/soft link, `find` গভীরে, tar/gzip/zstd |
| 04 | [Text দেখা, Redirection, Pipe ও nano](04-text-viewing-pipes-nano.md) | less, tail -f, stdin/stdout/stderr, pipe, sort/uniq/cut/xargs, nano |
| 05 | [Vim in Depth](05-vim-in-depth.md) | Mode, operator+motion, search, `:%s`, `:g`, visual block, macro, vimrc |
| 06 | [grep ও Regular Expression](06-grep-and-regex.md) | grep-এর সব option, regex ধাপে ধাপে, ripgrep |
| 07 | [sed, awk ও Text Processing](07-sed-awk-text-processing.md) | sed in-place edit, address, capture group; awk field, array, report |

### Level 2: Intermediate (System administration)

| # | Module | যা শিখবেন |
|---|---|---|
| 08 | [User, Group ও sudo](08-users-groups-sudo.md) | passwd/shadow, useradd/usermod, chage, sudoers, sudo-rs |
| 09 | [Permission, Ownership ও ACL](09-permissions-acl.md) | rwx, octal, umask, SUID/SGID/sticky, setfacl, chattr |
| 10 | [Package Management: apt বনাম dnf](10-package-management.md) | পাশাপাশি command, repo, EPEL, rpm/dpkg, auto-update |
| 11 | [Process, systemd, journalctl ও Scheduling](11-processes-systemd-scheduling.md) | ps/top/signal, systemctl, নিজের service, journalctl, cron, systemd timer |
| 12 | [Boot, GRUB, Kernel ও Rescue](12-boot-grub-kernel-rescue.md) | Boot ধাপ, target, GRUB/grubby, root password reset, dracut, chroot rescue |

### Level 3: Advanced (Storage ও Network)

| # | Module | যা শিখবেন |
|---|---|---|
| 13 | [Storage Basics](13-storage-basics.md) | lsblk, GPT, fdisk/parted, ext4 বনাম XFS, mount, fstab, swap, disk full |
| 14 | [LVM, RAID, Encryption ও Network Storage](14-lvm-raid-network-storage.md) | PV/VG/LV, লাইভ resize, snapshot, mdadm, LUKS, NFS, Samba |
| 15 | [Networking Fundamentals ও Tool](15-networking-fundamentals.md) | CIDR, ip, ss, dig, mtr, curl, tcpdump, স্তরভিত্তিক troubleshoot |
| 16 | [Network Configuration](16-network-configuration.md) | **netplan, NetworkManager (nmcli/nmtui), sysconfig ifcfg, ifupdown**, bond/VLAN/bridge |

### Level 4: Expert (Security ও Operations)

| # | Module | যা শিখবেন |
|---|---|---|
| 17 | [iptables in Depth](17-iptables-in-depth.md) | Table/chain/packet flow, conntrack, পূর্ণ firewall, NAT, ipset, persistence |
| 18 | [Modern Firewall: nftables, firewalld ও ufw](18-nftables-firewalld-ufw.md) | nft ruleset ও set, firewalld zone/rich rule, ufw, তুলনা |
| 19 | [SSH, Remote Admin ও Backup](19-ssh-remote-backup.md) | Key auth, ssh config, hardening, tunnel, rsync, 3-2-1, restic, chrony |
| 20 | [Security Hardening](20-security-hardening.md) | SELinux in depth, AppArmor, fail2ban, auditd, hardening checklist |
| 21 | [Log ও Performance Monitoring](21-logs-and-monitoring.md) | journald/rsyslog, logrotate, USE পদ্ধতি, vmstat/iostat/sar, OOM |
| 22 | [Troubleshooting Playbook](22-troubleshooting-playbook.md) | ১০টা বাস্তব scenario: web down, disk full, slow, SSH, DNS, hacked |
| 23 | [Bash Scripting for Admins](23-bash-scripting-for-admins.md) | Safe script, test, loop, function, trap, বাস্তব admin script |
| 24 | [Modern Admin Toolbox](24-modern-admin-toolbox.md) | tmux, htop/btop, ncdu, rg/fd/bat/fzf, jq, Cockpit, Ansible, Podman, etckeeper |
| 25 | [Expert Path ও Master Cheat Sheet](25-expert-path-and-cheatsheet.md) | sysctl/tuned, RHEL বনাম Debian cheat sheet, RHCSA, roadmap, capstone, interview |

---

## বিশেষ বিষয় কোথায় পাবেন

| বিষয় | Module |
|---|---|
| RHEL বনাম Debian পার্থক্য (একসাথে) | [25.2](25-expert-path-and-cheatsheet.md) |
| netplan / nmcli / ifcfg / interfaces | [16](16-network-configuration.md) |
| iptables / nftables / firewalld / ufw | [17](17-iptables-in-depth.md), [18](18-nftables-firewalld-ufw.md) |
| Storage, LVM, RAID | [13](13-storage-basics.md), [14](14-lvm-raid-network-storage.md) |
| grep, sed, awk, vim, nano | [04](04-text-viewing-pipes-nano.md)–[07](07-sed-awk-text-processing.md) |
| Troubleshooting | [22](22-troubleshooting-playbook.md) (+ প্রতিটি module-এর শেষাংশ) |

---

> Version তথ্য ডিসেম্বর ২০২৬ অনুযায়ী যাচাই করা: Ubuntu 26.04 LTS / 24.04 LTS, Debian 13, RHEL/Rocky/Alma 9 ও 10। Linux দ্রুত বদলায়, তাই নতুন release-এর release note দেখে নিন।
