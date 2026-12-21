# Module 13: Advanced Git

[⬅ Previous: GitHub Gist](12-github-gist.md) | [Course home](README.md) | [Next: GitHub Actions (CI/CD) ➡](14-github-actions-cicd.md)

**Level:** Expert · **Time:** 3 hours · **Hands-on:** yes

These are the tools that separate "uses Git" from "is the Git person on the team".

---

## 13.1 Interactive rebase: rewrite your local history

Before opening a PR, you often have messy commits like "wip", "fix", "fix again", "typo". Interactive rebase lets you clean them up.

```bash
git rebase -i HEAD~4        # edit the last 4 commits
# or: git rebase -i main    # everything on this branch since it left main
```

Your editor opens:

```
pick a1b2c3d Add login form
pick b2c3d4e wip
pick c3d4e5f fix typo
pick d4e5f6a Add password validation
```

Change the word at the start of each line:

| Command | Does |
|---|---|
| `pick` (p) | Keep the commit as is |
| `reword` (r) | Keep it but edit the message |
| `edit` (e) | Stop here so you can change the commit's content |
| `squash` (s) | Merge into the previous commit, combine messages |
| `fixup` (f) | Merge into the previous commit, **discard** this message |
| `drop` (d) | Delete the commit |
| (reorder lines) | Reorder commits |

Example:

```
pick a1b2c3d Add login form
fixup b2c3d4e wip
fixup c3d4e5f fix typo
pick d4e5f6a Add password validation
```

Save and close → two clean commits. Then `git push --force-with-lease` if the branch was already pushed (only your own feature branch!).

### Autosquash workflow (pro)

```bash
git commit --fixup a1b2c3d          # creates "fixup! Add login form"
git rebase -i --autosquash main     # automatically places and marks it as fixup
git config --global rebase.autoSquash true   # make it default
```

If anything goes wrong: `git rebase --abort`, or after the fact, `git reflog`.

---

## 13.2 Cherry-pick: copy specific commits

Take one commit from another branch and apply it to the current one, e.g. a bug fix that needs to go into a release branch too:

```bash
git switch release/2.3
git cherry-pick 9f8e7d6               # one commit
git cherry-pick a1b2c3d..d4e5f6a      # a range (excludes a1b2c3d itself)
git cherry-pick -x 9f8e7d6            # adds "(cherry picked from commit …)" to the message: good for traceability
git cherry-pick --abort               # if conflicts get messy
```

---

## 13.3 Tags and releases

**Tags** mark important points, usually versions (`v1.0.0`). Unlike branches, they don't move.

```bash
git tag                                   # list
git tag v1.0.0                            # lightweight tag (just a name)
git tag -a v1.0.0 -m "First stable release"   # annotated tag (author, date, message): use these for releases
git tag -a v0.9.0 9f8e7d6 -m "Beta"       # tag an older commit
git show v1.0.0

git push origin v1.0.0                    # tags are NOT pushed by default!
git push origin --tags                    # push all tags
git push --follow-tags                    # push commits + annotated tags that point to them

git tag -d v1.0.0                         # delete local
git push origin --delete v1.0.0           # delete remote
```

**Semantic Versioning (SemVer):** `MAJOR.MINOR.PATCH`

- **MAJOR** (2.0.0): breaking changes
- **MINOR** (1.4.0): new features, backward compatible
- **PATCH** (1.4.2): bug fixes

Create a GitHub Release from a tag: `gh release create v1.0.0 --generate-notes` (auto-writes notes from merged PRs).

---

## 13.4 git bisect: find the commit that broke things

Something worked in `v1.0.0` but is broken now, and there are 300 commits in between. `bisect` does a binary search: about 9 steps instead of 300.

```bash
git bisect start
git bisect bad                 # current commit is broken
git bisect good v1.0.0         # this one was fine
# Git checks out a commit in the middle. Test it, then tell Git:
git bisect good                # or: git bisect bad
# ...repeat until Git says: "a1b2c3d is the first bad commit"
git bisect reset               # go back to where you started
```

**Automate it** with any script that exits 0 for good and non-zero for bad:

```bash
git bisect start HEAD v1.0.0
git bisect run ./run-tests.sh
```

---

## 13.5 Worktrees: several branches checked out at once

Instead of stashing to switch branches, check out another branch in a **separate folder** sharing the same repo:

```bash
git worktree add ../myproject-hotfix hotfix/login     # existing branch
git worktree add -b feature/x ../myproject-x main     # new branch from main
git worktree list
cd ../myproject-hotfix   # work, commit, push as normal
git worktree remove ../myproject-hotfix
```

Great for reviewing a PR while your own work stays untouched, or running a long build on one branch while coding on another.

---

## 13.6 Submodules (and alternatives)

A **submodule** embeds another Git repo inside yours at a specific commit (e.g. shared Terraform modules, a theme).

```bash
git submodule add https://github.com/org/shared-lib.git libs/shared-lib
git commit -m "Add shared-lib submodule"

# Cloning a repo that has submodules:
git clone --recurse-submodules <url>
# or after a normal clone:
git submodule update --init --recursive

# Update submodule to its latest remote commit:
git submodule update --remote libs/shared-lib
git commit -am "Bump shared-lib"
```

Submodules are powerful but easy to get wrong (people forget `--recurse-submodules`). Alternatives: **git subtree** (copies the other repo's code in, with history), or a **package manager** (npm, pip, Go modules, Terraform registry), which is usually the better choice.

---

## 13.7 Hooks: run scripts automatically

Hooks are scripts in `.git/hooks/` that Git runs at certain moments.

| Hook | Runs | Typical use |
|---|---|---|
| `pre-commit` | Before a commit is created | Lint, format, block secrets |
| `commit-msg` | After you write the message | Enforce message format |
| `pre-push` | Before pushing | Run tests |
| `post-merge` | After a merge/pull | Reinstall dependencies |

Example: block commits containing "AWS_SECRET":

```bash
cat > .git/hooks/pre-commit << 'EOF'
#!/bin/sh
if git diff --cached | grep -q "AWS_SECRET"; then
  echo "❌ Commit blocked: possible secret detected."
  exit 1
fi
EOF
chmod +x .git/hooks/pre-commit
```

`.git/hooks` isn't committed, so to share hooks with the team:

- Put hooks in a committed folder and run `git config core.hooksPath .githooks`, or
- Use the **pre-commit** framework (https://pre-commit.com), the industry standard:

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v6.0.0   # check the project page for the latest version
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: detect-private-key
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.30.1   # check the project page for the latest version
    hooks:
      - id: gitleaks
```

```bash
pip install pre-commit
pre-commit install          # sets up the git hook
pre-commit run --all-files  # run on everything once
```

Run `pre-commit autoupdate` to bump the `rev:` versions to the newest releases.

Skip hooks in an emergency: `git commit --no-verify` (use sparingly).

---

## 13.8 Git LFS: large files

Git stores every version of every file forever. Committing 500 MB of videos makes every clone 500 MB+. **Git Large File Storage** stores big files on a separate server and keeps small pointers in Git.

```bash
git lfs install                      # once per machine (included with Git for Windows)
git lfs track "*.psd"
git lfs track "datasets/**"
git add .gitattributes               # tracking rules live here
git add design.psd
git commit -m "Add design file via LFS"
git push
git lfs ls-files                     # see LFS-managed files
```

GitHub limits: files over **100 MB** are rejected without LFS; LFS has storage/bandwidth quotas per account.

---

## 13.9 Signed commits (prove it's really you)

Anyone can set `user.email` to your email. **Signing** proves a commit came from you; GitHub shows a **Verified** badge.

The simplest method uses your **SSH key** (Git 2.34+):

```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
git config --global tag.gpgsign true
```

Then on GitHub: **Settings → SSH and GPG keys → New SSH key** → **Key type: Signing Key** → paste the same public key.

Commit and push; your commits show **Verified**. Check locally with `git log --show-signature` (needs an allowed-signers file for local verification; GitHub verifies regardless).

(GPG keys work too: `gpg --full-generate-key`, then `git config --global user.signingkey <KEYID>`; add the GPG public key on GitHub.)

---

## 13.10 Rewriting history at scale: git filter-repo

To remove a file from **all** history (huge file, leaked secret) or change author emails across a repo, use **git filter-repo** (the modern replacement for `filter-branch`):

```bash
pip install git-filter-repo

# Remove a file from all history
git filter-repo --invert-paths --path secrets.env

# Fix an old email in all commits
cat > mailmap.txt << 'EOF'
Correct Name <correct@example.com> <old-wrong@example.com>
EOF
git filter-repo --mailmap mailmap.txt
```

⚠️ This rewrites **every** commit hash. Coordinate with your team: everyone must re-clone. Then force-push all branches and tags. Run on a **fresh clone** (filter-repo insists on it for safety).

---

## 13.11 Power-user commands

```bash
git log -S "password"            # "pickaxe": commits that added/removed this text
git log -G "regex"               # commits whose diff matches a regex
git log --follow file.txt        # history across renames
git log main..feature            # commits in feature not in main
git shortlog -sn                 # commit counts per author
git grep "TODO"                  # fast search in tracked files
git grep "TODO" v1.0.0           # ...in an old version
git diff --word-diff             # word-level differences (great for docs)
git range-diff main@{1} main     # compare two versions of a rebased branch
git describe --tags              # e.g. v1.2.0-5-g3a4b5c6 (5 commits after v1.2.0)
git archive -o release.zip HEAD  # export the files (no .git) as a zip
git maintenance start            # schedule background optimisation for big repos
git sparse-checkout set src/api  # only check out part of a huge monorepo
```

### Git internals in 60 seconds

Everything in `.git/objects` is one of four object types, named by the hash of its content:

| Object | Stores |
|---|---|
| **blob** | File contents |
| **tree** | A folder: names → blobs/trees |
| **commit** | A tree + parent(s) + author + message |
| **tag** | An annotated tag pointing at a commit |

```bash
git cat-file -t HEAD           # type: commit
git cat-file -p HEAD           # the commit's raw content
git cat-file -p HEAD^{tree}    # the root folder listing
git rev-parse HEAD             # full hash of HEAD
```

Branches are just files in `.git/refs/heads/` containing a hash. That's why branching is instant.

---

## ✅ Checkpoint: You can now…

- [ ] Clean up a branch with interactive rebase (squash, fixup, reword, drop)
- [ ] Cherry-pick a fix onto a release branch
- [ ] Create, push and delete annotated tags; explain SemVer
- [ ] Find a breaking commit with `bisect` (manual and automated)
- [ ] Use worktrees, submodules, hooks (pre-commit) and LFS
- [ ] Sign commits with an SSH key
- [ ] Remove a file from all history with `filter-repo`

## 🧪 Practice

1. Make 5 messy commits on a branch; squash them into 2 clean ones with `rebase -i`.
2. Create annotated tags `v0.1.0` and `v0.2.0`, push them, and create a GitHub Release with `gh release create`.
3. Create 20 commits where one introduces the word "BUG" in a file; find it with `git bisect run` and a one-line script: `! grep -q BUG file.txt`.
4. Set up the pre-commit framework with `detect-private-key` and try to commit a fake private key.
5. Configure SSH commit signing and get the **Verified** badge on GitHub.

---

[⬅ Previous: GitHub Gist](12-github-gist.md) | [Course home](README.md) | [Next: GitHub Actions (CI/CD) ➡](14-github-actions-cicd.md)
