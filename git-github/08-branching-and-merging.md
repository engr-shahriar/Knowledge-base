# Module 08: Branching & Merging

[⬅ Previous: Remotes](07-remotes-push-pull-clone.md) | [Course home](README.md) | [Next: Collaborating on GitHub ➡](09-collaborating-on-github.md)

**Level:** Intermediate · **Time:** 1.5 hours · **Hands-on:** yes

---

## 8.1 What is a branch, really?

A **branch** is a parallel line of work. Analogy: you're writing a book (`main`). You want to try a different ending without ruining the good copy. You photocopy the manuscript (create a branch), experiment on the copy, and if you like it, merge the new ending back into the original.

Technically, a branch is just a **pointer** to a commit. That's why creating one is instant, even in a huge repo.

```
A ── B ── C          ◀ main
           \
            D ── E   ◀ feature   ◀ HEAD (you are here)
```

**Golden rule of team work:** `main` should always work. Every new feature, fix or experiment happens on its own branch.

---

## 8.2 Branch commands

```bash
git branch                     # list local branches (* = current)
git branch -a                  # include remote branches
git branch feature-login       # create (but stay where you are)
git switch feature-login       # move to it
git switch -c feature-login    # create AND move (most common)
git switch -                   # go back to the previous branch
git switch -c hotfix abc1234   # create a branch starting from a specific commit

git branch -m old-name new-name    # rename a branch
git branch -m new-name             # rename the current branch

git branch -d feature-login    # delete (only if already merged; safe)
git branch -D feature-login    # force delete (even if not merged; careful!)
git branch --merged            # branches already merged into current (safe to delete)
git branch --no-merged         # branches with unmerged work
```

💡 **`switch` vs `checkout`:** Older tutorials use `git checkout <branch>` and `git checkout -b <branch>`. They still work. `git switch` (for branches) and `git restore` (for files) were added in 2019 to split `checkout`'s two confusing jobs. Use the new ones.

### Branch naming conventions

Use lowercase, hyphens, and a type prefix:

```
feature/user-login
fix/null-pointer-on-checkout
hotfix/prod-db-timeout
chore/update-dependencies
docs/install-guide
release/2.4.0
```

Many teams add a ticket number: `feature/JIRA-142-user-login`.

### What happens to uncommitted changes when you switch?

Uncommitted changes **come with you** to the new branch if they don't clash. If they would be overwritten, Git refuses:

```
error: Your local changes to the following files would be overwritten by checkout
```

Options: commit them, or stash them (`git stash`, see [Module 10](10-undoing-changes.md#106-git-stash-put-work-aside)).

---

## 8.3 Merging

You finished work on `feature-login` and want it in `main`:

```bash
git switch main          # go to the branch that RECEIVES the changes
git pull                 # make sure it's up to date
git merge feature-login  # bring feature-login's commits in
git push
git branch -d feature-login   # tidy up
```

### Fast-forward merge

If `main` hasn't moved since you branched, Git simply slides the `main` pointer forward. No new commit:

```
Before:  A ── B          ◀ main
              \
               C ── D    ◀ feature

After:   A ── B ── C ── D   ◀ main, feature
```

### Three-way merge (merge commit)

If both branches have new commits, Git creates a **merge commit** with two parents:

```
Before:  A ── B ── E          ◀ main
              \
               C ── D         ◀ feature

After:   A ── B ── E ──── M   ◀ main
              \          /
               C ── D ──
```

### Merge options

```bash
git merge --no-ff feature   # always create a merge commit (keeps a visible "feature was here" bubble)
git merge --ff-only feature # only merge if fast-forward is possible, otherwise fail
git merge --squash feature  # combine all feature commits into ONE set of staged changes; then git commit
git merge --abort           # cancel a merge that's in progress (e.g. conflicts you don't want to deal with now)
```

---

## 8.4 Rebasing (an alternative to merging)

`rebase` moves your branch so it **starts from the latest** `main`, replaying your commits on top:

```
Before:  A ── B ── E      ◀ main
              \
               C ── D     ◀ feature

git switch feature
git rebase main

After:   A ── B ── E          ◀ main
                    \
                     C' ── D' ◀ feature
```

Then `git switch main && git merge feature` is a clean fast-forward. History is a straight line.

**Merge vs rebase: which one?**

| | Merge | Rebase |
|---|---|---|
| History | True record, with merge bubbles | Clean straight line |
| Rewrites commits? | No | Yes (new hashes: C', D') |
| Safe on shared branches? | ✅ Yes | ⚠️ Only on branches **nobody else** uses |

### ⚠️ The Golden Rule of Rebasing

> **Never rebase commits that you've pushed to a branch others are working on.**

Rebasing creates new commits; teammates who had the old ones will get a mess. Rebasing your **own** feature branch before opening a pull request is fine (then push with `git push --force-with-lease`).

---

## 8.5 Merge conflicts: don't panic

A **conflict** happens when two branches changed the **same lines** of the same file differently. Git can't guess which version is right, so it asks you.

### Create one on purpose (do this!)

```bash
cd git-practice
git switch main
echo "Colour: blue" > colour.txt
git add colour.txt && git commit -m "Add colour"

git switch -c red
echo "Colour: red" > colour.txt
git commit -am "Make it red"

git switch main
echo "Colour: green" > colour.txt
git commit -am "Make it green"

git merge red
```

```
Auto-merging colour.txt
CONFLICT (content): Merge conflict in colour.txt
Automatic merge failed; fix conflicts and then commit the result.
```

### Read the conflict

```bash
git status            # shows "both modified: colour.txt"
cat colour.txt
```

```
<<<<<<< HEAD
Colour: green
=======
Colour: red
>>>>>>> red
```

- Between `<<<<<<< HEAD` and `=======`: **your current branch's** version (main).
- Between `=======` and `>>>>>>> red`: the **incoming** branch's version.

### Resolve it

1. Open the file in an editor. Decide the final content: keep one, the other, or combine them. **Delete the three marker lines.**

   ```
   Colour: green and red
   ```

2. Mark it resolved and finish:

   ```bash
   git add colour.txt
   git commit            # Git pre-fills a merge message; save and close
   ```

### Shortcuts

```bash
git checkout --ours colour.txt     # take my (current branch) version for this file
git checkout --theirs colour.txt   # take the incoming version
git merge --abort                  # give up and go back to before the merge
git mergetool                      # open a visual merge tool
```

⚠️ During a **rebase**, "ours" and "theirs" are swapped (ours = the branch you're rebasing onto). During a rebase conflict: fix the file, `git add`, then `git rebase --continue` (or `git rebase --abort`).

💡 **VS Code** shows conflicts with clickable buttons: *Accept Current Change*, *Accept Incoming Change*, *Accept Both Changes*, plus a 3-way merge editor. It makes conflicts much less scary (Module 11).

### Avoiding conflicts

- Pull/rebase from `main` often (daily) so your branch never drifts far.
- Keep branches short-lived (days, not weeks).
- Make small, focused commits and PRs.
- Agree on code formatting tools so whitespace changes don't cause conflicts.

---

## 8.6 Seeing branches visually

```bash
git log --oneline --graph --all --decorate
```

```
*   8c1f2e3 (HEAD -> main) Merge branch 'red'
|\
| * 4b7a9d1 (red) Make it red
* | 2e6c5f0 Make it green
|/
* 1a3b5c7 Add colour
```

---

## ✅ Checkpoint: You can now…

- [ ] Create, switch, rename and delete branches
- [ ] Merge a branch (fast-forward and three-way)
- [ ] Rebase a feature branch onto main and explain the golden rule
- [ ] Create, read and resolve a merge conflict
- [ ] Abort a merge or rebase that went wrong

## 🧪 Practice

1. Do the colour conflict exercise above.
2. Create `feature/about-page`, make 3 commits, merge into main with `--no-ff`. Look at the graph.
3. Create `feature/contact`, make 2 commits. Meanwhile add a commit on main. Rebase `feature/contact` onto main, then fast-forward merge it.
4. Try `git merge --squash` on a branch with 3 commits and see that it becomes one commit.
5. Delete all merged branches with `git branch -d`.

---

[⬅ Previous: Remotes](07-remotes-push-pull-clone.md) | [Course home](README.md) | [Next: Collaborating on GitHub ➡](09-collaborating-on-github.md)
