# Module 06: DevOps-এর জন্য Git

[⬅ পূর্ববর্তী: Networking](05-networking-for-devops.md) | [Course home](README.md) | [পরবর্তী: DevOps-এর জন্য Python ➡](07-python-for-devops.md)

**Level:** Beginner · **সময়:** ১.৫ ঘণ্টা (+ পূর্ণ Git course আলাদা) · **Hands-on:** হ্যাঁ

---

## 6.1 এই module কেন ছোট?

এই knowledge base-এ Git, GitHub ও Gist নিয়ে ২২ module-এর একটা **পূর্ণ course** আছে: [Git, GitHub ও Gist: শূন্য থেকে Expert](../git-github/README.md)। Git-এ নতুন হলে **আগে সেই course-এর Module 01–10 শেষ করুন**, তারপর এখানে ফিরে আসুন।

এই module-এ শুধু DevOps engineer-এর দৃষ্টিতে Git-এর যা যা জরুরি, সেগুলোর সারাংশ ও DevOps-নির্দিষ্ট ব্যবহার।

---

## 6.2 DevOps-এ Git কেন কেন্দ্রবিন্দু

DevOps-এ **সবকিছু Git-এ থাকে**, শুধু app code না:

| কী | উদাহরণ file |
|---|---|
| App code | `src/`, `app.py` |
| Container recipe | `Dockerfile`, `compose.yaml` |
| Pipeline | `.github/workflows/ci.yml`, `Jenkinsfile`, `.gitlab-ci.yml` |
| Infrastructure | `main.tf` (Terraform) |
| Server configuration | `playbook.yml` (Ansible) |
| Kubernetes manifest | `deployment.yaml`, Helm chart |
| Monitoring rule | `alerts.yml` |
| Documentation/runbook | `docs/runbook.md` |

কেন? কারণ তখন infrastructure-এর প্রতিটি পরিবর্তনের **ইতিহাস** থাকে (কে, কখন, কেন), **review** হয় (pull request), আর ভুল হলে **revert** করা যায়। "কাল রাতে কে firewall rule বদলেছে?" এর উত্তর `git log`-এ পাওয়া যায়।

---

## 6.3 প্রতিদিনের Git loop (দ্রুত পুনরালোচনা)

```bash
git clone git@github.com:myorg/infra.git     # repo নিজের কম্পিউটারে আনো
cd infra
git switch -c feature/add-redis              # নতুন branch, তৈরি করে সেখানে যাও
# ... file বদলান ...
git status                                   # কী বদলেছে?
git diff                                     # ঠিক কোন লাইন বদলেছে?
git add terraform/redis.tf                   # commit-এর জন্য বাছাই (stage)
git commit -m "feat(redis): add cache cluster for sessions"
git push -u origin feature/add-redis         # GitHub-এ পাঠাও (-u = এই branch-কে track করো)
# GitHub-এ Pull Request খুলুন → CI চলবে → review → merge
git switch main && git pull                  # main update করুন
```

বিস্তারিত: [Module 04: প্রথম Repository](../git-github/04-your-first-repository.md), [Module 07: Remote](../git-github/07-remotes-push-pull-clone.md), [Module 08: Branching](../git-github/08-branching-and-merging.md)।

---

## 6.4 Branching strategy: DevOps team কীভাবে কাজ করে

| Strategy | কীভাবে | কাদের জন্য |
|---|---|---|
| **Trunk-based** | সবাই ছোট, স্বল্পস্থায়ী branch থেকে দিনে কয়েকবার `main`-এ merge। অসম্পূর্ণ feature **feature flag**-এর পেছনে লুকানো | আধুনিক team, Continuous Deployment (সবচেয়ে সুপারিশকৃত) |
| **GitHub Flow** | `main` সবসময় deploy যোগ্য, feature branch → PR → merge → deploy | বেশিরভাগ web app |
| **GitFlow** | `main`, `develop`, `feature/*`, `release/*`, `hotfix/*` | নির্দিষ্ট version release করা software (mobile app, desktop) |

💡 আমার পরামর্শ: শুরু করুন **GitHub Flow** দিয়ে, team পরিপক্ব হলে **trunk-based**-এ যান। GitFlow-এর জটিলতা web service-এ সাধারণত দরকার হয় না। বিস্তারিত: [Workflow ও Best Practice](../git-github/15-workflows-and-best-practices.md)।

---

## 6.5 DevOps-এর জন্য বিশেষ Git অভ্যাস

### ১. Commit message convention (Conventional Commits)

```
feat(api): add product search endpoint
fix(nginx): increase upload size limit to 50MB
chore(deps): bump base image to ubuntu 24.04
ci: cache npm dependencies in pipeline
```

এতে tool নিজে নিজে **changelog** ও **version number** বানাতে পারে (`feat` = minor, `fix` = patch)।

### ২. Tag দিয়ে release চিহ্নিত করা

```bash
git tag -a v1.4.2 -m "Release 1.4.2: cart fix"   # -a = annotated tag (লেখক, তারিখ, message সহ)
git push origin v1.4.2                            # tag GitHub-এ পাঠাও
git tag -l "v1.*"                                 # তালিকা
```

অনেক pipeline শুধু tag push হলে production-এ deploy করে। Semantic version: `MAJOR.MINOR.PATCH`, যেমন `2.5.1`।

### ৩. Secret কখনো Git-এ না

⚠️ Password, API key, `.env`, private key কখনো commit করবেন না। একবার push হলে **ইতিহাসে চিরকাল থাকে**, পরে মুছলেও। সবসময় `.gitignore`-এ রাখুন:

```gitignore
.env
*.pem
*.tfstate
*.tfstate.backup
.terraform/
secrets/
```

ভুল করে push করলে: **সাথে সাথে key টা বাতিল (rotate) করুন**, তারপর ইতিহাস পরিষ্কার করুন। বিস্তারিত: [.gitignore](../git-github/05-gitignore.md), এবং Module 22 (DevSecOps)-এ `gitleaks` দিয়ে স্বয়ংক্রিয় পাহারা।

### ৪. Branch protection

GitHub-এ `main` branch-এ rule দিন: সরাসরি push নিষেধ, PR লাগবে, অন্তত ১ জনের approval, CI সবুজ হতে হবে। এতে কেউ রাত ২টায় সরাসরি production ভাঙতে পারবে না।

### ৫. `CODEOWNERS`

`.github/CODEOWNERS` file:
```
/terraform/   @myorg/platform-team
/k8s/prod/    @myorg/sre-team
```
`terraform/` বদলালে platform team-এর review স্বয়ংক্রিয়ভাবে লাগবে।

### ৬. Monorepo vs polyrepo

| | Monorepo | Polyrepo |
|---|---|---|
| মানে | সব service ও infra একটা repo-তে | প্রতিটা service আলাদা repo |
| সুবিধা | একসাথে পরিবর্তন সহজ, এক জায়গায় সব | স্বাধীন, ছোট, permission সহজ |
| অসুবিধা | বড় হয়, CI-তে "শুধু যা বদলেছে" build করার কৌশল লাগে | একাধিক repo-তে একই পরিবর্তন ঝামেলা |

---

## 6.6 Git ও CI/CD-এর যোগসূত্র

```
git push ─▶ GitHub webhook ─▶ CI server (Actions/Jenkins/GitLab)
                                 ├─ checkout code
                                 ├─ build + test
                                 ├─ Docker image বানাও (tag = commit SHA)
                                 └─ deploy (main branch হলে)
```

💡 Docker image-এর tag হিসেবে **commit SHA** (যেমন `myshop:3f9a2c1`) ব্যবহার করুন। তাহলে production-এ কোন code চলছে, এক নজরে Git-এ খুঁজে পাবেন।

```bash
git rev-parse --short HEAD      # বর্তমান commit-এর ছোট SHA: 3f9a2c1
git describe --tags             # v1.4.2-3-g3f9a2c1 (শেষ tag থেকে ৩ commit পরে)
```

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] DevOps-এ কোন কোন জিনিস Git-এ রাখা হয় বলতে
- [ ] Trunk-based, GitHub Flow ও GitFlow-এর পার্থক্য বলতে
- [ ] Conventional commit লিখতে ও release tag push করতে
- [ ] Secret Git-এ গেলে কী করবেন বলতে
- [ ] Branch protection ও CODEOWNERS কেন দরকার ব্যাখ্যা করতে

## 🧪 Practice

1. GitHub-এ `devops-lab` নামে একটা repo বানান। এই course-এর বাকি সব lab এখানে রাখবেন।
2. `.gitignore`-এ উপরের secret pattern গুলো যোগ করে commit করুন।
3. `main`-এ branch protection চালু করুন (Settings → Branches/Rules)।
4. একটা feature branch-এ Module 04-এর backup script যোগ করে PR খুলুন ও নিজেই merge করুন।
5. `v0.1.0` tag বানিয়ে push করুন, GitHub-এ Releases পাতায় দেখুন।

---

[⬅ পূর্ববর্তী: Networking](05-networking-for-devops.md) | [Course home](README.md) | [পরবর্তী: DevOps-এর জন্য Python ➡](07-python-for-devops.md)
