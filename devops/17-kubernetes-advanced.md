# Module 17: Kubernetes Advanced

[⬅ পূর্ববর্তী: Kubernetes Basics](16-kubernetes-basics.md) | [Course home](README.md) | [পরবর্তী: Helm ও Kustomize ➡](18-helm-kustomize.md)

**Level:** Advanced · **সময়:** ৫ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 17.1 বাইরের ট্রাফিক: Ingress থেকে Gateway API

প্রতিটি service-এর জন্য আলাদা cloud LoadBalancer = অনেক খরচ। সমাধান: **একটা প্রবেশদ্বার**, যে domain ও path দেখে ভেতরের ঠিক service-এ পাঠায় (Module 08-এর Nginx reverse proxy-র মতো, কিন্তু Kubernetes-এর ভেতরে)।

```
                         ┌─▶ shop.example.com/      → frontend svc
Internet ─▶ Gateway ─────┼─▶ shop.example.com/api/  → api svc
         (একটাই LB)      └─▶ admin.example.com      → admin svc
```

### ইতিহাসের একটা গুরুত্বপূর্ণ মোড়

বহু বছর এর জন্য **Ingress** resource আর **Ingress NGINX controller** ছিল মান। কিন্তু Kubernetes project **মার্চ ২০২৬-এ Ingress NGINX controller অবসরে পাঠিয়েছে** (আর কোনো security fix আসবে না)। নতুন মান হলো **Gateway API**: আরও শক্তিশালী, role-ভিত্তিক, আর বিভিন্ন vendor-এর মধ্যে বহনযোগ্য।

💡 Ingress *resource* এখনো Kubernetes-এ আছে আর পুরনো cluster-এ প্রচুর দেখবেন, তাই দুটোই চিনুন। কিন্তু নতুন কাজে **Gateway API** ব্যবহার করুন, আর পুরনো Ingress NGINX চলমান থাকলে migration পরিকল্পনা করুন।

### Gateway API-এর তিনটি অংশ (দায়িত্ব ভাগ)

| Resource | কে সামলায় | উপমা |
|---|---|---|
| **GatewayClass** | Infrastructure provider | কোন কোম্পানির নিরাপত্তা গেট (Envoy, Cilium, NGINX Gateway Fabric, Istio, cloud LB) |
| **Gateway** | Platform/cluster operator | আসল গেট: কোন port, কোন domain, কোন certificate |
| **HTTPRoute** | App developer | "আমার `/api` এই service-এ পাঠাও" |

### উদাহরণ

Controller install করুন (যেমন **Envoy Gateway**, তার documentation-এর Helm command দিয়ে)। তারপর:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: public-gw
  namespace: infra
spec:
  gatewayClassName: eg                  # install করা controller-এর class
  listeners:
    - name: https
      protocol: HTTPS
      port: 443
      hostname: "*.example.com"
      tls:
        certificateRefs:
          - name: wildcard-example-com  # TLS Secret (cert-manager বানাতে পারে)
      allowedRoutes:
        namespaces:
          from: All                     # সব namespace-এর route এই gate ব্যবহার করতে পারবে
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: shop
  namespace: shop
spec:
  parentRefs:
    - name: public-gw
      namespace: infra
  hostnames: ["shop.example.com"]
  rules:
    - matches:
        - path: { type: PathPrefix, value: /api }
      backendRefs:
        - name: api
          port: 8000
    - matches:
        - path: { type: PathPrefix, value: / }
      backendRefs:
        - name: frontend
          port: 80
```

### Canary: ট্রাফিকের ১০% নতুন version-এ

```yaml
      backendRefs:
        - name: api-v1
          port: 8000
          weight: 90
        - name: api-v2
          port: 8000
          weight: 10
```

Gateway API-তে এটা built-in। পুরনো Ingress-এ এর জন্য vendor-নির্দিষ্ট annotation লাগত।

### পুরনো Ingress দেখতে কেমন (চেনার জন্য)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shop
spec:
  ingressClassName: nginx
  rules:
    - host: shop.example.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service: { name: api, port: { number: 8000 } }
```

### HTTPS certificate: cert-manager

**cert-manager** Let's Encrypt থেকে নিজে নিজে certificate এনে Secret-এ রাখে ও নবায়ন করে। Module 08-এর certbot-এর Kubernetes সংস্করণ।

---

## 17.2 Storage: data যেন হারিয়ে না যায়

Pod মরলে তার filesystem যায়। Database-এর জন্য দরকার স্থায়ী storage।

| Resource | কাজ | উপমা |
|---|---|---|
| **PersistentVolume (PV)** | আসল disk (EBS, NFS...) | গুদামের একটা তাক |
| **PersistentVolumeClaim (PVC)** | Pod-এর চাহিদা: "আমার 10Gi লাগবে" | তাক ভাড়ার আবেদন |
| **StorageClass** | কোন ধরনের disk স্বয়ংক্রিয়ভাবে বানাবে | গুদামের ধরন: সাধারণ/দ্রুত SSD |

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data
spec:
  accessModes: ["ReadWriteOnce"]     # একসাথে একটা node লিখতে পারবে
  storageClassName: standard         # kind-এ default; EKS-এ যেমন gp3
  resources:
    requests:
      storage: 5Gi
```

Pod-এ:
```yaml
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: data
      containers:
        - name: app
          volumeMounts:
            - name: data
              mountPath: /var/lib/app
```

Cloud-এ PVC বানালে StorageClass নিজে নিজে disk (যেমন AWS EBS) বানিয়ে দেয়: **dynamic provisioning**।

---

## 17.3 অন্যান্য workload ধরন

| Kind | কখন | উদাহরণ |
|---|---|---|
| **Deployment** | Stateless app, যেকোনো copy একই রকম | Web, API |
| **StatefulSet** | প্রতিটি copy-র স্থায়ী পরিচয় ও নিজস্ব disk | Database, Kafka, Elasticsearch (`db-0`, `db-1`, `db-2`) |
| **DaemonSet** | প্রতিটি node-এ ঠিক একটা | Log collector, monitoring agent |
| **Job** | একবার চলে শেষ হয় | Database migration, report |
| **CronJob** | নির্দিষ্ট সময়ে Job | রাত ২টায় backup |

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: db-backup
spec:
  schedule: "0 2 * * *"              # Module 03-এর cron format
  concurrencyPolicy: Forbid           # আগেরটা শেষ না হলে নতুনটা না
  jobTemplate:
    spec:
      backoffLimit: 2                 # fail করলে ২ বার চেষ্টা
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: backup
              image: postgres:16
              command: ["/bin/sh", "-c"]
              args: ["pg_dump -h db -U shop shop | gzip > /backup/shop-$(date +%F).sql.gz"]
```

💡 Production-এ database সাধারণত Kubernetes-এর বাইরে **managed service** (RDS)-এ রাখা হয়। StatefulSet-এ database চালানো সম্ভব, কিন্তু backup, upgrade, failover-এর দায়িত্ব আপনার। (Operator, যেমন CloudNativePG, এটা সহজ করে।)

---

## 17.4 Resource, QoS ও autoscaling

### Request vs limit

- **requests**: Scheduler এটা দেখে node বাছে। "অন্তত এতটুকু নিশ্চিত দাও।"
- **limits**: সর্বোচ্চ। CPU limit ছাড়ালে ধীর (throttle), **memory limit ছাড়ালে OOMKilled**।

| QoS class | শর্ত | Node-এ memory কম পড়লে |
|---|---|---|
| Guaranteed | request = limit (CPU ও memory) | সবার শেষে মরে |
| Burstable | request < limit | মাঝামাঝি |
| BestEffort | কিছুই দেওয়া নেই | ⚠️ সবার আগে মরে |

💡 অভিজ্ঞতা থেকে: সবসময় memory request ও limit দিন। CPU limit নিয়ে বিতর্ক আছে (throttling), অনেকে শুধু CPU request দেয়।

### HPA: চাপ অনুযায়ী pod সংখ্যা

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api
  minReplicas: 2
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60      # গড় CPU 60% ছাড়ালে pod বাড়াও
```

HPA-র জন্য **metrics-server** লাগে (`kubectl top pods` এটাই ব্যবহার করে)।

| Autoscaler | কী বাড়ায় |
|---|---|
| **HPA** | Pod-এর সংখ্যা |
| **VPA** | Pod-এর CPU/memory আকার |
| **KEDA** | Queue-এর দৈর্ঘ্য, Kafka lag ইত্যাদি event দেখে pod (শূন্যেও নামাতে পারে) |
| **Cluster Autoscaler / Karpenter** | **Node**-এর সংখ্যা (pod জায়গা না পেলে নতুন VM) |

```bash
kubectl top nodes
kubectl top pods
kubectl get hpa -w
```

---

## 17.5 Scheduling: কোন pod কোন node-এ

```yaml
    spec:
      nodeSelector:
        disktype: ssd                        # শুধু এই label-ওয়ালা node-এ

      affinity:
        podAntiAffinity:                     # একই app-এর pod গুলো আলাদা node-এ ছড়াও
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                labelSelector:
                  matchLabels: { app: api }
                topologyKey: kubernetes.io/hostname

      topologySpreadConstraints:             # AZ জুড়ে সমানভাবে ছড়াও
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels: { app: api }

      tolerations:                           # "taint" দেওয়া node-এ যাওয়ার অনুমতি
        - key: gpu
          operator: Exists
          effect: NoSchedule
```

**Taint ও toleration উপমা:** Taint = node-এর দরজায় "শুধু GPU কাজের জন্য" নোটিশ। Toleration = pod-এর হাতে সেই অনুমতিপত্র।

```bash
kubectl taint nodes gpu-node-1 gpu=true:NoSchedule
kubectl label nodes lab-worker disktype=ssd
kubectl cordon lab-worker      # নতুন pod আর এখানে আসবে না
kubectl drain lab-worker --ignore-daemonsets --delete-emptydir-data   # সব pod সরাও (maintenance)
kubectl uncordon lab-worker
```

### PodDisruptionBudget: maintenance-এর সময়ও app চালু

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: api
spec:
  minAvailable: 2           # drain/upgrade-এর সময়ও অন্তত ২টা pod চলবে
  selector:
    matchLabels: { app: api }
```

---

## 17.6 নিরাপত্তা: RBAC, ServiceAccount, NetworkPolicy

### RBAC: কে কী করতে পারবে

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role                                  # একটা namespace-এর ভেতরে
metadata:
  name: pod-reader
  namespace: shop
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/log"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: devs-read-pods
  namespace: shop
subjects:
  - kind: Group
    name: developers
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

| Resource | পরিধি |
|---|---|
| Role / RoleBinding | একটা namespace |
| ClusterRole / ClusterRoleBinding | পুরো cluster |

```bash
kubectl auth can-i delete pods -n shop --as rahim     # rahim কি pod মুছতে পারে?
```

**ServiceAccount** = pod-এর পরিচয় (মানুষের না)। Pod-কে Kubernetes API বা cloud (AWS IAM, **IRSA/EKS Pod Identity**) ব্যবহারের অনুমতি এর মাধ্যমে দেওয়া হয়।

### NetworkPolicy: pod-দের মধ্যে firewall

Default-এ সব pod সবার সাথে কথা বলতে পারে। Production-এ:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-only-from-api
  namespace: shop
spec:
  podSelector:
    matchLabels: { app: db }        # এই নিয়ম db pod-এর জন্য
  policyTypes: ["Ingress"]
  ingress:
    - from:
        - podSelector:
            matchLabels: { app: api }   # শুধু api pod থেকে
      ports:
        - port: 5432
```

⚠️ NetworkPolicy কাজ করে শুধু যদি CNI plugin সমর্থন করে (Calico, **Cilium**)। kind-এর default CNI করে না।

### Pod security

```yaml
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        seccompProfile: { type: RuntimeDefault }
      containers:
        - name: api
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: ["ALL"] }
```

Namespace-এ **Pod Security Admission** label দিয়ে নিয়ম বাধ্যতামূলক করুন: `kubectl label ns shop pod-security.kubernetes.io/enforce=restricted`।

---

## 17.7 Managed Kubernetes: EKS-এ একটা ঝলক

```bash
# eksctl দিয়ে দ্রুত cluster (শেখার জন্য; production-এ Terraform)
eksctl create cluster --name demo --region ap-southeast-1 --nodes 2 --node-type t3.medium
aws eks update-kubeconfig --name demo --region ap-southeast-1    # kubectl-কে এই cluster দেখাও
kubectl get nodes
eksctl delete cluster --name demo          # ⚠️ শেষে অবশ্যই মুছুন (ঘণ্টায় খরচ হয়)
```

### একাধিক cluster-এর মধ্যে চলাফেরা

```bash
kubectl config get-contexts                 # কোন কোন cluster আছে
kubectl config use-context kind-lab         # বদলাও
```

💡 **kubectx/kubens** tool ও prompt-এ বর্তমান context দেখানো খুব জরুরি। ⚠️ ভুল context-এ (`prod`) `kubectl delete` চালানো ক্লাসিক দুর্ঘটনা।

### সহায়ক tool

| Tool | কাজ |
|---|---|
| **k9s** | Terminal-এ সুন্দর জীবন্ত UI (অত্যন্ত সুপারিশকৃত) |
| **kubectx / kubens** | Context/namespace দ্রুত বদল |
| **stern** | একাধিক pod-এর log একসাথে |
| **Lens / Headlamp** | Desktop/web GUI |

### Cluster upgrade

Kubernetes প্রতি ৪ মাসে নতুন minor version আনে, আর প্রতিটা ~১৪ মাস support পায়। একবারে এক minor version upgrade করুন (1.36 → 1.37 → 1.38), আগে deprecated API খুঁজুন (`kubent`, `pluto` tool)। Managed cluster-এ: আগে control plane, তারপর node group।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] Ingress থেকে Gateway API-তে কেন যাওয়া হচ্ছে বলতে, আর Gateway + HTTPRoute লিখতে
- [ ] PV, PVC, StorageClass-এর সম্পর্ক বলতে
- [ ] Deployment, StatefulSet, DaemonSet, Job, CronJob কখন কোনটা বলতে
- [ ] Request/limit, QoS ও HPA দিয়ে autoscaling করতে
- [ ] Affinity, taint/toleration, PDB, drain দিয়ে scheduling ও maintenance সামলাতে
- [ ] RBAC, NetworkPolicy ও securityContext দিয়ে cluster নিরাপদ করতে
- [ ] EKS cluster বানিয়ে kubeconfig দিয়ে connect করতে

## 🧪 Practice

1. kind cluster-এ Envoy Gateway (বা অন্য Gateway API controller) install করে দুটো service-কে path দিয়ে route করুন।
2. ৯০/১০ weight দিয়ে canary বানিয়ে ১০০ বার curl করে অনুপাত মিলিয়ে দেখুন।
3. PVC সহ একটা postgres StatefulSet চালান, pod মুছে data টিকে আছে কিনা দেখুন।
4. metrics-server install করে HPA বানান, তারপর `kubectl run load --image=busybox -- /bin/sh -c "while true; do wget -qO- http://api; done"` দিয়ে লোড দিয়ে pod বাড়তে দেখুন।
5. একটা read-only Role বানিয়ে `kubectl auth can-i` দিয়ে যাচাই করুন।
6. একটা worker node `drain` করুন, PDB থাকলে কী হয় দেখুন।

---

[⬅ পূর্ববর্তী: Kubernetes Basics](16-kubernetes-basics.md) | [Course home](README.md) | [পরবর্তী: Helm ও Kustomize ➡](18-helm-kustomize.md)
