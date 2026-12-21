# Module 14: GitHub Actions (CI/CD)

[⬅ পূর্ববর্তী: Advanced Git](13-advanced-git.md) | [Course home](README.md) | [পরবর্তী: Professional Workflow ও Best Practice ➡](15-workflows-and-best-practices.md)

**Level:** Expert · **সময়:** ২–৩ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 14.1 CI/CD কী?

- **CI (Continuous Integration):** প্রতিটি push বা PR স্বয়ংক্রিয়ভাবে code build ও test করে, ফলে bug সপ্তাহের বদলে কয়েক মিনিটেই ধরা পড়ে।
- **CD (Continuous Delivery/Deployment):** Test pass করার পর code স্বয়ংক্রিয়ভাবে package হয়ে deploy হয় (প্রথমে staging, তারপর production)।

**GitHub Actions** হলো GitHub-এর built-in automation engine। কী ঘটবে তা আপনার repo-র একটি YAML file-এ বর্ণনা করেন; GitHub তা নিজের server-এ ("runner") চালায়।

### শব্দভাণ্ডার

| শব্দ | মানে |
|---|---|
| **Workflow** | `.github/workflows/`-এ রাখা একটি YAML file যা একটি automation বর্ণনা করে |
| **Event / trigger** | যা এটি শুরু করে: `push`, `pull_request`, `schedule`, manual button… |
| **Job** | এক মেশিনে চলা কয়েকটি step-এর একটি দল। Default-এ job গুলো সমান্তরালে চলে |
| **Step** | একটি command (`run:`) বা একটি reusable action (`uses:`) |
| **Action** | একটি reusable building block, যেমন `actions/checkout` |
| **Runner** | মেশিনটি: GitHub-hosted (`ubuntu-latest`, `windows-latest`, `macos-latest`) বা self-hosted |
| **Secret** | Workflow-এর জন্য উপলব্ধ encrypted মান (password, token) |
| **Artifact** | একটি job-এর তৈরি file যা download করা বা অন্য job-এ পাঠানো যায় |

---

## 14.2 আপনার প্রথম workflow

যেকোনো repo-তে `.github/workflows/hello.yml` তৈরি করুন:

```yaml
name: Hello CI

on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:        # adds a "Run workflow" button in the Actions tab

jobs:
  say-hello:
    runs-on: ubuntu-latest
    steps:
      - name: Check out the code
        uses: actions/checkout@v7

      - name: Say hello
        run: echo "Hello from GitHub Actions! Commit is ${{ github.sha }}"

      - name: List files
        run: ls -la
```

(`workflow_dispatch` Actions tab-এ একটি "Run workflow" button যোগ করে।)

```bash
git add .github/workflows/hello.yml
git commit -m "Add first GitHub Actions workflow"
git push
```

Repo-র **Actions** tab খুলুন: run-টি দেখতে পাবেন, এবং প্রতিটি step-এর log-এ click করে ঢুকতে পারবেন। CLI থেকে:

```bash
gh run list
gh run watch            # সর্বশেষ run-এর live অগ্রগতি
gh run view --log-failed
gh workflow run "Hello CI"   # একটি workflow_dispatch workflow চালু করা
```

💡 Action-এর version (`@v7`) সময়ের সাথে বদলায়। প্রতিটি action-এর GitHub page-এ তার সর্বশেষ major version দেখে নিন, এবং **Dependabot**-কে সেগুলো update রাখতে দিন (14.8)।

---

## 14.3 একটি আসল CI pipeline (Python উদাহরণ)

`.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read            # least privilege for the built-in token

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.11", "3.12", "3.13"]   # runs 3 jobs in parallel
    steps:
      - uses: actions/checkout@v7

      - uses: actions/setup-python@v7
        with:
          python-version: ${{ matrix.python-version }}
          cache: pip                   # caches downloaded packages between runs

      - name: Install dependencies
        run: pip install -r requirements.txt

      - name: Lint
        run: ruff check .

      - name: Test
        run: pytest -v
```

(`permissions` built-in token-কে ন্যূনতম অধিকার দেয়; `matrix` তিনটি Python version-এ সমান্তরালে ৩টি job চালায়; `cache: pip` run-গুলোর মাঝে download করা package cache করে।)

একই setup step-এর Node.js সমতুল্য:

```yaml
      - uses: actions/setup-node@v7
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: npm test
```

### Merge-এর আগে CI বাধ্যতামূলক করুন

Repo → **Settings → Rules → Rulesets** (Module 09) → **Require status checks to pass** → job-এর নাম যোগ করুন (যেমন `test (3.12)`)। এখন CI সবুজ না হওয়া পর্যন্ত একটি PR merge করা যাবে না।

---

## 14.4 যে trigger গুলো ব্যবহার করবেন

```yaml
on:
  push:
    branches: [main, "release/**"]
    paths: ["src/**", "requirements.txt"]   # only when these files change
    tags: ["v*"]                             # when a version tag is pushed
  pull_request:
    types: [opened, synchronize, reopened]
  schedule:
    - cron: "0 2 * * 1"        # every Monday 02:00 UTC
  workflow_dispatch:
    inputs:
      environment:
        description: "Where to deploy"
        type: choice
        options: [staging, production]
  release:
    types: [published]
```

(`paths`: শুধু এই file বদলালে; `tags`: version tag push হলে; `cron`: প্রতি সোমবার 02:00 UTC-তে; `inputs`: হাতে চালানোর সময় কোথায় deploy হবে বাছাই।)

---

## 14.5 Secret ও variable

YAML-এ **কখনো** password রাখবেন না। সেগুলো secret হিসেবে রাখুন:

**Repo → Settings → Secrets and variables → Actions → New repository secret** (যেমন `DOCKERHUB_TOKEN`)।

```bash
gh secret set DOCKERHUB_TOKEN          # মান জিজ্ঞেস করে
gh secret set DOCKERHUB_TOKEN < token.txt
gh variable set DOCKERHUB_USER --body "myuser"   # secret নয় এমন configuration
gh secret list
```

ব্যবহার করুন:

```yaml
    steps:
      - run: ./deploy.sh
        env:
          API_KEY: ${{ secrets.API_KEY }}
          REGION: ${{ vars.AWS_REGION }}
```

GitHub log-এ secret-এর মান `***` হিসেবে লুকিয়ে রাখে। Fork থেকে আসা pull request-এ চালু হওয়া workflow-এ secret **পাঠানো হয় না** (অপরিচিতরা যাতে চুরি করতে না পারে)।

### Built-in GITHUB_TOKEN

প্রতিটি run একটি স্বয়ংক্রিয়, স্বল্পমেয়াদি `${{ secrets.GITHUB_TOKEN }}` পায় যা ওই repo-তে সীমিত। `permissions:` দিয়ে এর অধিকার নিয়ন্ত্রণ করুন:

```yaml
permissions:
  contents: write       # e.g. to push tags or create releases
  pull-requests: write  # e.g. to comment on PRs
  packages: write       # e.g. to push images to GitHub Container Registry
```

(`contents: write` tag push বা release তৈরির জন্য; `pull-requests: write` PR-এ comment করার জন্য; `packages: write` GitHub Container Registry-তে image push-এর জন্য।)

---

## 14.6 একটি Docker image build ও push করা (CD উদাহরণ)

```yaml
name: Docker

on:
  push:
    tags: ["v*"]

permissions:
  contents: read
  packages: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - uses: docker/build-push-action@v7
        with:
          context: .
          push: true
          tags: |
            ghcr.io/${{ github.repository }}:${{ github.ref_name }}
            ghcr.io/${{ github.repository }}:latest
```

একটি tag push করুন (`git tag -a v1.0.0 -m "v1.0.0" && git push origin v1.0.0`) এবং image-টি আপনার profile-এর **Packages**-এ দেখা যাবে।

⚠️ `ghcr.io` image-এর নাম অবশ্যই ছোট হাতের অক্ষরে হতে হবে। আপনার username বা repo-তে বড় হাতের অক্ষর থাকলে নামটি নিজে ছোট হাতে set করুন।

---

## 14.7 নিরাপদে deploy: environment, approval ও OIDC

### Manual approval সহ environment

**Settings → Environments → New environment** → `production` → **Required reviewers** যোগ করুন। তারপর:

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production        # pauses until a reviewer clicks "Approve"
    steps:
      - run: ./deploy.sh
        env:
          TOKEN: ${{ secrets.PROD_TOKEN }}   # environment-specific secret
```

(একজন reviewer "Approve" click না করা পর্যন্ত job থেমে থাকে; `PROD_TOKEN` শুধু ওই environment-এর secret।)

### Job-এর নির্ভরতা

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps: [ ... ]
  deploy-staging:
    needs: test                     # waits for test to pass
    runs-on: ubuntu-latest
    steps: [ ... ]
  deploy-prod:
    needs: deploy-staging
    if: github.ref == 'refs/heads/main'
    environment: production
    runs-on: ubuntu-latest
    steps: [ ... ]
```

### OIDC: কোনো key save না করেই cloud-এ deploy

দীর্ঘমেয়াদি AWS/Azure/GCP key secret হিসেবে save না করে, **OpenID Connect**-এর মাধ্যমে cloud-কে সরাসরি GitHub-কে বিশ্বাস করতে দিন। AWS-এর উদাহরণ (আপনার repo-র জন্য `token.actions.githubusercontent.com`-কে বিশ্বাস করে এমন একটি IAM role তৈরির পর):

```yaml
permissions:
  id-token: write
  contents: read

steps:
  - uses: aws-actions/configure-aws-credentials@v6   # check the latest major version
    with:
      role-to-assume: arn:aws:iam::123456789012:role/github-deploy
      aws-region: eu-west-1
  - run: aws s3 sync ./site s3://my-bucket
```

এটিই আজকের best practice: ফাঁস হওয়ার মতো কিছু নেই, rotate করার মতো কিছু নেই।

---

## 14.8 Dependency ও action up to date রাখা: Dependabot

`.github/dependabot.yml`:

```yaml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
  - package-ecosystem: pip          # or npm, docker, terraform, gomod, maven…
    directory: /
    schedule:
      interval: weekly
```

Dependabot version বাড়াতে PR খোলে; আপনার CI সেগুলো স্বয়ংক্রিয়ভাবে test করে।

---

## 14.9 পুনর্ব্যবহার, গতি ও খরচ

```yaml
# Cancel older runs of the same branch when a new push arrives
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

(নতুন push এলে একই branch-এর পুরনো run বাতিল করে।)

```yaml
# Cache anything (e.g. Terraform plugins)
- uses: actions/cache@v6
  with:
    path: ~/.terraform.d/plugin-cache
    key: tf-${{ runner.os }}-${{ hashFiles('**/.terraform.lock.hcl') }}
```

```yaml
# Save build output
- uses: actions/upload-artifact@v7
  with:
    name: dist
    path: dist/
```

- **Reusable workflow:** অন্য repo থেকে একটি shared workflow call করুন `uses: org/shared/.github/workflows/build.yml@main` দিয়ে, আর shared file-এ `on: workflow_call`।
- **Composite action:** কয়েকটি step একসাথে বেঁধে নিজের action বানান (`action.yml`)।
- **Self-hosted runner:** বিশেষ hardware বা private network-এর জন্য নিজের server-এ job চালান (Settings → Actions → Runners)।
- **খরচ:** Public repo free standard runner minute পায়; private repo মাসিক একটি free quota পায়, তারপর প্রতি minute-এ টাকা। **Settings → Billing** দেখুন।

---

## 14.10 Workflow-এর security checklist

- `permissions:` স্পষ্টভাবে, যতটা সম্ভব সংকীর্ণ করে set করুন।
- সর্বোচ্চ supply-chain নিরাপত্তার জন্য third-party action-কে একটি **পূর্ণ commit SHA**-তে pin করুন (যেমন `uses: some/action@8f4b7f8...`); Dependabot তবুও SHA pin update করতে পারে।
- `pull_request_target` নিয়ে খুব সাবধান থাকুন (এটি fork-এর code-এ secret সহ চলে)।
- কখনো secret `echo` করবেন না; কখনো `${{ github.event.* }}` user input সরাসরি `run:` script-এ বসাবেন না (script injection)। এর বদলে `env:` দিয়ে পাঠান:

  ```yaml
  - run: echo "Title: $TITLE"
    env:
      TITLE: ${{ github.event.pull_request.title }}
  ```
- দীর্ঘমেয়াদি cloud key-র বদলে OIDC ব্যবহার করুন।
- **Secret scanning** ও **push protection** চালু করুন (Settings → Code security)।

---

## 14.11 ব্যর্থ run debug করা

- Actions tab-এ লাল step-এর log পড়ুন অথবা `gh run view --log-failed`।
- Debug logging সহ আবার চালান: **Re-run jobs → Enable debug logging**, অথবা `ACTIONS_STEP_DEBUG` = `true` নামে একটি repo secret set করুন।
- YAML syntax যাচাই করুন: "workflow চলছে না"-র ১ নম্বর কারণ indentation ভুল।
- **act** (https://github.com/nektos/act) দিয়ে local-এ workflow test করুন।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] Workflow, job, step, action, runner ও secret ব্যাখ্যা করতে
- [ ] Matrix, caching ও required status check সহ একটি CI workflow লিখতে
- [ ] ন্যূনতম অধিকার দিয়ে secret, variable ও `GITHUB_TOKEN` ব্যবহার করতে
- [ ] একটি tag-এ Docker image build ও push করতে
- [ ] Environment ও approval দিয়ে production deploy নিয়ন্ত্রণ করতে; OIDC ব্যাখ্যা করতে
- [ ] Dependabot set up করে সাধারণ আক্রমণের বিরুদ্ধে workflow শক্ত করতে

## 🧪 Practice

1. `git-practice`-এ "Hello CI" workflow যোগ করে push এবং **Run workflow** button দুভাবেই চালু করুন।
2. প্রতিটি PR-এ সব `.sh` file-এ `shellcheck` চালায় এমন একটি workflow যোগ করুন। ইচ্ছা করে একটি খারাপ script সহ PR খুলে দেখুন এটি fail করে।
3. ওই check-টি একটি ruleset-এ বাধ্যতামূলক করুন।
4. নিজেকে required reviewer করে একটি `production` environment তৈরি করুন এবং approval-এর অপেক্ষা করে এমন একটি job বানান।
5. `github-actions`-এর জন্য `dependabot.yml` যোগ করুন।

---

[⬅ পূর্ববর্তী: Advanced Git](13-advanced-git.md) | [Course home](README.md) | [পরবর্তী: Professional Workflow ও Best Practice ➡](15-workflows-and-best-practices.md)
