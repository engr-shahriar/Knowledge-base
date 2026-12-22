# Module 11: CI/CD-এর ধারণা ও GitHub Actions

[⬅ পূর্ববর্তী: Docker Advanced](10-docker-advanced-compose.md) | [Course home](README.md) | [পরবর্তী: Jenkins ও GitLab CI ➡](12-jenkins-gitlab-ci.md)

**Level:** Intermediate · **সময়:** ৩.৫ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 11.1 CI/CD আসলে কী সমস্যার সমাধান করে?

**আগের দিনের গল্প:** ১০ জন developer ৩ মাস ধরে আলাদা আলাদা কাজ করলেন। Release-এর আগের সপ্তাহে সব code একসাথে মেলাতে গিয়ে দেখা গেল শত শত conflict, কিছুই চলে না। একে বলা হতো **"integration hell"**। তারপর একজন engineer হাতে ২০টা ধাপ মেনে server-এ deploy করলেন, ধাপ ১৪ ভুলে গেলেন, site down।

**CI/CD-এর সমাধান:**

- **CI (Continuous Integration):** প্রত্যেকে দিনে কয়েকবার ছোট ছোট পরিবর্তন main-এ মেলায়, আর **প্রতিবার** একটা robot (CI server) নিজে নিজে build ও test চালায়। ভুল থাকলে ১০ মিনিটের মধ্যে জানা যায়, ৩ মাস পরে না।
- **CD (Continuous Delivery/Deployment):** Test পাস করা code একই robot নিজে নিজে staging ও production-এ পৌঁছে দেয়, প্রতিবার একইভাবে।

**উপমা:** CI/CD হলো একটা **স্বয়ংক্রিয় গাড়ি কারখানার assembly line**। প্রতিটি station (lint → test → build → scan → deploy) একটা নির্দিষ্ট পরীক্ষা করে। কোনো station-এ ত্রুটি পেলে line থেমে যায়, খারাপ গাড়ি কখনো শোরুমে পৌঁছায় না।

### একটা আদর্শ pipeline

```
 git push
    │
    ▼
┌────────┐  ┌───────┐  ┌───────┐  ┌─────────┐  ┌─────────┐  ┌──────────┐  ┌────────────┐
│Checkout│─▶│ Lint  │─▶│ Test  │─▶│  Build  │─▶│Security │─▶│Deploy to │─▶│ Deploy to  │
│  code  │  │(style)│  │(unit) │  │ image   │  │  scan   │  │ staging  │  │ production │
└────────┘  └───────┘  └───────┘  └─────────┘  └─────────┘  └──────────┘  └────────────┘
                                                                              ▲
                                                               (manual approval: Delivery)
                                                               (স্বয়ংক্রিয়: Deployment)
```

### জনপ্রিয় CI/CD tool

| Tool | ধরন | কোথায় জনপ্রিয় |
|---|---|---|
| **GitHub Actions** | GitHub-এর ভেতরে, YAML | সবচেয়ে জনপ্রিয়, open source ও startup |
| **GitLab CI/CD** | GitLab-এর ভেতরে, YAML | GitLab ব্যবহারকারী, self-hosted enterprise |
| **Jenkins** | Self-hosted, Groovy (`Jenkinsfile`) | পুরনো ও বড় enterprise, সবচেয়ে বেশি plugin |
| **Azure Pipelines** | Azure DevOps | Microsoft জগত |
| **CircleCI, Buildkite** | SaaS | কিছু product company |
| **Argo CD / Flux** | শুধু CD (GitOps) | Kubernetes (Module 19) |

এই module-এ GitHub Actions, পরের module-এ Jenkins ও GitLab। ধারণা সবখানে একই, শুধু YAML-এর রূপ আলাদা।

💡 GitHub Actions-এর আরও বিস্তারিত (matrix, reusable workflow, environment) আছে Git course-এর [Module 14](../git-github/14-github-actions-cicd.md)-এ।

---

## 11.2 GitHub Actions-এর শব্দভাণ্ডার

| শব্দ | মানে |
|---|---|
| **Workflow** | একটা পূর্ণ automation, `.github/workflows/*.yml` file |
| **Event / trigger** (`on:`) | কখন চলবে: push, pull_request, schedule, manual |
| **Job** | একটা machine-এ চলা ধাপের দল। একাধিক job সমান্তরালে চলে (default) |
| **Step** | Job-এর একটা ধাপ: একটা command (`run:`) বা একটা তৈরি action (`uses:`) |
| **Action** | অন্যের বানানো পুনর্ব্যবহারযোগ্য ধাপ, যেমন `actions/checkout` |
| **Runner** | যে machine-এ job চলে: GitHub-hosted (`ubuntu-latest`) বা self-hosted |
| **Secret** | গোপন মান (password, token), log-এ লুকানো থাকে |
| **Artifact** | Job-এর ফলাফল file যা পরে download করা যায় |

---

## 11.3 প্রথম workflow

Module 10-এর `shop-api` repo-তে `.github/workflows/ci.yml` বানান:

```yaml
name: CI                              # GitHub-এ যে নামে দেখাবে

on:                                   # কখন চলবে
  push:
    branches: [main]
  pull_request:                       # যেকোনো PR-এ
  workflow_dispatch:                  # Actions tab থেকে হাতে চালানোর button

jobs:
  test:
    runs-on: ubuntu-latest            # GitHub-এর দেওয়া Ubuntu VM
    steps:
      - name: Code আনো
        uses: actions/checkout@v7     # repo-র code runner-এ নামাও

      - name: Python সেট করো
        uses: actions/setup-python@v7
        with:
          python-version: "3.12"
          cache: pip                  # pip download cache করো (পরেরবার দ্রুত)

      - name: Dependency install
        run: |
          pip install -r requirements.txt
          pip install pytest ruff

      - name: Lint (code style পরীক্ষা)
        run: ruff check .

      - name: Test
        run: pytest -v
```

`test_app.py` (একটা ছোট test):

```python
from app import app

def test_health():
    client = app.test_client()
    r = client.get("/health")
    assert r.status_code == 200
    assert r.get_json()["status"] == "ok"
```

```bash
git add . && git commit -m "ci: add test workflow" && git push
```

GitHub-এ repo → **Actions** tab। চলমান workflow দেখবেন, প্রতিটি step click করে log পড়তে পারবেন। সব সবুজ ✅ হলে PR-এ সবুজ টিক দেখাবে।

💡 `run: |` এর পরে একাধিক লাইন = একাধিক command, ক্রমানুসারে। কোনো command fail (non-zero exit) করলে step fail, job fail, workflow লাল ❌।

---

## 11.4 Docker image build ও push

```yaml
  build:
    needs: test                       # test job সফল হলে তবেই
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'   # শুধু main branch-এ, PR-এ না
    permissions:
      contents: read
      packages: write                 # ghcr.io-তে push করার অনুমতি
    steps:
      - uses: actions/checkout@v7

      - name: ghcr.io-তে login
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}   # GitHub নিজেই প্রতিটি run-এ এই token দেয়

      - name: Build ও push
        uses: docker/build-push-action@v7
        with:
          context: .
          push: true
          tags: |
            ghcr.io/${{ github.repository }}:${{ github.sha }}
            ghcr.io/${{ github.repository }}:latest
```

| Expression | মান |
|---|---|
| `${{ github.sha }}` | Commit-এর পূর্ণ SHA |
| `${{ github.repository }}` | `owner/repo` |
| `${{ github.actor }}` | যে push করেছে |
| `${{ secrets.X }}` | Repo-র secret |
| `needs: test` | Job-এর মধ্যে নির্ভরতা (ক্রম) |

⚠️ ghcr.io-তে repository নাম ছোট হাতের হতে হবে। আপনার username-এ বড় হাতের অক্ষর থাকলে tag-এ ছোট হাতে লিখুন।

---

## 11.5 Secret ও environment

**Secret যোগ করা:** Repo → Settings → Secrets and variables → Actions → **New repository secret**। যেমন `SSH_PRIVATE_KEY`, `SLACK_WEBHOOK_URL`।

CLI দিয়ে: `gh secret set SLACK_WEBHOOK_URL` (তারপর মান paste)।

```yaml
      - name: Slack-এ জানাও
        if: failure()                  # আগের কোনো step fail করলে তবেই
        run: |
          curl -X POST -H 'Content-type: application/json' \
            --data '{"text":"❌ CI failed on ${{ github.repository }}"}' \
            "${{ secrets.SLACK_WEBHOOK_URL }}"
```

**Environment** (Settings → Environments): `staging`, `production` বানান। Production-এ **Required reviewers** দিন, তাহলে deploy job একজন মানুষের অনুমোদনের জন্য অপেক্ষা করবে। এটাই **Continuous Delivery**-র সেই "button"।

```yaml
  deploy-prod:
    needs: build
    runs-on: ubuntu-latest
    environment: production           # অনুমোদন লাগবে, production-এর secret পাবে
    steps:
      - run: echo "Deploying ${{ github.sha }}"
```

### Cloud-এ deploy: long-lived key-এর বদলে OIDC

পুরনো পদ্ধতি: AWS access key secret-এ রাখা (ফাঁস হলে বিপদ)। আধুনিক পদ্ধতি: **OIDC**, যেখানে GitHub প্রতিটি run-এর জন্য সাময়িক পরিচয় দেয় আর AWS সেটা বিশ্বাস করে স্বল্পমেয়াদি credential দেয়। কোনো স্থায়ী key নেই।

```yaml
    permissions:
      id-token: write                 # OIDC token চাওয়ার অনুমতি
      contents: read
    steps:
      - uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-deploy
          aws-region: ap-southeast-1
      - run: aws sts get-caller-identity    # কে হিসেবে login হলাম দেখাও
```

---

## 11.6 একটা সরল CD: SSH দিয়ে server-এ deploy

Kubernetes শেখার আগে, একটা VM-এ Compose দিয়ে চলা app কীভাবে নিজে নিজে update হবে:

```yaml
  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment: production
    steps:
      - name: SSH key সেট করো
        run: |
          mkdir -p ~/.ssh
          echo "${{ secrets.SSH_PRIVATE_KEY }}" > ~/.ssh/id_ed25519
          chmod 600 ~/.ssh/id_ed25519
          ssh-keyscan -H ${{ secrets.SERVER_HOST }} >> ~/.ssh/known_hosts

      - name: নতুন image চালাও
        run: |
          ssh deploy@${{ secrets.SERVER_HOST }} "
            cd /opt/shop &&
            export IMAGE_TAG=${{ github.sha }} &&
            docker compose pull &&
            docker compose up -d &&
            docker image prune -f
          "

      - name: Smoke test
        run: |
          sleep 10
          curl -fsS https://${{ secrets.SERVER_HOST }}/health
```

Server-এর `compose.yaml`-এ `image: ghcr.io/owner/shop-api:${IMAGE_TAG}`। **Smoke test** = deploy-এর পর সবচেয়ে মৌলিক পরীক্ষা "app কি অন্তত জীবিত?"

---

## 11.7 Pipeline দ্রুত ও নির্ভরযোগ্য করার কৌশল

| কৌশল | কীভাবে |
|---|---|
| **Cache** | `setup-python`/`setup-node`-এ `cache:`, অথবা `actions/cache@v6` |
| **Parallel job** | Lint, unit test, security scan আলাদা job-এ, একসাথে চলবে |
| **Matrix** | একই test একাধিক version-এ: `strategy: matrix: python: ["3.11","3.12","3.13"]` |
| **Path filter** | শুধু `docs/` বদলালে build চালাবেন না: `on: push: paths-ignore: ["docs/**"]` |
| **Concurrency** | একই branch-এ নতুন push এলে পুরনো run বাতিল: `concurrency: { group: ${{ github.ref }}, cancel-in-progress: true }` |
| **Fail fast** | দ্রুত পরীক্ষা (lint) আগে, ধীর (integration test) পরে |
| **Action version pin** | তৃতীয় পক্ষের action commit SHA দিয়ে pin করুন (supply chain নিরাপত্তা) |

### Scheduled ও manual workflow

```yaml
on:
  schedule:
    - cron: "0 3 * * 1"               # প্রতি সোমবার 03:00 UTC (cron Module 03-এর মতোই)
  workflow_dispatch:
    inputs:
      environment:
        type: choice
        options: [staging, production]
```

---

## 11.8 Debugging workflow

- Failed step-এ click করে log পড়ুন; সবচেয়ে উপরের লাল লাইন না, **প্রথম error** খুঁজুন।
- Repo secret `ACTIONS_STEP_DEBUG` = `true` দিলে বিস্তারিত log।
- Local-এ পরীক্ষা: **`act`** tool (`act -j test`) Docker-এ আপনার workflow চালায়।
- YAML ভুল (indentation) হলে workflow-ই শুরু হয় না: Actions tab-এ "Invalid workflow file" দেখায়।
- `gh run list`, `gh run view <id> --log-failed` দিয়ে terminal থেকেই দেখুন।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] CI, Continuous Delivery ও Continuous Deployment-এর পার্থক্য উদাহরণ দিয়ে বলতে
- [ ] Workflow, job, step, action, runner-এর সম্পর্ক বলতে
- [ ] Lint + test চালানো CI workflow লিখতে
- [ ] Docker image build করে ghcr.io-তে push করতে
- [ ] Secret, environment ও manual approval ব্যবহার করতে
- [ ] OIDC কেন static key-এর চেয়ে নিরাপদ ব্যাখ্যা করতে
- [ ] Cache, matrix, concurrency দিয়ে pipeline দ্রুত করতে

## 🧪 Practice

1. `shop-api`-তে CI workflow যোগ করুন। ইচ্ছে করে test ভেঙে push করুন, লাল ❌ দেখুন, ঠিক করে সবুজ করুন।
2. `main`-এর branch protection-এ "Require status checks to pass" চালু করে `test` job বাছাই করুন। এখন ভাঙা test-ওয়ালা PR merge হবে না।
3. Build job যোগ করে image ghcr.io-তে push করুন। GitHub profile-এর Packages-এ image দেখুন।
4. `production` environment বানিয়ে নিজেকে reviewer দিন। Deploy job-এ approval-এর জন্য অপেক্ষা দেখুন।
5. Python 3.11, 3.12, 3.13-এ matrix test চালান।
6. চ্যালেঞ্জ: একটা ছোট cloud VM থাকলে 11.6-এর SSH deploy চালু করুন।

---

[⬅ পূর্ববর্তী: Docker Advanced](10-docker-advanced-compose.md) | [Course home](README.md) | [পরবর্তী: Jenkins ও GitLab CI ➡](12-jenkins-gitlab-ci.md)
