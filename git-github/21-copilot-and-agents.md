# Module 21: GitHub Copilot ও Agents (AI দিয়ে কাজ)

[⬅ পূর্ববর্তী: Packages ও Releases](20-packages-and-releases.md) | [Course home](README.md) | [পরবর্তী: Security, Insights ও Codespaces ➡](22-security-insights-codespaces.md)

**Level:** Intermediate → Expert · **সময়:** ১.৫ ঘণ্টা · **Hands-on:** হ্যাঁ (Copilot plan থাকলে)

> ⚠️ **এই বিষয়টি খুব দ্রুত বদলায়।** এই module লেখা হয়েছে **ডিসেম্বর ২০২৬**-এ GitHub-এর docs দেখে। নাম, plan ও দাম বদলে যেতে পারে, তাই কাজ শুরুর আগে https://docs.github.com/copilot দেখে নিন।

---

## 21.1 প্রথমে: GitHub-এ "agent" শব্দের তিনটি মানে

এই course-এ "agent" শব্দটি তিন জায়গায় এসেছে। গুলিয়ে ফেলবেন না:

| শব্দ | মানে | কোথায় শিখেছেন |
|---|---|---|
| **ssh-agent** | আপনার কম্পিউটারে SSH key মনে রাখার ছোট program | [Module 06](06-github-account-and-authentication.md) |
| **Runner** (CI agent) | যে মেশিন GitHub Actions-এর job চালায় | [Module 14](14-github-actions-cicd.md) |
| **AI agent** (Copilot agent) | AI যা নিজে নিজে code পড়ে, পরিবর্তন করে, test চালিয়ে PR তৈরি করে | **এই module** |

(GitHub Desktop-কে কখনো কখনো "desktop agent" বলা হয়, সেটি [Module 11](11-github-desktop-and-vscode.md)-এ আছে।)

---

## 21.2 GitHub Copilot কী?

**GitHub Copilot** হলো GitHub-এর AI সহকারী। এটি কয়েকটি রূপে কাজ করে:

| রূপ | কী করে | কোথায় |
|---|---|---|
| **Code completion** | আপনি টাইপ করার সময় পরের লাইন/function সাজেস্ট করে; `Tab` চাপলে নেয় | VS Code, Visual Studio, JetBrains ইত্যাদি |
| **Copilot Chat** | প্রশ্ন করুন: "এই code কী করে?", "এই error কেন?" | IDE, github.com, GitHub Mobile |
| **Agent mode (IDE-তে)** | আপনার নির্দেশে একাধিক file edit করে, terminal command চালায়, আপনার চোখের সামনে | VS Code ও অন্যান্য IDE |
| **Cloud agent / Copilot in the cloud** | কাজ দিয়ে চলে যান; GitHub-এর cloud-এ নিজে কাজ করে **PR তৈরি করে** | github.com (Agents tab), Mobile, CLI, IDE, Slack/Teams |
| **Copilot code review** | PR-এ reviewer হিসেবে Copilot-কে যোগ করলে comment ও suggestion দেয় | Pull request |
| **Copilot CLI** | Terminal-এ Copilot: প্রশ্ন, command, agent session | আপনার terminal |

### Plan (ডিসেম্বর ২০২৬ অনুযায়ী)

| Plan | কার জন্য | মোটামুটি |
|---|---|---|
| **Free** | সবাই | সীমিত completion ও chat; cloud agent-এর পূর্ণ অভিজ্ঞতা নেই |
| **Pro / Pro+ / Max** | ব্যক্তি | বেশি ব্যবহার, cloud agent, আরও model |
| **Business / Enterprise** | প্রতিষ্ঠান | Admin policy, audit, organisation-ব্যাপী নিয়ন্ত্রণ |

শিক্ষার্থী, শিক্ষক ও জনপ্রিয় open-source maintainer-রা প্রায়ই Pro free পান (**GitHub Education**)। সঠিক দাম ও সুবিধা: https://docs.github.com/copilot/get-started/plans

### চালু করা

1. github.com → avatar → **Copilot settings** (বা https://github.com/settings/copilot) → plan বেছে নিন।
2. VS Code-এ **GitHub Copilot** extension install করে GitHub account দিয়ে sign in করুন।
3. Organisation-এ admin-কে **Copilot policy** থেকে অনুমতি দিতে হয়।

---

## 21.3 AI agent আসলে কীভাবে কাজ করে?

সাধারণ chat শুধু উত্তর দেয়। একটি **agent** একটি লক্ষ্য পেলে নিজে **ধাপে ধাপে কাজ করে**:

```
 লক্ষ্য: "Issue #42 ঠিক করো"
    │
    ▼
 1. Repo ও issue পড়ে বোঝে  ──▶ 2. পরিকল্পনা করে
    │                               │
    ▼                               ▼
 4. Test/linter চালায় ◀──────── 3. File পরিবর্তন করে
    │  (ব্যর্থ হলে ৩-এ ফিরে যায়)
    ▼
 5. একটি branch-এ commit করে PR খোলে ──▶ 6. আপনি review করেন
```

মূল নীতি: **AI কাজ করে, মানুষ সিদ্ধান্ত নেয়।** Agent-এর PR অন্য যেকোনো PR-এর মতোই review, test ও approve করতে হয়।

---

## 21.4 Copilot cloud agent: হাতে-কলমে

### কাজ দেওয়ার উপায়

| কোথা থেকে | কীভাবে |
|---|---|
| **Issue** | Issue-এর **Assignees**-এ **Copilot** বেছে নিন (বা issue page-এ Copilot দিয়ে কাজ শুরুর option) |
| **Agents tab** | Repo-র **Agents** tab (বা github.com/copilot) → কাজটি লিখুন → শুরু |
| **Pull request** | PR-এ Copilot-কে mention করে বলুন কী বদলাতে হবে |
| **Failing Actions run** | ব্যর্থ workflow run থেকে Copilot-কে ঠিক করতে বলা |
| **GitHub Mobile** | Copilot tab → New agent session |
| **IDE / CLI** | VS Code, JetBrains, Copilot CLI থেকে কাজ cloud-এ পাঠানো |
| **Slack / Teams / Jira / Linear** | Integration থাকলে সেখান থেকেই |

### একটি ভালো কাজের বিবরণ (issue) লিখুন

AI-কে স্পষ্ট নির্দেশ দিলে ফল অনেক ভালো হয়:

```markdown
## Goal
Add a `--dry-run` flag to scripts/backup.sh that prints what would be
backed up without copying anything.

## Acceptance criteria
- [ ] `./backup.sh --dry-run` lists files and exits 0
- [ ] Normal behaviour without the flag is unchanged
- [ ] tests/backup_test.sh covers both cases

## Notes
Follow the style in scripts/restore.sh.
```

(লক্ষ্য, কাজ শেষ হওয়ার মাপকাঠি, এবং কোন file দেখে style মানবে তা লিখুন।)

### কাজ চলাকালীন ও শেষে

1. Copilot **Agents** tab-এ একটি session দেখায়; log খুলে দেখা যায় এটি কী পড়ছে, কী চালাচ্ছে।
2. কাজ শেষে একটি **PR** তৈরি হয় (বা আপনি session থেকে PR তৈরি করতে বলেন)।
3. আপনি PR review করুন। পরিবর্তন চাইলে PR-এ comment-এ Copilot-কে mention করে লিখুন, যেমন: `@copilot please also update the README`। এটি আবার কাজ করে একই PR update করে।
4. CI সবুজ ও review ঠিক থাকলে merge।

### নিরাপত্তা বিধি (মনে রাখুন)

- Agent শুধু যে repo-তে আপনার **write access** আছে সেখানেই পরিবর্তন করতে পারে; নইলে read-only।
- Agent-এর PR-ও **branch ruleset ও required review** মেনে চলে; নিজে নিজে `main`-এ merge করতে পারে না।
- Agent-এর তৈরি code-এ bug বা security সমস্যা থাকতে পারে: **review বাধ্যতামূলক।**
- Agent-এর network ও tool নিয়ন্ত্রণ করা যায় (firewall allowlist, MCP server-এর অনুমতি)।
- Secret কখনো issue বা prompt-এ লিখবেন না।

### সীমাবদ্ধতা

- সাধারণত একটি কাজে **একটি repo, একটি branch, একটি PR**।
- GitHub Actions-ভিত্তিক session-এর সময়সীমা আছে (প্রায় এক ঘণ্টা)।
- বড়, অস্পষ্ট কাজে ভালো করে না; ছোট, স্পষ্ট কাজে চমৎকার: bug fix, test যোগ, documentation, dependency update, ছোট feature।

---

## 21.5 Agent-কে আপনার project শেখানো (customization)

Repo-তে কয়েকটি file রাখলে Copilot আপনার নিয়ম মেনে কাজ করে:

| File | কাজ |
|---|---|
| `.github/copilot-instructions.md` | পুরো repo-র জন্য নির্দেশ: build কীভাবে, test কীভাবে, coding style |
| `.github/instructions/<name>.instructions.md` | নির্দিষ্ট path-এর জন্য নির্দেশ (উপরে `applyTo: "terraform/**"`) |
| `AGENTS.md` | যেকোনো AI agent-এর জন্য নির্দেশ (folder-এ সবচেয়ে কাছেরটি প্রযোজ্য); অনেক agent tool এটি বোঝে |
| `.github/workflows/copilot-setup-steps.yml` | Agent কাজ শুরুর আগে environment তৈরি (dependency install ইত্যাদি) |

### উদাহরণ: `.github/copilot-instructions.md`

```markdown
# Project guide for Copilot

- This repo contains Bash and Terraform for our AWS infrastructure.
- Run `make lint` and `make test` before proposing changes.
- Use 2-space indentation in YAML and HCL.
- Never hard-code credentials; read them from environment variables.
- Commit messages follow Conventional Commits (feat:, fix:, docs: ...).
```

### উদাহরণ: `.github/workflows/copilot-setup-steps.yml`

```yaml
name: Copilot setup steps
on: workflow_dispatch
jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with:
          python-version: "3.12"
      - run: pip install -r requirements.txt
```

(Job-এর নাম অবশ্যই `copilot-setup-steps` হতে হবে।)

💡 এই instruction file গুলো মানুষের জন্যও কাজের: নতুন team member-ও এগুলো পড়ে project বুঝতে পারে।

### MCP ও custom agent

- **MCP (Model Context Protocol)** server যুক্ত করে agent-কে বাইরের tool দেওয়া যায় (যেমন database, ticket system)। Repo Settings → **Copilot** → agent/MCP configuration।
- **Custom agent**: নির্দিষ্ট কাজের জন্য আলাদা নির্দেশ ও tool সহ নিজের agent profile (যেমন "docs-writer", "terraform-reviewer")।

---

## 21.6 Copilot code review

1. একটি PR খুলুন → ডানে **Reviewers** → **Copilot** বেছে নিন।
2. কিছুক্ষণ পর Copilot comment ও **suggested changes** দেয়; ভালোগুলো এক click-এ apply করুন।
3. Ruleset-এ **"Automatically request Copilot code review"** চালু করলে প্রতিটি PR-এ স্বয়ংক্রিয়ভাবে হবে।

⚠️ Copilot review মানুষের review-এর **পরিপূরক, বিকল্প নয়।**

---

## 21.7 IDE-তে Copilot (VS Code)

| কাজ | কীভাবে |
|---|---|
| Suggestion নেওয়া | ধূসর লেখা দেখালে `Tab`; বাদ দিতে `Esc` |
| Chat খোলা | `Ctrl+Alt+I` (macOS: `Cmd+Ctrl+I`) বা Chat icon |
| নির্দিষ্ট code নিয়ে প্রশ্ন | Code select করে Chat-এ "Explain this" |
| Agent mode | Chat-এর mode dropdown থেকে **Agent** বেছে কাজ দিন; এটি file বদলায় ও command চালায় (আপনার অনুমতি চেয়ে) |
| Commit message লেখানো | Source Control panel-এ ✨ (sparkle) icon |
| কাজ cloud-এ পাঠানো | Chat থেকে cloud agent-কে delegate করা |

---

## 21.8 অন্যান্য AI agent ও GitHub

GitHub শুধু Copilot নয়, অন্য AI coding agent-এর সাথেও কাজ করে। যেমন **Claude Code** ([Claude course](../claude/README.md) দেখুন) বা অন্য agent GitHub Actions-এ চালানো যায়, বা `gh` CLI দিয়ে issue/PR তৈরি করতে পারে। নিয়ম একই: agent PR তৈরি করবে, মানুষ review করে merge করবে, আর `AGENTS.md`-এর মতো file দিয়ে নির্দেশ দেওয়া যায়।

---

## 21.9 ভালো অভ্যাস (AI agent দিয়ে কাজ)

1. **ছোট ও স্পষ্ট কাজ** দিন, acceptance criteria সহ।
2. **Test থাকলে agent অনেক ভালো কাজ করে**, কারণ নিজের কাজ যাচাই করতে পারে। আগে test, তারপর agent।
3. **প্রতিটি PR মনোযোগ দিয়ে review করুন:** logic, security, অপ্রয়োজনীয় পরিবর্তন।
4. Instruction file (`copilot-instructions.md`, `AGENTS.md`) আপডেট রাখুন।
5. Branch protection ও required review চালু রাখুন (Module 09)।
6. খরচ নজরে রাখুন: Settings → Billing-এ Copilot ও cloud compute ব্যবহার।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] ssh-agent, runner ও AI agent-এর পার্থক্য বলতে
- [ ] Copilot-এর বিভিন্ন রূপ (completion, chat, agent mode, cloud agent, code review) ব্যাখ্যা করতে
- [ ] একটি issue Copilot-কে assign করে তার PR review ও update করাতে
- [ ] `copilot-instructions.md`, `AGENTS.md` ও `copilot-setup-steps.yml` দিয়ে agent customize করতে
- [ ] AI agent ব্যবহারে নিরাপত্তা ও review-এর নিয়ম মানতে

## 🧪 Practice

(Copilot Free থাকলেও ১, ৪ ও ৫ করা যায়; ২ ও ৩-এর জন্য paid plan লাগতে পারে।)

1. VS Code-এ Copilot চালু করে একটি ছোট Bash function লিখতে suggestion ব্যবহার করুন, তারপর Chat-এ "Explain this" জিজ্ঞেস করুন।
2. `git-practice`-এ উপরের ধাঁচে একটি স্পষ্ট issue লিখে Copilot-কে assign করুন। Session log দেখুন, PR review করুন, এবং একটি comment দিয়ে একটি পরিবর্তন করান।
3. একটি PR-এ Copilot-কে reviewer হিসেবে যোগ করুন।
4. Repo-তে `.github/copilot-instructions.md` ও `AGENTS.md` লিখুন।
5. VS Code-এ Source Control-এর ✨ দিয়ে commit message লেখান, তারপর নিজে পড়ে ঠিক করুন।

---

[⬅ পূর্ববর্তী: Packages ও Releases](20-packages-and-releases.md) | [Course home](README.md) | [পরবর্তী: Security, Insights ও Codespaces ➡](22-security-insights-codespaces.md)
