# Module 15: External Database: ODBC, func_odbc, Realtime

[⬅ পূর্ববর্তী: AstDB: Asterisk-এর নিজের ছোট Database](14-astdb.md) | [Course home](README.md) | [পরবর্তী: CDR ও CEL: Call-এর হিসাব ও ঘটনাপঞ্জি ➡](16-cdr-and-cel.md)

**Level:** Intermediate → Advanced · **সময়:** ৪–৫ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 15.1 তিন স্তরের ছবি

```
Asterisk module              res_odbc            unixODBC           Database
func_odbc (dialplan query) ─┐
cdr_adaptive_odbc ──────────┼─► res_odbc.conf ─► /etc/odbc.ini ─► MariaDB / PostgreSQL
cel_odbc ───────────────────┤   (connection pool)   (DSN)
realtime (res_config_odbc) ─┘
```

| কাজ | কোনটা |
|---|---|
| Dialplan থেকে query (CRM lookup) | **func_odbc** |
| CDR/CEL জমা | **cdr_adaptive_odbc**, **cel_odbc** ([Module 16](16-cdr-and-cel.md)) |
| Endpoint, queue, voicemail DB-তে | **Realtime** |

`cdr_mysql`, `app_mysql` পুরনো ও বাদ। এখন সবকিছু ODBC দিয়ে।

---

## 15.2 ধাপে ধাপে সংযোগ

### ১. Package ও database

```bash
sudo apt install -y mariadb-server unixodbc unixodbc-dev odbc-mariadb     # 🟠
sudo dnf install -y mariadb-server unixODBC unixODBC-devel mariadb-connector-odbc   # 🔴
```

Source থেকে build করলে `unixodbc-dev` আগে বসিয়ে আবার `./configure && make && make install`, নইলে `res_odbc.so` তৈরি হয় না।

```sql
CREATE DATABASE asterisk CHARACTER SET utf8mb4;
CREATE USER 'asterisk'@'localhost' IDENTIFIED BY 'Db_Str0ng_Pass';
GRANT SELECT, INSERT, UPDATE, DELETE ON asterisk.* TO 'asterisk'@'localhost';
```

### ২. Driver-এর নাম

```bash
odbcinst -q -d        # [MariaDB Unicode] / [PostgreSQL Unicode]
```

### ৩. `/etc/odbc.ini`

```ini
[asterisk-connector]
Description = MariaDB for Asterisk
Driver      = MariaDB Unicode          ; উপরের নামটা হুবহু
Server      = localhost
Database    = asterisk
Socket      = /run/mysqld/mysqld.sock
```

### ৪. Asterisk ছাড়াই পরীক্ষা ⭐

```bash
echo "select 1" | isql -v asterisk-connector asterisk 'Db_Str0ng_Pass'
```

`Connected!` না এলে Asterisk-এ যাবেন না; সমস্যা এখানেই।

### ৫. `res_odbc.conf`

```ini
[asterisk]                       ; Asterisk-এর ভেতরে এই নাম
enabled=yes
dsn=asterisk-connector           ; odbc.ini-র নাম
username=asterisk
password=Db_Str0ng_Pass
pre-connect=yes
max_connections=20               ; ⭐ default 1! ব্যস্ত server-এ জট লাগে
sanitysql=select 1
```

```
CLI> module reload res_odbc.so
CLI> odbc show
  Name:   asterisk
  DSN:    asterisk-connector
    Number of active connections: 4 (out of 10)
```

---

## 15.3 func_odbc: dialplan-এ SQL ⭐

`func_odbc.conf`:

```ini
[CUSTOMER]
dsn=asterisk
readsql=SELECT name, vip FROM customers WHERE phone='${SQL_ESC(${ARG1})}' LIMIT 1

[CALLNOTE]
dsn=asterisk
writesql=INSERT INTO call_notes(linkedid, note) VALUES('${SQL_ESC(${ARG1})}','${SQL_ESC(${VAL1})}')
```

```
[CUSTOMER]  → function-এর নাম হয় ODBC_CUSTOMER
${ARG1}     → ODBC_CUSTOMER(ARG1, ARG2...)
${VAL1}     → Set(ODBC_X(...)=VAL1,VAL2...)
SQL_ESC()   → ' চিহ্ন নিরাপদ করে ⚠️ বাদ দিলে SQL injection
```

Dialplan:

```ini
[from-trunk]
exten => _X.,1,Set(NUM=${FILTER(0-9,${CALLERID(num)})})
 same => n,Set(ARRAY(CNAME,VIP)=${ODBC_CUSTOMER(${NUM})})
 same => n,GotoIf($["${ODBCROWS}" = "0"]?unknown)
 same => n,Set(CALLERID(name)=${CNAME})
 same => n,ExecIf($["${VIP}" = "1"]?Set(QUEUE_PRIO=10))
 same => n(unknown),Queue(support,t,,,300)
```

| Variable | মানে |
|---|---|
| `${ODBCROWS}` | কত row (0 = পাওয়া যায়নি, -1 = error) |
| `${ODBCSTATUS}` | `SUCCESS`, `FAILURE`, `NODATA` |

পরীক্ষা, call ছাড়াই:

```
CLI> odbc read ODBC_CUSTOMER 01711223344
CLI> odbc read ODBC_CUSTOMER 01711223344 exec
```

প্রথমটা শুধু তৈরি হওয়া SQL দেখায়, `exec` দিলে চালায়।

### একাধিক row

```ini
[AGENTS]
dsn=asterisk
mode=multirow
readsql=SELECT ext FROM agents WHERE team='${SQL_ESC(${ARG1})}'
```

```ini
 same => n,Set(ID=${ODBC_AGENTS(sales)})
 same => n,Set(LIST=)
 same => n(loop),Set(E=${ODBC_FETCH(${ID})})
 same => n,GotoIf($["${ODBC_FETCH_STATUS}" != "SUCCESS"]?done)
 same => n,Set(LIST=${LIST}&PJSIP/${E})
 same => n,Goto(loop)
 same => n(done),ODBCFinish(${ID})
 same => n,Dial(${LIST:1},25)
```

⚠️ DB ধীর হলে **caller নীরবতা শোনে**। Phone column-এ index দিন, আর DB মরলেও call চলুক (`ODBCROWS` পরীক্ষা করে default পথ)।

---

## 15.4 Realtime: config নিজেই database-এ

### Table বানানো (Alembic)

```bash
cd /usr/src/asterisk-22.*/contrib/ast-db-manage
python3 -m venv /opt/alembic && /opt/alembic/bin/pip install alembic pymysql
cp config.ini.sample config.ini
# config.ini-তে একটাই sqlalchemy.url রাখুন:
# sqlalchemy.url = mysql+pymysql://asterisk:Db_Str0ng_Pass@localhost/asterisk?unix_socket=/run/mysqld/mysqld.sock
/opt/alembic/bin/alembic -c config.ini upgrade head
```

(Table বানানোর সময় DB user-এর CREATE/ALTER অনুমতি লাগে।) অথবা `contrib/realtime/mysql/mysql_config.sql` সরাসরি import করুন। Asterisk upgrade-এর পর একই `upgrade head` আবার চালালে schema নতুন হয়।

### সংযোগ

`extconfig.conf`:

```ini
[settings]
ps_endpoints => odbc,asterisk
ps_auths     => odbc,asterisk
ps_aors      => odbc,asterisk
queues        => odbc,asterisk
queue_members => odbc,asterisk
voicemail     => odbc,asterisk
```

`sorcery.conf` (PJSIP-কে বলা, কোথা থেকে পড়বে):

```ini
[res_pjsip]
endpoint=config,pjsip.conf,criteria=type=endpoint    ; আগে file
endpoint=realtime,ps_endpoints                        ; তারপর DB
auth=config,pjsip.conf,criteria=type=auth
auth=realtime,ps_auths
aor=config,pjsip.conf,criteria=type=aor
aor=realtime,ps_aors
```

⭐ `sorcery.conf`-এ `endpoint=realtime` **একা** লিখলে `pjsip.conf`-এর endpoint আর পড়া হয় না। উপরের মতো দুটোই দিন: trunk file-এ, ফোন DB-তে।

### একটা extension যোগ (reload ছাড়াই!)

```sql
INSERT INTO ps_aors  (id, max_contacts, remove_existing, qualify_frequency) VALUES ('3001', 2, 'yes', 60);
INSERT INTO ps_auths (id, auth_type, username, password) VALUES ('3001','userpass','3001','Rt_Pass_3001');
INSERT INTO ps_endpoints (id, aors, auth, context, disallow, allow, direct_media, rtp_symmetric, force_rport, rewrite_contact)
VALUES ('3001','3001','3001','internal','all','alaw,ulaw','no','yes','yes','yes');
```

⚠️ **Lab-এ ধরা পড়া ফাঁদ:** `pjsip.conf`-এ নতুন নাম `auth_type=digest` হলেও Asterisk 22.12-এর database schema-র `auth_type` column একটা ENUM (`md5`, `userpass`, `google_oauth`), তাতে `digest` নেই। DB-তে `digest` লিখলে `Data truncated for column 'auth_type'`। তাই realtime-এ `userpass` লিখুন; Asterisk নিজে digest ধরে নেয়।

```
CLI> pjsip show endpoint 3001
```

### Cache

প্রতি call-এ DB query না চাইলে `sorcery.conf`-এ:

```ini
endpoint/cache=memory_cache,expire_on_reload=yes,object_lifetime_stale=60,object_lifetime_maximum=600
endpoint=realtime,ps_endpoints
```

DB বদলের পর সাথে সাথে চাইলে: `sorcery memory cache expire res_pjsip/endpoint 3001`।

---

## 15.5 Static বনাম Realtime: কোনটা

| | File | Realtime |
|---|---|---|
| সরলতা | ✅ | |
| ৫০০+ extension, web panel | | ✅ |
| Git-এ ইতিহাস | ✅ | (migration লিখতে হয়) |
| DB মরলে | চলে | Register/call থামে ⚠️ |
| একাধিক Asterisk | rsync/Ansible | ✅ একই DB |

পরামর্শ: transport, trunk, dialplan file-এ; ফোন/queue বড় হলে realtime। Dialplan realtime-এ রাখবেন না (Asterisk-এর নিজের নমুনা config-ও নিষেধ করে), `func_odbc` দিয়ে data আনুন।

---

## 15.6 Troubleshooting

| লক্ষণ | কারণ ও সমাধান |
|---|---|
| `isql`: `Data source name not found` | `odbc.ini`-র Driver নাম `odbcinst -q -d`-র সাথে মেলে না |
| `odbc show`-তে `0` active | Password; `messages.log`; SELinux: `setsebool -P daemons_enable_cluster_mode`-এর মতো অনুমান নয়, `ausearch -m avc -ts recent` দেখুন |
| `res_odbc: ... Connection is down` | DB restart / `wait_timeout`; `sanitysql` দিন |
| Query ঠিক, function নেই | `func_odbc.conf` section নাম বড় হাতের; `module reload func_odbc.so` |
| Realtime endpoint দেখা যায় না | `sorcery.conf`, `extconfig.conf` বদলালে **restart** লাগে |
| বাংলা নাম `????` | DB ও table `utf8mb4`, driver "Unicode" সংস্করণ |

---

## ✅ Checkpoint

- [ ] odbc.ini → res_odbc.conf → func_odbc.conf
- [ ] `isql` দিয়ে আলাদা পরীক্ষা
- [ ] `SQL_ESC` কেন
- [ ] File + realtime একসাথে

## 🧪 Practice

1. `customers` table বানিয়ে caller-এর নাম ফোনে দেখান।
2. একটা extension শুধু SQL দিয়ে যোগ করে register করুন।
3. DB বন্ধ করে call দিন। কী হয়? Dialplan এমন করুন যেন তবু call চলে।

---

[⬅ পূর্ববর্তী: AstDB: Asterisk-এর নিজের ছোট Database](14-astdb.md) | [Course home](README.md) | [পরবর্তী: CDR ও CEL: Call-এর হিসাব ও ঘটনাপঞ্জি ➡](16-cdr-and-cel.md)
