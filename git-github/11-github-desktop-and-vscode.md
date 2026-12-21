# Module 11: GitHub Desktop ও VS Code (Click করে Git)

[⬅ পূর্ববর্তী: নিরাপদে Undo করা](10-undoing-changes.md) | [Course home](README.md) | [পরবর্তী: GitHub Gist ➡](12-github-gist.md)

**Level:** Intermediate · **সময়:** ১ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 11.1 Command-এর পরে GUI কেন শিখবেন?

Graphical tool পরিবর্তন **দেখা**, commit-এর জন্য লাইন বাছাই এবং conflict সমাধানে দারুণ। কিন্তু এগুলো ভেতরে কী ঘটছে তা লুকিয়ে রাখে। আপনি আগে command শিখেছেন বলে এখন প্রতিটি button ঠিক কী করে তা বুঝবেন, আর GUI বিভ্রান্ত হলে কীভাবে ঠিক করতে হয় তাও জানবেন।

| GUI-তে button | যে command চালায় |
|---|---|
| File-এর পাশে checkbox / "Stage" | `git add` |
| "Commit to main" | `git commit -m` |
| "Push origin" / "Sync" | `git push` (Sync = আগে pull তারপর push) |
| "Fetch origin" | `git fetch` |
| "Pull origin" | `git pull` |
| "New branch" | `git switch -c` |
| "Discard changes" | `git restore` |
| "Stash" | `git stash` |

---

## 11.2 GitHub Desktop (Windows ও macOS)

GitHub Desktop হলো GitHub-এর free official app। Git-এর জন্য এটিই সবচেয়ে সহজ "desktop agent"। (Linux: কোনো official build নেই; community fork `shiftkey/desktop` আছে, অথবা VS Code / GitKraken ব্যবহার করুন।)

### Install ও sign in

1. **https://desktop.github.com** থেকে download করুন (অথবা `winget install GitHub.GitHubDesktop`) এবং install করুন।
2. **File → Options → Accounts** (macOS: **GitHub Desktop → Settings → Accounts**) → GitHub.com-এ **Sign in**। Authorise করতে একটি browser window খোলে।
3. **Options → Git**: আপনার name ও email নিশ্চিত করুন (এটি Module 03-এর একই `user.name`/`user.email` set করে)।

### একটি repository clone করা

**File → Clone repository** → **GitHub.com** tab → আপনার repo বাছুন → একটি **Local path** বেছে নিন → **Clone**।

### একটি বিদ্যমান local repo যোগ করা

**File → Add local repository** → folder-টি browse করুন। এটি এখনো Git repo না হলে Desktop **"create a repository"** প্রস্তাব দেয় (সেটাই `git init`)।

### একটি local repo GitHub-এ publish করা

উপরের bar → **Publish repository** → নাম, বিবরণ, ✅ "Keep this code private" → **Publish**। (এটাই `gh repo create` + `git push -u`।)

### Desktop-এ প্রতিদিনের loop

1. আপনার editor-এ file edit করুন (**Repository → Open in Visual Studio Code**)।
2. বাম panel-এর **Changes** পরিবর্তিত file দেখায়; ডান দিকে diff দেখায়।
3. File tick/untick করুন (অথবা diff-এ আলাদা লাইনে click করে শুধু কিছু লাইন অন্তর্ভুক্ত করুন, `git add -p`-এর GUI version)।
4. নিচে বামে: একটি **Summary** (commit message) ও ঐচ্ছিক **Description** লিখুন → **Commit to main**।
5. উপরের bar: **Push origin**।

### Desktop-এ Branch ও PR

- **Current branch** dropdown → **New branch** → নাম দিন → **Create branch**।
- **Publish branch** (এটি push করে)।
- **Branch → Create pull request** (PR form সহ browser-এ GitHub খোলে)।
- **Branch → Update from main** (সর্বশেষ main আপনার branch-এ merge করে)।
- **Branch → Merge into current branch…** (যেকোনো branch merge)।

### Desktop-এ Undo

- একটি file-এ right-click → **Discard changes** (Recycle Bin/Trash-এ যায়, তাই সেখান থেকে ফেরত আনা যায়)।
- **History** tab → একটি commit-এ right-click → **Revert changes in commit**, **Create branch from commit**, **Cherry-pick**, **Amend** (সর্বশেষ commit)।
- Commit-এর ঠিক পরে একটি **Undo** button আসে (পরিবর্তন রেখে uncommit করে; এটাই `git reset --soft HEAD~1`)।
- **Branch → Stash all changes**।

### Desktop-এ Conflict

Merge-এ conflict হলে Desktop conflict হওয়া file-এর তালিকা দেখায় এবং **Open in Visual Studio Code** অথবা "Use the modified file from main/branch" প্রস্তাব দেয়। সমাধান করে **Continue merge** click করুন।

---

## 11.3 VS Code-এর built-in Git

VS Code (free, Windows/Linux/macOS)-এ Git built-in আছে। একটি repo folder খুলে **Source Control** icon-এ (branch চিহ্ন, বা `Ctrl+Shift+G`) click করুন।

| কাজ | কীভাবে |
|---|---|
| একটি repo initialise | Source Control → **Initialize Repository** |
| Clone | `Ctrl+Shift+P` → **Git: Clone** → URL paste করুন |
| একটি file stage | File-এর উপর hover → **+** |
| কিছু লাইন stage | Diff খুলে লাইন select করুন → right-click → **Stage Selected Ranges** |
| Commit | Box-এ message লিখুন → **✓ Commit** (`Ctrl+Enter`) |
| Push/Pull | **Sync Changes** button, অথবা `…` menu → Pull / Push |
| Branch | **নিচে বামের status bar**-এ branch নামে click → তৈরি/বদল |
| Discard | File-এর উপর hover → ↶ তীর |
| Stash | `…` menu → **Stash** |
| GitHub-এ publish | **Publish Branch** / **Publish to GitHub** (আপনার GitHub account দিয়ে sign in করে) |
| History | Source Control view-এর **Source Control Graph** অংশ |

### VS Code-এ conflict সমাধান

Conflict হওয়া file Source Control-এ **C** চিহ্ন দেখায়। File খুলে click করুন:

- **Accept Current Change** (আপনার)
- **Accept Incoming Change** (তাদের)
- **Accept Both Changes**
- **Compare Changes**

অথবা তিন panel-এর view-এর জন্য (Incoming | Current | Result) **Resolve in Merge Editor** click করুন। শেষ হলে: file stage করে commit করুন (rebase হলে **Continue**)।

### কাজের extension

| Extension | যা যোগ করে |
|---|---|
| **GitLens** | Inline blame ("এই লাইন কে, কখন বদলেছে"), সমৃদ্ধ history, তুলনা |
| **GitHub Pull Requests** | VS Code-এর ভেতরেই PR review, comment ও merge |
| **Git Graph** | একটি visual, click করা যায় এমন branch graph |

### VS Code-কে আপনার Git editor ও diff tool বানান

```bash
git config --global core.editor "code --wait"
git config --global diff.tool vscode
git config --global difftool.vscode.cmd 'code --wait --diff $LOCAL $REMOTE'
git config --global merge.tool vscode
git config --global mergetool.vscode.cmd 'code --wait --merge $REMOTE $LOCAL $BASE $MERGED'
```

এখন `git difftool` ও `git mergetool` VS Code খোলে।

---

## 11.4 অন্যান্য Git GUI (রেফারেন্সের জন্য)

| Tool | Platform | মন্তব্য |
|---|---|---|
| **GitKraken** | Win/Linux/macOS | সুন্দর graph; public repo-র জন্য free |
| **Sourcetree** | Win/macOS | Free, Atlassian-এর |
| **Fork** | Win/macOS | দ্রুত, free evaluation সহ paid |
| **JetBrains IDE** (IntelliJ, PyCharm) | সব | চমৎকার built-in Git ও merge tool |
| **lazygit** | Terminal (সব) | Keyboard-চালিত terminal UI; DevOps-দের প্রিয় |
| **TortoiseGit** | Windows | File Explorer-এর right-click menu-তে Git |

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] প্রতিটি GUI button-কে তার চালানো Git command-এর সাথে মেলাতে
- [ ] GitHub Desktop দিয়ে clone, commit, branch, push ও PR খুলতে
- [ ] VS Code-এ আলাদা লাইন stage করতে ও conflict সমাধান করতে
- [ ] VS Code-কে আপনার Git editor, diff tool ও merge tool হিসেবে ব্যবহার করতে

## 🧪 Practice

1. GitHub Desktop install করে sign in করুন এবং আপনার `git-practice` repo একটি নতুন folder-এ clone করুন।
2. একটি branch তৈরি করে দুটি পরিবর্তন commit করুন (একটিতে শুধু কিছু লাইন), publish করে একটি PR খুলুন, সব Desktop-এ।
3. Module 08-এর colour conflict আবার তৈরি করে VS Code-এর merge editor-এ সমাধান করুন।
4. GitLens install করে একটি লাইনের উপর hover করে তার blame দেখুন।

---

[⬅ পূর্ববর্তী: নিরাপদে Undo করা](10-undoing-changes.md) | [Course home](README.md) | [পরবর্তী: GitHub Gist ➡](12-github-gist.md)
