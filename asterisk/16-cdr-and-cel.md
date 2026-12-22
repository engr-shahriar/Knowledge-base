# Module 16: CDR ও CEL: Call-এর হিসাব ও ঘটনাপঞ্জি

[⬅ পূর্ববর্তী: External Database: ODBC, func_odbc, Realtime](15-external-database-odbc-realtime.md) | [Course home](README.md) | [পরবর্তী: AGI ও FastAGI: Dialplan থেকে নিজের Program ➡](17-agi-and-fastagi.md)

**Level:** Advanced · **সময়:** ৩–৪ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 16.1 পার্থক্য

| | CDR | CEL |
|---|---|---|
| পুরো নাম | Call Detail Record | Channel Event Logging |
| উপমা | দোকানের রসিদ (শেষে একটা) | CCTV (প্রতিটা ঘটনা) |
| প্রতি call-এ | ১টা বা কয়েকটা row | ১০–৫০টা row |
| উত্তর দেয় | কে, কাকে, কত সেকেন্ড, ফল | কখন বাজল, কে transfer করল, কোথায় গেল |
| ব্যবহার | Billing, সাধারণ report | জটিল call journey, transfer/queue বিশ্লেষণ |

---

## 16.2 CDR field ⭐

| Field | মানে |
|---|---|
| `src` / `dst` | কে / কোন extension |
| `clid` | পূর্ণ Caller ID |
| `dcontext` | কোন context |
| `channel` / `dstchannel` | A-leg / B-leg channel |
| `lastapp` / `lastdata` | শেষ application |
| `start` / `answer` / `end` | সময় |
| `duration` | start → end (ring সহ) |
| `billsec` ⭐ | answer → end (bill-এর জন্য) |
| `disposition` | `ANSWERED`, `NO ANSWER`, `BUSY`, `FAILED`, `CONGESTION` |
| `uniqueid` | এই channel-এর ID |
| `linkedid` ⭐ | পুরো call-এর ID, transfer হলেও এক |
| `accountcode` | বিভাগ/customer code |
| `userfield` | আপনার ইচ্ছামতো (recording-এর নাম) |
| `sequence` | একই uniqueid-র একাধিক CDR আলাদা করা |

Dialplan-এ:

```ini
same => n,Set(CHANNEL(accountcode)=SALES)
same => n,Set(CDR(userfield)=${RECFILE})
same => n,Set(CDR(campaign)=eid2026)       ; নিজের field: DB-তে campaign column থাকলেই জমা হবে
same => n,Set(CDR_PROP(disable)=1)          ; এই channel-এর CDR চাই না
```

⚠️ `h` extension বা hangup handler-এ `CDR(billsec)` চাইলে `cdr.conf`-এ `endbeforehexten=yes`।

---

## 16.3 `cdr.conf`

```ini
[general]
enable=yes
unanswered=no           ; নিচের সতর্কতা পড়ুন
congestion=yes          ; trunk ব্যর্থতাও লেখো
batch=no                ; yes হলে জমিয়ে লেখে, দ্রুত কিন্তু crash-এ হারায়
safeshutdown=yes

[csv]
usegmtime=no
loguniqueid=yes
loguserfield=yes
newcdrcolumns=yes       ; linkedid, peeraccount, sequence যোগ
```

⚠️ **"কিছু call CDR-এ নেই কেন?"** Lab-এ পরীক্ষিত: ১০০২ register না থাকা অবস্থায় call দিলে (`CHANUNAVAIL`, কেউ ধরেনি, B-leg তৈরিই হয়নি) `unanswered=no`-তে **CDR লেখাই হয় না**। ব্যর্থ call-ও গুনতে চাইলে `unanswered=yes` দিন (বাড়তি row আসবে) অথবা CEL ব্যবহার করুন।

CSV: `/var/log/asterisk/cdr-csv/Master.csv`। আজকের call সংখ্যা:

```bash
grep -c "$(date +%F)" /var/log/asterisk/cdr-csv/Master.csv
```

(CSV-তে উদ্ধৃতি ও কমার জট থাকে; হিসাবের কাজ database-এ করুন।)

CLI: `cdr show status` (কোন backend চালু), `cdr show active`।

---

## 16.4 CDR → Database (cdr_adaptive_odbc) ⭐

[Module 15](15-external-database-odbc-realtime.md)-এর ODBC লাগবে। Table: `contrib/ast-db-manage`-এ `cdr.ini` দিয়ে alembic, বা:

```sql
CREATE TABLE cdr (
  id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  start DATETIME, answer DATETIME, end DATETIME,
  clid VARCHAR(80), src VARCHAR(80), dst VARCHAR(80), dcontext VARCHAR(80),
  channel VARCHAR(80), dstchannel VARCHAR(80), lastapp VARCHAR(80), lastdata VARCHAR(255),
  duration INT, billsec INT, disposition VARCHAR(45), amaflags VARCHAR(45),
  accountcode VARCHAR(80), uniqueid VARCHAR(150), linkedid VARCHAR(150),
  peeraccount VARCHAR(80), sequence INT, userfield VARCHAR(255),
  campaign VARCHAR(40),
  KEY (start), KEY (src), KEY (dst), KEY (linkedid)
);
```

`cdr_adaptive_odbc.conf`:

```ini
[main]
connection=asterisk        ; res_odbc.conf-এর নাম
table=cdr
;usegmtime=yes
;alias start => calldate   ; column-এর নাম আলাদা হলে
```

"Adaptive" মানে: table-এ যে column আছে সেটাই ভরে। নতুন column যোগ করলে `module reload cdr_adaptive_odbc.so`।

### দরকারি report

```sql
-- আজকের call, উত্তরের হার, গড় কথা
SELECT COUNT(*) calls, SUM(disposition='ANSWERED') answered,
       ROUND(100*SUM(disposition='ANSWERED')/COUNT(*),1) asr_pct,
       ROUND(AVG(NULLIF(billsec,0))) acd_sec
FROM cdr WHERE start >= CURDATE();

-- সবচেয়ে বেশি international (fraud ধরা!)
SELECT src, COUNT(*) n, SUM(billsec)/60 minutes FROM cdr
WHERE dst LIKE '00%' AND start >= NOW() - INTERVAL 1 DAY
GROUP BY src ORDER BY minutes DESC LIMIT 10;
```

**ASR** (Answer-Seizure Ratio) ও **ACD** (Average Call Duration) হলো trunk-এর স্বাস্থ্যের দুই সূচক। হঠাৎ ASR পড়ে গেলে trunk-এ সমস্যা; ACD হঠাৎ ৫ সেকেন্ড মানে one-way audio।

---

## 16.5 CEL চালু করা

`cel.conf`:

```ini
[general]
enable=yes
apps=dial,queue,park              ; কোন application-এর APP_START/END চাই
events=CHAN_START,CHAN_END,ANSWER,HANGUP,BRIDGE_ENTER,BRIDGE_EXIT,APP_START,APP_END,BLINDTRANSFER,ATTENDEDTRANSFER,PICKUP,FORWARD,PARK_START,PARK_END,USER_DEFINED,LINKEDID_END
dateformat=%F %T.%6q              ; ⭐ CSV/ODBC-তে পড়ার যোগ্য সময়
```

`events=ALL`-ও চলে, কিন্তু `DTMF`-ও আসে: IVR-এ দেওয়া PIN log হয়ে যাবে ⚠️।

`cel_odbc.conf`:

```ini
[main]
connection=asterisk
table=cel
```

```sql
CREATE TABLE cel (
  id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  eventtype VARCHAR(30) NOT NULL, eventtime DATETIME(6) NOT NULL,
  cid_name VARCHAR(80), cid_num VARCHAR(80), cid_ani VARCHAR(80), cid_rdnis VARCHAR(80), cid_dnid VARCHAR(80),
  exten VARCHAR(80), context VARCHAR(80), channame VARCHAR(80), appname VARCHAR(80), appdata VARCHAR(512),
  amaflags INT, accountcode VARCHAR(20), peeraccount VARCHAR(20),
  uniqueid VARCHAR(150), linkedid VARCHAR(150), peer VARCHAR(80),
  userdeftype VARCHAR(255), userfield VARCHAR(255), extra VARCHAR(512),
  KEY (linkedid), KEY (eventtime)
);
```

`DATETIME(6)` কেন? একই সেকেন্ডে ১০টা ঘটনা ঘটে; microsecond ছাড়া ক্রম বোঝা যায় না।

CLI: `cel show status`।

---

## 16.6 CEL পড়া: আসল একটা call ⭐

```sql
SELECT eventtype, eventtime, channame, uniqueid, linkedid, extra
FROM cel WHERE linkedid='1797903341.19' ORDER BY id;
```

১০০১ → ১০০২, ৩ সেকেন্ড কথা (আমাদের lab-এর আসল output, সংক্ষেপিত):

```
CHAN_START    35:41.341  PJSIP/1001-0000000f  .19          ← A-leg তৈরি
APP_START     35:41.341  PJSIP/1001-0000000f  .19          ← Dial শুরু
CHAN_START    35:41.342  PJSIP/1002-00000010  .20  → .19   ← B-leg, linkedid একই
ANSWER        35:41.345  PJSIP/1002-00000010  .20          ← ১০০২ ধরল
ANSWER        35:41.345  PJSIP/1001-0000000f  .19
BRIDGE_ENTER  35:41.345  PJSIP/1002-00000010  {"bridge_id":"6307170a-...","bridge_technology":"simple_bridge"}
BRIDGE_ENTER  35:41.346  PJSIP/1001-0000000f
BRIDGE_EXIT   35:44.352  PJSIP/1001-0000000f               ← কথা শেষ
HANGUP        35:44.352  PJSIP/1001-0000000f  {"hangupcause":16,"hangupsource":"PJSIP/1001-0000000f","dialstatus":"ANSWER"}
HANGUP        35:44.358  PJSIP/1002-00000010  {"hangupcause":16,"hangupsource":"PJSIP/1001-0000000f",...}
LINKEDID_END  35:44.358                                    ← পুরো call শেষ
```

⭐ **"কে ফোন রেখেছে?"** এই চিরন্তন ঝগড়ার উত্তর: `HANGUP`-এর `extra`-তে `hangupsource`। এখানে ১০০১ রেখেছে, cause 16 = স্বাভাবিক।

### নিজের ঘটনা

```ini
same => n,CELGenUserEvent(IVR_CHOICE,sales)
```

CEL-এ `USER_DEFINED` হিসেবে আসবে। IVR-এ কে কোথায় ছেড়ে দেয়, তা মাপার সবচেয়ে সহজ উপায়।

---

## 16.7 Retention

CEL দ্রুত বড় হয় (দিনে ১০,০০০ call × ২০ row = ২ লাখ row)।

```sql
-- রাতে, ছোট ছোট ভাগে মুছুন, যেন table আটকে না যায়
DELETE FROM cel WHERE eventtime < NOW() - INTERVAL 90 DAY ORDER BY id LIMIT 10000;
```

বড় system-এ মাস ধরে **partition** করুন, পুরনো মাস `ALTER TABLE cel DROP PARTITION p202609` দিয়ে এক মুহূর্তে সরে। CDR সাধারণত ১–৫ বছর (আইন/হিসাবের নিয়ম মানুন)।

---

## 16.8 Troubleshooting

| লক্ষণ | কারণ |
|---|---|
| DB-তে row নেই, CSV-তে আছে | `cdr show status`-এ `Adaptive ODBC` আছে? `messages.log`-এ insert error? |
| Row নেই কোথাও | `unanswered=no` (উপরে), বা `CDR_PROP(disable)` |
| এক call-এ একাধিক CDR | Transfer/একাধিক ring। `linkedid` দিয়ে group করুন |
| `billsec` 0, অথচ কথা হয়েছে | `Answer()` ছাড়া early media; provider-এর 200 OK আসেনি |
| সময় ৬ ঘণ্টা ভুল | `usegmtime`, server ও DB-র timezone |

---

## ✅ Checkpoint

- [ ] `duration` বনাম `billsec`, `uniqueid` বনাম `linkedid`
- [ ] CEL থেকে কে রেখেছে বলা
- [ ] ASR ও ACD
- [ ] Retention query

## 🧪 Practice

1. একটা attended transfer করে CDR ও CEL দুটোতেই `linkedid` ধরে পুরো গল্পটা সাজান।
2. IVR-এ `CELGenUserEvent` বসিয়ে কোন অপশন কতবার চাপা হয়েছে তার SQL লিখুন।
3. ঘণ্টা অনুযায়ী call সংখ্যার report (`GROUP BY HOUR(start)`)।

---

[⬅ পূর্ববর্তী: External Database: ODBC, func_odbc, Realtime](15-external-database-odbc-realtime.md) | [Course home](README.md) | [পরবর্তী: AGI ও FastAGI: Dialplan থেকে নিজের Program ➡](17-agi-and-fastagi.md)
