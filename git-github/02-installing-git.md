# Module 02: Installing Git

[⬅ Previous: What Is Version Control?](01-what-is-version-control.md) | [Course home](README.md) | [Next: First-Time Configuration ➡](03-first-time-configuration.md)

**Level:** Beginner · **Time:** 30–45 minutes · **Hands-on:** yes

---

## 2.1 What is a terminal (and why we use it)?

A **terminal** (also called command line, shell, console) is a window where you type commands instead of clicking. Git has graphical tools too (Module 11), but:

- Every Git tutorial, error message and Stack Overflow answer uses commands.
- Servers (where DevOps engineers spend their time) usually have **no** graphical interface.
- Commands are faster and can be scripted.

| OS | Terminal to use in this course |
|---|---|
| Windows | **Git Bash** (installed with Git) or **PowerShell** / **Windows Terminal** |
| Linux | **Terminal** (Ctrl+Alt+T on Ubuntu) |
| macOS | **Terminal** (Cmd+Space, type "Terminal") |

💡 On Windows, **Git Bash** gives you Linux-style commands (`ls`, `cat`, `rm`), so every example in this course works the same on all systems. We recommend it for beginners.

### Five terminal commands you need right now

| Task | Linux / macOS / Git Bash | Windows PowerShell |
|---|---|---|
| Where am I? | `pwd` | `pwd` (or `Get-Location`) |
| List files | `ls` (`ls -la` shows hidden files) | `ls` (or `dir`; `dir -Force` shows hidden) |
| Go into a folder | `cd foldername` | `cd foldername` |
| Go up one folder | `cd ..` | `cd ..` |
| Make a folder | `mkdir myfolder` | `mkdir myfolder` |

---

## 2.2 Install on Windows

### Option A: Official installer (recommended for beginners)

1. Go to **https://git-scm.com/downloads/win** and download the 64-bit "Git for Windows Setup".
2. Run the installer. The defaults are fine for almost everyone. The screens worth knowing about:
   - **Choosing the default editor:** pick **"Use Visual Studio Code"** if you have it, or **Notepad**. Avoid Vim unless you know it (you'll get stuck in it otherwise!).
   - **Adjusting the name of the initial branch:** choose **"Override the default branch name"** and type `main`.
   - **Adjusting your PATH:** keep **"Git from the command line and also from 3rd-party software"**.
   - **SSH executable:** keep **"Use bundled OpenSSH"**.
   - **HTTPS transport backend:** keep **"Use the native Windows Secure Channel library"** (works best on company networks).
   - **Line ending conversions:** keep **"Checkout Windows-style, commit Unix-style line endings"**.
   - **Credential helper:** keep **"Git Credential Manager"** (this handles GitHub logins for you).
3. Click **Install**, then **Finish**.

### Option B: Command line with winget (Windows 10/11)

Open **PowerShell** and run:

```powershell
PS> winget install --id Git.Git -e --source winget
```

Close and reopen the terminal afterwards so it picks up the new PATH.

### Verify

Open **Git Bash** (Start menu → "Git Bash") or PowerShell:

```bash
git --version
```

You should see something like `git version 2.xx.x.windows.1`. Any recent 2.x version is fine.

---

## 2.3 Install on Linux

Use your distribution's package manager:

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

# Alpine (common in Docker containers)
$ apk add git
```

💡 **Want the newest Git on Ubuntu?** The default package can lag behind. The official Git maintainers' PPA gives you the latest stable version:

```bash
$ sudo add-apt-repository ppa:git-core/ppa
$ sudo apt update
$ sudo apt install -y git
```

Verify:

```bash
$ git --version
git version 2.xx.x
```

---

## 2.4 Install on macOS

Pick one:

```bash
# Option 1: Apple's command line tools (quickest)
$ xcode-select --install

# Option 2: Homebrew (gives you the newest version; recommended for developers)
$ brew install git
```

Verify with `git --version`.

---

## 2.5 Optional but recommended extras

| Tool | What it does | Install |
|---|---|---|
| **GitHub CLI (`gh`)** | Log in to GitHub, create repos, PRs and Gists from the terminal | Windows: `winget install --id GitHub.cli` · Ubuntu/Debian: see https://github.com/cli/cli/blob/trunk/docs/install_linux.md · macOS: `brew install gh` |
| **GitHub Desktop** | A free graphical app for Git and GitHub (Module 11) | https://desktop.github.com (Windows and macOS) |
| **VS Code** | A free code editor with excellent Git support | https://code.visualstudio.com |

We'll use these later. You can install them now or when you get there.

---

## 2.6 Getting help from Git itself

Git has built-in documentation for every command:

```bash
git help              # list common commands
git help commit       # full manual for "commit" (opens a browser on Windows)
git commit -h         # short summary of options, right in the terminal
```

💡 If a command ever opens a screen you can't get out of (a "pager"), press **`q`** to quit. If you're stuck in the **Vim** editor, press **`Esc`**, then type **`:q!`** and press **Enter** (quit without saving) or **`:wq`** (save and quit).

---

## ✅ Checkpoint: You can now…

- [ ] Open a terminal on your operating system
- [ ] Move between folders with `cd`, list files with `ls`
- [ ] Run `git --version` and see a version number
- [ ] Get help with `git <command> -h`
- [ ] Escape from a pager (`q`) or Vim (`Esc` then `:q!`)

## 🧪 Practice

1. Open your terminal and run `pwd`, then `ls`.
2. Create a practice folder: `mkdir git-practice` then `cd git-practice`. We will use it in Module 04.
3. Run `git commit -h` and skim the options. Press `q` if needed.

---

[⬅ Previous: What Is Version Control?](01-what-is-version-control.md) | [Course home](README.md) | [Next: First-Time Configuration ➡](03-first-time-configuration.md)
