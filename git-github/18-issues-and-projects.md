# Module 18: Issues ও Projects (কাজের পরিকল্পনা ও Tracking)

[⬅ পূর্ববর্তী: Repository Tour](17-github-repository-tour.md) | [Course home](README.md) | [পরবর্তী: Wiki, Discussions ও Pages ➡](19-wiki-discussions-pages.md)

**Level:** Intermediate · **সময়:** ১.৫ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 18.1 Issue কী, আর কেন দরকার?

একটি **Issue** হলো একটি কাজের টিকিট: একটি bug, একটি নতুন feature-এর প্রস্তাব, একটি প্রশ্ন, বা শুধু একটি করণীয়। প্রতিটি issue-এর একটি নম্বর থাকে (`#12`), একটি title, বিবরণ, আলোচনা, এবং অবস্থা (**Open** বা **Closed**)।

উপমা: অফিসের whiteboard-এ লাগানো sticky note। কিন্তু এই note-এ আলোচনা করা যায়, কাউকে দায়িত্ব দেওয়া যায়, code-এর সাথে link করা যায়, এবং কাজ শেষ হলে স্বয়ংক্রিয়ভাবে বন্ধ হয়।

**কেন ব্যবহার করবেন:**
- "কী করতে হবে" সবার কাছে এক জায়গায় দেখা যায়।
- কোন code পরিবর্তন কোন সমস্যার জন্য হয়েছিল তার ইতিহাস থাকে।
- নিজের একার project-এও এটি একটি চমৎকার to-do list।

---

## 18.2 একটি issue তৈরি (website)

1. Repo → **Issues** tab → **New issue**।
2. Template থাকলে একটি বেছে নিন (যেমন "Bug report")।
3. **Title**: ছোট ও স্পষ্ট, যেমন `Login fails when password contains #`।
4. **Description** (Markdown সমর্থিত): কী হয়েছে, কী হওয়া উচিত ছিল, কীভাবে আবার ঘটানো যায়, screenshot/log।
5. ডান দিকের panel:

| Field | কাজ |
|---|---|
| **Assignees** | কে কাজটি করবে (নিজেকেও দিতে পারেন; Copilot-কেও, [Module 21](21-copilot-and-agents.md)) |
| **Labels** | শ্রেণি: `bug`, `enhancement`, `documentation`, `good first issue`… |
| **Type** | (Organisation-এ) Bug / Feature / Task-এর মতো issue-এর ধরন |
| **Projects** | কোন Project board-এ যাবে (18.6) |
| **Milestone** | কোন version/sprint-এর অংশ (যেমন `v2.0`) |
| **Relationships** | Parent issue / sub-issue, এবং "blocked by" নির্ভরতা |
| **Development** | এই issue-এর জন্য branch বা PR link করা |

6. **Create** (বা **Submit new issue**)।

### Markdown-এর কাজের কৌশল

```markdown
- [ ] Task list item (click করে tick দেওয়া যায়)
- [x] Done item
@username        → কাউকে mention (notification যায়)
#45              → আরেকটি issue/PR-এর link
a1b2c3d          → একটি commit-এর link
> quote          → উদ্ধৃতি
```

code block-এর জন্য তিনটি backtick (```) দিয়ে শুরু ও শেষ করুন, শুরুতে ভাষার নাম দিন (যেমন ```bash)।

---

## 18.3 Issue-এর জীবনচক্র

```
 Open ──▶ Triage (label, assign) ──▶ In progress (branch/PR) ──▶ PR merged ──▶ Closed
                                                       │
                                     "Closes #12" ─────┘ (স্বয়ংক্রিয়ভাবে বন্ধ)
```

- **বন্ধ করার উপায়:** PR description-এ `Closes #12`/`Fixes #12` লিখে merge, বা নিজে **Close issue** (কারণ: *completed* বা *not planned*), বা **Close as duplicate**।
- **Development → Create a branch**: issue থেকেই একটি branch তৈরি করে সাথে সাথে link হয়ে যায়।
- **Sub-issue**: বড় কাজকে ছোট টুকরোয় ভাগ করুন; parent issue-তে অগ্রগতি (যেমন 3/5) দেখায়।
- **Pin**: গুরুত্বপূর্ণ issue (যেমন "Roadmap") Issues তালিকার উপরে pin করুন (সর্বোচ্চ ৩টি)।
- **Lock conversation**: বিতর্ক বা spam থামাতে।
- **Transfer**: একই owner-এর অন্য repo-তে issue সরানো।

---

## 18.4 Issue খোঁজা ও filter

Issues tab-এর search box-এ:

```
is:open is:issue label:bug
is:issue assignee:@me
is:open no:assignee
author:rahim created:>2026-01-01
milestone:"v2.0" is:closed
sort:updated-desc
```

💡 **Saved view** তৈরি করে প্রিয় filter রেখে দেওয়া যায়। আর github.com-এর উপরে **Issues** (global dashboard) থেকে আপনার সব repo-র issue একসাথে দেখা যায়।

### CLI দিয়ে

```bash
gh issue create --title "Add backup script" --body "Daily DB backup" --label enhancement --assignee @me
gh issue list --label bug --state open
gh issue view 12 --comments
gh issue edit 12 --add-label "priority:high" --milestone "v2.0"
gh issue comment 12 --body "Working on this now"
gh issue develop 12 --checkout       # issue-এর জন্য branch তৈরি করে checkout
gh issue close 12 --reason "not planned"
gh issue reopen 12
```

---

## 18.5 Label, milestone ও template সাজানো

- **Labels**: Issues → **Labels** → New label। ভালো একটি সেট:
  `bug`, `enhancement`, `documentation`, `question`, `priority:high`, `priority:low`, `area:frontend`, `area:infra`, `good first issue`, `help wanted`।
- **Milestones**: Issues → **Milestones** → New milestone (নাম, due date)। প্রতিটি milestone-এ কত % issue বন্ধ হলো তা দেখায়।
- **Issue templates / forms**: Settings → General → Features → Issues → **Set up templates**, অথবা নিজে `.github/ISSUE_TEMPLATE/bug_report.yml` file লিখুন:

```yaml
name: Bug report
description: Report something that is not working
labels: ["bug"]
body:
  - type: textarea
    id: what-happened
    attributes:
      label: What happened?
    validations:
      required: true
  - type: input
    id: version
    attributes:
      label: Version
  - type: dropdown
    id: os
    attributes:
      label: Operating system
      options: [Windows, Linux, macOS]
```

এখন কেউ "Bug report" বেছে নিলে একটি form পূরণ করতে হবে, ফলে তথ্য অসম্পূর্ণ থাকে না।

---

## 18.6 GitHub Projects কী?

**GitHub Projects** হলো একটি পরিকল্পনার tool যা আপনার issue ও PR গুলোকে **spreadsheet**, **Kanban board** বা **timeline (roadmap)** হিসেবে সাজায়। এটি অনেকটা Trello/Jira-এর মতো, কিন্তু সরাসরি আপনার code-এর সাথে যুক্ত।

কীভাবে কাজ করে:
- একটি Project একটি **user** বা **organisation**-এর অধীনে থাকে, এবং **একাধিক repo**-র issue/PR একসাথে রাখতে পারে।
- প্রতিটি item-এর সাথে নিজের তৈরি **field** যোগ করা যায় (Status, Priority, Estimate, Sprint…)।
- Issue বন্ধ হলে বা PR merge হলে item-এর Status স্বয়ংক্রিয়ভাবে বদলাতে পারে।
- Item-এ যা বদলাবেন (যেমন assignee) তা আসল issue-তেও বদলায়; দুটো সবসময় sync থাকে।

---

## 18.7 একটি Project তৈরি (ধাপে ধাপে)

1. আপনার profile (বা organisation) → **Projects** tab → **New project**।
   (অথবা repo → Projects tab → **Link a project / New project**)
2. একটি template বেছে নিন: **Table**, **Board**, **Roadmap**, অথবা তৈরি template যেমন *Team planning*, *Kanban*, *Bug tracker*।
3. নাম দিন, যেমন "Knowledge Base Roadmap" → **Create project**।
4. **Item যোগ করুন**: নিচের সারিতে `#` টাইপ করে repo বেছে issue/PR যোগ করুন, অথবা শুধু লেখা টাইপ করে একটি **draft issue** তৈরি করুন (পরে **Convert to issue**)।
5. Project-টি repo-তে link করুন: Project → ⋯ → Settings → **Manage access / Linked repositories**।

### Field (ঘর)

| Field ধরন | উদাহরণ |
|---|---|
| **Single select** | Status: Todo / In progress / Done; Priority: P0 / P1 / P2 |
| **Text** | Notes |
| **Number** | Estimate (story points বা ঘণ্টা) |
| **Date** | Start date, Target date |
| **Iteration** | Sprint 1, Sprint 2… (প্রতিটি নির্দিষ্ট দৈর্ঘ্যের, যেমন ২ সপ্তাহ; মাঝে ছুটিও রাখা যায়) |

Built-in field: Title, Assignees, Labels, Milestone, Repository, Linked pull requests, Reviewers, Parent issue, Sub-issue progress।

### View (দেখার ধরন)

প্রতিটি Project-এ কয়েকটি **view** tab রাখা যায়:

| Layout | কাজে লাগে |
|---|---|
| **Table** | Spreadsheet-এর মতো; একসাথে অনেক item edit, filter, sort, group |
| **Board** | Kanban: Status অনুযায়ী column; card টেনে এক column থেকে আরেকটিতে নিন |
| **Roadmap** | Date বা iteration field অনুযায়ী timeline; কোন কাজ কবে |

প্রতিটি view-এ **filter** (যেমন `assignee:@me status:"In progress"`), **group by** (যেমন Priority), **sort**, এবং **slice by** (এক পাশে ছোট তালিকা দিয়ে ভাগ) set করে **Save** করুন।

### Board-এ column limit

Board view-এ প্রতিটি column-এ ⋯ → **Set limit** (যেমন "In progress"-এ সর্বোচ্চ ৩টি)। বেশি হলে সতর্কতা দেখায়, যা একসাথে বেশি কাজ ধরে রাখা ঠেকায়।

---

## 18.8 Project automation

### Built-in workflows

Project → ⋯ → **Workflows**। চালু করার মতো:

| Workflow | কী করে |
|---|---|
| **Item added to project** | নতুন item-এর Status = Todo |
| **Item closed** | Issue বন্ধ হলে Status = Done |
| **Pull request merged** | PR merge হলে Status = Done |
| **Item reopened** | আবার খুললে Status = In progress |
| **Auto-add to project** | একটি repo-র নির্দিষ্ট filter-এর (যেমন `label:bug`) নতুন issue স্বয়ংক্রিয়ভাবে যোগ |
| **Auto-archive items** | পুরনো Done item archive করে board পরিষ্কার রাখে |

### Insights (chart)

Project → **Insights**: কতগুলো item কোন Status-এ, burn-up chart, প্রতি assignee-র কাজ। নিজের chart তৈরি করা যায়।

### CLI ও Actions দিয়ে

```bash
gh project list --owner @me
gh project create --owner @me --title "Sprint board"
gh project item-add 3 --owner @me --url https://github.com/<owner>/<repo>/issues/12
gh project field-list 3 --owner @me
```

(`gh project` চালাতে token-এ `project` scope লাগে: `gh auth refresh -s project`।)

GitHub Actions থেকেও GraphQL API দিয়ে Project আপডেট করা যায় (যেমন release হলে item বন্ধ করা)।

---

## 18.9 একটি বাস্তব workflow (ছোট DevOps team)

1. প্রতিটি কাজ একটি issue; template দিয়ে পূরণ করা।
2. সব repo-র issue "Platform Team" Project-এ auto-add হয়।
3. প্রতি সোমবার sprint planning: Table view-এ Priority ও Estimate দিয়ে Iteration field-এ "Sprint 14" বসানো।
4. প্রতিদিন Board view দেখে standup: কে কী করছে, কী আটকে আছে।
5. Developer issue থেকে branch তৈরি করে কাজ করে, PR-এ `Closes #123` লেখে।
6. PR merge → issue বন্ধ → card স্বয়ংক্রিয়ভাবে Done।
7. Roadmap view দিয়ে manager-কে quarter-এর পরিকল্পনা দেখানো।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] Issue কী ও কখন ব্যবহার করবেন তা ব্যাখ্যা করতে
- [ ] Label, assignee, milestone, sub-issue সহ issue তৈরি ও বন্ধ করতে
- [ ] Filter ও `gh issue` দিয়ে issue খুঁজতে ও পরিচালনা করতে
- [ ] Issue form template লিখতে
- [ ] Table, Board ও Roadmap view সহ একটি Project তৈরি করতে
- [ ] Custom field, iteration ও built-in automation set up করতে

## 🧪 Practice

1. `git-practice`-এ ৫টি issue তৈরি করুন, label ও milestone `v1.0` দিন। একটিকে আরেকটির sub-issue বানান।
2. `.github/ISSUE_TEMPLATE/bug_report.yml` যোগ করে নতুন issue খোলার সময় form-টি দেখুন।
3. একটি Project তৈরি করুন: Status, Priority ও ২ সপ্তাহের Iteration field দিয়ে।
4. Board view-এ card টেনে Status বদলান; Roadmap view-এ date set করুন।
5. "Item closed" ও "Auto-add to project" workflow চালু করুন। একটি PR-এ `Closes #1` লিখে merge করে দেখুন card Done-এ যায়।

---

[⬅ পূর্ববর্তী: Repository Tour](17-github-repository-tour.md) | [Course home](README.md) | [পরবর্তী: Wiki, Discussions ও Pages ➡](19-wiki-discussions-pages.md)
