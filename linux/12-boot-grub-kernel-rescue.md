# Module 12: Boot Process, GRUB, Kernel ও Rescue

[⬅ পূর্ববর্তী: Process ও systemd](11-processes-systemd-scheduling.md) | [Course home](README.md) | [পরবর্তী: Storage Basics ➡](13-storage-basics.md)

**Level:** Intermediate → Advanced · **সময়:** ৩ ঘণ্টা · **Hands-on:** হ্যাঁ (VM snapshot নিন!)

---

## 12.1 Boot-এর ধাপ: power button থেকে login

```
① Firmware (BIOS / UEFI)
   └─ hardware পরীক্ষা (POST), boot disk খোঁজে
② Bootloader (GRUB2)  [UEFI-তে: shim → grubx64.efi, Secure Boot]
   └─ menu দেখায়, kernel + initramfs RAM-এ তোলে
③ Kernel
   └─ hardware চেনে, initramfs mount করে
④ initramfs (ছোট অস্থায়ী root filesystem)
   └─ আসল root disk খুঁজে বের করতে driver দেয় (LVM, RAID, encryption)
⑤ systemd (PID 1)
   └─ default.target অনুযায়ী সব service চালু করে
⑥ Login prompt / GUI
```

**উপমা:** ① দারোয়ান বাড়ির তালা খোলে, ② receptionist ঠিক করে কোন অফিসে যাবেন, ③ ম্যানেজার আসেন, ④ তাঁর সহকারী দরকারি চাবি এনে দেন, ⑤ ম্যানেজার সব কর্মীকে কাজে লাগান।

```bash
systemd-analyze                  # boot-এ মোট কত সময়
systemd-analyze blame | head     # কোন service সবচেয়ে বেশি সময় নিল
systemd-analyze critical-chain   # boot-এর ধীর পথ
ls /sys/firmware/efi && echo UEFI || echo BIOS   # কোন firmware
```

---

## 12.2 systemd target (পুরনো runlevel)

| Target | পুরনো runlevel | মানে |
|---|---|---|
| `poweroff.target` | 0 | বন্ধ |
| `rescue.target` | 1 | single-user, মৌলিক filesystem mount, root password লাগে |
| `emergency.target` | — | আরও কম: শুধু root read-only, প্রায় কিছুই চালু না |
| `multi-user.target` | 3 | Server-এর সাধারণ অবস্থা (network, GUI নেই) |
| `graphical.target` | 5 | GUI desktop |
| `reboot.target` | 6 | reboot |

```bash
systemctl get-default
sudo systemctl set-default multi-user.target     # server-এ GUI বন্ধ
sudo systemctl isolate rescue.target             # এখনই rescue-তে যাও
```

---

## 12.3 GRUB2

| বিষয় | 🟠 Debian/Ubuntu | 🔴 RHEL পরিবার |
|---|---|---|
| Admin-এর config | `/etc/default/grub` | `/etc/default/grub` |
| তৈরি হওয়া file (হাত দেবেন না) | `/boot/grub/grub.cfg` | `/boot/grub2/grub.cfg` (UEFI-তেও; EFI folder-এর grub.cfg এটাকে নির্দেশ করে) |
| Config regenerate | `sudo update-grub` | `sudo grub2-mkconfig -o /boot/grub2/grub.cfg` |
| Kernel argument বদলানো | `/etc/default/grub` এ `GRUB_CMDLINE_LINUX` → `update-grub` | ⭐ `sudo grubby --update-kernel=ALL --args="..."` |
| Kernel entry | grub.cfg-এ | BLS: `/boot/loader/entries/*.conf` |

### `/etc/default/grub` এর দরকারি লাইন

```bash
GRUB_TIMEOUT=5                       # menu কত সেকেন্ড দেখাবে
GRUB_DEFAULT=0                       # কোন entry default (বা saved)
GRUB_CMDLINE_LINUX="quiet splash"    # সব kernel-এ যাবে এমন argument
```

### RHEL-এ `grubby` (খুব কাজের)

```bash
sudo grubby --default-kernel                # default kernel
sudo grubby --info=ALL | grep -E "^kernel|^args"
sudo grubby --set-default /boot/vmlinuz-5.14.0-503.el9.x86_64
sudo grubby --update-kernel=ALL --args="console=ttyS0"      # argument যোগ
sudo grubby --update-kernel=ALL --remove-args="quiet"
```

### Boot-এর সময় GRUB menu-তে edit (অস্থায়ী)

1. Boot-এর সময় GRUB menu আসলে entry-তে দাঁড়িয়ে **`e`** চাপুন। (Ubuntu-তে menu লুকানো থাকলে BIOS-এ `Shift`, UEFI-তে `Esc` ধরে রাখুন।)
2. `linux` দিয়ে শুরু হওয়া লাইনের শেষে argument যোগ করুন।
3. **`Ctrl + X`** চাপুন boot করতে। পরিবর্তন শুধু এই একবারের জন্য।

| Kernel argument | কাজ |
|---|---|
| `systemd.unit=rescue.target` | rescue mode |
| `systemd.unit=emergency.target` | emergency mode |
| `rd.break` | initramfs-এ থামো (root password reset, RHEL) |
| `init=/bin/bash` | systemd ছাড়াই সরাসরি shell (শেষ উপায়) |
| `single` বা `1` | পুরনো উপায়ে single-user |
| `nomodeset` | graphics driver সমস্যা এড়াও |

---

## 12.4 ⭐ Root password ভুলে গেছেন? (RHCSA-র ক্লাসিক কাজ)

### 🔴 RHEL / Rocky / Alma (rd.break পদ্ধতি)

1. GRUB-এ `e` → `linux` লাইনের শেষে `rd.break` যোগ → `Ctrl+X`
2. initramfs shell-এ:

```bash
mount -o remount,rw /sysroot     # আসল root এখন /sysroot-এ, read-only; লেখার যোগ্য করো
chroot /sysroot                  # আসল system-এর ভেতরে ঢোকো
passwd root                      # নতুন password
touch /.autorelabel              # ⭐ SELinux: পরের boot-এ পুরো label ঠিক করবে (না দিলে login ভাঙবে)
exit
exit                             # boot চলবে (relabel-এ কয়েক মিনিট লাগতে পারে)
```

### 🟠 Ubuntu/Debian

1. GRUB-এ `e` → `linux` লাইনে `ro` কে `rw` করুন, শেষে `init=/bin/bash` যোগ → `Ctrl+X`
2. Shell-এ:

```bash
passwd root          # বা passwd rahim
sync
exec /sbin/init      # বা reboot -f
```

⚠️ এ থেকেই বোঝা যায়: **physical/console access = পূর্ণ access**। Production-এ GRUB password, disk encryption (LUKS) আর console নিরাপদ রাখুন।

---

## 12.5 Kernel ও kernel module

```bash
uname -r                       # চলমান kernel
ls /boot/vmlinuz-*             # installed kernel
rpm -q kernel                  # 🔴 সব kernel package
dpkg -l 'linux-image*'         # 🟠
```

**Kernel module** = kernel-এর plug-in (driver, filesystem, feature), দরকার হলে load হয়।

| Command | কাজ |
|---|---|
| `lsmod` | load হওয়া module |
| `modinfo e1000` | module-এর তথ্য ও parameter |
| `sudo modprobe br_netfilter` | load (dependency সহ) |
| `sudo modprobe -r module` | সরাও |
| `/etc/modules-load.d/k8s.conf` | boot-এ load করতে নাম লিখুন |
| `/etc/modprobe.d/blacklist.conf` | `blacklist nouveau` — কখনো load করবে না |

```bash
# উদাহরণ: Kubernetes-এর জন্য স্থায়ীভাবে
echo -e "overlay\nbr_netfilter" | sudo tee /etc/modules-load.d/k8s.conf
```

### `dmesg`: kernel-এর ডায়েরি

```bash
sudo dmesg -T | tail -30       # -T = মানুষের পড়ার মতো সময়
sudo dmesg -T -l err,warn      # শুধু error/warning
sudo dmesg -w                  # লাইভ (USB/disk লাগালে কী হয় দেখুন)
```

এখানে দেখবেন: disk error, OOM killer, network link up/down, hardware সমস্যা।

### initramfs আবার বানানো

| 🟠 Debian/Ubuntu | 🔴 RHEL |
|---|---|
| `sudo update-initramfs -u` | `sudo dracut -f` |
| `-k all` = সব kernel | `--regenerate-all` |

কখন লাগে: storage driver যোগ, LUKS/LVM/RAID config বদলানো, `/etc/fstab`-এর root-সংক্রান্ত পরিবর্তন।

### আগের kernel-এ ফেরা

নতুন kernel-এ সমস্যা? GRUB menu থেকে পুরনো kernel বেছে নিন। স্থায়ী করতে `grubby --set-default` (RHEL) বা `GRUB_DEFAULT` (Debian)। এজন্যই package manager সাধারণত ২-৩টা kernel রেখে দেয়।

---

## 12.6 Boot সমস্যা ও rescue

| লক্ষণ | সম্ভাব্য কারণ | কী করবেন |
|---|---|---|
| `grub>` বা `grub rescue>` prompt | GRUB config/disk-এর অবস্থান ভুল | Live ISO → chroot → `grub2-install`/`grub-install` + config regenerate |
| "Kernel panic - VFS: Unable to mount root fs" | initramfs-এ driver নেই, root ভুল | পুরনো kernel দিয়ে boot, initramfs regenerate |
| Emergency mode: "You are in emergency mode" | ⭐ প্রায়ই `/etc/fstab`-এ ভুল (disk নেই, UUID ভুল) | root password দিয়ে ঢুকুন → `journalctl -xb` → `mount -o remount,rw /` → fstab ঠিক → `systemctl daemon-reload` → reboot |
| Boot অনেক ধীর | কোনো service timeout (প্রায়ই network-wait বা NFS) | `systemd-analyze blame` |
| Login-এর পরে সাথে সাথে বের করে দেয় (RHEL) | SELinux label ভাঙা | rescue থেকে `touch /.autorelabel` |

### Live ISO দিয়ে chroot rescue (সবচেয়ে শক্তিশালী উপায়)

```bash
# Live/rescue ISO থেকে boot করে:
lsblk                                   # disk চিনুন
sudo mount /dev/sda2 /mnt               # root partition (LVM হলে /dev/mapper/rl-root)
sudo mount /dev/sda1 /mnt/boot          # আলাদা /boot থাকলে
sudo mount /dev/sda1 /mnt/boot/efi      # UEFI হলে EFI partition (layout অনুযায়ী)
for d in dev proc sys run; do sudo mount --bind /$d /mnt/$d; done
sudo chroot /mnt
# এখন আপনি ভাঙা system-এর ভেতরে: grub reinstall, passwd, fstab fix, initramfs সব করা যায়
```

> 🔴 RHEL ISO-তে "Troubleshooting → Rescue a Red Hat Enterprise Linux system" মেনু এটা স্বয়ংক্রিয়ভাবে `/mnt/sysroot`-এ করে দেয়।

---

## 12.7 Shutdown ও reboot

```bash
sudo systemctl reboot
sudo shutdown -r +10 "Kernel update, 10 মিনিটে reboot"   # সবাইকে সতর্ক করে
sudo shutdown -c                                        # বাতিল
sudo shutdown -h now
```

---

## ✅ Checkpoint

- [ ] Boot-এর ৬টা ধাপ ক্রমানুসারে বলতে
- [ ] Target বদলাতে ও rescue/emergency-র পার্থক্য
- [ ] `/etc/default/grub` + `update-grub`/`grub2-mkconfig`, এবং `grubby`
- [ ] RHEL ও Ubuntu দুটোতেই root password reset
- [ ] `lsmod`, `modprobe`, `dmesg -T`, `dracut -f`/`update-initramfs -u`
- [ ] fstab ভুলের কারণে emergency mode থেকে উদ্ধার

## 🧪 Practice (snapshot নিয়ে!)

1. দুই VM-এ `systemd-analyze blame` চালিয়ে সবচেয়ে ধীর ৩টা service চিহ্নিত করুন।
2. Rocky VM-এ `rd.break` দিয়ে root password reset করুন (`/.autorelabel` সহ)।
3. Ubuntu VM-এ `init=/bin/bash` দিয়ে একই কাজ।
4. ইচ্ছে করে `/etc/fstab`-এ একটা ভুল UUID-এর লাইন যোগ করে reboot করুন, emergency mode থেকে ঠিক করুন।
5. GRUB_TIMEOUT 10 করুন, distro অনুযায়ী সঠিক command দিয়ে config regenerate করুন।
6. Live ISO দিয়ে boot করে chroot করার অভ্যাস করুন।

---

[⬅ পূর্ববর্তী: Process ও systemd](11-processes-systemd-scheduling.md) | [Course home](README.md) | [পরবর্তী: Storage Basics ➡](13-storage-basics.md)
