# Module 14: AstDB: Asterisk-এর নিজের ছোট Database

[⬅ পূর্ববর্তী: Call Recording: নামকরণ, Rotation, Retention](13-call-recording-rotation-retention.md) | [Course home](README.md) | [পরবর্তী: External Database: ODBC, func_odbc, Realtime ➡](15-external-database-odbc-realtime.md)

**Level:** Intermediate · **সময়:** ২ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 14.1 AstDB কী

Asterisk-এর ভেতরেই একটা ছোট **key-value** ভান্ডার, পেছনে SQLite3 file: `/var/lib/asterisk/astdb.sqlite3`। আলাদা কিছু install লাগে না, restart-এও থাকে।

```
/cfim/1001        : 01711223344
 │     │              └─ value
 │     └─ key
 └─ family (folder-এর মতো)
```

| AstDB ভালো | External DB ভালো ([Module 15](15-external-database-odbc-realtime.md)) |
|---|---|
| Call forward, DND, blacklist, PIN, night mode | Customer তালিকা, CDR, report |
| কয়েকশো–কয়েক হাজার key | লাখ লাখ row, JOIN, অন্য app-এর সাথে ভাগ |
| এক server | একাধিক server |

Asterisk নিজেও ব্যবহার করে: PJSIP contact (`registrar/contact`), queue-র dynamic member (`Queue/PersistentMembers`), device state।

---

## 14.2 CLI থেকে

```
CLI> database put cfim 1001 01711223344
Updated database successfully
CLI> database get cfim 1001
Value: 01711223344
CLI> database show cfim
/cfim/1001                                        : 01711223344
1 results found.
CLI> database showkey 1001          ; সব family-তে এই key
CLI> database del cfim 1001
CLI> database deltree cfim          ; ⚠️ পুরো family মুছে যায়
CLI> database query "SELECT key,value FROM astdb WHERE value LIKE '017%'"
```

`database put FAMILY KEY VALUE`: value-তে space থাকলে `"..."`।

---

## 14.3 Dialplan থেকে

| লেখা | কাজ |
|---|---|
| `${DB(cfim/1001)}` | পড়া (না থাকলে ফাঁকা) |
| `Set(DB(cfim/1001)=017...)` | লেখা |
| `${DB_EXISTS(cfim/1001)}` | আছে? 1/0 (মান `${DB_RESULT}`-এ) |
| `${DB_DELETE(cfim/1001)}` | মুছে পুরনো মান ফেরত |
| `DBdeltree(family)` | পুরো family |
| `${DB_KEYS(cfim)}` | সব key, comma দিয়ে |
| `${DB_KEYCOUNT(cfim)}` | কয়টা key |

---

## 14.4 বাস্তব feature ৪টা ⭐

### ১. Call forward ও DND

```ini
[feature-codes]
exten => _*21*X.,1,Set(DB(cfim/${CALLERID(num)})=${FILTER(0-9,${EXTEN:4})})
 same => n,Playback(activated)
 same => n,Hangup()
exten => *21,1,NoOp(Off: ${DB_DELETE(cfim/${CALLERID(num)})})
 same => n,Playback(de-activated)
 same => n,Hangup()
exten => *78,1,Set(DB(dnd/${CALLERID(num)})=1)
 same => n,Playback(activated)
 same => n,Hangup()
exten => *79,1,NoOp(${DB_DELETE(dnd/${CALLERID(num)})})
 same => n,Playback(de-activated)
 same => n,Hangup()

[ext-local]
exten => _1XXX,1,GotoIf(${DB_EXISTS(dnd/${EXTEN})}?dnd)
 same => n,Set(CF=${DB(cfim/${EXTEN})})
 same => n,GotoIf($["${CF}" != ""]?fwd)
 same => n,Dial(PJSIP/${EXTEN},25,t)
 same => n,Hangup()
 same => n(fwd),Goto(out-mobile,${CF},1)
 same => n(dnd),Playback(vm-isunavail)
 same => n,Hangup(17)
```

⚠️ `${CF}` নিয়ে `out-mobile`-এ যাওয়া মানে শুধু মোবাইলে forward সম্ভব, international নয়। ইচ্ছাকৃত: hack হওয়া একটা ফোন দিয়ে `*21*00...` করে toll fraud খুব পরিচিত।

### ২. Blacklist

```ini
[from-trunk]
exten => _X.,1,GotoIf(${DB_EXISTS(blacklist/${CALLERID(num)})}?blocked)
 same => n,Goto(ivr-main,s,1)
 same => n(blocked),NoOp(Blocked ${CALLERID(num)}: ${DB_RESULT})
 same => n,Hangup(21)
```

### ৩. Night mode এক চাপে

```ini
exten => *28,1,Set(DB(mode/night)=${IF($["${DB(mode/night)}" = "1"]?0:1)})
 same => n,Set(DEVICE_STATE(Custom:night)=${IF($["${DB(mode/night)}" = "1"]?INUSE:NOT_INUSE)})
 same => n,Hangup()
exten => *28,hint,Custom:night        ; BLF বাতি জ্বলবে
```

### ৪. নির্দিষ্ট extension-এ recording

```ini
 same => n,GosubIf($["${DB(rec/${EXTEN})}" = "1"]?sub-record,s,1(in,${EXTEN}))
```

চালু: `asterisk -rx "database put rec 1002 1"`। Dialplan ছোঁয়াই লাগল না, এটাই AstDB-র আসল সৌন্দর্য: **code না বদলে আচরণ বদল**।

---

## 14.5 Bulk কাজ, backup, restore

```bash
# CSV থেকে blacklist (প্রতি লাইনে: নম্বর,কারণ)
while IFS=, read -r num why; do
  asterisk -rx "database put blacklist ${num//[^0-9+]/} \"${why//\"/}\"" </dev/null
done < blacklist.csv

# Backup (Asterisk চলা অবস্থায় নিরাপদ)
sqlite3 /var/lib/asterisk/astdb.sqlite3 ".backup '/backup/astdb-$(date +%F).sqlite3'"

# দেখার মতো dump
sqlite3 -readonly /var/lib/asterisk/astdb.sqlite3 "SELECT key,value FROM astdb ORDER BY key" | head
```

⚠️ চলমান অবস্থায় `cp` দিয়ে copy করলে file নষ্ট হতে পারে; `.backup` ব্যবহার করুন। আর বাইরে থেকে SQLite দিয়ে **লিখবেন না**, CLI/AMI (`DBPut`) দিয়ে লিখুন।

Restore: Asterisk বন্ধ → file বদল → `chown asterisk:asterisk` → চালু।

---

## 14.6 Troubleshooting

| লক্ষণ | কারণ |
|---|---|
| `${DB(x/y)}` ফাঁকা | Key-এর বানান/case; `database show x` |
| `Couldn't execute statement: attempt to write a readonly database` | File-এর owner root হয়ে গেছে |
| AstDB বড় ও ধীর | কেউ এখানে log রাখছে; external DB-তে সরান |
| Restart-এ মান হারায় | `/var/lib/asterisk` container-এর volume নয় |

---

## ✅ Checkpoint

- [ ] family/key/value
- [ ] `DB`, `DB_EXISTS`, `DB_DELETE`
- [ ] `.backup` কেন `cp` নয়

## 🧪 Practice

1. উপরের call forward চালু করে `database show cfim`-এ দেখুন।
2. Night mode-এর BLF ফোনে বসান।
3. একটা "last caller" feature: `*69` চাপলে শেষ missed call-এ ফিরতি call (`DB(last/${EXTEN})`)।

---

[⬅ পূর্ববর্তী: Call Recording: নামকরণ, Rotation, Retention](13-call-recording-rotation-retention.md) | [Course home](README.md) | [পরবর্তী: External Database: ODBC, func_odbc, Realtime ➡](15-external-database-odbc-realtime.md)
