# Module 19: GitOps ও Argo CD

[⬅ পূর্ববর্তী: Helm ও Kustomize](18-helm-kustomize.md) | [Course home](README.md) | [পরবর্তী: Monitoring: Prometheus ও Grafana ➡](20-monitoring-prometheus-grafana.md)

**Level:** Advanced · **সময়:** ৩ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 19.1 GitOps কী?

এখন পর্যন্ত deploy মানে ছিল CI pipeline থেকে `kubectl apply` বা `helm upgrade` চালানো (**push model**)। সমস্যা:

- CI-র কাছে production cluster-এর admin চাবি থাকে (নিরাপত্তা ঝুঁকি)
- কেউ হাতে `kubectl edit` করলে Git আর cluster-এর মধ্যে মিল থাকে না, কেউ জানেও না
- "এখন production-এ ঠিক কী চলছে?" প্রশ্নের নির্ভরযোগ্য উত্তর নেই

**GitOps**-এর মূল নীতি:

1. **Git-ই একমাত্র সত্য:** পুরো desired state (সব manifest) Git-এ।
2. **Declarative:** YAML/Helm/Kustomize।
3. **Pull model:** Cluster-এর ভেতরে একটা agent (Argo CD বা Flux) Git দেখতে থাকে ও নিজে নিজে টেনে এনে প্রয়োগ করে।
4. **নিরন্তর মিলানো (reconcile):** কেউ হাতে কিছু বদলালে agent আবার Git-এর অবস্থায় ফিরিয়ে আনে।

**উপমা:** Git হলো বাড়ির **নকশা**, Argo CD হলো একজন **কেয়ারটেকার** যে প্রতি কয়েক মিনিটে বাড়ি ঘুরে নকশার সাথে মিলিয়ে দেখে। কেউ দেয়ালের রং বদলালে সে আবার নকশার রঙে ফিরিয়ে দেয়। বাড়ি বদলাতে চাইলে নকশা বদলাতে হবে (PR)।

```
Developer ─▶ App repo ─▶ CI: test, build image, push ghcr.io/…:a1b2c3
                              │
                              ▼  (image tag update-এর commit/PR)
                         Config repo (GitOps repo)
                         k8s/overlays/prod: image tag = a1b2c3
                              ▲
                              │ pull (প্রতি ৩ মিনিট বা webhook)
                    ┌─────────┴──────────┐
                    │  Argo CD (cluster-এর ভেতরে) │ ─▶ apply ─▶ Deployment updated
                    └────────────────────┘
```

| সুবিধা | কেন |
|---|---|
| নিরাপত্তা | CI-র cluster access লাগে না |
| Audit | প্রতিটি deploy = একটা Git commit (কে, কখন, কেন, কে approve করেছে) |
| Rollback | `git revert` |
| Disaster recovery | নতুন cluster বানিয়ে Argo CD-কে একই repo দেখান, সব ফিরে আসবে |
| Drift detection | হাতে করা পরিবর্তন ধরা পড়ে |

GitOps tool: **Argo CD** (সবচেয়ে জনপ্রিয়, সুন্দর UI) ও **Flux** (হালকা, CLI-কেন্দ্রিক)। দুটোই CNCF graduated।

---

## 19.2 Argo CD install

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get pods -n argocd -w          # সব Running হওয়া পর্যন্ত অপেক্ষা
```

(Production-এ official Helm chart `argo/argo-cd` দিয়ে, নির্দিষ্ট version-এ install করুন।)

UI খোলা:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
# admin password:
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

Browser-এ `https://localhost:8080`, user `admin`। (Self-signed certificate-এর সতর্কতা উপেক্ষা করুন।)

CLI:

```bash
# Linux
curl -sSL -o argocd https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
sudo install -m 555 argocd /usr/local/bin/argocd
argocd login localhost:8080 --username admin --insecure
argocd account update-password
```

---

## 19.3 প্রথম Application

GitHub-এ একটা **config repo** বানান (যেমন `shop-gitops`), তাতে Module 18-এর Kustomize কাঠামো:

```
shop-gitops/
└── apps/
    └── shop-api/
        ├── base/...
        └── overlays/
            ├── dev/
            └── prod/
```

`argocd/shop-api-dev.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: shop-api-dev
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/<you>/shop-gitops.git
    targetRevision: main                       # কোন branch/tag
    path: apps/shop-api/overlays/dev           # repo-র কোন folder
  destination:
    server: https://kubernetes.default.svc     # এই cluster নিজেই
    namespace: shop-dev
  syncPolicy:
    automated:
      prune: true          # Git থেকে মুছলে cluster থেকেও মুছো
      selfHeal: true       # হাতে বদলালে Git-এ ফিরিয়ে আনো
    syncOptions:
      - CreateNamespace=true
```

```bash
kubectl apply -f argocd/shop-api-dev.yaml
argocd app list
argocd app get shop-api-dev
```

UI-তে app-টা একটা গাছের মতো দেখাবে: Application → Deployment → ReplicaSet → Pod, সাথে Service।

### দুটো অবস্থা বুঝুন

| অবস্থা | মান | মানে |
|---|---|---|
| **Sync status** | `Synced` / `OutOfSync` | Cluster কি Git-এর সাথে মিলছে? |
| **Health status** | `Healthy` / `Progressing` / `Degraded` / `Missing` | App কি আসলে ঠিকমতো চলছে? |

### Self-heal পরীক্ষা

```bash
kubectl scale deploy -n shop-dev shop-api --replicas=10
kubectl get deploy -n shop-dev -w      # কয়েক সেকেন্ডের মধ্যে Argo CD আবার Git-এর মানে ফিরিয়ে আনবে
```

### Deploy করা = Git-এ commit

```bash
cd shop-gitops/apps/shop-api/overlays/dev
kustomize edit set image ghcr.io/<you>/shop-api=ghcr.io/<you>/shop-api:1.5.0
git commit -am "deploy(dev): shop-api 1.5.0" && git push
```

Argo CD কয়েক মিনিটের মধ্যে (webhook দিলে সাথে সাথে) নতুন version বসাবে। Rollback = `git revert HEAD && git push`।

---

## 19.4 CI ও GitOps জোড়া লাগানো

App repo-র GitHub Actions-এ, image push-এর পর config repo-তে tag update:

```yaml
  update-gitops:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          repository: <you>/shop-gitops
          token: ${{ secrets.GITOPS_TOKEN }}       # config repo-তে লেখার অনুমতিওয়ালা token
      - name: Image tag বদলাও
        run: |
          cd apps/shop-api/overlays/dev
          kustomize edit set image ghcr.io/<you>/shop-api=ghcr.io/<you>/shop-api:${{ github.sha }}
          git config user.name "ci-bot"
          git config user.email "ci-bot@users.noreply.github.com"
          git commit -am "deploy(dev): shop-api ${{ github.sha }}"
          git push
```

**Promotion** (dev → staging → prod): prod-এর জন্য সরাসরি push না করে **PR** খুলুন; reviewer merge করলেই production deploy। Merge button-ই আপনার approval gate।

বিকল্প: **Argo CD Image Updater** registry দেখে নিজে নিজে নতুন tag Git-এ লিখে দেয়।

---

## 19.5 অনেক app সামলানো: App of Apps ও ApplicationSet

৫০টা service × ৩ পরিবেশ = ১৫০টা Application YAML হাতে লেখা ঝামেলা।

### App of Apps

একটা "মূল" Application যার folder-এ বাকি সব Application-এর YAML। মূলটা apply করলে বাকি সব নিজে নিজে আসে। নতুন cluster bootstrap করতে দারুণ।

### ApplicationSet: একটা template থেকে অনেক Application

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: shop-services
  namespace: argocd
spec:
  generators:
    - git:
        repoURL: https://github.com/<you>/shop-gitops.git
        revision: main
        directories:
          - path: apps/*/overlays/dev          # প্রতিটি app-এর dev folder খুঁজে নাও
  template:
    metadata:
      name: "{{path[1]}}-dev"                  # path-এর দ্বিতীয় অংশ = app-এর নাম
    spec:
      project: default
      source:
        repoURL: https://github.com/<you>/shop-gitops.git
        targetRevision: main
        path: "{{path}}"
      destination:
        server: https://kubernetes.default.svc
        namespace: "{{path[1]}}-dev"
      syncPolicy:
        automated: { prune: true, selfHeal: true }
        syncOptions: [CreateNamespace=true]
```

নতুন service যোগ করা = শুধু Git-এ নতুন folder। Argo CD নিজে Application বানাবে। Cluster generator দিয়ে একই app অনেক cluster-এ পাঠানো যায়।

---

## 19.6 উন্নত বিষয়

### Sync wave ও hook: ক্রম নিয়ন্ত্রণ

```yaml
metadata:
  annotations:
    argocd.argoproj.io/sync-wave: "-1"         # ছোট সংখ্যা আগে (যেমন namespace, CRD, secret)
---
# database migration: নতুন version বসানোর আগে একবার
metadata:
  annotations:
    argocd.argoproj.io/hook: PreSync
    argocd.argoproj.io/hook-delete-policy: HookSucceeded
```

### Secret কীভাবে GitOps-এ?

Secret YAML Git-এ রাখা যায় না। সমাধান (Module 22-এ বিস্তারিত):
- **External Secrets Operator**: Git-এ শুধু "AWS Secrets Manager-এর এই secret আনো" লেখা, আসল মান cloud-এ।
- **Sealed Secrets**: Encrypt করা secret Git-এ, শুধু cluster decrypt করতে পারে।
- **SOPS**: File encrypt করে Git-এ।

### Progressive delivery: Argo Rollouts

সাধারণ Deployment-এর বদলে **Rollout** resource: canary (১০% → ৩০% → ১০০%) বা blue-green, আর প্রতিটি ধাপে Prometheus metric দেখে নিজে নিজে সিদ্ধান্ত: error বাড়লে স্বয়ংক্রিয় rollback।

```yaml
  strategy:
    canary:
      steps:
        - setWeight: 10
        - pause: { duration: 5m }
        - analysis: { templates: [{ templateName: error-rate }] }
        - setWeight: 50
        - pause: { duration: 10m }
```

### Project ও RBAC

**AppProject** দিয়ে সীমা: "team-payments শুধু `payments-*` namespace-এ, শুধু এই repo থেকে deploy করতে পারবে।" SSO (GitHub/Google/Okta) দিয়ে login।

---

## 19.7 Argo CD vs Flux (সংক্ষেপে)

| | Argo CD | Flux |
|---|---|---|
| UI | চমৎকার built-in | নেই (তৃতীয় পক্ষের আছে) |
| মডেল | Application CRD | GitRepository + Kustomization/HelmRelease CRD |
| Multi-cluster | এক Argo CD থেকে অনেক cluster | প্রতিটি cluster-এ নিজস্ব Flux |
| শেখা | সহজ (UI সাহায্য করে) | Kubernetes-native, CLI-কেন্দ্রিক |

দুটোই চমৎকার; team-এর পছন্দমতো বাছুন। চাকরির বাজারে Argo CD বেশি চাওয়া হয়।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] GitOps-এর চারটি নীতি ও push vs pull model ব্যাখ্যা করতে
- [ ] Argo CD install করে UI ও CLI দিয়ে login করতে
- [ ] Application লিখে automated sync, prune, selfHeal চালু করতে
- [ ] Sync status ও health status-এর পার্থক্য বলতে
- [ ] CI থেকে config repo-তে image tag update করে deploy করতে, আর `git revert` দিয়ে rollback করতে
- [ ] App of Apps ও ApplicationSet কখন লাগে বলতে
- [ ] GitOps-এ secret সামলানোর উপায় বলতে

## 🧪 Practice

1. kind cluster-এ Argo CD install করুন।
2. `shop-gitops` repo বানিয়ে dev overlay-র জন্য Application চালান। UI-তে গাছ দেখুন।
3. `kubectl` দিয়ে হাতে replicas বদলে self-heal দেখুন।
4. Image tag বদলে push করুন, deploy দেখুন। তারপর `git revert` করে rollback করুন।
5. ApplicationSet দিয়ে দুটো app (`shop-api`, `frontend`) নিজে নিজে তৈরি হওয়া দেখুন।
6. চ্যালেঞ্জ: Module 11-এর CI-তে `update-gitops` job যোগ করে পূর্ণ "push থেকে deploy" চক্র সম্পন্ন করুন।

---

[⬅ পূর্ববর্তী: Helm ও Kustomize](18-helm-kustomize.md) | [Course home](README.md) | [পরবর্তী: Monitoring: Prometheus ও Grafana ➡](20-monitoring-prometheus-grafana.md)
