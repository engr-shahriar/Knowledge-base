# Module 13: Advanced Git

[⬅ পূর্ববর্তী: GitHub Gist](12-github-gist.md) | [Course home](README.md) | [পরবর্তী: GitHub Actions (CI/CD) ➡](14-github-actions-cicd.md)

**Level:** Expert · **সময়:** ৩ ঘণ্টা · **Hands-on:** হ্যাঁ

এই tool গুলোই "Git ব্যবহার করে" আর "team-এর Git বিশেষজ্ঞ"-এর মধ্যে পার্থক্য গড়ে দেয়।

---

## 13.1 Interactive rebase: আপনার local history নতুন করে লেখা

PR খোলার আগে প্রায়ই "wip", "fix", "fix again", "typo"-এর মতো এলোমেলো commit থাকে। Interactive rebase দিয়ে সেগুলো পরিষ্কার করা যায়।

```bash
git rebase -i HEAD~4        # শেষ ৪টি commit edit
# অথবা: git rebase -i main  # main থেকে বেরোনোর পর এই branch-এর সবকিছু
```

আপনার editor খোলে:

```
pick a1b2c3d Add login form
pick b2c3d4e wip
pick c3d4e5f fix typo
pick d4e5f6a Add password validation
```

প্রতিটি লাইনের শুরুর শব্দটি বদলান:

| Command | কাজ |
|---|---|
| `pick` (p) | Commit যেমন আছে রাখুন |
| `reword` (r) | রাখুন কিন্তু message edit করুন |
| `edit` (e) | এখানে থামুন যাতে commit-এর content বদলাতে পারেন |
| `squash` (s) | আগের commit-এর সাথে মেলান, message একত্র করুন |
| `fixup` (f) | আগের commit-এর সাথে মেলান, এই message **বাদ দিন** |
| `drop` (d) | Commit মুছে দিন |
| (লাইনের ক্রম বদল) | Commit-এর ক্রম বদল |

উদাহরণ:

```
pick a1b2c3d Add login form
fixup b2c3d4e wip
fixup c3d4e5f fix typo
pick d4e5f6a Add password validation
```

Save করে বন্ধ করুন → দুটি পরিষ্কার commit। Branch আগেই push হয়ে থাকলে তারপর `git push --force-with-lease` (শুধু নিজের feature branch-এ!)।

### Autosquash workflow (pro)

```bash
git commit --fixup a1b2c3d          # "fixup! Add login form" তৈরি করে
git rebase -i --autosquash main     # স্বয়ংক্রিয়ভাবে জায়গামতো বসিয়ে fixup চিহ্নিত করে
git config --global rebase.autoSquash true   # default বানান
```

কিছু ভুল হলে: `git rebase --abort`, অথবা পরে `git reflog`।

---

## 13.2 Cherry-pick: নির্দিষ্ট commit copy করা

অন্য branch থেকে একটি commit নিয়ে current-এ apply করুন, যেমন একটি bug fix যা একটি release branch-এও যেতে হবে:

```bash
git switch release/2.3
git cherry-pick 9f8e7d6               # একটি commit
git cherry-pick a1b2c3d..d4e5f6a      # একটি পরিসর (a1b2c3d নিজে বাদ)
git cherry-pick -x 9f8e7d6            # message-এ "(cherry picked from commit …)" যোগ করে: traceability-র জন্য ভালো
git cherry-pick --abort               # conflict জটিল হলে
```

---

## 13.3 Tag ও release

**Tag** গুরুত্বপূর্ণ বিন্দু চিহ্নিত করে, সাধারণত version (`v1.0.0`)। Branch-এর মতো tag সরে না।

```bash
git tag                                   # তালিকা
git tag v1.0.0                            # lightweight tag (শুধু একটি নাম)
git tag -a v1.0.0 -m "First stable release"   # annotated tag (author, তারিখ, message): release-এর জন্য এটিই ব্যবহার করুন
git tag -a v0.9.0 9f8e7d6 -m "Beta"       # একটি পুরনো commit tag করা
git show v1.0.0

git push origin v1.0.0                    # tag default-এ push হয় না!
git push origin --tags                    # সব tag push
git push --follow-tags                    # commit + তাদের দিকে নির্দেশ করা annotated tag push

git tag -d v1.0.0                         # local delete
git push origin --delete v1.0.0           # remote delete
```

**Semantic Versioning (SemVer):** `MAJOR.MINOR.PATCH`

- **MAJOR** (2.0.0): পুরনো সংস্করণের সাথে বেমানান (breaking) পরিবর্তন
- **MINOR** (1.4.0): নতুন feature, পুরনোর সাথে মানানসই
- **PATCH** (1.4.2): bug fix

একটি tag থেকে GitHub Release তৈরি: `gh release create v1.0.0 --generate-notes` (merge হওয়া PR থেকে স্বয়ংক্রিয়ভাবে note লেখে)।

---

## 13.4 git bisect: কোন commit জিনিস ভেঙেছে খুঁজে বের করা

`v1.0.0`-এ কিছু একটা কাজ করত কিন্তু এখন ভাঙা, আর মাঝে ৩০০টি commit। `bisect` binary search করে: ৩০০ ধাপের বদলে প্রায় ৯ ধাপ।

```bash
git bisect start
git bisect bad                 # বর্তমান commit ভাঙা
git bisect good v1.0.0         # এটি ঠিক ছিল
# Git মাঝখানের একটি commit checkout করে। Test করে Git-কে বলুন:
git bisect good                # অথবা: git bisect bad
# ...Git না বলা পর্যন্ত চালিয়ে যান: "a1b2c3d is the first bad commit"
git bisect reset               # যেখান থেকে শুরু করেছিলেন সেখানে ফিরুন
```

ভালোর জন্য 0 ও খারাপের জন্য non-zero দিয়ে exit করে এমন যেকোনো script দিয়ে **automate করুন**:

```bash
git bisect start HEAD v1.0.0
git bisect run ./run-tests.sh
```

---

## 13.5 Worktree: একসাথে কয়েকটি branch checkout

Branch বদলাতে stash না করে, একই repo share করা একটি **আলাদা folder**-এ আরেকটি branch checkout করুন:

```bash
git worktree add ../myproject-hotfix hotfix/login     # বিদ্যমান branch
git worktree add -b feature/x ../myproject-x main     # main থেকে নতুন branch
git worktree list
cd ../myproject-hotfix   # স্বাভাবিকভাবে কাজ, commit, push
git worktree remove ../myproject-hotfix
```

নিজের কাজ অক্ষত রেখে একটি PR review করতে, বা এক branch-এ লম্বা build চলাকালীন আরেকটিতে code করতে দারুণ।

---

## 13.6 Submodule (এবং বিকল্প)

একটি **submodule** আরেকটি Git repo-কে আপনার repo-র ভেতরে একটি নির্দিষ্ট commit-এ বসায় (যেমন shared Terraform module, একটি theme)।

```bash
git submodule add https://github.com/org/shared-lib.git libs/shared-lib
git commit -m "Add shared-lib submodule"

# Submodule আছে এমন repo clone করা:
git clone --recurse-submodules <url>
# অথবা সাধারণ clone-এর পর:
git submodule update --init --recursive

# Submodule-কে তার remote-এর সর্বশেষ commit-এ update:
git submodule update --remote libs/shared-lib
git commit -am "Bump shared-lib"
```

Submodule শক্তিশালী কিন্তু সহজেই ভুল হয় (মানুষ `--recurse-submodules` ভুলে যায়)। বিকল্প: **git subtree** (অন্য repo-র code history সহ ভেতরে copy করে), অথবা একটি **package manager** (npm, pip, Go modules, Terraform registry), যা সাধারণত ভালো পছন্দ।

---

## 13.7 Hook: স্বয়ংক্রিয়ভাবে script চালানো

Hook হলো `.git/hooks/`-এ রাখা script যা Git নির্দিষ্ট মুহূর্তে চালায়।

| Hook | কখন চলে | সাধারণ ব্যবহার |
|---|---|---|
| `pre-commit` | Commit তৈরির আগে | Lint, format, secret আটকানো |
| `commit-msg` | Message লেখার পর | Message format বাধ্যতামূলক করা |
| `pre-push` | Push-এর আগে | Test চালানো |
| `post-merge` | Merge/pull-এর পর | Dependency আবার install |

উদাহরণ: "AWS_SECRET" থাকা commit আটকানো:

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

`.git/hooks` commit হয় না, তাই team-এর সাথে hook share করতে:

- Hook একটি commit করা folder-এ রেখে `git config core.hooksPath .githooks` চালান, অথবা
- **pre-commit** framework (https://pre-commit.com) ব্যবহার করুন, যা industry standard:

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
pre-commit install          # git hook set up করে
pre-commit run --all-files  # একবার সবকিছুতে চালান
```

`rev:` version গুলো সর্বশেষ release-এ তুলতে `pre-commit autoupdate` চালান।

জরুরি অবস্থায় hook এড়াতে: `git commit --no-verify` (খুব কম ব্যবহার করুন)।

---

## 13.8 Git LFS: বড় file

Git প্রতিটি file-এর প্রতিটি version চিরকাল রাখে। ৫০০ MB video commit করলে প্রতিটি clone ৫০০ MB+ হয়। **Git Large File Storage** বড় file আলাদা server-এ রাখে এবং Git-এ ছোট pointer রাখে।

```bash
git lfs install                      # প্রতি মেশিনে একবার (Git for Windows-এর সাথেই আসে)
git lfs track "*.psd"
git lfs track "datasets/**"
git add .gitattributes               # tracking rule এখানে থাকে
git add design.psd
git commit -m "Add design file via LFS"
git push
git lfs ls-files                     # LFS-পরিচালিত file দেখুন
```

GitHub-এর সীমা: LFS ছাড়া **100 MB**-এর বেশি file reject হয়; LFS-এর প্রতি account storage/bandwidth quota আছে।

---

## 13.9 Signed commit (প্রমাণ করুন এটা সত্যিই আপনি)

যে কেউ `user.email`-কে আপনার email set করতে পারে। **Signing** প্রমাণ করে commit আপনার কাছ থেকেই এসেছে; GitHub একটি **Verified** badge দেখায়।

সবচেয়ে সহজ পদ্ধতি আপনার **SSH key** ব্যবহার করে (Git 2.34+):

```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
git config --global tag.gpgsign true
```

তারপর GitHub-এ: **Settings → SSH and GPG keys → New SSH key** → **Key type: Signing Key** → একই public key paste করুন।

Commit করে push করুন; আপনার commit-এ **Verified** দেখাবে। Local-এ `git log --show-signature` দিয়ে যাচাই করুন (local যাচাইয়ের জন্য একটি allowed-signers file লাগে; GitHub তা ছাড়াই যাচাই করে)।

(GPG key-ও চলে: `gpg --full-generate-key`, তারপর `git config --global user.signingkey <KEYID>`; GitHub-এ GPG public key যোগ করুন।)

---

## 13.10 বড় পরিসরে history rewrite: git filter-repo

**সব** history থেকে একটি file মুছতে (বিশাল file, ফাঁস হওয়া secret) বা পুরো repo জুড়ে author email বদলাতে **git filter-repo** ব্যবহার করুন (`filter-branch`-এর আধুনিক বিকল্প):

```bash
pip install git-filter-repo

# সব history থেকে একটি file মুছুন
git filter-repo --invert-paths --path secrets.env

# সব commit-এ একটি পুরনো email ঠিক করুন
cat > mailmap.txt << 'EOF'
Correct Name <correct@example.com> <old-wrong@example.com>
EOF
git filter-repo --mailmap mailmap.txt
```

⚠️ এটি **প্রতিটি** commit hash rewrite করে। Team-এর সাথে সমন্বয় করুন: সবাইকে আবার clone করতে হবে। তারপর সব branch ও tag force-push করুন। একটি **নতুন clone**-এ চালান (নিরাপত্তার জন্য filter-repo এটি বাধ্যতামূলক করে)।

---

## 13.11 Power-user command

```bash
git log -S "password"            # "pickaxe": যে commit এই text যোগ/মুছেছে
git log -G "regex"               # যে commit-এর diff একটি regex-এর সাথে মেলে
git log --follow file.txt        # rename পেরিয়ে history
git log main..feature            # feature-এ আছে কিন্তু main-এ নেই এমন commit
git shortlog -sn                 # প্রতি author-এর commit সংখ্যা
git grep "TODO"                  # tracked file-এ দ্রুত search
git grep "TODO" v1.0.0           # ...একটি পুরনো version-এ
git diff --word-diff             # শব্দ-স্তরের পার্থক্য (doc-এর জন্য দারুণ)
git range-diff main@{1} main     # একটি rebase করা branch-এর দুটি version তুলনা
git describe --tags              # যেমন v1.2.0-5-g3a4b5c6 (v1.2.0-এর ৫ commit পরে)
git archive -o release.zip HEAD  # file গুলো (.git ছাড়া) zip হিসেবে export
git maintenance start            # বড় repo-র জন্য background optimisation schedule
git sparse-checkout set src/api  # বিশাল monorepo-র শুধু একটি অংশ checkout
```

### ৬০ সেকেন্ডে Git internals

`.git/objects`-এর সবকিছু চার ধরনের object-এর একটি, তার content-এর hash দিয়ে নামকরণ করা:

| Object | যা রাখে |
|---|---|
| **blob** | File-এর content |
| **tree** | একটি folder: নাম → blob/tree |
| **commit** | একটি tree + parent(গুলো) + author + message |
| **tag** | একটি commit-এর দিকে নির্দেশ করা annotated tag |

```bash
git cat-file -t HEAD           # ধরন: commit
git cat-file -p HEAD           # commit-এর raw content
git cat-file -p HEAD^{tree}    # root folder-এর তালিকা
git rev-parse HEAD             # HEAD-এর পূর্ণ hash
```

Branch হলো `.git/refs/heads/`-এর একটি file মাত্র যাতে একটি hash থাকে। এজন্যই branching তাৎক্ষণিক।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] Interactive rebase দিয়ে একটি branch পরিষ্কার করতে (squash, fixup, reword, drop)
- [ ] একটি release branch-এ একটি fix cherry-pick করতে
- [ ] Annotated tag তৈরি, push ও delete করতে; SemVer ব্যাখ্যা করতে
- [ ] `bisect` দিয়ে ভাঙা commit খুঁজতে (হাতে ও automated)
- [ ] Worktree, submodule, hook (pre-commit) ও LFS ব্যবহার করতে
- [ ] SSH key দিয়ে commit sign করতে
- [ ] `filter-repo` দিয়ে সব history থেকে একটি file মুছতে

## 🧪 Practice

1. একটি branch-এ ৫টি এলোমেলো commit করে `rebase -i` দিয়ে সেগুলো ২টি পরিষ্কার commit-এ squash করুন।
2. Annotated tag `v0.1.0` ও `v0.2.0` তৈরি করে push করুন, এবং `gh release create` দিয়ে একটি GitHub Release তৈরি করুন।
3. ২০টি commit তৈরি করুন যার একটিতে একটি file-এ "BUG" শব্দটি ঢোকে; `git bisect run` এবং এক লাইনের একটি script দিয়ে সেটি খুঁজুন: `! grep -q BUG file.txt`।
4. `detect-private-key` সহ pre-commit framework set up করে একটি নকল private key commit করার চেষ্টা করুন।
5. SSH commit signing configure করে GitHub-এ **Verified** badge পান।

---

[⬅ পূর্ববর্তী: GitHub Gist](12-github-gist.md) | [Course home](README.md) | [পরবর্তী: GitHub Actions (CI/CD) ➡](14-github-actions-cicd.md)
