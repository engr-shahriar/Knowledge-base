# Module 09: chan_sip ও PJSIP-এ Migration

[⬅ পূর্ববর্তী: PJSIP in Depth: Trunk, Registration, Identify, Wizard](08-pjsip-in-depth.md) | [Course home](README.md) | [পরবর্তী: NAT, Codec ও Audio Quality ➡](10-nat-codec-and-audio-quality.md)

**Level:** Intermediate · **সময়:** ৩ ঘণ্টা · **Hands-on:** হ্যাঁ (Asterisk 20 lab)

---

## 9.1 বাস্তবতা আগে

| সময় | ঘটনা |
|---|---|
| Asterisk 17 | chan_sip **deprecated** |
| Asterisk 19, 20 | Default-এ build হয় না, হাতে চালু করতে হয় |
| Asterisk 21+ | Source থেকেই **মুছে ফেলা** |

তাই chan_sip চালানোর শেষ LTS হলো **Asterisk 20** (EOL ১৯ অক্টোবর ২০২৭)। নতুন কাজে কখনো নয়, কিন্তু পুরনো server সামলাতে জানতেই হবে।

Asterisk 20-এ চালু করা:

```bash
make menuselect.makeopts
menuselect/menuselect --enable chan_sip menuselect.makeopts
make && sudo make install
```

`modules.conf`-এ `load => chan_sip.so` রাখুন। চালু হলে log-এ দেখবেন: `chan_sip has no official maintainer and is deprecated.`

---

## 9.2 `sip.conf`-এর গঠন

```ini
[general]
context=guest                    ; অচেনা call যেখানে যাবে (খালি রাখুন!)
allowguest=no                    ; ⭐ অচেনা call নেবে না (default yes, বিপজ্জনক)
alwaysauthreject=yes             ; ⭐ user আছে/নেই বোঝাবে না
udpbindaddr=0.0.0.0:5060
tcpenable=no
srvlookup=yes
disallow=all
allow=alaw
externaddr=203.0.113.5           ; আমাদের public IP
localnet=192.168.10.0/255.255.255.0
nat=force_rport,comedia
directmedia=no
register => 09612345678:SECRET@sip.example.com/09612345678

[phone](!)                       ; template একইভাবে
type=friend
host=dynamic
context=internal
qualify=yes

[1201](phone)
secret=Kx7mQ2vRt9pLw
callerid=Rahim <1201>
deny=0.0.0.0/0.0.0.0
permit=192.168.10.0/255.255.255.0

[itsp]
type=peer
host=sip.example.com
defaultuser=09612345678
secret=SECRET
fromuser=09612345678
insecure=port,invite
context=from-trunk
```

### `type` তিন রকম

| type | কীভাবে চেনে | ব্যবহার |
|---|---|---|
| `peer` | Source IP:port | Trunk |
| `user` | From username | শুধু incoming |
| `friend` | দুটোই | ফোন |

`register => user:secret@host/extension`: শেষ অংশে আসা call-এর extension।

---

## 9.3 chan_sip CLI

| chan_sip | কাজ | PJSIP-এ সমতুল্য |
|---|---|---|
| `sip show peers` | সব peer | `pjsip show endpoints` |
| `sip show peer 1201` | একটার বিস্তারিত | `pjsip show endpoint 1201` |
| `sip show registry` | আমাদের registration | `pjsip show registrations` |
| `sip show channels` | চলমান SIP call | `pjsip show channels` |
| `sip show channelstats` | Loss/jitter | `pjsip show channelstats` |
| `sip set debug on` | সব SIP দেখাও | `pjsip set logger on` |
| `sip set debug ip 1.2.3.4` | এক IP | `pjsip set logger host 1.2.3.4` |
| `sip set debug peer 1201` | এক peer | `pjsip set logger host <তার IP>` |
| `sip set debug off` | বন্ধ | `pjsip set logger off` |
| `sip reload` | Reload | `pjsip reload` |
| `sip unregister 1201` | জোর করে বাদ | contact মুছতে aor reload/expiry |

`sip show peers`-এ Status: `OK (12 ms)`, `UNREACHABLE`, `LAGGED`, `UNKNOWN`, `Unmonitored`।

---

## 9.4 Option অনুবাদের টেবিল ⭐

| chan_sip | PJSIP | Object |
|---|---|---|
| `secret` | `password` | auth |
| `host=dynamic` | `max_contacts=1` | aor |
| `host=1.2.3.4` | `contact=sip:1.2.3.4` + `match=1.2.3.4` | aor + identify |
| `insecure=invite` | `auth=` না দেওয়া | endpoint |
| `context` | `context` | endpoint |
| `nat=force_rport` | `force_rport=yes` | endpoint |
| `nat=comedia` | `rtp_symmetric=yes` | endpoint |
| (নিজে থেকেই হতো) | `rewrite_contact=yes` | endpoint |
| `directmedia` | `direct_media` | endpoint |
| `qualify=yes` | `qualify_frequency=60` | aor |
| `dtmfmode=rfc2833` | `dtmf_mode=rfc4733` | endpoint |
| `defaultuser` | `username` | auth |
| `fromuser` / `fromdomain` | `from_user` / `from_domain` | endpoint |
| `externaddr` | `external_media_address` + `external_signaling_address` | transport |
| `localnet` | `local_net` | transport |
| `call-limit=1` | `device_state_busy_at=1` বা `GROUP()` | endpoint / dialplan |
| `encryption=yes` | `media_encryption=sdes` | endpoint |
| `sendrpid=pai` | `send_pai=yes` | endpoint |
| `trustrpid=yes` | `trust_id_inbound=yes` | endpoint |
| `register =>` | `type=registration` | registration |
| `mailbox` | `mailboxes` | endpoint/aor |
| `callgroup` / `pickupgroup` | `call_group` / `pickup_group` | endpoint |
| `deny` / `permit` | `deny` / `permit` | endpoint বা `type=acl` |
| `useragent` | `user_agent` | global |

### Dialplan-এর বদল

| chan_sip | PJSIP |
|---|---|
| `Dial(SIP/1001)` | `Dial(PJSIP/1001)` |
| `Dial(SIP/itsp/017...)` | `Dial(PJSIP/017...@itsp)` ⚠️ ক্রম উল্টো |
| `SIPAddHeader(X-A: b)` | `PJSIP_HEADER(add,X-A)=b` (B-leg-এ, `b()` দিয়ে) |
| `${SIP_HEADER(From)}` | `${PJSIP_HEADER(read,From)}` |
| `${SIPCALLID}` | `${CHANNEL(pjsip,call-id)}` |
| `SIPPEER(1001,status)` | `${DEVICE_STATE(PJSIP/1001)}` |
| `exten => 1001,hint,SIP/1001` | `hint,PJSIP/1001` |
| Queue `member => SIP/1001` | `member => PJSIP/1001` |

---

## 9.5 Migration: নিরাপদ ৮ ধাপ ⭐

**১. হিসাব নিন**

```bash
sudo asterisk -rx "sip show peers" > /root/before-peers.txt
sudo asterisk -rx "sip show registry" > /root/before-reg.txt
grep -rnE 'SIP/|SIPAddHeader|SIP_HEADER|SIPPEER|SIPCALLID' /etc/asterisk/ > /root/dialplan-to-fix.txt
sudo tar czf /root/asterisk-etc-$(date +%F).tgz /etc/asterisk
```

**২. স্বয়ংক্রিয় রূপান্তর (খসড়া)**

```bash
cd /usr/src/asterisk-20.*/contrib/scripts/sip_to_pjsip
python3 sip_to_pjsip.py /etc/asterisk/sip.conf /tmp/pjsip.conf
```

⚠️ Output খসড়া মাত্র। NAT, trunk, template নিজে মিলিয়ে দেখুন। Script পুরনো Python-এর জন্য লেখা, error দিলে উপরের টেবিল ধরে হাতে করাই দ্রুত।

**৩. দুটো একসাথে চালান** (Asterisk 20-এ সম্ভব): chan_sip `5060`-এ থাকুক, PJSIP `5070`-এ।

```ini
; pjsip.conf
[transport-udp]
type=transport
protocol=udp
bind=0.0.0.0:5070
```

**৪. ৫টা ফোন সরান** 5070-এ। এক সপ্তাহ: call, transfer, hold, BLF, voicemail বাতি, recording।

**৫. Dialplan দুটোই ধরুক** (মাঝের সময়টা):

```ini
exten => _1XXX,1,Set(T=${IF($["${PJSIP_DIAL_CONTACTS(${EXTEN})}" != ""]?PJSIP:SIP)})
 same => n,Dial(${T}/${EXTEN},25)
```

**৬. Trunk একটা একটা করে।** Provider-কে নতুন port জানান, নয়তো শেষ ধাপে port অদলবদল।

**৭. Port অদলবদল:** রাতে chan_sip বন্ধ (`noload => chan_sip.so`), PJSIP `5060`-এ, restart।

**৮. Asterisk 22/24-এ upgrade** ([Module 36](36-docker-ansible-backup-upgrade.md))।

**Rollback:** ১ নম্বরের tar file + পুরনো `modules.conf`। কাজ শুরুর আগে rollback একবার অনুশীলন করুন।

---

## 9.6 Migration-এর পর যা ভাঙে

| লক্ষণ | কারণ |
|---|---|
| দূরের ফোনে এক-পাশে-শব্দ | `rtp_symmetric`, `rewrite_contact` ভুলে গেছেন (chan_sip নিজে সামলাত) |
| কয়েকটা device-এর একটা বাজে | `PJSIP_DIAL_CONTACTS()` লাগবে |
| Provider header পাচ্ছে না | Header A-leg-এ যোগ হয়েছে; `b()` |
| Trunk-এর incoming 401 | `insecure=invite`-এর বদলে `auth=` বাদ দিতে হয় |
| CDR report ফাঁকা | Report-এ `SIP/` খোঁজে, এখন `PJSIP/` |
| fail2ban চুপ | Log-এর ভাষা বদলেছে ([Module 22](22-firewall-and-fail2ban.md)) |
| AMI script ভাঙা | `SIPpeers` action → `PJSIPShowEndpoints` |

---

## 9.7 chan_sip debug (পুরনো server-এ)

```
CLI> sip set debug peer 1201
CLI> sip show peer 1201
```

| Log | মানে |
|---|---|
| `Registration from '...' failed for 'x.x.x.x' - Wrong password` | secret ভুল |
| `... - No matching peer found` | Peer নেই (বা scanner) |
| `... - Device does not match ACL` | permit/deny |
| `Peer '1201' is now UNREACHABLE!` | OPTIONS-এর উত্তর নেই |
| `Retransmission timeout reached on transmission ...` | ACK ফিরছে না, প্রায়ই NAT/`externaddr` |

---

## ✅ Checkpoint

- [ ] কোন version পর্যন্ত chan_sip
- [ ] `insecure=invite`, `nat=comedia`-র PJSIP রূপ
- [ ] `SIP/itsp/নম্বর` → `PJSIP/নম্বর@itsp`
- [ ] ৮ ধাপের migration ও rollback

## 🧪 Practice

1. Asterisk 20-তে chan_sip (5060) ও PJSIP (5070) একসাথে চালান, এক থেকে অন্যটায় call দিন।
2. উপরের `sip.conf`-টা হাতে PJSIP-এ অনুবাদ করুন, পরে script-এর output-এর সাথে মেলান।
3. `SIPAddHeader` থাকা একটা dialplan বদলে প্রমাণ করুন (logger দিয়ে) যে header সত্যিই যাচ্ছে।

---

[⬅ পূর্ববর্তী: PJSIP in Depth: Trunk, Registration, Identify, Wizard](08-pjsip-in-depth.md) | [Course home](README.md) | [পরবর্তী: NAT, Codec ও Audio Quality ➡](10-nat-codec-and-audio-quality.md)
