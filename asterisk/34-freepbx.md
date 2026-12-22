# Module 34: Tool: FreePBX (Asterisk-এর Web GUI)

[⬅ পূর্ববর্তী: Prometheus + Grafana Monitoring](33-prometheus-grafana-monitoring.md) | [Course home](README.md) | [পরবর্তী: Kamailio, rtpengine ও High Availability ➡](35-kamailio-rtpengine-ha.md)

**Level:** Intermediate · **সময়:** ৩ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 34.1 FreePBX কী, কখন নেবেন

FreePBX একটা web panel। আপনি form পূরণ করেন, সে dialplan ও PJSIP config **লিখে দেয়**। নিচে সেই একই Asterisk।

| হাতে লেখা Asterisk | FreePBX |
|---|---|
| পূর্ণ নিয়ন্ত্রণ, হালকা, Git-এ রাখা যায় | দ্রুত, GUI, কম অভিজ্ঞ লোকও চালাতে পারে |
| Custom software, call center | সাধারণ অফিস PBX |
| শেখা কঠিন | ভেতরে কী হচ্ছে না জানলে সমস্যায় আটকে যাবেন |

> আপনি আগে হাতে শিখেছেন। তাই FreePBX ভাঙলে ভেতরে ঢুকে ঠিক করতে পারবেন, বাকিরা reinstall করে। 😀

---

## 34.2 Install: FreePBX 17 on Debian 12

⚠️ **পরিষ্কার, নতুন Debian 12**-এ; অন্য কাজের server-এ নয়। কমপক্ষে ২ CPU, ৪ GB RAM।

```bash
sudo -i
wget https://github.com/FreePBX/sng_freepbx_debian_install/raw/master/sng_freepbx_debian_install.sh \
     -O /tmp/sng_freepbx_debian_install.sh
less /tmp/sng_freepbx_debian_install.sh        # root-এ চালানোর আগে একবার চোখ বোলান ⭐
bash /tmp/sng_freepbx_debian_install.sh
```

| অংশ | কাজ |
|---|---|
| `-O path` | কোন নামে save |
| Log | `/var/log/pbx/freepbx17-install.log` |

৩০ মিনিটের মতো লাগে। তারপর `http://server-ip` খুলে **সাথে সাথে** admin user বানান।

---

## 34.3 প্রথম ৩০ মিনিট

1. **System Admin / Firewall module** → নিজের LAN `Trusted`, বাকি `Internet`
2. **Settings → Asterisk SIP Settings** → External Address ও Local Networks (**Detect Network Settings**)
3. **Applications → Extensions → Add → PJSIP** → 1001, 1002
4. ফোন register → `*43` echo test
5. **Connectivity → Trunks** → PJSIP trunk
6. **Connectivity → Outbound Routes** → pattern + trunk
7. **Connectivity → Inbound Routes** → DID → গন্তব্য
8. প্রতিবার লাল **Apply Config**

### Asterisk-এর ধারণা → FreePBX-এর নাম

| Asterisk | FreePBX |
|---|---|
| endpoint + auth + aor | Extension |
| `_01[3-9]XXXXXXXX` + Dial | Outbound Route |
| `from-trunk` context | Inbound Route |
| IVR dialplan | Applications → IVR |
| `queues.conf` | Applications → Queues |
| `Dial(A&B&C)` | Ring Groups |
| `GotoIfTime` | Time Conditions + Time Groups |

---

## 34.4 fwconsole: command line ⭐

```bash
fwconsole ma list                    # সব module
fwconsole ma upgradeall              # সব module update
fwconsole reload                     # GUI-র "Apply Config"
fwconsole restart                    # Asterisk সহ restart (call কাটে)
fwconsole chown                      # file-এর permission ঠিক করো
fwconsole validate                   # file বদলে গেছে কিনা (hack-এর চিহ্ন)
fwconsole unlock <session_id>        # GUI password হারালে
fwconsole firewall list trusted
fwconsole firewall disable           # নিজেকে আটকে ফেললে (console থেকে)
```

`ma` = module admin।

---

## 34.5 File: কোনটা ছোঁবেন, কোনটা নয় ⭐

| File | |
|---|---|
| `extensions_additional.conf`, `pjsip.endpoint.conf` … | ❌ প্রতি Apply-তে **মুছে নতুন লেখা হয়** |
| `extensions_custom.conf` | ✅ নিজের dialplan |
| `extensions_override_freepbx.conf` | ⚠️ তৈরি context বদলে দিতে; upgrade-এ সাবধান |
| `pjsip.endpoint_custom_post.conf` | ✅ endpoint-এ বাড়তি option |
| `globals_custom.conf`, `manager_custom.conf`, `queues_custom.conf` | ✅ |

### উদাহরণ ১: নিজের feature code

`extensions_custom.conf`:

```ini
[from-internal-custom]
exten => *77,1,Answer()
 same => n,SayUnixTime(${EPOCH},Asia/Dhaka,IMp)
 same => n,Hangup()
```

`fwconsole reload` → `*77` ডায়াল করলে সময় বলে। `from-internal-custom` context FreePBX নিজেই include করে রাখে।

### উদাহরণ ২: GUI-র IVR থেকে নিজের code

**Admin → Custom Destinations** → Target `my-billing,s,1` → IVR-এ গন্তব্য হিসেবে বাছুন।

### উদাহরণ ৩: এক endpoint-এ বাড়তি option

`pjsip.endpoint_custom_post.conf`:

```ini
[1001](+)
device_state_busy_at=1
```

`(+)` মানে আগে লেখা `[1001]` section-এ **যোগ করো**, নতুন বানিও না।

---

## 34.6 ভেতরে উঁকি

```bash
asterisk -rx 'dialplan show from-internal' | less
asterisk -rx 'dialplan show macro-dialout-trunk'
mysql asterisk -e 'SELECT id,tech,dial FROM devices LIMIT 5'           # FreePBX-এর config DB
mysql asteriskcdrdb -e "SELECT calldate,src,dst,disposition FROM cdr ORDER BY calldate DESC LIMIT 10"
less /var/log/asterisk/freepbx.log
```

Call-এর আসল পথ দেখতে: `asterisk -rvvv`, call করুন। লম্বা হলেও প্রতিটা লাইন এখন আপনার চেনা।

---

## 34.7 Backup ও নিরাপত্তা

- **Admin → Backup & Restore** → প্রতিদিন, SFTP/S3-তে, আর মাসে একবার নতুন VM-এ restore পরীক্ষা
- GUI (80/443) কখনো internet-এ খোলা নয়; VPN দিয়ে ঢুকুন। FreePBX GUI-র দুর্বলতা দিয়ে বহুবার গণহারে hack হয়েছে
- `fwconsole ma upgradeall` প্রতি সপ্তাহে, আর **Module security notification**-এর email চালু
- অব্যবহৃত module সরান

---

## 34.8 Troubleshooting

| লক্ষণ | সমাধান |
|---|---|
| Apply Config আটকে | `fwconsole reload --verbose` |
| "Cannot connect to Asterisk" | `fwconsole start`; `manager.conf`-এর password |
| নিজের বদল হারিয়ে গেছে | Auto-generated file-এ লিখেছিলেন (34.5) |
| "All circuits are busy now" | Outbound route মেলেনি বা trunk ব্যর্থ: `HANGUPCAUSE` দেখুন ([Module 28](28-sip-debugging-in-depth.md)) |
| "The number you have dialed is not in service" | Inbound route-এর DID format মেলে না; log-এ আসল DID দেখুন |
| নিজেই firewall-এ আটক | Console: `fwconsole firewall disable` |

---

## ✅ Checkpoint

- [ ] FreePBX-এ দুই extension ও একটা trunk
- [ ] কোন file ছোঁয়া নিষেধ জানি
- [ ] `*_custom.conf` দিয়ে নিজের feature যোগ করেছি

## 🧪 Practice

1. GUI-তে IVR বানিয়ে `extensions_additional.conf`-এ তার dialplan পড়ে বুঝুন।
2. `*77` বানান।
3. নিজের হাতে লেখা [Module 11](11-ivr-voicemail-features-confbridge.md)-এর IVR-এর সঙ্গে FreePBX-এর বানানোটা তুলনা করুন।

---

[⬅ পূর্ববর্তী: Prometheus + Grafana Monitoring](33-prometheus-grafana-monitoring.md) | [Course home](README.md) | [পরবর্তী: Kamailio, rtpengine ও High Availability ➡](35-kamailio-rtpengine-ha.md)
