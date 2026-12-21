# Module 03: First-Time Configuration (Global User, Settings, Remove/Change)

[⬅ Previous: Installing Git](02-installing-git.md) | [Course home](README.md) | [Next: Your First Repository ➡](04-your-first-repository.md)

**Level:** Beginner · **Time:** 45 minutes · **Hands-on:** yes

---

## 3.1 Why configure Git?

Every commit records **who** made it. Git needs your **name** and **email** before it lets you commit. You also want a few sensible defaults (branch name, editor, line endings). You do this **once per computer**.

---

## 3.2 The three configuration levels

Git settings can live in three places. The more specific one wins.

| Level | Flag | Applies to | File location (Linux/macOS) | File location (Windows) |
|---|---|---|---|---|
| **System** | `--system` | Every user on the computer | `/etc/gitconfig` | `C:\Program Files\Git\etc\gitconfig` |
| **Global** | `--global` | You (your user account), all your repos | `~/.gitconfig` | `C:\Users\<you>\.gitconfig` |
| **Local** | `--local` (default inside a repo) | One repository only | `<repo>/.git/config` | `<repo>\.git\config` |

**Priority:** Local beats Global beats System.

Example: your global email is your personal one, but in your company repo you set a local email to your work one. Commits in that repo use the work email; everywhere else uses the personal one.

---

## 3.3 Set your global user (do this now)

```bash
git config --global user.name "Your Full Name"
git config --global user.email "you@example.com"
```

💡 **Use the same email as your GitHub account**, so GitHub links commits to your profile.

💡 **Privacy tip:** GitHub gives every user a private "noreply" address like `12345678+username@users.noreply.github.com`. Find it at GitHub → Settings → Emails. Use it as `user.email` if you don't want your real email visible in public commits. You can also tick **"Block command line pushes that expose my email"** on that page.

### Check it worked

```bash
git config --global user.name        # prints your name
git config --global user.email       # prints your email
git config --list --global           # all global settings
git config --list --show-origin      # ALL settings and which file each comes from
```

`--show-origin` is the DevOps engineer's best friend when "Git is using the wrong email and I don't know why".

---

## 3.4 Recommended global defaults

Run all of these once. Each line has a comment explaining it.

```bash
# Name new repositories' first branch "main" (GitHub's default) instead of "master"
git config --global init.defaultBranch main

# Your editor for commit messages (pick ONE line)
git config --global core.editor "code --wait"       # VS Code
git config --global core.editor "nano"              # nano (simple, Linux/macOS)
git config --global core.editor "notepad"           # Notepad (Windows)

# Colourful output
git config --global color.ui auto

# When you "git pull", rebase your local commits on top instead of creating merge bubbles
# (explained in Module 07; this is what most teams prefer)
git config --global pull.rebase true

# Automatically delete references to branches that were deleted on GitHub
git config --global fetch.prune true

# Make "git push" on a new branch set up tracking automatically
git config --global push.autoSetupRemote true

# Remember how you resolved a conflict and reuse it next time
git config --global rerere.enabled true
```

### Line endings (important if you mix Windows and Linux)

Windows ends lines with two invisible characters (CRLF), Linux/macOS with one (LF). Without a rule, a file can look "completely changed" just because of line endings.

```bash
# On Windows:
git config --global core.autocrlf true

# On Linux and macOS:
git config --global core.autocrlf input
```

The most robust approach for a team is a `.gitattributes` file in the repo (covered in [Module 05](05-gitignore.md#59-bonus-gitattributes-for-line-endings)).

---

## 3.5 Change your user

Just run the same command again with the new value. It overwrites the old one:

```bash
git config --global user.name "New Name"
git config --global user.email "new@example.com"
```

⚠️ This only affects **future** commits. Old commits keep the old name/email (rewriting them is possible but advanced; see Module 13).

---

## 3.6 Remove (unset) a user or any setting

```bash
# Remove one setting
git config --global --unset user.name
git config --global --unset user.email

# If a key has several values and you want them all gone
git config --global --unset-all user.email

# Remove a whole section (e.g. everything under [user])
git config --global --remove-section user

# Remove a repository-only (local) setting: run inside the repo
git config --unset user.email
```

Check it's gone:

```bash
git config --list --show-origin | grep user      # Linux/macOS/Git Bash
git config --list --show-origin | findstr user   # Windows cmd/PowerShell
```

### Edit the config file directly

```bash
git config --global --edit      # opens ~/.gitconfig in your editor
```

A typical `~/.gitconfig` looks like this. You can edit it by hand:

```ini
[user]
    name = Your Full Name
    email = you@example.com
[init]
    defaultBranch = main
[core]
    editor = code --wait
    autocrlf = input
[pull]
    rebase = true
```

### Removing saved GitHub **login** (not the same as user.name!)

`user.name`/`user.email` are just labels on commits. Your **GitHub password/token** is stored separately by a credential helper. To log out or switch GitHub accounts:

- **Windows:** Start menu → **Credential Manager** → **Windows Credentials** → find entries starting with `git:https://github.com` → **Remove**. Or in a terminal:
  ```bash
  git credential-manager github logout <username>   # newer Git Credential Manager versions
  ```
- **macOS:** open **Keychain Access**, search `github.com`, delete the entry.
- **Linux:** if you used `credential.helper store`, delete the line from `~/.git-credentials`. If you used the GitHub CLI: `gh auth logout`.

---

## 3.7 Different identities for work and personal projects (pro setup)

Many people have one GitHub account for work and one personal. Instead of remembering to set a local email in each repo, let Git choose automatically based on the folder:

1. Put work repos under one folder, e.g. `~/work/` (Windows: `C:/work/`).
2. Create a file `~/.gitconfig-work`:

   ```ini
   [user]
       name = Your Name
       email = you@company.com
   ```

3. Add this to the end of your global `~/.gitconfig`:

   ```ini
   [includeIf "gitdir:~/work/"]
       path = ~/.gitconfig-work
   ```

   On Windows use forward slashes: `[includeIf "gitdir/i:C:/work/"]` (`/i` = case-insensitive).

Now any repo inside `~/work/` uses your work email, everything else uses your personal email. Verify inside a work repo with `git config user.email`.

---

## 3.8 Aliases: shortcuts for long commands

```bash
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.sw switch
git config --global alias.br branch
git config --global alias.cm "commit -m"
git config --global alias.lg "log --oneline --graph --decorate --all"
git config --global alias.last "log -1 HEAD --stat"
git config --global alias.unstage "restore --staged"
```

Now `git st` = `git status`, and `git lg` shows a pretty history graph. Remove an alias with `git config --global --unset alias.st`.

---

## ✅ Checkpoint: You can now…

- [ ] Explain system vs global vs local config and which one wins
- [ ] Set, view, change and remove your global `user.name` and `user.email`
- [ ] Find where a setting comes from with `--show-origin`
- [ ] Set a per-repository (local) email
- [ ] Remove saved GitHub credentials on your OS
- [ ] Create an alias

## 🧪 Practice

1. Set your global name and email. Verify with `git config --list --show-origin`.
2. Set `init.defaultBranch` to `main` and choose an editor.
3. Add a fake setting, then remove it:
   ```bash
   git config --global practice.test "hello"
   git config --global practice.test
   git config --global --remove-section practice
   ```
4. Open your global config file with `git config --global --edit` and read it.
5. Create the `lg` alias above. You'll use it in the next module.

---

[⬅ Previous: Installing Git](02-installing-git.md) | [Course home](README.md) | [Next: Your First Repository ➡](04-your-first-repository.md)
