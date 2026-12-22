# Module 25: WebRTC: Browser থেকে Call (SIP over WebSocket)

[⬅ পূর্ববর্তী: SRTP: কণ্ঠ Encryption](24-srtp.md) | [Course home](README.md) | [পরবর্তী: Logging গভীরভাবে: logger.conf, Rotation, Retention ➡](26-logging-in-depth.md)

**Level:** Expert · **সময়:** ৫ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 25.1 পুরো ছবি

```
 Browser (JsSIP / SIP.js)                         Asterisk
   │                                                 │
   │ ১. HTTPS page (mic-এর অনুমতির জন্য HTTPS লাগে)     │
   │ ২. WSS 8089  /ws  ── SIP message ──────────────►│  http.conf (TLS)
   │ ৩. ICE: কোন পথে media যাবে খোঁজা (STUN/TURN)       │
   │ ৪. DTLS handshake (RTP port-এ) → SRTP key        │  dtls_auto_generate_cert
   │ ৫. SRTP audio (Opus)  ◄════════════════════════►│  UDP 10000–20000
```

| শব্দ | উপমা |
|---|---|
| **WebSocket (WS/WSS)** | Browser ও server-এর খোলা টেলিফোন লাইন, SIP তার ভেতর দিয়ে |
| **ICE** | সব সম্ভাব্য রাস্তা পরীক্ষা করে সেরাটা নেওয়া |
| **STUN** | "বাইরে থেকে আমার ঠিকানা কী দেখায়?" |
| **TURN** | সরাসরি রাস্তা না থাকলে মাঝের ডাকঘর |
| **DTLS-SRTP** | Media-র বাধ্যতামূলক encryption |

---

## 25.2 Asterisk config

### `http.conf`: WSS-এর দরজা

```ini
[general]
enabled=yes
bindaddr=127.0.0.1               ; সাধারণ HTTP শুধু ভেতরে
bindport=8088
tlsenable=yes
tlsbindaddr=0.0.0.0:8089         ; ⭐ browser এখানে আসবে
tlscertfile=/etc/asterisk/keys/pbx.crt      ; fullchain
tlsprivatekey=/etc/asterisk/keys/pbx.key

[/ari]
type=restriction
deny=0.0.0.0/0
permit=127.0.0.1
[/metrics]
type=restriction
deny=0.0.0.0/0
permit=127.0.0.1
```

⚠️ 8089 খুললে `/ari`, `/metrics`-ও সেখানে দেখা যায়। উপরের `restriction` তাই জরুরি।

⭐ **WSS-এর certificate `http.conf` থেকে আসে, `pjsip.conf`-এর transport থেকে নয়।** transport-wss-এ `cert_file`, `method` দিলে কোনো কাজ হয় না।

### `pjsip.conf`

```ini
[transport-wss]
type=transport
protocol=wss
bind=0.0.0.0                     ; port এখানে অর্থহীন; আসলটা http.conf-এর
external_media_address=203.0.113.5       ; NAT-এর পেছনে হলে
local_net=192.168.10.0/24

[web101]
type=endpoint
context=internal
disallow=all
allow=opus,ulaw,alaw
webrtc=yes                       ; ⭐ জাদুর লাইন
dtls_auto_generate_cert=yes      ; ⭐ DTLS certificate নিজে বানাবে
direct_media=no
auth=web101
aors=web101
[web101]
type=auth
auth_type=digest
username=web101
password=Web_Str0ng_Pass
[web101]
type=aor
max_contacts=5                   ; একাধিক tab/refresh
remove_existing=yes
qualify_frequency=30
```

`webrtc=yes` নিজে বসায়: `use_avpf=yes`, `media_encryption=dtls`, `dtls_verify=fingerprint`, `dtls_setup=actpass`, `ice_support=yes`, `rtcp_mux=yes`, `use_received_transport=yes`।

### `rtp.conf`

```ini
[general]
rtpstart=10000
rtpend=20000
icesupport=yes
stunaddr=stun.l.google.com:19302       ; Asterisk নিজে NAT-এর পেছনে হলে

[ice_host_candidates]
192.168.10.10 => 203.0.113.5           ; ১:১ NAT-এ (AWS/GCP) STUN-এর বদলে এটাই ভালো
```

### যাচাই

```
CLI> http show status
HTTPS Server Enabled and Bound to 0.0.0.0:8089
Enabled URI's:
/ws => Asterisk HTTP WebSocket           ← ⭐ এটা থাকতেই হবে
CLI> module show like websocket          ; res_http_websocket, res_pjsip_transport_websocket
CLI> module show like srtp
```

---

## 25.3 Browser-এর code (JsSIP)

`index.html`, HTTPS-এ host করা (localhost-এ HTTP-ও চলে):

```html
<!doctype html>
<meta charset="utf-8">
<input id="num" value="600"> <button id="call">Call</button> <button id="end">Hangup</button>
<pre id="log"></pre>
<audio id="remote" autoplay></audio>
<script type="module">
import JsSIP from './jssip.bundle.js';
const $ = id => document.getElementById(id);
const log = m => { $('log').textContent += m + '\n'; };

const socket = new JsSIP.WebSocketInterface('wss://pbx.example.com:8089/ws');
const ua = new JsSIP.UA({
  sockets: [socket],
  uri: 'sip:web101@pbx.example.com',
  password: 'Web_Str0ng_Pass',          // ⚠️ production-এ login-এর পর server থেকে আনুন
});
for (const e of ['connected', 'disconnected', 'registered', 'registrationFailed'])
  ua.on(e, d => log(e + (d?.cause ? ': ' + d.cause : '')));

let session;
ua.on('newRTCSession', ({ session: s, originator }) => {
  session = s;
  if (originator === 'remote') { log('incoming'); s.answer({ mediaConstraints: { audio: true, video: false } }); }
  const attach = pc => pc.addEventListener('track', ev => { $('remote').srcObject = ev.streams[0]; });
  s.connection ? attach(s.connection) : s.on('peerconnection', e => attach(e.peerconnection));
  for (const e of ['progress', 'confirmed', 'ended', 'failed'])
    s.on(e, d => log(e + (d?.cause ? ': ' + d.cause : '')));
});
ua.start();

$('call').onclick = () => ua.call('sip:' + $('num').value + '@pbx.example.com', {
  mediaConstraints: { audio: true, video: false },
  pcConfig: { iceServers: [{ urls: 'stun:stun.l.google.com:19302' }] },
});
$('end').onclick = () => session?.terminate();
</script>
```

JsSIP-এর নতুন version npm package আকারে আসে; browser-এর জন্য bundle করুন:

```bash
npm init -y && npm i jssip esbuild
echo "import * as JsSIP from 'jssip'; export default JsSIP;" > entry.js
npx esbuild entry.js --bundle --format=esm --outfile=jssip.bundle.js
```

Lab-এ আসল Chromium + JsSIP 3.15.1 + Asterisk 22.12 দিয়ে পরীক্ষিত ফল:

```
connected → registered → confirmed
transport  connected  SRTP_AES128_CM_HMAC_SHA1_80
CLI> pjsip show channelstats
  web101-0000000e    00:00:06 opus   272   0  0  0.000   272   0  0  0.000  0.000
```

| Library | কখন |
|---|---|
| **JsSIP** | সরল, নিয়মিত update |
| **SIP.js** | TypeScript, বেশি নিয়ন্ত্রণ |
| **Browser Phone** (InnovateAsterisk) | তৈরি softphone UI |

Opus ↔ alaw অনুবাদ করতে `codec_opus` লাগে; না থাকলে `allow=ulaw,alaw` দিন, browser দুটোই জানে।

---

## 25.4 SDP: WebRTC-তে কী আলাদা

```
m=audio 50510 UDP/TLS/RTP/SAVPF 111 63 9 0 8 13 110 126     ← profile
a=group:BUNDLE 0                                           ← এক port-এ সব
a=ice-ufrag:acp9 / a=ice-pwd:...                           ← ICE পরিচয়
a=candidate:... udp ... 192.0.2.2 50510 typ host           ← সম্ভাব্য রাস্তা
a=fingerprint:sha-256 D6:EE:40:...                         ← DTLS certificate-এর ছাপ
a=setup:actpass                                            ← DTLS-এ কে শুরু করবে
a=rtcp-mux                                                 ← RTCP একই port-এ
a=rtpmap:111 opus/48000/2
```

| candidate `typ` | মানে |
|---|---|
| `host` | নিজের IP (আধুনিক browser `xxxx.local` দেখায়) |
| `srflx` | STUN থেকে জানা public IP |
| `relay` | TURN |

---

## 25.5 TURN: কড়া firewall-এর পেছনের user

Hotel/কোম্পানির network UDP আটকায়। **coturn** বসান:

```bash
sudo apt install -y coturn
```

`/etc/turnserver.conf`:

```
listening-port=3478
tls-listening-port=5349
fingerprint
use-auth-secret
static-auth-secret=LONG_RANDOM_HEX
realm=turn.example.com
external-ip=203.0.113.6
min-port=49160
max-port=49999
cert=/etc/coturn/fullchain.pem
pkey=/etc/coturn/privkey.pem
no-cli
denied-peer-ip=10.0.0.0-10.255.255.255
denied-peer-ip=172.16.0.0-172.31.255.255
denied-peer-ip=192.168.0.0-192.168.255.255
denied-peer-ip=127.0.0.0-127.255.255.255
```

⚠️ `denied-peer-ip` না দিলে TURN দিয়ে বাইরের লোক আপনার ভেতরের network-এ পৌঁছাতে পারে। (Asterisk private IP-তে থাকলে শুধু তার IP `allowed-peer-ip`-এ দিন।)

অস্থায়ী password (server-এ বানান, browser-এ পাঠান):

```bash
U="$(( $(date +%s) + 3600 )):web101"
P=$(printf '%s' "$U" | openssl dgst -binary -sha1 -hmac 'LONG_RANDOM_HEX' | base64)
```

Browser-এ: `iceServers: [{ urls: ['turn:turn.example.com:3478','turns:turn.example.com:5349?transport=tcp'], username: U, credential: P }]`

পরীক্ষা: "WebRTC samples Trickle ICE" page-এ TURN দিয়ে `relay` candidate আসে কিনা দেখুন।

---

## 25.6 nginx-এর পেছনে WSS (port 443)

অনেক office শুধু 443 ছাড়ে:

```nginx
location /ws {
    proxy_pass http://127.0.0.1:8088/ws;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;        # ⭐ WebSocket-এ বদলের অনুরোধ
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_read_timeout 1d;                         # নইলে ৬০ সেকেন্ডে কেটে যায়
}
```

Asterisk তখন `ws` transport ব্যবহার করে; `pjsip.conf`-এ `protocol=ws`-এর transport-ও রাখুন। Certificate শুধু nginx-এ, Asterisk-এ TLS লাগে না। (এই পথে fail2ban সব user-কে `127.0.0.1` দেখে; rate limit nginx-এ দিন।)

---

## 25.7 Troubleshooting: ধাপে ধাপে ⭐⭐

**কোন ধাপে আটকেছে আগে সেটা বের করুন।**

### ধাপ ১: WebSocket

```bash
curl -sk -o /dev/null -w '%{http_code}\n' --http1.1 https://pbx.example.com:8089/ws   # 426 = দরজা আছে, Upgrade চায় ✅
```

| Browser console | কারণ |
|---|---|
| `net::ERR_CERT_AUTHORITY_INVALID` | Certificate/chain। `https://pbx...:8089/ws` সরাসরি খুলে দেখুন |
| `ERR_CERT_COMMON_NAME_INVALID` | URL-এ IP, certificate-এ domain |
| `ERR_CONNECTION_REFUSED` / `TIMED_OUT` | http.conf / firewall 8089 |
| `Unexpected response code: 404` | `/ws` path ভুল, বা `res_http_websocket` নেই |
| `Error during WebSocket handshake ... subprotocol` | Client `sip` subprotocol দেয়নি |

### ধাপ ২: Register

WS ঠিক, register নয় → সাধারণ SIP সমস্যা: `pjsip set logger on`, password, `max_contacts`।

### ধাপ ৩: Call → 488

`webrtc=yes` নেই (profile মেলে না), বা codec মেলেনি।

### ধাপ ৪: Connect হয়, শব্দ নেই

| পরীক্ষা | কী দেখবেন |
|---|---|
| `chrome://webrtc-internals` | `iceConnectionState`: `checking` → `failed`? ICE সমস্যা |
| ঐ page-এ `dtlsState` | `connecting`-এ আটকে = DTLS |
| Asterisk SDP-র `a=candidate` | Public IP আছে? না থাকলে `external_media_address`/`ice_host_candidates` |
| Firewall | UDP 10000–20000 |
| Mic অনুমতি | `NotAllowedError`, `NotFoundError`; page HTTPS? |
| `<audio autoplay>` | Browser autoplay আটকায়; button click-এর পর চালান |

`rtp set debug on` ও `core set debug 3 res_rtp_asterisk` দিয়ে `DTLS`/`ICE` শব্দ খুঁজুন।

### ধাপ ৫: Incoming call আসে না

Page refresh-এ পুরনো contact থেকে যায়: `pjsip show contacts`। `remove_existing=yes`, `qualify_frequency=30`।

### ধাপ ৬: ৬০ সেকেন্ড পর কেটে যায়

Proxy timeout। `proxy_read_timeout`, আর JsSIP-এর register refresh ছোট করুন।

### `chrome://webrtc-internals` ⭐

WebRTC-র sngrep: প্রতিটা candidate pair, SDP, packets lost, jitter graph-এ। Call করার **আগে** tab-টা খুলে রাখুন। Firefox-এ `about:webrtc`।

---

## 25.8 Production checklist

- [ ] আসল certificate, নবায়নে `module reload http`
- [ ] `/ari`, `/metrics` restricted
- [ ] প্রতি user আলাদা password, login-এর পর API থেকে; JS file-এ নয়
- [ ] TURN + অস্থায়ী credential
- [ ] Context-এ international নেই
- [ ] WSS-এ rate limit ([Module 22](22-firewall-and-fail2ban.md))

---

## ✅ Checkpoint

- [ ] ৫ ধাপ: HTTPS → WSS → ICE → DTLS → SRTP
- [ ] WSS certificate কোথা থেকে আসে
- [ ] `webrtc=yes` কী কী বসায়
- [ ] ধাপ ধরে troubleshoot

## 🧪 Practice

1. JsSIP page বানিয়ে `600`-এ echo call।
2. Browser ↔ desk phone call; কোন codec? Transcoding হচ্ছে?
3. UDP 10000–20000 firewall-এ বন্ধ করে `webrtc-internals`-এ ICE ব্যর্থতা দেখুন; তারপর TURN দিয়ে সমাধান।

---

[⬅ পূর্ববর্তী: SRTP: কণ্ঠ Encryption](24-srtp.md) | [Course home](README.md) | [পরবর্তী: Logging গভীরভাবে: logger.conf, Rotation, Retention ➡](26-logging-in-depth.md)
