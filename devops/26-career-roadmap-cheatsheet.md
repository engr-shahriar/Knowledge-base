# Module 26: Career Roadmap, Interview প্রস্তুতি ও Cheat Sheet

[⬅ পূর্ববর্তী: Capstone Project](25-capstone-project.md) | [Course home](README.md)

**Level:** সব স্তর · **সময়:** ২ ঘণ্টা পড়া, তারপর সারাজীবন reference

---

## 26.1 শূন্য থেকে expert: বাস্তবসম্মত সময়রেখা

প্রতিদিন ২–৩ ঘণ্টা দিলে:

| মাস | লক্ষ্য | Module | মাইলফলক |
|---|---|---|---|
| ১–২ | ভিত্তি | 01–07 | Linux-এ স্বচ্ছন্দ, Bash/Python script, networking debug |
| ৩ | Container ও CI | 08–12 | নিজের app Docker-এ, GitHub Actions pipeline |
| ৪–৫ | Cloud ও IaC | 13–15 | Terraform দিয়ে AWS-এ পূর্ণ পরিবেশ |
| ৬–৭ | Kubernetes | 16–19 | Argo CD দিয়ে GitOps deploy |
| ৮–৯ | Observability ও security | 20–23 | Dashboard, alert, scan gate, SLO |
| ১০–১২ | Capstone ও চাকরির প্রস্তুতি | 24–26 | Portfolio project, certification, interview |

এক বছরে junior DevOps চাকরির জন্য প্রস্তুত। **Expert** হতে লাগে আরও ৩–৫ বছরের বাস্তব production অভিজ্ঞতা: incident সামলানো, বড় migration, ভুল থেকে শেখা। কোনো course এর বিকল্প না, কিন্তু এই course আপনাকে সঠিক ভিত্তি দেবে।

### Career ধাপ

```
Junior DevOps / Cloud Support (০–২ বছর)
   └─▶ DevOps Engineer (২–৪)
         └─▶ Senior DevOps / SRE / Platform Engineer (৪–৮)
               ├─▶ Staff / Principal Engineer (প্রযুক্তিগত গভীরতা)
               ├─▶ DevOps/Cloud Architect (system design, বহু team)
               └─▶ Engineering Manager / Head of Platform (মানুষ ও কৌশল)
```

---

## 26.2 Certification (কোনগুলো আসলে কাজে লাগে)

| Certification | কেন | কখন |
|---|---|---|
| **AWS Certified Cloud Practitioner** | Cloud-এর মৌলিক ধারণা, সহজ | Module 13-এর পর (ঐচ্ছিক) |
| **AWS Solutions Architect – Associate** | সবচেয়ে চাহিদাসম্পন্ন cloud cert | Module 14-এর পর |
| **HashiCorp Terraform Associate** | IaC প্রমাণ | Module 14-এর পর |
| **CKA** (Certified Kubernetes Administrator) | Hands-on পরীক্ষা, অত্যন্ত সম্মানিত | Module 17-এর পর |
| **CKAD** (Developer) / **CKS** (Security) | বিশেষায়িত | CKA-র পর |
| **AWS DevOps Engineer – Professional** | উচ্চস্তর | ২+ বছর অভিজ্ঞতার পর |
| Azure AZ-104 / AZ-400, Google Professional Cloud DevOps Engineer | সংশ্লিষ্ট cloud-এর চাকরির জন্য | |

💡 Certification দরজা খোলে (CV filter পার হয়), কিন্তু চাকরি পাওয়ায় **portfolio project ও interview-তে ব্যাখ্যা করার ক্ষমতা**। দামের আগে official site-এ সর্বশেষ মূল্য ও syllabus দেখে নিন।

---

## 26.3 Portfolio ও CV

- **GitHub:** Capstone (Module 25), পরিষ্কার README, diagram, demo video। Pin করে রাখুন।
- **CV-তে tool তালিকা না, ফলাফল লিখুন:**
  - ❌ "Docker, Kubernetes, Jenkins জানি"
  - ✅ "GitHub Actions + Argo CD দিয়ে CI/CD বানিয়ে deploy সময় ৪৫ মিনিট থেকে ৮ মিনিটে নামিয়েছি; Trivy gate যোগ করে critical CVE ০-তে এনেছি"
- **Blog/LinkedIn:** প্রতিটি কঠিন সমস্যার সমাধান লিখুন। বাংলায় লিখলে বাংলাভাষী community-তেও পরিচিতি বাড়ে।
- **Open source:** Documentation fix দিয়ে শুরু (Kubernetes, Argo CD, Terraform provider-এ `good first issue`)।

---

## 26.4 Interview প্রশ্ন (উত্তরের ইঙ্গিতসহ)

### Linux ও networking
1. **Server ধীর, কীভাবে খুঁজবেন?** → `uptime` (load), `top`/`htop` (CPU/memory), `df -h`/`du` (disk), `iostat`, `ss -s`, `journalctl`, `dmesg`। USE পদ্ধতিতে।
2. **Disk 100%, কিন্তু `du` তেমন কিছু দেখায় না কেন?** → মুছে ফেলা কিন্তু process-এর খোলা file: `lsof +L1`; process restart বা truncate।
3. **Browser-এ URL লিখে Enter চাপলে কী হয়?** → DNS → TCP handshake → TLS → HTTP request → load balancer → app → response। (ক্লাসিক!)
4. **502 আর 504-এর পার্থক্য?** → Module 05।
5. **TCP vs UDP, `/24` কতগুলো IP?**

### Docker
6. **Image vs container? CMD vs ENTRYPOINT? COPY vs ADD?**
7. **Image ছোট ও নিরাপদ করবেন কীভাবে?** → multi-stage, slim/distroless, non-root, .dockerignore, layer ক্রম, scan।
8. **Container exit code 137 মানে?** → SIGKILL, সাধারণত OOM।

### CI/CD ও Git
9. **Continuous Delivery vs Deployment?**
10. **Pipeline-এ secret কীভাবে রাখবেন? OIDC কেন ভালো?**
11. **Blue-green vs canary vs rolling?** → সব নতুন একসাথে পাশাপাশি ও switch / অল্প ট্রাফিক দিয়ে শুরু / একে একে বদল।
12. **Merge vs rebase?**

### Terraform
13. **State file কী, remote backend ও locking কেন?**
14. **`plan`-এ `-/+` দেখলে কী করবেন?** → কেন replace হচ্ছে বুঝুন (immutable attribute), database হলে থামুন, `lifecycle`/`moved`।
15. **Drift কী, কীভাবে ধরবেন? `count` vs `for_each`?**

### Kubernetes
16. **Pod `CrashLoopBackOff`, কী করবেন?** → `describe`, `logs --previous`, config/secret, probe, resources।
17. **Deployment vs StatefulSet vs DaemonSet?**
18. **Service type গুলো? Readiness vs liveness?**
19. **একটা request বাইরে থেকে pod পর্যন্ত কীভাবে পৌঁছায়?** → DNS → cloud LB → Gateway/Ingress controller → Service → kube-proxy/eBPF → Pod।
20. **Request vs limit, OOMKilled, HPA কীভাবে কাজ করে?**
21. **Ingress NGINX অবসরের পর আপনি কী করবেন?** → Gateway API controller-এ migration পরিকল্পনা।

### Observability, security, SRE
22. **SLI/SLO/SLA ও error budget?**
23. **Metrics vs logs vs traces? Prometheus pull কেন?**
24. **ভালো alert কী?** → লক্ষণভিত্তিক, actionable, runbook সহ।
25. **Production-এ secret ফাঁস হলে প্রথম ৩ পদক্ষেপ?** → rotate, প্রভাব যাচাই, তারপর পরিষ্কার ও কারণ ঠিক।

### System design (senior পদে)
26. **"১০ লাখ দৈনিক ব্যবহারকারীর e-commerce-এর জন্য AWS-এ highly available architecture design করুন।"** → Multi-AZ, ALB, EKS/ASG, RDS Multi-AZ + read replica, Redis, CloudFront, S3, autoscaling, observability, DR (RPO/RTO), খরচ, security স্তর। প্রতিটি সিদ্ধান্তের trade-off বলুন।

### Behavioural
27. **আপনার সবচেয়ে খারাপ production incident কী ছিল, কী শিখলেন?** → STAR পদ্ধতি (Situation, Task, Action, Result); blameless মনোভাব দেখান।

---

## 26.5 শেখা চালিয়ে যাওয়া

- **অফিসিয়াল documentation** সবসময় প্রথম উৎস: kubernetes.io, developer.hashicorp.com/terraform, docs.aws.amazon.com, prometheus.io
- **বই:** *The Phoenix Project* (DevOps গল্প আকারে), *The DevOps Handbook*, *Site Reliability Engineering* (Google, বিনামূল্যে অনলাইনে), *Accelerate* (DORA গবেষণা), *Kubernetes Up & Running*
- **হাতে-কলমে:** KodeKloud, Killercoda (browser-এ বিনামূল্যে Kubernetes lab), AWS Skill Builder
- **Community:** CNCF Slack, স্থানীয় DevOps/Cloud meetup, KubeCon-এর বিনামূল্যে YouTube talk
- **নিয়ম:** প্রতি মাসে একটা নতুন জিনিস **production-মানের করে** শিখুন, দশটা জিনিস উপরে উপরে না।

---

## 26.6 Master Cheat Sheet

### Linux

```bash
pwd; ls -la; cd -; mkdir -p a/b; cp -r; mv; rm -i
cat; less; head -n; tail -f; grep -rni "x" .; find / -size +100M 2>/dev/null
chmod 640 f; chown u:g f -R; sudo usermod -aG grp user
ps aux | grep x; top; kill PID; kill -9 PID
df -h; du -sh *; free -h; uptime; nproc
systemctl status|start|stop|restart|enable --now svc; journalctl -u svc -f
ssh -i key user@host; scp f host:/p; rsync -avz src/ host:/dst/
ss -tulpn; ip a; ip route; dig +short x; curl -v URL; nc -zv host port
tar -czvf a.tgz dir; tar -xzvf a.tgz
```

### Bash

```bash
#!/usr/bin/env bash
set -euo pipefail
VAR="${1:-default}"; echo "$VAR"; $(cmd); $((1+2))
if [[ -f f ]]; then ...; fi; for x in a b; do ...; done; f() { local v=$1; }
cmd && ok || fail; trap cleanup EXIT; shellcheck s.sh; bash -x s.sh
```

### Git

```bash
git switch -c feat/x; git add -p; git commit -m "feat: x"; git push -u origin HEAD
git pull --rebase; git log --oneline --graph; git diff --staged
git stash; git revert SHA; git tag -a v1.0.0 -m ""; git push --tags
```

### Docker

```bash
docker build -t img:tag .; docker run -d --name n -p 8080:80 -e K=V -v vol:/data img:tag
docker ps -a; docker logs -f n; docker exec -it n sh; docker inspect n; docker stats
docker stop|start|rm n; docker images; docker rmi img; docker system prune
docker compose up -d --build; docker compose logs -f svc; docker compose down
```

### Terraform

```bash
terraform init; terraform fmt -recursive; terraform validate
terraform plan -out=tfplan; terraform apply tfplan; terraform destroy
terraform output; terraform state list|show|mv|rm; terraform import ADDR ID
```

### Ansible

```bash
ansible all -m ping; ansible web -a "uptime" -b
ansible-playbook site.yml --check --diff; ansible-playbook site.yml --limit web1 -e v=1
ansible-vault create|edit|view f.yml; ansible-galaxy install -r requirements.yml
```

### Kubernetes

```bash
kubectl get pods -A -o wide; kubectl get deploy,svc,ing,hpa -n ns
kubectl describe pod P; kubectl logs -f P --previous; kubectl exec -it P -- sh
kubectl apply -f f.yaml | -k dir; kubectl delete -f f.yaml; kubectl diff -f f.yaml
kubectl scale deploy D --replicas=3; kubectl set image deploy/D c=img:tag
kubectl rollout status|history|undo deploy/D
kubectl port-forward svc/S 8080:80; kubectl top pods
kubectl get events --sort-by=.lastTimestamp; kubectl auth can-i verb res
kubectl config get-contexts; kubectl config use-context C
kubectl cordon|drain|uncordon NODE; kubectl explain deploy.spec
```

### Helm ও Argo CD

```bash
helm repo add n URL; helm repo update; helm search repo x
helm upgrade --install rel chart -n ns -f values.yaml --atomic --wait
helm list -A; helm history rel; helm rollback rel 1; helm template rel chart
argocd app list; argocd app get APP; argocd app sync APP; argocd app diff APP
```

### AWS CLI

```bash
aws sts get-caller-identity; aws configure sso
aws s3 ls; aws s3 cp f s3://b/; aws s3 sync dir s3://b/dir
aws ec2 describe-instances --query "..." --output table
aws eks update-kubeconfig --name C --region R
```

### PromQL ও LogQL

```promql
rate(http_requests_total[5m])
sum by (status) (rate(http_requests_total[5m]))
histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))
```

```logql
{app="api"} | json | level="error"
sum(count_over_time({app="api"} |= "error" [1m]))
```

---

## 26.7 শেষ কথা (একজন পুরনো architect-এর কাছ থেকে)

- **Fundamentals চিরকাল টেকে।** Linux, networking, scripting, মাপা ও automate করার মানসিকতা। Tool আসবে-যাবে।
- **সরলতা একটা feature।** সবচেয়ে ভালো system প্রায়ই সবচেয়ে বোরিং। জটিলতা যোগ করার আগে জিজ্ঞেস করুন "এটা কোন সমস্যা সমাধান করছে?"
- **সবকিছু code-এ, সবকিছু Git-এ, সবকিছু review-তে।**
- **Production-কে সম্মান করুন।** `plan` পড়ুন, context দেখুন, backup restore পরীক্ষা করুন, শুক্রবার বিকেলে বড় deploy করবেন না 😄
- **মানুষ প্রযুক্তির চেয়ে গুরুত্বপূর্ণ।** Blameless সংস্কৃতি, documentation, সাহায্য করা, জ্ঞান ভাগ করা। এটাই DevOps-এর "C" (Culture)।
- **প্রতিদিন একটু।** ১ বছর প্রতিদিন ১% ভালো হলে, বছর শেষে আপনি আজকের চেয়ে ৩৭ গুণ ভালো।

শুভকামনা! 🚀

---

[⬅ পূর্ববর্তী: Capstone Project](25-capstone-project.md) | [Course home](README.md)
