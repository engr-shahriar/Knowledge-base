# Module 20: AI Voice ও Media Streaming: WebSocket, AudioSocket, External Media

[⬅ পূর্ববর্তী: ARI: নিজের Telephony Application](19-ari.md) | [Course home](README.md) | [পরবর্তী: Security ও ACL in Depth ➡](21-security-and-acl.md)

**Level:** Advanced · **সময়:** ৩–৪ ঘণ্টা · **Hands-on:** হ্যাঁ (Python)

---

## 20.1 কেন এটা শিখবেন

২০২৬-এ Asterisk-এর সবচেয়ে দ্রুত বাড়তে থাকা ব্যবহার: **AI voice agent**। Caller কথা বলে, AI বোঝে, উত্তর দেয়। এজন্য call-এর audio বাইরের program-এ **stream** করতে হয়।

```
Caller ──► Asterisk ──audio──► আপনার server ──► STT → LLM → TTS (বা speech-to-speech API)
       ◄──          ◄──audio──               ◄──
```

| শব্দ | মানে |
|---|---|
| STT | Speech-to-Text |
| TTS | Text-to-Speech |
| VAD | Voice Activity Detection: কথা শুরু/শেষ ধরা |
| Barge-in | AI কথা বলার মাঝে caller কথা বললে AI থামা |

---

## 20.2 তিন পথের তুলনা ⭐

| | **chan_websocket** | **AudioSocket** | **External Media (RTP)** |
|---|---|---|---|
| Transport | WebSocket (WS/WSS) | Raw TCP | UDP RTP |
| Version | 20.16 / 22.6 / 23 থেকে | 18+ | 16.6+ |
| Encryption | ✅ wss | ❌ | (SRTP কঠিন) |
| Timing সামলায় | Asterisk (buffer, flush) | আপনি | আপনি |
| Dialplan থেকে সরাসরি | ✅ `Dial(WebSocket/...)` | ✅ | ARI লাগে |
| পরামর্শ | ⭐ **নতুন কাজে এটা** | সরল, LAN-এ | আগে থেকে RTP code থাকলে |

---

## 20.3 chan_websocket ধাপে ধাপে

`websocket_client.conf` (Asterisk আপনার server-এ যাবে):

```ini
[ai-bot]
type=websocket_client
connection_type=per_call_config       ; প্রতি call-এ নতুন connection
uri=ws://127.0.0.1:8765/media
protocols=media
connection_timeout=1000
reconnect_attempts=2
```

Dialplan:

```ini
exten => 607,1,Answer()
 same => n,Dial(WebSocket/ai-bot/c(ulaw),30)
 same => n,NoOp(${DIALSTATUS})
```

```
Dial( WebSocket / ai-bot / c(ulaw) , 30 )
         │          │        └─ options
         │          └─ websocket_client.conf-এর নাম (বা INCOMING)
         └─ channel driver
```

| Option | কাজ |
|---|---|
| `c(codec)` | Codec: `ulaw`, `alaw`, `slin16` (16 kHz, STT-তে ভালো) |
| `n` | নিজে থেকে answer করো না, server `ANSWER` পাঠাবে |
| `v(k=v,...)` | URI-তে parameter যোগ (যেমন customer ID) |
| `f(json)` | Control message JSON-এ |
| `p` | Passthrough: buffer/timing Asterisk করবে না |
| `d(in\|out\|both)` | কোন দিকের audio (app-এর দৃষ্টিতে) |

`INCOMING` দিলে উল্টো: Asterisk অপেক্ষা করে, আপনার app `wss://pbx:8089/media/<connection_id>`-এ যোগ দেয়।

### ন্যূনতম server (lab-এ পরীক্ষিত echo)

```python
#!/usr/bin/env python3
import asyncio, websockets

async def call(ws):
    async for msg in ws:
        if isinstance(msg, str):              # TEXT = control message
            print("CONTROL:", msg, flush=True)
        else:                                 # BINARY = raw audio (ulaw, 20 ms = 160 byte)
            await ws.send(msg)                # এখানেই AI service বসবে
    print("call ended", flush=True)

async def main():
    async with websockets.serve(call, "127.0.0.1", 8765, subprotocols=["media"]):
        await asyncio.Future()

asyncio.run(main())
```

Asterisk-এর প্রথম message:

```
MEDIA_START connection_id:ai-bot channel:WebSocket/ai-bot/0x7ff6... channel_id:1797903582.24 format:ulaw optimal_frame_size:160 ptime:20 passthrough:false unbuffered:false
```

### Control command

| আপনি পাঠান (TEXT) | কাজ |
|---|---|
| `ANSWER` / `HANGUP` | ধরো / কাটো |
| `FLUSH_MEDIA` ⭐ | জমে থাকা audio ফেলে দাও, **barge-in** |
| `PAUSE_MEDIA` / `CONTINUE_MEDIA` | থামাও / চালাও |
| `START_MEDIA_BUFFERING` / `STOP_MEDIA_BUFFERING` | বড় TTS file একবারে পাঠাও, Asterisk নিজে ২০ ms করে কাটবে |
| `REPORT_QUEUE_DRAINED` | সব বাজানো শেষ হলে জানাও |
| `GET_STATUS` | অবস্থা |

Asterisk পাঠায়: `MEDIA_START`, `DTMF_END`, `MEDIA_XOFF` (থামো, buffer ভরা), `MEDIA_XON`, `QUEUE_DRAINED`, `STATUS`।

⚠️ `MEDIA_XOFF` মানলে audio হারায় না। TTS এক সেকেন্ডে ৩০ সেকেন্ডের audio বানিয়ে ফেলে, তাই এটা দরকারি।

---

## 20.4 AudioSocket

```ini
exten => 610,1,Answer()
 same => n,Set(ID=${UUID()})
 same => n,AudioSocket(${ID},10.0.0.20:9019)
 same => n,Hangup()
```

TCP-তে প্রতিটা packet: `১ byte ধরন | ২ byte দৈর্ঘ্য (big-endian) | data`

| ধরন | মানে |
|---|---|
| `0x00` | শেষ |
| `0x01` | UUID (প্রথমেই আসে) |
| `0x03` | DTMF |
| `0x10` | Audio: signed linear 16-bit, 8 kHz, mono |
| `0xff` | Error |

আপনাকেই প্রতি ২০ ms-এ ৩২০ byte পাঠাতে হবে; একসাথে সব পাঠালে গোলমাল।

---

## 20.5 External Media (ARI)

```bash
curl -s -u myapp:MySecret -X POST \
 "http://127.0.0.1:8088/ari/channels/externalMedia?app=ivr&external_host=10.0.0.20:4000&format=slin16"
```

একটা নতুন channel তৈরি হয় যা RTP পাঠায় `10.0.0.20:4000`-এ। এটাকে caller-এর সাথে একই bridge-এ ঢোকান।

---

## 20.6 ভালো voice agent-এর নকশা

1. **Latency budget:** caller থামা থেকে উত্তর শুরু < ৮০০ ms লক্ষ্য। STT, LLM, TTS তিনটাই **streaming**।
2. **Barge-in:** VAD কথা ধরলে সাথে সাথে `FLUSH_MEDIA`।
3. **মানুষের পথ খোলা রাখুন:** "operator" বললে বা ২ বার না বুঝলে `Queue(support)`।
4. **AI মরলে call মরবে না:** `Dial(WebSocket/...)` ব্যর্থ হলে `DIALSTATUS` দেখে সাধারণ IVR।
5. **বলে দিন** যে এটা স্বয়ংক্রিয়/AI ব্যবস্থা, আর recording হচ্ছে।
6. **Tool সীমা:** AI যেন যেকোনো নম্বরে call transfer করতে না পারে; অনুমোদিত তালিকা রাখুন।

```ini
exten => 620,1,Answer(500)
 same => n,Dial(WebSocket/ai-bot/c(slin16),5)
 same => n,GotoIf($["${DIALSTATUS}" = "ANSWER"]?done)
 same => n,Queue(support,t,,,300)            ; AI নেই, মানুষ আছে
 same => n(done),Hangup()
```

---

## 20.7 Troubleshooting

| লক্ষণ | কারণ |
|---|---|
| সাথে সাথে `CHANUNAVAIL` | Server বন্ধ, `uri` ভুল, `protocols` মেলে না |
| কর্কশ/গোঁ গোঁ শব্দ | Codec অমিল: alaw ভেবে ulaw পাঠাচ্ছেন, বা endian উল্টো |
| কণ্ঠ দ্রুত/ভারী | Sample rate অমিল (8k বনাম 16k/24k) |
| AI নিজের কথা শুনে উত্তর দেয় | Echo: AI কথা বলার সময় VAD-এর সীমা বাড়ান |
| ধীরে ধীরে দেরি বাড়ে | Audio বাস্তব সময়ের চেয়ে বেশি পাঠাচ্ছেন; XOFF মানুন |
| `res_websocket_client.so` নেই | Version পুরনো |

---

## ✅ Checkpoint

- [ ] তিন পথের পার্থক্য, কেন chan_websocket
- [ ] TEXT = control, BINARY = audio
- [ ] Barge-in = `FLUSH_MEDIA`
- [ ] AI ব্যর্থ হলে backup

## 🧪 Practice

1. উপরের echo server চালিয়ে `607`-এ call করুন, নিজের কণ্ঠ শুনুন।
2. Server-এ আসা audio একটা `.ulaw` file-এ লিখে `sox -t ul -r 8000 -c 1 x.ulaw x.wav` দিয়ে শুনুন।
3. Caller `#` চাপলে (`DTMF_END`) server `HANGUP` পাঠাবে।
4. (ঐচ্ছিক) যেকোনো STT/TTS API জুড়ে "নাম বলুন" → "ধন্যবাদ, ..." bot।

---

[⬅ পূর্ববর্তী: ARI: নিজের Telephony Application](19-ari.md) | [Course home](README.md) | [পরবর্তী: Security ও ACL in Depth ➡](21-security-and-acl.md)
