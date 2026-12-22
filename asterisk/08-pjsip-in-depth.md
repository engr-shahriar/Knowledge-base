# Module 08: PJSIP in Depth: Trunk, Registration, Identify, Wizard

[⬅ পূর্ববর্তী: Dialplan Advanced: Function, শর্ত, Gosub ও Hangup Handler](07-dialplan-advanced.md) | [Course home](README.md) | [পরবর্তী: chan_sip ও PJSIP-এ Migration ➡](09-chan-sip-and-migration.md)

**Level:** Intermediate · **সময়:** ৪–৫ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 8.1 সব object এক নজরে

| `type=` | কাজ | কার লাগে |
|---|---|---|
| `global` | পুরো PJSIP stack-এর setting | সবাই |
| `system` | Timer, thread; বদলালে restart | বড় system |
| `transport` | কান পাতার port | সবাই |
| `endpoint` | আচরণ | ফোন, trunk |
| `auth` | পরিচয় | ফোন (inbound), trunk (outbound) |
| `aor` | ঠিকানা | ফোন, trunk |
| `registration` | **আমরা** অন্য server-এ register | কিছু trunk |
| `identify` | IP দেখে endpoint চেনা | trunk |
| `acl` | সব SIP-এর জন্য IP ছাঁকনি | [Module 21](21-security-and-acl.md) |
| `resource_list` | BLF তালিকা একসাথে | receptionist |

Reference সবসময় হাতের কাছে:

```
CLI> config show help res_pjsip                                    ; সব object
CLI> config show help res_pjsip endpoint                           ; endpoint-এর সব option
CLI> config show help res_pjsip endpoint rtp_symmetric             ; একটা option
CLI> config show help res_pjsip_outbound_registration registration
```

---

## 8.2 Request এলে Asterisk কীভাবে endpoint চেনে ⭐

`endpoint_identifier_order` (global) অনুযায়ী একে একে চেষ্টা:

| পদ্ধতি | কী দেখে |
|---|---|
| `ip` | Source IP → `type=identify`-এর `match` |
| `username` | From header-এর user → endpoint-এর নাম |
| `auth_username` | Authorization header-এর username |
| `header` | নির্দিষ্ট SIP header (`match_header`) |
| `anonymous` | `[anonymous]` endpoint থাকলে, সবাই ⚠️ |

কেউ না মিললে: `No matching endpoint found`, আর 401 যায় (যেন hacker বুঝতে না পারে user আছে কি নেই)।

CLI: `pjsip show identifiers`

---

## 8.3 Trunk: দুই ধরনের provider

### ধরন ক: IP-ভিত্তিক (password নেই, IP চেনে)

```ini
[itsp-a]
type=endpoint
context=from-trunk
disallow=all
allow=alaw,ulaw
aors=itsp-a
direct_media=no
send_pai=yes                       ; Caller ID P-Asserted-Identity-তে
trust_id_inbound=yes               ; provider-এর PAI বিশ্বাস করো
[itsp-a]
type=aor
contact=sip:203.0.113.10:5060      ; স্থায়ী ঠিকানা, register লাগে না
qualify_frequency=30
[itsp-a]
type=identify
endpoint=itsp-a
match=203.0.113.10
match=203.0.113.11                 ; provider-এর সব signaling IP লিখুন
```

### ধরন খ: Register-ভিত্তিক (username/password)

```ini
[itsp-b]
type=registration
transport=transport-udp
outbound_auth=itsp-b
server_uri=sip:sip.example.com
client_uri=sip:09612345678@sip.example.com
contact_user=09612345678           ; provider এই user-এ call পাঠাবে → ${EXTEN}
expiration=3600
retry_interval=30
forbidden_retry_interval=300       ; 403 পেলেও আবার চেষ্টা (default 0 = আর না!)
fatal_retry_interval=300
max_retries=10000                  ; default 10, তারপর হাল ছেড়ে দেয় ⚠️
line=yes                           ; আসা call চিনতে গোপন চিহ্ন জুড়ে দেয়
endpoint=itsp-b

[itsp-b]
type=auth
auth_type=digest
username=09612345678
password=PROVIDER_SECRET

[itsp-b]
type=endpoint
context=from-trunk
disallow=all
allow=alaw
outbound_auth=itsp-b               ; ⭐ auth নয়! আমরা পরিচয় দিচ্ছি
aors=itsp-b
from_user=09612345678
from_domain=sip.example.com
[itsp-b]
type=aor
contact=sip:sip.example.com
qualify_frequency=60
[itsp-b]
type=identify
endpoint=itsp-b
match=sip.example.com              ; DNS নামও চলে (load-এর সময় resolve হয়)
```

| `auth=` | `outbound_auth=` |
|---|---|
| **ওরা** আমাদের কাছে password প্রমাণ করবে | **আমরা** ওদের কাছে প্রমাণ করব |
| ফোনের জন্য | Trunk-এর জন্য |

⚠️ **Trunk-এ `auth=` দেওয়া** সবচেয়ে সাধারণ ভুল। Provider-এর INVITE-এ আমরা 401 দিই, provider password জানে না, তাই সব incoming call ব্যর্থ।

### অবস্থা দেখা

```
CLI> pjsip show registrations
 <Registration/ServerURI..............................>  <Auth....................>  <Status.......>
 itsp-b/sip:sip.example.com                              itsp-b                      Registered     (exp. 3584s)
```

| Status | মানে | করণীয় |
|---|---|---|
| `Registered` | ঠিক আছে | |
| `Unregistered` | এখনও চেষ্টা হয়নি/হচ্ছে | অপেক্ষা, logger দেখুন |
| `Rejected` | ওরা না বলেছে, বা উত্তরই আসেনি | Password, IP whitelist, firewall |
| `Stopped` | হাল ছেড়েছে (`max_retries`/403) | কারণ ঠিক করে `pjsip send register itsp-b` |

Command: `pjsip send register itsp-b`, `pjsip send unregister itsp-b`।

---

## 8.4 Wizard: ছোট config

`pjsip_wizard.conf`-এ একটা section থেকেই endpoint+auth+aor+identify+registration তৈরি হয়:

```ini
[phone-tpl](!)
type=wizard
accepts_auth=yes
accepts_registrations=yes
has_hint=yes                       ; BLF hint নিজে বানায়
hint_context=hints
hint_exten=${ENDPOINT}
endpoint/context=internal
endpoint/allow=!all,alaw,g722
endpoint/direct_media=no
endpoint/rewrite_contact=yes
endpoint/rtp_symmetric=yes
aor/max_contacts=2
aor/qualify_frequency=60

[1010](phone-tpl)
inbound_auth/username=1010
inbound_auth/password=Hq2!xPz8Rk

[itsp-c]
type=wizard
sends_auth=yes
sends_registrations=yes
remote_hosts=sip.example.net
outbound_auth/username=myuser
outbound_auth/password=mysecret
endpoint/context=from-trunk
endpoint/allow=!all,alaw
```

`object/option` ধরনের লেখা: যেমন `endpoint/context`, `aor/max_contacts`। CLI: `pjsip export config_wizard primitives to /tmp/pj.conf` দিলে ভেতরে কী বানাল দেখা যায়।

💡 ৫০-এর বেশি ফোন হলে wizard বা realtime (Module 15) নিন।

---

## 8.5 Endpoint option, দল ধরে ⭐

### NAT ও media

| Option | Default | কখন বদলাবেন |
|---|---|---|
| `direct_media` | `yes` | ⭐ প্রায় সবসময় `no`। `yes` হলে দুই ফোন সরাসরি RTP পাঠায়: NAT-এ শব্দ যায় না, recording হয় না |
| `rtp_symmetric` | `no` | NAT-এ `yes` |
| `force_rport` | `yes` | রেখে দিন |
| `rewrite_contact` | `no` | NAT-এর পেছনের ফোনে `yes`; **trunk-এ সাধারণত `no`** |
| `ice_support` | `no` | WebRTC/STUN client |
| `rtp_timeout` | `0` | `60`: ৬০ সেকেন্ড RTP না এলে call কাটো (ভূতুড়ে call ঠেকায়) |
| `rtp_timeout_hold` | `0` | `600` |
| `rtp_keepalive` | `0` | `15`: NAT-এর ছিদ্র খোলা রাখে |

### পরিচয় ও privacy

| Option | কাজ |
|---|---|
| `callerid` | এই ফোনের Caller ID |
| `from_user` / `from_domain` | যাওয়া INVITE-এর From |
| `send_pai` / `send_rpid` | আসল CLI আলাদা header-এ |
| `trust_id_inbound` | আসা PAI/RPID বিশ্বাস (শুধু trunk) |
| `identify_by` | এই endpoint কীভাবে চেনা যাবে |

### Media ও DTMF

| Option | কাজ |
|---|---|
| `allow` / `disallow` | Codec ও ক্রম। `allow=!all,alaw` = এক লাইনে |
| `dtmf_mode` | `rfc4733`, `inband`, `info`, `auto`, `auto_info` |
| `media_encryption` | `no`, `sdes`, `dtls` ([Module 24](24-srtp.md)) |
| `t38_udptl` | Fax |
| `tos_audio` / `cos_audio` | QoS: `tos_audio=ef` |

### সীমা ও BLF

| Option | কাজ |
|---|---|
| `device_state_busy_at=1` | ১টা call-এ থাকলেই busy ধরো (call waiting বন্ধ) |
| `call_group` / `pickup_group` | `*8` দিয়ে অন্যের ring ধরা |
| `allow_subscribe` | BLF subscribe করার অনুমতি |
| `mailboxes=1001@default` | Voicemail বাতি |
| `set_var=RECORD=yes` | প্রতিটা channel-এ variable |
| `language=bn` | Sound-এর ভাষা folder |

---

## 8.6 AOR option

| Option | কাজ | পরামর্শ |
|---|---|---|
| `max_contacts` | কয় device | ফোনে 1–5। `0` হলে register-ই হবে না |
| `remove_existing` | সীমা ভরলে পুরনো সরাও | `yes`, নইলে ফোন restart-এর পর 403 |
| `remove_unavailable` | আগে মৃতগুলো সরাও | multi-device-এ `yes` |
| `qualify_frequency` | কত সেকেন্ডে OPTIONS | 30–60; NAT-ও খোলা থাকে |
| `qualify_timeout` | কত সেকেন্ডে উত্তর না এলে মৃত | 3.0 |
| `minimum_expiration` / `maximum_expiration` | Register-এর মেয়াদ | NAT-এ max `300` |
| `contact` | স্থায়ী ঠিকানা | Trunk |
| `support_path` | Proxy-র পেছনে | Kamailio থাকলে `yes` |

---

## 8.7 BLF ও hint

```ini
[hints]
exten => _1XXX,hint,PJSIP/${EXTEN}
```

`[internal]`-এ `include => hints` দিন (বা endpoint-এ `subscribe_context=hints`)। ফোনের BLF key-তে 1002 বসালে বাতি জ্বলবে।

```
CLI> core show hints
CLI> pjsip show subscriptions inbound
```

---

## 8.8 একাধিক trunk ও failover

```ini
[out-mobile]
exten => _01[3-9]XXXXXXXX,1,Dial(PJSIP/${EXTEN}@itsp-a,40)
 same => n,GotoIf($["${DIALSTATUS}" = "CHANUNAVAIL" | "${DIALSTATUS}" = "CONGESTION"]?backup)
 same => n,Hangup(${HANGUPCAUSE})
 same => n(backup),NoOp(itsp-a failed cause=${HANGUPCAUSE})
 same => n,Dial(PJSIP/${EXTEN}@itsp-b,40)
 same => n,Hangup(${HANGUPCAUSE})
```

⚠️ `BUSY` বা `NOANSWER`-এ backup দিয়ে আবার call করবেন না। Customer সত্যিই ব্যস্ত, দুবার বাজবে।

`qualify_frequency` চালু থাকলে মৃত trunk-এ Dial সাথে সাথে `CHANUNAVAIL` হয়, তাই failover তাৎক্ষণিক।

---

## 8.9 Troubleshooting

| লক্ষণ | কারণ | সমাধান |
|---|---|---|
| Incoming call-এ `No matching endpoint found` | Provider-এর IP `identify`-তে নেই | Log-এর IP যোগ করুন; `pjsip show identify itsp-a` |
| Incoming-এ বারবার 401 | Trunk endpoint-এ `auth=` | সরান |
| `There were no auth ids available` | ওরা password চাইছে, `outbound_auth` নেই | যোগ করুন |
| Outgoing 403 | CLI অনুমোদিত নয় বা balance শেষ | `from_user`, `CALLERID(num)` |
| `Could not create dialog to invalid URI 'itsp-a'` | aor-এ contact নেই/Unavail | `pjsip show aor itsp-a` |
| Endpoint-এর setting কাজ করছে না | একই নামের দুই section, বা type বাদ | `pjsip show endpoint X`; startup log |

---

## ✅ Checkpoint

- [ ] `auth` বনাম `outbound_auth`
- [ ] IP trunk ও register trunk নিজে লিখতে পারি
- [ ] `identify` ছাড়া incoming কেন ব্যর্থ
- [ ] `max_retries`, `forbidden_retry_interval` কেন বদলাই

## 🧪 Practice

1. দ্বিতীয় একটা Asterisk VM-কে "provider" বানান। প্রথমটা সেখানে register করুক, দুই দিকে call করুন।
2. একই trunk IP-ভিত্তিক করে আবার করুন।
3. Provider VM বন্ধ করে failover পরীক্ষা করুন।
4. ৫টা extension wizard দিয়ে বানান।

---

[⬅ পূর্ববর্তী: Dialplan Advanced: Function, শর্ত, Gosub ও Hangup Handler](07-dialplan-advanced.md) | [Course home](README.md) | [পরবর্তী: chan_sip ও PJSIP-এ Migration ➡](09-chan-sip-and-migration.md)
