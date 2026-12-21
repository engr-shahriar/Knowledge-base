# Module 08: Branching ও Merging

[⬅ পূর্ববর্তী: Remote](07-remotes-push-pull-clone.md) | [Course home](README.md) | [পরবর্তী: GitHub-এ একসাথে কাজ ➡](09-collaborating-on-github.md)

**Level:** Intermediate · **সময়:** ১.৫ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 8.1 Branch আসলে কী?

একটি **branch** হলো কাজের একটি সমান্তরাল ধারা। উপমা: আপনি একটি বই লিখছেন (`main`)। ভালো copy-টা নষ্ট না করে একটি ভিন্ন সমাপ্তি চেষ্টা করতে চান। আপনি পাণ্ডুলিপির photocopy করেন (branch তৈরি), copy-তে পরীক্ষা করেন, আর পছন্দ হলে নতুন সমাপ্তিটি মূলটিতে merge করেন।

প্রযুক্তিগতভাবে, একটি branch হলো একটি commit-এর দিকে একটি **pointer** মাত্র। তাই বিশাল repo-তেও branch তৈরি তাৎক্ষণিক।

```
A ── B ── C          ◀ main
           \
            D ── E   ◀ feature   ◀ HEAD (you are here)
```

**Team-এ কাজের সোনালি নিয়ম:** `main` সবসময় কাজ করা অবস্থায় থাকবে। প্রতিটি নতুন feature, fix বা পরীক্ষা নিজস্ব branch-এ হবে।

---

## 8.2 Branch command

```bash
git branch                     # local branch-এর তালিকা (* = current)
git branch -a                  # remote branch-ও
git branch feature-login       # তৈরি করে (কিন্তু যেখানে আছেন সেখানেই থাকেন)
git switch feature-login       # সেখানে যান
git switch -c feature-login    # তৈরি করে সেখানে যান (সবচেয়ে প্রচলিত)
git switch -                   # আগের branch-এ ফিরে যান
git switch -c hotfix abc1234   # একটি নির্দিষ্ট commit থেকে branch তৈরি

git branch -m old-name new-name    # একটি branch-এর নাম বদল
git branch -m new-name             # current branch-এর নাম বদল

git branch -d feature-login    # delete (শুধু merge হয়ে থাকলে; নিরাপদ)
git branch -D feature-login    # জোর করে delete (merge না হলেও; সাবধান!)
git branch --merged            # current-এ আগেই merge হওয়া branch (delete করা নিরাপদ)
git branch --no-merged         # যে branch-এ merge না হওয়া কাজ আছে
```

💡 **`switch` vs `checkout`:** পুরনো tutorial-এ `git checkout <branch>` ও `git checkout -b <branch>` ব্যবহার হয়। এগুলো এখনো কাজ করে। `checkout`-এর দুটি বিভ্রান্তিকর কাজ আলাদা করতে ২০১৯ সালে `git switch` (branch-এর জন্য) ও `git restore` (file-এর জন্য) যোগ করা হয়। নতুনগুলোই ব্যবহার করুন।

### Branch নামকরণের নিয়ম

ছোট হাতের অক্ষর, hyphen এবং একটি type prefix ব্যবহার করুন:

```
feature/user-login
fix/null-pointer-on-checkout
hotfix/prod-db-timeout
chore/update-dependencies
docs/install-guide
release/2.4.0
```

অনেক team একটি ticket number যোগ করে: `feature/JIRA-142-user-login`।

### Branch বদলালে uncommitted পরিবর্তনের কী হয়?

Uncommitted পরিবর্তন সংঘর্ষ না হলে নতুন branch-এ **আপনার সাথেই যায়**। Overwrite হয়ে যাওয়ার সম্ভাবনা থাকলে Git অস্বীকার করে:

```
error: Your local changes to the following files would be overwritten by checkout
```

উপায়: সেগুলো commit করুন, অথবা stash করুন (`git stash`, [Module 10](10-undoing-changes.md)-এর অংশ 10.6 দেখুন)।

---

## 8.3 Merging

আপনি `feature-login`-এ কাজ শেষ করেছেন এবং এটি `main`-এ চান:

```bash
git switch main          # যে branch পরিবর্তন গ্রহণ করবে সেখানে যান
git pull                 # নিশ্চিত করুন এটি up to date
git merge feature-login  # feature-login-এর commit গুলো নিয়ে আসুন
git push
git branch -d feature-login   # গুছিয়ে রাখুন
```

### Fast-forward merge

Branch করার পর `main` না সরে থাকলে Git শুধু `main` pointer সামনে সরিয়ে দেয়। নতুন কোনো commit হয় না:

```
Before:  A ── B          ◀ main
              \
               C ── D    ◀ feature

After:   A ── B ── C ── D   ◀ main, feature
```

### Three-way merge (merge commit)

দুটো branch-এই নতুন commit থাকলে Git দুটি parent সহ একটি **merge commit** তৈরি করে:

```
Before:  A ── B ── E          ◀ main
              \
               C ── D         ◀ feature

After:   A ── B ── E ──── M   ◀ main
              \          /
               C ── D ──
```

### Merge option

```bash
git merge --no-ff feature   # সবসময় merge commit তৈরি (দৃশ্যমান "feature এখানে ছিল" bubble রাখে)
git merge --ff-only feature # শুধু fast-forward সম্ভব হলে merge, নইলে ব্যর্থ
git merge --squash feature  # feature-এর সব commit একটি staged পরিবর্তনে মেলায়; তারপর git commit
git merge --abort           # চলমান merge বাতিল (যেমন conflict যা এখন সামলাতে চান না)
```

---

## 8.4 Rebasing (merging-এর বিকল্প)

`rebase` আপনার branch সরিয়ে **সর্বশেষ** `main` থেকে শুরু করায়, আপনার commit গুলো উপরে আবার বসিয়ে:

```
Before:  A ── B ── E      ◀ main
              \
               C ── D     ◀ feature

git switch feature
git rebase main

After:   A ── B ── E          ◀ main
                    \
                     C' ── D' ◀ feature
```

এরপর `git switch main && git merge feature` হলো একটি পরিষ্কার fast-forward। History একটি সরলরেখা।

**Merge vs rebase: কোনটি?**

| | Merge | Rebase |
|---|---|---|
| History | সত্যিকারের রেকর্ড, merge bubble সহ | পরিষ্কার সরলরেখা |
| Commit rewrite করে? | না | হ্যাঁ (নতুন hash: C', D') |
| Shared branch-এ নিরাপদ? | ✅ হ্যাঁ | ⚠️ শুধু যে branch **আর কেউ** ব্যবহার করে না |

### ⚠️ Rebasing-এর সোনালি নিয়ম

> **অন্যরা যে branch-এ কাজ করছে, সেখানে push করা commit কখনো rebase করবেন না।**

Rebase নতুন commit তৈরি করে; যাদের কাছে পুরনোগুলো ছিল তাদের জন্য জট পাকবে। Pull request খোলার আগে **নিজের** feature branch rebase করা ঠিক আছে (তারপর `git push --force-with-lease` দিয়ে push করুন)।

---

## 8.5 Merge conflict: ভয় পাবেন না

একটি **conflict** হয় যখন দুটি branch একই file-এর **একই লাইন** ভিন্নভাবে বদলায়। কোনটি সঠিক Git অনুমান করতে পারে না, তাই আপনাকে জিজ্ঞেস করে।

### ইচ্ছা করে একটি তৈরি করুন (এটি করুন!)

```bash
cd git-practice
git switch main
echo "Colour: blue" > colour.txt
git add colour.txt && git commit -m "Add colour"

git switch -c red
echo "Colour: red" > colour.txt
git commit -am "Make it red"

git switch main
echo "Colour: green" > colour.txt
git commit -am "Make it green"

git merge red
```

```
Auto-merging colour.txt
CONFLICT (content): Merge conflict in colour.txt
Automatic merge failed; fix conflicts and then commit the result.
```

### Conflict পড়ুন

```bash
git status            # "both modified: colour.txt" দেখায়
cat colour.txt
```

```
<<<<<<< HEAD
Colour: green
=======
Colour: red
>>>>>>> red
```

- `<<<<<<< HEAD` ও `=======`-এর মাঝে: **আপনার current branch-এর** version (main)।
- `=======` ও `>>>>>>> red`-এর মাঝে: **আগত** branch-এর version।

### সমাধান করুন

1. File-টি একটি editor-এ খুলুন। চূড়ান্ত content ঠিক করুন: একটি রাখুন, অন্যটি রাখুন, বা দুটো মেলান। **তিনটি marker লাইন মুছে দিন।**

   ```
   Colour: green and red
   ```

2. সমাধান হয়েছে চিহ্নিত করে শেষ করুন:

   ```bash
   git add colour.txt
   git commit            # Git একটি merge message আগে থেকে লিখে দেয়; save করে বন্ধ করুন
   ```

### Shortcut

```bash
git checkout --ours colour.txt     # এই file-এর জন্য আমার (current branch) version নিন
git checkout --theirs colour.txt   # আগত version নিন
git merge --abort                  # হাল ছেড়ে merge-এর আগের অবস্থায় ফিরুন
git mergetool                      # একটি visual merge tool খুলুন
```

⚠️ **Rebase**-এর সময় "ours" ও "theirs" উল্টে যায় (ours = যে branch-এর উপর rebase করছেন)। Rebase conflict-এর সময়: file ঠিক করুন, `git add`, তারপর `git rebase --continue` (বা `git rebase --abort`)।

💡 **VS Code** conflict দেখায় click করার মতো button সহ: *Accept Current Change*, *Accept Incoming Change*, *Accept Both Changes*, আর একটি 3-way merge editor। এতে conflict অনেক কম ভীতিকর লাগে (Module 11)।

### Conflict এড়ানো

- প্রায়ই (প্রতিদিন) `main` থেকে pull/rebase করুন যাতে আপনার branch কখনো বেশি দূরে না সরে।
- Branch স্বল্পস্থায়ী রাখুন (সপ্তাহ নয়, কয়েক দিন)।
- ছোট, নির্দিষ্ট commit ও PR করুন।
- Code formatting tool নিয়ে একমত হোন যাতে whitespace পরিবর্তনে conflict না হয়।

---

## 8.6 Branch চোখে দেখা

```bash
git log --oneline --graph --all --decorate
```

```
*   8c1f2e3 (HEAD -> main) Merge branch 'red'
|\
| * 4b7a9d1 (red) Make it red
* | 2e6c5f0 Make it green
|/
* 1a3b5c7 Add colour
```

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] Branch তৈরি, বদল, নাম পরিবর্তন ও delete করতে
- [ ] একটি branch merge করতে (fast-forward ও three-way)
- [ ] একটি feature branch main-এর উপর rebase করে সোনালি নিয়মটি ব্যাখ্যা করতে
- [ ] একটি merge conflict তৈরি, পড়া ও সমাধান করতে
- [ ] ভুল হয়ে যাওয়া merge বা rebase বাতিল করতে

## 🧪 Practice

1. উপরের colour conflict অনুশীলনটি করুন।
2. `feature/about-page` তৈরি করে ৩টি commit করুন, `--no-ff` দিয়ে main-এ merge করুন। Graph দেখুন।
3. `feature/contact` তৈরি করে ২টি commit করুন। এর মধ্যে main-এ একটি commit যোগ করুন। `feature/contact`-কে main-এর উপর rebase করে fast-forward merge করুন।
4. ৩টি commit থাকা একটি branch-এ `git merge --squash` চেষ্টা করে দেখুন সেটি একটি commit হয়ে যায়।
5. `git branch -d` দিয়ে merge হওয়া সব branch delete করুন।

---

[⬅ পূর্ববর্তী: Remote](07-remotes-push-pull-clone.md) | [Course home](README.md) | [পরবর্তী: GitHub-এ একসাথে কাজ ➡](09-collaborating-on-github.md)
