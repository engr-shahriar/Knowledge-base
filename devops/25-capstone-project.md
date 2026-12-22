# Module 25: Capstone Project (সব একসাথে)

[⬅ পূর্ববর্তী: Platform Engineering](24-platform-engineering-and-trends.md) | [Course home](README.md) | [পরবর্তী: Career Roadmap ও Cheat Sheet ➡](26-career-roadmap-cheatsheet.md)

**Level:** Expert · **সময়:** ২০–৪০ ঘণ্টা (কয়েক সপ্তাহ ধরে) · **Hands-on:** পুরোটাই

---

## 25.1 লক্ষ্য

এতদিন আলাদা আলাদা tool শিখেছেন। আসল দক্ষতা হলো সেগুলো **জোড়া লাগানো**। এই project শেষে আপনার GitHub-এ এমন একটা portfolio থাকবে যা interview-তে দেখিয়ে বলতে পারবেন: "code push থেকে production, monitoring ও security পর্যন্ত পুরো platform আমি নিজে বানিয়েছি।"

### যা বানাবেন: "ShopLite" platform

```
                        GitHub (app repo + gitops repo + infra repo)
                                │
            ┌───────────────────┼─────────────────────────┐
            ▼                   ▼                         ▼
     GitHub Actions CI     Terraform (infra)         Argo CD (GitOps)
  lint→test→build→scan→     VPC, EKS/kind,             │
  sign→push ghcr.io→        ECR, RDS, IAM              ▼
  gitops PR                                     Kubernetes cluster
                                                ┌────────────────────────────────┐
  User ─▶ Gateway (HTTPS, cert-manager) ─▶      │ frontend ─▶ shop-api ─▶ Postgres│
                                                │                  └──▶ Redis     │
                                                │ Kyverno · External Secrets       │
                                                │ Prometheus · Grafana · Loki ·    │
                                                │ Tempo/Jaeger · Alertmanager      │
                                                └────────────────────────────────┘
```

---

## 25.2 দুটো পথ: খরচহীন বা cloud

| | পথ A: Local (বিনামূল্যে) | পথ B: AWS (বাস্তব, অল্প খরচ) |
|---|---|---|
| Cluster | kind (৩ node) | EKS (Terraform দিয়ে) |
| Database | Postgres StatefulSet বা CloudNativePG | RDS |
| Secret | Vault dev বা Sealed Secrets | AWS Secrets Manager + External Secrets |
| Registry | ghcr.io | ghcr.io বা ECR |
| খরচ | ০ | সপ্তাহে কয়েক ডলার, **কাজ শেষে `terraform destroy`!** |

💡 পথ A দিয়ে পুরোটা শেষ করুন, তারপর আত্মবিশ্বাস হলে infra অংশ পথ B-তে সরান।

---

## 25.3 Repo কাঠামো

```
github.com/<you>/
├── shoplite-app/                 ◀ app code
│   ├── api/  (Python Flask/FastAPI: products, orders, /health, /metrics)
│   ├── frontend/  (যেকোনো সাধারণ static/React)
│   ├── .github/workflows/ci.yml
│   ├── .pre-commit-config.yaml
│   └── README.md
├── shoplite-infra/               ◀ Terraform
│   ├── modules/ (vpc, eks, rds)
│   ├── envs/dev/ , envs/prod/
│   └── .github/workflows/terraform.yml
└── shoplite-gitops/              ◀ Kubernetes desired state
    ├── apps/shop-api/{base,overlays/dev,overlays/prod}
    ├── apps/frontend/...
    ├── platform/ (monitoring, logging, kyverno, cert-manager, gateway)
    └── argocd/ (root app / ApplicationSet)
```

---

## 25.4 ধাপে ধাপে কাজ (Milestone)

প্রতিটি milestone শেষে commit, আর README-তে কী করলেন ও কোন সমস্যা কীভাবে সমাধান করলেন লিখুন। এই "সমস্যা ও সমাধান" অংশই interview-তে সবচেয়ে বেশি কাজে লাগে।

### Milestone 1: App ও container (Module 07, 09, 10)
- [ ] `shop-api`: `/products`, `/orders`, `/health`, `/metrics`, JSON log
- [ ] Unit test (pytest)
- [ ] Multi-stage, non-root, healthcheck সহ Dockerfile; image < 150MB
- [ ] Compose দিয়ে api + postgres + redis + frontend local-এ চলে

### Milestone 2: CI (Module 11, 22)
- [ ] PR-এ: lint, test, gitleaks, Semgrep, `trivy fs`
- [ ] main-এ: build, `trivy image` (CRITICAL-এ fail), SBOM, cosign sign, ghcr.io push (tag = commit SHA)
- [ ] Branch protection: CI সবুজ + ১ approval
- [ ] Dependabot চালু

### Milestone 3: Infrastructure (Module 13, 14)
- [ ] Terraform remote state (S3 + lockfile) বা পথ A-তে kind config script
- [ ] VPC module (২ AZ, public/private subnet), EKS, RDS, ECR
- [ ] Terraform CI: fmt, validate, tflint, trivy config, plan PR comment
- [ ] সব resource-এ tag; budget alert

### Milestone 4: Kubernetes ও GitOps (Module 16–19)
- [ ] Kustomize base + dev/prod overlay (বা Helm chart)
- [ ] Deployment-এ resources, probes, securityContext, PDB, HPA, topology spread
- [ ] Argo CD + ApplicationSet; app CI শেষে gitops repo-তে PR
- [ ] Gateway API + cert-manager (local-এ self-signed CA দিয়েও চলবে)
- [ ] dev-এ auto-sync, prod-এ PR merge = deploy

### Milestone 5: Observability (Module 20, 21)
- [ ] kube-prometheus-stack, ServiceMonitor
- [ ] RED dashboard + SLO dashboard (Grafana, JSON Git-এ)
- [ ] Loki + Alloy, Tempo/Jaeger + OTel auto-instrumentation
- [ ] Alert: InstanceDown, burn rate, disk; Slack-এ পৌঁছায়; প্রতিটিতে runbook link

### Milestone 6: Security ও reliability (Module 22, 23)
- [ ] Kyverno: latest tag নিষিদ্ধ, non-root বাধ্যতামূলক, signed image বাধ্যতামূলক
- [ ] External Secrets বা Sealed Secrets; Git-এ কোনো plain secret নেই
- [ ] NetworkPolicy: db শুধু api থেকে
- [ ] SLO লিখিত (availability 99.5%, p95 < 300ms) + error budget policy
- [ ] k6 load test (threshold CI-তে)
- [ ] Database backup CronJob + **restore পরীক্ষা**

### Milestone 7: Game day ও documentation
- [ ] তিনটি chaos পরীক্ষা: pod kill, node drain, ভুল image deploy → rollback সময় মাপুন
- [ ] একটা নকল incident-এর postmortem
- [ ] Architecture diagram, runbook, "কীভাবে চালাবেন" README
- [ ] ২–৩ মিনিটের demo video (screen record): push → pipeline → Argo CD sync → dashboard

---

## 25.5 মূল্যায়ন rubric (নিজেকে নম্বর দিন)

| বিষয় | ভালো (১) | দারুণ (২) | Expert (৩) |
|---|---|---|---|
| Automation | হাতে কিছু ধাপ বাকি | Push থেকে deploy স্বয়ংক্রিয় | Infra-ও PR-ভিত্তিক, promotion PR দিয়ে |
| Reliability | ১ replica | HPA, PDB, probes | Canary/rollback স্বয়ংক্রিয়, SLO-ভিত্তিক alert |
| Security | Secret বাইরে | Scan gate, non-root | Signed image verify, policy enforce, least privilege OIDC |
| Observability | Metric আছে | Dashboard + alert | Metric→trace→log সংযুক্ত, runbook |
| Documentation | README | Diagram + runbook | Postmortem, ADR (Architecture Decision Record) |
| খরচ | — | Tag আছে | খরচ মাপা ও অপ্টিমাইজ, destroy script |

১৫+ পেলে আপনি junior-mid DevOps পদের জন্য শক্তিশালী প্রার্থী।

---

## 25.6 ADR: সিদ্ধান্ত লিখে রাখার অভ্যাস

Architect-এর একটা বড় অভ্যাস: **কেন** একটা সিদ্ধান্ত নিলেন লিখে রাখা। `docs/adr/0001-use-kustomize.md`:

```markdown
# ADR-0001: নিজের app-এর জন্য Kustomize, তৃতীয় পক্ষের জন্য Helm

**অবস্থা:** গৃহীত · **তারিখ:** ২০২৬-১২-২১

## প্রেক্ষাপট
আমাদের ২টা নিজস্ব service, পরিবেশ অনুযায়ী শুধু replicas, image tag ও config আলাদা।

## সিদ্ধান্ত
নিজস্ব app: Kustomize overlay। Monitoring/cert-manager: vendor-এর Helm chart।

## পরিণতি
+ সরল, বৈধ YAML; Argo CD সরাসরি পড়ে
- অনেক service হলে common chart-এ যাওয়ার কথা পুনর্বিবেচনা করতে হবে
```

---

## 25.7 পরিষ্কার করা (পথ B)

```bash
cd shoplite-infra/envs/dev
terraform destroy
aws ec2 describe-instances --query "Reservations[].Instances[?State.Name=='running'].InstanceId"   # কিছু বাকি?
```

NAT Gateway, Load Balancer, EBS volume, Elastic IP প্রায়ই ভুলে থেকে যায়: console-এ দেখে নিন।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] App থেকে production পর্যন্ত পূর্ণ DevOps platform নিজে design ও বানাতে
- [ ] প্রতিটি tool কেন বেছেছেন যুক্তি দিতে (ADR)
- [ ] Incident-এর মতো পরিস্থিতিতে rollback ও debug করতে
- [ ] নিজের কাজ portfolio হিসেবে উপস্থাপন করতে

## 🧪 Practice

এই পুরো module-টাই practice। পরামর্শ: প্রতি সপ্তাহে একটা milestone, ৭ সপ্তাহে শেষ। প্রতিটি milestone-এর পর LinkedIn-এ একটা ছোট post লিখুন কী শিখলেন; এতে শেখা পাকা হয় আর recruiter-দের চোখেও পড়ে।

---

[⬅ পূর্ববর্তী: Platform Engineering](24-platform-engineering-and-trends.md) | [Course home](README.md) | [পরবর্তী: Career Roadmap ও Cheat Sheet ➡](26-career-roadmap-cheatsheet.md)
