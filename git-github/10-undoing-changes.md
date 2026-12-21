# Module 10: Undoing Things Safely (Your Safety Net)

[⬅ Previous: Collaborating on GitHub](09-collaborating-on-github.md) | [Course home](README.md) | [Next: GitHub Desktop & VS Code ➡](11-github-desktop-and-vscode.md)

**Level:** Intermediate · **Time:** 1.5 hours · **Hands-on:** yes

---

## 10.1 The good news

Once something is **committed**, it is very hard to lose it in Git. Even "deleted" commits can usually be recovered for weeks (see `reflog` in 10.7). What you **can** lose is work that was **never committed**. So: **commit often**.

## 10.2 Pick the right undo: decision table

| Situation | Command | Rewrites history? |
|---|---|---|
| Throw away edits to a file (not staged) | `git restore <file>` | — (⚠️ edits lost) |
| Unstage a file (keep edits) | `git restore --staged <file>` | No |
| Fix the **last** commit's message or add a forgotten file | `git commit --amend` | Yes (last commit) |
| Undo last commit(s), **keep** the changes | `git reset --soft HEAD~1` | Yes |
| Undo last commit(s), keep changes **unstaged** | `git reset HEAD~1` (= `--mixed`) | Yes |
| Undo last commit(s) and **delete** the changes | `git reset --hard HEAD~1` | Yes (⚠️ destructive) |
| Undo a commit that's **already pushed/shared** | `git revert <hash>` | **No** (adds a new commit) |
| Put work aside temporarily | `git stash` | No |
| Get back a "lost" commit or branch | `git reflog` + `git reset`/`git branch` | — |
| Restore a file to how it was in an old commit | `git restore --source <hash> <file>` | No |

**Rule:** if the commit is **already pushed** to a shared branch → use **`revert`**. If it's only **local** → `reset`/`amend` are fine.

---

## 10.3 `git commit --amend`: fix the last commit

```bash
# Typo in the message
git commit --amend -m "Correct message"

# Forgot a file
git add forgotten.txt
git commit --amend --no-edit     # keep the same message
```

⚠️ Amend creates a **new** commit (new hash). If you already pushed, you'd need `git push --force-with-lease`, which is OK on your own feature branch but never on shared `main`.

---

## 10.4 `git reset`: move the branch pointer back

Picture three commits, with HEAD at C:

```
A ── B ── C   ◀ main ◀ HEAD
```

`git reset <mode> HEAD~1` moves `main` back to B. The **mode** decides what happens to C's changes:

| Mode | Commit history | Staging area | Your files | Use when |
|---|---|---|---|---|
| `--soft` | Back to B | C's changes **staged** | unchanged | "I want to redo the commit (e.g. combine with another)" |
| `--mixed` (default) | Back to B | cleared | C's changes **still in files** | "Uncommit and let me re-pick what to stage" |
| `--hard` | Back to B | cleared | **C's changes deleted** | "Throw it all away" ⚠️ |

```bash
git reset --soft HEAD~1      # uncommit last commit, keep it staged
git reset HEAD~3             # uncommit last 3 commits, keep changes in files
git reset --hard HEAD~1      # destroy last commit and its changes
git reset --hard origin/main # make my branch exactly match GitHub (discard local commits AND edits)
```

`HEAD~1` = one commit before HEAD; `HEAD~3` = three before. You can also use a hash: `git reset --soft a1b2c3d`.

---

## 10.5 `git revert`: safely undo a pushed commit

`revert` makes a **new** commit that does the exact opposite of an old one. History is preserved, so it's safe on shared branches.

```bash
git log --oneline
# 9f8e7d6 Add broken feature   ← want to undo this
# 1a2b3c4 Fix footer

git revert 9f8e7d6           # opens editor with "Revert 'Add broken feature'"; save
git push
```

```bash
git revert --no-edit HEAD          # revert the latest commit, default message
git revert HEAD~3..HEAD            # revert the last 3 commits (one revert commit each)
git revert -m 1 <merge-hash>       # revert a merge commit (keep parent 1 = main)
```

💡 On GitHub, every merged PR has a **Revert** button that creates a revert PR for you. Great for rolling back a bad deployment quickly.

---

## 10.6 `git stash`: put work aside

You're halfway through something and need to switch branches for an urgent fix:

```bash
git stash                          # save uncommitted changes and clean the working directory
git stash push -m "half-done login form"   # with a description
git stash -u                       # include untracked (new) files too

git switch hotfix
# ...fix, commit, push...
git switch feature/login

git stash list                     # stash@{0}: On feature/login: half-done login form
git stash pop                      # re-apply the latest stash and delete it from the list
git stash apply stash@{1}          # re-apply a specific one but keep it in the list
git stash show -p stash@{0}        # see what's in it
git stash drop stash@{0}           # delete one
git stash clear                    # delete all ⚠️
git stash branch new-branch        # create a branch from a stash (if pop would conflict)
```

---

## 10.7 `git reflog`: the time machine

Git records **every** movement of HEAD (commits, resets, checkouts, rebases) in the **reflog**, kept for about 90 days by default.

**Scenario:** you ran `git reset --hard HEAD~2` and realise you needed those commits.

```bash
git reflog
```

```
3c4d5e6 HEAD@{0}: reset: moving to HEAD~2
9f8e7d6 HEAD@{1}: commit: Add payment form     ← the one I want
7a6b5c4 HEAD@{2}: commit: Add cart page
3c4d5e6 HEAD@{3}: commit: Add product list
```

```bash
git reset --hard 9f8e7d6          # put the branch back where it was
# or, more cautiously, create a rescue branch:
git branch rescue 9f8e7d6
```

**Recover a deleted branch:**

```bash
git branch -D feature-x           # oops
git reflog | grep feature-x       # find the last commit on it (Windows: findstr)
git branch feature-x <hash>       # it's back
```

⚠️ The reflog is **local only**. It doesn't exist on GitHub or in a fresh clone.

---

## 10.8 Restore files from the past

```bash
git restore --source HEAD~5 config.yaml      # config.yaml as it was 5 commits ago
git restore --source a1b2c3d -- src/          # a whole folder from a specific commit
git show a1b2c3d:config.yaml                 # just print an old version without changing anything
```

### Look at an old commit without changing anything (detached HEAD)

```bash
git switch --detach a1b2c3d      # (old style: git checkout a1b2c3d)
# look around, run the app...
git switch main                   # come back
```

"Detached HEAD" just means you're not on a branch. If you make commits there and want to keep them: `git switch -c new-branch`.

---

## 10.9 Undo cheat sheet by "oops" moment

| Oops | Fix |
|---|---|
| "I edited a file and want the original back" | `git restore file` |
| "I staged the wrong file" | `git restore --staged file` |
| "Typo in my last commit message" | `git commit --amend -m "..."` |
| "Committed to `main` instead of a branch" (not pushed) | `git branch feature` → `git reset --hard HEAD~1` → `git switch feature` |
| "Committed a secret" (not pushed) | Remove it, `git commit --amend` (or `reset`), **rotate the secret anyway** |
| "Pushed a bad commit to `main`" | `git revert <hash>` → push |
| "I ran `reset --hard` and lost commits" | `git reflog` → `git reset --hard <hash>` |
| "Merge went badly, mid-conflict" | `git merge --abort` |
| "Rebase went badly" | `git rebase --abort`, or after finishing: `git reflog` → reset to before |
| "My local branch is a mess, I want GitHub's version" | `git fetch` → `git reset --hard origin/main` |

---

## ✅ Checkpoint: You can now…

- [ ] Choose between `restore`, `reset`, `revert` and `amend`
- [ ] Explain `--soft`, `--mixed` and `--hard`
- [ ] Safely undo a pushed commit with `revert`
- [ ] Use `stash` to switch tasks
- [ ] Recover "lost" commits and branches with `reflog`

## 🧪 Practice

1. Make a commit with a typo in the message; fix it with `--amend`.
2. Make 3 commits, then `git reset --soft HEAD~3` and re-commit them as one.
3. Make a commit, `git reset --hard HEAD~1`, then recover it with `reflog`.
4. Push a commit, then undo it with `git revert` and push again.
5. Start editing a file, `git stash`, switch branches, come back, `git stash pop`.
6. Commit to `main` by mistake, then move that commit to a new branch using the table above.

---

[⬅ Previous: Collaborating on GitHub](09-collaborating-on-github.md) | [Course home](README.md) | [Next: GitHub Desktop & VS Code ➡](11-github-desktop-and-vscode.md)
