# Module 13: Storage Basics — Disk, Partition, Filesystem, Mount, Swap

[⬅ পূর্ববর্তী: Boot ও GRUB](12-boot-grub-kernel-rescue.md) | [Course home](README.md) | [পরবর্তী: LVM, RAID ও Network Storage ➡](14-lvm-raid-network-storage.md)

**Level:** Intermediate · **সময়:** ৩–৪ ঘণ্টা · **Hands-on:** হ্যাঁ (Module 01-এ যোগ করা extra disk লাগবে)

---

## 13.1 বড় ছবি: স্তরগুলো

```
  ফাইল  (/data/report.pdf)
    ▲
  Mount point  (/data)
    ▲
  Filesystem  (ext4 / XFS / Btrfs)    ← "খাতার সূচিপত্র": কোন file কোথায়
    ▲
  [ঐচ্ছিক] LVM logical volume / RAID / LUKS encryption
    ▲
  Partition  (/dev/sdb1)              ← disk-এর ভাগ
    ▲
  Block device  (/dev/sdb)            ← আসল disk
```

**উপমা:** Disk = জমি। Partition = জমির প্লট। Filesystem = প্লটে বানানো তাক-সহ গুদাম। Mount = গুদামের দরজা কোন রাস্তায় (`/data`) খুলবে।

---

## 13.2 Device-এর নাম

| নাম | কী |
|---|---|
| `/dev/sda`, `/dev/sdb` | SATA/SAS/USB/SCSI disk (VMware/VirtualBox-এও) |
| `/dev/sda1` | sda-র প্রথম partition |
| `/dev/nvme0n1` | NVMe SSD (controller 0, namespace 1) |
| `/dev/nvme0n1p1` | তার partition 1 |
| `/dev/vda` | KVM virtio disk (cloud VM) |
| `/dev/xvda` | Xen (পুরনো AWS) |
| `/dev/mapper/vg-lv` | LVM / encrypted device |
| `/dev/md0` | software RAID |

⚠️ `sda`/`sdb` নাম reboot-এ বদলে যেতে পারে! তাই fstab-এ **UUID** ব্যবহার করুন।

```bash
lsblk                     # ⭐ গাছ আকারে সব disk ও partition
lsblk -f                  # filesystem, UUID, mount সহ
sudo blkid                # UUID ও type
ls -l /dev/disk/by-uuid/ /dev/disk/by-id/
sudo fdisk -l             # partition table বিস্তারিত
```

`lsblk` output:

```
NAME          MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda             8:0    0   20G  0 disk
├─sda1          8:1    0    1G  0 part /boot
└─sda2          8:2    0   19G  0 part
  ├─rl-root   253:0    0   17G  0 lvm  /
  └─rl-swap   253:1    0    2G  0 lvm  [SWAP]
sdb             8:16   0    5G  0 disk           ← নতুন, খালি disk
```

নতুন disk যোগ করলেন কিন্তু দেখা যাচ্ছে না (VM-এ reboot ছাড়া)?

```bash
echo "- - -" | sudo tee /sys/class/scsi_host/host*/scan
```

---

## 13.3 Partition table: MBR বনাম GPT

| | MBR (msdos) | GPT |
|---|---|---|
| সর্বোচ্চ disk size | 2 TiB | কার্যত সীমাহীন |
| Partition সংখ্যা | 4 primary (বা extended + logical) | 128 |
| Firmware | BIOS | UEFI (BIOS-এও চলে) |
| আজকের পছন্দ | পুরনো | ⭐ GPT |

### Partition tool

| Tool | MBR | GPT | ধরন |
|---|---|---|---|
| `fdisk` | ✅ | ✅ (নতুন version) | interactive |
| `gdisk` | — | ✅ | interactive |
| `parted` | ✅ | ✅ | interactive + script, বড় disk |
| `sfdisk`/`sgdisk` | ✅ | ✅ | script |

### `fdisk` দিয়ে partition বানানো (ধাপে ধাপে)

```bash
sudo fdisk /dev/sdb
```

| Key | কাজ |
|---|---|
| `p` | বর্তমান table দেখাও |
| `g` | নতুন GPT table (`o` = MBR) |
| `n` | নতুন partition |
| `t` | type বদলাও (Linux LVM, swap...) |
| `d` | মুছো |
| `w` | ⭐ লিখে বের হও (এর আগে কিছুই disk-এ লেখা হয় না) |
| `q` | না লিখে বের হও |

উদাহরণ সেশন: `g` → `n` → Enter (নম্বর) → Enter (শুরু) → `+2G` (আকার) → `n` → Enter → Enter → Enter (বাকি সব) → `p` → `w`।

### `parted` (script-বান্ধব)

```bash
sudo parted /dev/sdc --script mklabel gpt \
  mkpart data ext4 1MiB 50% \
  mkpart logs xfs 50% 100%
sudo parted /dev/sdc print
```

Partition বানানোর পরে kernel-কে জানান: `sudo partprobe /dev/sdb` (বা `udevadm settle`)।

---

## 13.4 Filesystem

| Filesystem | বৈশিষ্ট্য | কোথায় default | Shrink (ছোট করা)? |
|---|---|---|---|
| **ext4** | পুরনো, নির্ভরযোগ্য, সব জায়গায় | 🟠 Debian/Ubuntu | ✅ (unmount করে) |
| **XFS** | বড় file ও উচ্চ throughput-এ সেরা | 🔴 RHEL পরিবার | ❌ কখনোই না (শুধু বড় করা যায়) ⭐ |
| **Btrfs** | snapshot, compression, checksum | Fedora, openSUSE | ✅ |
| **vfat** | UEFI boot partition, USB | `/boot/efi` | — |
| **swap** | RAM-এর অতিরিক্ত | — | — |

### Filesystem বানানো (format)

```bash
sudo mkfs.ext4 -L appdata /dev/sdb1
#                └─ -L = label (নাম)
sudo mkfs.xfs -L logs /dev/sdb2
sudo mkfs.xfs -f /dev/sdb2         # -f = আগের filesystem থাকলেও জোর করে
sudo mkfs.vfat -F32 /dev/sdc1
```

⚠️ `mkfs` এর আগে `lsblk` দিয়ে **দুইবার** নিশ্চিত হন সঠিক device। ভুল disk format = সব ডেটা শেষ।

---

## 13.5 Mount

```bash
sudo mkdir -p /data
sudo mount /dev/sdb1 /data          # অস্থায়ী (reboot-এ হারাবে)
mount | grep /data                  # বা findmnt /data ⭐
df -hT /data                        # -T = filesystem type
sudo umount /data                   # (u-mount, unmount নয়!)
```

"target is busy" error? কেউ ভেতরে আছে:

```bash
sudo lsof +f -- /data       # বা
sudo fuser -vm /data        # কোন process ব্যবহার করছে
```

### Mount option

| Option | কাজ |
|---|---|
| `defaults` | rw, suid, dev, exec, auto, nouser, async |
| `ro` / `rw` | read-only / read-write |
| `noexec` | এখান থেকে program চালানো যাবে না (`/tmp`-এ নিরাপত্তা) |
| `nosuid` | SUID bit কাজ করবে না |
| `nodev` | device file উপেক্ষা |
| `noatime` | পড়ার সময় access time লিখবে না (গতি বাড়ে) |
| `nofail` | ⭐ disk না পেলেও boot আটকাবে না |
| `_netdev` | network-এর পরে mount (NFS, iSCSI) |
| `x-systemd.automount` | প্রথম access-এ mount |

```bash
sudo mount -o remount,ro /data      # চলমান অবস্থায় option বদলাও
```

---

## 13.6 `/etc/fstab`: স্থায়ী mount ⭐

```
# <device>                                  <mount>  <type>  <options>          <dump> <fsck>
UUID=3f6c2a1e-8b1d-4c3e-9a77-2e5b0d1f4a10   /data    ext4    defaults,nofail    0      2
UUID=8a1b...                                /logs    xfs     defaults,noatime   0      0
/dev/mapper/vg_data-lv_db                   /var/lib/mysql  xfs  defaults        0      0
UUID=...                                    none     swap    defaults           0      0
192.168.1.50:/exports/share                 /mnt/nfs nfs     defaults,_netdev   0      0
```

| Column | মানে |
|---|---|
| 1 | কী mount করবে (UUID ⭐, LABEL=, /dev/mapper/...) |
| 2 | কোথায় |
| 3 | filesystem type |
| 4 | option |
| 5 | dump backup (প্রায় সবসময় 0) |
| 6 | boot-এ fsck ক্রম: 0 = না, 1 = root, 2 = বাকি (XFS-এ 0 দিন) |

### fstab নিরাপদে edit করার নিয়ম (production-এ বাধ্যতামূলক) ⭐

```bash
sudo cp /etc/fstab /etc/fstab.bak
sudo blkid /dev/sdb1                 # UUID copy করুন
sudo vim /etc/fstab                  # লাইন যোগ
sudo findmnt --verify                # ⭐ syntax ও device যাচাই
sudo systemctl daemon-reload         # systemd-কে নতুন fstab জানাও
sudo mount -a                        # fstab-এর সব mount করো — error না এলে reboot নিরাপদ
df -h
```

`mount -a` error দিলে **reboot করবেন না**: ঠিক না করে reboot = emergency mode (Module 12)।

---

## 13.7 Disk space: `df` ও `du`

```bash
df -h                  # filesystem অনুযায়ী ব্যবহার
df -i                  # ⭐ inode ব্যবহার (অনেক ছোট file → জায়গা থাকলেও "No space left")
du -sh /var/*          # কোন folder বড়
du -xh / --max-depth=1 2>/dev/null | sort -h | tail
ncdu /                 # interactive (Module 24)
```

### "Disk full" কিন্তু `du`-তে জায়গা মেলে না?

মুছে ফেলা file কোনো process এখনও খুলে রেখেছে (প্রায়ই log):

```bash
sudo lsof +L1 | grep deleted        # মুছে ফেলা কিন্তু খোলা file
sudo systemctl restart <service>    # জায়গা ফেরত আসবে
# বা restart ছাড়া: : > /proc/<PID>/fd/<FD>  (file খালি করো)
```

💡 Log file খালি করতে মুছবেন না, truncate করুন: `sudo truncate -s 0 /var/log/big.log`।

---

## 13.8 Swap

Swap = RAM ভরে গেলে disk-এ অস্থায়ী জায়গা। ধীর, কিন্তু OOM crash থেকে বাঁচায়।

```bash
swapon --show
free -h

# Swap file বানানো (partition লাগে না) ⭐
sudo fallocate -l 2G /swapfile       # (Btrfs/কিছু XFS-এ dd ব্যবহার করুন)
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap defaults 0 0' | sudo tee -a /etc/fstab

# Swappiness: kernel কতটা আগ্রহী swap ব্যবহারে (0–200, default 60)
cat /proc/sys/vm/swappiness
echo 'vm.swappiness=10' | sudo tee /etc/sysctl.d/99-swap.conf && sudo sysctl --system
```

আধুনিক বিকল্প: **zram** (RAM-এর ভেতরে compressed swap) — Fedora-তে default, Ubuntu-তে `zram-tools`/`systemd-zram-generator`।

---

## 13.9 Filesystem check ও মেরামত

| | ext4 | XFS |
|---|---|---|
| পরীক্ষা/মেরামত | `sudo fsck.ext4 -f /dev/sdb1` (বা `e2fsck`) | `sudo xfs_repair /dev/sdb2` |
| শুধু দেখো, বদলাবে না | `e2fsck -n` | `xfs_repair -n` |
| তথ্য | `sudo tune2fs -l /dev/sdb1` | `xfs_info /data` |
| Label বদলাও | `e2label /dev/sdb1 newname` | `xfs_admin -L newname /dev/sdb2` |
| Reserved block (root-এর জন্য ৫%) কমাও | `tune2fs -m 1 /dev/sdb1` | — |

⚠️ **সবসময় unmount করে** fsck চালান। mounted filesystem-এ fsck = ক্ষতি।

---

## ✅ Checkpoint

- [ ] `lsblk -f`, `blkid` দিয়ে disk ও UUID চেনা
- [ ] GPT বনাম MBR; `fdisk`/`parted` দিয়ে partition বানানো
- [ ] ext4 বনাম XFS (XFS shrink হয় না!)
- [ ] `mount`, `umount`, `findmnt`, "target is busy" সমাধান
- [ ] fstab-এ UUID ও `nofail` দিয়ে লাইন যোগ, `findmnt --verify` ও `mount -a` দিয়ে যাচাই
- [ ] `df -i` ও `lsof +L1` দিয়ে লুকানো disk full সমস্যা
- [ ] Swap file বানানো

## 🧪 Practice

1. `/dev/sdb`-এ GPT দিয়ে ২টা partition বানান: 2G ext4 (`/data`) ও বাকিটা XFS (`/logs`)।
2. দুটো UUID দিয়ে fstab-এ যোগ করুন, `findmnt --verify` ও `mount -a`, তারপর reboot করে যাচাই।
3. `/data`-এ ১০০,০০০টা খালি file বানিয়ে (`touch /data/f{1..100000}`) `df -i` দেখুন।
4. একটা বড় file খুলে রাখা অবস্থায় (`tail -f /data/big &`) সেটা মুছে `df` ও `lsof +L1` দেখুন।
5. 1G swap file যোগ করে `free -h` দিয়ে যাচাই।
6. `/logs`-কে `noexec` দিয়ে remount করে একটা script চালানোর চেষ্টা করুন।

---

[⬅ পূর্ববর্তী: Boot ও GRUB](12-boot-grub-kernel-rescue.md) | [Course home](README.md) | [পরবর্তী: LVM, RAID ও Network Storage ➡](14-lvm-raid-network-storage.md)
