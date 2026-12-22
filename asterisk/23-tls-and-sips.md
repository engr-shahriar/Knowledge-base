# Module 23: SIP over TLS ও SIPS

[⬅ পূর্ববর্তী: Firewall ও fail2ban](22-firewall-and-fail2ban.md) | [Course home](README.md) | [পরবর্তী: SRTP: কণ্ঠ Encryption ➡](24-srtp.md)

**Level:** Expert · **সময়:** ৪ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 23.1 কেন

সাধারণ SIP খোলা পোস্টকার্ড: মাঝপথে যেকেউ দেখে কে কাকে call করছে, digest hash ধরে offline-এ password ভাঙতে পারে। **TLS** পোস্টকার্ডটাকে সিলগালা খামে ভরে।

| | কী encrypt হয় |
|---|---|
| **SIP over TLS** | Signaling: কে, কাকে, header, SDP |
| **SRTP** ([Module 24](24-srtp.md)) | কণ্ঠ |

⭐ **দুটোই লাগে।** শুধু TLS = কণ্ঠ খোলা। শুধু SRTP (SDES) = চাবি খোলা খামে পাঠানো।

---

## 23.2 `sip:` + `transport=tls` বনাম `sips:`

| | `sip:1001@pbx;transport=tls` | `sips:1001@pbx` |
|---|---|---|
| দাবি | "**এই hop**-টা TLS-এ" | "**পুরো পথ** TLS-এ হতে হবে" |
| মাঝে UDP hop থাকলে | চলে | ব্যর্থ হওয়া উচিত |
| বাস্তবে | ⭐ সবাই এটা | অনেক provider/ফোন ঝামেলা করে |

"SIPS" নামে লোকে সাধারণত SIP over TLS-ই বোঝায়। **সাধারণ কাজে `sip:` + TLS transport।** `sips:` শুধু যখন অপর পক্ষ চায়।

Port: **5061/TCP** (DNS SRV: `_sips._tcp`)।

---

## 23.3 Certificate: তিন উপায়

| উপায় | কখন |
|---|---|
| **Let's Encrypt** ⭐ | Public domain আছে; ফোন এমনিতেই বিশ্বাস করে |
| **নিজের CA** | Lab, বন্ধ network; প্রতিটা ফোনে CA বসাতে হয় |
| Self-signed | শুধু দ্রুত পরীক্ষা |

### ক) Let's Encrypt

```bash
sudo certbot certonly --standalone -d pbx.example.com \
  --deploy-hook /usr/local/bin/asterisk-cert.sh
```

| অংশ | কাজ |
|---|---|
| `certonly` | শুধু certificate, web server config নয় |
| `--standalone` | নিজেই port 80-তে প্রমাণ দেখায় (80 খোলা লাগবে) |
| `--deploy-hook` | প্রতি নবায়নের **পর** এই script |

`/usr/local/bin/asterisk-cert.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
SRC=/etc/letsencrypt/live/pbx.example.com
install -d -o asterisk -g asterisk -m 750 /etc/asterisk/keys
install -o asterisk -g asterisk -m 640 "$SRC/fullchain.pem" /etc/asterisk/keys/pbx.crt
install -o asterisk -g asterisk -m 600 "$SRC/privkey.pem"   /etc/asterisk/keys/pbx.key
asterisk -rx "module reload http"                 # WSS
asterisk -rx "core restart when convenient"       # SIP TLS transport
```

⭐ `fullchain.pem` দিন, `cert.pem` নয়। নইলে intermediate CA বাদ পড়ে, laptop-এ চলে কিন্তু ফোনে ব্যর্থ।
⭐ Asterisk user `/etc/letsencrypt/live` পড়তে পারে না, তাই copy।

### খ) নিজের CA (Lab)

```bash
mkdir -p ~/ca && cd ~/ca
# ১. CA
openssl req -x509 -newkey rsa:4096 -nodes -days 3650 -keyout ca.key -out ca.crt -subj "/CN=My Lab CA"
# ২. Server-এর key ও আবেদন (CSR)
openssl req -newkey rsa:2048 -nodes -keyout asterisk.key -out asterisk.csr -subj "/CN=pbx.lab.local"
# ৩. SAN: ফোনে যে নাম/IP লিখবেন তা এখানে থাকতেই হবে
printf 'subjectAltName=DNS:pbx.lab.local,IP:192.168.10.10\n' > san.ext
# ৪. CA দিয়ে সই
openssl x509 -req -in asterisk.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out asterisk.crt -days 825 -sha256 -extfile san.ext
openssl verify -CAfile ca.crt asterisk.crt        # → asterisk.crt: OK
```

| অংশ | মানে |
|---|---|
| `-x509` | আবেদন নয়, সরাসরি certificate |
| `-newkey rsa:2048` | নতুন key |
| `-nodes` | key-তে password নয় (Asterisk নিজে চালু হবে) |
| `-extfile san.ext` | ⭐ আধুনিক client শুধু **SAN** দেখে, CN নয় |

`ca.key` নিরাপদ জায়গায়, server-এ নয়। ফোনে `ca.crt` import করুন।

---

## 23.4 Asterisk config

```ini
[transport-tls]
type=transport
protocol=tls
bind=0.0.0.0:5061
cert_file=/etc/asterisk/keys/pbx.crt
priv_key_file=/etc/asterisk/keys/pbx.key
method=sslv23                       ; ⚠️ নাম দেখে ভয় পাবেন না, নিচে পড়ুন
external_media_address=203.0.113.5
external_signaling_address=203.0.113.5
local_net=192.168.10.0/24

[2001](phone)
transport=transport-tls
media_encryption=sdes
auth=2001
aors=2001
```

### ⚠️⚠️ `method`: lab-এ মাপা সত্য

Asterisk 22.12 + OpenSSL 3.0-তে `openssl s_client` দিয়ে প্রতিটা মান পরীক্ষা করা হয়েছে:

| `method=` | TLS 1.0 | 1.1 | 1.2 | 1.3 |
|---|---|---|---|---|
| **লেখা নেই / `default`** | ✅ | ❌ | ❌ | ❌ |
| `tlsv1_2` | ❌ | ❌ | ✅ | ❌ |
| `tlsv1_3` | ❌ | ❌ | ❌ | ✅ |
| **`sslv23`** | ❌ | ❌ | ✅ | ✅ |

মানে: **`method` না লিখলে শুধু প্রাচীন, অনিরাপদ TLS 1.0 চলে**, আর আধুনিক ফোন handshake-এই ব্যর্থ! "TLS কাজ করছে না" অভিযোগের বড় কারণ এটাই। নাম `sslv23` হলেও এর মানে "সেরাটা দরকষাকষি করো"; SSLv2/v3 চালু হয় না। নিজের server-এ 23.5-এর command দিয়ে মিলিয়ে নিন, কারণ OpenSSL version ভেদে ফল বদলাতে পারে।

Transport বদল = restart। `allow_reload=yes` দিলে reload-এ চলে, কিন্তু চলমান call ব্যাহত হতে পারে।

### অন্যান্য option

| Option | কাজ |
|---|---|
| `cipher=` | অনুমোদিত cipher; নাম: `pjsip list ciphers`। সাধারণত ফাঁকা রাখুন |
| `verify_server=yes` + `ca_list_file=` | আমরা client হলে (trunk) ওদের certificate যাচাই ⭐ |
| `verify_client=yes` + `require_client_cert=yes` | ফোনেরও certificate লাগবে (mutual TLS) |
| `allow_wildcard_certs=yes` | `*.example.com` মানো |
| `tcp_keepalive_enable=yes` | মরা connection ধরা |

### TLS trunk

```ini
[transport-tls]
...
verify_server=yes
ca_list_file=/etc/ssl/certs/ca-certificates.crt      ; 🔴 RHEL: /etc/pki/tls/certs/ca-bundle.crt

[itsp-tls]
type=aor
contact=sip:sip.example.com:5061\;transport=tls
```

⭐ `\;`-এর backslash খেয়াল করুন! `;` মানে comment, তাই escape না করলে `transport=tls` নীরবে হারিয়ে যায় আর call UDP/TCP-তে চলে।

---

## 23.5 Test ⭐

```bash
openssl s_client -connect pbx.example.com:5061 -servername pbx.example.com \
  -verify_hostname pbx.example.com </dev/null
```

| অংশ | কাজ |
|---|---|
| `s_client` | TLS client সেজে যুক্ত হও |
| `-servername` | SNI |
| `-verify_hostname` | নাম মেলে কিনা পরীক্ষা |
| `-CAfile ca.crt` | নিজের CA হলে |
| `-tls1_2` / `-tls1_3` | নির্দিষ্ট version জোর করো |

ভালো ফল (lab):

```
subject=CN = pbx.lab.local
issuer=CN = My Lab CA
Verification: OK
Verified peername: pbx.lab.local
New, TLSv1.2, Cipher is ECDHE-RSA-AES256-GCM-SHA384
```

মেয়াদ: `echo | openssl s_client -connect pbx.example.com:5061 2>/dev/null | openssl x509 -noout -enddate`

Asterisk-এ:

```
CLI> pjsip show transports
CLI> pjsip show contacts          ; ...;transport=TLS দেখা যাবে
CLI> pjsip set logger on          ; "from TLS:192.168.10.21:37479"
```

💡 `pjsip set logger`-এ TLS-এর message-ও **খোলা লেখায়** দেখা যায়, কারণ Asterisk decrypt করার পর ছাপে। তাই TLS debug-এর সেরা tool এটাই, tcpdump নয়।

---

## 23.6 Handshake-এর গল্প ও ভুলের মানে

```
Client                            Server
 ClientHello (versions, ciphers) ─►
                  ◄─ ServerHello, Certificate
 (certificate যাচাই)
 Finished ─►      ◄─ Finished
 ═══ এখন SIP, encrypted ═══
```

| ভুল | কোথায় দেখা যায় | কারণ ও সমাধান |
|---|---|---|
| `unsupported protocol` / `wrong version number` / `no protocols available` | s_client, ফোন | `method` (উপরে); অথবা port-এ TLS নেই |
| `no shared cipher` | Asterisk log | `cipher=` বেশি কড়া, বা key পড়া যায়নি |
| `unknown ca` / `self-signed certificate in certificate chain` | s_client | CA ফোনে নেই; বা `fullchain` দেননি |
| `certificate verify failed: Hostname mismatch` | ফোন | ফোনে IP লেখা, certificate-এ domain |
| `certificate has expired` | | Renew hook চলেনি; Asterisk restart হয়নি |
| `Connection refused` | | Transport load হয়নি: `messages.log`, `pjsip show transports` |
| Connect হয়, register-এ `No response received` | আমরা client | `verify_server` ব্যর্থ, hostname/CA |
| Key পড়তে পারে না | startup log | `sudo -u asterisk cat /etc/asterisk/keys/pbx.key` |

PJSIP-এর নিজের TLS বার্তা দেখতে: `pjproject set log level 4` + `core set debug 4`। শেষে `pjproject set log level default` ও `core set debug 0`।

Packet দেখা: `sudo tshark -i any -Y 'tls.handshake || tls.alert_message' -f 'tcp port 5061'`। `Alert (Level: Fatal, Description: ...)` লেখায় কারণ থাকে, আর **যে পাঠিয়েছে সে-ই অসন্তুষ্ট**।

---

## 23.7 ফোনে সেটিং

Transport **TLS**, port **5061**, server-এ **domain** (IP নয়), "Media encryption: SRTP (SDES) mandatory", certificate verification **চালু**, CA import (নিজের হলে)। "Accept any certificate" চালু করলে মাঝপথের আক্রমণ আর ঠেকে না।

NAT-এ TLS আসলে UDP-র চেয়ে সহজ: এক TCP connection-ই খোলা থাকে। `rewrite_contact=yes` অবশ্যই, যেন incoming সেই connection দিয়েই যায়।

---

## 23.8 মেয়াদ শেষ হওয়ার আগেই জানা

```bash
#!/usr/bin/env bash
for hp in pbx.example.com:5061 pbx.example.com:8089; do
  echo | openssl s_client -connect "$hp" -servername "${hp%:*}" 2>/dev/null \
    | openssl x509 -noout -checkend $((14*86400)) >/dev/null \
    || echo "WARNING $hp: certificate ১৪ দিনের মধ্যে শেষ (বা সংযোগ নেই)"
done
```

⚠️ File নতুন হলেই হবে না; Asterisk যে certificate **দেখাচ্ছে** সেটাই পরীক্ষা করুন, উপরের মতো।

---

## ✅ Checkpoint

- [ ] TLS + SRTP কেন দুটোই
- [ ] `sip:;transport=tls` বনাম `sips:`
- [ ] `method` না দিলে কী হয়
- [ ] `fullchain`, SAN, permission
- [ ] `\;transport=tls`

## 🧪 Practice

1. নিজের CA দিয়ে TLS চালু করে ২০০১ register করুন, `pjsip show contacts`-এ `transport=TLS` দেখুন।
2. `method` সরিয়ে restart করে `s_client -tls1_2` চালান, ভুলটা দেখুন, তারপর ঠিক করুন।
3. ফোনে IP দিয়ে register করে hostname mismatch তৈরি করুন; SAN-এ IP যোগ করে সমাধান।
4. `tcpdump`-এ 5060 আর 5061-এর পার্থক্য দেখুন (`-A`)।

---

[⬅ পূর্ববর্তী: Firewall ও fail2ban](22-firewall-and-fail2ban.md) | [Course home](README.md) | [পরবর্তী: SRTP: কণ্ঠ Encryption ➡](24-srtp.md)
