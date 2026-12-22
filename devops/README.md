# DevOps: শূন্য থেকে Expert

> ২০ বছরের অভিজ্ঞ একজন DevOps Architect-এর দৃষ্টিভঙ্গি থেকে লেখা ধাপে ধাপে একটি পূর্ণ course।
> শুরু করার জন্য Linux, programming বা cloud সম্পর্কে কিছুই জানার দরকার **নেই**। প্রতিটি ধারণা উপমা ও উদাহরণ দিয়ে, আর প্রতিটি command-এর প্রতিটি অংশের মানে ব্যাখ্যা করা আছে। Module গুলো ক্রমানুসারে পড়ুন, প্রতিটি lab নিজে করুন, আর শেষে capstone project দিয়ে নিজের portfolio বানান।

---

## এই course কীভাবে ব্যবহার করবেন

1. **ক্রমানুসারে এগোন।** প্রতিটি module আগেরটার উপর ভিত্তি করে তৈরি। সরাসরি Kubernetes-এ লাফ দেবেন না।
2. **প্রতিটি command নিজে টাইপ করুন** এবং পাশের ব্যাখ্যা পড়ুন, যাতে শুধু চালানো না, বোঝাও হয়।
3. **প্রতিটি module-এর শেষে "Practice" অংশটি করুন।** আসল শেখা এখানেই।
4. **Checkpoint দিয়ে নিজেকে যাচাই করুন।** না পারলে আবার পড়ুন।
5. সব lab একটা GitHub repo (`devops-lab`)-এ রাখুন। এটাই পরে আপনার portfolio হবে।
6. কাজের সময় [Cheat Sheet](26-career-roadmap-cheatsheet.md#266-master-cheat-sheet) খোলা রাখুন।

### এই course-এ ব্যবহৃত চিহ্নগুলো

| আপনি দেখবেন | এর মানে |
|---|---|
| `kubectl get pods` | Terminal-এ টাইপ করে **Enter** চাপার মতো একটি command |
| `#` এর পরের লেখা (command-এর পাশে) | ব্যাখ্যা/comment, টাইপ করার দরকার নেই |
| লাইনের শুরুতে `PS>` | Windows PowerShell-এর prompt। **`PS>` টাইপ করবেন না।** |
| `<your-name>` | একটি placeholder। **`< >` সহ** পুরোটা নিজের মান দিয়ে বদলে দিন |
| 💡 | অভিজ্ঞতা থেকে পাওয়া একটি টিপস |
| ⚠️ | সতর্কতা: command চালানোর আগে পড়ুন |
| 🧪 | হাতে-কলমে অনুশীলন |

---

## Roadmap (শেখার পথ)

### Level 1: ভিত্তি (Foundations)

| # | Module | যা শিখবেন |
|---|---|---|
| 01 | [DevOps কী?](01-what-is-devops.md) | Culture, CALMS, lifecycle, CI/CD, DORA metric, পদবি, WSL2 lab setup |
| 02 | [Linux-এর মূল কথা](02-linux-basics.md) | Filesystem, চলাফেরা, file কাজ, `grep`/`find`, pipe, redirection, `tar`, `curl` |
| 03 | [Linux Administration](03-linux-administration.md) | User, permission, package, process, disk, systemd, journalctl, cron, SSH, firewall |
| 04 | [Bash Scripting](04-bash-scripting.md) | Variable, if, loop, function, exit code, `set -euo pipefail`, backup ও health script |
| 05 | [DevOps-এর জন্য Networking](05-networking-for-devops.md) | IP, CIDR, port, DNS, HTTP status, TLS, `ss`/`nc`/`dig`/`curl` দিয়ে troubleshooting |
| 06 | [DevOps-এর জন্য Git](06-git-for-devops.md) | Branching strategy, conventional commit, tag, branch protection, CODEOWNERS |
| 07 | [DevOps-এর জন্য Python](07-python-for-devops.md) | venv, subprocess, YAML/JSON, `requests`, Slack alert, `boto3`, CLI tool |

### Level 2: Container ও CI/CD

| # | Module | যা শিখবেন |
|---|---|---|
| 08 | [Nginx, Web Server ও Reverse Proxy](08-nginx-web-servers.md) | Static site, reverse proxy, load balancing, Let's Encrypt HTTPS, rate limit, 502 debug |
| 09 | [Docker Basics](09-docker-basics.md) | Container vs VM, image, run, port, env, volume, network, lifecycle |
| 10 | [Dockerfile, Image ও Docker Compose](10-docker-advanced-compose.md) | Dockerfile, layer cache, multi-stage, production checklist, registry, Compose |
| 11 | [CI/CD ও GitHub Actions](11-cicd-github-actions.md) | Pipeline design, workflow, test, image build/push, secret, environment, OIDC, SSH deploy |
| 12 | [Jenkins ও GitLab CI/CD](12-jenkins-gitlab-ci.md) | Jenkinsfile, Multibranch, credentials, shared library; `.gitlab-ci.yml`, runner |

### Level 3: Cloud ও Infrastructure as Code

| # | Module | যা শিখবেন |
|---|---|---|
| 13 | [Cloud ও AWS Fundamentals](13-cloud-aws-fundamentals.md) | IaaS/PaaS/SaaS, region/AZ, IAM, VPC, EC2, S3, RDS, CLI, খরচ নিয়ন্ত্রণ |
| 14 | [Terraform](14-terraform.md) | HCL, plan/apply, variable, loop, state, remote backend, import, module, CI |
| 15 | [Ansible](15-ansible.md) | Inventory, ad-hoc, playbook, handler, template, role, Vault, rolling deploy |

### Level 4: Kubernetes ও GitOps

| # | Module | যা শিখবেন |
|---|---|---|
| 16 | [Kubernetes Basics](16-kubernetes-basics.md) | স্থাপত্য, kind, kubectl, Pod, Deployment, Service, ConfigMap/Secret, probe, debug |
| 17 | [Kubernetes Advanced](17-kubernetes-advanced.md) | Gateway API, storage, StatefulSet/CronJob, HPA, scheduling, RBAC, NetworkPolicy, EKS |
| 18 | [Helm ও Kustomize](18-helm-kustomize.md) | Chart install/upgrade/rollback, নিজের chart, base + overlay |
| 19 | [GitOps ও Argo CD](19-gitops-argocd.md) | Pull model, Application, self-heal, CI→GitOps, ApplicationSet, Rollouts |

### Level 5: Observability, Security ও Reliability

| # | Module | যা শিখবেন |
|---|---|---|
| 20 | [Monitoring: Prometheus ও Grafana](20-monitoring-prometheus-grafana.md) | Golden signals, PromQL, app metric, Alertmanager, dashboard, kube-prometheus-stack |
| 21 | [Logging, Tracing ও OpenTelemetry](21-logging-tracing-opentelemetry.md) | Structured log, Loki + Alloy, LogQL, distributed tracing, OTel, Jaeger/Tempo |
| 22 | [DevSecOps](22-devsecops.md) | Shift left, gitleaks, Trivy, Semgrep, SBOM, Cosign, Vault, External Secrets, Kyverno |
| 23 | [SRE Practices](23-sre-practices.md) | SLI/SLO/SLA, error budget, burn rate, incident, postmortem, chaos, k6 load test |

### Level 6: Expert

| # | Module | যা শিখবেন |
|---|---|---|
| 24 | [Platform Engineering ও আধুনিক প্রবণতা](24-platform-engineering-and-trends.md) | IDP, golden path, Backstage, service mesh, eBPF, serverless, FinOps, AI ও DevOps |
| 25 | [Capstone Project](25-capstone-project.md) | সব tool জোড়া লাগিয়ে পূর্ণ platform: ৭টি milestone, rubric, ADR |
| 26 | [Career Roadmap, Interview ও Cheat Sheet](26-career-roadmap-cheatsheet.md) | ১২ মাসের পরিকল্পনা, certification, CV, ২৭টি interview প্রশ্ন, master cheat sheet |

---

## Tool মানচিত্র: কোন tool কোন module-এ

| ক্ষেত্র | Tool (module) |
|---|---|
| OS ও scripting | Linux (02–03), Bash (04), Python (07) |
| Version control | Git, GitHub (06 + [পূর্ণ Git course](../git-github/README.md)) |
| Web/proxy | Nginx (08), Gateway API (17) |
| Container | Docker, Docker Compose (09–10), Podman (09) |
| CI/CD | GitHub Actions (11), Jenkins, GitLab CI (12), Argo CD (19) |
| Cloud | AWS: IAM, VPC, EC2, S3, RDS, EKS (13, 17) |
| IaC ও config | Terraform/OpenTofu (14), Ansible (15) |
| Orchestration | Kubernetes, kind, k9s (16–17), Helm, Kustomize (18) |
| Observability | Prometheus, Grafana, Alertmanager (20), Loki, Alloy, OpenTelemetry, Jaeger/Tempo (21) |
| Security | gitleaks, Trivy, Semgrep, Cosign, Vault, External Secrets, Kyverno, Falco (22) |
| Reliability | SLO, k6, Chaos Mesh (23) |
| Platform | Backstage, Istio/Linkerd, Cilium, OpenCost (24) |

---

## যা যা লাগবে

- **Windows 10/11** (WSL2 সহ), **Linux** (Ubuntu সুপারিশকৃত) বা **macOS** সহ একটি কম্পিউটার; ৮ GB RAM (Kubernetes lab-এর জন্য ১৬ GB আরামদায়ক)
- Internet সংযোগ, একটা GitHub account
- AWS Free Tier account (Module 13–14, 17-এর কিছু অংশ; বেশিরভাগ lab বিনামূল্যে local-এ করা যায়)
- সব module ও practice মিলিয়ে মোট প্রায় **২০০–২৫০ ঘণ্টা** (capstone সহ); প্রতিদিন ২–৩ ঘণ্টায় প্রায় ১০–১২ মাস

---

## সম্পর্কিত course

- [Git, GitHub ও Gist: শূন্য থেকে Expert](../git-github/README.md): Module 06 ও 11-এর গভীর সংস্করণ
- [Claude: Zero to Expert](../claude/README.md): AI দিয়ে DevOps কাজ, Claude Code ও MCP (Module 24)

*তথ্য যাচাই: ডিসেম্বর ২০২৬ (Kubernetes v1.38, Ingress NGINX অবসর, Helm 4)। Tool দ্রুত বদলায়; version নম্বর ব্যবহারের আগে অফিসিয়াল documentation দেখে নিন।*
