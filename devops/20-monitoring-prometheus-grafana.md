# Module 20: Monitoring: Prometheus ও Grafana

[⬅ পূর্ববর্তী: GitOps ও Argo CD](19-gitops-argocd.md) | [Course home](README.md) | [পরবর্তী: Logging ও Tracing ➡](21-logging-tracing-opentelemetry.md)

**Level:** Advanced · **সময়:** ৪ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 20.1 Monitoring ও Observability

**Monitoring** = জানা প্রশ্নের উত্তর: "CPU কত? site চালু?" **Observability** = অজানা প্রশ্নের উত্তর খুঁজে পাওয়ার ক্ষমতা: "বৃহস্পতিবার রাতে শুধু Android-এর checkout কেন ধীর?"

Observability-র **তিনটি স্তম্ভ**:

| স্তম্ভ | কী | উদাহরণ | Tool |
|---|---|---|---|
| **Metrics** | সময়ের সাথে সংখ্যা | প্রতি সেকেন্ডে request: 250, error: 2% | Prometheus, Grafana |
| **Logs** | ঘটনার বিস্তারিত লেখা | `ERROR payment failed order=812 reason=timeout` | Loki, ELK |
| **Traces** | একটা request-এর পুরো যাত্রা, service থেকে service | Checkout: frontend 20ms → api 40ms → payment **2900ms** | Tempo, Jaeger, OpenTelemetry |

**উপমা (ডাক্তার):** Metrics = জ্বর, রক্তচাপ (দ্রুত বোঝা যায় কিছু ভুল আছে)। Logs = রোগীর বর্ণনা (কী হয়েছিল)। Traces = এক্স-রে (ঠিক কোথায় সমস্যা)।

এই module-এ metrics, পরেরটায় logs ও traces।

---

## 20.2 কী মাপবেন? Golden signals, RED ও USE

### Google-এর চারটি Golden Signal (যেকোনো user-facing service-এর জন্য)

| Signal | প্রশ্ন |
|---|---|
| **Latency** | Request কত সময় নিচ্ছে? (গড় না, p95/p99) |
| **Traffic** | কত request আসছে? |
| **Errors** | কত শতাংশ fail করছে? |
| **Saturation** | System কতটা ভরা? (CPU, memory, queue) |

**RED** (service-এর জন্য): **R**ate, **E**rrors, **D**uration। **USE** (resource-এর জন্য: CPU, disk): **U**tilization, **S**aturation, **E**rrors।

💡 **গড় কেন মিথ্যা বলে:** ১০০ জনের ৯৯ জন 100ms-এ পেল, ১ জন 10s-এ। গড় = ~200ms, "ঠিক আছে" মনে হবে। কিন্তু **p99 = 10s**, অর্থাৎ প্রতি ১০০ জনে একজন ভয়ংকর অভিজ্ঞতা পাচ্ছে। সবসময় percentile দেখুন।

---

## 20.3 Prometheus কীভাবে কাজ করে

```
          ┌────────────── Prometheus server ───────────────┐
          │  প্রতি 15s-এ /metrics "scrape" (টেনে আনে)        │
          │  Time-series database (TSDB)                    │
          │  Rule evaluation ─▶ Alert ─────────────┐         │
          └──────┬──────────────┬─────────────────┼─────────┘
       pull      │              │                 ▼
   ┌─────────────┴──┐  ┌────────┴────────┐  Alertmanager ─▶ Slack / Email / PagerDuty
   │ App /metrics   │  │ node_exporter   │
   │ (আপনার code)    │  │ (server metric) │       Grafana ◀── PromQL query ── (dashboard)
   └────────────────┘  └─────────────────┘
```

- **Pull model:** Prometheus নিজে প্রতিটি target-এর `/metrics` URL থেকে টেনে আনে।
- **Exporter:** যে জিনিস নিজে metric দেয় না, তার জন্য অনুবাদক: `node_exporter` (Linux server), `postgres_exporter`, `blackbox_exporter` (বাইরে থেকে URL/SSL পরীক্ষা)।
- **Alertmanager:** Alert-কে group, silence, route করে ঠিক জায়গায় পাঠায়।

### Metric দেখতে কেমন

```
# HELP http_requests_total Total HTTP requests
# TYPE http_requests_total counter
http_requests_total{method="GET",path="/api/products",status="200"} 10234
http_requests_total{method="POST",path="/api/checkout",status="500"} 17
```

নাম + **label** (`{key="value"}`) + মান। Label দিয়ে টুকরো টুকরো করে দেখা যায়।

| Metric type | আচরণ | উদাহরণ |
|---|---|---|
| **Counter** | শুধু বাড়ে (restart-এ ০) | মোট request, মোট error |
| **Gauge** | ওঠানামা করে | বর্তমান memory, queue-এর দৈর্ঘ্য |
| **Histogram** | মানগুলোকে bucket-এ গোনে | Request duration (percentile হিসাবের জন্য) |
| **Summary** | Client-এ percentile | (Histogram বেশি সুপারিশকৃত) |

⚠️ **Cardinality-র ফাঁদ:** Label-এ `user_id` বা `order_id`-এর মতো অসংখ্য মান রাখবেন না। প্রতিটি অনন্য label সমন্বয় = আলাদা time series। লাখো user = লাখো series = Prometheus-এর memory শেষ।

---

## 20.4 Docker Compose দিয়ে lab

`monitoring/compose.yaml`:

```yaml
services:
  prometheus:
    image: prom/prometheus:v3.5.0
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - ./alerts.yml:/etc/prometheus/alerts.yml:ro
    ports: ["9090:9090"]

  node-exporter:
    image: prom/node-exporter:v1.9.1
    ports: ["9100:9100"]

  alertmanager:
    image: prom/alertmanager:v0.28.1
    volumes:
      - ./alertmanager.yml:/etc/alertmanager/alertmanager.yml:ro
    ports: ["9093:9093"]

  grafana:
    image: grafana/grafana:12.1.0
    ports: ["3000:3000"]
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin123
```

(Image version গুলো লেখার সময়ের; Docker Hub-এ সর্বশেষ stable দেখে নিন।)

`prometheus.yml`:

```yaml
global:
  scrape_interval: 15s            # কত পরপর টানবে

rule_files:
  - /etc/prometheus/alerts.yml

alerting:
  alertmanagers:
    - static_configs:
        - targets: ["alertmanager:9093"]

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ["localhost:9090"]
  - job_name: node
    static_configs:
      - targets: ["node-exporter:9100"]
  - job_name: shop-api
    static_configs:
      - targets: ["host.docker.internal:8000"]   # আপনার app (Linux-এ extra_hosts লাগতে পারে)
```

```bash
docker compose up -d
```

- `http://localhost:9090` → Prometheus। **Status → Targets**-এ সব `UP` দেখুন।
- `http://localhost:9100/metrics` → node_exporter-এর কাঁচা metric।

---

## 20.5 PromQL: metric-এর প্রশ্নভাষা

Prometheus UI-এর **Graph** tab-এ চেষ্টা করুন:

```promql
up                                          # কোন target জীবিত (1) / মৃত (0)
node_memory_MemAvailable_bytes / 1024 / 1024   # available memory (MB)

# CPU ব্যবহার %
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Disk কত % ভরা
100 * (1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"})

# প্রতি সেকেন্ডে request (শেষ ৫ মিনিটের গড়)
sum(rate(http_requests_total[5m]))

# Error rate %
100 * sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))

# p95 latency
histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))

# disk ৪ ঘণ্টার মধ্যে ভরে যাবে? (ভবিষ্যদ্বাণী!)
predict_linear(node_filesystem_avail_bytes{mountpoint="/"}[1h], 4*3600) < 0
```

| অংশ | মানে |
|---|---|
| `{status=~"5.."}` | Label filter; `=~` = regex মিল (500–599) |
| `[5m]` | শেষ ৫ মিনিটের মান (range vector) |
| `rate()` | Counter থেকে প্রতি সেকেন্ডের হার (**counter-এ সবসময় rate ব্যবহার করুন**) |
| `sum by (x)` | x অনুযায়ী যোগফল |
| `avg`, `max`, `topk(5, ...)` | Aggregation |

---

## 20.6 নিজের app-এ metric যোগ করা

Python Flask উদাহরণ (`pip install prometheus-client`):

```python
from flask import Flask, request
from prometheus_client import Counter, Histogram, generate_latest, CONTENT_TYPE_LATEST
import time

app = Flask(__name__)

REQUESTS = Counter("http_requests_total", "Total requests", ["method", "path", "status"])
LATENCY = Histogram("http_request_duration_seconds", "Request latency", ["path"])

@app.before_request
def start_timer():
    request._start = time.time()

@app.after_request
def record(resp):
    LATENCY.labels(request.path).observe(time.time() - request._start)
    REQUESTS.labels(request.method, request.path, resp.status_code).inc()
    return resp

@app.get("/metrics")
def metrics():
    return generate_latest(), 200, {"Content-Type": CONTENT_TYPE_LATEST}
```

এখন `curl localhost:8000/metrics` দেখলেই আপনার নিজের metric। প্রায় সব ভাষা ও framework-এর জন্য তৈরি library আছে; অথবা OpenTelemetry (পরের module)।

---

## 20.7 Alert: ঘুমের মধ্যে কে জাগাবে?

`alerts.yml`:

```yaml
groups:
  - name: basic
    rules:
      - alert: InstanceDown
        expr: up == 0
        for: 2m                            # ২ মিনিট ধরে থাকলে তবেই (ক্ষণিকের ঝাঁকুনিতে না)
        labels:
          severity: critical
        annotations:
          summary: "{{ $labels.instance }} down"
          description: "{{ $labels.job }} ২ মিনিট ধরে সাড়া দিচ্ছে না।"

      - alert: HighErrorRate
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m]))
            / sum(rate(http_requests_total[5m])) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Error rate 5% ছাড়িয়েছে"
          runbook_url: "https://wiki.example.com/runbooks/high-error-rate"

      - alert: DiskWillFillIn4Hours
        expr: predict_linear(node_filesystem_avail_bytes{mountpoint="/"}[1h], 4*3600) < 0
        for: 10m
        labels:
          severity: warning
```

`alertmanager.yml`:

```yaml
route:
  receiver: slack-default
  group_by: [alertname, instance]
  group_wait: 30s                # একসাথে আসা alert গুলো জড়ো করো
  repeat_interval: 4h            # সমাধান না হলে ৪ ঘণ্টা পর আবার মনে করাও
  routes:
    - matchers: [severity="critical"]
      receiver: pagerduty-oncall

receivers:
  - name: slack-default
    slack_configs:
      - api_url: https://hooks.slack.com/services/XXX
        channel: "#alerts"
        send_resolved: true
  - name: pagerduty-oncall
    pagerduty_configs:
      - routing_key: <key>
```

### ভালো alert-এর নিয়ম (২০ বছরের ঘাম ঝরানো শিক্ষা)

- **লক্ষণের উপর alert, কারণের উপর না:** "ব্যবহারকারী error পাচ্ছে" (alert দিন) vs "CPU 80%" (dashboard-এ রাখুন; CPU বেশি কিন্তু সব ঠিক থাকলে কাউকে জাগানোর দরকার নেই)।
- **প্রতিটি page-যোগ্য alert actionable হতে হবে।** জেগে উঠে কিছু করার না থাকলে সেটা alert না।
- **প্রতিটি alert-এ runbook link।** রাত ৩টায় ঘুম চোখে পড়ে কী করতে হবে।
- **Alert fatigue** সবচেয়ে বড় শত্রু: দিনে ৫০টা অর্থহীন alert এলে আসল alert-টাও মানুষ উপেক্ষা করবে।

---

## 20.8 Grafana: সুন্দর dashboard

1. `http://localhost:3000` → `admin` / `admin123`
2. **Connections → Data sources → Add → Prometheus**, URL: `http://prometheus:9090` → Save & test
3. **Dashboards → New → Import** → ID **1860** (Node Exporter Full, community-র বিখ্যাত dashboard) → Prometheus বাছুন। সাথে সাথে CPU, memory, disk, network-এর পূর্ণ dashboard!
4. নিজের panel: **New dashboard → Add visualization** → PromQL লিখুন (যেমন error rate) → ধরন (Time series, Stat, Gauge) → Save।

### Dashboard design-এর নিয়ম

- উপরে: **service-এর স্বাস্থ্য** (RED: rate, error %, p95 latency), এক নজরে সবুজ/লাল
- মাঝে: dependency (database, cache, queue)
- নিচে: resource (CPU, memory, pod সংখ্যা)
- **Variable** (dropdown) দিয়ে একটা dashboard-এ সব environment/service
- Dashboard JSON Git-এ রাখুন (provisioning বা Grafana-র Git sync), যাতে হারিয়ে না যায়

---

## 20.9 Kubernetes-এ monitoring: kube-prometheus-stack

একটা Helm chart-এ সব: Prometheus Operator, Prometheus, Alertmanager, Grafana, node-exporter, kube-state-metrics, আর শত শত তৈরি dashboard ও alert।

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
kubectl get secret -n monitoring monitoring-grafana -o jsonpath="{.data.admin-password}" | base64 -d; echo
```

Operator-এর সাথে নিজের app scrape করতে **ServiceMonitor**:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: shop-api
  namespace: shop
  labels:
    release: monitoring              # Prometheus এই label-ওয়ালা ServiceMonitor খোঁজে
spec:
  selector:
    matchLabels: { app: shop-api }   # এই Service-এর
  endpoints:
    - port: http                     # Service-এর port-এর নাম
      path: /metrics
      interval: 15s
```

Alert rule-ও Kubernetes resource হিসেবে: **PrometheusRule**। তাই সব GitOps দিয়ে চালানো যায়।

### দীর্ঘমেয়াদি ও বড় পরিসরে

একটা Prometheus সাধারণত ১৫–৩০ দিনের data রাখে ও এক cluster দেখে। বহু cluster ও বছরের data-র জন্য: **Thanos**, **Grafana Mimir**, **VictoriaMetrics**, অথবা managed (Amazon Managed Prometheus, Grafana Cloud)।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] Metrics, logs, traces-এর পার্থক্য উপমা দিয়ে বলতে
- [ ] Golden signals, RED, USE ও percentile-এর গুরুত্ব ব্যাখ্যা করতে
- [ ] Prometheus-এর pull model, exporter, Alertmanager-এর ভূমিকা বলতে
- [ ] Counter, gauge, histogram-এর পার্থক্য ও cardinality-র ঝুঁকি বলতে
- [ ] `rate`, `sum by`, `histogram_quantile` দিয়ে PromQL লিখতে
- [ ] নিজের app-এ `/metrics` যোগ করতে
- [ ] Actionable alert ও Alertmanager route লিখতে
- [ ] Grafana dashboard import ও তৈরি করতে
- [ ] Kubernetes-এ kube-prometheus-stack ও ServiceMonitor ব্যবহার করতে

## 🧪 Practice

1. Compose lab চালু করে Node Exporter Full dashboard import করুন।
2. `stress` বা `yes > /dev/null &` দিয়ে CPU লোড দিয়ে graph উঠতে দেখুন (পরে `kill`)।
3. `node-exporter` container বন্ধ করে `InstanceDown` alert-কে Pending → Firing হতে দেখুন (Prometheus UI → Alerts)।
4. Free Slack workspace-এ webhook দিয়ে alert পৌঁছান।
5. `shop-api`-তে metric যোগ করে Grafana-য় RED dashboard বানান (rate, error %, p95)।
6. kind cluster-এ kube-prometheus-stack install করে Kubernetes dashboard গুলো ঘুরে দেখুন।

---

[⬅ পূর্ববর্তী: GitOps ও Argo CD](19-gitops-argocd.md) | [Course home](README.md) | [পরবর্তী: Logging ও Tracing ➡](21-logging-tracing-opentelemetry.md)
