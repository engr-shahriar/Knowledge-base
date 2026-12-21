# Module 07: Remote: Push, Pull, Fetch ও Clone

[⬅ পূর্ববর্তী: GitHub Account ও Authentication](06-github-account-and-authentication.md) | [Course home](README.md) | [পরবর্তী: Branching ও Merging ➡](08-branching-and-merging.md)

**Level:** Intermediate · **সময়:** ১–১.৫ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 7.1 Remote কী?

একটি **remote** হলো আপনার repository-র আরেকটি copy, সাধারণত GitHub-এ। আপনার local repo এর জন্য একটি **ডাকনাম** ও **URL** মনে রাখে। প্রচলিত নিয়মে মূল remote-এর নাম **`origin`**।

```
 Your laptop (local repo)                 GitHub (remote "origin")
 ┌──────────────────────┐   git push    ┌──────────────────────┐
 │  main: A─B─C─D       │ ────────────▶ │  main: A─B─C─D       │
 │                      │ ◀──────────── │                      │
 └──────────────────────┘ git fetch/pull└──────────────────────┘
```

শুরু করার দুটি উপায়:

- **পরিস্থিতি ১:** আপনার কাছে আগে থেকেই একটি local repo আছে → GitHub-এ একটি খালি repo তৈরি করুন → যুক্ত করে push করুন (7.2)।
- **পরিস্থিতি ২:** Repo আগে থেকেই GitHub-এ আছে → এটি **clone** করুন (7.4)।

---

## 7.2 পরিস্থিতি ১: একটি বিদ্যমান local repo GitHub-এ push করা

### ধাপ ১: GitHub-এ একটি খালি repo তৈরি করুন

**Web:** GitHub → **+** (উপরে ডানে) → **New repository** → নাম `git-practice` → Public বা Private → ⚠️ "Add a README", ".gitignore" বা "license"-এ **tick দেবেন না** (আপনার local repo-তে আগে থেকেই history আছে; এখানে file যোগ করলে প্রথম push-এ conflict হয়) → **Create repository**।

**CLI বিকল্প (এক command-এ সব):**

```bash
cd git-practice
gh repo create git-practice --private --source=. --remote=origin --push
```

### ধাপ ২: যুক্ত করে push করুন (website ব্যবহার করে থাকলে)

GitHub আপনাকে এই command গুলো দেখায়। আপনার repo-র ভেতরে চালান:

```bash
git remote add origin https://github.com/<your-username>/git-practice.git
#   অথবা SSH:  git remote add origin git@github.com:<your-username>/git-practice.git

git branch -M main          # নিশ্চিত করুন branch-এর নাম main
git push -u origin main
```

- `git remote add origin <url>`: remote-টি `origin` নামে save করে।
- `git push -u origin main`: `main` branch-টি `origin`-এ upload করে, আর `-u` (`--set-upstream`) আপনার local `main`-কে `origin/main`-এর সাথে যুক্ত করে। এরপর শুধু `git push` ও `git pull` জানবে কোথায় যেতে হবে।

GitHub page refresh করুন: আপনার file ও commit সেখানে। 🎉

### Windows PowerShell-এও একই

Command হুবহু এক। Sign in করতে বলা হলে Git Credential Manager-এর browser window আসবে (Module 06)।

---

## 7.3 প্রতিদিনের push

```bash
# যথারীতি edit, add, commit…
git add .
git commit -m "Describe change"
git push
```

### Remote সম্পর্কে `git status` যা বলে

```
Your branch is ahead of 'origin/main' by 2 commits.     ← আপনার push করার মতো commit আছে
Your branch is behind 'origin/main' by 3 commits.       ← অন্যরা push করেছে; আপনার pull করা উচিত
Your branch and 'origin/main' have diverged…            ← দুটোই; pull (rebase) করে তারপর push
Your branch is up to date with 'origin/main'.           ← সব sync করা
```

⚠️ `status` শুধু জানে শেষবার **fetch** করার সময় remote কেমন ছিল। টাটকা তথ্যের জন্য আগে `git fetch` চালান।

---

## 7.4 পরিস্থিতি ২: একটি বিদ্যমান repo clone করা

```bash
git clone https://github.com/<owner>/<repo>.git
git clone git@github.com:<owner>/<repo>.git              # SSH দিয়ে
git clone https://github.com/<owner>/<repo>.git my-folder   # নিজের দেওয়া folder নামে
gh repo clone <owner>/<repo>                               # GitHub CLI দিয়ে
```

Clone করলে পাবেন:

- প্রতিটি file, প্রতিটি commit, প্রতিটি branch-এর history
- আগে থেকেই configure করা `origin` নামের একটি remote
- Local `main` আগে থেকেই `origin/main` track করছে

### বড় repo-র জন্য clone option (DevOps কৌশল)

```bash
git clone --depth 1 <url>                 # shallow: শুধু সর্বশেষ commit (দ্রুত CI build)
git clone --branch v2.0 <url>             # একটি নির্দিষ্ট branch বা tag
git clone --filter=blob:none <url>        # partial clone: file content শুধু দরকার হলে download
git clone --recurse-submodules <url>      # submodule-ও clone (Module 13)
```

---

## 7.5 অন্যদের পরিবর্তন আনা: fetch vs pull

| Command | কী করে | নিরাপদ? |
|---|---|---|
| `git fetch` | Remote থেকে নতুন commit `origin/main` ইত্যাদিতে download করে। **আপনার file বদলায় না।** | ✅ সবসময় নিরাপদ |
| `git pull` | `fetch` **এবং** আপনার current branch-এ integrate (merge বা rebase) | আপনার branch বদলায় |

```bash
git fetch                      # remote সম্পর্কে আপনার জ্ঞান update করে
git log --oneline main..origin/main   # remote-এ নতুন কী আছে যা আমার নেই
git diff main origin/main      # আসল পরিবর্তনগুলো দেখুন
git pull                       # সেগুলো নিয়ে আসুন
```

### Pull করার সময় merge vs rebase

ধরুন শেষ pull-এর পর আপনি ও আপনার সহকর্মী দুজনেই commit করেছেন:

```
          C ── D        (your local main)
         /
A ── B ──
         \
          E ── F        (origin/main, your teammate's work)
```

**Merge সহ `git pull`** (`pull.rebase false`) একটি বাড়তি "merge commit" M তৈরি করে:

```
A ── B ── C ── D ── M
      \            /
       E ──── F ──
```

**`git pull --rebase`** (`pull.rebase true`, Module 03-এ সুপারিশকৃত) আপনার commit গুলো উপরে আবার বসিয়ে দেয়, history একটি সরলরেখা থাকে:

```
A ── B ── E ── F ── C' ── D'
```

```bash
git pull --rebase        # একবারের জন্য
git config --global pull.rebase true   # সবসময় (সম্ভবত Module 03-এ করেছেন)
```

Pull-এ conflict হলে [Module 08](08-branching-and-merging.md)-এর অংশ 8.5 দেখুন।

---

## 7.6 Push rejected? (beginner-দের ১ নম্বর error)

```
! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'github.com:user/repo.git'
hint: Updates were rejected because the remote contains work that you do not have locally.
```

মানে: কেউ (হয়তো আপনিই, অন্য কম্পিউটার বা GitHub website থেকে) এমন commit push করেছে যা আপনার কাছে নেই। Git সেগুলো ফেলে দিতে অস্বীকার করছে।

**সমাধান:**

```bash
git pull --rebase
git push
```

⚠️ Shared branch-এ এটি **কখনো `git push --force` দিয়ে "ঠিক" করবেন না**: এটি GitHub থেকে অন্যদের commit মুছে দেয়। যদি সত্যিই **নিজের** branch overwrite করতে হয় (যেমন rebase করার পর), নিরাপদ বিকল্পটি ব্যবহার করুন:

```bash
git push --force-with-lease
```

এর মধ্যে অন্য কেউ push করে থাকলে এটি অস্বীকার করে।

### "refusing to merge unrelated histories"

এটি হয় যখন আপনি GitHub-এ একটি README তৈরি করেছেন **এবং** আলাদা একটি local repo-ও আছে। একবার ঠিক করুন:

```bash
git pull --no-rebase origin main --allow-unrelated-histories
# conflict থাকলে সমাধান করুন, commit করুন, তারপর
git push -u origin main
```

---

## 7.7 Remote পরিচালনা

```bash
git remote -v                                   # URL সহ remote-এর তালিকা
git remote add upstream https://github.com/original/repo.git   # আরেকটি remote যোগ
git remote rename origin github                 # নাম বদল
git remote set-url origin <new-url>             # URL বদল (যেমন repo-র নাম বদলেছে, HTTPS→SSH)
git remote remove upstream                      # remove (alias: rm)
git remote show origin                          # বিস্তারিত তথ্য: branch, tracking
git remote prune origin                         # remote-এ delete হওয়া branch-এর local ref মুছে দেয়
```

### একসাথে দুই জায়গায় push (যেমন GitHub + GitLab backup)

```bash
git remote set-url --add --push origin https://github.com/user/repo.git
git remote set-url --add --push origin https://gitlab.com/user/repo.git
git push      # এখন দুটোতেই যায়
```

---

## 7.8 Remote branch ও tracking

```bash
git branch -r          # remote-tracking branch (origin/main, origin/dev…)
git branch -a          # local + remote
git branch -vv         # প্রতিটি local branch কোন remote branch track করে, এবং ahead/behind সংখ্যা
git switch dev         # origin/dev থাকলে Git স্বয়ংক্রিয়ভাবে সেটি track করা local dev তৈরি করে
git push -u origin feature-x       # একটি নতুন local branch publish করা
git push origin --delete feature-x # GitHub-এ একটি branch delete করা
```

---

## 7.9 প্রতিদিনের team loop

```bash
git switch main
git pull                      # 1. সর্বশেষ code থেকে শুরু করুন
git switch -c fix-typo        # 2. একটি branch তৈরি করুন (Module 08)
# …edit…
git add .
git commit -m "Fix typo in installation guide"   # 3. commit
git push -u origin fix-typo   # 4. branch push করুন
# 5. GitHub-এ একটি Pull Request খুলুন (Module 09)
```

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] GitHub-এ একটি repo তৈরি করে (web ও `gh`) একটি বিদ্যমান local repo push করতে
- [ ] HTTPS ও SSH দিয়ে একটি repo clone করতে
- [ ] `fetch` ও `pull`-এর পার্থক্য এবং merge vs rebase pull ব্যাখ্যা করতে
- [ ] একটি rejected push নিরাপদে ঠিক করতে
- [ ] Remote যোগ, নাম বদল, পরিবর্তন ও remove করতে

## 🧪 Practice

1. আপনার `git-practice` repo একটি নতুন private GitHub repo-তে push করুন।
2. GitHub-এর website-এ `README.md` edit করে সেখানেই commit করুন। Local-এ `git fetch`, `git status`, তারপর `git pull` চালান।
3. একটি local commit **এবং** আরেকটি web edit করে `git push` চেষ্টা করুন (এটি reject হবে)। `git pull --rebase` দিয়ে ঠিক করে push করুন।
4. আপনার repo একটি দ্বিতীয় folder-এ clone করুন (`git clone <url> practice-copy`)। একটিতে commit করে push করুন, অন্যটিতে pull করুন।
5. আপনার remote HTTPS থেকে SSH-এ (বা উল্টো) বদলে আবার push করুন।

---

[⬅ পূর্ববর্তী: GitHub Account ও Authentication](06-github-account-and-authentication.md) | [Course home](README.md) | [পরবর্তী: Branching ও Merging ➡](08-branching-and-merging.md)
