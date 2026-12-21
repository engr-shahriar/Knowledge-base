# Module 02: Git Install করা

[⬅ পূর্ববর্তী: Version Control কী?](01-what-is-version-control.md) | [Course home](README.md) | [পরবর্তী: প্রথমবারের Configuration ➡](03-first-time-configuration.md)

**Level:** Beginner · **সময়:** ৩০–৪৫ মিনিট · **Hands-on:** হ্যাঁ

---

## 2.1 Terminal কী (আর আমরা কেন এটি ব্যবহার করি)?

**Terminal** (command line, shell বা console-ও বলা হয়) হলো একটি window যেখানে click না করে command টাইপ করে কাজ করা হয়। Git-এর graphical tool-ও আছে (Module 11), তবে:

- প্রতিটি Git tutorial, error message ও Stack Overflow উত্তর command ব্যবহার করে।
- Server-এ (যেখানে DevOps engineer-রা সময় কাটান) সাধারণত কোনো graphical interface **থাকে না**।
- Command দ্রুততর এবং script করা যায়।

| OS | এই course-এ যে terminal ব্যবহার করবেন |
|---|---|
| Windows | **Git Bash** (Git-এর সাথে install হয়) অথবা **PowerShell** / **Windows Terminal** |
| Linux | **Terminal** (Ubuntu-তে Ctrl+Alt+T) |
| macOS | **Terminal** (Cmd+Space চেপে "Terminal" টাইপ করুন) |

💡 Windows-এ **Git Bash** আপনাকে Linux-এর মতো command (`ls`, `cat`, `rm`) দেয়, ফলে এই course-এর প্রতিটি উদাহরণ সব system-এ একইভাবে কাজ করে। Beginner-দের জন্য আমরা এটিই সুপারিশ করি।

### এখনই যে পাঁচটি terminal command লাগবে

| কাজ | Linux / macOS / Git Bash | Windows PowerShell |
|---|---|---|
| আমি কোথায় আছি? | `pwd` | `pwd` (বা `Get-Location`) |
| File-এর তালিকা | `ls` (`ls -la` লুকানো file-ও দেখায়) | `ls` (বা `dir`; `dir -Force` লুকানো file দেখায়) |
| একটি folder-এ ঢোকা | `cd foldername` | `cd foldername` |
| এক folder উপরে যাওয়া | `cd ..` | `cd ..` |
| Folder তৈরি | `mkdir myfolder` | `mkdir myfolder` |

---

## 2.2 Windows-এ Install

### Option A: Official installer (beginner-দের জন্য সুপারিশকৃত)

1. **https://git-scm.com/downloads/win**-এ গিয়ে 64-bit "Git for Windows Setup" download করুন।
2. Installer চালান। প্রায় সবার জন্য default গুলোই ঠিক আছে। যে screen গুলো জানা দরকার:
   - **Choosing the default editor:** VS Code থাকলে **"Use Visual Studio Code"** বেছে নিন, নইলে **Notepad**। Vim জানা না থাকলে এড়িয়ে চলুন (নইলে এর ভেতরে আটকে যাবেন!)।
   - **Adjusting the name of the initial branch:** **"Override the default branch name"** বেছে `main` টাইপ করুন।
   - **Adjusting your PATH:** **"Git from the command line and also from 3rd-party software"** রাখুন।
   - **SSH executable:** **"Use bundled OpenSSH"** রাখুন।
   - **HTTPS transport backend:** **"Use the native Windows Secure Channel library"** রাখুন (company network-এ সবচেয়ে ভালো কাজ করে)।
   - **Line ending conversions:** **"Checkout Windows-style, commit Unix-style line endings"** রাখুন।
   - **Credential helper:** **"Git Credential Manager"** রাখুন (এটি আপনার হয়ে GitHub login সামলায়)।
3. **Install**, তারপর **Finish** click করুন।

### Option B: winget দিয়ে command line থেকে (Windows 10/11)

**PowerShell** খুলে চালান:

```powershell
PS> winget install --id Git.Git -e --source winget
```

এরপর terminal বন্ধ করে আবার খুলুন যাতে নতুন PATH ধরতে পারে।

### যাচাই করুন

**Git Bash** (Start menu → "Git Bash") বা PowerShell খুলুন:

```bash
git --version
```

`git version 2.xx.x.windows.1`-এর মতো কিছু দেখা উচিত। যেকোনো সাম্প্রতিক 2.x version-ই চলবে।

---

## 2.3 Linux-এ Install

আপনার distribution-এর package manager ব্যবহার করুন:

```bash
# Ubuntu / Debian / Linux Mint
$ sudo apt update
$ sudo apt install -y git

# Fedora / RHEL 8+ / Rocky / AlmaLinux / CentOS Stream
$ sudo dnf install -y git

# Arch / Manjaro
$ sudo pacman -S git

# openSUSE
$ sudo zypper install git

# Alpine (Docker container-এ প্রচলিত)
$ apk add git
```

💡 **Ubuntu-তে সবচেয়ে নতুন Git চান?** Default package পিছিয়ে থাকতে পারে। Git maintainer-দের official PPA সর্বশেষ stable version দেয়:

```bash
$ sudo add-apt-repository ppa:git-core/ppa
$ sudo apt update
$ sudo apt install -y git
```

যাচাই:

```bash
$ git --version
git version 2.xx.x
```

---

## 2.4 macOS-এ Install

যেকোনো একটি বেছে নিন:

```bash
# Option 1: Apple-এর command line tools (সবচেয়ে দ্রুত)
$ xcode-select --install

# Option 2: Homebrew (সবচেয়ে নতুন version দেয়; developer-দের জন্য সুপারিশকৃত)
$ brew install git
```

`git --version` দিয়ে যাচাই করুন।

---

## 2.5 ঐচ্ছিক কিন্তু সুপারিশকৃত extra

| Tool | কী করে | Install |
|---|---|---|
| **GitHub CLI (`gh`)** | Terminal থেকে GitHub-এ login, repo, PR ও Gist তৈরি | Windows: `winget install --id GitHub.cli` · Ubuntu/Debian: https://github.com/cli/cli/blob/trunk/docs/install_linux.md দেখুন · macOS: `brew install gh` |
| **GitHub Desktop** | Git ও GitHub-এর জন্য একটি free graphical app (Module 11) | https://desktop.github.com (Windows ও macOS) |
| **VS Code** | চমৎকার Git support সহ একটি free code editor | https://code.visualstudio.com |

এগুলো আমরা পরে ব্যবহার করব। এখনই install করতে পারেন অথবা সেখানে পৌঁছে।

---

## 2.6 Git-এর কাছ থেকেই সাহায্য নেওয়া

Git-এ প্রতিটি command-এর জন্য built-in documentation আছে:

```bash
git help              # প্রচলিত command-এর তালিকা
git help commit       # "commit"-এর পূর্ণ manual (Windows-এ browser-এ খোলে)
git commit -h         # option-গুলোর সংক্ষিপ্ত সারাংশ, সরাসরি terminal-এ
```

💡 কোনো command এমন screen খুলে দিলে যেখান থেকে বের হতে পারছেন না (একটি "pager"), **`q`** চেপে বের হন। **Vim** editor-এ আটকে গেলে **`Esc`** চাপুন, তারপর **`:q!`** টাইপ করে **Enter** (save না করে বের হওয়া) অথবা **`:wq`** (save করে বের হওয়া)।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] নিজের operating system-এ terminal খুলতে
- [ ] `cd` দিয়ে folder-এর মধ্যে চলাফেরা করতে, `ls` দিয়ে file-এর তালিকা দেখতে
- [ ] `git --version` চালিয়ে একটি version number দেখতে
- [ ] `git <command> -h` দিয়ে সাহায্য নিতে
- [ ] Pager (`q`) বা Vim (`Esc` তারপর `:q!`) থেকে বের হতে

## 🧪 Practice

1. Terminal খুলে `pwd`, তারপর `ls` চালান।
2. একটি practice folder তৈরি করুন: `mkdir git-practice` তারপর `cd git-practice`। এটি Module 04-এ ব্যবহার করব।
3. `git commit -h` চালিয়ে option-গুলো একনজর দেখুন। দরকার হলে `q` চাপুন।

---

[⬅ পূর্ববর্তী: Version Control কী?](01-what-is-version-control.md) | [Course home](README.md) | [পরবর্তী: প্রথমবারের Configuration ➡](03-first-time-configuration.md)
