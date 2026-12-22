# Module 06: Dialplan: Asterisk-এর মগজ

[⬅ পূর্ববর্তী: PJSIP: প্রথম Extension ও প্রথম Call](05-pjsip-and-first-call.md) | [Course home](README.md) | [পরবর্তী: Dialplan Advanced: Function, শর্ত, Gosub ও Hangup Handler ➡](07-dialplan-advanced.md)

**Level:** Beginner · **সময়:** ৪–৫ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 6.1 চারটা শব্দ

```
[internal]                                 ← context
exten => 1002,1,Dial(PJSIP/1002,25)
          │   │  │    └──────┬─────┘
          │   │  │           └─ argument
          │   │  └─ application (কী করবে)
          │   └─ priority (ধাপ নম্বর)
          └─ extension (কী dial হয়েছে)
```

| শব্দ | উপমা |
|---|---|
| **Context** | একটা ঘর। এক ঘরের লোক অন্য ঘরের জিনিস দেখে না (security!) |
| **Extension** | ঘরের দরজায় লেখা নম্বর |
| **Priority** | কাজের তালিকায় ক্রম: ১, ২, ৩... |
| **Application** | একেকটা কাজ |

সুবিধাজনক লেখা:

```ini
exten => 1002,1,NoOp(শুরু)     ; প্রথমটা সবসময় 1
 same => n,Dial(PJSIP/1002,25)  ; same = একই extension, n = next (আগেরটা+1)
 same => n(end),Hangup()        ; (end) = label, পরে Goto(end) করা যায়
```

---

## 6.2 Pattern: এক লাইনে হাজার নম্বর ⭐

`_` (underscore) দিয়ে শুরু হলে pattern।

| চিহ্ন | মেলে |
|---|---|
| `X` | 0–9 |
| `Z` | 1–9 |
| `N` | 2–9 |
| `[15-7]` | 1, 5, 6, 7 |
| `.` | এক বা তার বেশি যেকোনো কিছু |
| `!` | শূন্য বা তার বেশি যেকোনো কিছু (সাথে সাথে মেলে) |

| Pattern | মানে (বাংলাদেশ উদাহরণ) |
|---|---|
| `_1XXX` | ৪ অঙ্কের extension, ১ দিয়ে শুরু |
| `_01[3-9]XXXXXXXX` | ⭐ মোবাইল: 01 + (3–9) + ৮ অঙ্ক = ১১ অঙ্ক |
| `_09XXXXXXXXX` | IP phone (096...) |
| `_00.` | International |
| `_+880XXXXXXXXXX` | E.164 format |

### কোনটা আগে মেলে?

Asterisk লেখার ক্রম দেখে না, **সবচেয়ে নির্দিষ্টটা** বাছে। `1002` থাকলে `_1XXX`-এর আগে সেটাই। নিশ্চিত হতে:

```
CLI> dialplan show 1002@internal
```

⚠️ **`_.` কখনো নয়।** এটা `h`, `t`, `i`, `s` সবকিছু ধরে ফেলে, অদ্ভুত loop হয়। `_X.` লিখুন।

⚠️ **`_X.` outgoing context-এ দেবেন না।** তাহলে যেকেউ যেকোনো দেশে call করতে পারবে। প্রতিটা অনুমোদিত নম্বর-ধরন আলাদা লিখুন।

---

## 6.3 বিশেষ extension

| নাম | কখন চলে |
|---|---|
| `s` | start: নম্বর ছাড়া call এলে, বা IVR-এর শুরু |
| `i` | invalid: মেনুতে ভুল চাপ |
| `t` | timeout: কিছু চাপেনি |
| `h` | hangup-এর পর (নতুন কাজে hangup handler ভালো) |
| `T` | AbsoluteTimeout শেষ |
| `a` / `o` | Voicemail-এ `*` / `0` চাপলে |

---

## 6.4 সবচেয়ে দরকারি application

### Dial ⭐⭐

```
Dial(PJSIP/1002&PJSIP/1003,25,tTkm(default)U(agent-info^1001))
     └───────┬───────────┘ │  └─────────────┬────────────────┘
        কাকে (& = একসাথে)  │              options
                          timeout (সেকেন্ড)
```

| Option | কাজ |
|---|---|
| `t` / `T` | যাকে call / যে call করেছে, সে `#` (features.conf) দিয়ে transfer করতে পারবে |
| `k` / `K` | Call park করতে দাও (callee / caller) |
| `r` | নকল ringback শোনাও (সাধারণত লাগে না) |
| `m(class)` | Ring-এর বদলে music |
| `g` | অপর পাশ রাখলে dialplan-এ পরের ধাপে যাও |
| `L(x:y:z)` | সর্বোচ্চ x ms; y ms বাকি থাকতে সতর্ক, প্রতি z ms-এ |
| `S(x)` | ধরার x সেকেন্ড পর কেটে দাও |
| `A(file)` | যে ধরবে তাকে sound শোনাও ("এই call record হচ্ছে") |
| `U(context^arg)` | ধরার পর callee-র channel-এ Gosub চালাও |
| `b(ctx^exten^pri)` | Callee channel তৈরির পর, INVITE যাওয়ার আগে Gosub (header যোগ করতে) |
| `H` / `h` | Caller / callee `*` চেপে কাটতে পারবে |

Dial শেষে ফল থাকে `${DIALSTATUS}`-এ:

| DIALSTATUS | মানে |
|---|---|
| `ANSWER` | কথা হয়েছে |
| `NOANSWER` | কেউ ধরেনি (timeout) |
| `BUSY` | ব্যস্ত |
| `CANCEL` | Caller আগে রেখে দিয়েছে |
| `CONGESTION` | Network/trunk সমস্যা |
| `CHANUNAVAIL` | Device register নেই / channel বানানো গেল না |

### অন্যান্য

| Application | কাজ | উদাহরণ |
|---|---|---|
| `Answer([ms])` | Call ধরো | `Answer(500)` ধরে আধা সেকেন্ড থামো |
| `Playback(file)` | Sound বাজাও, চাপ উপেক্ষা | `Playback(custom/welcome)` |
| `Background(file)` | বাজাও, চাপ দিলে সেই extension-এ যাও (IVR) | |
| `WaitExten(n)` | n সেকেন্ড চাপের অপেক্ষা | |
| `Read(var,file,digits,,tries,timeout)` | চাপা অঙ্ক variable-এ রাখো | `Read(PIN,enter-pin,4,,3,5)` |
| `Goto(ctx,ext,pri)` | লাফ দাও | `Goto(internal,1001,1)` |
| `Gosub(ctx,ext,pri(args))` | গিয়ে ফিরে এসো (function call) | |
| `Set(X=1)` | Variable লেখা | |
| `NoOp(text)` | কিছু না করে log-এ দেখাও ⭐ debug | |
| `Verbose(1,text)` | Verbose log-এ লেখো | |
| `Wait(n)` | চুপচাপ অপেক্ষা | |
| `Hangup([cause])` | কাটো | `Hangup(17)` = busy |
| `SayDigits` / `SayNumber` | অঙ্ক বলো | |

> 💡 `Playback`-এ file-এর **extension লিখবেন না**। `Playback(custom/welcome)` লিখলে Asterisk নিজেই `welcome.alaw`, `welcome.wav`-এর মধ্যে সবচেয়ে সস্তাটা বাছে।

---

## 6.5 Variable

```ini
same => n,Set(DEPT=sales)             ; এই channel-এর
same => n,Set(_DEPT=sales)            ; + সরাসরি সন্তান channel (B-leg) পাবে
same => n,Set(__DEPT=sales)           ; + সব বংশধর
same => n,Set(GLOBAL(OPEN)=yes)       ; সব call-এর জন্য, restart-এ মুছে যায়
same => n,NoOp(${DEPT} ${OPEN})
```

| তৈরি variable | মান |
|---|---|
| `${EXTEN}` | Dial করা নম্বর |
| `${CONTEXT}` / `${PRIORITY}` | এখন কোথায় |
| `${CALLERID(num)}` / `${CALLERID(name)}` | Caller |
| `${CHANNEL}` | Channel-এর নাম |
| `${UNIQUEID}` ⭐ | এই channel-এর একক ID |
| `${CHANNEL(linkedid)}` ⭐ | পুরো call-এর একক ID (সব leg-এ একই) |
| `${EPOCH}` | Unix time |
| `${HANGUPCAUSE}` | কেন কাটল (Q.850 code) |

### কাটাকাটি (substring) ⭐

`${VAR:শুরু:দৈর্ঘ্য}`

| `${EXTEN}` = `901711223344` | ফল |
|---|---|
| `${EXTEN:1}` | `01711223344` (প্রথম ১টা বাদ) |
| `${EXTEN:0:3}` | `901` |
| `${EXTEN:-4}` | `3344` (শেষ ৪) |
| `880${EXTEN:2}` | `8801711223344` |

---

## 6.6 পুরো অফিসের dialplan

```ini
[globals]
TRUNK=provider

; ---------- Building block ----------
[ext-local]
exten => _1XXX,1,NoOp(Internal ${CALLERID(num)} -> ${EXTEN})
 same => n,Dial(PJSIP/${EXTEN},25,tT)
 same => n,Goto(vm-${DIALSTATUS},1)
exten => vm-BUSY,1,Playback(vm-isonphone)
 same => n,Hangup(17)
exten => _vm-.,1,Playback(vm-nobodyavail)
 same => n,Hangup()

[ext-features]
exten => 600,1,Answer()
 same => n,Echo()

[out-mobile]
exten => _01[3-9]XXXXXXXX,1,Set(CALLERID(num)=09612345678)
 same => n,Dial(PJSIP/${EXTEN}@${TRUNK},45)
 same => n,Hangup(${HANGUPCAUSE})

[out-international]
exten => _00.,1,NoOp(ISD by ${CALLERID(num)})
 same => n,Dial(PJSIP/${EXTEN}@${TRUNK},60)
 same => n,Hangup()

; ---------- অনুমতির স্তর ----------
[internal]                      ; সাধারণ কর্মী
include => ext-local
include => ext-features
include => out-mobile

[internal-boss]                 ; বস: + international
include => internal
include => out-international

; ---------- বাইরে থেকে আসা ----------
[from-trunk]
exten => 09612345678,1,Goto(ivr-main,s,1)
exten => _X.,1,NoOp(Unknown DID ${EXTEN})
 same => n,Hangup(1)
```

> ⭐ **Security-র মূল নকশা:** `from-trunk`-এ কখনো `include => out-mobile` বা `out-international` নয়। করলে বাইরের যেকেউ আপনার খরচে দুনিয়া জুড়ে call করবে। এটাই **toll fraud**।

`PJSIP/${EXTEN}@${TRUNK}`: বাম পাশ = কোন নম্বর, ডান পাশ = কোন endpoint দিয়ে।

---

## 6.7 Debug

```
CLI> core set verbose 5
CLI> dialplan show internal
CLI> dialplan show 01711223344@internal      ; কোন context থেকে মিলল দেখায়
```

| লক্ষণ | কারণ |
|---|---|
| `Call (UDP:...) to extension '1009' rejected because extension not found in context 'internal'` | Endpoint-এর `context` ঠিক, কিন্তু সেখানে নম্বরটা নেই |
| বদলেছি, কাজ করছে পুরনোটা | `dialplan reload` দেননি |
| `No application 'Dail'` | বানান ভুল |
| `Playback` নীরব | File নেই বা `Answer()` করেননি; log-এ `File ... does not exist in any format` |

---

## ✅ Checkpoint

- [ ] Context কেন security-র দেয়াল
- [ ] `_01[3-9]XXXXXXXX` নিজে লিখতে পারি
- [ ] `Dial`-এর ৫টা option ও সব DIALSTATUS
- [ ] `${EXTEN:1}`, `_VAR`, `__VAR`

## 🧪 Practice

1. `*10`-এ সময় বলে দেওয়ার extension বানান (`SayUnixTime()`; `core show application SayUnixTime`)।
2. ১০০২ ২০ সেকেন্ডে না ধরলে ১০০৩ বাজবে, তারপর voicemail-এর বদলে দুঃখিত বার্তা।
3. একটা context বানান যেখান থেকে শুধু অভ্যন্তরীণ call যায়। ১০০৩-কে সেখানে দিন, প্রমাণ করুন মোবাইলে call যায় না।
4. `dialplan show 01711223344@internal-boss` চালিয়ে include-এর পথ দেখুন।

---

[⬅ পূর্ববর্তী: PJSIP: প্রথম Extension ও প্রথম Call](05-pjsip-and-first-call.md) | [Course home](README.md) | [পরবর্তী: Dialplan Advanced: Function, শর্ত, Gosub ও Hangup Handler ➡](07-dialplan-advanced.md)
