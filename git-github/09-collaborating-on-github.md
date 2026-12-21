# Module 09: GitHub-এ একসাথে কাজ (Pull Request, Fork, Issue, Review)

[⬅ পূর্ববর্তী: Branching ও Merging](08-branching-and-merging.md) | [Course home](README.md) | [পরবর্তী: নিরাপদে Undo করা ➡](10-undoing-changes.md)

**Level:** Intermediate · **সময়:** ১.৫ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 9.1 একটি GitHub repository page ঘুরে দেখা

| Tab | সেখানে যা আছে |
|---|---|
| **Code** | File, branch, README, সবুজ **Code** button (clone URL) |
| **Issues** | Bug report, feature request, করণীয় কাজ |
| **Pull requests** | Review ও merge-এর অপেক্ষায় থাকা প্রস্তাবিত পরিবর্তন |
| **Actions** | CI/CD workflow run (Module 14) |
| **Projects** | পরিকল্পনার জন্য Kanban board ও table |
| **Wiki** | ঐচ্ছিক বিস্তারিত documentation |
| **Security** | Dependabot alert, secret scanning, code scanning |
| **Insights** | Contributor, traffic, commit activity |
| **Settings** | (Admin) collaborator, branch, rule, secret, webhook |

💡 যেকোনো repo page-এ **`.`** (দাঁড়ি/full stop) চাপলে এটি **github.dev**-এ খোলে, browser-এ একটি VS Code editor। File খুঁজতে **`t`** চাপুন।

---

## 9.2 একসাথে কাজের দুটি উপায়

| Model | কারা | কীভাবে |
|---|---|---|
| **Shared repository** | Team ও company | সবাই collaborator, একই repo-তে **branch** push করে, PR খোলে |
| **Fork & pull** | Open source, বাইরের মানুষ | তাদের repo-তে push করতে পারেন না, তাই নিজের account-এ **fork** (copy) করেন, সেখানে push করেন, তারপর PR খোলেন |

### Collaborator যোগ করা (shared model)

Repo → **Settings → Collaborators** (personal repo) বা **Collaborators and teams** (organisation repo) → **Add people**। তারা একটি email invitation পাবে।

---

## 9.3 Pull Request (PR): GitHub-এর হৃদয়

একটি **pull request** বলে: *"আমি branch X-এ পরিবর্তন করেছি। অনুগ্রহ করে review করে main-এ merge করুন।"* এটি diff দেখায়, মানুষকে লাইন ধরে comment করতে দেয়, automated check চালায়, এবং আলোচনাটি চিরকাল রেকর্ড রাখে।

### পূর্ণ PR workflow (shared repo)

```bash
# 1. নতুন করে শুরু
git switch main
git pull

# 2. Branch
git switch -c feature/add-contact-page

# 3. কাজ ও commit
echo "Contact: hello@example.com" > contact.md
git add contact.md
git commit -m "Add contact page"

# 4. Branch push
git push -u origin feature/add-contact-page
```

Git একটি link দেখায়: `Create a pull request for 'feature/add-contact-page' on GitHub by visiting: https://github.com/...`

```bash
# 5a. Terminal থেকে PR খুলুন
gh pr create --title "Add contact page" --body "Adds a contact page with support email." --base main

# 5b. ...অথবা link খুলুন / GitHub-এ হলুদ "Compare & pull request" banner-এ click করুন
```

### একটি ভালো PR লেখা

- **Title:** কী করে, commit summary-র মতো।
- **Description:** *কেন* দরকার, *কী* বদলেছে, *কীভাবে test* করবেন, UI পরিবর্তনের screenshot।
- **Issue link করুন:** `Closes #12` বা `Fixes #12` লিখলে PR merge হলে issue স্বয়ংক্রিয়ভাবে বন্ধ হয়।
- **ছোট রাখুন।** ~৪০০ লাইনের কম পরিবর্তনে আসল review হয়। ৩,০০০ লাইনে না পড়েই "LGTM" আসে।
- এখনো তৈরি নয় এমন কাজ আগেভাগে share করতে **Draft PR** (`gh pr create --draft`) ব্যবহার করুন।

### একটি PR review করা

PR → **Files changed** tab-এ:

- কোনো লাইনের পাশে **+** click করে comment করুন।
- **"Add a suggestion"** (± icon) দিয়ে নির্দিষ্ট code পরিবর্তন প্রস্তাব করুন যা author এক click-এ apply করতে পারেন।
- শেষে **Review changes** → **Comment**, **Approve** বা **Request changes**।

CLI থেকে:

```bash
gh pr list                     # খোলা PR
gh pr checkout 42              # test করতে PR #42 local-এ checkout
gh pr diff 42
gh pr review 42 --approve
gh pr review 42 --request-changes --body "Please add tests"
```

### Feedback-এর পর PR update করা

শুধু **একই branch-এ** commit করে push করুন। PR স্বয়ংক্রিয়ভাবে update হয়:

```bash
git commit -am "Address review: validate email format"
git push
```

### একটি PR merge করা: তিনটি button

| Button | ফলাফল | কখন ব্যবহার |
|---|---|---|
| **Create a merge commit** | সব commit + একটি merge commit | প্রতিটি commit-এর পূর্ণ history চাইলে |
| **Squash and merge** | PR-এর সব commit main-এ **একটি** commit হয় | সবচেয়ে জনপ্রিয়; main পরিষ্কার রাখে |
| **Rebase and merge** | PR commit গুলো main-এর উপর বসানো, merge commit ছাড়া | আলাদা commit সহ সরলরেখার history |

```bash
gh pr merge 42 --squash --delete-branch
```

Merge-এর পর local-এ গুছিয়ে নিন:

```bash
git switch main
git pull
git branch -d feature/add-contact-page
```

---

## 9.4 Fork & Pull workflow (অন্যের project-এ contribute করা)

```bash
# 1. GitHub-এ Fork করুন (উপরে ডানে Fork button) অথবা:
gh repo fork <owner>/<repo> --clone
cd <repo>

# Website-এ fork করে থাকলে, আপনার fork clone করুন:
git clone git@github.com:<you>/<repo>.git
cd <repo>

# 2. মূলটি "upstream" হিসেবে যোগ করুন
git remote add upstream https://github.com/<owner>/<repo>.git
git remote -v
#   origin    → আপনার fork (push করতে পারেন)
#   upstream  → মূল (আপনার জন্য read-only)

# 3. Branch, কাজ, commit, আপনার fork-এ push
git switch -c fix/typo-in-docs
# ...edit...
git commit -am "Fix typo in installation docs"
git push -u origin fix/typo-in-docs

# 4. আপনার fork-এর branch থেকে upstream main-এ PR খুলুন
gh pr create --repo <owner>/<repo>
```

### আপনার fork up to date রাখা

```bash
git switch main
git fetch upstream
git rebase upstream/main        # অথবা: git merge upstream/main
git push origin main
```

অথবা আপনার fork-এর GitHub page-এ **Sync fork** click করুন, বা `gh repo sync`।

💡 Open source-এ contribute করার আগে project-এর `CONTRIBUTING.md` ও `CODE_OF_CONDUCT.md` পড়ুন। **good first issue** label দেওয়া issue খুঁজুন।

---

## 9.5 Issue

Issue দিয়ে bug, idea ও task track করা হয়।

- **Label** (`bug`, `enhancement`, `documentation`), **assignee** ও **milestone** ব্যবহার করুন।
- যেকোনো জায়গায় `#123` দিয়ে issue উল্লেখ করুন; hash দিয়ে commit উল্লেখ করুন; `@username` দিয়ে মানুষকে mention করুন।
- PR description বা commit message-এ বন্ধ করার keyword: `close`, `closes`, `closed`, `fix`, `fixes`, `fixed`, `resolve`, `resolves`, `resolved` + `#number`।
- **Issue template** (`.github/ISSUE_TEMPLATE/`) reporter-দের পূরণ করার জন্য একটি form দেয়।

```bash
gh issue create --title "Login button broken on mobile" --label bug
gh issue list --assignee @me
gh issue close 12
```

---

## 9.6 Main branch রক্ষা করা (team setting)

যে কাউকে (রাত ২টার আপনাকেও) সরাসরি `main`-এ ভাঙা code push করা থেকে আটকান:

Repo → **Settings → Rules → Rulesets → New branch ruleset** (বা পুরনো **Settings → Branches → Branch protection rules**)। `main` target করে চালু করুন:

- ✅ **Require a pull request before merging** (১+ approval সহ)
- ✅ **Require status checks to pass** (Module 14-এর আপনার CI test)
- ✅ **Require conversation resolution before merging**
- ✅ **Block force pushes**
- ✅ **Restrict deletions**
- ঐচ্ছিক: **Require linear history**, **Require signed commits**

💡 **Free personal account**-এ ruleset ও branch protection **public** repo-তে কার্যকর হয়। **Private** repo-র জন্য paid plan (Pro, Team বা Enterprise) লাগে। Private repo-তে অনুশীলন করলে এই ধাপের জন্য একটি public test repo তৈরি করুন।

### CODEOWNERS: স্বয়ংক্রিয় reviewer

`.github/CODEOWNERS` তৈরি করুন:

```
# Everything: platform team reviews
*                     @my-org/platform-team

# Terraform: infra team
/terraform/           @my-org/infra-team

# CI workflows: DevOps lead
/.github/workflows/   @devops-lead
```

"Require review from Code Owners" চালু থাকলে ওই path-এ হাত দেওয়া PR-এ তাদের approval লাগবে।

### PR template

`.github/pull_request_template.md` প্রতিটি নতুন PR আগে থেকে পূরণ করে দেয়:

```markdown
## What
## Why
## How to test
## Checklist
- [ ] Tests added/updated
- [ ] Docs updated
```

---

## 9.7 জানার মতো অন্যান্য GitHub feature

| Feature | ব্যবহার |
|---|---|
| **Releases** | Note ও download-যোগ্য file সহ একটি tagged version package করা (`gh release create v1.0.0`) |
| **GitHub Pages** | একটি repo থেকে free static website hosting (Settings → Pages) |
| **Discussions** | একটি project-এর জন্য forum ধাঁচের প্রশ্নোত্তর |
| **Projects** | Issue ও PR-এর সাথে যুক্ত Kanban/table পরিকল্পনা |
| **Dependabot** | ঝুঁকিপূর্ণ dependency update করতে স্বয়ংক্রিয় PR (Settings → Code security) |
| **Codespaces** | Browser-এ একটি পূর্ণ cloud dev environment |
| **Templates** | একটি repo-কে template চিহ্নিত করলে অন্যরা সেখান থেকে নতুন repo শুরু করতে পারে |
| **Organizations** | Company/team-এর জন্য সূক্ষ্ম permission সহ shared account |

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] একটি pull request খুলতে, review, update ও merge করতে (web ও `gh`)
- [ ] Merge, squash ও rebase merge-এর মধ্যে বেছে নিতে
- [ ] একটি project fork করে `upstream`-এর সাথে sync রাখতে এবং contribute করতে
- [ ] Label ও closing keyword সহ issue ব্যবহার করতে
- [ ] Rule দিয়ে `main` রক্ষা করতে এবং CODEOWNERS set up করতে

## 🧪 Practice

1. আপনার `git-practice` repo-তে "Add contact page" নামে একটি issue তৈরি করুন।
2. Branch, commit, push করে এমন একটি PR খুলুন যার description-এ লেখা `Closes #1`।
3. নিজের PR review করুন: একটি comment ও একটি suggestion দিন। Suggestion-টি apply করুন।
4. Squash-merge করে দেখুন issue স্বয়ংক্রিয়ভাবে বন্ধ হয়।
5. `main`-এর জন্য PR বাধ্যতামূলক করে একটি branch ruleset যোগ করুন, তারপর সরাসরি main-এ `git push` চেষ্টা করে দেখুন তা reject হয়।
6. যেকোনো public repo fork করুন (যেমন একটি "first-contributions" practice repo), `upstream` যোগ করে sync করুন।

---

[⬅ পূর্ববর্তী: Branching ও Merging](08-branching-and-merging.md) | [Course home](README.md) | [পরবর্তী: নিরাপদে Undo করা ➡](10-undoing-changes.md)
