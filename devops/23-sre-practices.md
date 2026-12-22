# Module 23: SRE Practices (নির্ভরযোগ্যতার বিজ্ঞান)

[⬅ পূর্ববর্তী: DevSecOps](22-devsecops.md) | [Course home](README.md) | [পরবর্তী: Platform Engineering ও আধুনিক প্রবণতা ➡](24-platform-engineering-and-trends.md)

**Level:** Expert · **সময়:** ৩.৫ ঘণ্টা · **Hands-on:** আংশিক

---

## 23.1 SRE কী?

**Site Reliability Engineering** Google-এ জন্ম। Ben Treynor Sloss-এর সংজ্ঞা: *"SRE হলো যখন আপনি একজন software engineer-কে operations-এর কাজ design করতে বলেন।"*

DevOps বলে **কী** করতে হবে (দেয়াল ভাঙো, automate করো, মাপো)। SRE বলে **কীভাবে**, সংখ্যা দিয়ে: কতটা নির্ভরযোগ্য হলে যথেষ্ট, কখন নতুন feature থামিয়ে stability-তে মন দেবেন, incident কীভাবে সামলাবেন।

মূল চিন্তা: **১০০% uptime লক্ষ্য ভুল।** ব্যবহারকারীর Wi-Fi, ফোন, ISP নিজেরাই ৯৯.৯%-এর বেশি নির্ভরযোগ্য না, তাই ৯৯.৯৯% আর ১০০%-এর পার্থক্য তারা টেরই পায় না, কিন্তু সেই শেষ টুকুর জন্য খরচ বহুগুণ, আর নতুন feature আসা বন্ধ।

---

## 23.2 SLI, SLO, SLA (সবচেয়ে জরুরি তিনটি শব্দ)

| শব্দ | মানে | উদাহরণ |
|---|---|---|
| **SLI** (Indicator) | যা মাপছেন | সফল request-এর অনুপাত; ৩০০ms-এর কম সময়ে উত্তর পাওয়া request-এর অনুপাত |
| **SLO** (Objective) | নিজেদের লক্ষ্য | ৩০ দিনে ৯৯.৯% request সফল হবে |
| **SLA** (Agreement) | গ্রাহকের সাথে চুক্তি, ভাঙলে জরিমানা/refund | ৯৯.৫% না হলে মাসিক বিলের ১০% ফেরত |

**নিয়ম:** SLA < SLO (নিজের লক্ষ্য চুক্তির চেয়ে কড়া, যাতে চুক্তি ভাঙার আগেই সতর্ক হন)।

**উপমা:** SLI = গাড়ির speedometer, SLO = "আমি ৮০-র নিচে চালাব" নিজের প্রতিজ্ঞা, SLA = ট্রাফিক আইন (১০০-র উপরে জরিমানা)।

### "কয়টা নয়" (nines) মানে কতটা downtime

| Availability | মাসে downtime | বছরে downtime |
|---|---|---|
| 99% | ~৭.৩ ঘণ্টা | ~৩.৬ দিন |
| 99.9% | ~৪৩ মিনিট | ~৮.৮ ঘণ্টা |
| 99.95% | ~২২ মিনিট | ~৪.৪ ঘণ্টা |
| 99.99% | ~৪.৪ মিনিট | ~৫২ মিনিট |
| 99.999% | ~২৬ সেকেন্ড | ~৫ মিনিট |

### ভালো SLI কীভাবে বাছবেন

**ব্যবহারকারীর অভিজ্ঞতা** থেকে মাপুন, server-এর ভেতর থেকে না।

```
✅ Availability SLI = (সফল request, অর্থাৎ 5xx নয়) / (মোট request)
✅ Latency SLI      = (৩০০ms-এর মধ্যে উত্তর পাওয়া request) / (মোট request)
❌ "CPU < 80%" (ব্যবহারকারী CPU দেখে না)
```

PromQL-এ (Module 20):

```promql
# ৩০ দিনের availability
sum(rate(http_requests_total{status!~"5.."}[30d])) / sum(rate(http_requests_total[30d]))
```

---

## 23.3 Error budget: নির্ভরযোগ্যতা ও গতির সন্ধি

SLO 99.9% হলে, **০.১% ব্যর্থতা আপনার "খরচ করার" অনুমতি আছে**। এটাই **error budget**।

উদাহরণ: মাসে ১ কোটি request। Error budget = ১০,০০০ ব্যর্থ request (বা ~৪৩ মিনিট downtime)।

**এটা কেন অসাধারণ ধারণা:** Developer ("নতুন feature দ্রুত দাও") আর operations ("কিছু বদলাবে না, stable থাকুক")-এর চিরন্তন ঝগড়া সংখ্যা দিয়ে মিটে যায়।

| Error budget অবস্থা | নীতি |
|---|---|
| অনেক বাকি | দ্রুত release করুন, পরীক্ষামূলক কাজ চলুক, ঝুঁকি নিন |
| প্রায় শেষ | Release ধীর, শুধু ছোট পরিবর্তন |
| শেষ / ঋণাত্মক | **Feature freeze**: শুধু reliability-র কাজ, যতক্ষণ না budget ফেরে |

এই **error budget policy** আগে থেকে লিখে product ও engineering নেতৃত্বের স্বাক্ষর নিন। তাহলে সংকটের সময় আবেগী তর্ক হয় না।

### Burn rate alert (আধুনিক SLO alerting)

"error rate > 1%" এর বদলে: **budget কত দ্রুত পুড়ছে?**

- Burn rate 1 = ঠিক ৩০ দিনে budget শেষ হবে
- Burn rate 14.4 = মাত্র ~২ দিনে শেষ! → এখনই page করো
- Burn rate 3 = ~১০ দিনে → ticket খোলো, কাল দেখো

```yaml
- alert: ErrorBudgetFastBurn
  expr: |
    (sum(rate(http_requests_total{status=~"5.."}[1h])) / sum(rate(http_requests_total[1h]))) > (14.4 * 0.001)
    and
    (sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))) > (14.4 * 0.001)
  labels: { severity: critical }
```

দুটো window (১ ঘণ্টা ও ৫ মিনিট) একসাথে: আসল সমস্যায় দ্রুত alert, আর সমাধান হলে দ্রুত বন্ধ। **Sloth** বা **Pyrra** tool SLO থেকে এই rule গুলো নিজে বানিয়ে দেয়।

---

## 23.4 Toil: যন্ত্রের কাজ মানুষ করবে না

**Toil** = হাতে করা, পুনরাবৃত্তিমূলক, automate করা যায়, দীর্ঘমেয়াদি মূল্যহীন কাজ। যেমন প্রতি সপ্তাহে হাতে certificate নবায়ন, হাতে disk পরিষ্কার, হাতে user বানানো।

Google-এর নিয়ম: SRE-র সময়ের **৫০%-এর বেশি toil হবে না**; বাকি সময় engineering (automation) দিয়ে toil কমানো।

অনুশীলন: এক সপ্তাহ আপনার প্রতিটি হাতের কাজ লিখে রাখুন: কী, কতবার, কত মিনিট। সবচেয়ে বেশি সময় খাওয়া ৩টা automate করুন। এই course-এর প্রতিটি tool (Bash, Ansible, Terraform, CI/CD) আসলে toil-বিরোধী অস্ত্র।

---

## 23.5 Incident management

**Incident** = এমন কিছু যা ব্যবহারকারীকে ক্ষতিগ্রস্ত করছে বা করতে যাচ্ছে, আর জরুরি সমন্বিত সাড়া দরকার।

### Severity

| Level | মানে | উদাহরণ | সাড়া |
|---|---|---|---|
| **SEV1** | পুরো service বন্ধ বা data ক্ষতি | Checkout সবার জন্য বন্ধ | এখনই সবাই, নেতৃত্বকে জানাও |
| **SEV2** | বড় অংশ ক্ষতিগ্রস্ত | একটা payment method কাজ করছে না | On-call + বিশেষজ্ঞ |
| **SEV3** | ছোট প্রভাব, workaround আছে | Report download ধীর | কার্যদিবসে |

### ভূমিকা (Incident Command System থেকে)

| ভূমিকা | দায়িত্ব |
|---|---|
| **Incident Commander (IC)** | সমন্বয়ক ও সিদ্ধান্তদাতা। নিজে debug করেন না! |
| **Ops/Tech lead** | আসল তদন্ত ও সমাধান |
| **Communications lead** | Status page, গ্রাহক সহায়তা, নেতৃত্বকে নিয়মিত update |
| **Scribe** | সময়রেখা লিখে রাখা (postmortem-এর জন্য) |

### Incident-এর ধাপ

```
Detect ─▶ Triage ─▶ Mitigate ─▶ Resolve ─▶ Postmortem
(alert)   (SEV কত,  (রক্তপাত    (মূল কারণ   (শিক্ষা ও
          IC কে)    থামাও!)     ঠিক করো)    action item)
```

💡 **২০ বছরের সবচেয়ে বড় শিক্ষা: আগে mitigate, পরে debug।** Site down থাকলে মূল কারণ খোঁজার সময় না। শেষ deploy-এর পরে শুরু? **সাথে সাথে rollback।** ট্রাফিক অস্বাভাবিক? Scale up বা rate limit। Feature flag দিয়ে নতুন feature বন্ধ। আগুন নেভান, তারপর তদন্ত।

### Runbook

প্রতিটি alert-এর জন্য একটা runbook: লক্ষণ, প্রভাব, কী দেখবেন (dashboard/query link), ধাপে ধাপে mitigation command, কাকে escalate করবেন। রাত ৩টার ঘুমন্ত মস্তিষ্কের জন্য লেখা।

### On-call স্বাস্থ্যকর রাখা

- Rotation-এ অন্তত ৬–৮ জন (প্রতি ৬–৮ সপ্তাহে একবার)
- Primary + secondary (backup)
- প্রতি shift-এ গড়ে ২টার বেশি page হলে alert সমস্যা আছে: ঠিক করুন
- রাতে জাগলে পরের দিন ছুটি/বিশ্রাম
- Tool: PagerDuty, Opsgenie, Grafana OnCall/IRM, incident.io

---

## 23.6 Blameless postmortem

Incident শেষে একটা লিখিত বিশ্লেষণ। **Blameless** মানে: প্রশ্ন "কে ভুল করেছে?" না, বরং "আমাদের **system** কীভাবে এই ভুল সম্ভব করল, আর কীভাবে এটা অসম্ভব করব?"

কেন blameless? মানুষ শাস্তির ভয় পেলে ভুল লুকায়, আর লুকানো ভুল থেকে কেউ শেখে না। কেউ ভুল command চালিয়ে production database মুছে দিলে আসল প্রশ্ন: "একজন মানুষের এক টাইপো কেন production মুছতে পারে? Backup কেন ৩ ঘণ্টা নিল?"

### Postmortem template

```markdown
# Postmortem: Checkout outage, ২১ ডিসেম্বর ২০২৬

**Severity:** SEV1 · **সময়কাল:** ২৩:৩২–২৩:৪৬ (১৪ মিনিট) · **IC:** Salma

## সারাংশ
নতুন payment version-এর migration একটা index মুছে দেয়, ফলে query timeout ও ৭% checkout ব্যর্থ।

## প্রভাব
~১,২০০ ব্যবহারকারী checkout করতে পারেননি; আনুমানিক ৩.৫ লাখ টাকার order বিলম্বিত। Error budget-এর ৪০% খরচ।

## সময়রেখা
- 23:30 payment v2.8 deploy (Argo CD)
- 23:32 error বাড়তে শুরু
- 23:40 ErrorBudgetFastBurn alert, on-call acknowledged
- 23:42 IC নিয়োগ, শেষ deploy সন্দেহ
- 23:44 git revert → rollback শুরু
- 23:46 error স্বাভাবিক

## মূল কারণ (৫ কেন)
১. Checkout কেন fail? → payment DB query timeout
২. কেন timeout? → order_id index নেই
৩. কেন নেই? → migration ভুল করে drop করেছে
৪. কেন ধরা পড়েনি? → staging-এ data ছোট, ধীরতা বোঝা যায়নি
৫. কেন ১০ মিনিট লাগল জানতে? → canary ছিল না, ১০০% ট্রাফিক একসাথে

## কী ভালো হয়েছে / কী খারাপ / কোথায় ভাগ্য সহায় ছিল

## Action items
| কাজ | মালিক | সময়সীমা |
|---|---|---|
| Migration-এ index drop-এর জন্য CI lint | Karim | ১০ জানুয়ারি |
| payment-এ Argo Rollouts canary | Rahim | ২০ জানুয়ারি |
| Staging-এ production-আকারের নামহীন data | Salma | ৩১ জানুয়ারি |
```

⚠️ Action item ছাড়া postmortem অর্থহীন। প্রতিটির মালিক ও তারিখ থাকতে হবে, আর ticket system-এ track করতে হবে।

---

## 23.7 Reliability-র design pattern

| Pattern | কাজ | উদাহরণ |
|---|---|---|
| **Redundancy** | Single point of failure দূর করা | Multi-AZ, ≥২ replica, PDB |
| **Timeout** | চিরকাল অপেক্ষা না | প্রতিটি network call-এ timeout |
| **Retry with backoff + jitter** | সাময়িক ব্যর্থতা সামলানো, কিন্তু সবাই একসাথে retry করে ঝড় না | 100ms, 200ms, 400ms + এলোমেলো |
| **Circuit breaker** | মৃত dependency-কে বারবার আঘাত না করা | payment ৫০% fail → ৩০ সেকেন্ড call বন্ধ, fallback |
| **Graceful degradation** | কিছু অংশ বন্ধ হলেও মূল কাজ চলুক | Recommendation service মরলে "জনপ্রিয় পণ্য" দেখাও, page ভাঙো না |
| **Rate limiting / load shedding** | অতিরিক্ত চাপে কিছু request ফেরত দিয়ে বাকিদের বাঁচানো | 429 |
| **Bulkhead** | এক অংশের সমস্যা অন্য অংশে ছড়াবে না | আলাদা connection pool |
| **Idempotency** | একই request দুবার এলেও একবারই কাজ | Payment-এ idempotency key |
| **Feature flag** | Deploy আর release আলাদা; সমস্যায় এক click-এ বন্ধ | OpenFeature, LaunchDarkly, Unleash |

### Chaos engineering

**ইচ্ছে করে, নিয়ন্ত্রিতভাবে** জিনিস ভাঙা, যাতে দুর্বলতা সংকটের আগেই ধরা পড়ে। Netflix-এর Chaos Monkey বিখ্যাত।

```bash
# সবচেয়ে সরল chaos: এলোমেলো একটা pod মারো, app কি টিকে থাকে?
kubectl delete pod -n shop $(kubectl get pods -n shop -l app=api -o name | shuf -n 1 | cut -d/ -f2)
```

Tool: **Chaos Mesh**, **LitmusChaos**, AWS Fault Injection Service। শুরু করুন staging-এ, ছোট "game day" দিয়ে: "আজ ২টায় আমরা database failover করব, সবাই দেখি কী হয়।"

### Disaster recovery (DR)

| শব্দ | মানে |
|---|---|
| **RPO** (Recovery Point Objective) | সর্বোচ্চ কতটুকু data হারানো সহ্য করা যায় (যেমন ৫ মিনিট → অন্তত ৫ মিনিট পরপর backup/replication) |
| **RTO** (Recovery Time Objective) | কত দ্রুত আবার চালু হতে হবে (যেমন ১ ঘণ্টা) |

⚠️ **যে backup কখনো restore করে পরীক্ষা করা হয়নি, সেটা backup না, আশা।** নিয়মিত restore drill করুন।

---

## 23.8 Capacity planning ও performance

- **Load testing:** release-এর আগে চাপ দিয়ে দেখুন কোথায় ভাঙে। Tool: **k6**, Locust, JMeter।

```javascript
// k6 script: load.js
import http from "k6/http";
import { check, sleep } from "k6";
export const options = {
  stages: [ { duration: "1m", target: 50 }, { duration: "3m", target: 200 }, { duration: "1m", target: 0 } ],
  thresholds: { http_req_duration: ["p(95)<300"], http_req_failed: ["rate<0.01"] },   // SLO-র সাথে মিলিয়ে
};
export default function () {
  const r = http.get("http://localhost:8000/api/products");
  check(r, { "status 200": (res) => res.status === 200 });
  sleep(1);
}
```

```bash
k6 run load.js       # threshold ভাঙলে exit code non-zero, তাই CI-তে gate হিসেবে চলে
```

- **Headroom:** স্বাভাবিক peak-এর চেয়ে অন্তত ৩০–৫০% বেশি ক্ষমতা রাখুন, আর বড় ঘটনার (ঈদ sale, ক্রিকেট ম্যাচ) আগে আলাদা পরিকল্পনা।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] SRE ও DevOps-এর সম্পর্ক বলতে
- [ ] SLI, SLO, SLA-এর পার্থক্য উদাহরণ দিয়ে বলতে ও nines থেকে downtime হিসাব করতে
- [ ] Error budget ও error budget policy ব্যাখ্যা করতে, burn rate alert লিখতে
- [ ] Toil চিনে কমানোর পরিকল্পনা করতে
- [ ] Incident-এ SEV, ভূমিকা, "আগে mitigate" নীতি প্রয়োগ করতে
- [ ] Blameless postmortem লিখতে
- [ ] Timeout, retry, circuit breaker, graceful degradation, feature flag ব্যাখ্যা করতে
- [ ] RPO/RTO ও chaos engineering বলতে, k6 দিয়ে load test চালাতে

## 🧪 Practice

1. `shop-api`-এর জন্য দুটো SLO লিখুন (availability ও latency), PromQL SLI সহ।
2. ৯৯.৯৫% SLO-তে মাসে কত মিনিট error budget? (উত্তর: ~২২ মিনিট)
3. Module 20-এর lab-এ burn rate alert যোগ করুন।
4. k6 দিয়ে `shop-api`-তে load test চালিয়ে p95 বের করুন; replicas বাড়িয়ে আবার চালিয়ে তুলনা করুন।
5. একটা কাল্পনিক incident (database disk full) নিয়ে পূর্ণ postmortem লিখুন।
6. kind cluster-এ game day: ৩ replica-র API-তে প্রতি ১০ সেকেন্ডে এলোমেলো pod মারুন, আর একই সময়ে k6 চালিয়ে error rate দেখুন।

---

[⬅ পূর্ববর্তী: DevSecOps](22-devsecops.md) | [Course home](README.md) | [পরবর্তী: Platform Engineering ও আধুনিক প্রবণতা ➡](24-platform-engineering-and-trends.md)
