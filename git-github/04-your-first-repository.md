# Module 04: আপনার প্রথম Repository (প্রতিদিনের Git Loop)

[⬅ পূর্ববর্তী: প্রথমবারের Configuration](03-first-time-configuration.md) | [Course home](README.md) | [পরবর্তী: .gitignore ➡](05-gitignore.md)

**Level:** Beginner · **সময়:** ১–১.৫ ঘণ্টা · **Hands-on:** হ্যাঁ (অনেক)

---

## 4.1 এই module-এ যা করবেন

আপনি একটি repository তৈরি করবেন, file যোগ করবেন, commit করবেন, history দেখবেন এবং পার্থক্য দেখবেন। এই loop (**edit → status → add → commit**) হলো Git-এ আপনার সারা জীবনের কাজের ৮০%।

---

## 4.2 একটি repository তৈরি: `git init`

```bash
mkdir git-practice        # Module 02-এ তৈরি করে থাকলে এটি বাদ দিন
cd git-practice
git init
```

Output: `Initialized empty Git repository in .../git-practice/.git/`

কী ঘটল? Git ভেতরে একটি লুকানো folder `.git` তৈরি করেছে। **ওই folder-টিই হলো repository**: সব history, branch ও setting সেখানে থাকে।

```bash
ls -la        # Linux/macOS/Git Bash: .git দেখতে পাবেন
dir -Force    # PowerShell
```

⚠️ `.git`-এর ভেতরের file কখনো হাতে edit বা delete করবেন না। `.git` delete করলে সব history মুছে যায় (আপনার বর্তমান file থাকে, কিন্তু Git সব ভুলে যায়)।

---

## 4.3 Git-কে জিজ্ঞেস করুন কী হচ্ছে: `git status`

```bash
git status
```

```
On branch main
No commits yet
nothing to commit (create/copy files and use "git add" to track)
```

💡 **বারবার `git status` চালান।** প্রতিটি command-এর আগে ও পরে। এটি আপনাকে ঠিক বলে দেয় আপনি কোথায় আছেন এবং প্রায়ই পরের command-ও সুপারিশ করে।

---

## 4.4 একটি file তৈরি করে track করা

```bash
echo "# My Practice Project" > README.md
echo "Hello Git" > hello.txt
git status
```

```
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md
        hello.txt
```

**Untracked** = Git file-টি দেখছে কিন্তু এখনো নজরে রাখছে না।

### File stage করা: `git add`

```bash
git add README.md          # একটি file stage করুন
git status
```

README.md এখন **"Changes to be committed"**-এর অধীনে (staged, বাক্সে)। hello.txt এখনো untracked।

Stage করার উপায়:

| Command | যা stage করে |
|---|---|
| `git add file.txt` | একটি file |
| `git add file1 file2` | কয়েকটি file |
| `git add folder/` | একটি folder-এর সবকিছু |
| `git add .` | বর্তমান folder ও তার নিচের সবকিছু (নতুন, পরিবর্তিত ও delete হওয়া) |
| `git add -A` | পুরো repo-র সবকিছু |
| `git add *.txt` | বর্তমান folder-এর সব .txt file |
| `git add -p` | Interactive ভাবে file-এর **অংশ** বাছাই (pro কৌশল, 4.9 দেখুন) |

```bash
git add .
git status
```

দুটো file-ই staged।

### পরিবর্তন না হারিয়ে unstage (বাক্স থেকে বের) করা

```bash
git restore --staged hello.txt     # আধুনিক উপায়
# পুরনো সমতুল্য: git reset HEAD hello.txt
```

`git add hello.txt` দিয়ে আবার stage করুন।

---

## 4.5 একটি snapshot save করা: `git commit`

```bash
git commit -m "Add README and hello file"
```

```
[main (root-commit) 3f2a1b7] Add README and hello file
 2 files changed, 2 insertions(+)
```

- `-m` দিয়ে message একই লাইনে দেওয়া হয়। `-m` ছাড়া Git একটি লম্বা message-এর জন্য আপনার editor খোলে।
- `3f2a1b7` হলো আপনার commit-এর ছোট hash (ID)।

### ভালো commit message লেখা

একটি commit message হলো ভবিষ্যতের আপনার এবং আপনার সহকর্মীদের জন্য একটি note।

```
Short summary in imperative mood, max ~50 chars

Optional body after a blank line. Explain WHAT changed and WHY,
not how (the code shows how). Wrap at about 72 characters.
```

অর্থাৎ: প্রথম লাইনে আদেশসূচক ভঙ্গিতে (~৫০ অক্ষরের মধ্যে) সারাংশ। তারপর একটি ফাঁকা লাইন, তারপর ঐচ্ছিক বিস্তারিত: **কী** বদলেছে আর **কেন**, কীভাবে নয় (কীভাবে তা code-ই দেখায়)।

💡 Commit message সাধারণত ইংরেজিতে লেখা হয়, কারণ team, tool ও open-source project-এ এটিই প্রচলিত।

| ❌ খারাপ | ✅ ভালো |
|---|---|
| `fixed stuff` | `Fix crash when username is empty` |
| `update` | `Update nginx timeout to 60s for slow uploads` |
| `asdf` | `Add backup script for PostgreSQL` |

মোটা দাগের নিয়ম: সারাংশটি যেন এই বাক্য সম্পূর্ণ করে **"If applied, this commit will… ___"** (প্রয়োগ করলে এই commit… ___ করবে)।

### Shortcut: track করা file stage ও commit একসাথে

```bash
git commit -am "Update hello text"
```

`-a` সব **পরিবর্তিত, track করা** file স্বয়ংক্রিয়ভাবে stage করে। ⚠️ এটি একদম নতুন (untracked) file **অন্তর্ভুক্ত করে না**।

---

## 4.6 History দেখা: `git log`

আগে আরও কয়েকটি commit করুন:

```bash
echo "Second line" >> hello.txt
git add hello.txt
git commit -m "Add second line to hello"

echo "Some notes" > notes.txt
git add notes.txt
git commit -m "Add notes file"
```

এখন ঘুরে দেখুন:

```bash
git log                       # পূর্ণ বিবরণ (বের হতে q চাপুন)
git log --oneline             # প্রতি commit-এ এক লাইন
git log --oneline --graph --all --decorate   # visual graph (বা আপনার "git lg" alias)
git log -3                    # শেষ ৩টি commit
git log --stat                # প্রতিটি commit-এ কোন file বদলেছে
git log -p hello.txt          # একটি file-এর সময়ের সাথে সব পরিবর্তন
git log --author="Your Name"  # একজনের commit
git log --since="2 weeks ago" # সাম্প্রতিক commit
git log --grep="README"       # যে commit-এর message-এ README আছে
```

### একটি commit বিস্তারিত দেখা

```bash
git show              # সর্বশেষ commit
git show 3f2a1b7      # নির্দিষ্ট commit (নিজের hash ব্যবহার করুন)
git show HEAD~1       # সর্বশেষের আগের commit (HEAD~2 = দুটি আগে, ইত্যাদি)
```

### প্রতিটি লাইন কে লিখেছে? `git blame`

```bash
git blame hello.txt
```

প্রতিটি লাইনের commit, author ও তারিখ দেখায়। "এই লাইনটা এখানে কেন?" প্রশ্নের জন্য দারুণ (নাম যাই হোক, এটি কাউকে দোষ দেওয়ার জন্য নয়)।

---

## 4.7 কী বদলেছে দেখা: `git diff`

একটি file edit করুন কিন্তু stage করবেন না:

```bash
echo "Third line" >> hello.txt
```

| Command | তুলনা করে |
|---|---|
| `git diff` | working directory vs staging area (**unstaged** পরিবর্তন) |
| `git diff --staged` | staging area vs শেষ commit (**যা commit হবে**) |
| `git diff HEAD` | working directory vs শেষ commit (সবকিছু) |
| `git diff abc123 def456` | দুটি commit |
| `git diff main feature` | দুটি branch |
| `git diff --stat` | শুধু file ও লাইন সংখ্যার সারাংশ |

Diff output পড়া:

```diff
--- a/hello.txt
+++ b/hello.txt
@@ -1,2 +1,3 @@
 Hello Git
 Second line
+Third line
```

`+` চিহ্নের লাইন যোগ হয়েছে, `-` চিহ্নের লাইন মুছে গেছে, চিহ্ন ছাড়া = অপরিবর্তিত context।

---

## 4.8 অনাকাঙ্ক্ষিত পরিবর্তন বাতিল করা

```bash
git restore hello.txt       # hello.txt-এর unstaged edit বাতিল (শেষ staged/committed version-এ ফেরা)
git restore .               # সব unstaged edit বাতিল
```

⚠️ **এটি undo করা যায় না।** যে uncommitted পরিবর্তন বাতিল করবেন তা চিরতরে চলে যাবে। নিশ্চিত না হলে এর বদলে `git stash` ব্যবহার করুন (Module 10)।

---

## 4.9 Rename, delete ও আংশিক staging

```bash
git mv notes.txt docs.txt      # rename (Git এটিকে rename হিসেবে রেকর্ড করে)
git rm docs.txt                # file delete করে deletion stage করে
git rm --cached secret.txt     # tracking বন্ধ করে কিন্তু file disk-এ রাখে (.gitignore-এর সাথে কাজে লাগে)
git commit -m "Rename and remove notes"
```

**আংশিক staging** দিয়ে একটি file-এর শুধু কিছু লাইন commit করা যায়:

```bash
git add -p hello.txt
```

Git প্রতিটি "hunk" (পরিবর্তনের খণ্ড) দেখিয়ে জিজ্ঞেস করে `Stage this hunk [y,n,q,a,d,s,e,?]?`। টাইপ করুন `y` (হ্যাঁ), `n` (না), `s` (ছোট টুকরোয় ভাগ), `q` (বের হওয়া)। Professional-রা এভাবেই পরিষ্কার, নির্দিষ্ট commit তৈরি করেন।

---

## 4.10 প্রতিদিনের loop (মুখস্থ করুন)

```
┌───────────────────────────────────────────────────┐
│ 1. File edit করুন                                │
│ 2. git status          ← কী বদলেছে?               │
│ 3. git diff            ← পরিবর্তনগুলো দেখুন        │
│ 4. git add <files>     ← কী save করবেন বাছুন       │
│ 5. git diff --staged   ← আবার যাচাই করুন          │
│ 6. git commit -m "..." ← snapshot save করুন       │
│ 7. (পরে) git push      ← share করুন (Module 07)   │
└───────────────────────────────────────────────────┘
```

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] `git init` দিয়ে যেকোনো folder-কে repository বানাতে
- [ ] Untracked, modified, staged ও committed অবস্থা ব্যাখ্যা করতে
- [ ] File stage ও unstage করতে, file-এর অংশও
- [ ] একটি ভালো message সহ commit করতে
- [ ] `log`, `show` ও `blame` দিয়ে history দেখতে
- [ ] `diff` ও `diff --staged` দিয়ে version তুলনা করতে
- [ ] অনাকাঙ্ক্ষিত পরিবর্তন বাতিল করতে

## 🧪 Practice

1. `git-practice`-এ ৩টি আইটেম দিয়ে `shopping.txt` তৈরি করুন। Commit করুন।
2. ২টি আইটেম যোগ করুন, ১টি মুছুন। `git diff` চালিয়ে পড়ুন। Commit করুন।
3. `shopping.txt` ও `hello.txt` দুটোই edit করুন, কিন্তু **শুধু** `shopping.txt` commit করুন।
4. একই file-এর দুটি পরিবর্তনের মধ্যে শুধু একটি commit করতে `git add -p` ব্যবহার করুন।
5. `git log --oneline --graph` ও `git blame shopping.txt` চালান।
6. একটি পরিবর্তন করে `git restore` দিয়ে সেটি বাতিল করুন।

---

[⬅ পূর্ববর্তী: প্রথমবারের Configuration](03-first-time-configuration.md) | [Course home](README.md) | [পরবর্তী: .gitignore ➡](05-gitignore.md)
