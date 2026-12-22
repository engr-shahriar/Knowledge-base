# Module 09: Docker Basics (Container-এর জগতে প্রবেশ)

[⬅ পূর্ববর্তী: Nginx](08-nginx-web-servers.md) | [Course home](README.md) | [পরবর্তী: Docker Advanced ও Compose ➡](10-docker-advanced-compose.md)

**Level:** Intermediate · **সময়:** ৩ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 9.1 Container কী? (শিপিং কন্টেইনারের গল্প)

১৯৫০-এর আগে জাহাজে মাল তোলা ছিল বিশৃঙ্খল: চালের বস্তা, গাড়ি, ফার্নিচার সব আলাদাভাবে। তারপর এলো **standard শিপিং কন্টেইনার**। ভেতরে যা-ই থাকুক, বাইরে থেকে সব এক মাপের বাক্স। যেকোনো জাহাজ, ট্রাক, ক্রেন সেটা সামলাতে পারে।

**Docker container** ঠিক তাই, software-এর জন্য। আপনার app + তার সব dependency (Python version, library, config) একটা বাক্সে ভরা। এই বাক্স আপনার laptop, test server, AWS, Kubernetes **সবখানে হুবহু একইভাবে চলবে**। "আমার machine-এ তো চলছিল" সমস্যার চিরস্থায়ী সমাধান।

### Container vs Virtual Machine

```
   Virtual Machine                     Container
┌───────┐ ┌───────┐               ┌───────┐ ┌───────┐ ┌───────┐
│ App A │ │ App B │               │ App A │ │ App B │ │ App C │
│ Libs  │ │ Libs  │               │ Libs  │ │ Libs  │ │ Libs  │
│Guest OS│ │Guest OS│              └───────┘ └───────┘ └───────┘
└───────┘ └───────┘               ┌──────────────────────────┐
┌──────────────────┐              │   Container runtime       │
│   Hypervisor      │              ├──────────────────────────┤
├──────────────────┤              │   Host OS (Linux kernel)  │
│   Host OS/Hardware│              └──────────────────────────┘
└──────────────────┘
```

| | VM | Container |
|---|---|---|
| ভেতরে | পুরো OS | শুধু app ও library (host-এর kernel ভাগাভাগি) |
| আকার | GB | MB |
| চালু হতে | মিনিট | সেকেন্ড |
| এক server-এ কয়টা | ১০–২০ | শত শত |
| Isolation | খুব শক্ত | ভালো (কিন্তু VM-এর চেয়ে কম) |

উপমা: VM = আলাদা আলাদা বাড়ি (নিজস্ব ভিত, পানি, বিদ্যুৎ)। Container = একই বিল্ডিংয়ের আলাদা ফ্ল্যাট (ভিত ও লাইন ভাগাভাগি, কিন্তু দরজা আলাদা)।

💡 ভেতরের প্রযুক্তি: Linux kernel-এর **namespaces** (প্রতিটি container নিজের process, network, filesystem দেখে) ও **cgroups** (CPU/memory সীমা)। Docker এগুলোকে সহজ বানিয়েছে।

---

## 9.2 মূল তিনটি ধারণা

| ধারণা | উপমা | মানে |
|---|---|---|
| **Image** | রেসিপি / ছাঁচ | Read-only template: OS-এর অংশ + app + config |
| **Container** | রান্না করা খাবার / ছাঁচ থেকে বানানো জিনিস | Image থেকে চালানো একটা জীবন্ত instance |
| **Registry** | রেসিপির লাইব্রেরি | Image রাখার জায়গা: Docker Hub, GitHub Container Registry (ghcr.io), AWS ECR |

একটা image থেকে ১০০টা container চালানো যায়, ঠিক যেমন এক রেসিপি থেকে ১০০ প্লেট খাবার।

---

## 9.3 Install

**Ubuntu (Docker Engine):**

```bash
curl -fsSL https://get.docker.com -o get-docker.sh   # Docker-এর অফিসিয়াল install script
sudo sh get-docker.sh
sudo usermod -aG docker $USER      # প্রতিবার sudo না লিখতে
newgrp docker                      # group এখনই কার্যকর (বা logout/login)
docker version
docker run hello-world             # সব ঠিক থাকলে "Hello from Docker!"
```

⚠️ `docker` group-এ থাকা মানে কার্যত root ক্ষমতা। Production server-এ এটা কাকে দিচ্ছেন সাবধান।

**Windows/macOS:** **Docker Desktop** install করুন (Windows-এ WSL2 backend বেছে নিন)। তারপর PowerShell বা WSL terminal-এ একই `docker` command চলবে।

💡 বিকল্প: **Podman** (daemon ছাড়া, root ছাড়া চলে, command প্রায় হুবহু একই: `podman run ...`)। Red Hat জগতে জনপ্রিয়।

---

## 9.4 প্রথম container চালানো

```bash
docker run -d --name web -p 8080:80 nginx:1.27
```

| অংশ | মানে |
|---|---|
| `docker run` | Image থেকে নতুন container বানাও ও চালাও (image না থাকলে নিজে download করবে) |
| `-d` | detached: background-এ চালাও |
| `--name web` | Container-এর নাম (নাহলে Docker একটা মজার নাম দেবে) |
| `-p 8080:80` | **Port mapping**: host-এর 8080 → container-এর 80 |
| `nginx:1.27` | Image-এর নাম:tag (version) |

```bash
curl localhost:8080          # Nginx-এর welcome page!
```

**Port mapping উপমা:** Container একটা বন্ধ ঘর। `-p 8080:80` মানে বাইরের দেয়ালে 8080 নম্বর জানালা কেটে ভেতরের 80 নম্বর দরজার সাথে একটা পাইপ লাগানো।

---

## 9.5 Container সামলানোর command

```bash
docker ps                     # চলমান container
docker ps -a                  # বন্ধগুলোসহ সব
docker logs web               # container-এর output (stdout/stderr)
docker logs -f --tail 50 web  # শেষ ৫০ লাইন, তারপর follow
docker exec -it web bash      # চলমান container-এর ভেতরে shell (alpine-এ bash নেই, sh দিন)
docker exec web nginx -t      # ভেতরে একটা command চালাও
docker stop web               # ভদ্রভাবে বন্ধ (SIGTERM, ১০ সেকেন্ড পরে SIGKILL)
docker start web              # আবার চালু
docker restart web
docker rm web                 # মুছে ফেলো (আগে stop করতে হবে, বা rm -f)
docker inspect web            # সব বিস্তারিত JSON-এ (IP, mount, env)
docker stats                  # জীবন্ত CPU/memory ব্যবহার
docker top web                # ভেতরের process
docker cp web:/etc/nginx/nginx.conf ./   # container থেকে file বাইরে copy
```

`exec -it`: `-i` = interactive (keyboard input খোলা রাখো), `-t` = terminal দাও।

### Image সামলানো

```bash
docker images                 # local-এ যত image
docker pull redis:7           # download (চালায় না)
docker rmi nginx:1.27         # image মুছো
docker image prune            # ব্যবহার হচ্ছে না এমন image মুছো
docker system df              # Docker কত disk নিচ্ছে
docker system prune -a        # ⚠️ সব বন্ধ container, অব্যবহৃত image, network মুছে ফেলো
```

### Tag সম্পর্কে সতর্কতা

`nginx` লিখলে আসলে `nginx:latest` আসে। ⚠️ **Production-এ কখনো `latest` ব্যবহার করবেন না।** আজ এক version, কাল আরেক, হঠাৎ কিছু ভেঙে যাবে আর কেন বুঝবেন না। সবসময় নির্দিষ্ট version দিন: `nginx:1.27.3`, `python:3.12-slim`।

---

## 9.6 Environment variable ও container-এর ভেতরে config

```bash
docker run -d --name db \
  -e POSTGRES_PASSWORD=secret123 \
  -e POSTGRES_DB=shop \
  -p 5432:5432 \
  postgres:16
```

`-e KEY=VALUE` = container-এর ভেতরে environment variable। প্রায় সব অফিসিয়াল image (postgres, mysql, redis) এভাবেই configure হয়। কোন variable লাগে, Docker Hub-এ image-এর পাতায় লেখা থাকে।

`\` = লাইন ভেঙে পরের লাইনে চালিয়ে যাও (লম্বা command পড়তে সহজ)।

---

## 9.7 Volume: data হারাবেন না

**মৌলিক সত্য:** Container মুছলে তার ভেতরের সব data মুছে যায়। Database-এর জন্য এটা বিপর্যয়। সমাধান: **volume**।

```bash
docker volume create pgdata
docker run -d --name db \
  -e POSTGRES_PASSWORD=secret123 \
  -v pgdata:/var/lib/postgresql/data \
  postgres:16
```

`-v pgdata:/var/lib/postgresql/data` = Docker-পরিচালিত `pgdata` volume-কে container-এর data folder-এ লাগাও। এখন `docker rm -f db` করে নতুন container চালালেও data থাকবে।

### দুই ধরনের mount

| ধরন | উদাহরণ | কখন |
|---|---|---|
| **Named volume** | `-v pgdata:/var/lib/postgresql/data` | Database, স্থায়ী data (Docker সামলায়) |
| **Bind mount** | `-v $(pwd)/site:/usr/share/nginx/html` | Development: host-এর folder সরাসরি container-এ, file বদলালেই দেখা যায় |

```bash
mkdir site && echo "<h1>Bind mount কাজ করছে</h1>" > site/index.html
docker run -d -p 8081:80 -v "$(pwd)/site:/usr/share/nginx/html:ro" nginx:1.27
curl localhost:8081
```

`:ro` = read-only, container বদলাতে পারবে না। Windows PowerShell-এ `$(pwd)` এর বদলে `${PWD}`।

```bash
docker volume ls
docker volume inspect pgdata
docker volume rm pgdata
```

---

## 9.8 Docker network: container একে অপরকে কীভাবে খোঁজে

```bash
docker network create shopnet
docker run -d --name db --network shopnet -e POSTGRES_PASSWORD=secret postgres:16
docker run -it --rm --network shopnet postgres:16 psql -h db -U postgres
```

একই custom network-এ থাকলে container-রা একে অপরকে **নাম দিয়ে** খুঁজে পায় (`-h db`)। Docker নিজের একটা DNS চালায়।

`--rm` = কাজ শেষে container নিজে মুছে যাবে (এককালীন কাজে দারুণ)।

| Network driver | কাজ |
|---|---|
| `bridge` (default) | একই host-এ container-দের নিজস্ব private network |
| `host` | Container সরাসরি host-এর network ব্যবহার করে (port mapping লাগে না) |
| `none` | কোনো network নেই |

---

## 9.9 Container-এর জীবনচক্র

```
 docker create   docker start        docker stop       docker rm
 ────────────▶ Created ──────▶ Running ──────▶ Exited ──────▶ (মুছে গেল)
                               │    ▲
                  docker pause ▼    │ docker unpause
                               Paused
```

💡 **একটা container একটা প্রধান process চালায়।** সেই process শেষ হলে container-ও থেমে যায়। তাই `docker run ubuntu` সাথে সাথে exit করে (চালানোর মতো কোনো লম্বা process নেই)। `docker run -it ubuntu bash` দিলে ততক্ষণ চলবে যতক্ষণ bash খোলা।

### Restart policy

```bash
docker run -d --restart unless-stopped --name web nginx:1.27
```

| Policy | কাজ |
|---|---|
| `no` | কখনো না (default) |
| `on-failure` | Error দিয়ে থামলে |
| `always` | সবসময় (Docker restart হলেও) |
| `unless-stopped` | সবসময়, যদি না আপনি নিজে stop করেন |

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] Container ও VM-এর পার্থক্য উপমা দিয়ে বলতে
- [ ] Image, container ও registry-র সম্পর্ক বলতে
- [ ] `-d`, `--name`, `-p`, `-e`, `-v`, `--network` দিয়ে container চালাতে
- [ ] `logs`, `exec`, `inspect`, `stats` দিয়ে container-এর ভেতরে দেখতে
- [ ] Volume দিয়ে data স্থায়ী রাখতে
- [ ] কেন `latest` tag production-এ বিপজ্জনক ব্যাখ্যা করতে

## 🧪 Practice

1. `nginx:1.27` চালিয়ে bind mount দিয়ে নিজের HTML দেখান। Host-এ file বদলে refresh করুন।
2. `postgres:16` volume সহ চালান, `docker exec -it db psql -U postgres` দিয়ে ঢুকে `CREATE TABLE t(id int); INSERT INTO t VALUES (1);` করুন। Container মুছে একই volume দিয়ে নতুন চালান, data আছে কিনা দেখুন।
3. `shopnet` network বানিয়ে একটা `redis:7` ও একটা `redis:7` client container চালান, `redis-cli -h <name> ping` দিয়ে `PONG` পান।
4. `docker stats` চালু রেখে অন্য terminal থেকে container-এ লোড দিন। পরিবর্তন দেখুন।
5. শেষে `docker system df` দেখে `docker system prune` দিয়ে পরিষ্কার করুন।

---

[⬅ পূর্ববর্তী: Nginx](08-nginx-web-servers.md) | [Course home](README.md) | [পরবর্তী: Docker Advanced ও Compose ➡](10-docker-advanced-compose.md)
