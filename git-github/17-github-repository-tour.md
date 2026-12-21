# Module 17: GitHub Repository Tour (প্রতিটি Tab, Code বিস্তারিত)

[⬅ পূর্ববর্তী: Troubleshooting ও Cheat Sheet](16-troubleshooting-and-cheatsheet.md) | [Course home](README.md) | [পরবর্তী: Issues ও Projects ➡](18-issues-and-projects.md)

**Level:** Intermediate · **সময়:** ১.৫ ঘণ্টা · **Hands-on:** হ্যাঁ

এই module-এ আমরা GitHub-এর একটি repository page-এর প্রতিটি tab ধরে ধরে দেখব: এটি **কী**, **কীভাবে কাজ করে**, এবং **কীভাবে ব্যবহার করবেন**। Code tab-টি বিস্তারিত দেখব; বাকি tab-গুলোর গভীর আলোচনা পরের module-গুলোতে।

---

## 17.1 এক নজরে সব tab

Repository খুললে উপরে একসারি tab দেখবেন। কোনো tab না দেখালে সেটি repo-র **Settings → General → Features**-এ বন্ধ করা আছে।

| Tab | এটি কী | কোথায় বিস্তারিত |
|---|---|---|
| **Code** | File, folder, branch, commit, README: repo-র আসল বিষয়বস্তু | এই module |
| **Issues** | Bug, feature request ও কাজের তালিকা | [Module 18](18-issues-and-projects.md) |
| **Pull requests** | প্রস্তাবিত পরিবর্তন, review ও merge | [Module 09](09-collaborating-on-github.md) |
| **Agents** | Copilot-কে দেওয়া কাজের session (Copilot থাকলে দেখা যায়) | [Module 21](21-copilot-and-agents.md) |
| **Discussions** | প্রশ্নোত্তর ও আলোচনার forum | [Module 19](19-wiki-discussions-pages.md) |
| **Actions** | CI/CD workflow ও তাদের run | [Module 14](14-github-actions-cicd.md) |
| **Projects** | Issue/PR নিয়ে planning board ও table | [Module 18](18-issues-and-projects.md) |
| **Wiki** | Repo-র সাথে যুক্ত documentation page | [Module 19](19-wiki-discussions-pages.md) |
| **Security** | Vulnerability alert, secret scanning, security policy | [Module 22](22-security-insights-codespaces.md) |
| **Insights** | Contributor, traffic, commit-এর পরিসংখ্যান | [Module 22](22-security-insights-codespaces.md) |
| **Settings** | (Admin-দের জন্য) repo-র সব configuration | এই module, 17.8 |

ডান দিকের **About** অংশে repo-র বিবরণ, website link, **topics** (খোঁজার জন্য tag), license, এবং **Releases**, **Packages**, **Deployments**, **Languages** দেখায় ([Module 20](20-packages-and-releases.md))।

উপরে ডানে তিনটি button:

| Button | কাজ |
|---|---|
| **Watch** | এই repo-র notification কতটা পাবেন (All activity, Participating, Custom: শুধু release, issue ইত্যাদি) |
| **Fork** | Repo-টি নিজের account-এ copy করা (Module 09) |
| **Star** | Bookmark/পছন্দ। আপনার starred তালিকায় যায়; জনপ্রিয়তার একটি মাপকাঠি |

---

## 17.2 Code tab: page-এর গঠন

```
┌─────────────────────────────────────────────────────────────────┐
│ [main ▾] [Branches] [Tags]      [Go to file] [Add file ▾] [Code ▾] │
├─────────────────────────────────────────────────────────────────┤
│ 👤 user  Last commit message         a1b2c3d · 2 days ago  🕒 120 Commits │
├─────────────────────────────────────────────────────────────────┤
│ 📁 src/          Add login page                    3 days ago   │
│ 📁 docs/         Update install guide              1 week ago   │
│ 📄 .gitignore    Initial commit                    1 month ago  │
│ 📄 README.md     Fix typo                          2 days ago   │
├─────────────────────────────────────────────────────────────────┤
│ README.md (নিচে সুন্দরভাবে দেখানো হয়)                            │
└─────────────────────────────────────────────────────────────────┘
```

| অংশ | কী করে |
|---|---|
| **Branch selector** (`main ▾`) | অন্য branch বা tag-এর file দেখতে বদলান; এখান থেকে নতুন branch-ও তৈরি করা যায় (নাম টাইপ করে "Create branch") |
| **Branches** link | সব branch-এর তালিকা: default, আপনার, active, stale; প্রতিটির ahead/behind সংখ্যা, PR status; delete/rename |
| **Tags** link | সব tag/version |
| **Commits** (🕒 সংখ্যা) | এই branch-এর পুরো history, `git log`-এর web version |
| প্রতি file-এর পাশে message | ওই file/folder শেষ কোন commit বদলেছে |
| **README** | Root-এর `README.md` স্বয়ংক্রিয়ভাবে নিচে দেখানো হয়, তাই এটিই repo-র "প্রথম পাতা" |

💡 `README.md`, `LICENSE`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md` থাকলে GitHub এগুলো README-এর পাশে আলাদা tab হিসেবে দেখায়।

---

## 17.3 Code tab: file দেখা ও বোঝা

যেকোনো file-এ click করলে খোলে। উপরের button গুলো:

| Button | কাজ |
|---|---|
| **Preview / Code** | Markdown, CSV, notebook, image সুন্দরভাবে দেখা, বা raw code দেখা |
| **Blame** | প্রতিটি লাইন কে, কোন commit-এ, কবে বদলেছে (`git blame`-এর web version) |
| **History** | শুধু এই file-এর commit history |
| **Raw** | সাজানো ছাড়া plain text (script `curl` করে আনার জন্য) |
| **Copy / Download** | Content copy বা file download |
| ✏️ **Edit** | Browser-এ edit করা (17.4) |
| **Symbols** panel | Code file-এ function/class-এর তালিকা; click করে সেখানে যান |

### লাইনের link share করা

- লাইন নম্বরে click করুন → URL-এর শেষে `#L15` যোগ হয়।
- Shift চেপে আরেকটি লাইনে click → `#L15-L30` (একটি পরিসর)।
- ⚠️ Branch-এর link পরে বদলে যেতে পারে। স্থায়ী link-এর জন্য **`y`** চাপুন: URL-এ branch-এর নামের বদলে commit hash বসে যায় (permalink)।

### কাজের keyboard shortcut

| Key | কাজ |
|---|---|
| `t` | File finder: নাম টাইপ করে যেকোনো file খুঁজুন |
| `.` | পুরো repo **github.dev**-এ খোলে (browser-এ VS Code) |
| `y` | বর্তমান URL-কে permalink বানায় |
| `b` | Blame view খোলে |
| `/` | Search box-এ যান |
| `?` | সব shortcut-এর তালিকা |

### Code search

উপরের search box-এ খুঁজতে পারেন:

```
repo:owner/name "connectionTimeout"      # একটি repo-তে
org:my-company path:*.tf aws_s3_bucket   # একটি organisation-এর সব Terraform file-এ
language:python def main                 # নির্দিষ্ট ভাষায়
symbol:UserService                       # function/class-এর নাম দিয়ে
```

---

## 17.4 Browser থেকে file তৈরি, edit ও upload

Command line ছাড়াই ছোট পরিবর্তন করা যায়:

1. **Add file ▾ → Create new file**: নাম দিন (folder বানাতে নামের মধ্যে `/` দিন, যেমন `docs/setup.md`), content লিখুন।
2. **Add file ▾ → Upload files**: কম্পিউটার থেকে file টেনে আনুন (প্রতি file সর্বোচ্চ 25 MB; বড় হলে command line বা LFS)।
3. কোনো file-এ ✏️ **Edit** → পরিবর্তন করুন।
4. **Commit changes…** click করলে একটি dialog আসে:
   - Commit message লিখুন।
   - **Commit directly to the `main` branch**, অথবা
   - **Create a new branch for this commit and start a pull request** (team-এ এটিই নিরাপদ)।

⚠️ Website-এ commit করার পর local-এ `git pull` করতে ভুলবেন না, নইলে পরের push reject হবে (Module 07)।

💡 অনেকগুলো file-এ বড় কাজের জন্য **`.`** চেপে github.dev খুলুন: একসাথে কয়েকটি file edit করে Source Control panel থেকে একবারে commit করা যায়।

---

## 17.5 Code button: clone ও download

সবুজ **Code ▾** button-এ তিনটি tab:

| Tab | কী দেয় |
|---|---|
| **Local** | HTTPS / SSH / GitHub CLI clone URL; **Open with GitHub Desktop**; **Download ZIP** |
| **Codespaces** | Browser-এ পুরো একটি cloud development environment খোলা ([Module 22](22-security-insights-codespaces.md)) |
| **Copilot** (থাকলে) | Repo নিয়ে Copilot-কে কাজ দেওয়া ([Module 21](21-copilot-and-agents.md)) |

⚠️ **Download ZIP**-এ শুধু file আসে, **Git history আসে না** এবং push করা যায় না। কাজের জন্য সবসময় clone করুন।

---

## 17.6 Commit ও compare page

- **Commits** list থেকে যেকোনো commit-এ click করলে diff, author, parent, ও এর সাথে যুক্ত PR দেখা যায়। Commit-এর একটি লাইনে comment-ও করা যায়।
- পাশে সবুজ ✓ বা লাল ✗ = ওই commit-এ চালানো CI check-এর ফল (Actions)।
- **Verified** badge = signed commit (Module 13)।
- দুটি branch/tag/commit তুলনা করতে URL-এ লিখুন:

```
https://github.com/<owner>/<repo>/compare/main...feature/login
https://github.com/<owner>/<repo>/compare/v1.0.0...v1.1.0
```

এখান থেকে সরাসরি **Create pull request**-ও করা যায়।

---

## 17.7 Branches page বিস্তারিত

**Code → Branches** (বা `https://github.com/<owner>/<repo>/branches`):

- **Default branch**: যেটিতে PR স্বাভাবিকভাবে merge হয় এবং যেটি clone করলে আসে (সাধারণত `main`)। বদলাতে: Settings → General → Default branch।
- প্রতিটি branch-এর পাশে: শেষ commit, `main`-এর চেয়ে কতটা **ahead/behind**, খোলা PR।
- 🗑️ দিয়ে delete; ভুল হলে কিছুক্ষণ **Restore** button থাকে।
- ✏️ দিয়ে rename (খোলা PR ও branch protection rule স্বয়ংক্রিয়ভাবে নতুন নামে চলে যায়)।
- **Stale** = ৩ মাসের বেশি কোনো commit নেই; পরিষ্কারের প্রার্থী।

---

## 17.8 Settings tab: কোথায় কী আছে

শুধু repo-র admin-রা দেখেন। গুরুত্বপূর্ণ অংশ:

| Section | যা করা যায় |
|---|---|
| **General** | Repo-র নাম বদল, default branch, **Features** (Wiki, Issues, Discussions, Projects চালু/বন্ধ), PR merge button-গুলো (merge/squash/rebase) চালু/বন্ধ, "Automatically delete head branches", **Danger Zone**: visibility (public/private), transfer, archive, delete |
| **Collaborators / Collaborators and teams** | মানুষ/team যোগ ও তাদের role (Read, Triage, Write, Maintain, Admin) |
| **Rules → Rulesets** / **Branches** | Branch protection (Module 09) |
| **Actions** | Actions চালু/বন্ধ, কোন action ব্যবহার করা যাবে, `GITHUB_TOKEN`-এর default permission, runner |
| **Environments** | Deploy environment, required reviewer, environment secret (Module 14) |
| **Secrets and variables** | Actions, Codespaces, Dependabot-এর secret |
| **Pages** | GitHub Pages website (Module 19) |
| **Webhooks** | কোনো event ঘটলে বাইরের একটি URL-এ খবর পাঠানো (যেমন Slack, Jenkins) |
| **Deploy keys** | একটি server-এর জন্য এই repo-র SSH key (Module 06) |
| **Code security** | Dependabot, code scanning, secret scanning, push protection (Module 22) |
| **Copilot** | এই repo-তে Copilot agent-এর setting (Module 21) |
| **Integrations / GitHub Apps** | Install করা app-গুলো |

### Role কোনটি কী করতে পারে

| Role | পারে |
|---|---|
| **Read** | দেখা, clone, issue খোলা, comment |
| **Triage** | + issue/PR-এ label, assign, বন্ধ করা (code push নয়) |
| **Write** | + push, PR merge |
| **Maintain** | + কিছু setting পরিচালনা (admin ছাড়া) |
| **Admin** | সবকিছু, delete ও visibility বদলসহ |

⚠️ **Danger Zone**-এর কাজগুলো (delete, visibility বদল, transfer) গুরুতর। Repo delete করলে issue, PR, wiki সব চলে যায়; ভুল হলে মাত্র কিছুদিনের জন্য support-এর মাধ্যমে ফেরত আনা সম্ভব হতে পারে। **Archive** অনেক নিরাপদ বিকল্প: repo read-only হয়ে যায় কিন্তু থেকে যায়।

---

## 17.9 Profile ও repository-কে সুন্দর করা

- **About** (Code tab-এর ডানে ⚙️): বিবরণ, website, **topics** (যেমন `devops`, `terraform`, `bangla-tutorial`) যোগ করুন; মানুষ topic দিয়ে খোঁজে।
- **Social preview**: Settings → General → Social preview-এ একটি ছবি দিলে link share করলে সেটি দেখায়।
- **Profile README**: আপনার username-এর নামে একটি public repo (যেমন `engr-shahriar/engr-shahriar`) বানিয়ে তাতে `README.md` রাখলে তা আপনার GitHub profile-এর উপরে দেখায়।
- **Pinned repositories**: profile-এ সেরা ৬টি repo pin করুন।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] Repository-র প্রতিটি tab কী কাজে লাগে তা বলতে
- [ ] Code tab-এ branch বদলে file, blame, history ও commit দেখতে
- [ ] একটি লাইনের permalink share করতে এবং `t`, `.`, `y` shortcut ব্যবহার করতে
- [ ] Browser থেকে file তৈরি/edit করে PR সহ commit করতে
- [ ] Branches page থেকে branch পরিচালনা করতে
- [ ] Settings-এ feature চালু/বন্ধ, collaborator role ও Danger Zone বুঝতে

## 🧪 Practice

1. আপনার `git-practice` repo খুলে প্রতিটি tab-এ একবার ঢুকুন।
2. `t` চেপে একটি file খুঁজুন, তারপর একটি লাইনের permalink (`y`) copy করুন।
3. Browser-এ `docs/notes.md` তৈরি করুন, "Create a new branch… and start a pull request" বেছে PR খুলে merge করুন।
4. `.` চেপে github.dev-এ দুটি file একসাথে edit করে commit করুন।
5. `compare` page দিয়ে `main` ও একটি পুরনো commit তুলনা করুন।
6. About-এ বিবরণ ও ৩টি topic যোগ করুন, এবং নিজের profile README repo তৈরি করুন।

---

[⬅ পূর্ববর্তী: Troubleshooting ও Cheat Sheet](16-troubleshooting-and-cheatsheet.md) | [Course home](README.md) | [পরবর্তী: Issues ও Projects ➡](18-issues-and-projects.md)
