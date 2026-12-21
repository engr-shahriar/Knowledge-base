# Module 14: GitHub Actions (CI/CD)

[⬅ Previous: Advanced Git](13-advanced-git.md) | [Course home](README.md) | [Next: Professional Workflows & Best Practices ➡](15-workflows-and-best-practices.md)

**Level:** Expert · **Time:** 2–3 hours · **Hands-on:** yes

---

## 14.1 What is CI/CD?

- **CI (Continuous Integration):** every push or PR automatically builds and tests the code, so bugs are caught in minutes instead of weeks.
- **CD (Continuous Delivery/Deployment):** after tests pass, the code is automatically packaged and deployed (to staging, then production).

**GitHub Actions** is GitHub's built-in automation engine. You describe what should happen in a YAML file in your repo; GitHub runs it on its servers ("runners").

### Vocabulary

| Term | Meaning |
|---|---|
| **Workflow** | A YAML file in `.github/workflows/` describing an automation |
| **Event / trigger** | What starts it: `push`, `pull_request`, `schedule`, manual button… |
| **Job** | A group of steps that run on one machine. Jobs run in parallel by default |
| **Step** | One command (`run:`) or one reusable action (`uses:`) |
| **Action** | A reusable building block, e.g. `actions/checkout` |
| **Runner** | The machine: GitHub-hosted (`ubuntu-latest`, `windows-latest`, `macos-latest`) or self-hosted |
| **Secret** | Encrypted value (password, token) available to workflows |
| **Artifact** | A file produced by a job that you can download or pass to another job |

---

## 14.2 Your first workflow

In any repo, create `.github/workflows/hello.yml`:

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

```bash
git add .github/workflows/hello.yml
git commit -m "Add first GitHub Actions workflow"
git push
```

Open the repo's **Actions** tab: you'll see the run, and you can click into each step's logs. From the CLI:

```bash
gh run list
gh run watch            # live progress of the latest run
gh run view --log-failed
gh workflow run "Hello CI"   # trigger a workflow_dispatch workflow
```

💡 Action versions (`@v7`) change over time. Check each action's GitHub page for its latest major version, and let **Dependabot** keep them updated (14.8).

---

## 14.3 A real CI pipeline (Python example)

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

Node.js equivalent of the setup step:

```yaml
      - uses: actions/setup-node@v7
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: npm test
```

### Make CI required before merging

Repo → **Settings → Rules → Rulesets** (Module 09) → **Require status checks to pass** → add the job names (e.g. `test (3.12)`). Now a PR can't be merged until CI is green.

---

## 14.4 Triggers you'll use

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

---

## 14.5 Secrets and variables

**Never** put passwords in the YAML. Store them as secrets:

**Repo → Settings → Secrets and variables → Actions → New repository secret** (e.g. `DOCKERHUB_TOKEN`).

```bash
gh secret set DOCKERHUB_TOKEN          # prompts for the value
gh secret set DOCKERHUB_TOKEN < token.txt
gh variable set DOCKERHUB_USER --body "myuser"   # non-secret configuration
gh secret list
```

Use them:

```yaml
    steps:
      - run: ./deploy.sh
        env:
          API_KEY: ${{ secrets.API_KEY }}
          REGION: ${{ vars.AWS_REGION }}
```

GitHub masks secret values as `***` in logs. Secrets are **not** passed to workflows triggered by pull requests from forks (to stop strangers stealing them).

### The built-in GITHUB_TOKEN

Every run gets an automatic, short-lived `${{ secrets.GITHUB_TOKEN }}` scoped to the repo. Control its rights with `permissions:`:

```yaml
permissions:
  contents: write       # e.g. to push tags or create releases
  pull-requests: write  # e.g. to comment on PRs
  packages: write       # e.g. to push images to GitHub Container Registry
```

---

## 14.6 Build and push a Docker image (CD example)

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

Push a tag (`git tag -a v1.0.0 -m "v1.0.0" && git push origin v1.0.0`) and the image appears under your profile's **Packages**.

⚠️ `ghcr.io` image names must be lowercase. If your username or repo has capitals, set the name explicitly in lowercase.

---

## 14.7 Deploying safely: environments, approvals and OIDC

### Environments with manual approval

**Settings → Environments → New environment** → `production` → add **Required reviewers**. Then:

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

### Job dependencies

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

### OIDC: deploy to the cloud with no stored keys

Instead of saving long-lived AWS/Azure/GCP keys as secrets, let the cloud trust GitHub directly via **OpenID Connect**. Example for AWS (after creating an IAM role that trusts `token.actions.githubusercontent.com` for your repo):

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

This is today's best practice: nothing to leak, nothing to rotate.

---

## 14.8 Keep dependencies and actions up to date: Dependabot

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

Dependabot opens PRs to bump versions; your CI tests them automatically.

---

## 14.9 Reuse, speed and cost

```yaml
# Cancel older runs of the same branch when a new push arrives
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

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

- **Reusable workflows:** call a shared workflow from another repo with `uses: org/shared/.github/workflows/build.yml@main` and `on: workflow_call` in the shared file.
- **Composite actions:** bundle several steps into your own action (`action.yml`).
- **Self-hosted runners:** run jobs on your own servers (Settings → Actions → Runners) for special hardware or private networks.
- **Cost:** public repos get free standard runner minutes; private repos get a monthly free quota, then pay per minute. Check **Settings → Billing**.

---

## 14.10 Security checklist for workflows

- Set `permissions:` explicitly, as narrow as possible.
- Pin third-party actions to a **full commit SHA** (e.g. `uses: some/action@8f4b7f8...`) for maximum supply-chain safety; Dependabot can still update SHA pins.
- Be very careful with `pull_request_target` (it runs with secrets on code from forks).
- Never `echo` secrets; never put `${{ github.event.* }}` user input directly into `run:` scripts (script injection). Pass it through `env:` instead:

  ```yaml
  - run: echo "Title: $TITLE"
    env:
      TITLE: ${{ github.event.pull_request.title }}
  ```
- Use OIDC instead of long-lived cloud keys.
- Enable **secret scanning** and **push protection** (Settings → Code security).

---

## 14.11 Debugging failed runs

- Read the red step's log in the Actions tab or `gh run view --log-failed`.
- Re-run with debug logging: **Re-run jobs → Enable debug logging**, or set a repo secret `ACTIONS_STEP_DEBUG` = `true`.
- Validate YAML syntax: indentation errors are the #1 cause of "workflow not running".
- Test workflows locally with **act** (https://github.com/nektos/act).

---

## ✅ Checkpoint: You can now…

- [ ] Explain workflow, job, step, action, runner and secret
- [ ] Write a CI workflow with a matrix, caching and required status checks
- [ ] Use secrets, variables and the `GITHUB_TOKEN` with least privilege
- [ ] Build and push a Docker image on a tag
- [ ] Gate production deploys with environments and approvals; explain OIDC
- [ ] Set up Dependabot and harden workflows against common attacks

## 🧪 Practice

1. Add the "Hello CI" workflow to `git-practice` and trigger it by push and by the **Run workflow** button.
2. Add a workflow that runs `shellcheck` on all `.sh` files on every PR. Open a PR with a deliberately bad script and watch it fail.
3. Make that check required in a ruleset.
4. Create a `production` environment with yourself as required reviewer and a job that waits for approval.
5. Add `dependabot.yml` for `github-actions`.

---

[⬅ Previous: Advanced Git](13-advanced-git.md) | [Course home](README.md) | [Next: Professional Workflows & Best Practices ➡](15-workflows-and-best-practices.md)
