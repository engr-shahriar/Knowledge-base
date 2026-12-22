# Module 17: AGI ও FastAGI: Dialplan থেকে নিজের Program

[⬅ পূর্ববর্তী: CDR ও CEL: Call-এর হিসাব ও ঘটনাপঞ্জি](16-cdr-and-cel.md) | [Course home](README.md) | [পরবর্তী: AMI: Asterisk Manager Interface ➡](18-ami.md)

**Level:** Advanced · **সময়:** ২–৩ ঘণ্টা · **Hands-on:** হ্যাঁ (Python)

---

## 17.1 তিন interface, কোনটা কখন ⭐

| | AGI | AMI | ARI |
|---|---|---|---|
| ভাবনা | Dialplan একটা script চালায় | বাইরে থেকে নজরদারি ও আদেশ | Call-এর পুরো নিয়ন্ত্রণ নিজের app-এ |
| পথ | stdin/stdout, TCP 4573 | TCP 5038 (text) | HTTP + WebSocket (JSON) |
| আদর্শ | DB lookup, ছোট IVR logic | Click-to-call, wallboard, dialer | Custom conference, bot, softphone backend |
| Module | এই | [18](18-ami.md) | [19](19-ari.md) |

---

## 17.2 AGI কীভাবে কথা বলে

```
Asterisk → script:  agi_callerid: 1001
                    agi_extension: 605
                    (ফাঁকা লাইন)
script → Asterisk:  SET VARIABLE VIP yes
Asterisk → script:  200 result=1
```

`200 result=...` হলো সফল; `510` = অচেনা command; `520` = ভুল ব্যবহার।

`/var/lib/asterisk/agi-bin/hello.py`:

```python
#!/usr/bin/env python3
import sys

env = {}
while True:                                   # ১. শুরুতে তথ্য পড়ো, ফাঁকা লাইন পর্যন্ত
    line = sys.stdin.readline().strip()
    if not line:
        break
    key, value = line.split(":", 1)
    env[key] = value.strip()

def agi(command):                             # ২. আদেশ পাঠাও, উত্তর পড়ো
    print(command, flush=True)                # ⭐ flush না দিলে আটকে যাবে
    return sys.stdin.readline().strip()

agi(f'VERBOSE "caller {env["agi_callerid"]} arg {env.get("agi_arg_1")}" 1')
agi("SET VARIABLE AGIRESULT ok")
print("done", file=sys.stderr)                # debug লেখা stderr-এ, stdout-এ কখনো নয়
```

```bash
sudo chmod +x /var/lib/asterisk/agi-bin/hello.py
sudo chown asterisk:asterisk /var/lib/asterisk/agi-bin/hello.py
```

```ini
exten => 605,1,Answer()
 same => n,AGI(hello.py,arg1)
 same => n,NoOp(R=${AGIRESULT} S=${AGISTATUS})
```

Lab-এর output: `NoOp("PJSIP/1001-00000000", "R=ok S=SUCCESS")`।

| Environment | মান |
|---|---|
| `agi_callerid` / `agi_calleridname` | Caller |
| `agi_extension` / `agi_context` | কোথা থেকে |
| `agi_uniqueid` / `agi_channel` | পরিচয় |
| `agi_arg_1`... | আপনার argument |

| `AGISTATUS` | মানে |
|---|---|
| `SUCCESS` | ঠিক শেষ |
| `FAILURE` | Script চালানো যায়নি / non-zero exit |
| `NOTFOUND` | File নেই |
| `HANGUP` | চলাকালে caller রেখে দিয়েছে |

---

## 17.3 প্রতিদিনের AGI command

| Command | কাজ |
|---|---|
| `GET VARIABLE name` | Variable পড়া |
| `GET FULL VARIABLE ${CALLERID(num)}` | Function সহ |
| `SET VARIABLE name value` | লেখা |
| `STREAM FILE custom/x "12"` | বাজাও, ১/২ চাপলে থামো (result = চাপের ASCII) |
| `GET DATA custom/enter-pin 5000 4` | বাজাও, ৪ অঙ্ক নাও, ৫ সেকেন্ড timeout |
| `WAIT FOR DIGIT 5000` | একটা চাপ |
| `RECORD FILE /tmp/x wav "#" 10000` | Record |
| `EXEC Dial PJSIP/1002,20` | যেকোনো application |
| `DATABASE GET cfim 1001` | AstDB |
| `HANGUP` | কাটো |

CLI: `agi show commands`, `agi show commands topic get data`।

---

## 17.4 FastAGI: প্রতি call-এ নতুন process নয় ⭐

সাধারণ AGI প্রতি call-এ Python চালু করে (৫০–১০০ ms ও memory)। ৫০টা call একসাথে এলে server কাহিল। **FastAGI**-তে একটা program সবসময় চলে, Asterisk TCP দিয়ে যোগ দেয়।

```python
#!/usr/bin/env python3
import socketserver

class Handler(socketserver.StreamRequestHandler):
    def cmd(self, line):
        self.wfile.write((line + "\n").encode())
        return self.rfile.readline().decode().strip()

    def handle(self):
        env = {}
        while True:
            line = self.rfile.readline().decode().strip()
            if not line:
                break
            key, _, val = line.partition(":")
            env[key] = val.strip()
        caller = env.get("agi_callerid", "")
        print(env.get("agi_network_script"), caller, flush=True)
        self.cmd(f'SET VARIABLE VIP {"yes" if caller == "1001" else "no"}')

class Server(socketserver.ThreadingTCPServer):
    allow_reuse_address = True
    daemon_threads = True

Server(("127.0.0.1", 4573), Handler).serve_forever()
```

```ini
exten => 608,1,Answer()
 same => n,AGI(agi://127.0.0.1:4573/vip)
 same => n,NoOp(VIP=${VIP} ${AGISTATUS})        ; → VIP=yes SUCCESS
```

`agi://host:port/script`: শেষ অংশ `agi_network_script`-এ আসে, একই server-এ অনেক logic রাখা যায়। এটাকে systemd service বানিয়ে চালান।

⚠️ FastAGI-তে কোনো password নেই। সবসময় `127.0.0.1` বা firewall-এর ভেতরে।

### EAGI ও AsyncAGI

- `EAGI()`: Script file descriptor 3-এ caller-এর কাঁচা audio পায় (slin 8 kHz)। পুরনো speech-to-text কৌশল; এখন [Module 20](20-ai-voice-and-media-streaming.md) ভালো।
- `AGI(agi:async)`: Channel অপেক্ষা করে, AMI-র `Action: AGI` দিয়ে আদেশ আসে।

---

## 17.5 Debug

```
CLI> agi set debug on
<PJSIP/1001-...>AGI Tx >> agi_callerid: 1001
<PJSIP/1001-...>AGI Rx << SET VARIABLE AGIRESULT ok
<PJSIP/1001-...>AGI Tx >> 200 result=1
```

`Rx <<` script থেকে, `Tx >>` script-এর দিকে।

Terminal থেকে Asterisk ছাড়াই:

```bash
printf 'agi_callerid: 1001\nagi_arg_1: x\n\n200 result=1\n200 result=1\n' | sudo -u asterisk ./hello.py
```

| লক্ষণ | কারণ |
|---|---|
| `Failed to execute '...': No such file` অথচ file আছে | Shebang ভুল, বা Windows-এর `\r\n` (`sed -i 's/\r$//' hello.py`) |
| `Permission denied` | `chmod +x`, asterisk user পড়তে পারে? |
| Call আটকে থাকে | flush নেই, বা উত্তর না পড়ে পরের command |
| হঠাৎ মরে যায় | Caller রাখলে SIGHUP আসে; চালিয়ে যেতে `Set(AGISIGHUP=no)` |

---

## ✅ Checkpoint

- [ ] AGI/AMI/ARI কোনটা কখন
- [ ] flush ও stderr-এর নিয়ম
- [ ] কেন FastAGI

## 🧪 Practice

1. FastAGI দিয়ে caller-এর নম্বর database/JSON file-এ খুঁজে নাম বসান (`SET VARIABLE CALLERID(name) ...`)।
2. `GET DATA` দিয়ে PIN নিয়ে ৩ বার চেষ্টা।
3. একই logic AGI ও FastAGI-তে করে `time` ও CPU তুলনা করুন।

---

[⬅ পূর্ববর্তী: CDR ও CEL: Call-এর হিসাব ও ঘটনাপঞ্জি](16-cdr-and-cel.md) | [Course home](README.md) | [পরবর্তী: AMI: Asterisk Manager Interface ➡](18-ami.md)
