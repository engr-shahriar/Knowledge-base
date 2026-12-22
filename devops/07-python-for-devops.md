# Module 07: DevOps-এর জন্য Python

[⬅ পূর্ববর্তী: Git](06-git-for-devops.md) | [Course home](README.md) | [পরবর্তী: Nginx ও Web Server ➡](08-nginx-web-servers.md)

**Level:** Beginner → Intermediate · **সময়:** ৩ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 7.1 Bash থাকতে Python কেন?

Bash ছোট কাজে দারুণ (১০–৫০ লাইন)। কিন্তু যখন দরকার হয় JSON পড়া, API call, জটিল logic, error handling, test, তখন Bash জট পাকিয়ে যায়। তখন **Python**।

| কাজ | ভালো পছন্দ |
|---|---|
| কয়েকটা command পরপর চালানো | Bash |
| Log থেকে দ্রুত কিছু খোঁজা | Bash (`grep`, `awk`) |
| Cloud API (AWS) দিয়ে resource খোঁজা/বানানো | Python (`boto3`) |
| JSON/YAML পড়া ও বদলানো | Python |
| Slack/Teams-এ alert পাঠানো | Python (`requests`) |
| ২০০ লাইনের বেশি যেকোনো automation | Python |

💡 Go-ও DevOps-এ জনপ্রিয় (Docker, Kubernetes, Terraform সব Go-তে লেখা)। কিন্তু শুরু করার জন্য Python সহজ ও যথেষ্ট।

---

## 7.2 Setup: Python ও virtual environment

```bash
python3 --version                    # Ubuntu-তে আগে থেকেই থাকে
sudo apt install python3-venv python3-pip
mkdir ~/pyops && cd ~/pyops
python3 -m venv .venv                # .venv নামে আলাদা পরিবেশ বানাও
source .venv/bin/activate            # চালু করো (prompt-এ (.venv) দেখাবে)
pip install requests pyyaml boto3    # শুধু এই project-এ install হবে
pip freeze > requirements.txt        # কোন package কোন version, লিখে রাখো
deactivate                           # বন্ধ
```

Windows PowerShell-এ: `py -m venv .venv` তারপর `.venv\Scripts\Activate.ps1`।

**Virtual environment কেন?** উপমা: প্রতিটি project-এর আলাদা রান্নাঘর। এক project-এ `requests 2.31` আর অন্যটায় `2.20` লাগলে ঝগড়া হবে না। আর `requirements.txt` থেকে অন্য কেউ `pip install -r requirements.txt` দিয়ে হুবহু একই পরিবেশ বানাতে পারবে।

💡 আধুনিক বিকল্প: **`uv`** নামের অনেক দ্রুত tool (`uv venv`, `uv pip install`)। একই ধারণা।

---

## 7.3 Python-এর দ্রুত মূল কথা (DevOps যতটুকু লাগে)

```python
# variables.py
server = "web1"                 # string
port = 8080                     # integer
healthy = True                  # boolean
servers = ["web1", "web2", "db1"]                   # list
config = {"env": "prod", "replicas": 3}            # dictionary (key: value)

print(f"{server} চলছে port {port}-এ")             # f-string: {} এর ভেতরে variable

for s in servers:                                  # loop
    if s.startswith("web"):
        print(f"{s} একটা web server")

def is_port_valid(p: int) -> bool:                 # function
    return 1 <= p <= 65535

print(config["replicas"])                          # dictionary থেকে মান: 3
print(config.get("region", "us-east-1"))           # না থাকলে default
```

### Error সামলানো

```python
try:
    with open("/etc/myapp/config.yaml") as f:      # with = শেষে file নিজে বন্ধ হবে
        data = f.read()
except FileNotFoundError:
    print("Config file নেই!")
    raise SystemExit(1)                            # exit code 1 দিয়ে বের হও (pipeline fail হবে)
```

---

## 7.4 OS command চালানো (`subprocess`)

```python
import subprocess

result = subprocess.run(
    ["df", "-h", "/"],            # command ও argument list হিসেবে (নিরাপদ)
    capture_output=True,          # output ধরে রাখো
    text=True,                    # byte না, string হিসেবে
    check=True,                   # command fail করলে exception
)
print(result.stdout)
```

⚠️ `shell=True` দিয়ে user-এর দেওয়া লেখা command-এ বসাবেন না। এতে **command injection** হতে পারে (কেউ `; rm -rf /` পাঠিয়ে দিল)।

---

## 7.5 File, JSON ও YAML

DevOps-এর প্রায় সব config হলো **YAML** (Kubernetes, Ansible, GitHub Actions, Docker Compose) অথবা **JSON** (API, Terraform output)।

```python
import json, yaml               # pip install pyyaml

# YAML পড়া
with open("deploy.yaml") as f:
    cfg = yaml.safe_load(f)     # safe_load: অজানা code চালায় না
print(cfg["spec"]["replicas"])

# পরিবর্তন করে লেখা
cfg["spec"]["replicas"] = 5
with open("deploy.yaml", "w") as f:
    yaml.safe_dump(cfg, f, sort_keys=False)

# JSON
data = json.loads('{"status": "ok", "uptime": 3600}')
print(json.dumps(data, indent=2))   # সুন্দর করে ছাপো
```

### YAML-এর নিয়ম (খুব জরুরি, পুরো course জুড়ে লাগবে)

```yaml
app: myshop                  # key: value (: এর পরে space বাধ্যতামূলক)
replicas: 3                  # সংখ্যা
debug: false                 # boolean
ports:                       # list: প্রতিটি "- " দিয়ে
  - 80
  - 443
database:                    # nested (ভেতরের) object: indentation দিয়ে
  host: db.internal
  port: 5432
message: |                   # | = একাধিক লাইনের লেখা, যেমন আছে তেমন
  Line one
  Line two
```

⚠️ YAML-এ **Tab নিষিদ্ধ**, শুধু space (সাধারণত ২টা)। একটা ভুল space পুরো Kubernetes deploy ভেঙে দিতে পারে। VS Code-এ YAML extension ব্যবহার করুন।

---

## 7.6 HTTP API ও health check (`requests`)

```python
# healthcheck.py
import sys
import requests

URLS = [
    "https://example.com",
    "https://api.github.com",
    "https://httpbin.org/status/503",
]

failed = 0
for url in URLS:
    try:
        r = requests.get(url, timeout=5)              # timeout সবসময় দিন!
        status = "✅" if r.ok else "❌"                 # r.ok = status 200-399
        print(f"{status} {r.status_code} {r.elapsed.total_seconds():.2f}s {url}")
        if not r.ok:
            failed += 1
    except requests.RequestException as e:
        print(f"❌ ERROR {url}: {e}")
        failed += 1

sys.exit(1 if failed else 0)                          # কোনোটা fail করলে exit 1
```

### Slack-এ alert পাঠানো

Slack-এ একটা **Incoming Webhook** URL বানান (Slack App settings থেকে), তারপর:

```python
import os, requests

webhook = os.environ["SLACK_WEBHOOK_URL"]             # secret code-এ না, environment থেকে
requests.post(webhook, json={"text": "🔴 web1-এ disk 92% ভরা!"}, timeout=5)
```

💡 Secret (webhook, password) সবসময় **environment variable** থেকে নিন: `os.environ["X"]` বা `os.getenv("X", "default")`।

---

## 7.7 AWS automation (`boto3`): একটা ঝলক

`boto3` হলো AWS-এর Python SDK। Module 13-এ AWS শিখবেন, এখানে শুধু স্বাদ:

```python
import boto3

ec2 = boto3.client("ec2", region_name="ap-southeast-1")

# সব চলমান server-এর তালিকা
resp = ec2.describe_instances(
    Filters=[{"Name": "instance-state-name", "Values": ["running"]}]
)
for res in resp["Reservations"]:
    for inst in res["Instances"]:
        name = next((t["Value"] for t in inst.get("Tags", []) if t["Key"] == "Name"), "-")
        print(inst["InstanceId"], inst["InstanceType"], name)
```

**বাস্তব ব্যবহার:** প্রতি শুক্রবার রাতে `Environment=dev` tag-ওয়ালা সব server বন্ধ করে সোমবার সকালে চালু করা। এতে cloud খরচ প্রায় ৩০% কমে।

---

## 7.8 সম্পূর্ণ উদাহরণ: Log analyzer CLI

```python
#!/usr/bin/env python3
"""access log থেকে status code ও শীর্ষ IP-এর রিপোর্ট।
ব্যবহার: python3 loganalyzer.py access.log --top 5
"""
import argparse
from collections import Counter

def main():
    p = argparse.ArgumentParser(description="Nginx access log analyzer")
    p.add_argument("logfile")
    p.add_argument("--top", type=int, default=5, help="কয়টা শীর্ষ IP দেখাবে")
    args = p.parse_args()

    ips, codes = Counter(), Counter()
    with open(args.logfile) as f:
        for line in f:
            parts = line.split()
            if len(parts) < 3:
                continue
            ips[parts[0]] += 1
            codes[parts[-1]] += 1

    print("Status codes:")
    for code, n in sorted(codes.items()):
        print(f"  {code}: {n}")
    print(f"Top {args.top} IP:")
    for ip, n in ips.most_common(args.top):
        print(f"  {ip:<16} {n}")

if __name__ == "__main__":
    main()
```

| নতুন জিনিস | কাজ |
|---|---|
| `argparse` | Command-line option (`--top 5`, `--help`) স্বয়ংক্রিয়ভাবে |
| `Counter` | গোনার জন্য বিশেষ dictionary, `most_common()` সহ |
| `if __name__ == "__main__"` | File সরাসরি চালালেই `main()` চলবে, import করলে না |

Module 02-এর practice-এ বানানো `access.log` দিয়ে চালিয়ে দেখুন: `python3 loganalyzer.py ~/lab/logs/access.log --top 3`।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] কখন Bash আর কখন Python ব্যবহার করবেন ঠিক করতে
- [ ] Virtual environment বানিয়ে `requirements.txt` দিয়ে package সামলাতে
- [ ] `subprocess` দিয়ে নিরাপদে OS command চালাতে
- [ ] YAML-এর নিয়ম মেনে লিখতে ও Python দিয়ে পড়তে/বদলাতে
- [ ] `requests` দিয়ে health check ও Slack alert পাঠাতে
- [ ] `argparse` দিয়ে একটা ছোট CLI tool বানাতে

## 🧪 Practice

1. `healthcheck.py` চালান, তারপর URL তালিকা একটা `urls.yaml` file থেকে পড়ার মতো করে বদলান।
2. একটা script লিখুন যা `/` partition-এর ব্যবহার (`shutil.disk_usage("/")`) দেখে ৮০%-এর বেশি হলে exit code 1 দেয়।
3. একটা `deploy.yaml` বানিয়ে script দিয়ে `replicas` ৩ থেকে ৫ করুন আর `image` tag বদলান।
4. চ্যালেঞ্জ: free Slack workspace বানিয়ে webhook দিয়ে health check fail হলে Slack-এ বার্তা পাঠান।
5. সব script `devops-lab` repo-তে `python/` folder-এ commit করুন।

---

[⬅ পূর্ববর্তী: Git](06-git-for-devops.md) | [Course home](README.md) | [পরবর্তী: Nginx ও Web Server ➡](08-nginx-web-servers.md)
