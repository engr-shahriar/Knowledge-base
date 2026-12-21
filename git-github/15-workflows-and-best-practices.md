# Module 15: Professional Workflow ও Best Practice

[⬅ পূর্ববর্তী: GitHub Actions](14-github-actions-cicd.md) | [Course home](README.md) | [পরবর্তী: Troubleshooting ও Cheat Sheet ➡](16-troubleshooting-and-cheatsheet.md)

**Level:** Expert · **সময়:** ১.৫ ঘণ্টা · **Hands-on:** আংশিক

---

## 15.1 Branching strategy: team কীভাবে branch সাজায়

### GitHub Flow (সহজ, web app ও DevOps-এ সবচেয়ে জনপ্রিয়)

```
main ──●──────●──────────●──────●──▶  (always deployable)
        \    /            \    /
         ●──●  feature/a   ●──●  fix/b
```

1. `main` সবসময় deploy করার উপযোগী।
2. প্রতিটি পরিবর্তনের জন্য একটি স্বল্পস্থায়ী branch তৈরি করুন।
3. PR খুলুন, review নিন, CI pass করুক।
4. `main`-এ merge → স্বয়ংক্রিয়ভাবে deploy।

✅ সেরা: continuous deployment, ছোট/মাঝারি team, SaaS, infrastructure repo।

### Trunk-Based Development (উচ্চ দক্ষ team)

সবাই **খুবই** ছোট PR-এর মাধ্যমে `main` ("trunk")-এ commit করে, অন্তত প্রতিদিন merge হয়। অসম্পূর্ণ feature **feature flag**-এর আড়ালে লুকানো থাকে। Release trunk থেকে কাটা হয়।

✅ সেরা: শক্তিশালী automated test সহ পরিপক্ব team। উচ্চ delivery performance-এর জন্য DORA গবেষণা এটি সুপারিশ করে।

### Git Flow (কাঠামোবদ্ধ, পুরনো)

```
main      ──●───────────────●───────▶  (production releases only, tagged)
             \             / \
release        \       ●──●   \
                \     /        \
develop   ──●────●──●───●───────●──▶  (integration)
             \     /     \
feature        ●──●       ●  hotfix/…
```

দীর্ঘস্থায়ী `main` ও `develop`, সাথে `feature/*`, `release/*`, `hotfix/*` branch।

✅ সেরা: নির্ধারিত, version-ভিত্তিক release-এর software (mobile app, install করা product, একাধিক supported version)। ⚠️ প্রতিদিন deploy হওয়া web app-এর জন্য ভারী।

### কোনটি বেছে নেবেন?

| পরিস্থিতি | বেছে নিন |
|---|---|
| main বদলালেই deploy | **GitHub Flow** |
| অভিজ্ঞ team, শক্তিশালী test, feature flag | **Trunk-Based** |
| Version-ভিত্তিক release, কয়েকটি version support | **Git Flow** (অথবা GitHub Flow + `release/*` branch) |
| নিশ্চিত নন | **GitHub Flow** |

---

## 15.2 Commit convention: Conventional Commits

একটি বহুল ব্যবহৃত format যা tool পড়ে স্বয়ংক্রিয়ভাবে changelog ও version number তৈরি করতে পারে:

```
<type>(<optional scope>): <description>

[optional body]

[optional footer, e.g. BREAKING CHANGE: … or Closes #12]
```

| Type | যার জন্য ব্যবহার |
|---|---|
| `feat` | একটি নতুন feature (→ MINOR version) |
| `fix` | একটি bug fix (→ PATCH version) |
| `docs` | শুধু documentation |
| `style` | Formatting, code-এ কোনো পরিবর্তন নেই |
| `refactor` | Code পরিবর্তন যা feature-ও নয়, fix-ও নয় |
| `perf` | Performance উন্নতি |
| `test` | Test যোগ/ঠিক করা |
| `build` | Build system, dependency |
| `ci` | CI configuration |
| `chore` | রক্ষণাবেক্ষণ |
| `feat!` / `BREAKING CHANGE:` | Breaking change (→ MAJOR version) |

উদাহরণ:

```
feat(auth): add login with GitHub
fix(api): return 404 instead of 500 for unknown user
ci: cache pip packages in test workflow
docs(readme): add Windows installation steps
feat(api)!: remove deprecated v1 endpoints
```

Tool: **commitlint** (একটি `commit-msg` hook-এ format বাধ্যতামূলক করে), **release-please** বা **semantic-release** (স্বয়ংক্রিয় versioning ও changelog)।

### Commit পরিচ্ছন্নতার নিয়ম

1. **প্রতি commit-এ একটি যৌক্তিক পরিবর্তন।** "Bug fix এবং ৩০টি file reformat" দুটি commit হওয়া উচিত।
2. **Local-এ প্রায়ই commit করুন, PR-এর আগে পরিষ্কার করুন** (interactive rebase, Module 13)।
3. **কখনো `main`-এ ভাঙা code commit করবেন না।**
4. **Generated file, dependency বা secret commit করবেন না** (Module 05)।
5. **৬ মাস পরের মানুষের জন্য message লিখুন।**

---

## 15.3 Repository পরিচ্ছন্নতার checklist

প্রতিটি গুরুত্বপূর্ণ repo-তে থাকা উচিত:

| File | উদ্দেশ্য |
|---|---|
| `README.md` | এটি কী, কীভাবে install, চালানো, test ও deploy করবেন |
| `.gitignore` | Module 05 |
| `.gitattributes` | Line ending, LFS (Module 05 ও 13) |
| `LICENSE` | Open source-এর জন্য বাধ্যতামূলক (MIT, Apache-2.0, GPL…) |
| `CONTRIBUTING.md` | কীভাবে contribute করবেন, branch/commit convention |
| `CODEOWNERS` | স্বয়ংক্রিয় reviewer (Module 09) |
| `SECURITY.md` | কীভাবে vulnerability report করবেন |
| `.github/pull_request_template.md` | PR checklist |
| `.github/workflows/` | CI/CD (Module 14) |
| `.github/dependabot.yml` | Dependency update |
| `.pre-commit-config.yaml` | Local check (Module 13) |
| `CHANGELOG.md` | প্রতিটি version-এ কী বদলেছে |

সাথে repo setting: `main`-এ branch ruleset, merge-এর পর branch স্বয়ংক্রিয়ভাবে delete (**Settings → General → Automatically delete head branches**), secret scanning ও push protection চালু।

---

## 15.4 Security best practice

1. আপনার account-এ **2FA চালু করুন** (GitHub-এ contribute করতে এমনিতেই বাধ্যতামূলক)।
2. **Passphrase সহ SSH key** বা স্বল্পমেয়াদি fine-grained token ব্যবহার করুন। কখনো সব scope ও মেয়াদহীন classic token নয়।
3. **Commit sign করুন** (Module 13)।
4. **Secret scanning + push protection চালু করুন:** GitHub পরিচিত token format (AWS key, GitHub token, Slack token…) থাকা push আটকে দেয়। Public repo-র জন্য free।
5. Pre-commit ও CI-তে **gitleaks চালান**।
6. **ন্যূনতম অধিকার:** collaborator-দের যতটুকু দরকার সবচেয়ে কম role দিন (Read, Triage, Write, Maintain, Admin)।
7. Ruleset দিয়ে **`main` রক্ষা করুন**।
8. **Third-party Action review করুন** ও pin করুন (Module 14)।
9. **নিয়মিত access audit করুন:** প্রাক্তন team member, পুরনো deploy key ও অব্যবহৃত token সরান।

---

## 15.5 "আমি একটি secret push করে ফেলেছি!" এখন কী?

এই ক্রমে কাজ করুন:

1. **সাথে সাথে secret revoke / rotate করুন।** ধরে নিন এটি copy হয়ে গেছে: bot কয়েক মিনিটের মধ্যেই GitHub-এ key খোঁজে। Commit delete করলে ফাঁস হওয়া **ফেরানো যায় না**।
2. **অপব্যবহার হয়েছে কিনা দেখুন:** cloud billing, access log, audit log।
3. **History থেকে সরান** (যাতে পরে আবার খুঁজে না পাওয়া যায়):
   ```bash
   git clone --mirror git@github.com:me/repo.git
   cd repo.git
   git filter-repo --invert-paths --path config/secrets.env
   # অথবা সব জায়গায় মানটি বদলে দিন:
   #   echo 'AKIAXXXXXXXX==>REMOVED' > replacements.txt
   #   git filter-repo --replace-text replacements.txt
   git push --force --mirror
   ```
4. **Collaborator-দের আবার clone করতে বলুন** (তাদের copy-তে এখনো এটি আছে)।
5. Repo public হলে বা fork থাকলে, cached view ও PR reference মুছতে **GitHub Support**-এর সাথে যোগাযোগ করুন।
6. **আবার যাতে না হয়:** file-টি `.gitignore`-এ যোগ করুন, gitleaks/pre-commit যোগ করুন, push protection চালু করুন, এবং একটি secrets manager-এ যান (GitHub secrets, Vault, AWS Secrets Manager, Azure Key Vault)।

---

## 15.6 Server-এ কাজ (DevOps পরিস্থিতি)

### একটি Linux server-এ Git pull দিয়ে deploy

```bash
# একবার: server-এ একটি key তৈরি করে read-only Deploy Key হিসেবে যোগ করুন (Module 06)
sudo -u deploy ssh-keygen -t ed25519 -C "deploy@web01" -f /home/deploy/.ssh/id_ed25519 -N ""
sudo -u deploy git clone git@github.com:org/site.git /var/www/site

# প্রতিটি deploy-তে:
cd /var/www/site
git fetch --all --tags
git checkout --force v1.4.2         # "main-এ যা আছে" নয়, একটি নির্দিষ্ট tag deploy করুন
```

💡 দীর্ঘমেয়াদে ভালো: production server-এ `git pull` না করে, CI-কে একটি artifact বা container image build করতে দিন এবং সেটি deploy করুন।

### Server ও CI-এর জন্য কাজের setting

```bash
git config --global --add safe.directory /var/www/site   # "detected dubious ownership" error ঠিক করে
git config --global core.sshCommand "ssh -i ~/.ssh/deploy_key -o IdentitiesOnly=yes"
GIT_TERMINAL_PROMPT=0 git pull     # password prompt-এর অপেক্ষা না করে ব্যর্থ হয়
```

### Git-এ Infrastructure as Code (GitOps)

- Terraform/Ansible/Kubernetes manifest Git-এ রাখুন, application code-এর মতোই PR-এর মাধ্যমে review করুন।
- PR-এ CI-তে `terraform plan` চলে এবং comment হিসেবে post হয়; merge-এর পর approval সহ `apply` চলে।
- GitOps tool (**Argo CD**, **Flux**) একটি Git repo নজরে রাখে এবং cluster-কে তার সাথে মিলিয়ে নেয়। **Rollback = `git revert`।**

---

## 15.7 Monorepo vs polyrepo

| | Monorepo (একটি repo, অনেক project) | Polyrepo (প্রতি project-এ একটি repo) |
|---|---|---|
| ✅ | Project জুড়ে একসাথে পরিবর্তন, shared tooling, খোঁজার এক জায়গা | স্পষ্ট মালিকানা, সহজ CI, ছোট clone |
| ⚠️ | Path-filtered CI, sparse-checkout, বড় পরিসরে CODEOWNERS লাগে | Repo জুড়ে পরিবর্তনে অনেক PR; version-এর অমিল |

বড় repo-র জন্য সহায়ক Git feature: `git clone --filter=blob:none`, `git sparse-checkout`, `git maintenance start`, `git worktree`।

---

## 15.8 একজন Git expert-এর অভ্যাস

- প্রতিটি commit-এর আগে `git status` ও `git diff --staged`।
- প্রতিদিন `main` থেকে pull/rebase; branch কয়েক দিন বাঁচিয়ে রাখুন, সপ্তাহ নয়।
- পরিষ্কার বিবরণ সহ ছোট PR; অন্যদের PR দ্রুত review করুন।
- Shared branch-এ কখনো force-push নয়; নিজের branch-এ `--force-with-lease`।
- প্রতিটি release tag করুন; changelog automate করুন।
- আপনার safety net জানুন: `reflog`, `revert`, `stash`, backup (GitHub শেষ ভরসার backup নয়; গুরুত্বপূর্ণ repo mirror করুন)।
- Check automate করুন (pre-commit, CI) যাতে মানুষ formatting নয়, logic review করে।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] GitHub Flow, Trunk-Based ও Git Flow তুলনা করে একটি team-এর জন্য একটি বেছে নিতে
- [ ] Conventional Commit message লিখতে
- [ ] সব standard file ও setting সহ একটি professional repository set up করতে
- [ ] ফাঁস হওয়া secret-এর ক্ষেত্রে সঠিক ক্রমে সঠিক পদক্ষেপ নিতে
- [ ] একটি server-এ Git থেকে নিরাপদে deploy করতে এবং GitOps ব্যাখ্যা করতে

## 🧪 Practice

1. আপনার `git-practice` repo-র জন্য GitHub Flow ও Conventional Commits বর্ণনা করে `CONTRIBUTING.md` লিখুন।
2. `SECURITY.md`, একটি PR template ও CODEOWNERS যোগ করুন।
3. Secret scanning ও push protection চালু করুন। তারপর gitleaks install করে একটি file-এ `AWS_SECRET_ACCESS_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY`-এর মতো একটি নকল key রাখুন এবং `gitleaks detect` (নতুন version-এ `gitleaks git`) চালিয়ে দেখুন এটি ধরা পড়ে। পরে file-টি delete করুন।
4. (একটি practice branch-এ) `git rebase -i` দিয়ে আপনার শেষ ৫টি commit message Conventional Commits format-এ আবার লিখুন।

---

[⬅ পূর্ববর্তী: GitHub Actions](14-github-actions-cicd.md) | [Course home](README.md) | [পরবর্তী: Troubleshooting ও Cheat Sheet ➡](16-troubleshooting-and-cheatsheet.md)
