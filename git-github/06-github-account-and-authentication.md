# Module 06: GitHub Account & Authentication (SSH, HTTPS Tokens, gh CLI)

[⬅ Previous: .gitignore](05-gitignore.md) | [Course home](README.md) | [Next: Remotes: Push, Pull & Clone ➡](07-remotes-push-pull-clone.md)

**Level:** Intermediate · **Time:** 1 hour · **Hands-on:** yes

---

## 6.1 Create a GitHub account

1. Go to **https://github.com/signup**.
2. Use an email you'll keep long-term. Choose a professional username (it appears in URLs like `github.com/<username>`).
3. Verify your email.
4. **Turn on two-factor authentication (2FA):** Settings → Password and authentication → Two-factor authentication. GitHub requires 2FA for anyone who contributes code. Use an authenticator app (Google Authenticator, Microsoft Authenticator, 1Password) or a passkey/security key. **Save the recovery codes somewhere safe.**
5. Optional: set a profile picture and name. Recruiters do look at GitHub profiles.

### Free plan is enough

GitHub Free gives you unlimited public **and private** repositories, GitHub Actions minutes, Gists, and collaboration. Paid plans add things like advanced security and more Actions minutes.

---

## 6.2 Why authentication is needed

Reading a **public** repo needs no login. But to **push** (upload) or to read **private** repos, GitHub must know it's you.

⚠️ GitHub **does not accept your account password** for Git operations. You must use one of:

| Method | URL looks like | Best for |
|---|---|---|
| **HTTPS + Git Credential Manager** (browser login) | `https://github.com/user/repo.git` | Windows/macOS beginners: easiest |
| **HTTPS + Personal Access Token (PAT)** | `https://github.com/user/repo.git` | Servers, CI scripts, restricted networks |
| **SSH key** | `git@github.com:user/repo.git` | Linux, servers, power users: no prompts ever |
| **GitHub CLI (`gh auth login`)** | either | Everyone: sets up HTTPS or SSH for you |

Pick **one** to start. As a DevOps engineer, you'll eventually use all of them.

---

## 6.3 Method A: HTTPS with Git Credential Manager (easiest on Windows)

Git for Windows ships with **Git Credential Manager (GCM)**. The first time you push to GitHub over HTTPS:

1. A window pops up: **"Sign in with your browser"**.
2. You log into GitHub in the browser and click **Authorize**.
3. GCM saves a token securely in **Windows Credential Manager**. You won't be asked again.

Check it's configured:

```bash
git config --global credential.helper
# should print: manager   (older installs: manager-core)
```

**macOS:** Git from Homebrew/Xcode uses the **osxkeychain** helper. Or install GCM: `brew install --cask git-credential-manager`.

**Linux:** You can install GCM too (https://github.com/git-ecosystem/git-credential-manager), but most Linux users choose **SSH** or **`gh auth login`** instead.

---

## 6.4 Method B: Personal Access Token (PAT)

A PAT is a long random password that you create on GitHub, with limited permissions and an expiry date.

### Create one

1. GitHub → your avatar → **Settings** → **Developer settings** → **Personal access tokens**.
2. Choose **Fine-grained tokens** (recommended: you choose exact repos and permissions) → **Generate new token**.
3. Name it (e.g. "laptop-git"), set **Expiration** (e.g. 90 days).
4. **Repository access:** "Only select repositories" or "All repositories".
5. **Permissions → Repository permissions → Contents: Read and write** (needed to push). Add **Workflows: Read and write** if you'll edit GitHub Actions files.
6. Click **Generate token** and **copy it now**. You'll never see it again.

**Classic tokens** still exist (Settings → Developer settings → Tokens (classic)); for those tick the `repo` scope (and `workflow` if needed). Use them only when a tool doesn't support fine-grained tokens.

### Use it

When Git asks for a password over HTTPS, **paste the token instead of your password**:

```
Username for 'https://github.com': your-username
Password for 'https://your-username@github.com': <paste token>
```

### Make Linux remember it

```bash
# Cache in memory for 1 hour (safe)
git config --global credential.helper 'cache --timeout=3600'

# OR store on disk in plain text in ~/.git-credentials (convenient, less safe: only on a machine you trust)
git config --global credential.helper store
```

⚠️ Treat a token like a password. Never commit it, never paste it in chat or tickets. If it leaks: GitHub → Settings → Developer settings → revoke it.

---

## 6.5 Method C: SSH keys (the DevOps favourite)

SSH uses a **key pair**:

- **Private key** (`id_ed25519`): stays on your computer. Never share it.
- **Public key** (`id_ed25519.pub`): you give it to GitHub. Safe to share.

Analogy: the public key is a padlock you hand to GitHub; only your private key opens it.

### Step 1: Check for existing keys

```bash
ls -al ~/.ssh          # Linux/macOS/Git Bash
```
```powershell
PS> ls $env:USERPROFILE\.ssh
```

If you see `id_ed25519` and `id_ed25519.pub`, you already have a key; skip to Step 3.

### Step 2: Generate a key (same command on Linux, macOS, Git Bash and PowerShell)

```bash
ssh-keygen -t ed25519 -C "you@example.com"
```

- Press **Enter** to accept the default location.
- Enter a **passphrase** (recommended; it protects the key if your laptop is stolen). The agent in step 3 means you won't type it every time.

(Very old systems that don't support ed25519: `ssh-keygen -t rsa -b 4096 -C "you@example.com"`.)

### Step 3: Add the key to the SSH agent

**Linux / macOS / Git Bash:**

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

On macOS, to store the passphrase in Keychain: `ssh-add --apple-use-keychain ~/.ssh/id_ed25519`.

**Windows PowerShell (run as Administrator once):**

```powershell
PS> Get-Service ssh-agent | Set-Service -StartupType Automatic
PS> Start-Service ssh-agent
PS> ssh-add $env:USERPROFILE\.ssh\id_ed25519
```

💡 On Windows, if Git still asks for the passphrase every time, tell Git to use Windows' OpenSSH (the one the agent belongs to):
```powershell
PS> git config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"
```

### Step 4: Give the public key to GitHub

Copy the **public** key:

```bash
cat ~/.ssh/id_ed25519.pub                         # Linux/macOS: then copy from the screen
clip < ~/.ssh/id_ed25519.pub                       # Git Bash on Windows: copies to clipboard
```
```powershell
PS> Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub | Set-Clipboard
```

On GitHub: **Settings → SSH and GPG keys → New SSH key** → Title "My Laptop", Key type "Authentication Key", paste → **Add SSH key**.

### Step 5: Test

```bash
ssh -T git@github.com
```

First time, type `yes` to trust GitHub's host fingerprint. Success looks like:

```
Hi your-username! You've successfully authenticated, but GitHub does not provide shell access.
```

### Firewall blocks port 22?

Many corporate networks block SSH's port 22. GitHub also accepts SSH on port 443. Add this to `~/.ssh/config`:

```
Host github.com
    Hostname ssh.github.com
    Port 443
    User git
```

### Two GitHub accounts on one machine (work + personal) with SSH

```bash
ssh-keygen -t ed25519 -C "work@company.com" -f ~/.ssh/id_ed25519_work
```

`~/.ssh/config`:

```
# Personal (default)
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes

# Work
Host github-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_work
    IdentitiesOnly yes
```

Add the work public key to the **work** GitHub account. Then clone work repos using the alias:

```bash
git clone git@github-work:company/project.git
```

Combine this with the `includeIf` trick from [Module 03](03-first-time-configuration.md#37-different-identities-for-work-and-personal-projects-pro-setup) so the commit email also switches automatically.

---

## 6.6 Method D: GitHub CLI `gh auth login` (does it all for you)

```bash
gh auth login
```

Answer the prompts:

1. **Where do you use GitHub?** GitHub.com
2. **Preferred protocol?** HTTPS or SSH
3. **Authenticate Git with your GitHub credentials?** Yes
4. **How would you like to authenticate?** Login with a web browser → copy the one-time code, press Enter, paste it in the browser.

`gh` then configures Git to use it as a credential helper. Useful commands:

```bash
gh auth status          # who am I logged in as?
gh auth setup-git       # (re)configure git to use gh for credentials
gh auth switch          # switch between multiple logged-in accounts
gh auth logout          # log out
```

---

## 6.7 Which URL does my repo use? Switch between HTTPS and SSH

```bash
git remote -v
```

```
origin  https://github.com/user/repo.git (fetch)      ← HTTPS
origin  git@github.com:user/repo.git (fetch)          ← SSH
```

Switch:

```bash
git remote set-url origin git@github.com:user/repo.git          # to SSH
git remote set-url origin https://github.com/user/repo.git      # to HTTPS
```

---

## 6.8 Deploy keys and machine access (DevOps note)

For servers and CI that need access to **one** repo, don't use your personal key/token:

- **Deploy key:** an SSH public key added in **Repo → Settings → Deploy keys**. Read-only by default (tick "Allow write access" only if needed). Works for that one repo only.
- **GitHub App** or **fine-grained PAT on a bot account** for automation across repos.
- Inside **GitHub Actions**, use the built-in `GITHUB_TOKEN` (Module 14); no key needed.

---

## ✅ Checkpoint: You can now…

- [ ] Create a GitHub account with 2FA
- [ ] Explain why passwords don't work for `git push`
- [ ] Authenticate with HTTPS + Credential Manager, a PAT, SSH, or `gh`
- [ ] Generate an SSH key, add it to the agent and to GitHub, and test it on Linux and Windows
- [ ] Switch a repo between HTTPS and SSH URLs
- [ ] Set up two GitHub accounts on one machine

## 🧪 Practice

1. Create your GitHub account and enable 2FA.
2. Set up **SSH**: generate a key, add it to GitHub, run `ssh -T git@github.com`.
3. Install `gh` and run `gh auth login`, then `gh auth status`.
4. Create a fine-grained PAT with 7-day expiry, then revoke it (practice the lifecycle).

---

[⬅ Previous: .gitignore](05-gitignore.md) | [Course home](README.md) | [Next: Remotes: Push, Pull & Clone ➡](07-remotes-push-pull-clone.md)
