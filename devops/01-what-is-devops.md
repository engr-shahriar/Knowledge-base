# Module 01: DevOps কী? (সহজ ভাষায় পুরো ছবি)

[Course home](README.md) | [পরবর্তী: Linux-এর মূল কথা ➡](02-linux-basics.md)

**Level:** Beginner · **সময়:** ১ ঘণ্টা · **Hands-on:** না (শুধু ধারণা)

---

## 1.1 একটি গল্প দিয়ে শুরু করি

ধরুন একটি রেস্টুরেন্ট আছে। রান্নাঘরে **রাঁধুনিরা** (Developers) নতুন নতুন রান্না বানান। আর সামনে **ওয়েটার ও ম্যানেজাররা** (Operations) খাবার পরিবেশন করেন, টেবিল সামলান, বিদ্যুৎ চলে গেলে জেনারেটর চালান।

পুরনো দিনে এই দুই দলের মধ্যে একটা দেয়াল ছিল:

- রাঁধুনি: "আমার রান্না তো ঠিক আছে, আমার চুলায় তো ভালোই হয়েছিল!"
- ওয়েটার: "কিন্তু টেবিলে পৌঁছাতে পৌঁছাতে ঠান্ডা হয়ে যায়, প্লেটও ভেঙে যায়!"

Software জগতেও ঠিক এমনটাই হতো। Developer বলত **"আমার laptop-এ তো চলছে!"** (It works on my machine), আর Operations বলত "Server-এ তো চলছে না!" নতুন feature release হতো ৬ মাসে একবার, আর release-এর রাত মানেই সবার ঘুম হারাম।

**DevOps** হলো এই দেয়াল ভেঙে ফেলার নাম। **Dev** (Development) + **Ops** (Operations) = একসাথে কাজ, একই লক্ষ্য: **দ্রুত, নিরাপদে ও বারবার** ভালো software ব্যবহারকারীর কাছে পৌঁছে দেওয়া।

> 💡 **এক লাইনে:** DevOps হলো একটি **সংস্কৃতি (culture) + কিছু অভ্যাস (practices) + কিছু tool**, যা দিয়ে code লেখা থেকে শুরু করে production-এ চালানো পর্যন্ত পুরো পথটা automate ও মসৃণ করা হয়।

---

## 1.2 DevOps কোনো একটি tool নয়

নতুনরা প্রায়ই ভাবে "Docker শিখলেই DevOps"। ভুল। ২০ বছরের অভিজ্ঞতা থেকে বলছি, tool বদলায় (আমি নিজে CVS → SVN → Git, এবং bare-metal → VM → container → Kubernetes দেখেছি), কিন্তু **নীতিগুলো** বদলায় না।

### CALMS model (DevOps-এর পাঁচটি স্তম্ভ)

| অক্ষর | মানে | সহজ উদাহরণ |
|---|---|---|
| **C** - Culture | দোষারোপ নয়, দায়িত্ব ভাগাভাগি | Server down হলে "কে করেছে?" না জিজ্ঞেস করে "কেন হলো, কীভাবে আর হবে না?" |
| **A** - Automation | হাতে করা পুনরাবৃত্তিমূলক কাজ যন্ত্রকে দাও | প্রতিবার হাতে ১০টা command না চালিয়ে একটা pipeline বানানো |
| **L** - Lean | ছোট ছোট ধাপে কাজ, অপচয় কমানো | ৬ মাসে একটা বড় release না করে প্রতিদিন ছোট release |
| **M** - Measurement | সব কিছু মাপো | Deploy কতক্ষণ লাগে? কতবার fail হয়? |
| **S** - Sharing | জ্ঞান ভাগাভাগি | Documentation, runbook, একসাথে on-call |

---

## 1.3 DevOps Lifecycle (অসীম চক্র ∞)

DevOps-কে সাধারণত একটি ∞ (infinity) চিহ্ন দিয়ে দেখানো হয়, কারণ কাজটা কখনো শেষ হয় না, চক্রাকারে চলতে থাকে।

```
        PLAN ──▶ CODE ──▶ BUILD ──▶ TEST
         ▲                            │
         │          (Dev পাশ)          ▼
      MONITOR ◀── OPERATE ◀── DEPLOY ◀── RELEASE
                    (Ops পাশ)
```

| ধাপ | কী হয় | জনপ্রিয় tool (এই course-এ শিখবেন) |
|---|---|---|
| Plan | কী বানাব ঠিক করা | Jira, GitHub Issues/Projects |
| Code | Code লেখা ও version রাখা | Git, GitHub, VS Code |
| Build | Code থেকে চালানোর যোগ্য জিনিস বানানো | Docker, Maven, npm |
| Test | স্বয়ংক্রিয় পরীক্ষা | pytest, Jest, SonarQube |
| Release | Version দিয়ে প্যাকেট তৈরি | GitHub Releases, container registry |
| Deploy | Server-এ বসানো | GitHub Actions, Jenkins, Argo CD, Helm |
| Operate | Infrastructure চালানো | Linux, AWS, Terraform, Ansible, Kubernetes |
| Monitor | নজর রাখা, সমস্যা ধরা | Prometheus, Grafana, Loki, OpenTelemetry |

### বাস্তব উদাহরণ: একটা bug fix-এর যাত্রা

ধরুন একটি online দোকানের website-এ "Add to cart" button কাজ করছে না।

1. **Plan:** GitHub-এ একটা issue খোলা হলো: "Cart button broken"।
2. **Code:** Developer একটা branch বানিয়ে ৩ লাইন ঠিক করলেন, `git push` করলেন।
3. **Build + Test:** Push করার সাথে সাথে **CI pipeline** নিজে নিজে code build করল, ২০০টা test চালাল। সব সবুজ ✅।
4. **Release:** Pipeline একটা নতুন Docker image বানাল: `shop:1.4.2`।
5. **Deploy:** **CD** নিজে নিজে image-টা প্রথমে staging-এ, তারপর production Kubernetes-এ বসাল।
6. **Monitor:** Grafana dashboard-এ দেখা গেল cart-এর error rate ৫% থেকে ০%-এ নেমে এসেছে।

পুরো কাজটা হলো **১৫ মিনিটে**, কোনো মানুষ server-এ login না করেই। এটাই DevOps-এর জাদু।

---

## 1.4 গুরুত্বপূর্ণ শব্দগুলো (Glossary)

| Term | সহজ মানে |
|---|---|
| **CI** (Continuous Integration) | প্রত্যেকের code দিনে কয়েকবার main branch-এ মেলানো, আর প্রতিবার স্বয়ংক্রিয়ভাবে build + test |
| **CD** (Continuous Delivery) | প্রতিটি পাস করা change যেকোনো সময় production-এ পাঠানোর জন্য তৈরি থাকে (একটা button চাপলেই) |
| **CD** (Continuous Deployment) | Button-ও লাগে না, test পাস করলে নিজে নিজেই production-এ চলে যায় |
| **Pipeline** | Build → Test → Deploy ধাপগুলোর একটা স্বয়ংক্রিয় শিকল |
| **Infrastructure as Code (IaC)** | Server, network, database হাতে click করে না বানিয়ে code (file) লিখে বানানো |
| **Container** | একটা app ও তার সব dependency একসাথে একটা বাক্সে ভরা, যেটা যেকোনো জায়গায় একইভাবে চলে |
| **Orchestration** | শত শত container একসাথে সামলানো (Kubernetes) |
| **Observability** | System-এর ভেতরে কী হচ্ছে বাইরে থেকে বুঝতে পারা (metrics, logs, traces) |
| **Production (prod)** | আসল system, যেটা আসল ব্যবহারকারী ব্যবহার করে |
| **Staging** | Production-এর হুবহু একটা কপি, শেষ পরীক্ষার জন্য |
| **Rollback** | নতুন version-এ সমস্যা হলে আগের version-এ ফিরে যাওয়া |
| **Downtime** | System বন্ধ থাকার সময় |
| **SRE** | Site Reliability Engineering: Google-এর DevOps চালানোর পদ্ধতি |
| **GitOps** | Git-কে একমাত্র সত্যের উৎস ধরে infrastructure চালানো |

---

## 1.5 DevOps কতটা ভালো হচ্ছে, কীভাবে মাপবেন? (DORA metrics)

Google-এর DORA গবেষণা দল হাজার হাজার কোম্পানি দেখে চারটি মাপকাঠি বের করেছে। Interview-তে এটা প্রায়ই জিজ্ঞেস করা হয়।

| Metric | প্রশ্ন | Elite team |
|---|---|---|
| **Deployment Frequency** | কতবার production-এ deploy করেন? | দিনে কয়েকবার |
| **Lead Time for Changes** | Code commit থেকে production পর্যন্ত কত সময়? | এক দিনেরও কম |
| **Change Failure Rate** | কত শতাংশ deploy সমস্যা তৈরি করে? | কম (প্রায় ০–১৫%) |
| **Time to Restore (MTTR)** | কিছু ভাঙলে ঠিক করতে কত সময়? | এক ঘণ্টারও কম |

উদাহরণ: আপনার team মাসে ১ বার deploy করে, আর প্রতি ৩টা deploy-এর ১টা ঝামেলা করে। এই course শেষে আপনার লক্ষ্য হবে দিনে কয়েকবার deploy, আর ঝামেলা হলে ৫ মিনিটে rollback।

---

## 1.6 একজন DevOps Engineer আসলে সারাদিন কী করেন?

একটা সাধারণ দিন:

- **সকাল ৯টা:** Grafana dashboard দেখা। রাতে কোনো alert এসেছে? Disk ভরে যাচ্ছে কোনো server-এর?
- **সকাল ১০টা:** Developer-রা বলছে build ২০ মিনিট লাগে। Pipeline-এ cache যোগ করে ৫ মিনিটে নামানো।
- **দুপুর ১২টা:** নতুন microservice-এর জন্য Terraform দিয়ে database ও Kubernetes namespace তৈরি।
- **দুপুর ৩টা:** Security scanner বলছে একটা Docker image-এ পুরনো library-তে দুর্বলতা আছে। Base image update।
- **বিকেল ৫টা:** গত সপ্তাহের outage-এর postmortem meeting। কেন হলো, কী শিখলাম, কী বদলাব।

অর্থাৎ DevOps engineer হলেন **developer আর operations-এর মাঝখানের সেতু**, যিনি automation দিয়ে সবার কাজ সহজ করেন।

### সম্পর্কিত পদবি

| পদবি | মূল ফোকাস |
|---|---|
| DevOps Engineer | CI/CD, automation, cloud, container |
| SRE (Site Reliability Engineer) | Reliability, SLO, incident, performance |
| Platform Engineer | Developer-দের জন্য self-service internal platform বানানো |
| Cloud Engineer / Architect | AWS/Azure/GCP design ও পরিচালনা |
| DevSecOps Engineer | Pipeline ও infrastructure-এ security |
| MLOps Engineer | Machine learning model-এর DevOps |

---

## 1.7 এই course-এর রোডম্যাপ (কেন এই ক্রমে?)

```
Linux ─▶ Bash ─▶ Networking ─▶ Git ─▶ Python
   (ভিত্তি: এগুলো ছাড়া বাকি সব নড়বড়ে)
        │
        ▼
Nginx ─▶ Docker ─▶ CI/CD (GitHub Actions, Jenkins, GitLab)
        │
        ▼
Cloud (AWS) ─▶ Terraform ─▶ Ansible
        │
        ▼
Kubernetes ─▶ Helm/Kustomize ─▶ Argo CD (GitOps)
        │
        ▼
Prometheus/Grafana ─▶ Logging/Tracing ─▶ DevSecOps ─▶ SRE
        │
        ▼
Platform Engineering ─▶ Capstone Project ─▶ Career
```

⚠️ **সবচেয়ে বড় ভুল যেটা আমি নতুনদের করতে দেখি:** সরাসরি Kubernetes দিয়ে শুরু করা। Linux, networking আর Docker না বুঝে Kubernetes শিখতে গেলে মনে হবে জাদু, আর কিছু ভাঙলে কোথা থেকে শুরু করবেন বুঝবেন না। ভিত্তি মজবুত করুন।

---

## 1.8 Lab setup: কী লাগবে?

| জিনিস | কেন | বিনামূল্যে? |
|---|---|---|
| একটি কম্পিউটার (৮ GB RAM বা বেশি ভালো) | সব lab চালাতে | — |
| **Linux**: Ubuntu (সরাসরি install, অথবা Windows-এ **WSL2**) | DevOps-এর ৯০% কাজ Linux-এ | হ্যাঁ |
| **VS Code** | Code ও config file লেখা | হ্যাঁ |
| **Git + GitHub account** | Code রাখা ও CI/CD | হ্যাঁ |
| **Docker Desktop** বা Docker Engine | Container | ব্যক্তিগত ব্যবহারে হ্যাঁ |
| **AWS account** (Free Tier) | Cloud module-এর জন্য | সীমিত free |

### Windows ব্যবহারকারীদের জন্য: WSL2 (Windows-এর ভেতরে Linux)

Windows-এ PowerShell **Administrator** হিসেবে খুলে:

```powershell
PS> wsl --install -d Ubuntu
```

- `wsl` = Windows Subsystem for Linux-এর command
- `--install` = install করো
- `-d Ubuntu` = distribution (distro) হিসেবে Ubuntu বেছে নাও

Restart করার পর Start menu থেকে **Ubuntu** খুলুন, একটা username ও password দিন। ব্যস, এখন Windows-এর ভেতরেই আপনার একটি আসল Linux আছে। এই course-এর সব Linux command এখানে চলবে।

যাচাই করুন:

```powershell
PS> wsl -l -v
```

`-l` = list, `-v` = verbose (বিস্তারিত)। Output-এ `Ubuntu  Running  2` দেখলে বুঝবেন WSL version 2-এ চলছে। ✅

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] নিজের ভাষায় DevOps কী, আর কেন দরকার, ব্যাখ্যা করতে
- [ ] CALMS-এর পাঁচটি অক্ষরের মানে বলতে
- [ ] DevOps lifecycle-এর ৮টি ধাপ ও প্রতিটির একটি tool বলতে
- [ ] CI, Continuous Delivery ও Continuous Deployment-এর পার্থক্য বলতে
- [ ] চারটি DORA metric বলতে
- [ ] নিজের কম্পিউটারে Linux (বা WSL2) চালু করতে

## 🧪 Practice

1. একটা কাগজে আপনার পরিচিত কোনো app (যেমন bKash বা Facebook) নিন। কল্পনা করুন একটা bug fix কীভাবে DevOps lifecycle-এর ৮টি ধাপ পার হবে। প্রতিটি ধাপে একটা লাইন লিখুন।
2. WSL2 বা Ubuntu install করুন, terminal খুলে `whoami` টাইপ করুন। আপনার username দেখাবে।
3. GitHub-এ একটা free account খুলুন (আগে না থাকলে)।
4. নিজেকে প্রশ্ন করুন: "Continuous Delivery আর Continuous Deployment-এর মধ্যে কোনটা একটা bank-এর জন্য বেশি নিরাপদ, কেন?" (ইঙ্গিত: মানুষের অনুমোদন)

---

[Course home](README.md) | [পরবর্তী: Linux-এর মূল কথা ➡](02-linux-basics.md)
