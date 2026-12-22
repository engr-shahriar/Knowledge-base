# Module 18: Helm ও Kustomize (Kubernetes YAML সামলানো)

[⬅ পূর্ববর্তী: Kubernetes Advanced](17-kubernetes-advanced.md) | [Course home](README.md) | [পরবর্তী: GitOps ও Argo CD ➡](19-gitops-argocd.md)

**Level:** Advanced · **সময়:** ৩ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 18.1 সমস্যা: YAML-এর জঙ্গল

একটা app-এর জন্য লাগে Deployment, Service, HTTPRoute, ConfigMap, HPA, PDB... ৭–১০টা YAML। এবার dev, staging, prod তিনটা পরিবেশ, প্রতিটায় সামান্য পার্থক্য (replicas, image tag, domain)। Copy-paste করলে ৩০টা file, আর একটায় পরিবর্তন করতে ভুলে গেলে সমস্যা।

দুটো জনপ্রিয় সমাধান:

| | **Helm** | **Kustomize** |
|---|---|---|
| পদ্ধতি | **Template** (ফাঁকা জায়গা পূরণ) | **Overlay/patch** (মূল YAML-এর উপর পরিবর্তনের স্তর) |
| উপমা | ফর্ম: নাম, ঠিকানার ঘর পূরণ করুন | স্বচ্ছ কাগজ: মূল নকশার উপর রেখে শুধু পরিবর্তন আঁকুন |
| Package ও share | হ্যাঁ, "chart" (Kubernetes-এর apt/npm) | না, শুধু নিজের YAML |
| Install | আলাদা tool | `kubectl`-এর ভেতরেই (`kubectl apply -k`) |
| সবচেয়ে ভালো | তৃতীয় পক্ষের software install (Prometheus, cert-manager) ও জটিল নিজের app | নিজের app-এর সহজ পরিবেশভিত্তিক পার্থক্য |

💡 বাস্তবে অনেক team দুটোই ব্যবহার করে: বাইরের জিনিস Helm দিয়ে, নিজের app Kustomize বা Helm দিয়ে।

---

## 18.2 Helm: Kubernetes-এর package manager

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4 | bash   # Linux
# Windows: winget install Helm.Helm
helm version
```

(Helm 4 নভেম্বর ২০২৫-এ এসেছে; প্রতিদিনের command গুলো Helm 3-এর মতোই।)

### শব্দভাণ্ডার

| শব্দ | মানে |
|---|---|
| **Chart** | একটা app-এর সব Kubernetes template-এর প্যাকেট |
| **Values** | Template-এ বসানোর মান (`values.yaml`) |
| **Release** | Cluster-এ install করা chart-এর একটা instance |
| **Repository** | Chart-এর দোকান (HTTP বা OCI registry) |

### অন্যের chart install করা

```bash
helm repo add podinfo https://stefanprodan.github.io/podinfo   # দোকান যোগ (podinfo = শেখার জন্য জনপ্রিয় ছোট demo app)
helm repo update
helm search repo podinfo                                      # খোঁজো
helm show values podinfo/podinfo > podinfo-values.yaml        # কী কী বদলানো যায় দেখো

helm install demo podinfo/podinfo -n shop --create-namespace \
  --set replicaCount=2 \
  --set ui.message="Hello from Helm"
# ব্যাখ্যা: release নাম "demo", chart "podinfo/podinfo", namespace shop, দুটো value override

helm list -A                       # সব release
helm status demo -n shop
helm upgrade demo podinfo/podinfo -n shop -f my-values.yaml   # value file দিয়ে update
helm history demo -n shop          # প্রতিটি revision
helm rollback demo 1 -n shop       # revision 1-এ ফেরো
helm uninstall demo -n shop
```

**OCI registry থেকে** (আধুনিক পদ্ধতি, repo add লাগে না):

```bash
helm install gw oci://docker.io/envoyproxy/gateway-helm --version <version> -n envoy-gateway-system --create-namespace
```

💡 `helm upgrade --install` = না থাকলে install, থাকলে upgrade। CI/CD-তে সবসময় এটাই ব্যবহার করুন। সাথে `--atomic` (fail করলে নিজে rollback) ও `--wait`।

⚠️ Production-এ সবসময় `--version` দিয়ে chart version pin করুন, ঠিক Docker image-এর মতো।

---

## 18.3 নিজের Helm chart বানানো

```bash
helm create shop-api
```

```
shop-api/
├── Chart.yaml           ◀ chart-এর নাম, version
├── values.yaml          ◀ default মান
├── templates/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── hpa.yaml
│   ├── _helpers.tpl     ◀ পুনর্ব্যবহারযোগ্য template টুকরো
│   └── NOTES.txt        ◀ install-এর পরে দেখানো বার্তা
└── charts/              ◀ dependency chart
```

`Chart.yaml`:
```yaml
apiVersion: v2
name: shop-api
version: 0.1.0           # chart-এর version (template বদলালে বাড়ান)
appVersion: "1.4.2"      # app-এর version (তথ্য)
```

`values.yaml` (সরলীকৃত):
```yaml
replicaCount: 2
image:
  repository: ghcr.io/myorg/shop-api
  tag: "1.4.2"
service:
  port: 8000
env:
  APP_ENV: production
resources:
  requests: { cpu: 100m, memory: 128Mi }
  limits: { memory: 256Mi }
autoscaling:
  enabled: false
  maxReplicas: 10
```

`templates/deployment.yaml` (সরলীকৃত):
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}                       # release-এর নাম বসবে
  labels:
    app: {{ .Chart.Name }}
spec:
  {{- if not .Values.autoscaling.enabled }}       # HPA থাকলে replicas দেব না
  replicas: {{ .Values.replicaCount }}
  {{- end }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}
    spec:
      containers:
        - name: api
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          ports:
            - containerPort: {{ .Values.service.port }}
          env:
            {{- range $key, $val := .Values.env }}    # loop
            - name: {{ $key }}
              value: {{ $val | quote }}               # pipe: মানকে "" এর ভেতরে রাখো
            {{- end }}
          resources:
            {{- toYaml .Values.resources | nindent 12 }}   # YAML block ১২ space indent করে বসাও
```

| Template syntax | মানে |
|---|---|
| `{{ .Values.x }}` | values.yaml থেকে মান |
| `{{ .Release.Name }}`, `.Release.Namespace` | Release-এর তথ্য |
| `{{- ... }}` | আগের whitespace/নতুন লাইন মুছে দাও |
| `if / else / end` | শর্ত |
| `range` | Loop |
| `\| quote`, `\| default "x"`, `\| upper` | Function (pipe দিয়ে) |
| `toYaml ... \| nindent N` | Object-কে YAML বানিয়ে indent |

### পরীক্ষা ও install

```bash
helm lint ./shop-api                                   # ভুল খোঁজো
helm template my-api ./shop-api                        # শুধু YAML বানিয়ে দেখাও (cluster-এ যায় না)
helm template my-api ./shop-api --set replicaCount=5 | grep replicas
helm install my-api ./shop-api -n shop --dry-run --debug   # server-এর সাথে যাচাই
helm upgrade --install my-api ./shop-api -n shop -f values-prod.yaml --atomic --wait
```

`values-prod.yaml` (শুধু পার্থক্য):
```yaml
replicaCount: 4
image:
  tag: "1.5.0"
autoscaling:
  enabled: true
```

### Chart publish (OCI)

```bash
helm package ./shop-api                                # shop-api-0.1.0.tgz
helm push shop-api-0.1.0.tgz oci://ghcr.io/myorg/charts
```

---

## 18.4 Kustomize: patch-এর স্তর

কোনো template ভাষা নেই, সাধারণ বৈধ YAML। `kubectl`-এর ভেতরেই আছে।

```
k8s/
├── base/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── kustomization.yaml
└── overlays/
    ├── dev/
    │   └── kustomization.yaml
    └── prod/
        ├── kustomization.yaml
        └── replicas-patch.yaml
```

`base/kustomization.yaml`:
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
  - service.yaml
labels:
  - pairs:
      app.kubernetes.io/part-of: shop
```

`overlays/prod/kustomization.yaml`:
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: shop-prod                    # সব resource এই namespace-এ
resources:
  - ../../base                           # base নাও
namePrefix: prod-                        # সব নামের আগে "prod-"
images:
  - name: ghcr.io/myorg/shop-api         # এই image-এর
    newTag: "1.5.0"                      # tag বদলাও
patches:
  - path: replicas-patch.yaml
configMapGenerator:
  - name: api-config
    literals:
      - APP_ENV=production
      - LOG_LEVEL=warn
```

`overlays/prod/replicas-patch.yaml` (শুধু যা বদলাবে):
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop-api          # base-এর কোন resource
spec:
  replicas: 4
```

```bash
kubectl kustomize k8s/overlays/prod       # চূড়ান্ত YAML দেখাও
kubectl apply -k k8s/overlays/prod        # apply করো
kubectl diff -k k8s/overlays/prod         # cluster-এ যা আছে তার সাথে পার্থক্য
```

💡 `configMapGenerator` নামের শেষে একটা hash যোগ করে (`api-config-7f9c2`)। ConfigMap বদলালে নাম বদলায়, ফলে Deployment নিজে নিজে নতুন pod চালায়। Config বদলেও pod পুরনো config নিয়ে বসে থাকার সমস্যা থাকে না।

CI-তে image tag বদলাতে:

```bash
cd k8s/overlays/prod
kustomize edit set image ghcr.io/myorg/shop-api=ghcr.io/myorg/shop-api:${GIT_SHA}
```

---

## 18.5 কোনটা বেছে নেবেন? (Architect-এর পরামর্শ)

| পরিস্থিতি | পছন্দ |
|---|---|
| Prometheus, cert-manager, Redis ইত্যাদি install | Helm (vendor-এর chart) |
| নিজের ১০–২০টা সাধারণ microservice, শুধু পরিবেশ অনুযায়ী পার্থক্য | Kustomize (সহজ, পড়তে পরিষ্কার) |
| অনেক team-এর জন্য একটা "standard app" ছাঁচ | Helm chart (একটা common chart, প্রতিটি service শুধু values দেয়) |
| বাইরের Helm chart-এ এমন পরিবর্তন যা values-এ নেই | Helm + Kustomize (`helmCharts` বা post-render) |

⚠️ Helm template-এ অতিরিক্ত logic (if-এর ভেতরে if, জটিল function) ঢোকাবেন না। ৬ মাস পর কেউ পড়তে পারবে না। সরল রাখুন।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] Helm ও Kustomize-এর পদ্ধতিগত পার্থক্য উপমা দিয়ে বলতে
- [ ] Helm repo/OCI থেকে chart install, upgrade, rollback, uninstall করতে
- [ ] নিজের chart বানিয়ে values, `if`, `range`, `toYaml` ব্যবহার করতে
- [ ] `helm lint`, `helm template`, `--dry-run` দিয়ে পরীক্ষা করতে
- [ ] Kustomize base + overlay দিয়ে dev/prod আলাদা করতে
- [ ] `configMapGenerator`-এর hash কেন দরকারি ব্যাখ্যা করতে

## 🧪 Practice

1. Helm দিয়ে podinfo install করুন, একটা value বদলে upgrade, তারপর rollback করুন। `helm history` দেখুন।
2. `shop-api`-এর জন্য Helm chart বানান, `values-dev.yaml` ও `values-prod.yaml` দিয়ে দুটো namespace-এ install করুন।
3. একই app-এর জন্য Kustomize base + dev/prod overlay বানান। `kubectl kustomize` output তুলনা করুন।
4. ConfigMap-এর একটা মান বদলে `apply -k` করুন, দেখুন pod নিজে নিজে নতুন হচ্ছে।
5. Chart ghcr.io-তে push করুন।

---

[⬅ পূর্ববর্তী: Kubernetes Advanced](17-kubernetes-advanced.md) | [Course home](README.md) | [পরবর্তী: GitOps ও Argo CD ➡](19-gitops-argocd.md)
