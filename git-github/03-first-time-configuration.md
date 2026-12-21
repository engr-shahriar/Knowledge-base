# Module 03: প্রথমবারের Configuration (Global User, Setting, Remove/Change)

[⬅ পূর্ববর্তী: Git Install করা](02-installing-git.md) | [Course home](README.md) | [পরবর্তী: আপনার প্রথম Repository ➡](04-your-first-repository.md)

**Level:** Beginner · **সময়:** ৪৫ মিনিট · **Hands-on:** হ্যাঁ

---

## 3.1 Git configure করতে হয় কেন?

প্রতিটি commit রেকর্ড করে যে **কে** এটি তৈরি করেছে। Commit করতে দেওয়ার আগে Git-এর আপনার **name** ও **email** দরকার। এছাড়া কিছু যুক্তিসঙ্গত default-ও চাই (branch name, editor, line ending)। এটি **প্রতি কম্পিউটারে একবার** করতে হয়।

---

## 3.2 Configuration-এর তিনটি level

Git setting তিন জায়গায় থাকতে পারে। যেটি বেশি নির্দিষ্ট, সেটিই জেতে।

| Level | Flag | কার জন্য প্রযোজ্য | File location (Linux/macOS) | File location (Windows) |
|---|---|---|---|---|
| **System** | `--system` | কম্পিউটারের সব user | `/etc/gitconfig` | `C:\Program Files\Git\etc\gitconfig` |
| **Global** | `--global` | আপনি (আপনার user account), আপনার সব repo | `~/.gitconfig` | `C:\Users\<you>\.gitconfig` |
| **Local** | `--local` (repo-র ভেতরে default) | শুধু একটি repository | `<repo>/.git/config` | `<repo>\.git\config` |

**অগ্রাধিকার:** Local, Global-কে হারায়; Global, System-কে হারায়।

উদাহরণ: আপনার global email ব্যক্তিগত, কিন্তু company repo-তে আপনি local email হিসেবে অফিসের email set করলেন। ওই repo-র commit-এ অফিসের email যাবে; বাকি সব জায়গায় ব্যক্তিগতটা।

---

## 3.3 আপনার global user set করুন (এখনই করুন)

```bash
git config --global user.name "Your Full Name"
git config --global user.email "you@example.com"
```

💡 **আপনার GitHub account-এর email-টিই ব্যবহার করুন**, যাতে GitHub commit-গুলো আপনার profile-এর সাথে যুক্ত করে।

💡 **Privacy টিপস:** GitHub প্রত্যেক user-কে `12345678+username@users.noreply.github.com`-এর মতো একটি ব্যক্তিগত "noreply" address দেয়। এটি পাবেন GitHub → Settings → Emails-এ। Public commit-এ আসল email দেখাতে না চাইলে এটিকে `user.email` হিসেবে ব্যবহার করুন। ওই page-এ **"Block command line pushes that expose my email"**-ও tick দিতে পারেন।

### কাজ হয়েছে কিনা দেখুন

```bash
git config --global user.name        # আপনার নাম দেখায়
git config --global user.email       # আপনার email দেখায়
git config --list --global           # সব global setting
git config --list --show-origin      # সব setting এবং প্রতিটি কোন file থেকে এসেছে
```

"Git ভুল email ব্যবহার করছে আর আমি জানি না কেন" এই অবস্থায় `--show-origin` হলো DevOps engineer-এর সেরা বন্ধু।

---

## 3.4 সুপারিশকৃত global default

এগুলো সব একবার চালান। প্রতিটি লাইনের সাথে ব্যাখ্যা দেওয়া আছে।

```bash
# নতুন repository-র প্রথম branch-এর নাম "master" না রেখে "main" (GitHub-এর default)
git config --global init.defaultBranch main

# Commit message লেখার editor (যেকোনো একটি লাইন বেছে নিন)
git config --global core.editor "code --wait"       # VS Code
git config --global core.editor "nano"              # nano (সহজ, Linux/macOS)
git config --global core.editor "notepad"           # Notepad (Windows)

# রঙিন output
git config --global color.ui auto

# "git pull" করলে merge bubble তৈরি না করে আপনার local commit গুলো উপরে rebase করবে
# (Module 07-এ ব্যাখ্যা করা হয়েছে; বেশিরভাগ team এটিই পছন্দ করে)
git config --global pull.rebase true

# GitHub-এ delete হওয়া branch-এর reference স্বয়ংক্রিয়ভাবে মুছে ফেলা
git config --global fetch.prune true

# নতুন branch-এ "git push" করলে tracking স্বয়ংক্রিয়ভাবে set হবে
git config --global push.autoSetupRemote true

# একটি conflict কীভাবে সমাধান করেছিলেন তা মনে রেখে পরের বার আবার ব্যবহার করা
git config --global rerere.enabled true
```

### Line ending (Windows ও Linux মিলিয়ে কাজ করলে গুরুত্বপূর্ণ)

Windows লাইন শেষ করে দুটি অদৃশ্য অক্ষর (CRLF) দিয়ে, Linux/macOS একটি (LF) দিয়ে। কোনো নিয়ম না থাকলে শুধু line ending-এর কারণে একটি file "পুরোটা বদলে গেছে" মনে হতে পারে।

```bash
# Windows-এ:
git config --global core.autocrlf true

# Linux ও macOS-এ:
git config --global core.autocrlf input
```

Team-এর জন্য সবচেয়ে নির্ভরযোগ্য উপায় হলো repo-তে একটি `.gitattributes` file (দেখুন [Module 05](05-gitignore.md), অংশ 5.9)।

---

## 3.5 আপনার user বদলানো

একই command নতুন মান দিয়ে আবার চালান। এটি পুরনোটা overwrite করে:

```bash
git config --global user.name "New Name"
git config --global user.email "new@example.com"
```

⚠️ এটি শুধু **ভবিষ্যতের** commit-কে প্রভাবিত করে। পুরনো commit-এ পুরনো name/email-ই থাকে (সেগুলো rewrite করা সম্ভব কিন্তু advanced; Module 13 দেখুন)।

---

## 3.6 একটি user বা যেকোনো setting remove (unset) করা

```bash
# একটি setting মুছুন
git config --global --unset user.name
git config --global --unset user.email

# একটি key-র একাধিক মান থাকলে এবং সবগুলো মুছতে চাইলে
git config --global --unset-all user.email

# পুরো একটি section মুছুন (যেমন [user]-এর অধীনে সবকিছু)
git config --global --remove-section user

# শুধু repository-র (local) setting মুছুন: repo-র ভেতরে চালান
git config --unset user.email
```

মুছে গেছে কিনা দেখুন:

```bash
git config --list --show-origin | grep user      # Linux/macOS/Git Bash
git config --list --show-origin | findstr user   # Windows cmd/PowerShell
```

### Config file সরাসরি edit করা

```bash
git config --global --edit      # ~/.gitconfig আপনার editor-এ খোলে
```

একটি সাধারণ `~/.gitconfig` দেখতে এমন। হাতে edit করতে পারেন:

```ini
[user]
    name = Your Full Name
    email = you@example.com
[init]
    defaultBranch = main
[core]
    editor = code --wait
    autocrlf = input
[pull]
    rebase = true
```

### Save করা GitHub **login** মুছে ফেলা (user.name-এর সাথে এক জিনিস নয়!)

`user.name`/`user.email` শুধু commit-এর উপর লেবেল। আপনার **GitHub password/token** আলাদাভাবে একটি credential helper জমা রাখে। Log out করতে বা GitHub account বদলাতে:

- **Windows:** Start menu → **Credential Manager** → **Windows Credentials** → `git:https://github.com` দিয়ে শুরু হওয়া entry খুঁজুন → **Remove**। অথবা terminal-এ:
  ```bash
  git credential-manager github logout <username>   # নতুন Git Credential Manager version-এ
  ```
- **macOS:** **Keychain Access** খুলে `github.com` খুঁজে entry-টি delete করুন।
- **Linux:** `credential.helper store` ব্যবহার করে থাকলে `~/.git-credentials` থেকে লাইনটি মুছে দিন। GitHub CLI ব্যবহার করে থাকলে: `gh auth logout`।

---

## 3.7 অফিস ও ব্যক্তিগত project-এর জন্য আলাদা identity (pro setup)

অনেকের অফিসের জন্য একটি GitHub account আর ব্যক্তিগত একটি থাকে। প্রতিটি repo-তে local email set করার কথা মনে না রেখে, folder দেখে Git-কে স্বয়ংক্রিয়ভাবে বেছে নিতে দিন:

1. অফিসের repo গুলো একটি folder-এর অধীনে রাখুন, যেমন `~/work/` (Windows: `C:/work/`)।
2. একটি file তৈরি করুন `~/.gitconfig-work`:

   ```ini
   [user]
       name = Your Name
       email = you@company.com
   ```

3. আপনার global `~/.gitconfig`-এর শেষে এটি যোগ করুন:

   ```ini
   [includeIf "gitdir:~/work/"]
       path = ~/.gitconfig-work
   ```

   Windows-এ forward slash ব্যবহার করুন: `[includeIf "gitdir/i:C:/work/"]` (`/i` = case-insensitive)।

এখন `~/work/`-এর ভেতরের যেকোনো repo অফিসের email ব্যবহার করবে, বাকি সবকিছু ব্যক্তিগত email। অফিসের একটি repo-র ভেতরে `git config user.email` দিয়ে যাচাই করুন।

---

## 3.8 Alias: লম্বা command-এর shortcut

```bash
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.sw switch
git config --global alias.br branch
git config --global alias.cm "commit -m"
git config --global alias.lg "log --oneline --graph --decorate --all"
git config --global alias.last "log -1 HEAD --stat"
git config --global alias.unstage "restore --staged"
```

এখন `git st` = `git status`, আর `git lg` একটি সুন্দর history graph দেখায়। একটি alias মুছতে: `git config --global --unset alias.st`।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] System, global ও local config-এর পার্থক্য এবং কোনটি জেতে তা ব্যাখ্যা করতে
- [ ] আপনার global `user.name` ও `user.email` set, দেখা, বদলানো ও remove করতে
- [ ] `--show-origin` দিয়ে একটি setting কোথা থেকে আসছে তা খুঁজে বের করতে
- [ ] একটি repository-র জন্য (local) email set করতে
- [ ] আপনার OS থেকে save করা GitHub credential মুছে ফেলতে
- [ ] একটি alias তৈরি করতে

## 🧪 Practice

1. আপনার global name ও email set করুন। `git config --list --show-origin` দিয়ে যাচাই করুন।
2. `init.defaultBranch`-কে `main` set করুন এবং একটি editor বেছে নিন।
3. একটি নকল setting যোগ করে তারপর মুছে ফেলুন:
   ```bash
   git config --global practice.test "hello"
   git config --global practice.test
   git config --global --remove-section practice
   ```
4. `git config --global --edit` দিয়ে আপনার global config file খুলে পড়ুন।
5. উপরের `lg` alias-টি তৈরি করুন। পরের module-এ এটি ব্যবহার করবেন।

---

[⬅ পূর্ববর্তী: Git Install করা](02-installing-git.md) | [Course home](README.md) | [পরবর্তী: আপনার প্রথম Repository ➡](04-your-first-repository.md)
