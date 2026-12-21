# Module 10: নিরাপদে Undo করা (আপনার Safety Net)

[⬅ পূর্ববর্তী: GitHub-এ একসাথে কাজ](09-collaborating-on-github.md) | [Course home](README.md) | [পরবর্তী: GitHub Desktop ও VS Code ➡](11-github-desktop-and-vscode.md)

**Level:** Intermediate · **সময়:** ১.৫ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 10.1 সুখবর

কোনো কিছু একবার **commit** হলে Git-এ তা হারানো খুবই কঠিন। এমনকি "delete করা" commit-ও সাধারণত কয়েক সপ্তাহ পর্যন্ত ফিরিয়ে আনা যায় (10.7-এ `reflog` দেখুন)। যা **হারাতে পারেন** তা হলো এমন কাজ যা **কখনো commit করা হয়নি**। তাই: **প্রায়ই commit করুন**।

## 10.2 সঠিক undo বেছে নিন: সিদ্ধান্তের table

| পরিস্থিতি | Command | History rewrite করে? |
|---|---|---|
| একটি file-এর edit বাতিল (stage করা নয়) | `git restore <file>` | — (⚠️ edit হারিয়ে যায়) |
| একটি file unstage (edit রেখে) | `git restore --staged <file>` | না |
| **শেষ** commit-এর message ঠিক করা বা ভুলে যাওয়া file যোগ | `git commit --amend` | হ্যাঁ (শেষ commit) |
| শেষ commit(গুলো) undo, পরিবর্তন **রেখে** | `git reset --soft HEAD~1` | হ্যাঁ |
| শেষ commit(গুলো) undo, পরিবর্তন **unstaged** রেখে | `git reset HEAD~1` (= `--mixed`) | হ্যাঁ |
| শেষ commit(গুলো) undo এবং পরিবর্তন **delete** | `git reset --hard HEAD~1` | হ্যাঁ (⚠️ ধ্বংসাত্মক) |
| **আগেই push/share করা** commit undo | `git revert <hash>` | **না** (একটি নতুন commit যোগ করে) |
| কাজ সাময়িকভাবে সরিয়ে রাখা | `git stash` | না |
| "হারানো" commit বা branch ফেরত পাওয়া | `git reflog` + `git reset`/`git branch` | — |
| একটি file পুরনো commit-এর অবস্থায় ফেরানো | `git restore --source <hash> <file>` | না |

**নিয়ম:** commit যদি **আগেই একটি shared branch-এ push হয়ে থাকে** → **`revert`** ব্যবহার করুন। যদি শুধু **local** হয় → `reset`/`amend` ঠিক আছে।

---

## 10.3 `git commit --amend`: শেষ commit ঠিক করা

```bash
# Message-এ typo
git commit --amend -m "Correct message"

# একটি file ভুলে গেছেন
git add forgotten.txt
git commit --amend --no-edit     # একই message রাখুন
```

⚠️ Amend একটি **নতুন** commit তৈরি করে (নতুন hash)। আগেই push করে থাকলে `git push --force-with-lease` লাগবে, যা নিজের feature branch-এ ঠিক আছে কিন্তু shared `main`-এ কখনো নয়।

---

## 10.4 `git reset`: branch pointer পিছনে সরানো

তিনটি commit কল্পনা করুন, HEAD আছে C-তে:

```
A ── B ── C   ◀ main ◀ HEAD
```

`git reset <mode> HEAD~1` `main`-কে B-তে ফিরিয়ে নেয়। **Mode** ঠিক করে C-এর পরিবর্তনের কী হবে:

| Mode | Commit history | Staging area | আপনার file | কখন ব্যবহার |
|---|---|---|---|---|
| `--soft` | B-তে ফেরে | C-এর পরিবর্তন **staged** | অপরিবর্তিত | "Commit-টি আবার করতে চাই (যেমন আরেকটির সাথে মেলাতে)" |
| `--mixed` (default) | B-তে ফেরে | খালি | C-এর পরিবর্তন **file-এ থেকে যায়** | "Uncommit করো, আমি আবার বেছে stage করব" |
| `--hard` | B-তে ফেরে | খালি | **C-এর পরিবর্তন delete** | "সব ফেলে দাও" ⚠️ |

```bash
git reset --soft HEAD~1      # শেষ commit uncommit, staged রাখুন
git reset HEAD~3             # শেষ ৩টি commit uncommit, পরিবর্তন file-এ রাখুন
git reset --hard HEAD~1      # শেষ commit ও তার পরিবর্তন ধ্বংস
git reset --hard origin/main # আমার branch হুবহু GitHub-এর মতো করো (local commit ও edit বাতিল)
```

`HEAD~1` = HEAD-এর এক commit আগে; `HEAD~3` = তিনটি আগে। Hash-ও ব্যবহার করতে পারেন: `git reset --soft a1b2c3d`।

---

## 10.5 `git revert`: push করা commit নিরাপদে undo করা

`revert` একটি **নতুন** commit তৈরি করে যা পুরনো একটির ঠিক উল্টো কাজ করে। History অক্ষত থাকে, তাই shared branch-এ নিরাপদ।

```bash
git log --oneline
# 9f8e7d6 Add broken feature   ← এটি undo করতে চাই
# 1a2b3c4 Fix footer

git revert 9f8e7d6           # "Revert 'Add broken feature'" সহ editor খোলে; save করুন
git push
```

```bash
git revert --no-edit HEAD          # সর্বশেষ commit revert, default message
git revert HEAD~3..HEAD            # শেষ ৩টি commit revert (প্রতিটির জন্য একটি revert commit)
git revert -m 1 <merge-hash>       # একটি merge commit revert (parent 1 = main রাখুন)
```

💡 GitHub-এ প্রতিটি merge হওয়া PR-এ একটি **Revert** button আছে যা আপনার হয়ে একটি revert PR তৈরি করে। একটি খারাপ deployment দ্রুত rollback করতে দারুণ।

---

## 10.6 `git stash`: কাজ সরিয়ে রাখা

আপনি কোনো কাজের মাঝপথে, আর একটি জরুরি fix-এর জন্য branch বদলাতে হবে:

```bash
git stash                          # uncommitted পরিবর্তন save করে working directory পরিষ্কার করে
git stash push -m "half-done login form"   # বর্ণনা সহ
git stash -u                       # untracked (নতুন) file-ও অন্তর্ভুক্ত

git switch hotfix
# ...fix, commit, push...
git switch feature/login

git stash list                     # stash@{0}: On feature/login: half-done login form
git stash pop                      # সর্বশেষ stash আবার apply করে তালিকা থেকে মুছে দেয়
git stash apply stash@{1}          # নির্দিষ্ট একটি আবার apply কিন্তু তালিকায় রাখে
git stash show -p stash@{0}        # এর ভেতরে কী আছে দেখুন
git stash drop stash@{0}           # একটি মুছুন
git stash clear                    # সব মুছুন ⚠️
git stash branch new-branch        # একটি stash থেকে branch তৈরি (pop-এ conflict হলে)
```

---

## 10.7 `git reflog`: টাইম মেশিন

Git HEAD-এর **প্রতিটি** নড়াচড়া (commit, reset, checkout, rebase) **reflog**-এ রেকর্ড করে, default-এ প্রায় ৯০ দিন রাখে।

**পরিস্থিতি:** আপনি `git reset --hard HEAD~2` চালিয়েছেন এবং বুঝলেন ওই commit গুলো দরকার ছিল।

```bash
git reflog
```

```
3c4d5e6 HEAD@{0}: reset: moving to HEAD~2
9f8e7d6 HEAD@{1}: commit: Add payment form     ← যেটা চাই
7a6b5c4 HEAD@{2}: commit: Add cart page
3c4d5e6 HEAD@{3}: commit: Add product list
```

```bash
git reset --hard 9f8e7d6          # branch-কে আগের জায়গায় ফেরত দিন
# অথবা, আরও সতর্কভাবে, একটি rescue branch তৈরি করুন:
git branch rescue 9f8e7d6
```

**Delete করা branch ফেরত আনা:**

```bash
git branch -D feature-x           # ওহো
git reflog | grep feature-x       # এর শেষ commit খুঁজুন (Windows: findstr)
git branch feature-x <hash>       # ফিরে এসেছে
```

⚠️ Reflog **শুধু local**। এটি GitHub-এ বা নতুন clone-এ থাকে না।

---

## 10.8 অতীত থেকে file ফেরানো

```bash
git restore --source HEAD~5 config.yaml      # ৫ commit আগে config.yaml যেমন ছিল
git restore --source a1b2c3d -- src/          # একটি নির্দিষ্ট commit থেকে পুরো একটি folder
git show a1b2c3d:config.yaml                 # কিছু না বদলে শুধু পুরনো version দেখান
```

### কিছু না বদলে একটি পুরনো commit দেখা (detached HEAD)

```bash
git switch --detach a1b2c3d      # (পুরনো ধাঁচে: git checkout a1b2c3d)
# ঘুরে দেখুন, app চালান...
git switch main                   # ফিরে আসুন
```

"Detached HEAD" মানে শুধু আপনি কোনো branch-এ নেই। সেখানে commit করে রাখতে চাইলে: `git switch -c new-branch`।

---

## 10.9 "ওহো" মুহূর্ত অনুযায়ী undo cheat sheet

| ওহো | সমাধান |
|---|---|
| "একটি file edit করেছি, আসলটা ফেরত চাই" | `git restore file` |
| "ভুল file stage করেছি" | `git restore --staged file` |
| "শেষ commit message-এ typo" | `git commit --amend -m "..."` |
| "Branch-এর বদলে `main`-এ commit করে ফেলেছি" (push হয়নি) | `git branch feature` → `git reset --hard HEAD~1` → `git switch feature` |
| "একটি secret commit করে ফেলেছি" (push হয়নি) | সরিয়ে `git commit --amend` (বা `reset`), **তবুও secret rotate করুন** |
| "`main`-এ একটি খারাপ commit push করেছি" | `git revert <hash>` → push |
| "`reset --hard` চালিয়ে commit হারিয়েছি" | `git reflog` → `git reset --hard <hash>` |
| "Merge খারাপ হলো, conflict-এর মাঝখানে" | `git merge --abort` |
| "Rebase খারাপ হলো" | `git rebase --abort`, অথবা শেষ হওয়ার পর: `git reflog` → আগের অবস্থায় reset |
| "আমার local branch এলোমেলো, GitHub-এর version চাই" | `git fetch` → `git reset --hard origin/main` |

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] `restore`, `reset`, `revert` ও `amend`-এর মধ্যে বেছে নিতে
- [ ] `--soft`, `--mixed` ও `--hard` ব্যাখ্যা করতে
- [ ] `revert` দিয়ে একটি push করা commit নিরাপদে undo করতে
- [ ] কাজ বদলাতে `stash` ব্যবহার করতে
- [ ] `reflog` দিয়ে "হারানো" commit ও branch ফেরত আনতে

## 🧪 Practice

1. Message-এ typo সহ একটি commit করে `--amend` দিয়ে ঠিক করুন।
2. ৩টি commit করে `git reset --soft HEAD~3` চালিয়ে সেগুলো একটি হিসেবে আবার commit করুন।
3. একটি commit করে `git reset --hard HEAD~1` চালান, তারপর `reflog` দিয়ে ফেরত আনুন।
4. একটি commit push করে `git revert` দিয়ে undo করে আবার push করুন।
5. একটি file edit শুরু করে `git stash` করুন, branch বদলান, ফিরে এসে `git stash pop` করুন।
6. ভুল করে `main`-এ commit করে উপরের table ব্যবহার করে commit-টি একটি নতুন branch-এ সরান।

---

[⬅ পূর্ববর্তী: GitHub-এ একসাথে কাজ](09-collaborating-on-github.md) | [Course home](README.md) | [পরবর্তী: GitHub Desktop ও VS Code ➡](11-github-desktop-and-vscode.md)
