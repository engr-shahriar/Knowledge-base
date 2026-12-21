# Module 14: LVM, RAID, Encryption ও Network Storage

[⬅ পূর্ববর্তী: Storage Basics](13-storage-basics.md) | [Course home](README.md) | [পরবর্তী: Networking Fundamentals ➡](15-networking-fundamentals.md)

**Level:** Intermediate → Advanced · **সময়:** ৪ ঘণ্টা · **Hands-on:** হ্যাঁ (২–৩টা extra disk)

---

## 14.1 LVM কেন?

সাধারণ partition-এর সমস্যা: একবার বানালে আকার বদলানো কঠিন, এক disk-এর বাইরে যাওয়া যায় না।

**LVM (Logical Volume Manager)** = disk-এর উপর একটা নমনীয় স্তর।

**উপমা:** কয়েকটা পানির ট্যাঙ্ক (disk) এক বিশাল জলাধারে (VG) ঢালা হলো। তারপর সেই জলাধার থেকে যত খুশি বোতল (LV) ভরা যায়, পরে বোতল বড়ও করা যায়, নতুন ট্যাঙ্ক যোগ করে জলাধারও বাড়ানো যায়।

```
  /data (ext4)       /var/lib/mysql (xfs)        ← filesystem
     │                     │
  ┌──┴─────┐         ┌─────┴──────┐
  │ lv_data│         │   lv_db    │              ← Logical Volume (LV)
  └──┬─────┘         └─────┬──────┘
  ┌──┴─────────────────────┴──────┐
  │        vg_app (15G)           │              ← Volume Group (VG)
  └──┬──────────┬──────────┬──────┘
  ┌──┴──┐    ┌──┴──┐    ┌──┴──┐
  │/dev/│    │/dev/│    │/dev/│                  ← Physical Volume (PV)
  │ sdb │    │ sdc │    │ sdd │
  └─────┘    └─────┘    └─────┘
```

| স্তর | পুরো নাম | তৈরি | দেখা | বিস্তারিত |
|---|---|---|---|---|
| PV | Physical Volume | `pvcreate` | `pvs` | `pvdisplay` |
| VG | Volume Group | `vgcreate` | `vgs` | `vgdisplay` |
| LV | Logical Volume | `lvcreate` | `lvs` | `lvdisplay` |

💡 RHEL installer default-এ LVM ব্যবহার করে (`rl-root`, `rhel-root`)। Ubuntu Server installer-ও LVM বিকল্প দেয় (`ubuntu-vg/ubuntu-lv`)।

---

## 14.2 LVM: শুরু থেকে শেষ (পুরো ল্যাব)

```bash
# ১. PV বানাও (পুরো disk বা partition)
sudo pvcreate /dev/sdb /dev/sdc
sudo pvs

# ২. VG বানাও
sudo vgcreate vg_app /dev/sdb /dev/sdc
sudo vgs
#  VG     #PV #LV #SN Attr   VSize VFree
#  vg_app   2   0   0 wz--n- 9.99g 9.99g

# ৩. LV বানাও
sudo lvcreate -n lv_data -L 3G vg_app
#              │          └─ -L = নির্দিষ্ট আকার
#              └─ -n = নাম
sudo lvcreate -n lv_db -l 50%FREE vg_app
#                       └─ -l (ছোট হাতের) = extent / শতাংশে: বাকি জায়গার ৫০%
sudo lvs

# ৪. Filesystem ও mount
sudo mkfs.ext4 /dev/vg_app/lv_data
sudo mkfs.xfs  /dev/vg_app/lv_db
sudo mkdir -p /data /db
echo '/dev/mapper/vg_app-lv_data /data ext4 defaults 0 2' | sudo tee -a /etc/fstab
echo '/dev/mapper/vg_app-lv_db   /db   xfs  defaults 0 0' | sudo tee -a /etc/fstab
sudo systemctl daemon-reload && sudo mount -a
```

LV-এর path দুইভাবে লেখা যায়: `/dev/vg_app/lv_data` = `/dev/mapper/vg_app-lv_data`।

---

## 14.3 LV বড় করা (সবচেয়ে বেশি দরকারি কাজ) ⭐

"Disk full, এখনই জায়গা লাগবে!" — LVM থাকলে downtime ছাড়াই:

```bash
sudo vgs                                   # VFree-তে জায়গা আছে?
sudo lvextend -r -L +2G /dev/vg_app/lv_data
#              │   └─ +2G = ২GB বাড়াও (+ ছাড়া লিখলে মোট আকার)
#              └─ -r = --resizefs: filesystem-ও একসাথে বড় করো ⭐ (ext4 ও XFS দুটোতেই কাজ করে)

sudo lvextend -r -l +100%FREE /dev/vg_app/lv_db    # সব বাকি জায়গা দাও
df -h /data /db
```

`-r` ভুলে গেলে আলাদা করে filesystem বড় করুন:

| Filesystem | Command |
|---|---|
| ext4 | `sudo resize2fs /dev/vg_app/lv_data` |
| XFS | `sudo xfs_growfs /db` (⚠️ mount point দিন, device নয়) |

### VG-তে জায়গা নেই? নতুন disk যোগ করুন

```bash
sudo pvcreate /dev/sdd
sudo vgextend vg_app /dev/sdd
sudo lvextend -r -L +5G /dev/vg_app/lv_data
```

### Cloud-এ disk বড় করা (AWS EBS / Azure disk resize-এর পরে)

```bash
sudo growpart /dev/nvme0n1 3        # partition 3 বাড়াও (cloud-utils-growpart package)
sudo pvresize /dev/nvme0n1p3        # PV-কে জানাও
sudo lvextend -r -l +100%FREE /dev/mapper/rl-root
```

---

## 14.4 LV ছোট করা (সাবধানে!)

- **XFS: ছোট করা অসম্ভব।** backup → নতুন ছোট LV → restore।
- **ext4:** unmount করে করা যায়।

```bash
sudo umount /data
sudo lvreduce -r -L 2G /dev/vg_app/lv_data    # -r fsck ও resize2fs নিজেই চালায়
sudo mount /data
```

⚠️ সবসময় আগে backup।

---

## 14.5 LVM Snapshot ও অন্যান্য

```bash
# Snapshot: এই মুহূর্তের "ছবি" (upgrade-এর আগে নিরাপত্তা)
sudo lvcreate -s -n snap_data -L 1G /dev/vg_app/lv_data
#              └─ -s = snapshot; -L = পরিবর্তন রাখার জায়গা
sudo mount -o ro /dev/vg_app/snap_data /mnt   # (XFS হলে -o ro,nouuid)

# ফেরত যাও (merge): মূল LV snapshot-এর অবস্থায় ফিরবে
sudo umount /data
sudo lvconvert --merge /dev/vg_app/snap_data

# মুছো
sudo lvremove /dev/vg_app/snap_data

# Disk সরিয়ে নেওয়া (ডেটা অন্য PV-তে সরাও, তারপর বাদ দাও)
sudo pvmove /dev/sdb
sudo vgreduce vg_app /dev/sdb
sudo pvremove /dev/sdb
```

**Thin provisioning:** `lvcreate --type thin-pool` — আসলে যতটুকু লেখা হয় ততটুকু জায়গা নেয়।

---

## 14.6 Software RAID: `mdadm`

**RAID** = একাধিক disk মিলে গতি বা নিরাপত্তা (বা দুটোই)।

| Level | ন্যূনতম disk | কী করে | নিরাপত্তা | ব্যবহারযোগ্য জায়গা |
|---|---|---|---|---|
| RAID 0 | 2 | stripe: ডেটা ভাগ করে সব disk-এ | ❌ একটা গেলে সব শেষ | 100% |
| RAID 1 | 2 | mirror: হুবহু কপি | ✅ একটা disk যেতে পারে | 50% |
| RAID 5 | 3 | stripe + parity | ✅ একটা disk | (n-1)/n |
| RAID 6 | 4 | stripe + দুই parity | ✅ দুটো disk | (n-2)/n |
| RAID 10 | 4 | mirror-এর উপর stripe | ✅ প্রতি mirror-এ একটা | 50% |

⚠️ **RAID backup নয়!** ভুল করে মুছে ফেলা file সব disk থেকে একসাথে মুছে যায়।

```bash
sudo dnf install mdadm    # বা apt install mdadm

# RAID 1 বানাও
sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdb /dev/sdc
cat /proc/mdstat                       # ⭐ অবস্থা ও sync অগ্রগতি
sudo mdadm --detail /dev/md0

sudo mkfs.xfs /dev/md0
sudo mount /dev/md0 /raid

# Config স্থায়ী করো
sudo mdadm --detail --scan | sudo tee -a /etc/mdadm.conf          # 🔴 RHEL
sudo mdadm --detail --scan | sudo tee -a /etc/mdadm/mdadm.conf    # 🟠 Debian
sudo update-initramfs -u    # 🟠  /  sudo dracut -f  # 🔴

# Disk নষ্ট হলে বদলানো
sudo mdadm /dev/md0 --fail /dev/sdc --remove /dev/sdc
sudo mdadm /dev/md0 --add /dev/sdd     # নতুন disk, স্বয়ংক্রিয় rebuild
watch cat /proc/mdstat
```

`/proc/mdstat`-এ `[UU]` = দুটো disk ঠিক; `[U_]` = একটা নষ্ট (degraded)!

💡 LVM নিজেও RAID করতে পারে (`lvcreate --type raid1 -m1`)। Hardware RAID controller-এর জন্য vendor tool (`storcli`, `ssacli`) লাগে।

---

## 14.7 Disk encryption: LUKS

```bash
sudo cryptsetup luksFormat /dev/sde          # ⚠️ সব ডেটা মুছে encrypt (YES বড় হাতে লিখতে হয়)
sudo cryptsetup open /dev/sde secure_data    # passphrase দিয়ে খোলো → /dev/mapper/secure_data
sudo mkfs.ext4 /dev/mapper/secure_data
sudo mount /dev/mapper/secure_data /secure
sudo cryptsetup luksDump /dev/sde            # header তথ্য
sudo umount /secure && sudo cryptsetup close secure_data
```

Boot-এ খুলতে: `/etc/crypttab` (`secure_data UUID=... none`) + fstab।

---

## 14.8 Stratis (RHEL) ও Btrfs (এক নজরে)

- **Stratis** (RHEL 8+): LVM + XFS-এর উপর সহজ pool-ভিত্তিক ব্যবস্থাপনা, thin provisioning ও snapshot। `stratis pool create pool1 /dev/sdf`, `stratis fs create pool1 fs1`। RHCSA-তে আসতে পারে।
- **Btrfs**: filesystem-এর ভেতরেই volume, snapshot, compression। `btrfs subvolume create`, `btrfs subvolume snapshot`।

---

## 14.9 Network storage: NFS ও Samba

### NFS (Linux ↔ Linux)

**Server:**

```bash
sudo dnf install nfs-utils           # 🔴   /  sudo apt install nfs-kernel-server  # 🟠
sudo mkdir -p /exports/share
echo "/exports/share 192.168.56.0/24(rw,sync,no_root_squash)" | sudo tee -a /etc/exports
#     └─ কী share করবে    └─ কাকে                └─ option
sudo exportfs -rav                    # exports আবার পড়ো
sudo systemctl enable --now nfs-server
sudo firewall-cmd --add-service={nfs,mountd,rpc-bind} --permanent && sudo firewall-cmd --reload   # 🔴
```

| Export option | মানে |
|---|---|
| `rw` / `ro` | লেখা / শুধু পড়া |
| `sync` | নিরাপদ: disk-এ লেখার পরে উত্তর |
| `root_squash` (default) | client-এর root এখানে `nobody` হয়ে যায় (নিরাপদ) |
| `no_root_squash` | client root = server root (সাবধান) |

**Client:**

```bash
sudo dnf install nfs-utils   /   sudo apt install nfs-common
showmount -e 192.168.56.10
sudo mount -t nfs 192.168.56.10:/exports/share /mnt/nfs
# fstab:
192.168.56.10:/exports/share  /mnt/nfs  nfs  defaults,_netdev,nofail  0 0
```

### Samba (Windows-এর সাথে share)

```bash
sudo apt install samba     /   sudo dnf install samba
# /etc/samba/smb.conf-এ যোগ:
[shared]
   path = /srv/samba/shared
   valid users = @smbusers
   writable = yes
sudo smbpasswd -a rahim                 # Samba-র আলাদা password
testparm                                # config যাচাই
sudo systemctl enable --now smb         # 🔴  (🟠 smbd)
```

🔴 RHEL-এ SELinux: `sudo semanage fcontext -a -t samba_share_t "/srv/samba(/.*)?" && sudo restorecon -Rv /srv/samba`।

Client: `sudo mount -t cifs //server/shared /mnt/smb -o username=rahim` (`cifs-utils` package)।

**iSCSI** (block storage network-এ): server `targetcli`, client `iscsiadm`। SAN পরিবেশে ব্যবহৃত।

---

## ✅ Checkpoint

- [ ] PV → VG → LV → filesystem → mount পুরো প্রবাহ
- [ ] `lvextend -r` দিয়ে লাইভ বড় করা, নতুন disk দিয়ে VG বাড়ানো
- [ ] কেন XFS shrink হয় না, ext4-এ কীভাবে
- [ ] LVM snapshot নেওয়া ও merge
- [ ] mdadm দিয়ে RAID 1 বানানো, নষ্ট disk বদলানো
- [ ] LUKS দিয়ে disk encrypt
- [ ] NFS server/client ও fstab-এ `_netdev`

## 🧪 Practice

1. দুটো extra disk দিয়ে `vg_lab` বানান, `lv_web` (1G, XFS) ও `lv_files` (1G, ext4) — fstab সহ।
2. `lv_web`-কে লাইভ অবস্থায় +500M বাড়ান। `lv_files`-কে 700M-এ ছোট করুন।
3. `lv_files`-এর snapshot নিয়ে ভেতরের কিছু file মুছুন, তারপর merge করে ফেরত আনুন।
4. দুটো নতুন disk দিয়ে RAID 1 বানান, একটাকে fail করিয়ে নতুন disk দিয়ে rebuild দেখুন।
5. Rocky VM-কে NFS server, Ubuntu VM-কে client বানান। reboot-এর পরেও mount থাকে কিনা দেখুন।

---

[⬅ পূর্ববর্তী: Storage Basics](13-storage-basics.md) | [Course home](README.md) | [পরবর্তী: Networking Fundamentals ➡](15-networking-fundamentals.md)
