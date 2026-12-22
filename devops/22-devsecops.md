# Module 22: DevSecOps (নিরাপত্তা সবখানে)

[⬅ পূর্ববর্তী: Logging ও Tracing](21-logging-tracing-opentelemetry.md) | [Course home](README.md) | [পরবর্তী: SRE Practices ➡](23-sre-practices.md)

**Level:** Advanced → Expert · **সময়:** ৪ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 22.1 DevSecOps কী? "Shift left"

পুরনো পদ্ধতি: সব বানানোর পর release-এর আগের সপ্তাহে security team পরীক্ষা করে ২০০টা সমস্যা পায়। হয় release পিছায়, নয় সমস্যা নিয়েই release।

**DevSecOps** = নিরাপত্তা প্রতিটি ধাপে, স্বয়ংক্রিয়ভাবে, সবার দায়িত্ব। **Shift left** মানে নিরাপত্তা পরীক্ষা lifecycle-এর **বাম দিকে** (আগে) সরিয়ে আনা। Developer-এর laptop-এ ধরা পড়া bug ঠিক করতে ৫ মিনিট; production-এ hack হওয়ার পরে খরচ লাখো টাকা ও সুনাম।

```
 Code ──▶ Commit ──▶ Build ──▶ Test ──▶ Deploy ──▶ Run
  │        │          │         │         │         │
  IDE      secret     SAST      DAST      policy    runtime
  plugin   scan       SCA       IaC scan  admission  detection
  pre-     (gitleaks) image     (ZAP)     (Kyverno) (Falco)
  commit              scan                           audit
                      (Trivy)
```

---

## 22.2 পরীক্ষার ধরনগুলো (শব্দভাণ্ডার)

| সংক্ষেপ | পূর্ণ নাম | কী পরীক্ষা করে | Tool |
|---|---|---|---|
| **Secret scanning** | — | Code-এ password/key | gitleaks, GitHub secret scanning, trufflehog |
| **SAST** | Static Application Security Testing | Source code-এ দুর্বল pattern (SQL injection) | Semgrep, CodeQL, SonarQube |
| **SCA** | Software Composition Analysis | Dependency-তে জানা দুর্বলতা (CVE) | Trivy, Dependabot, Snyk, Grype |
| **Container scan** | — | Image-এর OS package ও library | Trivy, Grype |
| **IaC scan** | — | Terraform/K8s YAML-এ ভুল config | Trivy config, Checkov, KICS |
| **DAST** | Dynamic AST | চলমান app-কে বাইরে থেকে আক্রমণ করে দেখা | OWASP ZAP |
| **SBOM** | Software Bill of Materials | Image-এ কী কী উপাদান আছে তার তালিকা | Syft, Trivy |
| **Policy as code** | — | নিয়ম কোড হিসেবে, cluster-এ বাধ্যতামূলক | Kyverno, OPA Gatekeeper |
| **Runtime security** | — | চলমান container-এ সন্দেহজনক আচরণ | Falco |

**CVE** = Common Vulnerabilities and Exposures: প্রতিটি জানা দুর্বলতার একটা নম্বর (যেমন `CVE-2021-44228`, বিখ্যাত Log4Shell)। **CVSS** = তীব্রতার score (0–10: Low, Medium, High, Critical)।

---

## 22.3 Secret scanning: সবচেয়ে সাধারণ দুর্ঘটনা আটকানো

```bash
# gitleaks install (Linux)
# releases পাতা থেকে binary নিন বা: docker run --rm -v "$PWD:/repo" zricethezav/gitleaks:latest git /repo
gitleaks git -v .                      # পুরো Git ইতিহাস স্ক্যান
gitleaks git --staged .                # শুধু commit হতে যাওয়া (staged) পরিবর্তন
gitleaks dir .                         # Git ছাড়া সাধারণ folder স্ক্যান
# (পুরনো version-এ এগুলোর নাম ছিল detect ও protect)
```

**pre-commit hook** দিয়ে commit-এর আগেই আটকান। `.pre-commit-config.yaml`:

```yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.24.0
    hooks:
      - id: gitleaks
```

```bash
pip install pre-commit && pre-commit install
```

এখন কেউ AWS key সহ commit করতে চাইলে commit-ই হবে না। GitHub-এ **secret scanning ও push protection** চালু রাখুন (Settings → Code security)।

⚠️ Secret ফাঁস হলে করণীয়ের ক্রম: **(১) সাথে সাথে key বাতিল/rotate**, (২) logs দেখে অপব্যবহার হয়েছে কিনা, (৩) তারপর ইতিহাস পরিষ্কার। মুছে ফেলা যথেষ্ট না: bot-রা GitHub-এ push হওয়ার কয়েক সেকেন্ডের মধ্যে key খুঁজে ফেলে।

---

## 22.4 Trivy: এক tool-এ অনেক scan

**Trivy** (Aqua Security, open source) DevSecOps-এর সুইস আর্মি ছুরি।

```bash
# install (Ubuntu): অফিসিয়াল apt repo, অথবা Docker দিয়ে চালান:
alias trivy='docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v "$PWD:/src" -w /src aquasec/trivy:latest'

trivy image python:3.9                         # image-এর দুর্বলতা
trivy image --severity HIGH,CRITICAL --ignore-unfixed shop-api:1.0   # শুধু গুরুতর, যেগুলোর fix আছে
trivy fs .                                     # project folder: dependency + secret
trivy config .                                 # Dockerfile, Terraform, K8s YAML-এ ভুল config
trivy image --format cyclonedx -o sbom.json shop-api:1.0   # SBOM বানাও
```

Output উদাহরণ:

```
python:3.9 (debian 12)
Total: 87 (HIGH: 12, CRITICAL: 3)
┌──────────┬────────────────┬──────────┬───────────────┬───────────────┐
│ Library  │ Vulnerability  │ Severity │ Installed     │ Fixed Version │
├──────────┼────────────────┼──────────┼───────────────┼───────────────┤
│ openssl  │ CVE-2025-xxxx  │ CRITICAL │ 3.0.11-1      │ 3.0.15-1      │
```

**সমাধানের ক্রম:** base image update করুন (`python:3.12-slim` বা distroless), dependency update করুন, অব্যবহৃত package সরান। প্রায়ই শুধু base image বদলালেই ৮০% দুর্বলতা চলে যায়।

### CI-তে gate হিসেবে

```yaml
      - name: Image scan
        run: |
          docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:latest \
            image --exit-code 1 --severity CRITICAL --ignore-unfixed \
            ghcr.io/${{ github.repository }}:${{ github.sha }}
```

`--exit-code 1` = CRITICAL পেলে pipeline fail। নতুন team-এ শুরুতে শুধু CRITICAL-এ fail করুন, ধীরে ধীরে কড়া করুন, নাহলে সবাই বিরক্ত হয়ে scan বন্ধ করে দেবে।

---

## 22.5 SAST ও dependency update

```bash
pip install semgrep
semgrep scan --config auto .            # ভাষা চিনে community rule দিয়ে স্ক্যান
```

Semgrep ধরবে যেমন:

```python
cursor.execute("SELECT * FROM users WHERE id = " + user_id)   # ❌ SQL injection
cursor.execute("SELECT * FROM users WHERE id = %s", (user_id,))  # ✅ parameterized
```

GitHub-এ **CodeQL** (Security tab → Code scanning) ও **Dependabot** (`.github/dependabot.yml`) চালু করুন। Dependabot পুরনো ও দুর্বল dependency-র জন্য নিজে নিজে PR খোলে:

```yaml
version: 2
updates:
  - package-ecosystem: pip
    directory: "/"
    schedule: { interval: weekly }
  - package-ecosystem: docker
    directory: "/"
    schedule: { interval: weekly }
  - package-ecosystem: github-actions
    directory: "/"
    schedule: { interval: weekly }
```

বিস্তারিত: Git course-এর [Security, Insights ও Codespaces](../git-github/22-security-insights-codespaces.md)।

---

## 22.6 Supply chain security: SBOM ও image signing

SolarWinds বা xz-utils-এর মতো ঘটনা দেখিয়েছে: আক্রমণকারী আপনার code না, আপনার **build process বা dependency**-তে ঢুকতে পারে। প্রতিরক্ষা:

| পদক্ষেপ | কী | Tool |
|---|---|---|
| **SBOM** | প্রতিটি image-এর উপাদানের তালিকা; নতুন CVE এলে সাথে সাথে জানা যায় কোন image আক্রান্ত | Syft, Trivy |
| **Signing** | Image-এ cryptographic স্বাক্ষর: "এটা আমাদের CI-ই বানিয়েছে" | **Cosign** (Sigstore) |
| **Provenance / SLSA** | কোন source, কোন pipeline, কোন commit থেকে বানানো তার প্রমাণ | GitHub artifact attestations, SLSA |
| **Digest pin** | Tag না, `image@sha256:...` | |
| **Verify at deploy** | স্বাক্ষর ছাড়া image cluster-এ চলতে দেবে না | Kyverno, Sigstore policy-controller |

```bash
# keyless signing: CI-র OIDC পরিচয় দিয়ে (কোনো key সামলাতে হয় না)
cosign sign ghcr.io/myorg/shop-api@sha256:abc123...
cosign verify ghcr.io/myorg/shop-api@sha256:abc123... \
  --certificate-identity-regexp "https://github.com/myorg/.*" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

---

## 22.7 Secret management: Vault ও External Secrets

Secret কোথায় রাখবেন? স্তর অনুযায়ী:

| পদ্ধতি | নিরাপত্তা |
|---|---|
| Code-এ hardcode | ❌ কখনো না |
| `.env` file (Git-এর বাইরে) | Local development-এ ঠিক আছে |
| CI secret (GitHub Secrets) | Pipeline-এর জন্য ভালো |
| Kubernetes Secret | শুধু base64; RBAC + etcd encryption দরকার |
| **Cloud secret manager** (AWS Secrets Manager, Azure Key Vault, GCP Secret Manager) | ✅ Encryption, audit, rotation |
| **HashiCorp Vault / OpenBao** | ✅ সবচেয়ে শক্তিশালী: dynamic secret, lease, বহু-cloud |

### Vault-এর ঝলক

```bash
docker run -d --name vault -p 8200:8200 -e VAULT_DEV_ROOT_TOKEN_ID=root hashicorp/vault   # শুধু dev mode
export VAULT_ADDR=http://127.0.0.1:8200 VAULT_TOKEN=root
vault kv put secret/shop/db password='S3cr3t!' user=shop
vault kv get secret/shop/db
vault kv get -field=password secret/shop/db
```

Vault-এর জাদু: **dynamic secret**। App যখন চায়, Vault database-এ একটা নতুন user বানিয়ে ১ ঘণ্টার জন্য দেয়, তারপর নিজে মুছে ফেলে। ফাঁস হলেও ১ ঘণ্টা পর অকেজো।

### Kubernetes-এ: External Secrets Operator (ESO)

Git-এ শুধু একটা "ঠিকানা", আসল secret cloud-এ:

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: shop-db
  namespace: shop
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager            # আগে থেকে configure করা store
    kind: ClusterSecretStore
  target:
    name: shop-db                        # এই নামে Kubernetes Secret বানাবে
  data:
    - secretKey: DATABASE_PASSWORD
      remoteRef:
        key: prod/shop/db                # AWS Secrets Manager-এর নাম
        property: password
```

এটা GitOps-বান্ধব (Module 19): YAML-এ কোনো গোপন তথ্য নেই।

---

## 22.8 Policy as code: Kyverno

"কোনো pod root হিসেবে চলবে না", "`latest` tag নিষিদ্ধ", "প্রতিটি pod-এ memory limit থাকতেই হবে" — এই নিয়ম document-এ লিখে রাখলে কেউ মানে না। **Kyverno** cluster-এ বাধ্যতামূলক করে: নিয়ম ভাঙা YAML apply-ই হবে না।

```bash
helm repo add kyverno https://kyverno.github.io/kyverno/
helm install kyverno kyverno/kyverno -n kyverno --create-namespace
```

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: disallow-latest-tag
spec:
  validationFailureAction: Enforce          # Audit = শুধু রিপোর্ট, Enforce = আটকাও
  rules:
    - name: require-pinned-tag
      match:
        any:
          - resources:
              kinds: [Pod]
      validate:
        message: "Image-এ ':latest' বা tag-বিহীন ব্যবহার নিষিদ্ধ। নির্দিষ্ট version দিন।"
        pattern:
          spec:
            containers:
              - image: "*:* & !*:latest"
```

```bash
kubectl run test --image=nginx:latest
# Error: admission webhook denied the request: Image-এ ':latest' ... নিষিদ্ধ
```

💡 নতুন policy সবসময় আগে `Audit` mode-এ চালান, কী ভাঙবে দেখুন, তারপর `Enforce`। বিকল্প: **OPA Gatekeeper** (Rego ভাষা)। আর built-in **ValidatingAdmissionPolicy** (CEL ভাষা) ছোট নিয়মের জন্য।

---

## 22.9 Runtime security ও hardening চেকলিস্ট

**Falco** চলমান container-এ সন্দেহজনক আচরণ ধরে: "container-এর ভেতরে shell খোলা হয়েছে", "`/etc/shadow` পড়া হয়েছে", "অপ্রত্যাশিত outbound connection"।

### Architect-এর নিরাপত্তা চেকলিস্ট

| স্তর | করণীয় |
|---|---|
| **Identity** | সবখানে MFA ও SSO; least privilege; static key-এর বদলে role/OIDC |
| **Code** | Branch protection, review, signed commit, secret scanning |
| **Pipeline** | SAST, SCA, image scan, IaC scan gate; action SHA দিয়ে pin; ন্যূনতম token permission |
| **Image** | ছোট base, non-root, নিয়মিত rebuild, sign, SBOM |
| **Cluster** | RBAC, NetworkPolicy (default deny), Pod Security `restricted`, Kyverno, audit log, নিয়মিত upgrade |
| **Cloud** | Private subnet, security group-এ ন্যূনতম port, encryption at rest ও in transit, CloudTrail, GuardDuty |
| **Data** | Backup + **restore পরীক্ষা**, encryption, ব্যক্তিগত তথ্য log-এ না |
| **মানুষ** | Incident response plan, নিয়মিত training, dependency ও access review |

**Compliance framework** যেগুলো শুনবেন: SOC 2, ISO 27001, PCI DSS (card payment), HIPAA (স্বাস্থ্য), CIS Benchmarks (OS/Kubernetes hardening; `kube-bench` দিয়ে পরীক্ষা)।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] Shift left ও DevSecOps-এর মানে বলতে
- [ ] SAST, SCA, DAST, IaC scan, SBOM-এর পার্থক্য বলতে
- [ ] gitleaks + pre-commit দিয়ে secret আটকাতে, আর ফাঁস হলে সঠিক ক্রমে সাড়া দিতে
- [ ] Trivy দিয়ে image, filesystem, config scan করে CI gate বসাতে
- [ ] Dependabot ও Semgrep ব্যবহার করতে
- [ ] Cosign signing ও supply chain security ব্যাখ্যা করতে
- [ ] Vault ও External Secrets দিয়ে secret সামলাতে
- [ ] Kyverno দিয়ে policy বাধ্যতামূলক করতে

## 🧪 Practice

1. `pre-commit` + gitleaks চালু করে একটা নকল AWS key (`AKIA` দিয়ে শুরু ২০ অক্ষর) commit করার চেষ্টা করুন।
2. `trivy image python:3.9` ও `trivy image python:3.12-slim` তুলনা করুন। কতগুলো CVE কমল?
3. `shop-api`-এর CI-তে Trivy gate (CRITICAL-এ fail) যোগ করুন।
4. `trivy config .` দিয়ে Module 14-এর Terraform স্ক্যান করে দুটো সমস্যা ঠিক করুন।
5. Dependabot চালু করে প্রথম PR আসার অপেক্ষা করুন।
6. kind cluster-এ Kyverno install করে `disallow-latest-tag` policy প্রয়োগ করে পরীক্ষা করুন।

---

[⬅ পূর্ববর্তী: Logging ও Tracing](21-logging-tracing-opentelemetry.md) | [Course home](README.md) | [পরবর্তী: SRE Practices ➡](23-sre-practices.md)
