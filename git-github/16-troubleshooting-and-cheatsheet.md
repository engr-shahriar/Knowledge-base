# Module 16: Troubleshooting & Cheat Sheet

[⬅ Previous: Professional Workflows](15-workflows-and-best-practices.md) | [Course home](README.md)

**Level:** All levels · Keep this page open while you work.

---

## Part A: The 25 most common errors and how to fix them

### Setup & identity

**1. `Author identity unknown ... Please tell me who you are`**
You haven't set your name/email (Module 03):
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

**2. `'git' is not recognized as an internal or external command` (Windows) / `git: command not found` (Linux)**
Git isn't installed or not on PATH. Reinstall (Module 02) and **reopen** the terminal.

**3. Commits show the wrong name/email on GitHub**
Find which config wins: `git config --list --show-origin | grep user`. Fix future commits by setting the right value (check for a **local** override in the repo). Fix the last commit: `git commit --amend --reset-author --no-edit`.

### Authentication

**4. `remote: Support for password authentication was removed`**
Use a token, Credential Manager or SSH instead of your password (Module 06).

**5. `Permission denied (publickey)`**
SSH key not set up or not loaded:
```bash
ssh -T git@github.com            # test
ssh-add -l                       # is a key loaded in the agent?
ssh-add ~/.ssh/id_ed25519        # load it
ssh -vT git@github.com           # verbose: shows which keys are tried
```
Make sure the **public** key is on GitHub (Settings → SSH and GPG keys).

**6. `remote: Repository not found` / `403 Forbidden`**
Wrong URL, a private repo you can't access, or you're logged in as a different account. Check `git remote -v`, check access on GitHub, clear saved credentials (Module 03, §3.6) and log in again.

**7. `ssh: connect to host github.com port 22: Connection timed out`**
Firewall blocks port 22. Use SSH over port 443 (Module 06 §6.5) or switch to HTTPS.

**8. `SSL certificate problem: unable to get local issuer certificate` (corporate networks)**
Your company intercepts HTTPS. On Windows: `git config --global http.sslBackend schannel` (uses the Windows certificate store). Elsewhere, ask IT for the company CA file: `git config --global http.sslCAInfo /path/to/company-ca.pem`. ⚠️ **Never** set `http.sslVerify false`.

### Pushing & pulling

**9. `! [rejected] main -> main (fetch first)` / `(non-fast-forward)`**
The remote has commits you don't have: `git pull --rebase` then `git push` (Module 07).

**10. `fatal: refusing to merge unrelated histories`**
`git pull --no-rebase origin main --allow-unrelated-histories`, resolve, commit, push.

**11. `fatal: The current branch X has no upstream branch`**
`git push -u origin X` (or set `push.autoSetupRemote true` once).

**12. `error: src refspec main does not match any`**
No commits yet, or your branch has a different name (e.g. `master`). Check `git branch`; commit something or `git branch -M main`.

**13. `You have divergent branches and need to specify how to reconcile them`**
Choose a default once: `git config --global pull.rebase true`.

**14. `remote: error: File X is 120.00 MB; this exceeds GitHub's file size limit of 100.00 MB`**
Remove it from the commit(s) (`git rm --cached X`, `git commit --amend`; if it's in older commits use `git filter-repo`), add to `.gitignore` or use Git LFS (Module 13).

**15. `remote: error: GH013: Repository rule violations found` / push protection blocked a secret**
A branch rule or secret scanning blocked the push. Push to a branch and open a PR, or remove the secret from your commits (and rotate it).

### Local state

**16. `error: Your local changes to the following files would be overwritten by merge/checkout`**
Commit them, or `git stash`, do the operation, then `git stash pop`.

**17. `CONFLICT (content): Merge conflict in <file>`**
Edit the file, remove `<<<<<<<`, `=======`, `>>>>>>>`, then `git add <file>` and `git commit` (or `git rebase --continue`). Or `git merge --abort` (Module 08).

**18. `You are in 'detached HEAD' state`**
You checked out a commit/tag, not a branch. To keep work done here: `git switch -c new-branch`. Otherwise: `git switch main`.

**19. Stuck in a strange editor after `git commit` / `git merge`**
That's Vim. Press `Esc`, type `:wq`, Enter (save and exit), or `:q!` (abort). Then set a friendlier editor (Module 03).

**20. Stuck in `(END)` or a `:` prompt after `git log`/`git diff`**
That's the pager. Press `q`.

**21. `fatal: not a git repository (or any of the parent directories)`**
You're not inside a repo folder. `cd` into it, or run `git init` / `git clone`.

**22. `fatal: detected dubious ownership in repository`**
The folder belongs to another user (common on servers, shared drives, WSL). If you trust it: `git config --global --add safe.directory <path>`.

**23. `.gitignore` isn't working**
The file is already tracked. `git rm --cached <file>` and commit (Module 05). Debug with `git check-ignore -v <file>`.

**24. `warning: LF will be replaced by CRLF` / every line shows as changed**
Line-ending mismatch. Set `core.autocrlf` (Module 03) and add a `.gitattributes` (Module 05).

**25. `fatal: Unable to create '.../.git/index.lock': File exists`**
A previous Git command crashed or is still running. Make sure no Git process/GUI is running, then delete the lock: `rm .git/index.lock` (PowerShell: `Remove-Item .git\index.lock`).

---

## Part B: Cheat sheet

### Setup

```bash
git config --global user.name "Name"          # set identity
git config --global user.email "me@x.com"
git config --global --unset user.email        # remove a setting
git config --list --show-origin               # all settings + source file
git config --global init.defaultBranch main
git config --global pull.rebase true
git config --global core.autocrlf true        # Windows  (Linux/macOS: input)
```

### Create & clone

```bash
git init                                      # new repo in current folder
git clone <url> [folder]                      # copy a remote repo
gh repo create <name> --private --source=. --push   # create on GitHub from local
```

### Daily loop

```bash
git status                                    # what's going on?
git diff                                      # unstaged changes
git diff --staged                             # staged changes
git add <file> | . | -p                       # stage
git restore --staged <file>                   # unstage
git restore <file>                            # discard edits ⚠️
git commit -m "msg"                           # commit
git commit --amend                            # fix last commit
git log --oneline --graph --all               # history
git show <hash>                               # one commit
git blame <file>                              # who changed each line
```

### Branches

```bash
git branch                                    # list
git switch -c <branch>                        # create + switch
git switch <branch>                           # switch
git branch -d <branch>                        # delete (merged)
git branch -D <branch>                        # force delete
git merge <branch>                            # merge into current
git rebase main                               # replay current branch on main
git merge --abort | git rebase --abort        # bail out
```

### Remotes

```bash
git remote -v                                 # list
git remote add origin <url>                   # add
git remote set-url origin <url>               # change
git remote remove <name>                      # remove
git fetch                                     # download, don't change files
git pull                                      # fetch + integrate
git push -u origin <branch>                   # first push of a branch
git push                                      # push
git push --force-with-lease                   # safe force push (own branches only)
git push origin --delete <branch>             # delete remote branch
```

### Undo

```bash
git reset --soft HEAD~1                       # uncommit, keep staged
git reset HEAD~1                              # uncommit, keep in files
git reset --hard HEAD~1                       # uncommit + discard ⚠️
git revert <hash>                             # undo a pushed commit safely
git stash / git stash pop                     # shelve / restore work
git reflog                                    # find lost commits
```

### Ignore

```bash
git check-ignore -v <file>                    # why is it ignored?
git rm --cached <file>                        # stop tracking, keep file
git config --global core.excludesFile ~/.gitignore_global
git clean -n  then  git clean -fd             # remove untracked files ⚠️
```

### Tags & releases

```bash
git tag -a v1.0.0 -m "msg"                    # annotated tag
git push origin --tags                        # push tags
gh release create v1.0.0 --generate-notes     # GitHub release
```

### Advanced

```bash
git rebase -i HEAD~5                          # clean up commits
git cherry-pick <hash>                        # copy a commit
git bisect start / good / bad / reset         # find a bad commit
git worktree add ../dir <branch>              # second working folder
git log -S "text"                             # find when text appeared
```

### GitHub CLI

```bash
gh auth login | status | logout
gh repo clone|create|fork|view
gh pr create|list|checkout|review|merge
gh issue create|list|close
gh gist create|list|view|edit|delete
gh run list|watch|view --log-failed
gh secret set <NAME>
```

---

## Part C: Where to go next

- **Pro Git** book (free, official): https://git-scm.com/book
- **GitHub Docs:** https://docs.github.com
- **GitHub Skills** (free interactive courses inside GitHub): https://skills.github.com
- **Learn Git Branching** (visual game): https://learngitbranching.js.org
- **Oh Shit, Git!?!** (plain-English fixes): https://ohshitgit.com
- **GitHub Actions docs:** https://docs.github.com/actions
- Certifications: **GitHub Foundations**, **GitHub Actions**, **GitHub Administration** (https://resources.github.com/learn/certifications/)

🎓 **Congratulations!** If you've done every practice exercise, you now know more Git than most working developers. Keep using it daily, and come back to this cheat sheet whenever you need it.

---

[⬅ Previous: Professional Workflows](15-workflows-and-best-practices.md) | [Course home](README.md)
