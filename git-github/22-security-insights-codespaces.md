# Module 22: Security, Insights ও Codespaces

[⬅ পূর্ববর্তী: Copilot ও Agents](21-copilot-and-agents.md) | [Course home](README.md)

**Level:** Intermediate → Expert · **সময়:** ১.৫ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 22.1 Security tab: এক নজরে

Repo-র **Security** tab হলো নিরাপত্তার control room। এখানে GitHub আপনার code ও dependency-তে ঝুঁকি খুঁজে দেখায়।

| Feature | কী খোঁজে | Public repo | Private repo |
|---|---|---|---|
| **Dependabot alerts** | আপনার ব্যবহার করা library-তে জানা vulnerability | ✅ Free | ✅ Free |
| **Dependabot security updates** | ঝুঁকিপূর্ণ library ঠিক করতে স্বয়ংক্রিয় PR | ✅ Free | ✅ Free |
| **Dependabot version updates** | নিয়মিত সব dependency update-এর PR (Module 14) | ✅ Free | ✅ Free |
| **Secret scanning** | Code-এ ফাঁস হওয়া password/token/key | ✅ Free | GitHub Secret Protection (paid) লাগে |
| **Push protection** | Secret থাকা push আগেই আটকায় | ✅ Free | Paid |
| **Code scanning (CodeQL)** | আপনার নিজের code-এ security bug (SQL injection, XSS…) | ✅ Free | GitHub Code Security (paid) লাগে |
| **Security policy** | `SECURITY.md`: vulnerability কীভাবে report করবেন | ✅ | ✅ |
| **Security advisories** | নিজের project-এর vulnerability গোপনে ঠিক করে প্রকাশ | ✅ | ✅ |

চালু করুন: **Settings → Code security** (বা Advanced Security)। প্রতিটির পাশে **Enable**।

---

## 22.2 Dependabot: dependency-র পাহারাদার

### কীভাবে কাজ করে

1. GitHub আপনার repo-র `package.json`, `requirements.txt`, `pom.xml`, `go.mod`, `Dockerfile` ইত্যাদি পড়ে একটি **dependency graph** বানায় (Insights → Dependency graph)।
2. GitHub Advisory Database-এ কোনো library-তে vulnerability প্রকাশ হলে, আপনি সেটি ব্যবহার করলে **Dependabot alert** আসে।
3. **Security updates** চালু থাকলে Dependabot নিরাপদ version-এ update করে একটি PR খোলে।
4. আপনার CI PR test করে; আপনি review করে merge করেন।

### Alert সামলানো

Security → **Dependabot** → একটি alert খুলুন:
- কোন package, কোন version ঝুঁকিপূর্ণ, কোন version-এ ঠিক হয়েছে, severity (Critical/High/Medium/Low)।
- **Create Dependabot security update** (PR), বা
- **Dismiss** কারণ সহ (যেমন "vulnerable code is not actually used")।

```bash
# CLI থেকে alert দেখা
gh api repos/<owner>/<repo>/dependabot/alerts --jq '.[] | {number, state, package: .dependency.package.name, severity: .security_advisory.severity}'
```

---

## 22.3 Secret scanning ও push protection

- **Secret scanning** পুরো history-তে AWS key, GitHub token, Slack token, Azure key ইত্যাদির pattern খোঁজে এবং alert দেখায়। অনেক ক্ষেত্রে GitHub সেই provider-কেও জানায়, যাতে তারা token বাতিল করতে পারে।
- **Push protection**: আপনি `git push` করার সময়ই secret ধরা পড়লে push আটকে যায়:

```
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Push cannot contain secrets
remote:   —— AWS Access Key ID ——
remote:     locations:
remote:       - commit: a1b2c3d  path: config.py:12
```

করণীয়: secret-টি commit থেকে সরান (Module 10/15), তারপর আবার push। সত্যিই নকল/test value হলে message-এ দেওয়া link দিয়ে কারণ জানিয়ে অনুমতি নেওয়া যায়।

⚠️ Alert আসা মানে secret ফাঁস হয়ে গেছে: **আগে rotate করুন** ([Module 15](15-workflows-and-best-practices.md), অংশ 15.5)।

---

## 22.4 Code scanning (CodeQL)

**CodeQL** আপনার code-কে database-এর মতো বিশ্লেষণ করে security ভুল খোঁজে (যেমন user input সরাসরি SQL query-তে যাওয়া)।

### চালু করা (সবচেয়ে সহজ)

Settings → Code security → **Code scanning → CodeQL analysis → Set up → Default**। GitHub ভাষা চিনে নেয় এবং প্রতিটি push/PR-এ ও সাপ্তাহিক scan চালায় (GitHub Actions minute খরচ হয়)।

### ফল দেখা

- Security → **Code scanning**: প্রতিটি alert-এ কোন file, কোন লাইন, কেন বিপজ্জনক, কীভাবে ঠিক করবেন।
- PR-এ নতুন সমস্যা হলে PR-এর মধ্যেই comment হিসেবে দেখায়।
- কিছু alert-এর জন্য **Copilot Autofix** একটি সমাধান প্রস্তাব করে ([Module 21](21-copilot-and-agents.md))।

**Advanced setup** (`.github/workflows/codeql.yml`) দিয়ে ভাষা, query set, build step নিজে ঠিক করা যায়।

---

## 22.5 Security policy ও advisory

### `SECURITY.md`

Repo-র root বা `.github/`-এ রাখুন:

```markdown
# Security Policy

## Supported versions
| Version | Supported |
|---------|-----------|
| 2.x     | ✅ |
| 1.x     | ❌ |

## Reporting a vulnerability
Please do NOT open a public issue. Use "Report a vulnerability"
in the Security tab, or email security@example.com.
We reply within 3 working days.
```

### Private vulnerability reporting

Settings → Code security → ✅ **Private vulnerability reporting**। এখন বাইরের কেউ Security tab → **Report a vulnerability** দিয়ে গোপনে জানাতে পারে, public issue না খুলে।

### Security advisory

Security → **Advisories → New draft security advisory**: maintainer-রা গোপনে আলোচনা করে, একটি **private fork**-এ fix তৈরি করে, তারপর advisory প্রকাশ করে (প্রয়োজনে CVE নম্বর অনুরোধ করে)। প্রকাশের পর যারা আপনার package ব্যবহার করে তারা Dependabot alert পায়।

---

## 22.6 Insights tab: repo-র স্বাস্থ্য ও পরিসংখ্যান

| Page | কী দেখায় | কাজে লাগে |
|---|---|---|
| **Pulse** | গত দিন/সপ্তাহ/মাসে কতগুলো PR merge, issue খোলা/বন্ধ, কে কী করেছে | সাপ্তাহিক team summary |
| **Contributors** | প্রতিজন contributor-এর commit, সময়ের সাথে graph | কারা সক্রিয় |
| **Community standards** | README, LICENSE, CODE_OF_CONDUCT, CONTRIBUTING, templates আছে কিনা checklist | Open source repo ঠিকঠাক সাজানো কিনা |
| **Traffic** | গত ১৪ দিনের visitor, clone, কোন site থেকে এসেছে, জনপ্রিয় file | Project-এর পৌঁছানো (শুধু push access থাকলে দেখা যায়) |
| **Commits** | সপ্তাহভিত্তিক commit activity | কাজের গতি |
| **Code frequency** | সপ্তাহে কত লাইন যোগ/মোছা | বড় refactor কখন হয়েছে |
| **Dependency graph** | Dependencies ও Dependents (কারা আপনার package ব্যবহার করে); **Export SBOM** | Supply-chain ও compliance |
| **Network** | সব branch ও fork-এর graph | কে কোথায় কাজ করছে |
| **Forks** | সব fork-এর তালিকা | Community কাজ |
| **Actions usage / performance** | Workflow-এর সময় ও ব্যর্থতা (প্রাপ্যতা plan অনুযায়ী) | CI ধীর বা অস্থির কিনা |

💡 Traffic data মাত্র ১৪ দিন থাকে। দীর্ঘমেয়াদি রাখতে API (`gh api repos/<owner>/<repo>/traffic/views`) দিয়ে নিয়মিত সংগ্রহ করুন।

**SBOM** (Software Bill of Materials): আপনার software-এ কোন কোন package আছে তার তালিকা। অনেক প্রতিষ্ঠান ও সরকারি নিয়মে এখন এটি চাওয়া হয়।

---

## 22.7 Codespaces কী?

**GitHub Codespaces** হলো **cloud-এ একটি পূর্ণ development কম্পিউটার**, যা browser বা VS Code থেকে খোলা যায়। নিজের কম্পিউটারে কিছু install না করেই code লেখা, চালানো, test ও debug করা যায়।

| | github.dev (`.` চাপলে) | Codespaces |
|---|---|---|
| কী | Browser-এ শুধু editor | Editor + একটি আসল Linux মেশিন |
| Terminal / code চালানো | ❌ | ✅ |
| খরচ | Free | মাসিক free allowance, তারপর ঘণ্টা হিসেবে |

কীভাবে কাজ করে: GitHub একটি **container**-ভিত্তিক virtual machine চালু করে, আপনার repo clone করে, `devcontainer.json` অনুযায়ী tool install করে, এবং VS Code সংযুক্ত করে।

### খরচ

Personal account মাসে একটি **free allowance** পায় (core-hour ও storage-এ মাপা; সাধারণত Free account-এ প্রায় 120 core-hour, অর্থাৎ 2-core মেশিনে প্রায় 60 ঘণ্টা, এবং 15 GB storage)। সর্বশেষ সংখ্যা: Settings → Billing। মেশিন বন্ধ থাকলে compute খরচ হয় না, কিন্তু storage হয়।

### একটি Codespace খোলা

1. Repo → **Code ▾ → Codespaces → Create codespace on main**।
2. Browser-এ VS Code খোলে, নিচে terminal-সহ। এখানে `git`, `gh` আগে থেকেই আছে এবং আপনার GitHub login-ও।
3. কাজ করুন, commit ও push করুন: স্বাভাবিক Git।
4. শেষে: github.com/codespaces → ⋯ → **Stop codespace** (৩০ মিনিট নিষ্ক্রিয় থাকলে নিজেই বন্ধ হয়)। দরকার না হলে **Delete**।

```bash
# CLI থেকে
gh codespace create --repo <owner>/<repo> --branch main --machine basicLinux32gb
gh codespace list
gh codespace code        # local VS Code-এ খোলা
gh codespace ssh         # terminal-এ ssh
gh codespace stop
gh codespace delete
```

### Dev container: সবার জন্য একই environment

Repo-তে `.devcontainer/devcontainer.json`:

```json
{
  "name": "DevOps toolbox",
  "image": "mcr.microsoft.com/devcontainers/base:ubuntu",
  "features": {
    "ghcr.io/devcontainers/features/terraform:1": {},
    "ghcr.io/devcontainers/features/aws-cli:1": {},
    "ghcr.io/devcontainers/features/docker-in-docker:2": {}
  },
  "postCreateCommand": "pre-commit install || true",
  "customizations": {
    "vscode": {
      "extensions": ["hashicorp.terraform", "redhat.vscode-yaml"]
    }
  }
}
```

এখন team-এর যে কেউ Codespace খুললেই Terraform, AWS CLI, Docker এবং দরকারি VS Code extension তৈরি পাবে। "আমার কম্পিউটারে তো চলে!" সমস্যা আর থাকে না।

💡 একই `devcontainer.json` local-এও কাজ করে: VS Code-এর **Dev Containers** extension + Docker দিয়ে।

### Codespaces secret

Settings (আপনার profile) → **Codespaces → Secrets**: API key ইত্যাদি রাখুন এবং কোন repo-তে পাওয়া যাবে তা বেছে দিন। Codespace-এর ভেতরে environment variable হিসেবে আসে।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] Security tab-এর প্রতিটি feature কী খোঁজে এবং কোনটি free তা বলতে
- [ ] Dependabot alert ও security update PR সামলাতে
- [ ] Secret scanning ও push protection-এ ধরা পড়লে সঠিক পদক্ষেপ নিতে
- [ ] CodeQL default setup চালু করে alert পড়তে
- [ ] `SECURITY.md` ও private vulnerability reporting set up করতে
- [ ] Insights-এর Pulse, Traffic, Dependency graph থেকে তথ্য নিতে ও SBOM export করতে
- [ ] Codespace খুলে কাজ করতে এবং `devcontainer.json` লিখতে

## 🧪 Practice

1. একটি public practice repo-তে Settings → Code security থেকে Dependabot alerts, security updates, secret scanning, push protection ও CodeQL (Default) চালু করুন।
2. `requirements.txt`-এ একটি পুরনো ঝুঁকিপূর্ণ version লিখুন (যেমন `requests==2.19.0`), push করে Dependabot alert ও PR দেখুন।
3. `SECURITY.md` যোগ করে private vulnerability reporting চালু করুন।
4. Insights → Community standards-এর checklist সবুজ করুন।
5. Dependency graph থেকে SBOM export করুন।
6. একটি Codespace খুলে terminal-এ `git --version`, `gh auth status` চালান, একটি commit push করুন, তারপর Codespace stop ও delete করুন।
7. উপরের `devcontainer.json` যোগ করে নতুন Codespace খুলে `terraform -version` চালান।

---

🎓 **পুরো course শেষ!** এখন আপনি Git-এর command থেকে শুরু করে GitHub-এর প্রতিটি tab, CI/CD, package, AI agent ও security পর্যন্ত জানেন। দরকার হলে [Module 16-এর cheat sheet](16-troubleshooting-and-cheatsheet.md)-এ ফিরে আসুন।

---

[⬅ পূর্ববর্তী: Copilot ও Agents](21-copilot-and-agents.md) | [Course home](README.md)
