# Module 05: Ignoring Files with .gitignore

[⬅ Previous: Your First Repository](04-your-first-repository.md) | [Course home](README.md) | [Next: GitHub Account & Authentication ➡](06-github-account-and-authentication.md)

**Level:** Beginner · **Time:** 45 minutes · **Hands-on:** yes

---

## 5.1 Why ignore files?

Some files should **never** go into Git:

| Type | Examples | Why not |
|---|---|---|
| **Secrets** | `.env`, `*.pem`, `id_rsa`, `credentials.json` | Anyone who sees the repo gets your passwords and keys |
| **Dependencies** | `node_modules/`, `venv/`, `vendor/` | Huge, and can be re-downloaded with one command |
| **Build output** | `dist/`, `build/`, `target/`, `*.class`, `*.exe` | Generated from the source; changes every build |
| **Logs & temp files** | `*.log`, `*.tmp`, `*.swp` | Noise |
| **OS junk** | `.DS_Store` (macOS), `Thumbs.db`, `desktop.ini` (Windows) | Nothing to do with your project |
| **Editor settings** | `.idea/`, `*.code-workspace` | Personal preference |
| **Big binaries** | `*.iso`, `*.zip`, videos, datasets | Bloat the repo forever (use Git LFS, Module 13) |

A file called **`.gitignore`** in your repo tells Git: "pretend these files don't exist".

---

## 5.2 Create your first .gitignore

In your practice repo:

```bash
cd git-practice
echo "SECRET=12345" > .env
echo "log line" > app.log
mkdir -p node_modules && echo "x" > node_modules/lib.js
git status
```

Git shows all three as untracked. Now create `.gitignore`:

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

On Windows without Git Bash, just create the file in Notepad or VS Code. ⚠️ Notepad may save it as `.gitignore.txt`; in the Save dialog choose **"All files"** as the type.

```bash
git status
```

Now only `.gitignore` itself shows up. Commit it (yes, `.gitignore` itself **should** be committed so the whole team shares it):

```bash
git add .gitignore
git commit -m "Add .gitignore"
```

---

## 5.3 Pattern rules (the complete guide)

| Pattern | Matches | Example matches |
|---|---|---|
| `secret.txt` | A file or folder with that name **anywhere** | `secret.txt`, `config/secret.txt` |
| `/secret.txt` | Only at the **root** of the repo (leading `/`) | `secret.txt` but **not** `config/secret.txt` |
| `logs/` | A **folder** named logs anywhere (trailing `/`) and everything inside | `logs/a.log`, `src/logs/b.log` |
| `*.log` | Any file ending in `.log` | `app.log`, `x/y/debug.log` |
| `debug?.log` | `?` = exactly one character | `debug1.log`, `debugA.log` |
| `*.[oa]` | `[ ]` = one of these characters | `main.o`, `lib.a` |
| `build/**/*.js` | `**` = any number of folders | `build/a.js`, `build/x/y/z.js` |
| `**/temp` | `temp` in any folder | `temp`, `a/b/temp` |
| `!important.log` | `!` = **exception**, don't ignore this one | keeps `important.log` even though `*.log` is ignored |
| `# comment` | Lines starting with `#` are comments | |
| `\#file` | Escape a leading `#` or `!` with `\` | a file literally named `#file` |

### The exception gotcha

```gitignore
# ❌ Does NOT work: you can't re-include a file inside an ignored FOLDER
logs/
!logs/keep.log

# ✅ Works: ignore the folder's CONTENTS, then make an exception
logs/*
!logs/keep.log
```

### Keeping an empty folder

Git doesn't track empty folders. The convention is to put a placeholder file inside:

```gitignore
uploads/*
!uploads/.gitkeep
```

Then `touch uploads/.gitkeep` and commit it.

---

## 5.4 Ready-made templates (don't write from scratch)

- GitHub's official collection: **https://github.com/github/gitignore** (Python, Node, Java, Go, Terraform, Unity, VisualStudio, …)
- When you create a repo on GitHub, the **"Add .gitignore"** dropdown uses those templates.
- **https://www.toptal.com/developers/gitignore** combines several, e.g. `windows,linux,macos,python,vscode`.

### Example: a good starting .gitignore for a DevOps / infrastructure repo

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

---

## 5.5 Global .gitignore (for YOUR machine's junk)

OS and editor files (`.DS_Store`, `Thumbs.db`, `.idea/`) are about **your** computer, not the project. Instead of adding them to every repo, set them once globally:

```bash
# Linux / macOS / Git Bash
git config --global core.excludesFile ~/.gitignore_global
```

```powershell
# Windows PowerShell
git config --global core.excludesFile "$env:USERPROFILE\.gitignore_global"
```

Then create that file with contents like:

```gitignore
.DS_Store
Thumbs.db
desktop.ini
*.swp
.idea/
```

💡 If you don't set `core.excludesFile`, Git already reads `~/.config/git/ignore` automatically (Linux/macOS).

### Local-only ignores (not shared, not global)

`.git/info/exclude` works exactly like `.gitignore` but is never committed. Use it for personal scratch files in one specific repo.

**Summary of where ignore rules come from:**

| File | Shared with team? | Scope |
|---|---|---|
| `.gitignore` (any folder in the repo) | ✅ Yes (committed) | That repo |
| `.git/info/exclude` | ❌ No | That repo, only you |
| Global excludes file | ❌ No | All repos on your machine |

---

## 5.6 "I already committed it!" Stop tracking a file

`.gitignore` only affects **untracked** files. If a file is already committed, adding it to `.gitignore` does nothing. You must untrack it:

```bash
# 1. Add the pattern to .gitignore
echo "config.local.json" >> .gitignore

# 2. Remove it from Git's tracking but keep it on disk
git rm --cached config.local.json

# For a whole folder:
git rm -r --cached node_modules/

# 3. Commit
git add .gitignore
git commit -m "Stop tracking config.local.json"
```

### Re-apply .gitignore to everything (cleanup after big .gitignore changes)

```bash
git rm -r --cached .
git add .
git commit -m "Apply .gitignore rules to already tracked files"
```

⚠️ **If you committed a password or key**, untracking it is **not enough**: it's still in the history, and if you pushed, assume it's compromised. **Rotate (change) the secret immediately**, then see [Module 15](15-workflows-and-best-practices.md#155-i-pushed-a-secret-what-now) for cleaning history.

---

## 5.7 Debugging: "Why is this file ignored (or not)?"

```bash
git check-ignore -v app.log
```

```
.gitignore:5:*.log    app.log
```

This says: file `.gitignore`, line 5, pattern `*.log` is ignoring `app.log`. No output = not ignored.

```bash
git status --ignored        # list all ignored files
git ls-files                # list all TRACKED files
git ls-files -ci --exclude-standard   # tracked files that SHOULD be ignored (cleanup candidates)
```

### Force-add an ignored file (rarely needed)

```bash
git add -f special.log
```

---

## 5.8 Clean up untracked/ignored files

```bash
git clean -n        # DRY RUN: show what would be deleted
git clean -f        # delete untracked files
git clean -fd       # ... and untracked folders
git clean -fdx      # ... and IGNORED files too (e.g. fresh build)
git clean -i        # interactive mode
```

⚠️ `git clean` permanently deletes files. **Always run `-n` first.**

---

## 5.9 Bonus: .gitattributes for line endings

A `.gitattributes` file in the repo root makes line endings consistent for everyone, regardless of their personal `core.autocrlf` setting:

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

After adding it to an existing repo, normalise once:

```bash
git add --renormalize .
git commit -m "Normalise line endings"
```

---

## ✅ Checkpoint: You can now…

- [ ] Explain what should never be committed and why
- [ ] Write `.gitignore` patterns including `*`, `**`, `/`, trailing `/` and `!`
- [ ] Set up a global ignore file on Windows and Linux
- [ ] Untrack an already-committed file with `git rm --cached`
- [ ] Debug ignore rules with `git check-ignore -v`
- [ ] Safely clean untracked files with `git clean -n` then `-f`

## 🧪 Practice

1. In `git-practice`, create `build/output.bin`, `debug.log`, `important.log` and `.env`.
2. Write a `.gitignore` that ignores `build/`, all `.log` files **except** `important.log`, and `.env`. Verify with `git status`.
3. Run `git check-ignore -v debug.log`.
4. Commit a file `local.cfg`, then untrack it properly and ignore it.
5. Set up a global ignore file with `.DS_Store` and `Thumbs.db`.

---

[⬅ Previous: Your First Repository](04-your-first-repository.md) | [Course home](README.md) | [Next: GitHub Account & Authentication ➡](06-github-account-and-authentication.md)
