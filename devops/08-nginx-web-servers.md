# Module 08: Nginx, Web Server ও Reverse Proxy

[⬅ পূর্ববর্তী: Python](07-python-for-devops.md) | [Course home](README.md) | [পরবর্তী: Docker Basics ➡](09-docker-basics.md)

**Level:** Intermediate · **সময়:** ২.৫ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 8.1 Web server ও reverse proxy কী?

- **Web server**: Browser যখন একটা page চায়, যে program সেটা পাঠায়। যেমন HTML, CSS, ছবি।
- **Reverse proxy**: ব্যবহারকারী ও আপনার আসল app-এর মাঝখানে বসা একজন **রিসেপশনিস্ট**। সবাই রিসেপশনে আসে, রিসেপশন ঠিক করে কাকে কোন রুমে (app) পাঠাবে।

```
                         ┌─▶ /        → React frontend (static file)
User ─▶ Nginx (80/443) ──┼─▶ /api/    → Node/Python app (port 3000)
        (SSL, cache,     └─▶ /admin/  → Admin app (port 4000)
         rate limit)
```

**কেন সরাসরি app না চালিয়ে সামনে Nginx?**
- SSL/HTTPS এক জায়গায় সামলানো
- Static file (ছবি, CSS) খুব দ্রুত দেওয়া, app-কে বিরক্ত না করে
- একাধিক app server-এ load balancing
- Rate limiting, security header, gzip compression
- App বন্ধ থাকলে সুন্দর error page

জনপ্রিয় বিকল্প: **Nginx** (সবচেয়ে জনপ্রিয়), **Apache httpd** (পুরনো, এখনো প্রচুর), **Caddy** (স্বয়ংক্রিয় HTTPS, সহজ config), **HAProxy** (শুধু load balancing-এ শক্তিশালী), **Traefik** ও **Envoy** (container/Kubernetes যুগের)।

---

## 8.2 Install ও প্রথম দেখা

```bash
sudo apt update && sudo apt install -y nginx
sudo systemctl enable --now nginx
curl -I http://localhost          # HTTP/1.1 200 OK, Server: nginx
```

Browser-এ `http://<server-ip>` খুললে "Welcome to nginx!" দেখবেন।

### গুরুত্বপূর্ণ file ও folder

| Path | কাজ |
|---|---|
| `/etc/nginx/nginx.conf` | মূল config |
| `/etc/nginx/sites-available/` | প্রতিটি website-এর config (Ubuntu style) |
| `/etc/nginx/sites-enabled/` | চালু website-গুলোর symlink |
| `/etc/nginx/conf.d/*.conf` | আরেকটা জায়গা (RHEL ও Docker image-এ এটাই ব্যবহার হয়) |
| `/var/www/html/` | Default website file |
| `/var/log/nginx/access.log` | প্রতিটি request |
| `/var/log/nginx/error.log` | Error |

### সবচেয়ে জরুরি তিনটি command

```bash
sudo nginx -t                    # config-এ ভুল আছে কিনা পরীক্ষা (test) – প্রতিবার আগে এটা!
sudo systemctl reload nginx      # নতুন config লাগাও, চলমান connection না কেটে
sudo nginx -T                    # সব config মিলিয়ে পুরোটা দেখাও (debug-এ কাজে লাগে)
```

💡 **সোনালি নিয়ম:** সবসময় `nginx -t && systemctl reload nginx`। Config-এ ভুল থাকলে `-t` fail করবে আর reload হবে না, ফলে চলমান site ভাঙবে না।

---

## 8.3 Config-এর গঠন

```nginx
http {                                   # সব web-সংক্রান্ত setting
    server {                             # একটা website (virtual host)
        listen 80;                       # কোন port-এ শুনবে
        server_name shop.example.com;    # কোন domain-এর জন্য

        location / {                     # কোন URL path-এর জন্য নিয়ম
            root /var/www/shop;          # file কোথা থেকে দেবে
            index index.html;
        }
    }
}
```

**উপমা:** `http` = পুরো শপিং মল, `server` = মলের একটা দোকান (domain অনুযায়ী), `location` = দোকানের ভেতরের তাক (URL অনুযায়ী)।

প্রতিটি নির্দেশনা (directive) `;` দিয়ে শেষ হয়। `;` ভুলে যাওয়া সবচেয়ে সাধারণ ভুল, `nginx -t` ধরে দেবে।

---

## 8.4 উদাহরণ ১: Static website

```bash
sudo mkdir -p /var/www/portfolio
echo "<h1>আমার Portfolio</h1>" | sudo tee /var/www/portfolio/index.html
```

`/etc/nginx/sites-available/portfolio`:

```nginx
server {
    listen 80;
    server_name portfolio.local;

    root /var/www/portfolio;
    index index.html;

    location / {
        try_files $uri $uri/ =404;     # file আছে? folder আছে? নাহলে 404
    }

    location ~* \.(jpg|png|css|js)$ {  # ~* = regex, ছোট/বড় হাত উপেক্ষা
        expires 30d;                   # browser ৩০ দিন cache রাখবে
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/portfolio /etc/nginx/sites-enabled/   # চালু করো
sudo nginx -t && sudo systemctl reload nginx
curl -H "Host: portfolio.local" http://localhost      # DNS ছাড়াই পরীক্ষা
```

`-H "Host: ..."` দিয়ে আমরা Nginx-কে বলছি "আমি portfolio.local চাই", তাই DNS না থাকলেও পরীক্ষা করা যায়।

💡 **React/Vue/Angular SPA-এর জন্য:** `try_files $uri $uri/ /index.html;` দিন, নাহলে page refresh করলে 404 আসবে।

---

## 8.5 উদাহরণ ২: Reverse proxy (app-এর সামনে Nginx)

ধরুন একটা Node/Python app `localhost:3000`-এ চলছে।

```nginx
server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;                 # এখানে পাঠাও
        proxy_set_header Host $host;                       # আসল domain app-কে জানাও
        proxy_set_header X-Real-IP $remote_addr;           # ব্যবহারকারীর আসল IP
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;        # http না https
        proxy_read_timeout 60s;
    }
}
```

**কেন header গুলো?** Proxy না থাকলে app দেখবে সব request আসছে `127.0.0.1` (Nginx) থেকে। Header দিয়ে আমরা আসল ব্যবহারকারীর তথ্য পৌঁছে দিই।

### WebSocket সমর্থন (chat, live update app)

```nginx
location /ws/ {
    proxy_pass http://127.0.0.1:3000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
}
```

---

## 8.6 উদাহরণ ৩: Load balancing

```nginx
upstream shop_backend {               # server-এর দল
    least_conn;                       # যার connection সবচেয়ে কম তাকে দাও
    server 10.0.11.10:3000;
    server 10.0.11.11:3000;
    server 10.0.11.12:3000 backup;    # বাকিরা মরলে শুধু তখন
}

server {
    listen 80;
    server_name shop.example.com;
    location / {
        proxy_pass http://shop_backend;
    }
}
```

| Algorithm | কাজ |
|---|---|
| (default) round robin | পালাক্রমে একে একে |
| `least_conn` | সবচেয়ে কম ব্যস্তকে |
| `ip_hash` | একই ব্যবহারকারী সবসময় একই server-এ (session-এর জন্য) |
| `server ... weight=3` | শক্তিশালী server বেশি ট্রাফিক পায় |

Nginx নিজে নিজে খেয়াল করে কোনো server সাড়া না দিলে (`max_fails=3 fail_timeout=30s`) কিছুক্ষণ তাকে বাদ রাখে।

---

## 8.7 HTTPS: Let's Encrypt দিয়ে বিনামূল্যে certificate

শর্ত: আসল domain যার DNS A record আপনার server-এর public IP দেখায়, আর port 80/443 খোলা।

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d shop.example.com -d www.shop.example.com
sudo certbot renew --dry-run      # স্বয়ংক্রিয় নবায়ন কাজ করে কিনা পরীক্ষা
```

`certbot` নিজে নিজে certificate এনে Nginx config-এ `listen 443 ssl` ও HTTP → HTTPS redirect যোগ করে দেয়। Certificate ৯০ দিনের (আরও ছোট মেয়াদের দিকে যাচ্ছে), আর একটা systemd timer নিজে নিজে নবায়ন করে।

হাতে লিখলে config দেখতে এমন:

```nginx
server {
    listen 80;
    server_name shop.example.com;
    return 301 https://$host$request_uri;      # সব HTTP → HTTPS
}

server {
    listen 443 ssl;
    http2 on;
    server_name shop.example.com;
    ssl_certificate     /etc/letsencrypt/live/shop.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/shop.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;

    add_header Strict-Transport-Security "max-age=31536000" always;   # browser-কে বলো সবসময় HTTPS
    location / { proxy_pass http://127.0.0.1:3000; }
}
```

---

## 8.8 Performance ও security tuning

```nginx
http {
    gzip on;                                   # text compress করে পাঠাও (৭০% পর্যন্ত ছোট)
    gzip_types text/css application/javascript application/json;
    client_max_body_size 20m;                  # upload সীমা (ডিফল্ট মাত্র 1MB!)
    server_tokens off;                         # error page-এ nginx version লুকাও

    limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;   # প্রতি IP সেকেন্ডে ১০ request
}

server {
    location /api/login {
        limit_req zone=api burst=20 nodelay;   # login-এ brute force আটকাও
        proxy_pass http://127.0.0.1:3000;
    }
    add_header X-Frame-Options "DENY";
    add_header X-Content-Type-Options "nosniff";
}
```

💡 "File upload করলে `413 Request Entity Too Large` আসে" অভিযোগ পেলে উত্তর: `client_max_body_size`।

---

## 8.9 Troubleshooting চেকলিস্ট

| লক্ষণ | সম্ভাব্য কারণ | কী দেখবেন |
|---|---|---|
| `502 Bad Gateway` | পেছনের app বন্ধ বা ভুল port | `ss -tlnp`, app-এর `systemctl status`, `error.log`-এ `connect() failed (111: Connection refused)` |
| `504 Gateway Timeout` | App ধীর | App/database log, `proxy_read_timeout` |
| `403 Forbidden` | File permission বা index file নেই | `ls -l`, `namei -l /var/www/site/index.html` |
| `404` | ভুল `root` বা `location` | `nginx -T`, access log |
| Default "Welcome" page আসছে | `server_name` মিলছে না বা default site চালু | `sites-enabled/default` সরান |
| Reload-এর পর কিছুই বদলায়নি | ভুল file edit বা `sites-enabled`-এ link নেই | `nginx -T \| grep server_name` |

```bash
sudo tail -f /var/log/nginx/error.log        # সবার আগে এটা দেখুন
```

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] Web server ও reverse proxy-র পার্থক্য উপমা দিয়ে বলতে
- [ ] `http` / `server` / `location` block দিয়ে config লিখতে
- [ ] Static site ও reverse proxy দুটোই চালাতে
- [ ] `upstream` দিয়ে load balancing করতে
- [ ] Certbot দিয়ে HTTPS চালু করতে
- [ ] `nginx -t` ও error log দিয়ে 502/403/413 সমস্যা ধরতে

## 🧪 Practice

1. একটা static portfolio site চালান (8.4)।
2. দুটো ভিন্ন port-এ দুটো app চালান: `python3 -m http.server 3001` ও `3002` (দুটো আলাদা folder থেকে, যাতে ভিন্ন `index.html`)। Nginx `upstream` দিয়ে load balance করে `curl localhost` কয়েকবার চালিয়ে দেখুন পালাক্রমে উত্তর আসছে।
3. একটা app বন্ধ করুন। Nginx কি এখনো কাজ করছে? `error.log`-এ কী লেখা?
4. দুটোই বন্ধ করে `502` তৈরি করুন এবং log-এ কারণ খুঁজুন।
5. `/api/` path-এ সেকেন্ডে ২টা request-এর rate limit বসান, তারপর `for i in {1..20}; do curl -s -o /dev/null -w "%{http_code}\n" localhost/api/; done` দিয়ে `503` আসা দেখুন।

---

[⬅ পূর্ববর্তী: Python](07-python-for-devops.md) | [Course home](README.md) | [পরবর্তী: Docker Basics ➡](09-docker-basics.md)
