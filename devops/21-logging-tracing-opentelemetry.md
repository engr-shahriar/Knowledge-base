# Module 21: Logging, Tracing ও OpenTelemetry

[⬅ পূর্ববর্তী: Prometheus ও Grafana](20-monitoring-prometheus-grafana.md) | [Course home](README.md) | [পরবর্তী: DevSecOps ➡](22-devsecops.md)

**Level:** Advanced · **সময়:** ৩.৫ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 21.1 কেন centralized logging?

১টা server হলে `ssh` করে `tail -f` চলে। কিন্তু ২০টা server আর ২০০টা pod হলে? Pod মরলে তার log-ও উধাও। আর একটা request যদি ৫টা service পার হয়, তার log ৫ জায়গায় ছড়ানো।

**সমাধান:** সব জায়গার log একটা কেন্দ্রীয় জায়গায় পাঠাও, যেখানে খোঁজা, filter ও alert করা যায়।

```
App/pod ─▶ stdout ─▶ Collector/agent (প্রতি node-এ) ─▶ Log storage ─▶ খোঁজা ও dashboard
                     (Fluent Bit, Alloy,             (Loki,           (Grafana,
                      Vector, OTel Collector)         Elasticsearch/   Kibana/
                                                      OpenSearch)      OpenSearch Dashboards)
```

| Stack | উপাদান | বৈশিষ্ট্য |
|---|---|---|
| **PLG / LGTM** | Grafana **Alloy** (collector) + **Loki** + Grafana | Log-এর শুধু label index করে, তাই সস্তা ও হালকা; Prometheus-এর মতো query |
| **ELK / EFK** | Elasticsearch + Logstash/Fluent Bit + Kibana | Full-text index, শক্তিশালী খোঁজা, কিন্তু ভারী ও ব্যয়বহুল |
| **OpenSearch** | Elasticsearch-এর open-source fork (AWS) | ELK-এর মতো |
| Cloud | CloudWatch Logs, Azure Monitor, Cloud Logging, Datadog | Managed |

💡 Loki-র পুরনো collector **Promtail** অবসরে গেছে; এখন **Grafana Alloy** (বা OpenTelemetry Collector) ব্যবহার করুন।

---

## 21.2 ভালো log লেখার নিয়ম

### ১. Structured log (JSON)

```
❌ 2026-12-21 10:15:02 Payment failed for user 4411 order 812 after 3 tries
✅ {"ts":"2026-12-21T10:15:02Z","level":"error","msg":"payment failed","user_id":4411,"order_id":812,"attempts":3,"trace_id":"4bf92f3577b34da6"}
```

JSON হলে machine field ধরে খুঁজতে পারে: "order_id=812-এর সব log", "level=error গত ১ ঘণ্টায় service অনুযায়ী"।

```python
import json, logging, sys

class JsonFormatter(logging.Formatter):
    def format(self, r):
        return json.dumps({"ts": self.formatTime(r), "level": r.levelname.lower(),
                           "msg": r.getMessage(), "logger": r.name,
                           **getattr(r, "extra_fields", {})})

h = logging.StreamHandler(sys.stdout)
h.setFormatter(JsonFormatter())
log = logging.getLogger("shop"); log.addHandler(h); log.setLevel(logging.INFO)

log.error("payment failed", extra={"extra_fields": {"order_id": 812, "attempts": 3}})
```

### ২. Log level ঠিকমতো

| Level | কখন |
|---|---|
| DEBUG | Development-এ বিস্তারিত (production-এ সাধারণত বন্ধ) |
| INFO | স্বাভাবিক গুরুত্বপূর্ণ ঘটনা: "order created" |
| WARN | অস্বাভাবিক কিন্তু সামলানো গেছে: "retry 2/3" |
| ERROR | কাজ ব্যর্থ, মনোযোগ দরকার |
| FATAL | App চলতে পারছে না |

### ৩. Container-এ stdout-এ লিখুন

File-এ না, **stdout/stderr**-এ। Docker/Kubernetes সেটা ধরে রাখে, collector সেখান থেকে তোলে (12-factor app নীতি)।

### ৪. ⚠️ Secret ও ব্যক্তিগত তথ্য log করবেন না

Password, token, card number, NID কখনো না। Log অনেক মানুষ পড়ে, অনেক দিন থাকে।

### ৫. Correlation/trace ID

প্রতিটি request-এ একটা অনন্য ID, যা সব service-এর log-এ যায়। তাহলে এক ID দিয়ে পুরো যাত্রার log পাওয়া যায়।

---

## 21.3 Loki + Alloy lab (Compose)

Module 20-এর `monitoring/compose.yaml`-এ যোগ করুন:

```yaml
  loki:
    image: grafana/loki:3.5.0
    command: -config.file=/etc/loki/local-config.yaml
    ports: ["3100:3100"]

  alloy:
    image: grafana/alloy:v1.10.0
    command: run /etc/alloy/config.alloy
    volumes:
      - ./config.alloy:/etc/alloy/config.alloy:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro    # Docker container খুঁজতে
```

`config.alloy` (Alloy-এর নিজস্ব config ভাষা):

```alloy
// Docker-এর সব container খুঁজে বের করো
discovery.docker "local" {
  host = "unix:///var/run/docker.sock"
}

// container-এর নাম label হিসেবে যোগ করো
discovery.relabel "names" {
  targets = discovery.docker.local.targets
  rule {
    source_labels = ["__meta_docker_container_name"]
    regex         = "/(.*)"
    target_label  = "container"
  }
}

// তাদের log পড়ো
loki.source.docker "containers" {
  host       = "unix:///var/run/docker.sock"
  targets    = discovery.relabel.names.output
  forward_to = [loki.write.local.receiver]
}

// Loki-তে পাঠাও
loki.write "local" {
  endpoint {
    url = "http://loki:3100/loki/api/v1/push"
  }
}
```

Grafana → Data sources → **Loki**, URL `http://loki:3100` → **Explore**।

### LogQL: log খোঁজার ভাষা

```logql
{container="shop-api"}                                 # একটা container-এর সব log
{container="shop-api"} |= "error"                      # লেখায় "error" আছে
{container="shop-api"} != "health"                     # health check-এর log বাদ
{container="shop-api"} | json | level="error"          # JSON parse করে field দিয়ে filter
{container="shop-api"} | json | order_id="812"

# metric বানানো: প্রতি মিনিটে error সংখ্যা
sum by (container) (count_over_time({container=~".+"} | json | level="error" [1m]))
```

`{...}` = **stream selector** (label দিয়ে, দ্রুত), তারপর `|` দিয়ে **filter/parser**। নিয়ম: আগে label দিয়ে যতটা সম্ভব সরু করুন, তারপর লেখায় খুঁজুন।

⚠️ Loki-তে label কম ও স্থির রাখুন (service, namespace, level)। `user_id`-এর মতো জিনিস label-এ না, log-এর ভেতরে রাখুন (Prometheus-এর সেই cardinality নিয়ম)।

### Kubernetes-এ

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm upgrade --install loki grafana/loki -n logging --create-namespace -f loki-values.yaml
helm upgrade --install alloy grafana/alloy -n logging -f alloy-values.yaml   # DaemonSet হিসেবে প্রতি node-এ
```

Alloy DaemonSet প্রতিটি node-এ বসে সেই node-এর সব pod-এর log তুলে namespace, pod, container label সহ Loki-তে পাঠায়।

---

## 21.4 Distributed tracing

ধরুন checkout ৩ সেকেন্ড নিচ্ছে। Request যায়: frontend → api → inventory → payment → database। কোথায় দেরি?

**Trace** = একটা request-এর পুরো যাত্রা। প্রতিটি ধাপ = একটা **span** (নাম, শুরু, সময়কাল, attribute)।

```
Trace 4bf92f35...  (মোট 3120ms)
├─ frontend  GET /checkout                    ████████████████████████ 3120ms
│  └─ api    POST /orders                       ███████████████████████ 3050ms
│     ├─ inventory  check stock                 █ 45ms
│     ├─ payment    charge card                   ████████████████████ 2900ms  ◀ এখানেই!
│     │  └─ HTTP POST bank-gateway                ███████████████████ 2870ms
│     └─ db  INSERT orders                                            █ 12ms
```

এক নজরে উত্তর: bank gateway ধীর। Log ঘেঁটে এটা বের করতে ঘণ্টা লাগত।

Context কীভাবে service থেকে service-এ যায়? HTTP header `traceparent` (W3C standard)-এ trace ID পাঠানো হয়।

---

## 21.5 OpenTelemetry (OTel): একটাই মান

আগে প্রতিটি vendor (Datadog, New Relic, Jaeger)-এর নিজস্ব library ছিল। Vendor বদলাতে পুরো code বদলাতে হতো। **OpenTelemetry** (CNCF) হলো metrics, logs, traces সংগ্রহের **একটা vendor-নিরপেক্ষ মান**: একবার instrument করুন, যেকোনো backend-এ পাঠান।

```
App (OTel SDK / auto-instrumentation)
      │  OTLP protocol (port 4317 gRPC / 4318 HTTP)
      ▼
OTel Collector  ── receive → process (batch, filter, attribute যোগ) → export
      │
      ├─▶ Tempo / Jaeger   (traces)
      ├─▶ Prometheus/Mimir (metrics)
      └─▶ Loki             (logs)
```

### Python app-এ auto-instrumentation (code প্রায় না বদলে)

```bash
pip install opentelemetry-distro opentelemetry-exporter-otlp
opentelemetry-bootstrap -a install      # ব্যবহৃত library (flask, requests, psycopg) চিনে instrumentation install

export OTEL_SERVICE_NAME=shop-api
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
export OTEL_TRACES_EXPORTER=otlp
opentelemetry-instrument gunicorn -b 0.0.0.0:8000 app:app
```

ব্যস! প্রতিটি HTTP request, outgoing call, database query নিজে নিজে span হয়ে যাবে। Java, Node, .NET, Go সবার জন্য একই রকম ব্যবস্থা আছে। Kubernetes-এ **OpenTelemetry Operator** annotation দিয়েই pod-এ auto-instrumentation ঢুকিয়ে দেয়।

### Manual span (ব্যবসায়িক ধাপ মাপতে)

```python
from opentelemetry import trace
tracer = trace.get_tracer("shop")

def checkout(order):
    with tracer.start_as_current_span("calculate-discount") as span:
        span.set_attribute("order.id", order.id)
        span.set_attribute("order.items", len(order.items))
        ...
```

### Lab: Tempo বা Jaeger

সবচেয়ে সহজ: Jaeger all-in-one (OTLP সরাসরি নেয়):

```bash
docker run -d --name jaeger -p 16686:16686 -p 4317:4317 -p 4318:4318 jaegertracing/jaeger:latest
```

App চালিয়ে কয়েকটা request করুন, তারপর `http://localhost:16686`-এ `shop-api` বেছে trace দেখুন।

Grafana stack-এ **Tempo** ব্যবহার করলে সবচেয়ে বড় লাভ: **metric → log → trace একসাথে লাফানো**। Grafana-য় latency graph-এ spike দেখলেন → click → সেই সময়ের trace (exemplar) → trace-এর span থেকে → সেই trace_id-এর log। একেই বলে সত্যিকারের observability।

---

## 21.6 Incident-এ observability ব্যবহার: একটা গল্প

**রাত ১১:৪০, alert:** `HighErrorRate` (checkout 7%)।

1. **Metrics (Grafana):** Error শুরু ১১:৩২ থেকে, শুধু `payment` service-এ। Latency p99 বেড়ে ৮ সেকেন্ড। ১১:৩০-এ একটা deploy হয়েছিল (Grafana annotation)।
2. **Traces (Tempo):** ধীর trace গুলোতে `payment → db SELECT` span ৭ সেকেন্ড।
3. **Logs (Loki):** `{app="payment"} | json | level="error"` → `"query timeout: missing index on payments.order_id"`।
4. **সিদ্ধান্ত:** নতুন version-এর migration একটা index মুছে দিয়েছে। Argo CD-তে `git revert` → ৪ মিনিটে rollback → error ০%।
5. **পরের দিন:** Postmortem (Module 23)।

মোট সময়: ১৫ মিনিট। Observability না থাকলে: সম্ভবত সারা রাত।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] Centralized logging কেন দরকার ও Loki vs ELK-এর পার্থক্য বলতে
- [ ] Structured JSON log, ঠিক log level ও correlation ID ব্যবহার করতে
- [ ] Alloy দিয়ে container log Loki-তে পাঠাতে ও LogQL দিয়ে খুঁজতে
- [ ] Trace, span ও context propagation ব্যাখ্যা করতে
- [ ] OpenTelemetry কেন গুরুত্বপূর্ণ বলতে ও auto-instrumentation চালু করতে
- [ ] Metric → trace → log ধরে একটা incident-এর মূল কারণ খুঁজতে

## 🧪 Practice

1. `shop-api`-তে JSON logging যোগ করুন।
2. Loki + Alloy চালু করে Grafana Explore-এ `| json | level="error"` দিয়ে খুঁজুন।
3. LogQL দিয়ে প্রতি মিনিটে error সংখ্যার graph বানিয়ে dashboard-এ যোগ করুন।
4. Jaeger চালু করে `shop-api`-কে OTel auto-instrumentation দিয়ে চালান। একটা endpoint-এ ইচ্ছে করে `time.sleep(2)` দিয়ে trace-এ দেখুন।
5. চ্যালেঞ্জ: দুটো service বানান (একটা অন্যটাকে `requests` দিয়ে call করে), trace-এ দুটো service একসাথে দেখুন।

---

[⬅ পূর্ববর্তী: Prometheus ও Grafana](20-monitoring-prometheus-grafana.md) | [Course home](README.md) | [পরবর্তী: DevSecOps ➡](22-devsecops.md)
