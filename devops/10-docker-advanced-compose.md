# Module 10: Dockerfile, Image তৈরি ও Docker Compose

[⬅ পূর্ববর্তী: Docker Basics](09-docker-basics.md) | [Course home](README.md) | [পরবর্তী: CI/CD ও GitHub Actions ➡](11-cicd-github-actions.md)

**Level:** Intermediate · **সময়:** ৩.৫ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 10.1 Dockerfile: নিজের image-এর রেসিপি

এতদিন অন্যের বানানো image (nginx, postgres) চালিয়েছেন। এবার নিজের app-এর image বানাবেন। রেসিপিটা লেখা হয় **`Dockerfile`** নামের file-এ।

### নমুনা app (Python Flask)

```bash
mkdir ~/shop-api && cd ~/shop-api
```

`app.py`:
```python
from flask import Flask, jsonify
import os, socket

app = Flask(__name__)

@app.get("/")
def home():
    return jsonify(message="Hello from shop-api", host=socket.gethostname(),
                   env=os.getenv("APP_ENV", "dev"))

@app.get("/health")
def health():
    return jsonify(status="ok")
```

`requirements.txt`:
```
flask==3.1.*
gunicorn==23.*
```

### প্রথম Dockerfile

```dockerfile
FROM python:3.12-slim              # ভিত্তি image: হালকা Python
WORKDIR /app                        # container-এর ভেতরে কাজের folder (cd /app)
COPY requirements.txt .             # প্রথমে শুধু dependency তালিকা copy
RUN pip install --no-cache-dir -r requirements.txt   # build-এর সময় চালাও
COPY . .                            # তারপর বাকি code
ENV APP_ENV=production              # default environment variable
EXPOSE 8000                         # documentation: app এই port-এ শোনে
CMD ["gunicorn", "-b", "0.0.0.0:8000", "app:app"]    # container চালু হলে এটা চলবে
```

### Build ও run

```bash
docker build -t shop-api:1.0 .          # -t = নাম:tag, . = build context (এই folder)
docker images | grep shop-api
docker run -d --name api -p 8000:8000 shop-api:1.0
curl localhost:8000
```

⚠️ App-কে `0.0.0.0`-এ শুনতে হবে, `127.0.0.1`-এ না। নাহলে container-এর বাইরে থেকে পৌঁছানো যাবে না (Module 05-এর সেই শিক্ষা!)।

---

## 10.2 Dockerfile instruction গুলোর অর্থ

| Instruction | কাজ | উদাহরণ |
|---|---|---|
| `FROM` | কোন image-এর উপর বানাবে | `FROM node:22-alpine` |
| `WORKDIR` | কাজের folder সেট (না থাকলে বানায়) | `WORKDIR /app` |
| `COPY` | Host থেকে image-এ file | `COPY src/ ./src/` |
| `ADD` | COPY-এর মতো, কিন্তু URL ও tar খোলে (সাধারণত COPY-ই ব্যবহার করুন) | |
| `RUN` | **Build-এর সময়** command চালাও | `RUN apt-get update && apt-get install -y curl` |
| `ENV` | Environment variable | `ENV PORT=8000` |
| `ARG` | Build-এর সময়ের variable | `ARG VERSION=1.0` → `docker build --build-arg VERSION=2.0` |
| `EXPOSE` | কোন port ব্যবহার হয় (শুধু তথ্য) | `EXPOSE 8000` |
| `USER` | কোন user হিসেবে চলবে | `USER appuser` |
| `CMD` | Container **চালু হলে** default command (override করা যায়) | `CMD ["python", "app.py"]` |
| `ENTRYPOINT` | স্থির command, CMD তার argument হয় | `ENTRYPOINT ["python"]` |
| `HEALTHCHECK` | Container সুস্থ কিনা পরীক্ষা | নিচে দেখুন |

💡 **`RUN` vs `CMD`:** RUN = রান্নার সময় (image বানাতে)। CMD = পরিবেশনের সময় (container চালু হলে)।

---

## 10.3 Layer ও cache: build দ্রুত করার রহস্য

প্রতিটি instruction একটা **layer** বানায়, আর Docker layer গুলো **cache** করে। কোনো layer বদলালে **তার পরের সব layer** আবার বানাতে হয়।

এজন্যই আমরা আগে শুধু `requirements.txt` copy করে install করেছি, তারপর বাকি code। Code বদলালে (প্রতিদিন হয়) pip install-এর layer cache থেকে আসে। Dependency install ৩ মিনিট লাগলে, এই একটা কৌশল প্রতিটি build-এ ৩ মিনিট বাঁচায়।

```dockerfile
# ❌ খারাপ: যেকোনো code বদলালেই আবার সব install
COPY . .
RUN pip install -r requirements.txt

# ✅ ভালো: কম বদলায় এমন জিনিস আগে
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
```

**নিয়ম:** কম বদলায় এমন জিনিস উপরে, বেশি বদলায় এমন জিনিস নিচে।

### `.dockerignore`

Build context থেকে অপ্রয়োজনীয় জিনিস বাদ দিন (build দ্রুত হবে, secret image-এ ঢুকবে না):

```
.git
.venv
__pycache__
*.log
.env
node_modules
```

---

## 10.4 Multi-stage build: ছোট ও নিরাপদ image

Compile করা ভাষায় (Go, Java, Node build, React) build-এর জন্য বড় tool লাগে, কিন্তু চালাতে লাগে না। Multi-stage-এ প্রথম stage-এ build, দ্বিতীয় stage-এ শুধু ফলাফল copy।

**উদাহরণ: Go app** (`main.go` সহ folder):

```dockerfile
# ---- Stage 1: build ----
FROM golang:1.23 AS builder
WORKDIR /src
COPY go.mod ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o /out/server .

# ---- Stage 2: run ----
FROM gcr.io/distroless/static-debian12     # প্রায় কিছুই নেই: shell নেই, package manager নেই
COPY --from=builder /out/server /server
USER nonroot
ENTRYPOINT ["/server"]
```

ফলাফল: ~৮০০ MB-এর বদলে ~১০ MB image। কম আকার = দ্রুত download, কম দুর্বলতা।

**উদাহরণ: React frontend + Nginx**:

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:1.27-alpine
COPY --from=build /app/dist /usr/share/nginx/html
```

---

## 10.5 Production মানের Dockerfile চেকলিস্ট

```dockerfile
FROM python:3.12-slim

# ১. Root হিসেবে চালাবেন না
RUN useradd --create-home --uid 10001 appuser
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY --chown=appuser:appuser . .
USER appuser

# ২. Health check
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')" || exit 1

EXPOSE 8000
# ৩. exec form (["..."]) ব্যবহার করুন, যাতে stop signal সঠিকভাবে app-এ পৌঁছায়
CMD ["gunicorn", "-b", "0.0.0.0:8000", "-w", "2", "app:app"]
```

| নিয়ম | কেন |
|---|---|
| নির্দিষ্ট base image tag (`3.12-slim`, `latest` না) | Reproducible build |
| ছোট base (`slim`, `alpine`, `distroless`) | কম আকার, কম দুর্বলতা |
| Non-root `USER` | Container ভাঙলেও attacker root পাবে না |
| একটা `RUN`-এ `apt-get update && install && clean` | Layer ছোট |
| Secret কখনো `ENV`/`COPY` দিয়ে image-এ না | Image-এর history থেকে বের করা যায় (`docker history`) |
| `.dockerignore` | Build দ্রুত, `.env` বাইরে |
| `HEALTHCHECK` | Orchestrator জানবে app সত্যিই সুস্থ কিনা |

```bash
docker history shop-api:1.0     # প্রতিটি layer ও তার আকার
docker image inspect shop-api:1.0 --format '{{.Size}}'
```

💡 **Lint করুন:** `docker run --rm -i hadolint/hadolint < Dockerfile`। Hadolint ভুল অভ্যাস ধরে দেয়।

---

## 10.6 Registry-তে push করা

```bash
# Docker Hub
docker login
docker tag shop-api:1.0 <your-dockerhub-user>/shop-api:1.0
docker push <your-dockerhub-user>/shop-api:1.0

# GitHub Container Registry (ghcr.io) – token লাগে (write:packages scope)
echo $GITHUB_TOKEN | docker login ghcr.io -u <github-user> --password-stdin
docker tag shop-api:1.0 ghcr.io/<github-user>/shop-api:1.0
docker push ghcr.io/<github-user>/shop-api:1.0
```

Image-এর পূর্ণ নাম: `registry/namespace/name:tag`। Registry না লিখলে Docker Hub ধরে নেয়।

`--password-stdin` = password command line-এ না লিখে pipe দিয়ে দাও (history-তে থাকবে না)।

---

## 10.7 Docker Compose: অনেক container একসাথে

বাস্তব app-এ থাকে web + API + database + cache। প্রতিটির জন্য লম্বা `docker run` লেখা ঝামেলা। **Compose** দিয়ে সব একটা YAML file-এ।

`compose.yaml`:

```yaml
services:
  api:
    build: .                          # এই folder-এর Dockerfile থেকে build
    image: shop-api:dev
    ports:
      - "8000:8000"
    environment:
      APP_ENV: development
      DATABASE_URL: postgresql://shop:shoppass@db:5432/shop   # 'db' = service-এর নাম = hostname
      REDIS_URL: redis://cache:6379
    depends_on:
      db:
        condition: service_healthy     # db সুস্থ হলে তবেই api চালু
    restart: unless-stopped

  db:
    image: postgres:16
    environment:
      POSTGRES_USER: shop
      POSTGRES_PASSWORD: shoppass
      POSTGRES_DB: shop
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U shop"]
      interval: 5s
      retries: 10

  cache:
    image: redis:7-alpine

  web:
    image: nginx:1.27-alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - api

volumes:
  pgdata:
```

Compose নিজে একটা network বানায়, তাই সব service একে অপরকে নাম দিয়ে খুঁজে পায় (`db`, `cache`, `api`)।

### Compose command

```bash
docker compose up -d              # সব build ও চালু (background-এ)
docker compose ps                 # অবস্থা
docker compose logs -f api        # একটা service-এর log
docker compose exec db psql -U shop   # service-এর ভেতরে command
docker compose up -d --build      # code বদলানোর পর আবার build করে চালাও
docker compose restart api
docker compose down               # সব থামাও ও container মুছো (volume থাকে)
docker compose down -v            # ⚠️ volume-ও মুছো (database data যাবে!)
docker compose config             # সব variable বসিয়ে চূড়ান্ত config দেখাও (debug)
```

💡 নতুন version-এ command হলো `docker compose` (space দিয়ে)। পুরনো `docker-compose` (hyphen) আর ব্যবহার করবেন না।

### Secret `.env` file-এ রাখুন

`.env` (Git-এ না!):
```
POSTGRES_PASSWORD=shoppass
```
`compose.yaml`-এ: `POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}`। Compose নিজে `.env` পড়ে।

### Override file দিয়ে dev vs prod

`compose.override.yaml` (development-এ নিজে নিজে যুক্ত হয়): code-এর bind mount, debug mode। Production-এ: `docker compose -f compose.yaml -f compose.prod.yaml up -d`।

---

## 10.8 Debugging চেকলিস্ট

| সমস্যা | কী করবেন |
|---|---|
| Container চালু হয়েই থেমে যায় | `docker logs <name>`, `docker ps -a`-এ exit code দেখুন (137 = memory শেষ/kill, 1 = app error) |
| Port-এ পৌঁছানো যায় না | App `0.0.0.0`-এ শুনছে? `-p` ঠিক? |
| "Connection refused" db-তে | Hostname `localhost` না, service-এর নাম (`db`) ব্যবহার করুন |
| Build ধীর | Layer ক্রম ঠিক করুন, `.dockerignore` |
| Image বিশাল | Multi-stage, slim base |
| ভেতরে কী আছে দেখতে | `docker run -it --rm --entrypoint sh shop-api:1.0` |

⚠️ Container-এর ভেতরে `localhost` মানে **সেই container নিজে**, আপনার laptop না। এটা নতুনদের সবচেয়ে বড় বিভ্রান্তি।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] Dockerfile লিখে নিজের app-এর image build করতে
- [ ] `RUN`, `CMD`, `ENTRYPOINT`, `COPY`, `ARG` এর পার্থক্য বলতে
- [ ] Layer cache কাজে লাগিয়ে build দ্রুত করতে
- [ ] Multi-stage build দিয়ে ছোট image বানাতে
- [ ] Non-root user, healthcheck সহ production মানের Dockerfile লিখতে
- [ ] Docker Hub/ghcr.io-তে push করতে
- [ ] Compose দিয়ে API + DB + cache + Nginx একসাথে চালাতে

## 🧪 Practice

1. `shop-api` build করে চালান। Code-এ message বদলে আবার build করুন, খেয়াল করুন pip layer `CACHED` দেখাচ্ছে।
2. Dockerfile-এ non-root user ও healthcheck যোগ করুন। `docker ps`-এ `(healthy)` দেখুন।
3. উপরের পূর্ণ `compose.yaml` চালান (`nginx.conf`-এ `proxy_pass http://api:8000;` দিয়ে)। `curl localhost` করে API-র উত্তর পান।
4. `docker compose up -d --scale api=3` চালিয়ে কয়েকবার curl করুন, `host` মান বদলাচ্ছে কিনা দেখুন (port mapping সরাতে হবে, শুধু Nginx-এর মাধ্যমে)।
5. Image ghcr.io-তে push করুন।
6. `hadolint` দিয়ে Dockerfile পরীক্ষা করে সব warning ঠিক করুন।

---

[⬅ পূর্ববর্তী: Docker Basics](09-docker-basics.md) | [Course home](README.md) | [পরবর্তী: CI/CD ও GitHub Actions ➡](11-cicd-github-actions.md)
