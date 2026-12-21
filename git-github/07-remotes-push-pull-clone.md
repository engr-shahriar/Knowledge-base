# Module 07: Remotes: Push, Pull, Fetch & Clone

[⬅ Previous: GitHub Account & Authentication](06-github-account-and-authentication.md) | [Course home](README.md) | [Next: Branching & Merging ➡](08-branching-and-merging.md)

**Level:** Intermediate · **Time:** 1–1.5 hours · **Hands-on:** yes

---

## 7.1 What is a remote?

A **remote** is another copy of your repository, usually on GitHub. Your local repo keeps a **nickname** and **URL** for it. By convention the main remote is called **`origin`**.

```
 Your laptop (local repo)                 GitHub (remote "origin")
 ┌──────────────────────┐   git push    ┌──────────────────────┐
 │  main: A─B─C─D       │ ────────────▶ │  main: A─B─C─D       │
 │                      │ ◀──────────── │                      │
 └──────────────────────┘ git fetch/pull└──────────────────────┘
```

Two ways to start:

- **Scenario 1:** you already have a local repo → create an empty repo on GitHub → connect and push (7.2).
- **Scenario 2:** the repo already exists on GitHub → **clone** it (7.4).

---

## 7.2 Scenario 1: Push an existing local repo to GitHub

### Step 1: Create an empty repo on GitHub

**Web:** GitHub → **+** (top right) → **New repository** → name `git-practice` → Public or Private → ⚠️ **do NOT** tick "Add a README", ".gitignore" or "license" (your local repo already has history; adding files here causes a conflict on first push) → **Create repository**.

**CLI alternative (one command does it all):**

```bash
cd git-practice
gh repo create git-practice --private --source=. --remote=origin --push
```

### Step 2: Connect and push (if you used the website)

GitHub shows you these commands. Run them inside your repo:

```bash
git remote add origin https://github.com/<your-username>/git-practice.git
#   or SSH:  git remote add origin git@github.com:<your-username>/git-practice.git

git branch -M main          # make sure your branch is called main
git push -u origin main
```

- `git remote add origin <url>`: save the remote under the name `origin`.
- `git push -u origin main`: upload branch `main` to `origin`, and `-u` (`--set-upstream`) links your local `main` to `origin/main`. After this, plain `git push` and `git pull` know where to go.

Refresh the GitHub page: your files and commits are there. 🎉

### Same thing on Windows PowerShell

The commands are identical. If you're asked to sign in, the Git Credential Manager browser window appears (Module 06).

---

## 7.3 Daily push

```bash
# edit, add, commit as usual…
git add .
git commit -m "Describe change"
git push
```

### What `git status` tells you about the remote

```
Your branch is ahead of 'origin/main' by 2 commits.     ← you have commits to push
Your branch is behind 'origin/main' by 3 commits.       ← others pushed; you should pull
Your branch and 'origin/main' have diverged…            ← both; pull (rebase) then push
Your branch is up to date with 'origin/main'.           ← all synced
```

⚠️ `status` only knows what the remote looked like the last time you **fetched**. Run `git fetch` first for fresh information.

---

## 7.4 Scenario 2: Clone an existing repo

```bash
git clone https://github.com/<owner>/<repo>.git
git clone git@github.com:<owner>/<repo>.git              # via SSH
git clone https://github.com/<owner>/<repo>.git my-folder   # into a custom folder name
gh repo clone <owner>/<repo>                               # via GitHub CLI
```

Cloning gives you:

- every file, every commit, every branch's history
- a remote called `origin` already configured
- local `main` already tracking `origin/main`

### Clone options for big repos (DevOps tricks)

```bash
git clone --depth 1 <url>                 # shallow: only the latest commit (fast CI builds)
git clone --branch v2.0 <url>             # a specific branch or tag
git clone --filter=blob:none <url>        # partial clone: download file contents only when needed
git clone --recurse-submodules <url>      # also clone submodules (Module 13)
```

---

## 7.5 Getting others' changes: fetch vs pull

| Command | What it does | Safe? |
|---|---|---|
| `git fetch` | Downloads new commits from the remote into `origin/main` etc. **Does not change your files.** | ✅ Always safe |
| `git pull` | `fetch` **plus** integrate (merge or rebase) into your current branch | Changes your branch |

```bash
git fetch                      # update your knowledge of the remote
git log --oneline main..origin/main   # what's new on the remote that I don't have
git diff main origin/main      # see the actual changes
git pull                       # bring them in
```

### Merge vs rebase when pulling

Suppose you and a teammate both committed since your last pull:

```
          C ── D        (your local main)
         /
A ── B ──
         \
          E ── F        (origin/main, your teammate's work)
```

**`git pull` with merge** (`pull.rebase false`) creates an extra "merge commit" M:

```
A ── B ── C ── D ── M
      \            /
       E ──── F ──
```

**`git pull --rebase`** (`pull.rebase true`, recommended in Module 03) replays your commits on top, keeping history a straight line:

```
A ── B ── E ── F ── C' ── D'
```

```bash
git pull --rebase        # one time
git config --global pull.rebase true   # always (you probably did this in Module 03)
```

If a pull reports a conflict, see [Module 08](08-branching-and-merging.md#85-merge-conflicts-dont-panic).

---

## 7.6 Push rejected? (the #1 beginner error)

```
! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'github.com:user/repo.git'
hint: Updates were rejected because the remote contains work that you do not have locally.
```

Meaning: someone (maybe you, from another computer or the GitHub website) pushed commits you don't have. Git refuses to throw them away.

**Fix:**

```bash
git pull --rebase
git push
```

⚠️ **Never "fix" this with `git push --force`** on a shared branch: it deletes other people's commits from GitHub. If you truly must overwrite your **own** branch (e.g. after rebasing it), use the safer variant:

```bash
git push --force-with-lease
```

It refuses if someone else pushed in the meantime.

### "refusing to merge unrelated histories"

Happens when you created a README on GitHub **and** have a separate local repo. Fix once:

```bash
git pull --no-rebase origin main --allow-unrelated-histories
# resolve any conflicts, commit, then
git push -u origin main
```

---

## 7.7 Managing remotes

```bash
git remote -v                                   # list remotes with URLs
git remote add upstream https://github.com/original/repo.git   # add another remote
git remote rename origin github                 # rename
git remote set-url origin <new-url>             # change URL (e.g. repo renamed, HTTPS→SSH)
git remote remove upstream                      # remove (alias: rm)
git remote show origin                          # detailed info: branches, tracking
git remote prune origin                         # delete local refs to branches deleted on remote
```

### Pushing to two places at once (e.g. GitHub + GitLab backup)

```bash
git remote set-url --add --push origin https://github.com/user/repo.git
git remote set-url --add --push origin https://gitlab.com/user/repo.git
git push      # now goes to both
```

---

## 7.8 Remote branches and tracking

```bash
git branch -r          # remote-tracking branches (origin/main, origin/dev…)
git branch -a          # local + remote
git branch -vv         # which remote branch each local branch tracks, and ahead/behind counts
git switch dev         # if origin/dev exists, Git creates local dev tracking it automatically
git push -u origin feature-x       # publish a new local branch
git push origin --delete feature-x # delete a branch on GitHub
```

---

## 7.9 The everyday team loop

```bash
git switch main
git pull                      # 1. start from the latest code
git switch -c fix-typo        # 2. make a branch (Module 08)
# …edit…
git add .
git commit -m "Fix typo in installation guide"   # 3. commit
git push -u origin fix-typo   # 4. push the branch
# 5. open a Pull Request on GitHub (Module 09)
```

---

## ✅ Checkpoint: You can now…

- [ ] Create a repo on GitHub (web and `gh`) and push an existing local repo to it
- [ ] Clone a repo over HTTPS and SSH
- [ ] Explain the difference between `fetch` and `pull`, and merge vs rebase pulls
- [ ] Fix a rejected push safely
- [ ] Add, rename, change and remove remotes

## 🧪 Practice

1. Push your `git-practice` repo to a new private GitHub repo.
2. On GitHub's website, edit `README.md` and commit there. Locally run `git fetch`, `git status`, then `git pull`.
3. Make a local commit **and** another web edit, then try `git push` (it's rejected). Fix it with `git pull --rebase` and push.
4. Clone your repo into a second folder (`git clone <url> practice-copy`). Commit in one, push, pull in the other.
5. Switch your remote from HTTPS to SSH (or vice versa) and push again.

---

[⬅ Previous: GitHub Account & Authentication](06-github-account-and-authentication.md) | [Course home](README.md) | [Next: Branching & Merging ➡](08-branching-and-merging.md)
