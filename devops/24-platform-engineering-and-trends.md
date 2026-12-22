# Module 24: Platform Engineering ও আধুনিক প্রবণতা

[⬅ পূর্ববর্তী: SRE Practices](23-sre-practices.md) | [Course home](README.md) | [পরবর্তী: Capstone Project ➡](25-capstone-project.md)

**Level:** Expert · **সময়:** ৩ ঘণ্টা · **Hands-on:** আংশিক

---

## 24.1 Platform Engineering: DevOps-এর পরের ধাপ

"You build it, you run it" (DevOps-এর আদর্শ) ঠিক আছে, কিন্তু ২০০ জন developer-এর প্রত্যেককে যদি Kubernetes, Terraform, Prometheus, Vault, Argo CD সব শিখতে হয়, তাহলে মাথা গরম (**cognitive overload**) আর প্রতিটা team নিজের মতো করে আলাদা জিনিস বানায়।

**Platform engineering** = একটা ছোট team একটা **Internal Developer Platform (IDP)** বানায়, যাতে developer-রা **self-service**-এ নিজের কাজ করতে পারে, জটিলতা না জেনেই।

**উপমা:** প্রত্যেক বাসিন্দাকে নিজের বিদ্যুৎ কেন্দ্র বানাতে না বলে, শহর একটা grid ও সকেট দেয়। Developer শুধু plug লাগায়।

### "Golden path" (paved road)

```
Developer: Portal-এ "New Python service" → নাম দেয় → Create
     │
     ▼ (৫ মিনিটে, স্বয়ংক্রিয়ভাবে)
 ✓ GitHub repo (template থেকে: Dockerfile, tests, CI, Helm chart)
 ✓ CI/CD pipeline (build, scan, sign)
 ✓ dev/staging/prod namespace + Argo CD Application
 ✓ Database (Terraform/Crossplane দিয়ে)
 ✓ Dashboard, SLO, alert, log
 ✓ Service catalog-এ মালিক ও documentation সহ নিবন্ধন
```

আগে এই কাজে ২–৩ সপ্তাহ ও ১০টা ticket লাগত। Golden path বাধ্যতামূলক না, কিন্তু এত সহজ যে সবাই সেটাই বেছে নেয়।

### Platform-কে একটা product হিসেবে দেখুন

- Developer-রা আপনার **গ্রাহক**: তাদের সাক্ষাৎকার নিন, সমস্যা বুঝুন
- মাপুন: নতুন service চালু করতে কত সময়, DORA metric, developer satisfaction
- ছোট থেকে শুরু: সবচেয়ে বেদনাদায়ক একটা কাজ সহজ করুন (যেমন নতুন service বানানো)

### Tool

| Tool | কাজ |
|---|---|
| **Backstage** (Spotify, CNCF) | Developer portal: service catalog, software template, TechDocs, plugin |
| **Port, Cortex** | SaaS portal |
| **Crossplane** | Kubernetes API দিয়ে cloud resource (`kind: PostgreSQLInstance`) |
| **Argo CD / Flux** | Delivery |
| **Kratix, Humanitec** | Platform orchestrator |

Backstage software catalog-এ প্রতিটি service-এর `catalog-info.yaml`:

```yaml
apiVersion: backstage.io/v1alpha1
kind: Component
metadata:
  name: shop-api
  description: Product ও order API
  annotations:
    github.com/project-slug: myorg/shop-api
    argocd/app-name: shop-api-prod
spec:
  type: service
  lifecycle: production
  owner: team-checkout
  system: shop
  dependsOn: [resource:shop-db]
```

এখন "এই service-এর মালিক কে? কোথায় deploy হয়? dashboard কোথায়?" সব এক জায়গায়।

---

## 24.2 Service mesh

Microservice বাড়লে প্রতিটি service-কে retry, timeout, mTLS encryption, metric, traffic splitting নিজের code-এ করতে হয়। **Service mesh** এগুলো network স্তরে, code না বদলে, দেয়।

```
 [Pod: shop-api]           [Pod: payment]
  app ⇄ proxy  ═══ mTLS ═══ proxy ⇄ app
         ▲                   ▲
         └──── Control plane (নীতি, certificate) ────┘
```

| Feature | উদাহরণ |
|---|---|
| **mTLS** | সব service-এর মধ্যে স্বয়ংক্রিয় encryption ও পরিচয় যাচাই (zero trust) |
| Traffic management | Canary, retry, timeout, circuit breaker |
| Observability | প্রতিটি call-এর metric ও trace বিনা পরিশ্রমে |
| Authorization | "শুধু `frontend` → `api`-কে call করতে পারবে" |

জনপ্রিয়: **Istio** (সবচেয়ে বেশি feature; এখন sidecar ছাড়া **ambient mode**), **Linkerd** (হালকা, সহজ), **Cilium Service Mesh** (eBPF-ভিত্তিক)।

⚠️ Architect-এর পরামর্শ: Service mesh জটিলতা যোগ করে। ৫টা service থাকলে সম্ভবত লাগবে না। লাগে যখন: অনেক service, mTLS বাধ্যতামূলক (compliance), বা উন্নত traffic নিয়ন্ত্রণ দরকার।

---

## 24.3 eBPF ও Cilium

**eBPF** Linux kernel-এর ভেতরে নিরাপদে ছোট program চালানোর প্রযুক্তি। Kernel না বদলে networking, security, observability-তে বিপ্লব এনেছে।

**Cilium** (eBPF-ভিত্তিক) এখন Kubernetes-এর সবচেয়ে জনপ্রিয় CNI-গুলোর একটা: দ্রুত networking, L7-সচেতন NetworkPolicy, Gateway API, **Hubble** (network flow-এর জীবন্ত দৃশ্য)। অনেক managed Kubernetes-এ default। **Falco** ও **Tetragon** security-তে eBPF ব্যবহার করে।

---

## 24.4 Serverless ও event-driven

| | Container/K8s | Serverless (Lambda, Cloud Run) |
|---|---|---|
| Server সামলানো | আপনি (বা managed node) | কিছুই না |
| খরচ | চলমান থাকলেই | শুধু request-এর সময় (০ ট্রাফিকে প্রায় ০) |
| Cold start | নেই | প্রথম request-এ কিছুটা দেরি হতে পারে |
| সেরা ব্যবহার | স্থির ট্রাফিক, দীর্ঘ প্রক্রিয়া | অনিয়মিত ট্রাফিক, event processing, ছোট API, glue |

Event-driven উদাহরণ: S3-এ ছবি upload → event → Lambda thumbnail বানায় → SQS queue → আরেকটা function notification পাঠায়। কোনো server নেই।

Kubernetes-এ serverless অনুভূতি: **Knative**, **KEDA** (শূন্যে scale)।

---

## 24.5 FinOps: cloud খরচের দায়িত্ব

Cloud-এ যে কেউ এক click-এ মাসে লাখ টাকার resource বানাতে পারে। **FinOps** = engineering, finance ও business মিলে cloud খরচ দৃশ্যমান, দায়বদ্ধ ও অপ্টিমাইজ করা।

| ধাপ | কাজ |
|---|---|
| **Inform** | Tag/label দিয়ে কোন team/service কত খরচ করছে দৃশ্যমান করা (showback/chargeback) |
| **Optimize** | Right-sizing, Spot, Savings Plan, অব্যবহৃত resource মুছা, storage lifecycle |
| **Operate** | Budget alert, PR-এ খরচের পূর্বাভাস (**Infracost**), নিয়মিত review |

Kubernetes খরচ: **OpenCost / Kubecost** দেখায় কোন namespace/pod কত খরচ করছে। সবচেয়ে বড় অপচয় সাধারণত: অতিরিক্ত বড় `requests` (pod ১০% ব্যবহার করে কিন্তু ১০০% reserve করে), আর রাতে-সপ্তাহান্তে চালু থাকা dev পরিবেশ।

💡 Unit economics দিয়ে কথা বলুন: "মাসিক বিল ২০% বেড়েছে" ভয়ের শোনায়; "প্রতি order-এ cloud খরচ ৩ টাকা থেকে ২.৪ টাকায় নেমেছে, যদিও order দ্বিগুণ" আসল গল্প।

---

## 24.6 AI ও DevOps (২০২৬-এর বাস্তবতা)

AI এখন DevOps-এর প্রতিদিনের সহকারী। দুটো দিক:

### ১. AI দিয়ে DevOps কাজ (AI for DevOps)

| কাজ | কীভাবে |
|---|---|
| Code ও config লেখা | Claude Code, GitHub Copilot ইত্যাদি দিয়ে Terraform module, Helm chart, pipeline, Bash script |
| Debug | Error log, `kubectl describe` output দিয়ে কারণ জিজ্ঞেস করা |
| Incident | AI agent alert পেয়ে metric/log/trace ঘেঁটে সম্ভাব্য কারণ ও runbook প্রস্তাব করে |
| PR review | স্বয়ংক্রিয় review, security issue ধরা |
| Agentic automation | **MCP** (Model Context Protocol) দিয়ে AI agent-কে GitHub, Kubernetes, cloud, monitoring tool-এর সাথে নিরাপদে যুক্ত করা |

এই knowledge base-এর [Claude course](../claude/README.md)-এ Claude Code, MCP ও agent বানানো বিস্তারিত আছে।

⚠️ **AI-এর সাথে নিরাপত্তার নিয়ম:** AI-এর প্রস্তাবিত command production-এ চালানোর আগে নিজে বুঝুন; agent-কে **least privilege** (read-only দিয়ে শুরু); destructive কাজে (delete, apply to prod) মানুষের অনুমোদন; secret কখনো prompt-এ paste করবেন না; AI-লেখা Terraform-এও `plan` পড়ুন।

### ২. AI-এর জন্য DevOps (MLOps / LLMOps)

Model training/serving pipeline, GPU cluster scheduling (Kubernetes-এ GPU node, DRA), model version, inference endpoint-এর autoscaling, LLM-এর খরচ ও latency monitoring। DevOps-এর সব নীতি এখানে প্রযোজ্য, শুধু নতুন ধরনের workload।

---

## 24.7 অন্যান্য প্রবণতা যা চোখে রাখবেন

| প্রবণতা | এক লাইনে |
|---|---|
| **Gateway API** | Ingress-এর উত্তরসূরি (Module 17) |
| **OpenTelemetry সবখানে** | Observability-র মান (Module 21) |
| **OpenTofu** | Terraform-এর open-source fork |
| **WebAssembly (Wasm)** | Container-এর চেয়েও হালকা, দ্রুত চালু হওয়া workload |
| **Supply chain security** | SBOM, signing, SLSA বাধ্যতামূলক হচ্ছে (Module 22) |
| **Multi-cluster / fleet** | শত শত cluster একসাথে সামলানো (Argo CD ApplicationSet, Cluster API) |
| **Green/sustainable ops** | Carbon-সচেতন scheduling ও খরচ |
| **Policy as code** | Kyverno, OPA সবখানে |

💡 প্রবণতার পেছনে দৌড়াবেন না। নতুন tool তখনই নিন যখন সেটা একটা আসল সমস্যা সমাধান করে। "Resume-driven development" (CV সাজাতে tool বেছে নেওয়া) অনেক কোম্পানির জটিলতার মূল।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] Platform engineering, IDP ও golden path ব্যাখ্যা করতে
- [ ] Backstage-এর ভূমিকা ও service catalog বলতে
- [ ] Service mesh কী দেয় ও কখন দরকার (আর কখন না) বলতে
- [ ] eBPF/Cilium কেন গুরুত্বপূর্ণ বলতে
- [ ] Serverless vs container বেছে নিতে
- [ ] FinOps-এর তিন ধাপ ও Kubernetes খরচ কমানোর উপায় বলতে
- [ ] AI-কে DevOps-এ নিরাপদে ব্যবহারের নিয়ম বলতে

## 🧪 Practice

1. আপনার (বা কাল্পনিক) কোম্পানির জন্য একটা golden path design করুন: "New service" button চাপলে কী কী তৈরি হবে, কোন tool দিয়ে।
2. Backstage-এর অফিসিয়াল quick start দিয়ে local-এ চালিয়ে `shop-api`-এর `catalog-info.yaml` নিবন্ধন করুন।
3. kind cluster-এ Linkerd install করে দুটো service-এর মধ্যে mTLS ও "golden metrics" দেখুন।
4. Infracost দিয়ে Module 14-এর Terraform-এর মাসিক খরচ অনুমান করুন।
5. একটা AI assistant-কে একটা `CrashLoopBackOff` pod-এর `describe` ও log দিয়ে কারণ জিজ্ঞেস করুন; তার উত্তর নিজে যাচাই করুন।

---

[⬅ পূর্ববর্তী: SRE Practices](23-sre-practices.md) | [Course home](README.md) | [পরবর্তী: Capstone Project ➡](25-capstone-project.md)
