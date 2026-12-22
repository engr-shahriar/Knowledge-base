# Module 18: AMI: Asterisk Manager Interface

[⬅ পূর্ববর্তী: AGI ও FastAGI: Dialplan থেকে নিজের Program](17-agi-and-fastagi.md) | [Course home](README.md) | [পরবর্তী: ARI: নিজের Telephony Application ➡](19-ari.md)

**Level:** Advanced · **সময়:** ৩ ঘণ্টা · **Hands-on:** হ্যাঁ (Python)

---

## 18.1 AMI কী

TCP port **5038**-এ লেখা-ভিত্তিক কথোপকথন। দুই দিক:
- আপনি পাঠান **Action** ("১০০১ থেকে call করাও")
- Asterisk পাঠায় **Response** ও লাগাতার **Event** ("১০০২ বাজছে")

ব্যবহার: click-to-call, wallboard, auto dialer, monitoring, CRM popup।

---

## 18.2 `manager.conf`

```ini
[general]
enabled=yes
port=5038
bindaddr=127.0.0.1              ; ⭐ কখনো public IP নয়
webenabled=no

[monitor]                       ; username
secret=Long_Random_Secret
deny=0.0.0.0/0.0.0.0
permit=127.0.0.1/255.255.255.255
read=system,call,agent,cdr,security
write=originate,agent
writetimeout=5000
eventfilter(action(exclude),name(RTCPSent)) =
eventfilter(action(exclude),name(RTCPReceived)) =
eventfilter(action(exclude),name(VarSet)) =
```

| অনুমতি | read (event পাওয়া) | write (action করা) |
|---|---|---|
| `call` | Channel/bridge event | Hangup, Redirect, Setvar |
| `originate` | - | নতুন call |
| `command` ⚠️ | - | **যেকোনো CLI command** |
| `system` ⚠️ | | Restart, module |
| `config` ⚠️ | | Config file লেখা |
| `agent` | Queue event | Queue add/pause |
| `cdr`, `security`, `dtmf` | সেই ধরনের event | - |

⚠️ `command`, `system`, `config` = প্রায় root ক্ষমতা। আর `originate` দিয়েও `System()` application চালানোর চেষ্টা হতে পারে। যতটুকু লাগে ততটুকুই দিন।

`eventfilter(...)` নতুন, দ্রুত রূপ; পুরনো `eventfilter=!Event: RTCP.*` regex, ব্যস্ত server-এ ভারী।

```
CLI> manager reload
CLI> manager show settings
CLI> manager show user monitor
CLI> manager show connected
CLI> manager show commands
CLI> manager show command Originate       ; ⭐ field-এর পূর্ণ help
CLI> manager show event Hangup
```

---

## 18.3 হাতে-কলমে, `nc` দিয়ে

```bash
nc 127.0.0.1 5038
Asterisk Call Manager/11.0.0
Action: Login
Username: monitor
Secret: Long_Random_Secret
                                  ← ফাঁকা লাইন = message শেষ
Response: Success
Message: Authentication accepted
```

প্রতিটা message `Key: Value` লাইন, `\r\n` দিয়ে, শেষে একটা ফাঁকা লাইন। `ActionID: 77` দিলে উত্তরেও `ActionID: 77` ফেরে, কোন উত্তর কোন প্রশ্নের বোঝা যায়।

---

## 18.4 সবচেয়ে দরকারি Action

### Originate: click-to-call ⭐

```
Action: Originate
ActionID: c2c-123
Channel: PJSIP/1001              ← আগে agent-এর ফোন বাজবে
Context: internal                ← ধরলে এই dialplan-এ
Exten: 01711223344
Priority: 1
CallerID: "Call to customer" <01711223344>
Timeout: 20000                   ← ms
Variable: CRM_ID=5521
Async: true                      ← ⭐ না দিলে ধরা পর্যন্ত connection আটকে থাকে
```

ফল আসে `OriginateResponse` event-এ (`Response: Success/Failure`, `Reason`)।

`Reason`: `0` device নেই/ভুল নম্বর, `1` ধরেনি, `4` ধরেছে, `5` ব্যস্ত, `8` congestion।

| Action | কাজ |
|---|---|
| `Hangup` (`Channel`, `Cause`) | কাটা; `Channel: /^PJSIP\/1001-/` regex-ও চলে |
| `Redirect` | চলমান call অন্য extension-এ |
| `BlindTransfer` / `Atxfer` | Transfer |
| `CoreShowChannels` | চলমান channel তালিকা |
| `PJSIPShowEndpoints` / `PJSIPShowContacts` | Endpoint অবস্থা |
| `PJSIPShowRegistrationsOutbound` | Trunk register |
| `QueueStatus` / `QueueSummary` | Queue |
| `QueueAdd` / `QueuePause` / `QueueRemove` | Agent |
| `Getvar` / `Setvar` | Variable |
| `DBGet` / `DBPut` / `DBDel` | AstDB |
| `MixMonitor` / `MixMonitorMute` | Recording |
| `PlayDTMF` | DTMF পাঠাও |
| `Command` | CLI command |
| `Ping` | Keepalive |

---

## 18.5 একটা call-এর Event ক্রম

```
Newchannel      (A-leg, Uniqueid=...19, Linkedid=...19)
Newexten        (প্রতিটা dialplan ধাপ, অনেক!)
Newchannel      (B-leg, Linkedid=...19)
DialBegin
Newstate        (Ringing)
DialEnd         (DialStatus: ANSWER)
BridgeCreate, BridgeEnter ×২
...
BridgeLeave ×২, BridgeDestroy
Hangup          (Cause: 16, Cause-txt: Normal Clearing)
```

⭐ সব event `Linkedid` দিয়ে জোড়া লাগান; channel নাম transfer-এ বদলাতে পারে।

---

## 18.6 Python: click-to-call ও live monitor

```python
#!/usr/bin/env python3
import asyncio, itertools

class AMI:
    def __init__(self): self.ids = itertools.count(1); self.wait = {}

    async def connect(self, host, user, secret, on_event):
        self.r, self.w = await asyncio.open_connection(host, 5038)
        await self.r.readline()                       # banner
        self.on_event = on_event
        self.task = asyncio.create_task(self.loop())
        res = await self.action("Login", Username=user, Secret=secret)
        if res["Response"] != "Success":
            raise RuntimeError(res.get("Message"))

    async def action(self, name, **fields):
        aid = f"py-{next(self.ids)}"
        fields = {"Action": name, "ActionID": aid, **fields}
        for v in fields.values():                     # header injection ঠেকাও
            if "\r" in str(v) or "\n" in str(v):
                raise ValueError("newline in AMI field")
        fut = self.wait[aid] = asyncio.get_running_loop().create_future()
        self.w.write("".join(f"{k}: {v}\r\n" for k, v in fields.items()).encode() + b"\r\n")
        await self.w.drain()
        return await asyncio.wait_for(fut, 10)

    async def loop(self):
        msg = {}
        while line := await self.r.readline():
            line = line.decode(errors="replace").rstrip("\r\n")
            if line:
                k, _, v = line.partition(": ")
                msg[k] = v
                continue
            if "Response" in msg and msg.get("ActionID") in self.wait:
                self.wait.pop(msg["ActionID"]).set_result(msg)
            elif "Event" in msg:
                self.on_event(msg)
            msg = {}

def show(e):
    if e["Event"] in ("DialBegin", "DialEnd", "Hangup"):
        print(e["Event"], e.get("Channel") or e.get("DestChannel"), e.get("DialStatus", ""), e.get("Cause-txt", ""))

async def main():
    ami = AMI()
    await ami.connect("127.0.0.1", "monitor", "Long_Random_Secret", show)
    print(await ami.action("Originate", Channel="PJSIP/1001", Context="internal",
                           Exten="600", Priority=1, Timeout=20000, Async="true"))
    await asyncio.sleep(30)

asyncio.run(main())
```

তৈরি library: Python `panoramisk`, Node `asterisk-manager`, PHP `PAMI`, Go `goami`।

⚠️ Newline পরীক্ষাটা কেন? Web form থেকে নম্বর হিসেবে `600\r\nApplication: System\r\nData: rm...` এলে নতুন field ঢুকে যায়। **AMI-তে যা পাঠাবেন সব যাচাই করুন।**

---

## 18.7 Call file: AMI ছাড়াই originate

```bash
cat > /tmp/alert.call <<'EOT'
Channel: PJSIP/01711223344@itsp-a
CallerID: "Server Alert" <09612345678>
MaxRetries: 2
RetryTime: 60
WaitTime: 30
Application: Playback
Data: custom/server-down
EOT
chown asterisk:asterisk /tmp/alert.call
mv /tmp/alert.call /var/spool/asterisk/outgoing/
```

⭐ **`cp` নয়, `mv`**, আর একই filesystem থেকে। `cp` চলাকালে Asterisk অর্ধেক file পড়ে ফেলে। ভবিষ্যতের সময়ে করতে: `touch -d '2026-12-31 09:00' file` তারপর `mv`।

---

## 18.8 AMI নিরাপদে দূর থেকে

`bindaddr=127.0.0.1` রেখে SSH tunnel: `ssh -N -L 5038:127.0.0.1:5038 admin@pbx`। বা WireGuard VPN। বা AMI over TLS (`tlsenable=yes`, port 5039)। বহু client হলে Asterisk-এর সামনে **AMI proxy** রাখুন, ৫০টা সরাসরি connection নয়।

| লক্ষণ | কারণ |
|---|---|
| `Authentication failed` | Secret, বা `permit`-এ IP নেই; `security.log` |
| `Permission denied` | `write=`-এ class নেই |
| Event আসে না | `read=`, বা Login-এ `Events: off` |
| Asterisk ধীর, event দেরি | Client পড়তে ধীর; filter দিন |

---

## ✅ Checkpoint

- [ ] Action/Response/Event ও ActionID
- [ ] Originate-এর `Async: true`
- [ ] কোন অনুমতি বিপজ্জনক
- [ ] Call file-এ `mv`

## 🧪 Practice

1. `nc` দিয়ে login করে `CoreShowChannels` চালান।
2. একটা ছোট web form বানান: নম্বর দিলে আপনার ফোন বাজবে, ধরলে সেই নম্বরে call।
3. Queue-র wallboard: `QueueSummary` প্রতি ৫ সেকেন্ডে।

---

[⬅ পূর্ববর্তী: AGI ও FastAGI: Dialplan থেকে নিজের Program](17-agi-and-fastagi.md) | [Course home](README.md) | [পরবর্তী: ARI: নিজের Telephony Application ➡](19-ari.md)
