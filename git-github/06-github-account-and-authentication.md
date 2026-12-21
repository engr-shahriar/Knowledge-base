# Module 06: GitHub Account ও Authentication (SSH, HTTPS Token, gh CLI)

[⬅ পূর্ববর্তী: .gitignore](05-gitignore.md) | [Course home](README.md) | [পরবর্তী: Remote: Push, Pull ও Clone ➡](07-remotes-push-pull-clone.md)

**Level:** Intermediate · **সময়:** ১ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 6.1 একটি GitHub account তৈরি

1. **https://github.com/signup**-এ যান।
2. দীর্ঘমেয়াদে রাখবেন এমন একটি email ব্যবহার করুন। একটি professional username বেছে নিন (এটি `github.com/<username>`-এর মতো URL-এ দেখা যায়)।
3. আপনার email verify করুন।
4. **Two-factor authentication (2FA) চালু করুন:** Settings → Password and authentication → Two-factor authentication। Code contribute করা যে কারো জন্য GitHub 2FA বাধ্যতামূলক করে। একটি authenticator app (Google Authenticator, Microsoft Authenticator, 1Password) বা passkey/security key ব্যবহার করুন। **Recovery code গুলো নিরাপদ জায়গায় রাখুন।**
5. ঐচ্ছিক: profile picture ও নাম দিন। Recruiter-রা সত্যিই GitHub profile দেখেন।

### Free plan-ই যথেষ্ট

GitHub Free-তে আপনি সীমাহীন public **এবং private** repository, GitHub Actions minute, Gist ও collaboration পাবেন। Paid plan-এ advanced security ও বেশি Actions minute-এর মতো জিনিস যোগ হয়।

---

## 6.2 Authentication কেন দরকার

একটি **public** repo পড়তে login লাগে না। কিন্তু **push** (upload) করতে বা **private** repo পড়তে GitHub-কে জানতে হবে যে এটা আপনি।

⚠️ Git-এর কাজে GitHub আপনার **account password গ্রহণ করে না**। আপনাকে এগুলোর একটি ব্যবহার করতে হবে:

| পদ্ধতি | URL দেখতে যেমন | কার জন্য সেরা |
|---|---|---|
| **HTTPS + Git Credential Manager** (browser login) | `https://github.com/user/repo.git` | Windows/macOS beginner: সবচেয়ে সহজ |
| **HTTPS + Personal Access Token (PAT)** | `https://github.com/user/repo.git` | Server, CI script, সীমাবদ্ধ network |
| **SSH key** | `git@github.com:user/repo.git` | Linux, server, power user: কখনো prompt আসে না |
| **GitHub CLI (`gh auth login`)** | যেকোনোটি | সবার জন্য: আপনার হয়ে HTTPS বা SSH set up করে |

শুরু করতে **একটি** বেছে নিন। DevOps engineer হিসেবে শেষ পর্যন্ত সবগুলোই ব্যবহার করবেন।

---

## 6.3 পদ্ধতি A: Git Credential Manager সহ HTTPS (Windows-এ সবচেয়ে সহজ)

Git for Windows-এর সাথে **Git Credential Manager (GCM)** আসে। প্রথমবার HTTPS দিয়ে GitHub-এ push করলে:

1. একটি window আসে: **"Sign in with your browser"**।
2. Browser-এ GitHub-এ log in করে **Authorize** click করেন।
3. GCM একটি token নিরাপদে **Windows Credential Manager**-এ save করে। আর জিজ্ঞেস করা হবে না।

Configure হয়েছে কিনা দেখুন:

```bash
git config --global credential.helper
# দেখানো উচিত: manager   (পুরনো install-এ: manager-core)
```

**macOS:** Homebrew/Xcode-এর Git **osxkeychain** helper ব্যবহার করে। অথবা GCM install করুন: `brew install --cask git-credential-manager`।

**Linux:** GCM-ও install করা যায় (https://github.com/git-ecosystem/git-credential-manager), তবে বেশিরভাগ Linux user এর বদলে **SSH** বা **`gh auth login`** বেছে নেন।

---

## 6.4 পদ্ধতি B: Personal Access Token (PAT)

PAT হলো GitHub-এ আপনার তৈরি করা একটি লম্বা random password, যার permission সীমিত এবং একটি মেয়াদ থাকে।

### তৈরি করুন

1. GitHub → আপনার avatar → **Settings** → **Developer settings** → **Personal access tokens**।
2. **Fine-grained tokens** বেছে নিন (সুপারিশকৃত: আপনি নির্দিষ্ট repo ও permission বাছাই করেন) → **Generate new token**।
3. এর নাম দিন (যেমন "laptop-git"), **Expiration** set করুন (যেমন ৯০ দিন)।
4. **Repository access:** "Only select repositories" বা "All repositories"।
5. **Permissions → Repository permissions → Contents: Read and write** (push করতে লাগে)। GitHub Actions file edit করলে **Workflows: Read and write**-ও যোগ করুন।
6. **Generate token** click করে **এখনই copy করুন**। আর কখনো দেখতে পাবেন না।

**Classic token** এখনো আছে (Settings → Developer settings → Tokens (classic)); সেগুলোর জন্য `repo` scope tick দিন (দরকার হলে `workflow`-ও)। কোনো tool fine-grained token support না করলে তবেই এটি ব্যবহার করুন।

### ব্যবহার করুন

HTTPS-এ Git password চাইলে **password-এর বদলে token paste করুন**:

```
Username for 'https://github.com': your-username
Password for 'https://your-username@github.com': <paste token>
```

### Linux-কে মনে রাখতে বলুন

```bash
# ১ ঘণ্টার জন্য memory-তে cache (নিরাপদ)
git config --global credential.helper 'cache --timeout=3600'

# অথবা ~/.git-credentials-এ plain text হিসেবে disk-এ store (সুবিধাজনক, কম নিরাপদ: শুধু বিশ্বস্ত মেশিনে)
git config --global credential.helper store
```

⚠️ Token-কে password-এর মতোই সামলান। কখনো commit করবেন না, chat বা ticket-এ paste করবেন না। ফাঁস হলে: GitHub → Settings → Developer settings → revoke করুন।

---

## 6.5 পদ্ধতি C: SSH key (DevOps-এর প্রিয়)

SSH একটি **key pair** ব্যবহার করে:

- **Private key** (`id_ed25519`): আপনার কম্পিউটারেই থাকে। কখনো share করবেন না।
- **Public key** (`id_ed25519.pub`): এটি GitHub-কে দেন। Share করা নিরাপদ।

উপমা: public key হলো একটি তালা যা আপনি GitHub-কে দেন; শুধু আপনার private key সেটি খুলতে পারে।

### ধাপ ১: বিদ্যমান key আছে কিনা দেখুন

```bash
ls -al ~/.ssh          # Linux/macOS/Git Bash
```
```powershell
PS> ls $env:USERPROFILE\.ssh
```

`id_ed25519` ও `id_ed25519.pub` দেখলে আপনার key আগে থেকেই আছে; ধাপ ৩-এ চলে যান।

### ধাপ ২: একটি key তৈরি (Linux, macOS, Git Bash ও PowerShell-এ একই command)

```bash
ssh-keygen -t ed25519 -C "you@example.com"
```

- Default location মেনে নিতে **Enter** চাপুন।
- একটি **passphrase** দিন (সুপারিশকৃত; laptop চুরি হলে key রক্ষা করে)। ধাপ ৩-এর agent থাকায় প্রতিবার এটি টাইপ করতে হবে না।

(খুব পুরনো system যেখানে ed25519 support নেই: `ssh-keygen -t rsa -b 4096 -C "you@example.com"`।)

### ধাপ ৩: Key-টি SSH agent-এ যোগ করুন

**Linux / macOS / Git Bash:**

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

macOS-এ passphrase Keychain-এ রাখতে: `ssh-add --apple-use-keychain ~/.ssh/id_ed25519`।

**Windows PowerShell (একবার Administrator হিসেবে চালান):**

```powershell
PS> Get-Service ssh-agent | Set-Service -StartupType Automatic
PS> Start-Service ssh-agent
PS> ssh-add $env:USERPROFILE\.ssh\id_ed25519
```

💡 Windows-এ Git যদি এরপরও প্রতিবার passphrase চায়, Git-কে Windows-এর OpenSSH (যার সাথে agent যুক্ত) ব্যবহার করতে বলুন:
```powershell
PS> git config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"
```

### ধাপ ৪: Public key GitHub-কে দিন

**Public** key copy করুন:

```bash
cat ~/.ssh/id_ed25519.pub                         # Linux/macOS: তারপর screen থেকে copy করুন
clip < ~/.ssh/id_ed25519.pub                       # Windows-এর Git Bash: clipboard-এ copy করে
```
```powershell
PS> Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub | Set-Clipboard
```

GitHub-এ: **Settings → SSH and GPG keys → New SSH key** → Title "My Laptop", Key type "Authentication Key", paste করুন → **Add SSH key**।

### ধাপ ৫: Test করুন

```bash
ssh -T git@github.com
```

প্রথমবার GitHub-এর host fingerprint বিশ্বাস করতে `yes` টাইপ করুন। সফল হলে দেখাবে:

```
Hi your-username! You've successfully authenticated, but GitHub does not provide shell access.
```

### Firewall port 22 বন্ধ করে রেখেছে?

অনেক company network SSH-এর port 22 block করে। GitHub port 443-এও SSH গ্রহণ করে। `~/.ssh/config`-এ এটি যোগ করুন:

```
Host github.com
    Hostname ssh.github.com
    Port 443
    User git
```

### একটি মেশিনে দুটি GitHub account (অফিস + ব্যক্তিগত) SSH দিয়ে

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

অফিসের public key-টি **অফিসের** GitHub account-এ যোগ করুন। তারপর অফিসের repo alias ব্যবহার করে clone করুন:

```bash
git clone git@github-work:company/project.git
```

এটিকে [Module 03](03-first-time-configuration.md)-এর `includeIf` কৌশলের (অংশ 3.7) সাথে মেলান, যাতে commit email-ও স্বয়ংক্রিয়ভাবে বদলে যায়।

---

## 6.6 পদ্ধতি D: GitHub CLI `gh auth login` (আপনার হয়ে সব করে দেয়)

```bash
gh auth login
```

Prompt-গুলোর উত্তর দিন:

1. **Where do you use GitHub?** GitHub.com
2. **Preferred protocol?** HTTPS বা SSH
3. **Authenticate Git with your GitHub credentials?** Yes
4. **How would you like to authenticate?** Login with a web browser → এককালীন code copy করুন, Enter চাপুন, browser-এ paste করুন।

এরপর `gh` নিজেকে credential helper হিসেবে Git-এ configure করে। কাজের command:

```bash
gh auth status          # আমি কে হিসেবে logged in?
gh auth setup-git       # git-কে credential-এর জন্য gh ব্যবহারে (আবার) configure করা
gh auth switch          # একাধিক logged-in account-এর মধ্যে বদল
gh auth logout          # log out
```

---

## 6.7 আমার repo কোন URL ব্যবহার করছে? HTTPS ও SSH-এর মধ্যে বদল

```bash
git remote -v
```

```
origin  https://github.com/user/repo.git (fetch)      ← HTTPS
origin  git@github.com:user/repo.git (fetch)          ← SSH
```

বদলাতে:

```bash
git remote set-url origin git@github.com:user/repo.git          # SSH-এ
git remote set-url origin https://github.com/user/repo.git      # HTTPS-এ
```

---

## 6.8 Deploy key ও মেশিনের access (DevOps note)

Server ও CI-এর যদি **একটি** repo-তে access দরকার হয়, নিজের personal key/token ব্যবহার করবেন না:

- **Deploy key:** **Repo → Settings → Deploy keys**-এ যোগ করা একটি SSH public key। Default-এ read-only (দরকার হলে তবেই "Allow write access" tick দিন)। শুধু ওই একটি repo-তে কাজ করে।
- একাধিক repo-তে automation-এর জন্য **GitHub App** বা **একটি bot account-এ fine-grained PAT**।
- **GitHub Actions**-এর ভেতরে built-in `GITHUB_TOKEN` ব্যবহার করুন (Module 14); কোনো key লাগে না।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] 2FA সহ একটি GitHub account তৈরি করতে
- [ ] `git push`-এ password কেন কাজ করে না তা ব্যাখ্যা করতে
- [ ] HTTPS + Credential Manager, PAT, SSH বা `gh` দিয়ে authenticate করতে
- [ ] Linux ও Windows-এ SSH key তৈরি করে agent ও GitHub-এ যোগ করে test করতে
- [ ] একটি repo-কে HTTPS ও SSH URL-এর মধ্যে বদলাতে
- [ ] একটি মেশিনে দুটি GitHub account set up করতে

## 🧪 Practice

1. আপনার GitHub account তৈরি করে 2FA চালু করুন।
2. **SSH** set up করুন: key তৈরি করুন, GitHub-এ যোগ করুন, `ssh -T git@github.com` চালান।
3. `gh` install করে `gh auth login`, তারপর `gh auth status` চালান।
4. ৭ দিনের মেয়াদ দিয়ে একটি fine-grained PAT তৈরি করে তারপর revoke করুন (পুরো জীবনচক্র অনুশীলন)।

---

[⬅ পূর্ববর্তী: .gitignore](05-gitignore.md) | [Course home](README.md) | [পরবর্তী: Remote: Push, Pull ও Clone ➡](07-remotes-push-pull-clone.md)
