# Module 05: .gitignore দিয়ে File Ignore করা

[⬅ পূর্ববর্তী: আপনার প্রথম Repository](04-your-first-repository.md) | [Course home](README.md) | [পরবর্তী: GitHub Account ও Authentication ➡](06-github-account-and-authentication.md)

**Level:** Beginner · **সময়:** ৪৫ মিনিট · **Hands-on:** হ্যাঁ

---

## 5.1 File ignore করতে হয় কেন?

কিছু file **কখনোই** Git-এ যাওয়া উচিত নয়:

| ধরন | উদাহরণ | কেন নয় |
|---|---|---|
| **Secret** | `.env`, `*.pem`, `id_rsa`, `credentials.json` | Repo দেখতে পাওয়া যে কেউ আপনার password ও key পেয়ে যাবে |
| **Dependency** | `node_modules/`, `venv/`, `vendor/` | বিশাল, এবং একটি command দিয়েই আবার download করা যায় |
| **Build output** | `dist/`, `build/`, `target/`, `*.class`, `*.exe` | Source থেকে তৈরি হয়; প্রতিটি build-এ বদলায় |
| **Log ও temp file** | `*.log`, `*.tmp`, `*.swp` | অপ্রয়োজনীয় আবর্জনা |
| **OS-এর আবর্জনা** | `.DS_Store` (macOS), `Thumbs.db`, `desktop.ini` (Windows) | আপনার project-এর সাথে সম্পর্কহীন |
| **Editor setting** | `.idea/`, `*.code-workspace` | ব্যক্তিগত পছন্দ |
| **বড় binary** | `*.iso`, `*.zip`, video, dataset | Repo-কে চিরকালের জন্য ভারী করে (Git LFS ব্যবহার করুন, Module 13) |

আপনার repo-তে **`.gitignore`** নামের একটি file Git-কে বলে: "এই file গুলো যেন নেই এমন ভান করো"।

---

## 5.2 আপনার প্রথম .gitignore তৈরি

আপনার practice repo-তে:

```bash
cd git-practice
echo "SECRET=12345" > .env
echo "log line" > app.log
mkdir -p node_modules && echo "x" > node_modules/lib.js
git status
```

Git তিনটিকেই untracked দেখায়। এবার `.gitignore` তৈরি করুন:

```bash
# Linux/macOS/Git Bash
cat > .gitignore << 'EOF'
# Secrets
.env

# Logs
*.log

# Dependencies
node_modules/
EOF
```

Git Bash ছাড়া Windows-এ, file-টি Notepad বা VS Code-এ তৈরি করুন। ⚠️ Notepad এটিকে `.gitignore.txt` নামে save করতে পারে; Save dialog-এ type হিসেবে **"All files"** বেছে নিন।

```bash
git status
```

এখন শুধু `.gitignore` নিজেই দেখা যাচ্ছে। এটি commit করুন (হ্যাঁ, `.gitignore` নিজেই commit করা **উচিত**, যাতে পুরো team এটি share করে):

```bash
git add .gitignore
git commit -m "Add .gitignore"
```

---

## 5.3 Pattern-এর নিয়ম (সম্পূর্ণ গাইড)

| Pattern | যা match করে | Match-এর উদাহরণ |
|---|---|---|
| `secret.txt` | ওই নামের একটি file বা folder, **যেকোনো জায়গায়** | `secret.txt`, `config/secret.txt` |
| `/secret.txt` | শুধু repo-র **root**-এ (শুরুতে `/`) | `secret.txt` কিন্তু `config/secret.txt` **নয়** |
| `logs/` | যেকোনো জায়গার `logs` নামের **folder** (শেষে `/`) ও তার ভেতরের সবকিছু | `logs/a.log`, `src/logs/b.log` |
| `*.log` | `.log` দিয়ে শেষ হওয়া যেকোনো file | `app.log`, `x/y/debug.log` |
| `debug?.log` | `?` = ঠিক একটি অক্ষর | `debug1.log`, `debugA.log` |
| `*.[oa]` | `[ ]` = এর মধ্যে যেকোনো একটি অক্ষর | `main.o`, `lib.a` |
| `build/**/*.js` | `**` = যেকোনো সংখ্যক folder | `build/a.js`, `build/x/y/z.js` |
| `**/temp` | যেকোনো folder-এ `temp` | `temp`, `a/b/temp` |
| `!important.log` | `!` = **ব্যতিক্রম**, এটিকে ignore করো না | `*.log` ignore হলেও `important.log` রাখে |
| `# comment` | `#` দিয়ে শুরু লাইন হলো comment | |
| `\#file` | শুরুর `#` বা `!`-কে `\` দিয়ে escape করুন | আক্ষরিকভাবে `#file` নামের একটি file |

### ব্যতিক্রমের ফাঁদ

```gitignore
# ❌ কাজ করে না: ignore করা FOLDER-এর ভেতরের file আবার যোগ করা যায় না
logs/
!logs/keep.log

# ✅ কাজ করে: folder-এর CONTENTS ignore করুন, তারপর ব্যতিক্রম দিন
logs/*
!logs/keep.log
```

### একটি খালি folder রাখা

Git খালি folder track করে না। প্রচলিত নিয়ম হলো ভেতরে একটি placeholder file রাখা:

```gitignore
uploads/*
!uploads/.gitkeep
```

তারপর `touch uploads/.gitkeep` চালিয়ে commit করুন।

---

## 5.4 তৈরি template (শূন্য থেকে লিখবেন না)

- GitHub-এর official সংগ্রহ: **https://github.com/github/gitignore** (Python, Node, Java, Go, Terraform, Unity, VisualStudio, …)
- GitHub-এ repo তৈরির সময় **"Add .gitignore"** dropdown এই template গুলোই ব্যবহার করে।
- **https://www.toptal.com/developers/gitignore** কয়েকটি একসাথে মেলায়, যেমন `windows,linux,macos,python,vscode`।

### উদাহরণ: একটি DevOps / infrastructure repo-র জন্য ভালো শুরুর .gitignore

```gitignore
# ---- Secrets (never commit) ----
.env
.env.*
!.env.example
*.pem
*.key
*.pfx
id_rsa*
*.kubeconfig
secrets.yaml

# ---- Terraform ----
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
!example.tfvars
crash.log
# NOTE: do NOT ignore .terraform.lock.hcl; HashiCorp recommends committing it
# NOTE: .gitignore has no inline comments; a "#" must start the line

# ---- Python ----
__pycache__/
*.py[cod]
.venv/
venv/

# ---- Node ----
node_modules/
npm-debug.log*

# ---- Logs / temp ----
*.log
*.tmp
*.swp

# ---- OS ----
.DS_Store
Thumbs.db
desktop.ini

# ---- Editors ----
.idea/
.vscode/*
!.vscode/extensions.json
```

💡 লক্ষ্য করুন: `.gitignore`-এ একই লাইনে comment দেওয়া যায় না; `#` অবশ্যই লাইনের শুরুতে থাকতে হবে।

---

## 5.5 Global .gitignore (আপনার মেশিনের আবর্জনার জন্য)

OS ও editor-এর file (`.DS_Store`, `Thumbs.db`, `.idea/`) **আপনার** কম্পিউটারের ব্যাপার, project-এর নয়। প্রতিটি repo-তে যোগ না করে একবার global ভাবে set করুন:

```bash
# Linux / macOS / Git Bash
git config --global core.excludesFile ~/.gitignore_global
```

```powershell
# Windows PowerShell
git config --global core.excludesFile "$env:USERPROFILE\.gitignore_global"
```

তারপর ওই file-টি এমন content দিয়ে তৈরি করুন:

```gitignore
.DS_Store
Thumbs.db
desktop.ini
*.swp
.idea/
```

💡 `core.excludesFile` set না করলেও Git স্বয়ংক্রিয়ভাবে `~/.config/git/ignore` পড়ে (Linux/macOS)।

### শুধু local ignore (share হয় না, global-ও নয়)

`.git/info/exclude` ঠিক `.gitignore`-এর মতো কাজ করে কিন্তু কখনো commit হয় না। একটি নির্দিষ্ট repo-তে নিজের scratch file-এর জন্য এটি ব্যবহার করুন।

**Ignore rule কোথা থেকে আসে তার সারাংশ:**

| File | Team-এর সাথে share হয়? | পরিধি |
|---|---|---|
| `.gitignore` (repo-র যেকোনো folder-এ) | ✅ হ্যাঁ (commit করা) | ওই repo |
| `.git/info/exclude` | ❌ না | ওই repo, শুধু আপনি |
| Global excludes file | ❌ না | আপনার মেশিনের সব repo |

---

## 5.6 "আমি তো আগেই commit করে ফেলেছি!" একটি file-এর tracking বন্ধ করা

`.gitignore` শুধু **untracked** file-কে প্রভাবিত করে। কোনো file আগেই commit হয়ে থাকলে `.gitignore`-এ যোগ করলে কিছুই হয় না। আপনাকে এটি untrack করতে হবে:

```bash
# 1. Pattern-টি .gitignore-এ যোগ করুন
echo "config.local.json" >> .gitignore

# 2. Git-এর tracking থেকে সরান কিন্তু disk-এ রাখুন
git rm --cached config.local.json

# পুরো একটি folder-এর জন্য:
git rm -r --cached node_modules/

# 3. Commit করুন
git add .gitignore
git commit -m "Stop tracking config.local.json"
```

### সবকিছুতে .gitignore আবার প্রয়োগ (বড় .gitignore পরিবর্তনের পর পরিষ্কার করা)

```bash
git rm -r --cached .
git add .
git commit -m "Apply .gitignore rules to already tracked files"
```

⚠️ **যদি কোনো password বা key commit করে থাকেন**, শুধু untrack করা **যথেষ্ট নয়**: এটি এখনো history-তে আছে, আর push করে থাকলে ধরে নিন এটি ফাঁস হয়ে গেছে। **সাথে সাথে secret-টি rotate (বদল) করুন**, তারপর history পরিষ্কার করতে [Module 15](15-workflows-and-best-practices.md)-এর অংশ 15.5 দেখুন।

---

## 5.7 Debugging: "এই file কেন ignore হচ্ছে (বা হচ্ছে না)?"

```bash
git check-ignore -v app.log
```

```
.gitignore:5:*.log    app.log
```

এর মানে: `.gitignore` file-এর ৫ নম্বর লাইনে `*.log` pattern `app.log`-কে ignore করছে। কোনো output না আসা = ignore হচ্ছে না।

```bash
git status --ignored        # সব ignore হওয়া file-এর তালিকা
git ls-files                # সব TRACK করা file-এর তালিকা
git ls-files -ci --exclude-standard   # যে tracked file গুলো ignore হওয়া উচিত (পরিষ্কারের প্রার্থী)
```

### একটি ignore করা file জোর করে add করা (কদাচিৎ দরকার হয়)

```bash
git add -f special.log
```

---

## 5.8 Untracked/ignore করা file পরিষ্কার করা

```bash
git clean -n        # DRY RUN: কী delete হবে দেখায়
git clean -f        # untracked file delete করে
git clean -fd       # ... এবং untracked folder-ও
git clean -fdx      # ... এবং IGNORE করা file-ও (যেমন নতুন করে build-এর জন্য)
git clean -i        # interactive mode
```

⚠️ `git clean` স্থায়ীভাবে file delete করে। **সবসময় আগে `-n` চালান।**

---

## 5.9 Bonus: line ending-এর জন্য .gitattributes

Repo-র root-এ একটি `.gitattributes` file সবার জন্য line ending একরকম রাখে, যার যার ব্যক্তিগত `core.autocrlf` setting যাই হোক:

```gitattributes
# Let Git normalise all text files to LF in the repository
* text=auto

# Shell scripts must always use LF (or they break on Linux)
*.sh text eol=lf

# Windows scripts need CRLF
*.bat text eol=crlf
*.ps1 text eol=crlf

# Binary files: never touch
*.png binary
*.jpg binary
*.zip binary
```

(সব text file repository-তে LF হবে; shell script সবসময় LF, নইলে Linux-এ ভাঙে; Windows script-এ CRLF লাগে; binary file-এ হাত দেওয়া হবে না।)

একটি বিদ্যমান repo-তে যোগ করার পর একবার normalise করুন:

```bash
git add --renormalize .
git commit -m "Normalise line endings"
```

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] কী কখনো commit করা উচিত নয় এবং কেন তা ব্যাখ্যা করতে
- [ ] `*`, `**`, `/`, শেষের `/` ও `!` সহ `.gitignore` pattern লিখতে
- [ ] Windows ও Linux-এ একটি global ignore file set করতে
- [ ] `git rm --cached` দিয়ে আগেই commit করা file untrack করতে
- [ ] `git check-ignore -v` দিয়ে ignore rule debug করতে
- [ ] `git clean -n` তারপর `-f` দিয়ে নিরাপদে untracked file পরিষ্কার করতে

## 🧪 Practice

1. `git-practice`-এ `build/output.bin`, `debug.log`, `important.log` ও `.env` তৈরি করুন।
2. এমন একটি `.gitignore` লিখুন যা `build/`, `important.log` **ছাড়া** সব `.log` file, এবং `.env` ignore করে। `git status` দিয়ে যাচাই করুন।
3. `git check-ignore -v debug.log` চালান।
4. `local.cfg` নামের একটি file commit করুন, তারপর সঠিকভাবে untrack করে ignore করুন।
5. `.DS_Store` ও `Thumbs.db` দিয়ে একটি global ignore file set করুন।

---

[⬅ পূর্ববর্তী: আপনার প্রথম Repository](04-your-first-repository.md) | [Course home](README.md) | [পরবর্তী: GitHub Account ও Authentication ➡](06-github-account-and-authentication.md)
