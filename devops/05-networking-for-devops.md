# Module 05: DevOps-এর জন্য Networking

[⬅ পূর্ববর্তী: Bash Scripting](04-bash-scripting.md) | [Course home](README.md) | [পরবর্তী: DevOps-এর জন্য Git ➡](06-git-for-devops.md)

**Level:** Beginner · **সময়:** ৩ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 5.1 কেন networking জানতে হবে?

DevOps-এর অর্ধেক সমস্যা আসলে network সমস্যা: "App database-এ connect করতে পারছে না", "Website খুলছে না", "Container একে অপরকে দেখতে পাচ্ছে না"। Network বুঝলে এগুলো ৫ মিনিটে ধরবেন, না বুঝলে ৫ ঘণ্টায়।

**উপমা:** Network হলো ডাক ব্যবস্থা।
- **IP address** = বাড়ির ঠিকানা
- **Port** = বাড়ির ভেতরে নির্দিষ্ট ফ্ল্যাট নম্বর (একই বাড়িতে অনেক service)
- **Protocol** = চিঠির ভাষা ও নিয়ম (HTTP, SSH)
- **DNS** = ফোনবুক (নাম → ঠিকানা)
- **Router** = ডাকঘর (কোন পথে পাঠাবে ঠিক করে)
- **Firewall** = দারোয়ান (কাকে ঢুকতে দেবে)

---

## 5.2 IP address ও subnet (CIDR)

IPv4 address দেখতে এমন: `192.168.1.25`। চারটি অংশ, প্রতিটি ০–২৫৫।

### Private vs Public IP

| ধরন | Range | কোথায় |
|---|---|---|
| Private | `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | বাসা, অফিস, cloud-এর ভেতরের network। Internet থেকে সরাসরি পৌঁছানো যায় না |
| Public | বাকি প্রায় সব | Internet-এ দৃশ্যমান |
| Loopback | `127.0.0.1` (`localhost`) | নিজের machine নিজেকেই |

### CIDR: `/24`, `/16` মানে কী?

`10.0.1.0/24` মানে: প্রথম ২৪ bit (প্রথম ৩টা অংশ `10.0.1`) স্থির, শেষ অংশ বদলাতে পারে। অর্থাৎ `10.0.1.0` থেকে `10.0.1.255` = **256টা address**।

| CIDR | কতগুলো IP | উদাহরণ ব্যবহার |
|---|---|---|
| `/32` | 1 | একটা নির্দিষ্ট machine (firewall rule-এ) |
| `/24` | 256 | একটা subnet |
| `/16` | 65,536 | একটা পুরো VPC |
| `/0` | সব | `0.0.0.0/0` = "পুরো internet" |

**মনে রাখার কৌশল:** সংখ্যা যত **বড়**, network তত **ছোট**। প্রতি ১ কম = দ্বিগুণ IP। `/24` = 256, `/23` = 512, `/25` = 128।

**বাস্তব উদাহরণ (AWS VPC design):**
```
VPC:              10.0.0.0/16     (৬৫,৫৩৬ IP)
 ├─ Public  subnet A: 10.0.1.0/24   (web/load balancer)
 ├─ Public  subnet B: 10.0.2.0/24
 ├─ Private subnet A: 10.0.11.0/24  (app server)
 └─ Private subnet B: 10.0.12.0/24  (database)
```

---

## 5.3 Port ও protocol

একটা server-এ একসাথে web, SSH, database চলতে পারে। Port নম্বর দিয়ে আলাদা করা হয় (০–৬৫৫৩৫)।

| Port | Service | মনে রাখুন |
|---|---|---|
| 22 | SSH | Server-এ ঢোকা |
| 80 | HTTP | সাধারণ website |
| 443 | HTTPS | নিরাপদ website |
| 53 | DNS | নাম খোঁজা |
| 3306 | MySQL | |
| 5432 | PostgreSQL | |
| 6379 | Redis | |
| 27017 | MongoDB | |
| 8080 | প্রায়ই app/Jenkins | |
| 9090 / 3000 | Prometheus / Grafana | |
| 6443 | Kubernetes API | |

### TCP vs UDP

- **TCP** = রেজিস্ট্রি ডাক: পৌঁছেছে কিনা নিশ্চিত করে, ক্রম ঠিক রাখে। (HTTP, SSH, database)
- **UDP** = লিফলেট বিলি: দ্রুত, কিন্তু নিশ্চয়তা নেই। (DNS, video call, streaming)

### OSI model, সংক্ষেপে (interview-তে আসে)

| Layer | নাম | উদাহরণ | DevOps-এ কোথায় দেখবেন |
|---|---|---|---|
| 7 | Application | HTTP, DNS | Nginx, ALB, Ingress |
| 4 | Transport | TCP, UDP, port | NLB, security group |
| 3 | Network | IP, routing | VPC, route table |
| 2 | Data link | MAC, switch | সাধারণত cloud লুকিয়ে রাখে |

"L4 load balancer" = শুধু IP/port দেখে পাঠায়। "L7 load balancer" = URL, header দেখে পাঠাতে পারে (`/api` → API server, `/` → frontend)।

---

## 5.4 DNS: নাম থেকে ঠিকানা

আপনি `google.com` লেখেন, কিন্তু কম্পিউটার চেনে শুধু IP। DNS সেই রূপান্তর করে।

```
Browser: "shop.example.com কোথায়?"
   └▶ নিজের cache → OS cache (/etc/hosts) → ISP-এর resolver
        └▶ Root server → ".com" server → "example.com"-এর nameserver
             └▶ উত্তর: 203.0.113.10 (TTL 300 সেকেন্ড মনে রাখো)
```

### প্রধান DNS record

| Record | কাজ | উদাহরণ |
|---|---|---|
| **A** | নাম → IPv4 | `shop.example.com → 203.0.113.10` |
| **AAAA** | নাম → IPv6 | |
| **CNAME** | নাম → অন্য নাম (alias) | `www.example.com → example.com` |
| **MX** | Email কোন server-এ যাবে | |
| **TXT** | যেকোনো লেখা (domain যাচাই, SPF) | |
| **NS** | এই domain-এর nameserver কে | |

**TTL** (Time To Live) = কতক্ষণ উত্তর cache থাকবে। 💡 Server migration-এর আগে TTL কমিয়ে (যেমন ৬০ সেকেন্ড) রাখুন, যাতে IP বদলালে সবাই দ্রুত নতুনটা পায়।

```bash
nslookup example.com            # সহজ lookup
dig example.com                 # বিস্তারিত
dig +short example.com          # শুধু IP
dig example.com MX              # নির্দিষ্ট record
dig @8.8.8.8 example.com        # Google-এর DNS server-কে জিজ্ঞেস করো
cat /etc/hosts                  # local override (DNS-এর আগে দেখা হয়)
cat /etc/resolv.conf            # কোন DNS server ব্যবহার হচ্ছে
```

💡 পুরনো কথা: "It's always DNS." রহস্যময় সমস্যায় আগে DNS সন্দেহ করুন।

---

## 5.5 HTTP ও HTTPS

### একটা HTTP request-এর গঠন

```
GET /api/products?id=5 HTTP/1.1          ◀ method, path, version
Host: shop.example.com                    ◀ header
Authorization: Bearer abc123
User-Agent: curl/8.5
```

| Method | কাজ |
|---|---|
| GET | তথ্য আনা |
| POST | নতুন কিছু তৈরি |
| PUT / PATCH | পরিবর্তন |
| DELETE | মুছে ফেলা |

### Status code (মুখস্থ রাখুন)

| Code | মানে | সাধারণ কারণ |
|---|---|---|
| **2xx** | সফল | `200 OK`, `201 Created` |
| **3xx** | অন্যত্র যাও | `301` স্থায়ী redirect, `302` সাময়িক |
| **4xx** | **Client**-এর ভুল | `400` ভুল request, `401` login লাগবে, `403` অনুমতি নেই, `404` পাওয়া যায়নি, `429` অনেক বেশি request |
| **5xx** | **Server**-এর ভুল | `500` app crash, `502` Bad Gateway (proxy পেছনের app-এ পৌঁছাতে পারেনি), `503` service unavailable, `504` Gateway Timeout (পেছনের app সময়মতো উত্তর দেয়নি) |

💡 **DevOps-এর সোনালি সূত্র:** `502` দেখলে = Nginx/load balancer চলছে কিন্তু পেছনের app **বন্ধ বা ভুল port**। `504` = app চলছে কিন্তু **ধীর** (প্রায়ই database)।

### HTTPS ও TLS

HTTPS = HTTP + **TLS** encryption। Server একটা **certificate** দেখায় যা প্রমাণ করে "আমিই আসল shop.example.com", আর সব data তালাবদ্ধ যায়। Certificate দেয় **CA** (Certificate Authority), যেমন বিনামূল্যের **Let's Encrypt**।

```bash
curl -v https://example.com 2>&1 | grep -E "subject|expire"   # certificate কার, কবে শেষ
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null | openssl x509 -noout -dates
```

⚠️ Certificate expire হয়ে যাওয়া খুব সাধারণ outage। Monitoring-এ certificate-এর মেয়াদ নজরে রাখুন (Module 20)।

---

## 5.6 Network troubleshooting toolkit

একটা সমস্যা ধাপে ধাপে ধরার পদ্ধতি (নিচ থেকে উপরে):

```
১. DNS ঠিক আছে?          dig +short api.example.com
২. Host পৌঁছানো যায়?      ping -c 3 10.0.11.5
৩. Port খোলা?            nc -zv 10.0.11.5 5432
৪. Service সাড়া দেয়?     curl -v http://10.0.11.5:8080/health
৫. পথে কোথায় আটকায়?      traceroute / mtr
```

```bash
ip a                         # আমার machine-এর IP (পুরনো: ifconfig)
ip route                     # routing table, default gateway
ping -c 4 8.8.8.8            # -c 4 = ৪ বার পাঠাও
traceroute google.com        # পথের প্রতিটি router
mtr google.com               # ping + traceroute জীবন্ত (sudo apt install mtr)
nc -zv db.internal 5432      # netcat: -z = শুধু port পরীক্ষা, -v = বিস্তারিত
telnet host 80               # পুরনো কিন্তু কাজের port পরীক্ষা
curl -v http://localhost:8080        # -v = পুরো request/response দেখাও
curl -o /dev/null -s -w "%{http_code} %{time_total}s\n" https://example.com   # শুধু status ও সময়
```

### কোন port-এ কী শুনছে? (`ss`)

```bash
sudo ss -tulpn
```

| Flag | মানে |
|---|---|
| `-t` / `-u` | TCP / UDP |
| `-l` | শুধু listen করছে এমন |
| `-p` | কোন process |
| `-n` | নাম না, সংখ্যা দেখাও |

Output:
```
tcp LISTEN 0 511 0.0.0.0:80      users:(("nginx",pid=812))
tcp LISTEN 0 128 127.0.0.1:5432  users:(("postgres",pid=640))
```

💡 **খুব গুরুত্বপূর্ণ:** `127.0.0.1:5432` মানে postgres **শুধু নিজের machine থেকে** connection নেয়। অন্য server থেকে connect হবে না। `0.0.0.0:80` মানে সব interface থেকে নেয়। "অন্য machine থেকে connect হচ্ছে না" সমস্যার অর্ধেক এটাই।

---

## 5.7 Load balancer, reverse proxy, NAT

- **Reverse proxy**: ব্যবহারকারী আর আপনার app-এর মাঝে বসে (যেমন Nginx)। SSL, caching, routing করে। Module 08-এ বানাবেন।
- **Load balancer**: অনেক server-এ ট্রাফিক ভাগ করে। একটা server মরলে বাকিগুলোতে পাঠায়।
  ```
  User ─▶ Load Balancer ─┬─▶ App server 1
                         ├─▶ App server 2
                         └─▶ App server 3  (health check fail → বাদ)
  ```
- **NAT** (Network Address Translation): Private IP-এর machine internet-এ যেতে পারে, কিন্তু internet থেকে ভেতরে আসতে পারে না। বাসার Wi-Fi router এটাই করে। Cloud-এ private subnet-এর server **NAT Gateway** দিয়ে update download করে।
- **Firewall / Security Group**: কোন IP থেকে কোন port-এ আসা যাবে তার নিয়ম। উদাহরণ: database-এর port 5432 শুধু app subnet `10.0.11.0/24` থেকে খোলা, internet (`0.0.0.0/0`) থেকে কখনো না।

---

## 5.8 বাস্তব troubleshooting গল্প

**অভিযোগ:** "নতুন app server থেকে database-এ connect হচ্ছে না।"

```bash
# App server থেকে:
dig +short db.internal            # ✅ 10.0.12.20 পাওয়া গেল, DNS ঠিক
ping -c 2 10.0.12.20              # ❌ উত্তর নেই (কিন্তু অনেক cloud ping block করে, তাই চিন্তা নেই)
nc -zv 10.0.12.20 5432            # ❌ timed out → পথে কিছু আটকাচ্ছে (firewall/security group)
                                  #   (যদি "connection refused" আসত → পৌঁছেছে, কিন্তু সেখানে কেউ শুনছে না)
# DB server-এ:
sudo ss -tlnp | grep 5432         # 127.0.0.1:5432 → শুধু localhost-এ শুনছে!
```

দুটো সমস্যা পাওয়া গেল: (১) Security group-এ app subnet থেকে 5432 খোলা নেই, (২) Postgres-এর `listen_addresses` শুধু localhost। দুটো ঠিক করলেই কাজ হলো।

💡 **"Timed out" vs "Connection refused"** এর পার্থক্য মনে রাখুন। Timeout = পথে firewall ফেলে দিচ্ছে। Refused = পৌঁছেছে, কিন্তু সেই port-এ কোনো program নেই।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] Private ও public IP চিনতে, CIDR থেকে IP সংখ্যা বের করতে
- [ ] প্রধান port নম্বর ও TCP/UDP পার্থক্য বলতে
- [ ] DNS record-এর ধরন বলতে ও `dig` দিয়ে যাচাই করতে
- [ ] HTTP status code দেখে সমস্যা কোথায় অনুমান করতে (বিশেষ করে 502 vs 504)
- [ ] `ss`, `nc`, `curl -v` দিয়ে "connect হচ্ছে না" সমস্যা ধাপে ধাপে ধরতে
- [ ] Timeout ও connection refused-এর পার্থক্য বলতে

## 🧪 Practice

1. `ip a` ও `ip route` চালিয়ে বের করুন আপনার IP, subnet ও default gateway কী।
2. `dig` দিয়ে `github.com`-এর A record ও `gmail.com`-এর MX record দেখুন।
3. `python3 -m http.server 8000` চালান। অন্য terminal-এ `ss -tlnp | grep 8000`, তারপর `curl -I localhost:8000`। Server বন্ধ করে আবার curl করুন। কী error আসে?
4. `python3 -m http.server 8000 --bind 127.0.0.1` দিয়ে চালান আর `ss` output-এ পার্থক্য দেখুন।
5. `curl -o /dev/null -s -w "%{http_code} %{time_total}s\n"` দিয়ে ৩টা website-এর status ও সময় মাপুন।
6. হিসাব করুন: `10.0.0.0/20`-এ কতগুলো IP? (উত্তর: 4096)

---

[⬅ পূর্ববর্তী: Bash Scripting](04-bash-scripting.md) | [Course home](README.md) | [পরবর্তী: DevOps-এর জন্য Git ➡](06-git-for-devops.md)
