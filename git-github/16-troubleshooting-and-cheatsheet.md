# Module 16: Troubleshooting ও Cheat Sheet

[⬅ পূর্ববর্তী: Professional Workflow](15-workflows-and-best-practices.md) | [Course home](README.md) | [পরবর্তী: GitHub Repository Tour ➡](17-github-repository-tour.md)

**Level:** সব level · কাজ করার সময় এই page খোলা রাখুন।

---

## অংশ A: সবচেয়ে সাধারণ ২৫টি error ও তার সমাধান

### Setup ও identity

**1. `Author identity unknown ... Please tell me who you are`**
আপনি name/email set করেননি (Module 03):
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

**2. `'git' is not recognized as an internal or external command` (Windows) / `git: command not found` (Linux)**
Git install নেই বা PATH-এ নেই। আবার install করুন (Module 02) এবং terminal **আবার খুলুন**।

**3. GitHub-এ commit-এ ভুল name/email দেখাচ্ছে**
কোন config জিতছে খুঁজুন: `git config --list --show-origin | grep user`। সঠিক মান set করে ভবিষ্যতের commit ঠিক করুন (repo-তে কোনো **local** override আছে কিনা দেখুন)। শেষ commit ঠিক করতে: `git commit --amend --reset-author --no-edit`।

### Authentication

**4. `remote: Support for password authentication was removed`**
আপনার password-এর বদলে token, Credential Manager বা SSH ব্যবহার করুন (Module 06)।

**5. `Permission denied (publickey)`**
SSH key set up হয়নি বা load হয়নি:
```bash
ssh -T git@github.com            # test
ssh-add -l                       # agent-এ কোনো key load আছে?
ssh-add ~/.ssh/id_ed25519        # load করুন
ssh -vT git@github.com           # বিস্তারিত: কোন key চেষ্টা হচ্ছে দেখায়
```
নিশ্চিত হোন **public** key GitHub-এ আছে (Settings → SSH and GPG keys)।

**6. `remote: Repository not found` / `403 Forbidden`**
ভুল URL, এমন private repo যেখানে আপনার access নেই, অথবা আপনি অন্য account-এ logged in। `git remote -v` দেখুন, GitHub-এ access দেখুন, save করা credential মুছে (Module 03, অংশ 3.6) আবার log in করুন।

**7. `ssh: connect to host github.com port 22: Connection timed out`**
Firewall port 22 block করছে। Port 443-এ SSH ব্যবহার করুন (Module 06, অংশ 6.5) অথবা HTTPS-এ যান।

**8. `SSL certificate problem: unable to get local issuer certificate` (company network)**
আপনার company HTTPS মাঝপথে পরীক্ষা করে। Windows-এ: `git config --global http.sslBackend schannel` (Windows certificate store ব্যবহার করে)। অন্য জায়গায়, IT-এর কাছ থেকে company CA file চেয়ে নিন: `git config --global http.sslCAInfo /path/to/company-ca.pem`। ⚠️ **কখনো** `http.sslVerify false` set করবেন না।

### Push ও pull

**9. `! [rejected] main -> main (fetch first)` / `(non-fast-forward)`**
Remote-এ এমন commit আছে যা আপনার নেই: `git pull --rebase` তারপর `git push` (Module 07)।

**10. `fatal: refusing to merge unrelated histories`**
`git pull --no-rebase origin main --allow-unrelated-histories`, সমাধান করুন, commit, push।

**11. `fatal: The current branch X has no upstream branch`**
`git push -u origin X` (অথবা একবার `push.autoSetupRemote true` set করুন)।

**12. `error: src refspec main does not match any`**
এখনো কোনো commit নেই, অথবা আপনার branch-এর নাম ভিন্ন (যেমন `master`)। `git branch` দেখুন; কিছু commit করুন বা `git branch -M main`।

**13. `You have divergent branches and need to specify how to reconcile them`**
একবার একটি default বেছে নিন: `git config --global pull.rebase true`।

**14. `remote: error: File X is 120.00 MB; this exceeds GitHub's file size limit of 100.00 MB`**
Commit(গুলো) থেকে এটি সরান (`git rm --cached X`, `git commit --amend`; পুরনো commit-এ থাকলে `git filter-repo` ব্যবহার করুন), `.gitignore`-এ যোগ করুন বা Git LFS ব্যবহার করুন (Module 13)।

**15. `remote: error: GH013: Repository rule violations found` / push protection একটি secret আটকেছে**
একটি branch rule বা secret scanning push আটকেছে। একটি branch-এ push করে PR খুলুন, অথবা আপনার commit থেকে secret সরান (এবং rotate করুন)।

### Local অবস্থা

**16. `error: Your local changes to the following files would be overwritten by merge/checkout`**
সেগুলো commit করুন, অথবা `git stash`, কাজটি করুন, তারপর `git stash pop`।

**17. `CONFLICT (content): Merge conflict in <file>`**
File edit করে `<<<<<<<`, `=======`, `>>>>>>>` মুছুন, তারপর `git add <file>` ও `git commit` (বা `git rebase --continue`)। অথবা `git merge --abort` (Module 08)।

**18. `You are in 'detached HEAD' state`**
আপনি একটি branch নয়, একটি commit/tag checkout করেছেন। এখানে করা কাজ রাখতে: `git switch -c new-branch`। নইলে: `git switch main`।

**19. `git commit` / `git merge`-এর পর অদ্ভুত একটি editor-এ আটকে গেছেন**
ওটা Vim। `Esc` চাপুন, `:wq` টাইপ করে Enter (save করে বের হওয়া), অথবা `:q!` (বাতিল)। তারপর একটি সহজ editor set করুন (Module 03)।

**20. `git log`/`git diff`-এর পর `(END)` বা `:` prompt-এ আটকে গেছেন**
ওটা pager। `q` চাপুন।

**21. `fatal: not a git repository (or any of the parent directories)`**
আপনি repo folder-এর ভেতরে নেই। `cd` দিয়ে ঢুকুন, অথবা `git init` / `git clone` চালান।

**22. `fatal: detected dubious ownership in repository`**
Folder-টি অন্য user-এর (server, shared drive, WSL-এ সাধারণ)। বিশ্বাস করলে: `git config --global --add safe.directory <path>`।

**23. `.gitignore` কাজ করছে না**
File-টি আগেই track হচ্ছে। `git rm --cached <file>` করে commit করুন (Module 05)। `git check-ignore -v <file>` দিয়ে debug করুন।

**24. `warning: LF will be replaced by CRLF` / প্রতিটি লাইন বদলানো দেখাচ্ছে**
Line-ending অমিল। `core.autocrlf` set করুন (Module 03) এবং একটি `.gitattributes` যোগ করুন (Module 05)।

**25. `fatal: Unable to create '.../.git/index.lock': File exists`**
আগের একটি Git command crash করেছে বা এখনো চলছে। নিশ্চিত হোন কোনো Git process/GUI চলছে না, তারপর lock মুছুন: `rm .git/index.lock` (PowerShell: `Remove-Item .git\index.lock`)।

---

## অংশ B: Cheat sheet

### Setup

```bash
git config --global user.name "Name"          # identity set
git config --global user.email "me@x.com"
git config --global --unset user.email        # একটি setting remove
git config --list --show-origin               # সব setting + উৎস file
git config --global init.defaultBranch main
git config --global pull.rebase true
git config --global core.autocrlf true        # Windows  (Linux/macOS: input)
```

### তৈরি ও clone

```bash
git init                                      # বর্তমান folder-এ নতুন repo
git clone <url> [folder]                      # একটি remote repo copy
gh repo create <name> --private --source=. --push   # local থেকে GitHub-এ তৈরি
```

### প্রতিদিনের loop

```bash
git status                                    # কী হচ্ছে?
git diff                                      # unstaged পরিবর্তন
git diff --staged                             # staged পরিবর্তন
git add <file> | . | -p                       # stage
git restore --staged <file>                   # unstage
git restore <file>                            # edit বাতিল ⚠️
git commit -m "msg"                           # commit
git commit --amend                            # শেষ commit ঠিক করা
git log --oneline --graph --all               # history
git show <hash>                               # একটি commit
git blame <file>                              # প্রতিটি লাইন কে বদলেছে
```

### Branch

```bash
git branch                                    # তালিকা
git switch -c <branch>                        # তৈরি + বদল
git switch <branch>                           # বদল
git branch -d <branch>                        # delete (merged)
git branch -D <branch>                        # জোর করে delete
git merge <branch>                            # current-এ merge
git rebase main                               # current branch-কে main-এর উপর বসানো
git merge --abort | git rebase --abort        # বাতিল
```

### Remote

```bash
git remote -v                                 # তালিকা
git remote add origin <url>                   # যোগ
git remote set-url origin <url>               # বদল
git remote remove <name>                      # remove
git fetch                                     # download, file বদলায় না
git pull                                      # fetch + integrate
git push -u origin <branch>                   # একটি branch-এর প্রথম push
git push                                      # push
git push --force-with-lease                   # নিরাপদ force push (শুধু নিজের branch)
git push origin --delete <branch>             # remote branch delete
```

### Undo

```bash
git reset --soft HEAD~1                       # uncommit, staged রাখুন
git reset HEAD~1                              # uncommit, file-এ রাখুন
git reset --hard HEAD~1                       # uncommit + বাতিল ⚠️
git revert <hash>                             # push করা commit নিরাপদে undo
git stash / git stash pop                     # কাজ সরিয়ে রাখা / ফেরত আনা
git reflog                                    # হারানো commit খোঁজা
```

### Ignore

```bash
git check-ignore -v <file>                    # কেন ignore হচ্ছে?
git rm --cached <file>                        # tracking বন্ধ, file রাখুন
git config --global core.excludesFile ~/.gitignore_global
git clean -n  then  git clean -fd             # untracked file মুছুন ⚠️
```

### Tag ও release

```bash
git tag -a v1.0.0 -m "msg"                    # annotated tag
git push origin --tags                        # tag push
gh release create v1.0.0 --generate-notes     # GitHub release
```

### Advanced

```bash
git rebase -i HEAD~5                          # commit পরিষ্কার
git cherry-pick <hash>                        # একটি commit copy
git bisect start / good / bad / reset         # খারাপ commit খোঁজা
git worktree add ../dir <branch>              # দ্বিতীয় working folder
git log -S "text"                             # text কখন এসেছে খোঁজা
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

## অংশ C: এরপর কোথায় যাবেন

- **Pro Git** বই (free, official): https://git-scm.com/book
- **GitHub Docs:** https://docs.github.com
- **GitHub Skills** (GitHub-এর ভেতরে free interactive course): https://skills.github.com
- **Learn Git Branching** (visual game): https://learngitbranching.js.org
- **Oh Shit, Git!?!** (সহজ ভাষায় সমাধান): https://ohshitgit.com
- **GitHub Actions docs:** https://docs.github.com/actions
- Certification: **GitHub Foundations**, **GitHub Actions**, **GitHub Administration** (https://resources.github.com/learn/certifications/)

🎓 **অভিনন্দন!** প্রতিটি practice exercise করে থাকলে আপনি এখন বেশিরভাগ কর্মরত developer-এর চেয়ে বেশি Git জানেন। প্রতিদিন এটি ব্যবহার করতে থাকুন, আর দরকার হলেই এই cheat sheet-এ ফিরে আসুন।

এরপর **Level 4**-এ GitHub-এর প্রতিটি feature বিস্তারিত দেখুন: [Module 17: GitHub Repository Tour](17-github-repository-tour.md) থেকে শুরু করুন।

---

[⬅ পূর্ববর্তী: Professional Workflow](15-workflows-and-best-practices.md) | [Course home](README.md) | [পরবর্তী: GitHub Repository Tour ➡](17-github-repository-tour.md)
