# Module 11: IVR, Voicemail, Transfer, Parking ও Conference

[⬅ পূর্ববর্তী: NAT, Codec ও Audio Quality](10-nat-codec-and-audio-quality.md) | [Course home](README.md) | [পরবর্তী: Queue ও Call Center ➡](12-queue-and-call-center.md)

**Level:** Intermediate · **সময়:** ৪–৫ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 11.1 Sound file বানানো

Asterisk-এর সবচেয়ে স্বচ্ছন্দ format: **8000 Hz, mono, 16-bit WAV**, বা সরাসরি alaw।

```bash
sudo mkdir -p /var/lib/asterisk/sounds/custom
sox welcome.mp3 -r 8000 -c 1 -b 16 /tmp/welcome.wav
sudo cp /tmp/welcome.wav /var/lib/asterisk/sounds/custom/
sudo chown -R asterisk:asterisk /var/lib/asterisk/sounds/custom
```

| অংশ | মানে |
|---|---|
| `-r 8000` | প্রতি সেকেন্ডে ৮০০০ নমুনা |
| `-c 1` | এক channel (mono) |
| `-b 16` | ১৬ bit |

(mp3 পড়তে Ubuntu-তে `sudo apt install sox libsox-fmt-mp3`, অথবা `ffmpeg -i welcome.mp3 -ar 8000 -ac 1 welcome.wav`।) Asterisk নিজেও বদলাতে পারে: `file convert custom/welcome.wav custom/welcome.alaw`।

ফোনেই record করতে:

```ini
exten => *77,1,Answer()
 same => n,Wait(1)
 same => n,Record(custom/new-greeting.wav,5,60,k)   ; ৫ সেকেন্ড চুপ বা ৬০ সেকেন্ডে শেষ
 same => n,Playback(custom/new-greeting)
 same => n,Hangup()
```

### বাংলা sound

`sounds/bn/` folder-এ একই নামের file রাখুন, তারপর `Set(CHANNEL(language)=bn)`। `bn`-এ না পেলে Asterisk নিজেই `en`-এ ফেরে।

---

## 11.2 IVR ⭐

```ini
[ivr-main]
exten => s,1,Answer(500)
 same => n,Set(TRIES=0)
 same => n,Set(CHANNEL(language)=bn)
 same => n(menu),Background(custom/main-menu)   ; "Sales ১, Support ২, Operator ০"
 same => n,WaitExten(5)

exten => 1,1,Goto(q-sales,s,1)
exten => 2,1,Goto(q-support,s,1)
exten => 0,1,Dial(PJSIP/1001,30)
 same => n,Hangup()
exten => _1XXX,1,Goto(ext-local,${EXTEN},1)      ; সরাসরি extension

exten => i,1,Playback(custom/invalid)
 same => n,Goto(retry,1)
exten => t,1,Goto(retry,1)
exten => retry,1,Set(TRIES=$[${TRIES} + 1])
 same => n,GotoIf($[${TRIES} < 3]?s,menu)
 same => n,Goto(0,1)                              ; ৩ বার ব্যর্থ → operator
```

| খুঁটিনাটি | কেন |
|---|---|
| `Answer(500)` | Audio পথ তৈরির সময় দেয়, নইলে প্রথম অক্ষর কেটে যায় |
| `Background` + `WaitExten` | বাজানোর মাঝেও চাপ নেয়, পরেও ৫ সেকেন্ড |
| `1` ও `_1XXX` একসাথে | `1` চাপার পর Asterisk আরও অঙ্কের অপেক্ষা করে (দেরি!)। দ্রুত চাইলে সরাসরি extension বাদ দিন, বা `Set(TIMEOUT(digit)=2)` |
| `TRIES` | অসীম loop ঠেকায়; bot-রা IVR-এ ঘণ্টার পর ঘণ্টা channel আটকে রাখে |

`from-trunk` থেকে IVR-এ পাঠান, কিন্তু IVR context-এ কখনো outgoing context include করবেন না।

---

## 11.3 Voicemail

`voicemail.conf`:

```ini
[general]
format=wav49|wav           ; প্রথমটা email-এ যায়
serveremail=pbx@example.com
attach=yes                 ; email-এ audio জুড়ে দাও
maxsecs=180
minsecs=2
maxmsg=100
maxsilence=10
emaildateformat=%d %B %Y, %I:%M %p
emailsubject=নতুন voicemail ${VM_CALLERID} থেকে
tz=dhaka

[zonemessages]
dhaka=Asia/Dhaka|'vm-received' Q 'digits/at' IMp

[default]
1001 => 7391,Rahim,rahim@example.com,,attach=yes|delete=no
;  │     │     │         │
;  │     PIN   নাম       email
;  mailbox
```

```ini
exten => _1XXX,1,Dial(PJSIP/${EXTEN},25,tT)
 same => n,GotoIf($["${DIALSTATUS}" = "BUSY"]?busy)
 same => n,VoiceMail(${EXTEN}@default,u)        ; u = unavailable বার্তা
 same => n,Hangup()
 same => n(busy),VoiceMail(${EXTEN}@default,b)  ; b = busy বার্তা
 same => n,Hangup()
exten => *97,1,VoiceMailMain(${CALLERID(num)}@default)
```

ফোনের বাতি (MWI): endpoint-এ `mailboxes=1001@default`। Email যেতে server-এ কাজ করা MTA লাগে (`msmtp` বা `postfix` relay)। CLI: `voicemail show users`।

⚠️ PIN `1234` রাখবেন না। Voicemail-এর ভেতর থেকে call-back করিয়ে toll fraud পুরনো কৌশল; `callback`/`dialout` option বন্ধ রাখুন।

---

## 11.4 Transfer, pickup, parking

`features.conf`:

```ini
[featuremap]
blindxfer => ##            ; অন্ধ transfer: ## তারপর নম্বর
atxfer => *2               ; কথা বলে নিয়ে transfer
automixmon => *3           ; এক চাপে recording শুরু/বন্ধ
disconnect => *0
parkcall => #72

[general]
transferdigittimeout=5
featuredigittimeout=1000
```

এগুলো কাজ করতে Dial-এ option লাগে:

| কাজ | Callee | Caller |
|---|---|---|
| Transfer | `t` | `T` |
| Park | `k` | `K` |
| MixMonitor toggle | `x` | `X` |
| Disconnect | `h` | `H` |

Desk phone-এর নিজের Transfer button SIP **REFER** ব্যবহার করে, এই code লাগে না।

⚠️ Trunk থেকে আসা call-এ **caller-কে `T` দেবেন না**। বাইরের লোক `##` চেপে আপনার line দিয়ে বিদেশে call করতে পারবে। `Dial(...,t)` দিন, `tT` নয়।

### Parking

`res_parking.conf`:

```ini
[default]
parkext => 700
parkpos => 701-720
context => parkedcalls
parkingtime => 120
comebacktoorigin = yes
```

`[internal]`-এ `include => parkedcalls`। `700`-এ transfer করলে শোনায় "৭০১"; যেকোনো ফোন থেকে `701` চাপলে call ফেরত।

### Pickup

একই `pickup_group`-এর কারও ফোন বাজলে:

```ini
exten => *8,1,Pickup()
exten => _*8XXXX,1,Pickup(${EXTEN:2}@internal)       ; *81002 = 1002-এর বাজতে থাকা call ধরো
```

---

## 11.5 ConfBridge: conference

```ini
; confbridge.conf
[general]

[default_user]
type=user
announce_join_leave=no
dtmf_passthrough=no
denoise=yes                       ; func_speex লাগে

[meeting_admin](default_user)
type=user
admin=yes
marked=yes
pin=8842

[meeting_user](default_user)
type=user
wait_marked=yes                   ; admin না আসা পর্যন্ত music
end_marked=yes                    ; admin গেলে শেষ
music_on_hold_when_empty=yes
pin=1177

[default_bridge]
type=bridge
max_members=30
record_conference=no
mixing_interval=20

[admin_menu]
type=menu
*1=toggle_mute
*2=admin_toggle_conference_lock
*3=admin_kick_last
```

```ini
exten => 800,1,Answer()
 same => n,ConfBridge(800,default_bridge,meeting_user)
exten => 801,1,Answer()
 same => n,ConfBridge(800,default_bridge,meeting_admin,admin_menu)
```

```
CLI> confbridge list
CLI> confbridge list 800
CLI> confbridge mute 800 PJSIP/1003-0000002f
CLI> confbridge kick 800 all
```

পুরনো `MeetMe` DAHDI চায় ও deprecated; নতুন কাজে শুধু ConfBridge।

---

## 11.6 Music on hold

`musiconhold.conf`:

```ini
[default]
mode=files
directory=moh
sort=random

[office]
mode=files
directory=/var/lib/asterisk/moh-office
```

File গুলো 8 kHz wav/alaw। CLI: `moh show classes`, `moh reload`। ⚠️ Copyright থাকা গান বাজানো অনেক দেশে লাইসেন্স ছাড়া বেআইনি।

---

## 11.7 Troubleshooting

| লক্ষণ | কারণ ও সমাধান |
|---|---|
| IVR চাপ ধরে না | `dtmf_mode` অমিল; `logger.conf`-এ `dtmf` দিয়ে দেখুন আসছে কিনা |
| একই চাপ দুবার | Inband + RFC4733 দুটোই আসছে |
| `File custom/x does not exist in any format` | Path/owner; `core show file formats` |
| শব্দ দ্রুত/ভারী/চিকন | Sample rate 8000 নয়: `soxi file.wav` |
| Voicemail email আসে না | `/var/log/mail.log`, `mail` command দিয়ে আলাদা পরীক্ষা |
| `##` কাজ করে না | Dial-এ `t/T` নেই, বা direct_media |
| Parking বলে invalid | `include => parkedcalls` নেই |

---

## ✅ Checkpoint

- [ ] ৮ kHz mono wav বানানো
- [ ] ৩ বার ভুলে operator-এ যাওয়া IVR
- [ ] Trunk call-এ `T` কেন বিপজ্জনক
- [ ] PIN সহ conference

## 🧪 Practice

1. [Module 01](01-telephony-and-asterisk-basics.md)-এ আঁকা ব্যাংকের IVR-টা বানান (অন্তত দুই স্তর)।
2. বাংলা ও English দুই ভাষার IVR, শুরুতে ভাষা বাছাই।
3. ৩ জনের conference; admin দিয়ে একজনকে mute ও kick।
4. একটা call park করে অন্য ফোন থেকে তুলুন।

---

[⬅ পূর্ববর্তী: NAT, Codec ও Audio Quality](10-nat-codec-and-audio-quality.md) | [Course home](README.md) | [পরবর্তী: Queue ও Call Center ➡](12-queue-and-call-center.md)
