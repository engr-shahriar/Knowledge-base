# Module 37: Troubleshooting Playbook: সমস্যা → ধাপে ধাপে সমাধান ⭐

[⬅ পূর্ববর্তী: Docker, Ansible, Backup ও Upgrade](36-docker-ansible-backup-upgrade.md) | [Course home](README.md) | [পরবর্তী: Cheatsheet: এক জায়গায় সব ➡](38-cheatsheet.md)

**Level:** Expert · **সময়:** ৬ ঘণ্টা (বারবার পড়ার) · **Hands-on:** হ্যাঁ

---

## 37.1 যেকোনো সমস্যায় প্রথম ৬০ সেকেন্ড

```bash
sudo systemctl is-active asterisk && sudo asterisk -rx 'core show uptime'
sudo asterisk -rx 'core show channels count'
sudo asterisk -rx 'pjsip show registrations'
sudo asterisk -rx 'pjsip show contacts' | grep -cE 'Avail|NonQual'
df -h / /var ; free -m ; uptime
sudo tail -30 /var/log/asterisk/messages.log
```

তারপর তিন প্রশ্ন:

1. **কাদের হচ্ছে?** সবার (server/trunk) | এক branch (network) | একজনের (ফোন)
2. **কবে থেকে?** তখন কী বদলেছিল? `cd /etc/asterisk && git log -3 -p`
3. **সবসময়, নাকি মাঝে মাঝে?** মাঝে মাঝে হলে capture বসিয়ে অপেক্ষা করুন ([Module 30](30-tcpdump-wireshark-tshark.md))

```
                      সমস্যা
        ┌───────────┬────┴─────┬─────────────┐
   Asterisk চলে না  Register   Call যায় না    কণ্ঠের সমস্যা
      37.2         হয় না 37.3   37.4, 37.5       37.6, 37.7
```

---

## 37.2 Asterisk চালু হয় না বা crash করে

| ধাপ | Command | কী খুঁজবেন |
|---|---|---|
| ১ | `systemctl status asterisk -l` | Exit code |
| ২ | `journalctl -u asterisk -n 50 --no-pager` | শেষ error |
| ৩ | `sudo -u asterisk asterisk -cvvvgn` ⭐ | সামনে চালিয়ে নিজের চোখে দেখা |
| ৪ | `ss -lunp \| grep 5060` | Port অন্য কেউ নিয়েছে? |
| ৫ | `df -h; ls -ld /var/run/asterisk /var/log/asterisk /var/lib/asterisk` | Disk, মালিক |

| Error | সমাধান |
|---|---|
| `Unable to bind ... Address already in use` | আরেকটা Asterisk/Kamailio: `ss -lunp` |
| `Permission denied` | `chown -R asterisk:asterisk /var/{lib,log,spool,run}/asterisk` |
| `Unable to connect to remote asterisk (does /var/run/asterisk/asterisk.ctl exist?)` | Asterisk চলছেই না, বা `sudo` দেননি |
| `Illegal instruction` | `BUILD_NATIVE` বন্ধ করে build |
| `Error loading module ... undefined symbol` | পুরনো module পড়ে আছে ([Module 36](36-docker-ansible-backup-upgrade.md)) |

**Crash হলে:** core dump থেকে backtrace:

```bash
ls -la /tmp/core* /var/lib/systemd/coredump/ 2>/dev/null
sudo /var/lib/asterisk/scripts/ast_coredumper --latest      # পড়ার মতো .txt বানায়
```

`-g` (বা `asterisk.conf`-এ `dumpcore=yes`) ছাড়া core পাবেন না। একই crash বারবার হলে সর্বশেষ minor version-এ যান, তারপর GitHub issue।

**আটকে গেছে (CLI সাড়া দেয় না):** `ast_coredumper --running` চালিয়ে প্রমাণ রেখে তারপর restart। আগে restart করলে কারণ আর জানা যাবে না।

---

## 37.3 ফোন Register হয় না

```
sudo sngrep  →  ফোনের REGISTER আসছে?
 ├─ না   → ফোনে server IP/port/transport? ping? VLAN? firewall? fail2ban?
 └─ হ্যাঁ → উত্তর কী?
      ├─ নেই  → ACL / nftables / Asterisk 5060-এ শুনছে না
      ├─ 401 বারবার → password ভুল; auth username = endpoint-এর auth?
      ├─ 403  → ACL, max_contacts
      ├─ 404  → AOR নেই / endpoint-এ aors= বাদ
      └─ 200 তবু কিছুক্ষণ পর offline → NAT timeout, qualify, দুই ফোনে এক account
```

| ধাপ | Command |
|---|---|
| ফোনের IP ban? ⭐ | `sudo fail2ban-client status asterisk`; `sudo fail2ban-client set asterisk unbanip 192.168.10.51` |
| Config load হয়েছে? | `pjsip show endpoint 1001`, `pjsip show aor 1001` |
| Log | `grep -a 1001 /var/log/asterisk/messages.log \| tail` |
| TLS ফোন | `openssl s_client -connect pbx:5061`; তারিখ, CA ([Module 23](23-tls-and-sips.md)) |

---

## 37.4 ভেতরের call যায় না

| শোনেন / দেখেন | কারণ | সমাধান |
|---|---|---|
| সাথে সাথে কেটে যায়, 404 | Dialplan মেলেনি | `dialplan show 1002@internal`; endpoint-এর `context=` |
| `Extension ... not found in context` | একই | Context-এর বানান, `dialplan reload` করেছেন? |
| CHANUNAVAIL, cause 3 | ওই ফোন registered নয় | 37.3 |
| 488 | Codec/SRTP মেলে না | দুই endpoint-এর `allow`, `media_encryption` |
| 480 | DND বা offline | |
| রিং হয় না কিন্তু caller রিং শোনে | ফোন silent / push | ফোন |
| এক সেকেন্ড পর কাটে | Dialplan-এর পরের লাইন | `core set verbose 5` |

**সবচেয়ে দ্রুত পরীক্ষা:** `asterisk -rvvv` খুলে call করুন। `Executing [...]` লাইন এলে dialplan-এ ঢুকেছে; না এলে সমস্যা SIP/auth-এ।

---

## 37.5 বাইরের call

### Outgoing যায় না

1. `pjsip show registrations` → `Registered`?
2. `asterisk -rvvv`, call করুন। `Dial(PJSIP/017...@itsp-a)` পর্যন্ত আসে?
3. `pjsip set logger host <provider IP>` → provider কী বলল?

| উত্তর | দেখুন |
|---|---|
| 403 | Caller ID (`from_user`, `CALLERID(num)`), balance, IP allow |
| 404 / 484 | নম্বরের format: `017…`, `88017…`, `+88017…`? |
| 407/401 বারবার | `outbound_auth`, realm |
| 503 | Channel শেষ / trunk down → failover |
| নেই | Firewall; provider-এর IP বদলেছে; `outbound_proxy` |

### Incoming আসে না

1. sngrep-এ provider-এর INVITE আসছে? **না** → registration, provider-এর panel-এ IP, port forward
2. আসছে, 401 যাচ্ছে → `identify`-এ IP নেই: `pjsip show unidentified_requests`
3. 404 যাচ্ছে → DID-এর format: `dialplan show 8801700000000@from-itsp`; সাময়িক `_X.` + `NoOp(${EXTEN})` দিয়ে আসল নম্বর দেখুন
4. "সকালে চলে, দুপুরে আসে না" → NAT binding মরে যাচ্ছে: `qualify_frequency=30`, registration-এর `expiration` কমান

---

## 37.6 One-way audio বা নীরবতা ⭐

**এক সূত্র:** *যে শুনতে পায় না, তার দিকে RTP পৌঁছাচ্ছে না।*

```bash
# ১. RTP দুই দিকে যাচ্ছে?
sudo timeout 5 tcpdump -nn -i any 'udp portrange 10000-20000' 2>/dev/null |
  grep -oE 'IP [0-9.]+ > [0-9.]+' | sort | uniq -c
sudo asterisk -rx 'pjsip show channelstats'
```

| ২. যা দেখলেন | কারণ | সমাধান |
|---|---|---|
| Asterisk → `192.168.x.x`, অথচ ফোন বাইরে | ফোন private IP জানিয়েছে | `rtp_symmetric=yes`, `force_rport=yes`, `rewrite_contact=yes` |
| ফোন/provider → কিছু আসে না | আমাদের SDP-তে private IP | `external_media_address`, `local_net` |
| IP ঠিক, তবু আসে না | Firewall | `rtp.conf`-এর range = nftables-এর range |
| দুদিকেই packet, তবু নীরব | SRTP এক পাশে, codec, ফোনের mic | `media_encryption`, headset |
| শুধু transfer/hold-এর পর | re-INVITE / `direct_media` | `direct_media=no` |
| শুধু WebRTC | ICE/TURN/DTLS | [Module 25](25-webrtc-and-wss.md) |
| VPN user | MTU বা route | `ping -M do -s 1372 <ip>` |

**৩. অর্ধেকে ভাগ করুন:** `600` (Echo) ডায়াল করুন। নিজের কণ্ঠ ফেরত এলে ফোন↔PBX ঠিক, সমস্যা অন্য leg-এ।

---

## 37.7 শব্দ খারাপ

| শোনা যায় | নাম | কারণ | সমাধান |
|---|---|---|---|
| কাটা কাটা, robot | Loss / jitter | WiFi, link ভরা | তার, QoS, Opus |
| দেরি, একে অন্যের উপর কথা | Latency > 250 ms | VPN ঘোরা পথ, transcoding | সোজা পথ |
| নিজের কণ্ঠ ফেরত | Echo | অপর পাশের speaker | Headset, volume কমান |
| ফিসফিস বা ফাটা | Gain | Mic খুব জোরে | `VOLUME(TX)=...` |
| কথার শুরু কাটা | VAD | Silence suppression | ফোনে VAD off |
| সবার একসাথে খারাপ | CPU / disk / link | | `top`, `iostat`, `nstat` |

```bash
sudo asterisk -rx 'pjsip show channelstats'
mtr -rwc 100 <ফোন বা provider-এর IP>
sudo asterisk -rx 'core show channels verbose' ; sudo asterisk -rx 'core show translation'
```

---

## 37.8 Call মাঝপথে কাটে

| কতক্ষণে | কারণ | সমাধান |
|---|---|---|
| ~৩২ সেকেন্ড ⭐ | ACK হারায় | Contact-এ private IP; SIP ALG বন্ধ |
| ঠিক ৩০/৬০ সেকেন্ড নীরব থাকলে | `rtp_timeout` | মান, one-way audio |
| ১৫ / ৩০ মিনিট | Session timer | `timers=no` দিয়ে পরীক্ষা |
| নির্দিষ্ট মিনিট | `Dial(...,L(...))`, `TIMEOUT(absolute)` | Dialplan |
| এলোমেলো | Network, WiFi roaming, crash | `core show uptime`, pcap |
| Hold-এর পর | re-INVITE ব্যর্থ (488/491) | `direct_media=no` |

**কে কেটেছে?** `full.log`-এ call-id ধরে, বা CEL-এর `HANGUP` event-এর `hangupsource` ([Module 16](16-cdr-and-cel.md))।

---

## 37.9 DTMF / IVR

| লক্ষণ | সমাধান |
|---|---|
| Key কাজ করে না | `dtmf_mode=rfc4733`; SDP-তে `telephone-event` আছে? |
| শুধু এক provider-এ | `dtmf_mode=auto` বা `inband` (G.711-এ) |
| দুবার ধরে | Inband + RFC দুটোই যাচ্ছে; ফোনে একটাই রাখুন |
| প্রমাণ | `full.log`-এ `dtmf` level; tshark `rtpevent` |
| IVR চুপ | Sound file: `core show file formats`, path, permission; Answer() আগে |

---

## 37.10 Queue ও Voicemail

| লক্ষণ | দেখুন |
|---|---|
| Agent free, তবু call আসে না | `queue show`: `Paused`? `Invalid`? `Unavailable`? `wrapuptime`? |
| Member `Invalid` | `PJSIP/1001` বানান; `state_interface` |
| একজনই সব পায় | `strategy` |
| Voicemail email আসে না | `echo test \| mail -s t you@x.com`; `mailq`; `/var/log/mail.log` |
| ভরা mailbox | `maxmsg` |
| MWI বাতি জ্বলে না | endpoint-এর `mailboxes=1001@default` |

---

## 37.11 Database / AMI / ARI / WebRTC

| লক্ষণ | প্রথম command |
|---|---|
| ODBC কাজ করে না | `odbc show all`; `isql -v asterisk user pass` |
| Realtime endpoint নেই | `realtime load ps_endpoints id 1001`; `sorcery.conf` |
| CDR DB-তে নেই | `cdr show status` |
| AMI login ব্যর্থ | `manager show user X`; `permit`; `security.log` |
| ARI `Allocation failed` / app নেই | `ari show apps`: app চলছে তো? |
| WSS connect হয় না | `https://pbx:8089/ws` browser-এ খুলুন: **Upgrade Required** = ঠিক |
| WebRTC connect কিন্তু কণ্ঠ নেই | `chrome://webrtc-internals`, `rtp set debug`, TURN |

---

## 37.12 Performance: "হঠাৎ সব ধীর"

```bash
top -H -p "$(pgrep -xo asterisk)"                       # কোন thread
sudo asterisk -rx 'core show taskprocessors' | sort -k3 -rn | head
sudo asterisk -rx 'core show translation recalc 10'     # transcoding-এর খরচ
iostat -x 2 5 ; ss -s ; dmesg -T | tail
```

| চিহ্ন | কারণ |
|---|---|
| `taskprocessor queue reached 500 scheduled tasks` | DB ধীর, অতিরিক্ত register/subscribe, ধীর DNS |
| অনেক `translation` | Codec মেলান |
| `iowait` বেশি | Recording disk, debug log |
| `Too many open files` | `LimitNOFILE=65536` (systemd), `asterisk.conf`-এ `maxfiles` |
| ৫ সেকেন্ডের বিরতি বারবার | DNS! `resolv.conf`, host নামের বদলে IP |

---

## 37.13 Hack-এর সন্দেহ: জরুরি পদক্ষেপ 🚨

লক্ষণ: গভীর রাতে আন্তর্জাতিক call, provider-এর বড় bill, অচেনা contact।

```bash
# ১. রক্ত বন্ধ: বাইরের call থামান
sudo asterisk -rx 'pjsip send unregister itsp-a'
sudo asterisk -rx 'channel request hangup all'
# ২. কে?
sudo asterisk -rx 'pjsip show contacts'                            # অচেনা IP?
mysql asterisk -e "SELECT src, COUNT(*), SUM(billsec) FROM cdr
  WHERE start > NOW() - INTERVAL 2 DAY AND dst LIKE '00%' GROUP BY src ORDER BY 3 DESC"
grep -a SuccessfulAuth /var/log/asterisk/security.log | grep -oP 'AccountID="\K[^"]+|RemoteAddress="\K[^"]+' | paste - - | sort | uniq -c | sort -rn | head
```

3. ধরা পড়া extension-এর password বদল, ওই IP block
4. Provider-কে জানান; international বন্ধ করান
5. অন্য পথ: `/var/spool/cron`, `authorized_keys`, `manager.conf`, web panel
6. Log-এর কপি সরিয়ে রাখুন
7. [Module 21](21-security-and-acl.md)-এর checklist পূরণ করে তবেই আবার চালু

---

## 37.14 সাহায্য চাওয়ার আগে গুছিয়ে নিন

Forum, provider বা সহকর্মীকে দিন:

- [ ] Asterisk version, OS
- [ ] কী আশা করেছিলেন, কী হলো
- [ ] সময় (timezone সহ), caller, callee, **Call-ID** ⭐
- [ ] pcap (SIP) ও `full.log`-এর ওই call-এর অংশ
- [ ] সম্পর্কিত config, **password মুছে**
- [ ] শেষ কী বদলেছিলেন

---

## ✅ Checkpoint

- [ ] ৬০ সেকেন্ডের পরীক্ষা মুখস্থ
- [ ] One-way audio-র কারণ ৩ মিনিটে বলতে পারি
- [ ] Hack হলে প্রথম কাজ জানি

## 🧪 Practice: নিজে ভাঙুন, নিজে ঠিক করুন

বন্ধুকে বলুন নিচের একটা গোপনে করতে; আপনি শুধু tool দিয়ে খুঁজুন। সময় লিখে রাখুন।

1. একজনের password বদলে দেওয়া
2. `external_media_address` মুছে দেওয়া
3. একটা endpoint-এ `allow=g722`, অন্যটায় শুধু `ulaw`
4. nftables-এ RTP port বন্ধ
5. `[internal]`-এর নাম `[internall]`
6. নিজের ফোনের IP fail2ban-এ ban
7. `identify`-এর IP বদল
8. Disk ভরে ফেলা: `fallocate -l 90% ...`-এর মতো বড় file (শুধু lab-এ!)

---

[⬅ পূর্ববর্তী: Docker, Ansible, Backup ও Upgrade](36-docker-ansible-backup-upgrade.md) | [Course home](README.md) | [পরবর্তী: Cheatsheet: এক জায়গায় সব ➡](38-cheatsheet.md)
