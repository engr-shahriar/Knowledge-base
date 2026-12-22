# Module 16: Kubernetes Basics

[⬅ পূর্ববর্তী: Ansible](15-ansible.md) | [Course home](README.md) | [পরবর্তী: Kubernetes Advanced ➡](17-kubernetes-advanced.md)

**Level:** Advanced · **সময়:** ৫ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 16.1 Kubernetes কেন? (অর্কেস্ট্রার গল্প)

Docker দিয়ে এক server-এ কয়েকটা container চালানো সহজ। কিন্তু বাস্তবে:

- ৫০টা microservice, প্রতিটার ৩–২০টা copy, ২০টা server-এ ছড়ানো
- একটা server মরে গেলে তার container গুলো অন্য server-এ সরাতে হবে
- রাত ৮টায় ট্রাফিক ৫ গুণ, copy বাড়াতে হবে
- নতুন version ধীরে ধীরে বসাতে হবে, downtime ছাড়া

হাতে এগুলো অসম্ভব। **Kubernetes (K8s)** হলো container-এর **অর্কেস্ট্রা কন্ডাক্টর**। আপনি বলেন "আমার app-এর ৩টা copy সবসময় চলবে", Kubernetes দিনরাত পাহারা দেয় যেন তাই হয়। একটা মরলে সাথে সাথে নতুন একটা।

**এই মূল ধারণার নাম desired state vs current state:**

```
আপনি (YAML-এ): "replicas: 3"         ◀ desired state (কী চাই)
         │
         ▼
Kubernetes controller loop: চিরকাল দেখতে থাকে
         │
         ▼
বাস্তবে চলছে: 2 (একটা crash করেছে)  ◀ current state
         │
         ▼
পার্থক্য পেয়েছি → আরেকটা চালাও → এখন 3 ✅
```

Kubernetes Google-এর ভেতরের system "Borg" থেকে অনুপ্রাণিত, ২০১৪-তে open source, এখন CNCF-এর অধীনে। ডিসেম্বর ২০২৬-এ সর্বশেষ version **v1.38**; প্রতি বছর প্রায় ৩টা নতুন version আসে।

---

## 16.2 Kubernetes-এর স্থাপত্য

```
┌──────────────────── Control Plane (মস্তিষ্ক) ────────────────────┐
│  kube-apiserver   ◀ সবকিছুর সদর দরজা (kubectl এখানেই কথা বলে)   │
│  etcd             ◀ cluster-এর database (সব desired state)        │
│  kube-scheduler   ◀ নতুন pod কোন node-এ যাবে ঠিক করে              │
│  controller-manager ◀ desired vs current মেলানোর loop গুলো        │
└───────────────────────────────────────────────────────────────────┘
            │                    │                    │
┌───────── Worker Node 1 ─┐ ┌── Worker Node 2 ──┐ ┌── Worker Node 3 ──┐
│ kubelet   ◀ node-এর ম্যানেজার │ kubelet           │ kubelet           │
│ kube-proxy◀ network rule │ kube-proxy        │ kube-proxy        │
│ containerd◀ container চালায় │ containerd        │ containerd        │
│ [pod][pod][pod]          │ [pod][pod]        │ [pod][pod][pod]   │
└──────────────────────────┘ └───────────────────┘ └───────────────────┘
```

উপমা: Control plane = কোম্পানির হেড অফিস (সিদ্ধান্ত), worker node = কারখানা (আসল কাজ), kubelet = প্রতিটি কারখানার ম্যানেজার যে হেড অফিসের নির্দেশ মানে।

💡 Managed Kubernetes (**EKS, AKS, GKE**)-এ control plane cloud সামলায়, আপনি শুধু worker node আর app নিয়ে ভাবেন। Production-এ প্রায় সবসময় এটাই।

---

## 16.3 Local cluster বানানো

শেখার জন্য নিজের laptop-এ cluster:

| Tool | বৈশিষ্ট্য |
|---|---|
| **kind** (Kubernetes in Docker) | Docker container-এর ভেতরে node, দ্রুত, multi-node সম্ভব (সুপারিশকৃত) |
| **minikube** | জনপ্রিয়, অনেক addon |
| **k3d / k3s** | খুব হালকা |
| **Docker Desktop** | Settings-এ একটা checkbox |

```bash
# kubectl install (Linux)
curl -LO "https://dl.k8s.io/release/$(curl -Ls https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client

# kind install
curl -Lo ./kind https://kind.sigs.k8s.io/dl/latest/kind-linux-amd64
chmod +x kind && sudo mv kind /usr/local/bin/

# Windows: winget install Kubernetes.kubectl ; winget install Kubernetes.kind
```

`kind-config.yaml` (১ control plane + ২ worker):

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 30080
        hostPort: 30080
  - role: worker
  - role: worker
```

```bash
kind create cluster --name lab --config kind-config.yaml
kubectl get nodes
```

```
NAME                STATUS   ROLES           AGE   VERSION
lab-control-plane   Ready    control-plane   60s   v1.3x.x
lab-worker          Ready    <none>          40s   v1.3x.x
lab-worker2         Ready    <none>          40s   v1.3x.x
```

---

## 16.4 `kubectl`: Kubernetes-এর remote control

গঠন: `kubectl <verb> <resource> <name> [flags]`

```bash
kubectl get pods                      # pod তালিকা (current namespace)
kubectl get pods -A                   # -A = সব namespace
kubectl get pods -o wide              # কোন node, IP সহ
kubectl get deploy,svc,pods           # একসাথে কয়েক ধরন
kubectl describe pod <name>           # বিস্তারিত + Events (debug-এর প্রথম জায়গা!)
kubectl logs <pod>                    # log
kubectl logs -f <pod> -c <container>  # follow, নির্দিষ্ট container
kubectl logs <pod> --previous         # আগের (crash হওয়া) container-এর log
kubectl exec -it <pod> -- sh          # pod-এর ভেতরে shell
kubectl apply -f app.yaml             # YAML থেকে তৈরি/update (declarative)
kubectl delete -f app.yaml            # মুছে ফেলো
kubectl port-forward svc/web 8080:80  # local 8080 → service 80 (debug-এর জন্য)
kubectl explain deployment.spec       # কোন field-এর মানে কী (built-in documentation!)
kubectl get pod <name> -o yaml        # পুরো YAML দেখাও
```

💡 Shortcut: `po` = pods, `deploy` = deployments, `svc` = services, `ns` = namespaces, `cm` = configmaps। `alias k=kubectl` রাখুন, আর auto-complete চালু করুন: `source <(kubectl completion bash)`।

---

## 16.5 Pod: সবচেয়ে ছোট একক

**Pod** = এক বা একাধিক container-এর একটা মোড়ক, যারা একই IP ও storage ভাগ করে। সাধারণত এক pod = এক container।

উপমা: Container = মটরশুঁটির দানা, Pod = শুঁটির খোসা।

`pod.yaml`:

```yaml
apiVersion: v1                 # কোন API version
kind: Pod                      # কোন ধরনের জিনিস
metadata:                      # নাম, label
  name: hello
  labels:
    app: hello
spec:                          # কী চাই
  containers:
    - name: web
      image: nginx:1.27
      ports:
        - containerPort: 80
```

প্রতিটি Kubernetes YAML-এ এই চারটি অংশ থাকে: **apiVersion, kind, metadata, spec**।

```bash
kubectl apply -f pod.yaml
kubectl get pods
kubectl port-forward pod/hello 8080:80     # তারপর browser-এ localhost:8080
kubectl delete pod hello
```

⚠️ সরাসরি Pod বানাবেন না। Pod মরলে কেউ আবার বানাবে না। সবসময় **Deployment** ব্যবহার করুন।

---

## 16.6 Deployment: চাহিদামতো copy ও update

`deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3                          # ৩টা copy সবসময়
  selector:
    matchLabels:
      app: web                         # এই label-ওয়ালা pod গুলো আমার
  template:                            # প্রতিটি pod-এর ছাঁচ
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: web
          image: nginx:1.27
          ports:
            - containerPort: 80
          resources:
            requests:                  # scheduler-কে: অন্তত এতটুকু লাগবে
              cpu: 100m                # 100 millicore = 0.1 CPU
              memory: 64Mi
            limits:                    # এর বেশি না
              memory: 128Mi
```

```bash
kubectl apply -f deployment.yaml
kubectl get deploy web
kubectl get pods -l app=web -o wide       # -l = label দিয়ে filter; দেখুন pod গুলো বিভিন্ন node-এ
```

### Self-healing দেখুন

```bash
kubectl delete pod <একটা-web-pod-এর-নাম>
kubectl get pods -l app=web -w            # -w = watch; সাথে সাথে নতুন pod জন্মাচ্ছে!
```

### Scale

```bash
kubectl scale deployment web --replicas=5
```

(Declarative পদ্ধতি: YAML-এ `replicas: 5` করে আবার `apply`। Production-এ সবসময় এটাই, যাতে Git-এ থাকে।)

### Rolling update ও rollback

```bash
kubectl set image deployment/web web=nginx:1.28     # নতুন image
kubectl rollout status deployment/web               # ধীরে ধীরে একটা একটা করে বদলাচ্ছে
kubectl rollout history deployment/web
kubectl rollout undo deployment/web                 # সমস্যা? আগের version-এ ফেরো
```

Deployment পুরনো pod একসাথে না মেরে ধীরে ধীরে নতুন বানায় ও পুরনো সরায়, তাই **zero downtime**। ভেতরে প্রতিটি version-এর জন্য একটা **ReplicaSet** থাকে, তাই rollback তাৎক্ষণিক।

```
Deployment ─▶ ReplicaSet (v2, 3 pod)  ◀ বর্তমান
          └─▶ ReplicaSet (v1, 0 pod)  ◀ rollback-এর জন্য রাখা
```

---

## 16.7 Service: pod-দের স্থায়ী ঠিকানা

Pod আসে-যায়, প্রতিবার নতুন IP। তাহলে অন্যরা কীভাবে খুঁজবে? **Service** একটা স্থায়ী নাম ও IP দেয়, আর label দেখে সুস্থ pod-গুলোতে ট্রাফিক ভাগ করে।

উপমা: Pod = কল সেন্টারের কর্মী (শিফট বদলায়), Service = কল সেন্টারের হটলাইন নম্বর (সবসময় এক)।

`service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: web                  # app=web label-ওয়ালা সব pod-এ পাঠাও
  ports:
    - port: 80                # Service-এর port
      targetPort: 80          # Pod-এর port
  type: ClusterIP
```

| Type | কে পৌঁছাতে পারে | কখন |
|---|---|---|
| **ClusterIP** (default) | শুধু cluster-এর ভেতর থেকে | Database, internal API |
| **NodePort** | প্রতিটি node-এর IP:30000-32767 port | Lab, debug |
| **LoadBalancer** | Cloud একটা আসল load balancer বানিয়ে দেয় | Cloud-এ বাইরে প্রকাশ |
| **ExternalName** | বাইরের DNS নামের alias | |

### Service discovery: DNS দিয়ে

Cluster-এর ভেতরে যেকোনো pod থেকে `http://web` (একই namespace) বা `http://web.default.svc.cluster.local` দিয়ে পৌঁছানো যায়।

```bash
kubectl apply -f service.yaml
kubectl run tmp --rm -it --image=busybox:1.36 -- wget -qO- http://web   # অস্থায়ী pod থেকে পরীক্ষা
```

### বাইরে থেকে দেখা (kind lab)

```yaml
spec:
  type: NodePort
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080         # kind-config-এ map করা port
```

এখন browser-এ `http://localhost:30080`। Production-এ বাইরের HTTP ট্রাফিকের জন্য **Gateway API** বা Ingress (Module 17)।

---

## 16.8 Namespace: cluster ভাগ করা

একটা cluster-কে কয়েকটা আলাদা ঘরে ভাগ করা: `dev`, `staging`, team অনুযায়ী।

```bash
kubectl create namespace shop
kubectl apply -f deployment.yaml -n shop
kubectl get pods -n shop
kubectl config set-context --current --namespace=shop   # default namespace বদলাও
kubectl get ns
```

Default namespace: `default` (আপনার), `kube-system` (Kubernetes-এর নিজের component, হাত দেবেন না)।

---

## 16.9 ConfigMap ও Secret

Config image-এর ভেতরে না রেখে বাইরে রাখুন, যাতে একই image dev/prod-এ চলে।

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: api-config
data:
  APP_ENV: production
  LOG_LEVEL: info
---
apiVersion: v1
kind: Secret
metadata:
  name: api-secret
type: Opaque
stringData:                      # সাধারণ লেখা দিন, Kubernetes base64 করে রাখবে
  DATABASE_PASSWORD: s3cr3t
```

(`---` = একই file-এ একাধিক YAML document।)

Deployment-এ ব্যবহার:

```yaml
      containers:
        - name: api
          image: ghcr.io/myorg/shop-api:1.0
          envFrom:
            - configMapRef:
                name: api-config        # সব key environment variable হয়ে যাবে
            - secretRef:
                name: api-secret
```

CLI দিয়ে দ্রুত:

```bash
kubectl create secret generic api-secret --from-literal=DATABASE_PASSWORD=s3cr3t
kubectl create configmap nginx-conf --from-file=nginx.conf
kubectl get secret api-secret -o jsonpath='{.data.DATABASE_PASSWORD}' | base64 -d
```

⚠️ Kubernetes Secret শুধু **base64 encode** করা, encrypt না! যে কেউ পড়তে পারলে decode করতে পারে। তাই: RBAC দিয়ে access সীমিত করুন, etcd encryption চালু রাখুন, আর Secret YAML Git-এ রাখবেন না। সমাধান Module 22-এ (External Secrets, Sealed Secrets, Vault)।

---

## 16.10 Health check: liveness ও readiness probe

```yaml
          readinessProbe:              # ট্রাফিক নেওয়ার জন্য প্রস্তুত?
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 5
            periodSeconds: 5
          livenessProbe:               # এখনো জীবিত? না হলে restart করো
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 15
            periodSeconds: 10
            failureThreshold: 3
```

| Probe | Fail করলে | উদাহরণ |
|---|---|---|
| **readiness** | Service থেকে সাময়িকভাবে বাদ (restart না) | App চালু হচ্ছে, cache গরম করছে |
| **liveness** | Container restart | App deadlock-এ আটকে গেছে |
| **startup** | ধীরে চালু হওয়া app-এর জন্য, শেষ না হওয়া পর্যন্ত বাকি দুটো বন্ধ | পুরনো Java app, ২ মিনিট লাগে |

⚠️ Liveness probe-এ database পরীক্ষা করবেন না। Database ধীর হলে সব pod একসাথে restart হয়ে পুরো system ভেঙে পড়বে।

---

## 16.11 Debugging: সবচেয়ে সাধারণ pod অবস্থা

| Status | মানে | কী করবেন |
|---|---|---|
| `Pending` | কোনো node-এ বসানো যাচ্ছে না | `describe pod` → Events: resource কম? PVC bound না? |
| `ImagePullBackOff` / `ErrImagePull` | Image আনা যাচ্ছে না | Image নাম/tag টাইপো? Private registry-র secret (`imagePullSecrets`)? |
| `CrashLoopBackOff` | চালু হয়েই crash, বারবার | `kubectl logs <pod> --previous` |
| `OOMKilled` | Memory limit ছাড়িয়েছে | Limit বাড়ান বা memory leak খুঁজুন |
| `Running` কিন্তু `0/1 READY` | Readiness probe fail | Probe-এর path/port ঠিক? |
| `CreateContainerConfigError` | ConfigMap/Secret নেই | নাম মিলিয়ে দেখুন |

**Debug-এর ক্রম (মুখস্থ রাখুন):**

```bash
kubectl get pods                       # ১. অবস্থা কী?
kubectl describe pod <pod>             # ২. নিচের Events পড়ুন
kubectl logs <pod> --previous          # ৩. app কী বলছে?
kubectl get events --sort-by=.lastTimestamp   # ৪. cluster-এ সাম্প্রতিক ঘটনা
kubectl get endpoints <svc>            # ৫. Service কোনো pod পাচ্ছে? (খালি = label মিলছে না)
```

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] Kubernetes কেন দরকার ও desired state ধারণা ব্যাখ্যা করতে
- [ ] Control plane ও worker node-এর component গুলোর কাজ বলতে
- [ ] kind দিয়ে local cluster বানিয়ে `kubectl` চালাতে
- [ ] Pod, Deployment, ReplicaSet, Service-এর সম্পর্ক বলতে
- [ ] Scale, rolling update ও rollback করতে
- [ ] ClusterIP/NodePort/LoadBalancer-এর পার্থক্য বলতে
- [ ] ConfigMap ও Secret দিয়ে config দিতে, আর Secret-এর সীমাবদ্ধতা জানতে
- [ ] Readiness ও liveness probe-এর পার্থক্য বলতে
- [ ] `Pending`, `ImagePullBackOff`, `CrashLoopBackOff` debug করতে

## 🧪 Practice

1. kind দিয়ে ৩-node cluster বানান।
2. `web` Deployment (৩ replica) + NodePort Service চালিয়ে browser-এ দেখুন।
3. একটা pod মুছে self-healing দেখুন। একটা worker node বন্ধ করুন (`docker stop lab-worker`) আর কিছুক্ষণ পরে pod গুলো কোথায় যায় দেখুন।
4. Image `nginx:1.28`-এ update করুন, তারপর ইচ্ছে করে `nginx:doesnotexist` দিন। `ImagePullBackOff` দেখে `rollout undo` করুন।
5. Module 10-এর `shop-api` image kind-এ load করুন (`kind load docker-image shop-api:1.0 --name lab`), ConfigMap থেকে `APP_ENV` দিয়ে চালান, readiness probe যোগ করুন।
6. ইচ্ছে করে probe-এর path ভুল দিয়ে `0/1 READY` তৈরি করুন ও `describe` দিয়ে কারণ খুঁজুন।

---

[⬅ পূর্ববর্তী: Ansible](15-ansible.md) | [Course home](README.md) | [পরবর্তী: Kubernetes Advanced ➡](17-kubernetes-advanced.md)
