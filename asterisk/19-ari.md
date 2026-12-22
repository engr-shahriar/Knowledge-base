# Module 19: ARI: নিজের Telephony Application

[⬅ পূর্ববর্তী: AMI: Asterisk Manager Interface](18-ami.md) | [Course home](README.md) | [পরবর্তী: AI Voice ও Media Streaming: WebSocket, AudioSocket, External Media ➡](20-ai-voice-and-media-streaming.md)

**Level:** Advanced · **সময়:** ৪ ঘণ্টা · **Hands-on:** হ্যাঁ (Python)

---

## 19.1 ধারণা

ARI (Asterisk REST Interface) = **REST** (আদেশ) + **WebSocket** (ঘটনা)।

```
Dialplan: Stasis(ivr)  ──►  Channel এখন আপনার app-এর হাতে
                              │
   WebSocket  ◄── StasisStart, ChannelDtmfReceived, StasisEnd ...
   REST       ──► POST /channels/{id}/play, /bridges, DELETE /channels/{id}
```

Dialplan বলে "এই call-টা তোমার", তারপর প্রতিটা সিদ্ধান্ত আপনার code-এর। Asterisk তখন শুধু media engine।

---

## 19.2 Setup

`http.conf`:

```ini
[general]
enabled=yes
bindaddr=127.0.0.1
bindport=8088

[/ari]                          ; URI ধরে ACL
type=restriction
deny=0.0.0.0/0
permit=127.0.0.1
```

`ari.conf`:

```ini
[general]
enabled=yes
pretty=yes
allowed_origins=https://app.example.com     ; browser থেকে হলে; * নয়

[myapp]
type=user
read_only=no
password_format=crypt
password=$6$...                              ; CLI: ari mkpasswd MySecret
```

পরীক্ষা:

```bash
curl -s -u myapp:MySecret http://127.0.0.1:8088/ari/asterisk/info
```

| অংশ | মানে |
|---|---|
| `-s` | progress দেখিও না |
| `-u user:pass` | HTTP Basic auth |

```
CLI> http show status        ; /ari/... দেখা যাচ্ছে?
CLI> ari show users
CLI> ari show apps           ; কোন app এখন যুক্ত
CLI> ari set debug all on
```

---

## 19.3 মূল resource

| Resource | উদাহরণ |
|---|---|
| **channels** | `POST /channels` (originate), `/answer`, `/play`, `/record`, `/dtmf`, `/hold`, `/continue`, `DELETE` |
| **bridges** | `POST /bridges`, `/addChannel`, `/removeChannel`, `/play`, `/record` |
| **playbacks** | `POST /playbacks/{id}/control?operation=pause` |
| **recordings** | `GET /recordings/stored` |
| **endpoints** | `GET /endpoints/PJSIP/1001` |
| **deviceStates** | BLF নিয়ন্ত্রণ |
| **asterisk** | module, config, variable |
| **events** | WebSocket, `POST /events/user/{name}` |

পূর্ণ তালিকা: <https://docs.asterisk.org/>-এ আপনার version-এর "Asterisk REST Interface"।

`media=` ধরন: `sound:custom/welcome`, `recording:name`, `number:1234`, `digits:1234`, `tone:ring`।

---

## 19.4 Dialplan

```ini
exten => 609,1,Answer()
 same => n,Stasis(ivr,${CALLERID(num)})
 same => n,NoOp(App শেষে এখানে: ${STASISSTATUS})
 same => n,Hangup()
```

⚠️ App চালু না থাকলে `STASISSTATUS=FAILED` হয়ে সাথে সাথে পরের ধাপ। তাই পরের ধাপে সবসময় backup রাখুন, যেমন `Queue(support)`।

---

## 19.5 একটা পূর্ণ IVR app

`pip install websockets` (venv-এ)। Lab-এ Asterisk 22.12-তে চালিয়ে দেখা:

```python
#!/usr/bin/env python3
import asyncio, base64, json, urllib.parse, urllib.request
import websockets

HOST, USER, PW, APP = "127.0.0.1:8088", "myapp", "MySecret", "ivr"
AUTH = "Basic " + base64.b64encode(f"{USER}:{PW}".encode()).decode()

def ari(method, path, **params):
    url = f"http://{HOST}/ari{path}?{urllib.parse.urlencode(params)}"
    req = urllib.request.Request(url, method=method, headers={"Authorization": AUTH})
    with urllib.request.urlopen(req, timeout=5) as r:
        body = r.read()
        return json.loads(body) if body else None

async def main():
    url = f"ws://{HOST}/ari/events?app={APP}"
    async with websockets.connect(url, additional_headers={"Authorization": AUTH}) as ws:
        print("connected", flush=True)
        async for raw in ws:
            ev = json.loads(raw)
            ch = ev.get("channel", {}).get("id")
            match ev["type"]:
                case "StasisStart":
                    print("call from", ev["channel"]["caller"]["number"], flush=True)
                    ari("POST", f"/channels/{ch}/play", media="sound:custom/main-menu")
                case "ChannelDtmfReceived":
                    print("pressed", ev["digit"], flush=True)
                    if ev["digit"] == "1":          # dialplan-এ ফেরত পাঠাও
                        ari("POST", f"/channels/{ch}/continue", context="internal", extension="1001", priority=1)
                    else:
                        ari("DELETE", f"/channels/{ch}", reason="normal")
                case "StasisEnd":
                    print("left app", ch, flush=True)

asyncio.run(main())
```

ফল:

```
connected
call from 1001
pressed 2
left app 1797903581.21
```

> 💡 Production-এ: `ari()` blocking, তাই `aiohttp` নিন; `404` (caller রেখে দিয়েছে) ধরুন; WebSocket কেটে গেলে আবার যুক্ত হোন; প্রতি call-এর state আলাদা object-এ রাখুন।

---

## 19.6 Bridge: দুজনকে জোড়া লাগানো

```bash
A=http://127.0.0.1:8088/ari; U='myapp:MySecret'
# ১. bridge বানাও
curl -s -u $U -X POST "$A/bridges?type=mixing&bridgeId=room1"
# ২. call করাও, ধরলে app-এ আসবে
curl -s -u $U -X POST "$A/channels?endpoint=PJSIP/1002&app=ivr&appArgs=dialed&callerId=1001"
# ৩. দুই channel ঢোকাও (ID গুলো StasisStart event থেকে)
curl -s -u $U -X POST "$A/bridges/room1/addChannel?channel=CHAN_A,CHAN_B"
# ৪. পুরো bridge record
curl -s -u $U -X POST "$A/bridges/room1/record?name=room1&format=wav"
```

⭐ নিয়ম: channel আগে **Stasis app-এর ভেতরে** আসতে হবে, তারপর bridge-এ। নইলে `Channel not in Stasis application`।

---

## 19.7 Outbound WebSocket (নতুন)

আগে আপনার app-কে Asterisk-এর কাছে যেতে হতো। এখন **Asterisk নিজেই আপনার server-এ যুক্ত হতে পারে** (22.5 থেকে), ফলে ARI port খোলা রাখতে হয় না, autoscale করাও সহজ।

`websocket_client.conf`:

```ini
[my-app-server]
type=websocket_client
connection_type=persistent
uri=wss://app.example.com/ari
protocols=ari
username=pbx1
password=secret
tls_enabled=yes
```

`ari.conf`:

```ini
[conn1]
type=outbound_websocket
websocket_client_id=my-app-server
apps=ivr
local_ari_user=myapp
```

একই WebSocket-এর ভেতর দিয়ে REST request-ও পাঠানো যায়, আলাদা HTTP লাগে না। CLI: `ari show outbound-websockets`।

---

## 19.8 Troubleshooting

| লক্ষণ | কারণ |
|---|---|
| `401` | User/password; `ari show users` |
| `403` | `[/ari]` ACL বা `read_only=yes` |
| `409 Channel not in Stasis` | Channel app-এ নেই, বা বেরিয়ে গেছে |
| `404 Channel not found` | Caller রেখে দিয়েছে |
| App-এ call আসে না | `ari show apps`; নাম হুবহু এক? |
| `Playback failed for sound:...` | File নেই |
| Event হারায় | Handler আটকে আছে (blocking) |

⚠️ `?api_key=user:pass` URL-এ দেওয়া যায়, কিন্তু proxy log-এ password থেকে যায়; header ব্যবহার করুন। ARI কখনো সরাসরি internet-এ নয়।

---

## ✅ Checkpoint

- [ ] Stasis, StasisStart, StasisEnd
- [ ] `continue` দিয়ে dialplan-এ ফেরা
- [ ] Bridge-এর আগে Stasis
- [ ] App মরলে call-এর backup পথ

## 🧪 Practice

1. উপরের app-এ ৫ সেকেন্ড চাপ না পেলে আবার মেনু, ৩ বারে কেটে দেওয়া।
2. নিজের "conference": `StasisStart` এলেই একই bridge-এ ঢোকান, একা থাকলে MOH (`/bridges/{id}/moh`)।
3. App বন্ধ অবস্থায় call দিয়ে `STASISSTATUS` দেখুন।

---

[⬅ পূর্ববর্তী: AMI: Asterisk Manager Interface](18-ami.md) | [Course home](README.md) | [পরবর্তী: AI Voice ও Media Streaming: WebSocket, AudioSocket, External Media ➡](20-ai-voice-and-media-streaming.md)
