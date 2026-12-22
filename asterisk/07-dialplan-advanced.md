# Module 07: Dialplan Advanced: Function, শর্ত, Gosub ও Hangup Handler

[⬅ পূর্ববর্তী: Dialplan: Asterisk-এর মগজ](06-dialplan-basics.md) | [Course home](README.md) | [পরবর্তী: PJSIP in Depth: Trunk, Registration, Identify, Wizard ➡](08-pjsip-in-depth.md)

**Level:** Beginner → Intermediate · **সময়:** ৪ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 7.1 Expression ও শর্ত

`$[ ... ]`-এর ভেতরে হিসাব ও তুলনা:

```ini
same => n,Set(N=$[${N} + 1])
same => n,GotoIf($["${CALLERID(num)}" = "1001"]?boss:others)
```

```
GotoIf( $[ "${CALLERID(num)}" = "1001" ] ? boss : others )
             └────────শর্ত──────────┘      │      └─ মিথ্যা হলে
                                          └─ সত্য হলে (label, বা ctx,ext,pri)
```

⚠️ **দুই পাশে উদ্ধৃতি `"` দিন।** Variable ফাঁকা হলে `$[ = 1001]` হয়ে syntax error হয়; `"" = "1001"` নিরাপদ।

| Operator | মানে |
|---|---|
| `=` `!=` `<` `>` `<=` `>=` | তুলনা |
| `&` `\|` | এবং / অথবা |
| `+ - * / %` | হিসাব |
| `=~` | regex: `$["${EXTEN}" =~ "^01[3-9]"]` |
| `:` | regex শুরু থেকে |

অন্য রূপ: `ExecIf(শর্ত?App(args):App2(args))`, `GosubIf(...)`, আর function হিসেবে `${IF(শর্ত?ক:খ)}`।

---

## 7.2 অফিসের সময়

```ini
exten => s,1,GotoIfTime(9:00-17:59,sun-thu,*,*?open)
 same => n,Goto(closed,s,1)
 same => n(open),Goto(ivr-main,s,1)
```

`GotoIfTime(সময়, সপ্তাহের দিন, মাসের দিন, মাস [, timezone] ? গন্তব্য)`

| অংশ | উদাহরণ |
|---|---|
| সময় | `9:00-17:59` |
| সপ্তাহের দিন | `sun-thu` (বাংলাদেশের অফিস) |
| মাসের দিন | `1-31` বা `*` |
| মাস | `jan-dec` বা `*` |
| ছুটির দিন | `GotoIfTime(*,*,16,dec?holiday,s,1)` বিজয় দিবস |

⚠️ Server-এর timezone দেখুন: `timedatectl`; ঠিক করতে `sudo timedatectl set-timezone Asia/Dhaka`, তারপর Asterisk restart।

---

## 7.3 প্রতিদিনের function

| Function | কাজ | উদাহরণ |
|---|---|---|
| `CALLERID(num/name)` | Caller পড়া/লেখা | `Set(CALLERID(name)=Sales: ${CALLERID(name)})` |
| `LEN(x)` | দৈর্ঘ্য | `${LEN(${EXTEN})}` |
| `CUT(var,চিহ্ন,ক্ষেত্র)` | টুকরা | `${CUT(DATA,\|,2)}` (`DATA`, `${DATA}` নয়!) |
| `FILTER(অনুমোদিত,x)` ⭐ | শুধু এই অক্ষর রাখো | `${FILTER(0-9,${EXTEN})}` injection ঠেকায় |
| `REGEX("প্যাটার্ন" x)` | মিললে 1 | |
| `STRFTIME(epoch,tz,format)` | তারিখ | `${STRFTIME(${EPOCH},,%Y%m%d-%H%M%S)}` |
| `DB(family/key)` | AstDB | [Module 14](14-astdb.md) |
| `ODBC_X()` | External DB | [Module 15](15-external-database-odbc-realtime.md) |
| `DEVICE_STATE(PJSIP/1001)` | `NOT_INUSE`, `INUSE`, `UNAVAILABLE`... | |
| `PJSIP_DIAL_CONTACTS(1001)` ⭐ | সব contact একসাথে বাজানো | `Dial(${PJSIP_DIAL_CONTACTS(1001)},25)` |
| `PJSIP_HEADER(read/add,নাম)` | SIP header | নিচে |
| `CHANNEL(item)` | Channel-এর তথ্য | `${CHANNEL(pjsip,call-id)}`, `${CHANNEL(rtcp,all)}` |
| `CURL(url)` | HTTP request | CRM lookup |
| `SHELL(cmd)` | Linux command-এর output | ⚠️ user input কখনো নয় |
| `GROUP()` / `GROUP_COUNT()` | একসাথে কত call গোনা | নিচে |
| `HANGUPCAUSE_KEYS()` | প্রতি leg-এ কেন কাটল | |

### SIP header পড়া ও যোগ করা

```ini
; আসা INVITE থেকে পড়া
same => n,Set(PAI=${PJSIP_HEADER(read,P-Asserted-Identity)})

; যাওয়া INVITE-এ যোগ করা: B-leg-এ করতে হয়, তাই Dial-এর b()
same => n,Dial(PJSIP/${EXTEN}@provider,45,b(add-hdr^s^1))

[add-hdr]
exten => s,1,Set(PJSIP_HEADER(add,X-Call-Ref)=${CHANNEL(linkedid)})
 same => n,Return()
```

⚠️ সবচেয়ে সাধারণ ভুল: `Dial`-এর আগে সরাসরি `PJSIP_HEADER(add,...)`। সেটা A-leg-এ লাগে, provider-এর কাছে যায় না।

### Trunk-এ একসাথে সর্বোচ্চ ৩০ call

```ini
same => n,Set(GROUP(trunk)=out)
same => n,GotoIf($[${GROUP_COUNT(out@trunk)} > 30]?full)
same => n,Dial(PJSIP/${EXTEN}@provider,45)
same => n,Hangup()
same => n(full),Playback(all-circuits-busy-now)
same => n,Hangup(34)
```

---

## 7.4 Gosub: নিজের function

`Macro()` Asterisk 21-এ বাদ গেছে। পুরনো dialplan-এ `Macro` দেখলে `Gosub`-এ বদলান।

```ini
[sub-dial-ext]                         ; ব্যবহার: Gosub(sub-dial-ext,s,1(1002,25))
exten => s,1,NoOp(ext=${ARG1} timeout=${ARG2})
 same => n,Set(LOCAL(ext)=${ARG1})     ; LOCAL = শুধু এই Gosub-এর ভেতরে
 same => n,Dial(PJSIP/${ext},${ARG2},tT)
 same => n,Return(${DIALSTATUS})       ; ফেরত মান → ${GOSUB_RETVAL}

[internal]
exten => _1XXX,1,Gosub(sub-dial-ext,s,1(${EXTEN},25))
 same => n,NoOp(Result: ${GOSUB_RETVAL})
```

| Macro | Gosub |
|---|---|
| `Macro(dial,1002)` | `Gosub(sub-dial,s,1(1002))` |
| `${MACRO_EXTEN}` | Argument হিসেবে `${EXTEN}` পাঠান |
| `MacroExit()` | `Return()` |

⚠️ `Return()` ভুলে গেলে call সেখানেই শেষ।

---

## 7.5 Hangup handler: call শেষে কাজ, নিশ্চিতভাবে ⭐

`h` extension-এর সমস্যা: call অন্য context-এ গেলে সেখানকার `h` চলে। Hangup handler channel-এর সাথে লেগে থাকে।

```ini
same => n,Set(CHANNEL(hangup_handler_push)=hdlr,s,1)

[hdlr]
exten => s,1,Verbose(1,END ${CHANNEL} cause=${HANGUPCAUSE} ${CHANNEL(rtcp,all)})
 same => n,Return()
```

`${CHANNEL(rtcp,all)}` থেকে পাওয়া যায় loss, jitter, RTT, যেমন `lp=0;rxjitter=0.000;rtt=0.021;...`। **প্রতিটা call-এর মান log-এ রাখার সবচেয়ে সস্তা উপায় এটাই।** (Media ছাড়া call-এ "has no audio media/RTP session" warning আসে, স্বাভাবিক।)

---

## 7.6 Local channel

`Local/1002@internal` মানে "নিজেই নিজেকে call": dialplan-এর একটা extension-কে channel বানিয়ে ফেলা।

```ini
; ১০০১-এর desk phone বাজুক, ৫ সেকেন্ড পর mobile-ও
same => n,Dial(PJSIP/1001&Local/mob@delay-mobile,30)

[delay-mobile]
exten => mob,1,Wait(5)
 same => n,Dial(PJSIP/01711223344@provider,25)
```

শেষে `/n` (`Local/x@y/n`) দিলে Asterisk channel-টা optimize করে সরিয়ে দেয় না। Recording বা variable হারালে এটা মনে করুন।

---

## 7.7 Loop ও বাস্তব উদাহরণ: PIN দিয়ে international

```ini
[out-international]
exten => _00.,1,Set(TRIES=0)
 same => n,Set(NUM=${FILTER(0-9,${EXTEN})})
 same => n(ask),Read(PIN,enter-password,4,,1,7)
 same => n,GotoIf($["${PIN}" = "${DB(pin/${CALLERID(num)})}" & "${PIN}" != ""]?ok)
 same => n,Set(TRIES=$[${TRIES} + 1])
 same => n,GotoIf($[${TRIES} < 3]?ask)
 same => n,Playback(vm-goodbye)
 same => n,Hangup(21)
 same => n(ok),Set(CDR(userfield)=ISD)
 same => n,Dial(PJSIP/${NUM}@provider,60)
 same => n,Hangup()
```

`"${PIN}" != ""` কেন? DB-তে PIN না থাকলে `"" = ""` সত্য হয়ে সবাই ঢুকে যেত। **ফাঁকা মান পরীক্ষা করা security-র অংশ।**

---

## 7.8 অন্য উপায়ে dialplan

| উপায় | কখন |
|---|---|
| `extensions.conf` ⭐ | সবার আগে, সবচেয়ে প্রচলিত |
| `extensions.lua` (`pbx_lua`) | জটিল logic, programmer-দের পছন্দ |
| `extensions.ael` | পুরনো, নতুন কাজে নয় |
| Realtime (DB) | হাজার নম্বর, web panel থেকে বদল |
| ARI | পুরো logic নিজের application-এ ([Module 19](19-ari.md)) |

---

## ✅ Checkpoint

- [ ] `$["${X}" = "y"]`-এ কেন উদ্ধৃতি
- [ ] Gosub/Return ও ARG
- [ ] `b()` দিয়ে B-leg-এ header
- [ ] Hangup handler দিয়ে মান log করা

## 🧪 Practice

1. রবি–বৃহস্পতি ৯টা–৬টা খোলা, বাকি সময় "বন্ধ" বার্তা, ১৬ ডিসেম্বর ছুটি।
2. একটা extension-এ সর্বোচ্চ ২টা একসাথে call-এর সীমা দিন (`GROUP`)।
3. একটা পুরনো `Macro` ভিত্তিক dialplan ইন্টারনেট থেকে নিয়ে `Gosub`-এ বদলান।
4. প্রতিটা call শেষে linkedid, cause, jitter এক লাইনে log করুন।

---

[⬅ পূর্ববর্তী: Dialplan: Asterisk-এর মগজ](06-dialplan-basics.md) | [Course home](README.md) | [পরবর্তী: PJSIP in Depth: Trunk, Registration, Identify, Wizard ➡](08-pjsip-in-depth.md)
