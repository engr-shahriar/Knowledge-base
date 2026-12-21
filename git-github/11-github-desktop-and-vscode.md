# Module 11: GitHub Desktop & VS Code (Git with Clicks)

[⬅ Previous: Undoing Things Safely](10-undoing-changes.md) | [Course home](README.md) | [Next: GitHub Gist ➡](12-github-gist.md)

**Level:** Intermediate · **Time:** 1 hour · **Hands-on:** yes

---

## 11.1 Why learn the GUI after the commands?

Graphical tools are great for **seeing** changes, picking lines to commit and resolving conflicts. But they hide what's happening. Because you learned the commands first, you'll now understand exactly what each button does, and you'll know how to fix things when the GUI gets confused.

| Button in a GUI | Command it runs |
|---|---|
| Checkbox next to a file / "Stage" | `git add` |
| "Commit to main" | `git commit -m` |
| "Push origin" / "Sync" | `git push` (Sync = pull then push) |
| "Fetch origin" | `git fetch` |
| "Pull origin" | `git pull` |
| "New branch" | `git switch -c` |
| "Discard changes" | `git restore` |
| "Stash" | `git stash` |

---

## 11.2 GitHub Desktop (Windows & macOS)

GitHub Desktop is GitHub's free official app. It's the easiest "desktop agent" for Git. (Linux: there's no official build; the community fork `shiftkey/desktop` exists, or use VS Code / GitKraken.)

### Install & sign in

1. Download from **https://desktop.github.com** (or `winget install GitHub.GitHubDesktop`) and install.
2. **File → Options → Accounts** (macOS: **GitHub Desktop → Settings → Accounts**) → **Sign in** to GitHub.com. A browser window opens to authorise.
3. **Options → Git**: confirm your name and email (this sets the same `user.name`/`user.email` as Module 03).

### Clone a repository

**File → Clone repository** → **GitHub.com** tab → pick your repo → choose a **Local path** → **Clone**.

### Add an existing local repo

**File → Add local repository** → browse to the folder. If it isn't a Git repo yet, Desktop offers **"create a repository"** (that's `git init`).

### Publish a local repo to GitHub

Top bar → **Publish repository** → name, description, ✅ "Keep this code private" → **Publish**. (That's `gh repo create` + `git push -u`.)

### The daily loop in Desktop

1. Edit files in your editor (**Repository → Open in Visual Studio Code**).
2. Left panel **Changes** lists modified files; the right side shows the diff.
3. Tick/untick files (or click individual lines in the diff to include only some lines, the GUI version of `git add -p`).
4. Bottom left: write a **Summary** (commit message) and optional **Description** → **Commit to main**.
5. Top bar: **Push origin**.

### Branches & PRs in Desktop

- **Current branch** dropdown → **New branch** → name it → **Create branch**.
- **Publish branch** (pushes it).
- **Branch → Create pull request** (opens GitHub in your browser with the PR form).
- **Branch → Update from main** (merges latest main into your branch).
- **Branch → Merge into current branch…** (merge any branch).

### Undo in Desktop

- Right-click a file → **Discard changes** (goes to the Recycle Bin/Trash, so it's recoverable from there).
- **History** tab → right-click a commit → **Revert changes in commit**, **Create branch from commit**, **Cherry-pick**, **Amend** (latest commit).
- **Undo** button appears right after a commit (uncommits it, keeping the changes; that's `git reset --soft HEAD~1`).
- **Branch → Stash all changes**.

### Conflicts in Desktop

When a merge conflicts, Desktop lists conflicted files and offers **Open in Visual Studio Code** or "Use the modified file from main/branch". Resolve, then click **Continue merge**.

---

## 11.3 VS Code's built-in Git

VS Code (free, Windows/Linux/macOS) has Git built in. Open a folder that's a repo and click the **Source Control** icon (branch symbol, or `Ctrl+Shift+G`).

| Action | How |
|---|---|
| Initialise a repo | Source Control → **Initialize Repository** |
| Clone | `Ctrl+Shift+P` → **Git: Clone** → paste URL |
| Stage a file | Hover the file → **+** |
| Stage some lines | Open the diff, select lines → right-click → **Stage Selected Ranges** |
| Commit | Type the message in the box → **✓ Commit** (`Ctrl+Enter`) |
| Push/Pull | **Sync Changes** button, or `…` menu → Pull / Push |
| Branches | Click the branch name in the **bottom-left status bar** → create/switch |
| Discard | Hover the file → ↶ arrow |
| Stash | `…` menu → **Stash** |
| Publish to GitHub | **Publish Branch** / **Publish to GitHub** (signs in with your GitHub account) |
| History | **Source Control Graph** section in the Source Control view |

### Resolving conflicts in VS Code

Conflicted files show **C** in Source Control. Open the file and click:

- **Accept Current Change** (yours)
- **Accept Incoming Change** (theirs)
- **Accept Both Changes**
- **Compare Changes**

Or click **Resolve in Merge Editor** for a three-panel view (Incoming | Current | Result). When done: stage the file and commit (or **Continue** for a rebase).

### Useful extensions

| Extension | Adds |
|---|---|
| **GitLens** | Inline blame ("who changed this line, when"), rich history, comparisons |
| **GitHub Pull Requests** | Review, comment on and merge PRs inside VS Code |
| **Git Graph** | A visual, clickable branch graph |

### Make VS Code your Git editor and diff tool

```bash
git config --global core.editor "code --wait"
git config --global diff.tool vscode
git config --global difftool.vscode.cmd 'code --wait --diff $LOCAL $REMOTE'
git config --global merge.tool vscode
git config --global mergetool.vscode.cmd 'code --wait --merge $REMOTE $LOCAL $BASE $MERGED'
```

Now `git difftool` and `git mergetool` open VS Code.

---

## 11.4 Other Git GUIs (for reference)

| Tool | Platforms | Notes |
|---|---|---|
| **GitKraken** | Win/Linux/macOS | Beautiful graph; free for public repos |
| **Sourcetree** | Win/macOS | Free, by Atlassian |
| **Fork** | Win/macOS | Fast, paid with free evaluation |
| **JetBrains IDEs** (IntelliJ, PyCharm) | All | Excellent built-in Git and merge tool |
| **lazygit** | Terminal (all) | Keyboard-driven terminal UI; loved by DevOps folks |
| **TortoiseGit** | Windows | Git in the right-click menu of File Explorer |

---

## ✅ Checkpoint: You can now…

- [ ] Map each GUI button to the Git command it runs
- [ ] Clone, commit, branch, push and open a PR with GitHub Desktop
- [ ] Stage individual lines and resolve conflicts in VS Code
- [ ] Use VS Code as your Git editor, diff tool and merge tool

## 🧪 Practice

1. Install GitHub Desktop, sign in, and clone your `git-practice` repo into a new folder.
2. Make a branch, commit two changes (one with only some lines), publish and open a PR, all in Desktop.
3. Recreate the colour conflict from Module 08 and resolve it in VS Code's merge editor.
4. Install GitLens and hover over a line to see its blame.

---

[⬅ Previous: Undoing Things Safely](10-undoing-changes.md) | [Course home](README.md) | [Next: GitHub Gist ➡](12-github-gist.md)
