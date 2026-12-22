# Module 35: Tool: Kamailio, rtpengine ও High Availability

[⬅ পূর্ববর্তী: FreePBX (Asterisk-এর Web GUI)](34-freepbx.md) | [Course home](README.md) | [পরবর্তী: Docker, Ansible, Backup ও Upgrade ➡](36-docker-ansible-backup-upgrade.md)

**Level:** Expert · **সময়:** ৫–৬ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 35.1 একটা Asterisk কখন যথেষ্ট নয়

| | Asterisk (B2BUA) | Kamailio (SIP proxy) |
|---|---|---|
| উপমা | Receptionist: কথা বলে, ধরে রাখে, record করে | Traffic police: শুধু পথ দেখায় |
| Media ছোঁয় | হ্যাঁ | না (rtpengine ছোঁয়) |
| ক্ষমতা | শত–হাজার call | হাজার হাজার CPS |
| IVR, queue, voicemail | ✅ | ❌ |

```
                      ┌──────────── VIP 203.0.113.5 ────────────┐
 ফোন / Provider ─────►│ Kamailio-1 (active)  Kamailio-2 (standby)│  SIP routing, security
                      │ rtpengine-1          rtpengine-2         │  RTP, NAT, SRTP ↔ RTP
                      └─────────┬─────────────────┬─────────────┘
                          Asterisk-1         Asterisk-2             IVR, queue, recording
                                └───── MariaDB (realtime) ─────┘
```

**আগে ভাবুন লাগবে কিনা।** ২০০ user-এর অফিসে একটা ভালো Asterisk + একটা standby-ই যথেষ্ট (35.6)। Kamailio আনুন যখন: একাধিক PBX, হাজার হাজার register, বা maintenance-এ শূন্য downtime দরকার।

---

## 35.2 rtpengine: media-র জন্য

```bash
sudo apt install -y rtpengine-daemon          # 🟠 Ubuntu 24.04/Debian; 🔴 RPM repo/source থেকে
```

`/etc/rtpengine/rtpengine.conf`:

```ini
[rtpengine]
table = -1                                    ; kernel module ছাড়া (শুরুর জন্য সহজ)
interface = 203.0.113.5                       ; NAT-এর পেছনে হলে: 10.0.0.5!203.0.113.5
listen-ng = 127.0.0.1:2223                    ; Kamailio এখানে আদেশ দেয় ⭐ কখনো বাইরে খুলবেন না
port-min = 30000
port-max = 40000
timeout = 60                                  ; ৬০ s packet না এলে call মুছো
tos = 184                                     ; DSCP EF (voice অগ্রাধিকার)
```

| চাবি | ব্যাখ্যা |
|---|---|
| `interface = ভেতর!বাইরে` | `!`-এর বাঁয়ে আসল IP, ডানে SDP-তে যেটা লেখা হবে |
| `table = 0` | Kernel module দিয়ে packet কপি, CPU অনেক কম। ব্যস্ত system-এ এটা |

---

## 35.3 Kamailio config ⭐ (Asterisk 22-এর সঙ্গে call দিয়ে পরীক্ষিত)

`/etc/kamailio/dispatcher.list`:

```
# setid  destination             flags  priority
1        sip:10.0.0.11:5060      0      10
1        sip:10.0.0.12:5060      0      10
```

`/etc/kamailio/kamailio.cfg`:

```
#!KAMAILIO
# ---- Global ----
debug=2
log_stderror=no
log_facility=LOG_LOCAL1
children=4
listen=udp:203.0.113.5:5060
listen=tcp:203.0.113.5:5060

# ---- Module ----
loadmodule "tm.so"
loadmodule "sl.so"
loadmodule "rr.so"
loadmodule "pv.so"
loadmodule "maxfwd.so"
loadmodule "textops.so"
loadmodule "siputils.so"
loadmodule "sanity.so"
loadmodule "xlog.so"
loadmodule "dispatcher.so"
loadmodule "rtpengine.so"
loadmodule "pike.so"
loadmodule "htable.so"
loadmodule "path.so"
loadmodule "jsonrpcs.so"
loadmodule "ctl.so"

modparam("rr", "enable_full_lr", 1)
modparam("dispatcher", "list_file", "/etc/kamailio/dispatcher.list")
modparam("dispatcher", "flags", 2)
modparam("dispatcher", "xavp_dst", "_dsdst_")
modparam("dispatcher", "ds_ping_interval", 10)
modparam("dispatcher", "ds_ping_method", "OPTIONS")
modparam("dispatcher", "ds_probing_mode", 1)
modparam("dispatcher", "ds_ping_reply_codes", "class=2;code=401;code=404")
modparam("dispatcher", "ds_probing_threshold", 3)
modparam("dispatcher", "ds_inactive_threshold", 2)
modparam("path", "use_received", 1)
modparam("rtpengine", "rtpengine_sock", "udp:127.0.0.1:2223")
modparam("pike", "sampling_time_unit", 2)
modparam("pike", "reqs_density_per_unit", 30)
modparam("htable", "htable", "ipban=>size=8;autoexpire=300;")

# ---- Main ----
request_route {
    # ১. আবর্জনা ও আক্রমণ বাদ
    if (!mf_process_maxfwd_header("10")) { sl_send_reply("483", "Too Many Hops"); exit; }
    if (!sanity_check("1511", "7")) exit;
    if ($ua =~ "friendly-scanner|sipvicious|sipcli") exit;
    if (!ds_is_from_list("1")) {
        if ($sht(ipban=>$si) != $null) exit;
        if (!pike_check_req()) {
            xlog("L_ALERT", "PIKE: $si blocked, ua=$ua\n");
            $sht(ipban=>$si) = 1;
            exit;
        }
    }

    # ২. চলমান dialog-এর request (ACK, BYE, re-INVITE)
    if (has_totag()) {
        if (loose_route()) { route(MEDIA); route(RELAY); exit; }
        if (is_method("ACK") && t_check_trans()) { t_relay(); exit; }
        sl_send_reply("404", "Not here");
        exit;
    }
    if (is_method("CANCEL")) { if (t_check_trans()) route(RELAY); exit; }
    t_check_trans();

    if (is_method("INVITE|SUBSCRIBE")) record_route();

    # ৩. PBX থেকে বাইরে (ফোন বা provider): Route header ধরে এগোও
    if (ds_is_from_list("1")) {
        if (loose_route() || uri != myself) { route(MEDIA); route(RELAY); }
        sl_send_reply("404", "No route");
        exit;
    }

    # ৪. বাইরে থেকে PBX-এ: Asterisk বাছাই
    if (is_method("REGISTER")) {
        add_path_received();                     # ফেরার পথ লিখে দাও
        if (!ds_select_dst("1", "1")) { sl_send_reply("503", "No PBX"); exit; }
    } else if (is_method("OPTIONS") && uri == myself) {
        sl_send_reply("200", "OK"); exit;
    } else {
        if (!ds_select_dst("1", "0")) { sl_send_reply("503", "No PBX"); exit; }
    }
    t_on_failure("PBX_FAIL");
    route(MEDIA);
    route(RELAY);
}

route[MEDIA] {
    if (is_method("BYE|CANCEL")) { rtpengine_delete(); return; }
    if (has_body("application/sdp")) {
        rtpengine_manage("replace-origin replace-session-connection ICE=remove");
    }
    t_on_reply("MEDIA_REPLY");
}

onreply_route[MEDIA_REPLY] {
    if (has_body("application/sdp")) {
        rtpengine_manage("replace-origin replace-session-connection ICE=remove");
    }
}

route[RELAY] { if (!t_relay()) sl_reply_error(); exit; }

failure_route[PBX_FAIL] {
    if (t_is_canceled()) exit;
    # PBX মৃত বা 503 → পরের PBX
    if (t_check_status("503") || (t_branch_timeout() && !t_branch_replied())) {
        ds_mark_dst("ip");
        if (ds_next_dst()) { t_on_failure("PBX_FAIL"); route(RELAY); }
    }
}
```

```bash
kamailio -c -f /etc/kamailio/kamailio.cfg          # -c = শুধু যাচাই ⭐
sudo systemctl restart kamailio
kamcmd dispatcher.list | grep -E 'URI|FLAGS'       # AP = Active + Probing
kamcmd dispatcher.set_state d 1 sip:10.0.0.11:5060 # maintenance: নতুন call আর যাবে না ⭐
kamcmd dispatcher.set_state a 1 sip:10.0.0.11:5060
kamcmd dispatcher.reload
kamcmd stats.get_statistics all | head
```

| FLAGS | মানে |
|---|---|
| `AP` | Active, নজরে আছে |
| `TP` | Trying: উত্তর সন্দেহজনক |
| `IP` | Inactive (মৃত) |
| `DX` | আপনি নিজে বন্ধ করেছেন |

### যে কথাগুলো কেউ বলে না (lab-এ ভুগে শেখা) ⭐

1. **`ds_ping_reply_codes`**: Asterisk অচেনা OPTIONS-এর উত্তরে 401 বা 404 দেয়। Kamailio শুধু 200 মানে, তাই সুস্থ PBX-ও `TP` দেখায়। `class=2;code=401;code=404` দিলে `AP`।
2. **`ds_select_dst`-এর algorithm:** Digest login-এ দুটো INVITE যায় (প্রথমটায় 401)। Round-robin (`4`) দিলে দ্বিতীয়টা **অন্য** PBX-এ যেতে পারে, সে ওই nonce চেনে না → অনন্ত 401। তাই `0` (Call-ID-র hash) বা `1` (From-এর hash)।
3. **Path:** PBX-কে জানতে হবে ফোনে ফিরতে Kamailio হয়ে যেতে হবে। Asterisk-এ দুটোই লাগে:

```ini
[1002]
type=aor
max_contacts=2
support_path=yes              ; ⭐ Path header মনে রাখো
[1002]
type=endpoint
rewrite_contact=no            ; ⭐ yes হলে ফোনের ঠিকানার বদলে Kamailio-র ঠিকানা বসে, ফোনে call যায় না
```

`pjsip show contacts`-এ ফোনের **আসল** IP দেখলে ঠিক আছে।

| Algorithm | কীভাবে ভাগ করে |
|---|---|
| `0` | Call-ID hash (call-এর জন্য) |
| `1` | From URI hash (একই user সবসময় একই PBX: REGISTER-এ) |
| `4` | Round-robin (login নেই এমন trunk traffic) |
| `8` | Priority ধরে (active/standby) |
| `10` | সবচেয়ে কম call যেটায় |

---

## 35.4 দুই Asterisk, এক তথ্য

| তথ্য | কীভাবে ভাগ |
|---|---|
| Endpoint, auth, aor | MariaDB realtime ([Module 15](15-external-database-odbc-realtime.md)) |
| Contact (কে কোথায় register) | `ps_contacts` realtime, যেন যেকোনো PBX ফোন খুঁজে পায় |
| Dialplan, IVR শব্দ | Git + Ansible ([Module 36](36-docker-ansible-backup-upgrade.md)) |
| Voicemail, recording | NFS/object storage |
| CDR, queue_log | এক DB, সাথে `systemname` column |
| Queue | ⚠️ ভাগ হয় না। প্রতি queue-কে একটা PBX-এ রাখুন, অন্যটা backup |
| Device state (BLF) | `res_pjsip_outbound_publish` বা Corosync |

---

## 35.5 keepalived: ভাসমান IP (VIP)

```
# /etc/keepalived/keepalived.conf (Kamailio-1)
global_defs {
    script_user root
    enable_script_security
}
vrrp_script chk_kam {
    script "/usr/sbin/kamcmd core.uptime"
    interval 2
    fall 3
    rise 2
}
vrrp_instance SIP {
    state BACKUP
    nopreempt
    interface eth0
    virtual_router_id 51
    priority 150                  # দ্বিতীয়টায় 100
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass s1pVip22
    }
    virtual_ipaddress {
        203.0.113.5/24
    }
    track_script {
        chk_kam
    }
}
```

| অংশ | মানে |
|---|---|
| `priority` | বড়টা master |
| `nopreempt` | পুরনো master ফিরে এলেও আবার হাতবদল নয় (দুবার call কাটা এড়ায়) |
| প্রতি লাইনে একটা নির্দেশ | `;` দিয়ে এক লাইনে লেখা চলে না |
| `track_script` + `fall 3` | Kamailio ৩ বার সাড়া না দিলে VIP অন্যটায় |

```bash
sudo keepalived -t -f /etc/keepalived/keepalived.conf    # যাচাই
ip -br a show eth0                                        # VIP কার কাছে?
sudo sysctl -w net.ipv4.ip_nonlocal_bind=1               # standby-তেও VIP-তে bind করার অনুমতি
```

⚠️ **দুই জায়গায় VIP (split brain)** হয় VRRP (protocol 112) firewall-এ আটকালে। Cloud-এ সাধারণত multicast VRRP চলে না: cloud-এর floating IP/load balancer লাগবে।

---

## 35.6 ছোট অফিসের সহজ HA

```
Asterisk-A (active, VIP)  ◄── keepalived ──►  Asterisk-B (standby)
      └── config, astdb, voicemail: প্রতি মিনিটে rsync / DB replication ──┘
```

- Failover ৫–১০ সেকেন্ড; **চলমান call কাটে**, নতুন call চলে
- ফোনের register মেয়াদ ছোট (৬০–১২০ s) রাখুন
- `notify_master` script-এ `asterisk -rx 'module reload res_pjsip_outbound_registration.so'`
- **Active/Active লোভ করবেন না** যতক্ষণ এটা অপর্যাপ্ত নয়

চলমান call বাঁচানো Asterisk নিজে পারে না। দরকার হলে provider-level failover ও দুই site ভাবুন।

---

## 35.7 HA পরীক্ষা ⭐

পরীক্ষা না করা HA মানে HA নেই। মাসে একবার:

| পরীক্ষা | আশা |
|---|---|
| Asterisk-1 `systemctl stop` | ২০–৩০ s-এ dispatcher `IP`, নতুন call দ্বিতীয়টায় |
| Kamailio-1 বন্ধ | VIP ৩–৬ s-এ সরে |
| Network cable খোলা | Split brain হয় না |
| MariaDB বন্ধ | Register করা ফোনে call চলে? (`cache` ভাবুন) |

---

## 35.8 Troubleshooting

| লক্ষণ | কারণ |
|---|---|
| সব PBX `TP`/`IP` | `ds_ping_reply_codes`; PBX-এর ACL-এ Kamailio-র IP |
| 401 বারবার | Algorithm round-robin |
| Register হয়, incoming যায় না | `support_path`, `rewrite_contact` |
| 32 s-এ কাটে | `record_route()` বাদ; ACK-এর Route |
| Signaling ঠিক, কণ্ঠ নেই | rtpengine চলছে? Port 30000–40000? `interface`-এর `!` অংশ |
| Kamailio log কোথায় | `log_facility=LOG_LOCAL1`: `journalctl -u kamailio` |
| Asterisk security log-এ সব আক্রমণ Kamailio-র IP | Ban Kamailio-তে করুন (pike + htable), PBX-এর fail2ban-এ Kamailio-কে `ignoreip` ⭐ |

---

## ✅ Checkpoint

- [ ] B2BUA বনাম proxy ব্যাখ্যা করতে পারি
- [ ] Kamailio দিয়ে REGISTER ও দুই দিকের call চলেছে
- [ ] একটা PBX বন্ধ করলেও নতুন call চলে
- [ ] VIP failover পরীক্ষা করেছি

## 🧪 Practice

1. এক machine-এ Kamailio (5066) + Asterisk (5060) বসিয়ে [SIPp](31-sipp-load-testing.md) দিয়ে Kamailio হয়ে call করুন।
2. Algorithm `4` করে login ভাঙতে দেখুন, তারপর ঠিক করুন।
3. SIPp load চলাকালে একটা PBX বন্ধ করে কয়টা call ব্যর্থ হয় গুনুন।

---

[⬅ পূর্ববর্তী: FreePBX (Asterisk-এর Web GUI)](34-freepbx.md) | [Course home](README.md) | [পরবর্তী: Docker, Ansible, Backup ও Upgrade ➡](36-docker-ansible-backup-upgrade.md)
