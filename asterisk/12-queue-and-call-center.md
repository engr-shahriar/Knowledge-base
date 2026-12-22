# Module 12: Queue ও Call Center

[⬅ পূর্ববর্তী: IVR, Voicemail, Transfer, Parking ও Conference](11-ivr-voicemail-features-confbridge.md) | [Course home](README.md) | [পরবর্তী: Call Recording: নামকরণ, Rotation, Retention ➡](13-call-recording-rotation-retention.md)

**Level:** Intermediate · **সময়:** ৪ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 12.1 Queue কী করে

৫ জন agent, একসাথে ২০টা call। Queue caller-দের লাইনে দাঁড় করায়, music শোনায়, agent খালি হলে দেয়।

```
Caller → Queue(support) → [১. ... ২. ... ৩. ...] → খালি agent
             │ music, "আপনি ৩ নম্বরে"
             └ timeout → voicemail / অন্য queue
```

---

## 12.2 `queues.conf`

```ini
[general]
persistentmembers=yes           ; restart-এর পরও dynamic agent মনে রাখো (AstDB-তে)
monitor-type=MixMonitor
shared_lastcall=yes

[support]
strategy=rrmemory
musicclass=office
timeout=15                      ; একজনের ফোন কত সেকেন্ড বাজবে
retry=3                         ; পরের চেষ্টার আগে অপেক্ষা
wrapuptime=10                   ; call শেষে নোট লেখার বিরতি
maxlen=30                       ; লাইনে সর্বোচ্চ (0 = অসীম)
ringinuse=no                    ; ⭐ কথা বলছে এমন agent-কে বাজিও না
joinempty=unavailable,invalid,unknown   ; agent না থাকলে ঢুকতে দিও না
leavewhenempty=unavailable,invalid,unknown
announce-frequency=60
announce-position=yes
announce-holdtime=once
servicelevel=20                 ; ২০ সেকেন্ডের মধ্যে ধরা = ভালো
autopause=yes                   ; না ধরলে agent-কে pause
member => PJSIP/1001,0,Rahim,PJSIP/1001
member => PJSIP/1002,1,Karim,PJSIP/1002
;         interface  │  নাম   state interface
;                    └ penalty: কম = আগে
```

### Strategy

| strategy | কে পাবে |
|---|---|
| `ringall` | সবাই একসাথে বাজে |
| `rrmemory` ⭐ | পালা করে, শেষ কে পেয়েছিল মনে রাখে |
| `leastrecent` | যে সবচেয়ে আগে শেষ call পেয়েছে |
| `fewestcalls` | যে সবচেয়ে কম পেয়েছে |
| `random` / `wrandom` | এলোমেলো / penalty দিয়ে ওজন |
| `linear` | তালিকার ক্রমে সবসময় |

---

## 12.3 Dialplan

```ini
[q-support]
exten => s,1,Answer(500)
 same => n,Set(CDR(userfield)=support)
 same => n,Set(MONITOR_FILENAME=${STRFTIME(${EPOCH},,%Y/%m/%d)}/q-support-${UNIQUEID})
 same => n,Queue(support,tc,,,300,,agent-connect)
 same => n,NoOp(QUEUESTATUS=${QUEUESTATUS})
 same => n,VoiceMail(2000@default,u)
 same => n,Hangup()
```

```
Queue(support, tc, , , 300, , agent-connect)
      │        │   │ │  │   │  └─ ধরলে agent-এর channel-এ চলবে এমন Gosub context
      │        │   │ │  │   └─ AGI script
      │        │   │ │  └─ সর্বোচ্চ অপেক্ষা (সেকেন্ড)
      │        │   │ └─ announceoverride
      │        │   └─ URL
      │        └─ options: t = agent transfer পারবে, c = agent রাখলে dialplan চলবে
      └─ queue-র নাম
```

⚠️ Asterisk 20 পর্যন্ত AGI ও Gosub-এর মাঝে একটা `macro` ঘর ছিল; 21 থেকে নেই। পুরনো dialplan upgrade করলে কমার সংখ্যা মিলিয়ে নিন (`core show application Queue`)।

`QUEUESTATUS`: `TIMEOUT`, `FULL`, `JOINEMPTY`, `LEAVEEMPTY`, `JOINUNAVAIL`, `LEAVEUNAVAIL`, `CONTINUE`, `WITHDRAW`।

VIP আগে: `Set(QUEUE_PRIO=10)` দিন `Queue()`-এর আগে।

---

## 12.4 Agent login / logout / pause

```ini
[agent]
exten => *50,1,AddQueueMember(support,PJSIP/${CALLERID(num)},0,,${CALLERID(name)},PJSIP/${CALLERID(num)})
 same => n,Playback(agent-loginok)
 same => n,Hangup()
exten => *51,1,RemoveQueueMember(support,PJSIP/${CALLERID(num)})
 same => n,Playback(agent-loggedoff)
 same => n,Hangup()
exten => *52,1,PauseQueueMember(support,PJSIP/${CALLERID(num)},,Lunch)
 same => n,Hangup()
exten => *53,1,UnpauseQueueMember(support,PJSIP/${CALLERID(num)})
 same => n,Hangup()
```

Static member (`member =>`) logout করা যায় না; call center-এ dynamic রাখুন।

---

## 12.5 CLI ও supervision

```
CLI> queue show support
support has 1 calls (max unlimited) in 'rrmemory' strategy (12s holdtime, 95s talktime), W:0, C:40, A:3, SL:85.0%, SL2:88.0% within 20s
   Members:
      Karim (PJSIP/1002) (ringinuse disabled) (Not in use) has taken 21 calls (last was 40 secs ago)
   Callers:
      1. PJSIP/itsp-a-00000009 (wait: 0:03, prio: 0)
```

| চিহ্ন | মানে |
|---|---|
| `W` | Weight |
| `C` | Completed |
| `A` | Abandoned (ধৈর্য হারিয়ে রেখে দিয়েছে) ⭐ |
| `SL` | কত % call servicelevel-এর মধ্যে ধরা |

```
queue add member PJSIP/1003 to support
queue pause member PJSIP/1003 queue support reason Lunch
queue reset stats support
queue reload all
```

### ChanSpy: supervisor শোনা

```ini
exten => _*88XXXX,1,Authenticate(5512)
 same => n,ChanSpy(PJSIP/${EXTEN:3},qw)
```

`q` = beep ছাড়া, `w` = whisper (শুধু agent শোনে), `B` = barge (সবাই শোনে)। ⚠️ আড়ি পাতার আগে প্রতিষ্ঠানের নীতি ও আইন মানুন; কর্মীদের জানান।

---

## 12.6 `queue_log`: report-এর সোনার খনি

`/var/log/asterisk/queue_log`:

```
1797903104|1797903104.11|support|NONE|ENTERQUEUE||1001|1
1797903110|1797903104.11|support|NONE|ABANDON|1|1|6
```

`সময়|callid|queue|agent|ঘটনা|তথ্য১|তথ্য২|তথ্য৩`

| ঘটনা | তথ্য |
|---|---|
| `ENTERQUEUE` | url, callerid, শুরুর অবস্থান |
| `CONNECT` | holdtime, bridged uniqueid, ringtime |
| `COMPLETECALLER` / `COMPLETEAGENT` | holdtime, talktime, শুরুর অবস্থান (কে রাখল) |
| `ABANDON` | অবস্থান, শুরুর অবস্থান, অপেক্ষা |
| `RINGNOANSWER` | কত ms বেজেছে |
| `PAUSE` / `UNPAUSE` | কারণ |
| `ADDMEMBER` / `REMOVEMEMBER` | Login/logout |
| `EXITWITHTIMEOUT` | সময় শেষ |

আজ কত call ছেড়ে দিয়েছে:

```bash
awk -F'|' -v d="$(date -d 'today 00:00' +%s)" '$1>=d && $5=="ABANDON"{n[$3]++; w[$3]+=$8} END{for(q in n) print q, n[q], "avg wait", w[q]/n[q]}' /var/log/asterisk/queue_log
```

### Database-এ queue_log

`extconfig.conf`: `queue_log => odbc,asterisk,queue_log`, table বানাতে `contrib/ast-db-manage`-এর `queue_log.ini.sample`। File-ও রাখতে `logger.conf`-এ `queue_log_to_file=yes`।

**Metabase/Grafana** দিয়ে সেই table থেকে dashboard। তৈরি বাণিজ্যিক report: **QueueMetrics**, **Asternic**।

---

## 12.7 Troubleshooting

| লক্ষণ | কারণ |
|---|---|
| Agent খালি, তবু call পায় না | `Paused`, `wrapuptime`, state `Invalid` (state interface ভুল), penalty |
| ব্যস্ত agent-এর ফোন বাজে | `ringinuse=yes`, বা state interface নেই |
| Caller সরাসরি বের হয়ে যায় | `joinempty`-র শর্ত; `QUEUESTATUS` log করুন |
| সবাই একই agent-কে পায় | `linear`, অথবা `rrmemory` কিন্তু একজনই login |
| Restart-এ agent উধাও | `persistentmembers=yes` নেই |

---

## ✅ Checkpoint

- [ ] ৪টা strategy-র পার্থক্য
- [ ] Dynamic agent login/pause
- [ ] `queue_log` থেকে abandon হিসাব

## 🧪 Practice

1. ৩ agent-এর queue; `ringall`, `rrmemory`, `linear` তিনটাই চালিয়ে `queue show`-এ call সংখ্যা মেলান।
2. Caller ২ মিনিট অপেক্ষার পর voicemail পাবে।
3. `queue_log` থেকে প্রতি agent-এর গড় talktime বের করার `awk` লিখুন (`COMPLETE*`-এর ৭ম field)।

---

[⬅ পূর্ববর্তী: IVR, Voicemail, Transfer, Parking ও Conference](11-ivr-voicemail-features-confbridge.md) | [Course home](README.md) | [পরবর্তী: Call Recording: নামকরণ, Rotation, Retention ➡](13-call-recording-rotation-retention.md)
