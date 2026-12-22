# Module 13: Call Recording: নামকরণ, Rotation, Retention

[⬅ পূর্ববর্তী: Queue ও Call Center](12-queue-and-call-center.md) | [Course home](README.md) | [পরবর্তী: AstDB: Asterisk-এর নিজের ছোট Database ➡](14-astdb.md)

**Level:** Intermediate · **সময়:** ৩–৪ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 13.1 আইন আগে

Recording-এর আগে জানিয়ে দিন ("সেবার মান রক্ষায় এই call record হতে পারে")। অনেক দেশে সম্মতি বাধ্যতামূলক। Card নম্বর/CVV record করা **PCI-DSS লঙ্ঘন**। নীতি লিখিত রাখুন: কী, কেন, কতদিন, কে শুনতে পারে।

---

## 13.2 MixMonitor ⭐

```ini
[sub-record]                                    ; Gosub(sub-record,s,1(in|out|int))
exten => s,1,Set(D=${STRFTIME(${EPOCH},,%Y/%m/%d)})
 same => n,Set(T=${STRFTIME(${EPOCH},,%Y%m%d-%H%M%S)})
 same => n,Set(SRC=${FILTER(0-9,${CALLERID(num)})})
 same => n,Set(DST=${FILTER(0-9,${ARG2})})
 same => n,Set(__RECFILE=${D}/${ARG1}-${T}-${SRC}-${DST}-${UNIQUEID}.wav)
 same => n,MixMonitor(${RECFILE},b)
 same => n,Set(CDR(userfield)=${RECFILE})        ; ⭐ CDR থেকে file খুঁজে পেতে
 same => n,Return()

[internal]
exten => _01[3-9]XXXXXXXX,1,Gosub(sub-record,s,1(out,${EXTEN}))
 same => n,Dial(PJSIP/${EXTEN}@itsp-a,45)
```

```
MixMonitor( file.wav , options , command )
              │           │         └─ শেষ হলে এই shell command
              │           └─ b, a, r(), t(), ...
              └─ আপেক্ষিক হলে /var/spool/asterisk/monitor/-এর ভেতরে
```

| Option | কাজ |
|---|---|
| `b` ⭐ | শুধু bridge অবস্থায় (ring/music বাদ) |
| `a` | আগের file-এ যোগ |
| `r(rx.wav)` | শুধু caller-এর কণ্ঠ আলাদা file-এ |
| `t(tx.wav)` | শুধু callee-র কণ্ঠ আলাদা file-এ (AI transcript-এ দারুণ) |
| `n` | r ও t file সমান রাখতে নীরবতা জোড়া **বন্ধ** করো (default-এ জোড়ে) |
| `v(x)` / `V(x)` | শোনা/বলা volume (−4..4) |
| `m(1001@default)` | Voicemail-এ copy |
| `D` | Stereo raw: caller বাঁয়ে, callee ডানে |
| `i(VAR)` | MixMonitor ID রাখো, পরে `StopMixMonitor(${VAR})` |
| `p` / `P` | শুরু/শেষে beep |

মজার সত্য (lab-এ পরীক্ষিত):
- `2026/12/22/`-এর মতো folder না থাকলে MixMonitor **নিজেই বানায়**।
- **৪৪ byte-এর wav = শুধু header।** মানে RTP আসেইনি, বা `b` দেওয়া অথচ bridge হয়নি (IVR/Echo)। ছোট file-এর সংখ্যা তাই one-way audio-র আগাম সংকেত।

⚠️ File নাম বা command-এ `${CALLERID(name)}` সরাসরি দেবেন না। Caller নিজের নামে `` `rm -rf` `` লিখে পাঠাতে পারে। উপরের মতো `FILTER()` ব্যবহার করুন।

### Pause: card নম্বর বলার সময়

পুরনো guide-এর `PauseMonitor()` Asterisk 21-এ বাদ। MixMonitor-এ mute করতে AMI:

```
Action: MixMonitorMute
Channel: PJSIP/1002-0000002a
Direction: both
State: 1
```

`State: 0` দিলে আবার চালু। Agent-এর screen-এ একটা "Card নিচ্ছি" button থেকে এটা পাঠান।

### Queue recording

`queues.conf`-এ `monitor-format=wav`, আর `MONITOR_FILENAME` variable ([Module 12](12-queue-and-call-center.md))।

---

## 13.3 জায়গার হিসাব ⭐

| Format | প্রতি মিনিট | ১০০ agent × ৪ ঘণ্টা/দিন | ৯০ দিনে |
|---|---|---|---|
| wav (8k 16bit mono) | ~0.96 MB | ~23 GB | ~2.1 TB |
| alaw/ulaw | ~0.48 MB | ~11.5 GB | ~1 TB |
| wav49 (GSM) | ~0.1 MB | ~2.4 GB | ~216 GB |
| mp3 16 kbps | ~0.12 MB | ~2.9 GB | ~260 GB |
| opus 16 kbps | ~0.12 MB | ~2.9 GB | ~260 GB (mp3-র চেয়ে ভালো মান) |

কৌশল: **wav-এ record করুন (CPU কম), রাতে opus/mp3-তে বদলান।** Call চলাকালে encode করবেন না।

---

## 13.4 Rotation: compress + verify + সরানো

`/usr/local/bin/rec-compress.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail                      # ভুল হলেই থামো
REC=/var/spool/asterisk/monitor
exec 9>/run/lock/rec-compress.lock
flock -n 9 || exit 0                   # আগেরটা চললে আরেকটা নয়

find "$REC" -type f -name '*.wav' -mmin +60 -size +44c -print0 |
while IFS= read -r -d '' f; do
  o="${f%.wav}.opus"
  if ffmpeg -nostdin -v error -y -i "$f" -c:a libopus -b:a 16k -application voip "$o.tmp.opus" \
     && ffprobe -v error "$o.tmp.opus"; then
      mv "$o.tmp.opus" "$o"
      touch -r "$f" "$o"               # আসল সময় রাখো, retention এটা দেখে
      rm -f "$f"                       # নতুনটা যাচাইয়ের পরেই পুরনো মুছো
  else
      rm -f "$o.tmp.opus"
      logger -t rec-compress -p user.err "FAILED $f"
  fi
done
```

| অংশ | কেন |
|---|---|
| `-mmin +60` | ৬০ মিনিটের বেশি পুরনো; **চলমান call-এর file ছোঁবে না** |
| `-size +44c` | খালি file বাদ |
| `-print0` / `read -d ''` | নামে space থাকলেও ঠিক |
| `flock -n` | একসাথে দুটো চলবে না |
| `-nostdin` | ⭐ না দিলে ffmpeg loop-এর input গিলে ফেলে, একটা file-এর পর থেমে যায় |
| `touch -r` | পুরনো mtime কপি |

💡 CDR-এ `.wav` লেখা, এখন file `.opus`। Player-এ extension বাদ দিয়ে খুঁজুন, বা `UPDATE cdr SET userfield=REPLACE(userfield,'.wav','.opus') ...`।

---

## 13.5 Retention: কতদিন, কোথায়

```
০–৭ দিন      → Local SSD (wav/opus)     দ্রুত শোনা
৮–৯০ দিন     → Local HDD / NAS          opus
৯১–৩৬৫ দিন   → Object storage (S3/MinIO) সস্তা, encrypted
> ৩৬৫ দিন    → মুছো (আইন/চুক্তি অনুযায়ী)
```

`/usr/local/bin/rec-retention.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
REC=/var/spool/asterisk/monitor
LEGAL_HOLD=/etc/asterisk/legal-hold.txt      # প্রতি লাইনে একটা uniqueid: মামলা/অভিযোগ, মোছা নিষেধ
[ -d "$REC" ] || exit 1

# ১. ৯০ দিনের পুরনো → archive (copy ও যাচাই সফল হলেই local মোছে)
rclone move "$REC" archive:pbx-recordings --min-age 90d --include '*.opus' --checksum --log-level INFO

# ২. ৪০০ দিনের পুরনো local → মুছো, legal hold বাদে
find "$REC" -type f \( -name '*.opus' -o -name '*.wav' \) -mtime +400 -print0 |
while IFS= read -r -d '' f; do
  if [ -s "$LEGAL_HOLD" ] && grep -qFf "$LEGAL_HOLD" <<<"$f"; then continue; fi
  rm -f -- "$f"; logger -t rec-retention "deleted $f"
done

# ৩. খালি folder (আজকেরটা বাদে)
find "$REC" -mindepth 1 -type d -empty -mtime +2 -delete
```

⚠️ প্রথমবার `rm` ও `-delete`-এর বদলে `echo`/`-print` দিয়ে চালান, `rclone`-এ `--dry-run`।

Object storage-এর নিজের lifecycle rule দিয়ে সেখানেও মেয়াদ দিন।

### systemd timer

```ini
# /etc/systemd/system/rec-maint.service
[Service]
Type=oneshot
User=asterisk
Nice=19
IOSchedulingClass=idle
ExecStart=/usr/local/bin/rec-compress.sh
ExecStart=/usr/local/bin/rec-retention.sh

# /etc/systemd/system/rec-maint.timer
[Timer]
OnCalendar=*-*-* 02:30:00
Persistent=true
[Install]
WantedBy=timers.target
```

`User=asterisk`-এর জন্য lock file-এর path লেখার যোগ্য হতে হবে; দরকারে `/run/asterisk/rec.lock`। চালু: `sudo systemctl enable --now rec-maint.timer`; দেখুন: `systemctl list-timers rec-maint*`।

---

## 13.6 Disk ভরলে কী হয়, আর আগেই জানা

Disk ১০০% হলে শুধু recording নয়: CDR, log, AstDB, voicemail **সব** থামে।

1. Recording **আলাদা partition**-এ রাখুন, যেন `/` না ভরে।
2. Alert:

```bash
#!/usr/bin/env bash
P=$(df --output=pcent /var/spool/asterisk | tail -1 | tr -dc 0-9)
[ "$P" -ge 85 ] && logger -p user.crit -t disk "recordings ${P}% full"
```

3. জরুরি অবস্থায়: `du -xh --max-depth=3 /var/spool/asterisk | sort -h | tail`, তারপর সবচেয়ে পুরনোটা সরান।

---

## 13.7 Security

- Folder: `chmod 750`, owner `asterisk`; web player-এর user শুধু read group-এ
- Archive-এ encryption (`rclone crypt` বা S3 SSE)
- কে কখন শুনেছে তার log রাখুন
- Web directory-তে সরাসরি `monitor/` খুলে দেবেন না; login ছাড়া URL অনুমান করে সব শোনা যায়

---

## 13.8 Troubleshooting

| লক্ষণ | কারণ |
|---|---|
| File নেই | `MixMonitor` Dial-এর পরে লেখা; permission; `mixmonitor list <channel>` |
| ৪৪ byte | উপরে দেখুন: RTP নেই বা bridge হয়নি |
| এক পাশের কণ্ঠ | One-way audio, recording-এর দোষ নয় |
| Transfer-এর পর recording বন্ধ | যার channel-এ MixMonitor সে চলে গেছে। Trunk channel-এ বসান |
| শব্দ কাটা কাটা | Disk ধীর: `iostat -x 1`; network mount-এ সরাসরি record নয় |

---

## ✅ Checkpoint

- [ ] তারিখ-ভিত্তিক folder ও খোঁজার মতো নাম
- [ ] CDR-এ file-এর নাম
- [ ] Compress → verify → delete ক্রম
- [ ] Retention স্তর ও legal hold

## 🧪 Practice

1. Outgoing call-এর recording চালু করে CDR-এর userfield থেকে file খুঁজে শুনুন।
2. `r()` ও `t()` দিয়ে দুই পাশ আলাদা file-এ।
3. `touch -d '100 days ago'` দিয়ে নকল পুরনো file বানিয়ে retention script-এর dry-run করুন।

---

[⬅ পূর্ববর্তী: Queue ও Call Center](12-queue-and-call-center.md) | [Course home](README.md) | [পরবর্তী: AstDB: Asterisk-এর নিজের ছোট Database ➡](14-astdb.md)
