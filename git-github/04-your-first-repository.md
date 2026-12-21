# Module 04: Your First Repository (The Daily Git Loop)

[⬅ Previous: First-Time Configuration](03-first-time-configuration.md) | [Course home](README.md) | [Next: .gitignore ➡](05-gitignore.md)

**Level:** Beginner · **Time:** 1–1.5 hours · **Hands-on:** yes (lots)

---

## 4.1 What you'll do

You'll create a repository, add files, make commits, look at history and see differences. This loop (**edit → status → add → commit**) is 80% of what you'll ever do with Git.

---

## 4.2 Create a repository: `git init`

```bash
mkdir git-practice        # skip if you made it in Module 02
cd git-practice
git init
```

Output: `Initialized empty Git repository in .../git-practice/.git/`

What happened? Git created a hidden folder `.git` inside. **That folder IS the repository**: all history, branches and settings live there.

```bash
ls -la        # Linux/macOS/Git Bash: you'll see .git
dir -Force    # PowerShell
```

⚠️ Never edit or delete files inside `.git` by hand. Deleting `.git` deletes all history (your current files stay, but Git forgets everything).

---

## 4.3 Ask Git what's going on: `git status`

```bash
git status
```

```
On branch main
No commits yet
nothing to commit (create/copy files and use "git add" to track)
```

💡 **Run `git status` constantly.** Before and after every command. It tells you exactly where you are and often suggests the next command.

---

## 4.4 Create a file and track it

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

**Untracked** = Git sees the file but isn't watching it yet.

### Stage files: `git add`

```bash
git add README.md          # stage one file
git status
```

README.md is now under **"Changes to be committed"** (staged, in the box). hello.txt is still untracked.

Ways to stage:

| Command | Stages |
|---|---|
| `git add file.txt` | one file |
| `git add file1 file2` | several files |
| `git add folder/` | everything in a folder |
| `git add .` | everything in the current folder and below (new, modified and deleted) |
| `git add -A` | everything in the whole repo |
| `git add *.txt` | all .txt files in the current folder |
| `git add -p` | interactively choose **parts** of files (pro move, see 4.9) |

```bash
git add .
git status
```

Both files are staged.

### Unstage (take out of the box) without losing the change

```bash
git restore --staged hello.txt     # modern way
# older equivalent: git reset HEAD hello.txt
```

Stage it again with `git add hello.txt`.

---

## 4.5 Save a snapshot: `git commit`

```bash
git commit -m "Add README and hello file"
```

```
[main (root-commit) 3f2a1b7] Add README and hello file
 2 files changed, 2 insertions(+)
```

- `-m` gives the message inline. Without `-m`, Git opens your editor for a longer message.
- `3f2a1b7` is the short hash (ID) of your commit.

### Writing good commit messages

A commit message is a note to your future self and your teammates.

```
Short summary in imperative mood, max ~50 chars

Optional body after a blank line. Explain WHAT changed and WHY,
not how (the code shows how). Wrap at about 72 characters.
```

| ❌ Bad | ✅ Good |
|---|---|
| `fixed stuff` | `Fix crash when username is empty` |
| `update` | `Update nginx timeout to 60s for slow uploads` |
| `asdf` | `Add backup script for PostgreSQL` |

Rule of thumb: the summary should complete the sentence **"If applied, this commit will… ___"**.

### Shortcut: stage tracked files and commit in one go

```bash
git commit -am "Update hello text"
```

`-a` stages all **modified tracked** files automatically. ⚠️ It does **not** include brand-new (untracked) files.

---

## 4.6 Look at history: `git log`

Make a couple more commits first:

```bash
echo "Second line" >> hello.txt
git add hello.txt
git commit -m "Add second line to hello"

echo "Some notes" > notes.txt
git add notes.txt
git commit -m "Add notes file"
```

Now explore:

```bash
git log                       # full details (press q to exit)
git log --oneline             # one line per commit
git log --oneline --graph --all --decorate   # visual graph (or your "git lg" alias)
git log -3                    # last 3 commits
git log --stat                # which files changed in each commit
git log -p hello.txt          # full changes to one file over time
git log --author="Your Name"  # commits by one person
git log --since="2 weeks ago" # recent commits
git log --grep="README"       # commits whose message mentions README
```

### See one commit in detail

```bash
git show              # the latest commit
git show 3f2a1b7      # a specific commit (use your own hash)
git show HEAD~1       # the commit before the latest (HEAD~2 = two before, etc.)
```

### Who wrote each line? `git blame`

```bash
git blame hello.txt
```

Shows the commit, author and date for every line. Great for "why is this line here?" (despite the name, it's not about blaming people).

---

## 4.7 See what changed: `git diff`

Edit a file but don't stage it:

```bash
echo "Third line" >> hello.txt
```

| Command | Compares |
|---|---|
| `git diff` | working directory vs staging area (**unstaged** changes) |
| `git diff --staged` | staging area vs last commit (**what will be committed**) |
| `git diff HEAD` | working directory vs last commit (everything) |
| `git diff abc123 def456` | two commits |
| `git diff main feature` | two branches |
| `git diff --stat` | just a summary of files and line counts |

Reading diff output:

```diff
--- a/hello.txt
+++ b/hello.txt
@@ -1,2 +1,3 @@
 Hello Git
 Second line
+Third line
```

Lines with `+` were added, `-` removed, no sign = unchanged context.

---

## 4.8 Discard changes you don't want

```bash
git restore hello.txt       # throw away unstaged edits to hello.txt (back to last staged/committed version)
git restore .               # throw away ALL unstaged edits
```

⚠️ **This cannot be undone.** Uncommitted changes you discard are gone. If unsure, use `git stash` instead (Module 10).

---

## 4.9 Renaming, deleting and partial staging

```bash
git mv notes.txt docs.txt      # rename (Git records it as a rename)
git rm docs.txt                # delete file and stage the deletion
git rm --cached secret.txt     # stop tracking but KEEP the file on disk (useful with .gitignore)
git commit -m "Rename and remove notes"
```

**Partial staging** lets you commit only some lines of a file:

```bash
git add -p hello.txt
```

Git shows each "hunk" and asks `Stage this hunk [y,n,q,a,d,s,e,?]?`. Type `y` (yes), `n` (no), `s` (split into smaller pieces), `q` (quit). This is how professionals make clean, focused commits.

---

## 4.10 The daily loop (memorise this)

```
┌───────────────────────────────────────────────────┐
│ 1. Edit files                                     │
│ 2. git status          ← what changed?            │
│ 3. git diff            ← review the changes       │
│ 4. git add <files>     ← choose what to save      │
│ 5. git diff --staged   ← double-check             │
│ 6. git commit -m "..." ← save the snapshot        │
│ 7. (later) git push    ← share it (Module 07)     │
└───────────────────────────────────────────────────┘
```

---

## ✅ Checkpoint: You can now…

- [ ] Turn any folder into a repository with `git init`
- [ ] Explain untracked, modified, staged and committed
- [ ] Stage and unstage files, including part of a file
- [ ] Commit with a good message
- [ ] Browse history with `log`, `show` and `blame`
- [ ] Compare versions with `diff` and `diff --staged`
- [ ] Discard unwanted changes

## 🧪 Practice

1. In `git-practice`, create `shopping.txt` with 3 items. Commit it.
2. Add 2 items, remove 1. Run `git diff` and read it. Commit.
3. Edit `shopping.txt` and `hello.txt`, but commit **only** `shopping.txt`.
4. Use `git add -p` to commit only one of two changes in the same file.
5. Run `git log --oneline --graph` and `git blame shopping.txt`.
6. Make a change, then throw it away with `git restore`.

---

[⬅ Previous: First-Time Configuration](03-first-time-configuration.md) | [Course home](README.md) | [Next: .gitignore ➡](05-gitignore.md)
