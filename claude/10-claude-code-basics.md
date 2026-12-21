# Module 10: Claude Code Basics

> **কেন এটা জরুরি:** Claude Code হলো হাতে-কলমে কাজ করা agent রূপে Claude। এটা আপনার project পড়ে, command চালায়, file edit করে, test চালায় আর git ব্যবহার করে, আর আপনি তত্ত্বাবধান করেন। Claude ব্যবহারের এটাই সবচেয়ে শক্তিশালী উপায়, আর এর সুবিধা পেতে পেশাদার programmer হতে হয় না।

**সময়:** ২ ঘণ্টা · **Level:** Builder · **লাগবে:** Pro/Max/Ultra/Team/Enterprise plan **অথবা** একটা API (Console) account। Free plan-এ Claude Code নেই।

---

## ১. Claude Code কী?

একটা **agentic coding tool**: আপনি যা চান তা বর্ণনা করেন, আর Claude:

1. Project বুঝতে আপনার file ঘেঁটে দেখে।
2. একটা পরিকল্পনা করে।
3. File edit করে, command চালায় (build, test, git), output পড়ে।
4. যা ভেঙেছে তা ঠিক করে, কাজ শেষ না হওয়া পর্যন্ত চালিয়ে যায়।
5. ঝুঁকিপূর্ণ কাজের আগে আপনার অনুমতি চায়।

**কোথায় ব্যবহার করা যায়**

| Surface | কীভাবে |
|---|---|
| **Terminal (CLI)** | Linux, Windows, macOS-এ `claude` command: সবচেয়ে সম্পূর্ণ |
| **IDE** | VS Code / Cursor extension, JetBrains plugin: editor-এর ভেতরেই diff |
| **Desktop app** | *Code* tab: graphical, terminal লাগে না |
| **Web** | claude.ai/code: আপনার GitHub repo-তে cloud-এ চলে, যেকোনো browser বা ফোন থেকে |
| **CI / automation** | GitHub Actions, headless `claude -p` (Module 11) |

## ২. Install

### 🐧 Linux (Ubuntu, Debian, Fedora, Alpine...) আর WSL

প্রয়োজন: ৪ GB+ RAM, Ubuntu 20.04+ / Debian 10+ / Alpine 3.19+, internet।

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

একটা **নতুন** terminal খুলুন, তারপর যাচাই করুন:

```bash
claude --version
claude doctor          # installation আর settings যাচাই করে
```

`command not found` এলে `~/.local/bin` আপনার PATH-এ যোগ করুন:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

Package manager বিকল্প (signed repo): `apt`, `dnf`, `apk`। দেখুন https://code.claude.com/docs/en/setup।

### 🪟 Windows 10/11 (native)

1. (প্রস্তাবিত) https://git-scm.com/downloads/win থেকে **Git for Windows** install করুন, যাতে Claude Git Bash ব্যবহার করতে পারে। এটা না থাকলে Claude PowerShell ব্যবহার করে।
2. **PowerShell** খুলুন (Administrator হিসেবে নয়) আর চালান:

```powershell
irm https://claude.ai/install.ps1 | iex
```

অথবা **CMD** থেকে:

```batch
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

অথবা **WinGet** দিয়ে:

```powershell
winget install Anthropic.ClaudeCode
```

3. একটা **নতুন** terminal খুলে `claude --version` চালান।

💡 PowerShell আর CMD কীভাবে চিনবেন: PowerShell দেখায় `PS C:\Users\You>`। যদি *"'irm' is not recognized"* দেখেন, তাহলে আপনি CMD-তে আছেন।

### 🪟 WSL 2 সহ Windows (Linux-ধাঁচের development-এর জন্য সেরা)

```powershell
wsl --install          # একবার, তারপর reboot; Ubuntu install হয়
```
Start menu থেকে Ubuntu খুলে ভেতরে উপরের **Linux** command চালান।

### অন্যান্য option

- **npm** (Node.js 18+): `npm install -g @anthropic-ai/claude-code@latest` (কখনো `sudo` দিয়ে নয়)।
- **macOS:** একই `curl` command, বা `brew install --cask claude-code`।
- **IDE:** VS Code marketplace বা JetBrains marketplace থেকে "Claude Code" extension install করুন।

### Update

Native install নিজে নিজেই update হয়। হাতে করতে: `claude update`। WinGet: `winget upgrade Anthropic.ClaudeCode`।

## ৩. প্রথম login

```bash
cd ~/projects/my-app        # 🐧   অথবা   cd C:\Users\You\projects\my-app   🪟
claude
```

প্রথমবার Claude Code sign in করার জন্য browser খোলে। বাছুন:
- **Claude account** (Pro/Max/Team...): আপনার subscription-এর বরাদ্দ ব্যবহার করে।
- **Console account** (API): আপনার API credit থেকে token অনুযায়ী খরচ।

## ৪. আপনার প্রথম session: ধাপে ধাপে

একটা অনুশীলনের folder বানান:

```bash
mkdir ~/claude-practice && cd ~/claude-practice && git init && claude
```

তারপর এগুলো একটা একটা করে লিখুন (বাংলাতেও লিখতে পারেন) আর দেখুন Claude কী করে:

```text
> Create a small Python command-line to-do app that stores tasks in a JSON file.
  It should support add, list, done and delete. Include a README.

> Run it and show me that adding and listing works.

> Write tests with pytest and run them.

> Commit everything with a good commit message.
```

আপনি দেখবেন Claude **file edit প্রস্তাব করছে** (diff সহ) আর command চালাতে **অনুমতি চাইছে**। আপনি উত্তর দিতে পারেন:
- **Yes** (একবারের জন্য),
- **Yes, and don't ask again** এই project-এ এ ধরনের কাজের জন্য,
- **No**, আর বলে দিন এর বদলে কী করতে হবে।

## ৫. Interface: যা জানা দরকার

### Keyboard আর input

| Key / input | কাজ |
|---|---|
| `Enter` | পাঠানো |
| `Shift+Enter` (বা `\` তারপর Enter) | নতুন লাইন |
| `Esc` | Claude-কে এখনই থামানো (এ পর্যন্ত যা করেছে তা থাকে) |
| `Esc` `Esc` | Rewind: আগের কোনো message/অবস্থায় ফিরে যাওয়া |
| `Shift+Tab` | Mode বদলানো: normal → auto-accept edits → **plan mode** |
| `@` | File বা folder উল্লেখ: `@src/app.py explain this` |
| `!` | নিজে একটা shell command চালানো: `! git status` |
| `/` | Slash command (নিচে) |
| `Ctrl+C` দুবার / `/exit` | বের হওয়া |
| Up arrow | আগের prompt |
| Image paste / file টেনে আনা | Claude screenshot আর mockup দেখতে পারে |

### জরুরি slash command

| Command | কাজ |
|---|---|
| `/help` | Command-এর list |
| `/init` | Project বিশ্লেষণ করে একটা `CLAUDE.md` memory file বানায় |
| `/clear` | নতুন কথোপকথন (token বাঁচায়; কাজের মাঝে ব্যবহার করুন) |
| `/compact` | Context খালি করতে কথোপকথন summary করে |
| `/context` | Context window কী দিয়ে ভরছে দেখায় |
| `/model` | Model বদলানো (Opus, Sonnet, Haiku...) |
| `/effort` | Claude কতটা গভীরভাবে ভাববে সেট করা (low → max) |
| `/usage` | আপনার plan-এর usage / limit দেখা |
| `/resume` | আগের কোনো session আবার ধরা |
| `/memory` | Memory (CLAUDE.md) file edit |
| `/permissions` | Claude কী কী জিজ্ঞেস না করে করতে পারে দেখা ও edit |
| `/config` | Settings (theme, auto-update channel ইত্যাদি) |
| `/mcp` | MCP server পরিচালনা (Module 12) |
| `/agents` | Subagent পরিচালনা (Module 11) |
| `/review` | আপনার পরিবর্তনের code review চাওয়া |
| `/login`, `/logout` | Account বদলানো |

### কাজের command-line flag

```bash
claude                       # interactive session
claude "explain this repo"   # প্রথম prompt দিয়ে শুরু
claude -c                    # সবচেয়ে সাম্প্রতিক session চালিয়ে যাওয়া
claude -r                    # কোন session আবার ধরবেন তা বাছা
claude -p "summarize README.md"   # print mode: উত্তর দিয়ে বের হয়ে যায় (script-এর জন্য)
claude --model sonnet        # শুরুতেই model বাছা
claude doctor                # installation-এর সমস্যা নির্ণয়
```

## ৬. Plan mode: আগে ভাবো, তারপর করো

**Plan mode** না দেখা পর্যন্ত `Shift+Tab` চাপুন। Claude তখন শুধু পড়বে আর অনুসন্ধান করবে, তারপর একটা পরিকল্পনা দেখাবে। কোনো file বদলানোর আগে আপনি পরিকল্পনা অনুমোদন বা edit করবেন।

ছোট fix-এর চেয়ে বড় যেকোনো কিছুর জন্য ব্যবহার করুন: *"এই app-এ user login যোগ করার পরিকল্পনা করো।"*

## ৭. সোনালি workflow: Explore → Plan → Code → Verify → Commit

```text
1. Explore: "Read the code related to payments. Don't change anything yet. Explain how it works."
2. Plan:    (plan mode) "Plan how to add PayPal as a second payment method."
3. Code:    "Implement step 1 of the plan."
4. Verify:  "Run the tests and the linter; fix anything that fails."
5. Commit:  "Commit with a clear message and open a pull request."
```

💡 Claude-কে **নিজের কাজ যাচাই করার** একটা উপায় দেওয়া (test, build, screenshot, প্রত্যাশিত output) মান বাড়ানোর সবচেয়ে বড় উপায়।

## ৮. যারা programmer নন তাদের জন্য Claude Code-এর ব্যবহার

Claude Code এসব কাজেও দারুণ:
- **Sysadmin:** *"nginx কেন চালু হচ্ছে না দেখে config ঠিক করো"*, *"/var/www-এর জন্য ৭ দিনের rotation সহ একটা backup script আর একটা cron entry লেখো।"*
- **Data:** *"এই folder-এর সব CSV মিলাও, পরিষ্কার করো, একটা summary chart বানাও।"*
- **লেখালেখি:** markdown file-এর একটা folder-ও একটা "repo": *"এই note গুলো chapter আর table of contents সহ একটা বইয়ের মতো সাজাও।"*
- **শেখা:** *"এই project-টা আমাকে এমনভাবে বোঝাও যেন আমি programming-এ নতুন। Folder structure দিয়ে শুরু করো।"*

## ৯. নিরাপত্তার মূল কথা

- আপনি অনুমতি না দিলে Claude command চালানো বা file edit করার আগে জিজ্ঞেস করে। **অনুমোদনের আগে পড়ুন**, বিশেষ করে `rm`, `sudo`, `git push --force`, database command।
- **git** ব্যবহার করুন: প্রায়ই commit করুন, যাতে যেকোনো পরিবর্তন ফেরানো যায় (`git diff`, `git restore`)।
- Claude Code root/Administrator হিসেবে চালাবেন না।
- Secret repo-র বাইরে রাখুন; যে folder-এ চালু করেন Claude সেখানকার file পড়তে পারে।
- Linux/WSL 2/macOS-এ command-এর বাড়তি সুরক্ষার জন্য **sandboxing** চালু করতে পারেন।

## ১০. দ্রুত সমস্যা সমাধান table

| সমস্যা | সমাধান |
|---|---|
| `claude: command not found` | নতুন terminal খুলুন; `~/.local/bin` (Linux) বা install directory (Windows) PATH-এ যোগ করুন; `claude doctor` চালান |
| Login loop / ভুল account | `/logout` তারপর `/login` |
| "Usage limit reached" | Reset-এর অপেক্ষা করুন (দেখানো হয়), ছোট model-এ যান, `/compact`, বা API credit ব্যবহার করুন |
| Claude একই জায়গায় ঘুরছে | `Esc`, তারপর `/clear` করে আরও বিস্তারিত সহ কাজটা আবার বলুন, বা plan mode ব্যবহার করুন |
| Windows: Bash tool নেই | Git for Windows install করুন বা settings-এ `CLAUDE_CODE_GIT_BASH_PATH` সেট করুন |

---

## 🛠 Hands-on

1. আপনার OS-এ Claude Code install করে `claude doctor` চালান।
2. অংশ ৪-এর to-do app-এর ধাপগুলো করুন।
3. ওই folder-এ `/init` চালিয়ে তৈরি হওয়া `CLAUDE.md` পড়ুন।
4. **Plan mode** দিয়ে একটা feature যোগ করুন ("task-এর due date"), plan অনুমোদন করুন, implement, test, commit করুন।
5. পছন্দ না হওয়া একটা পরিবর্তনের পর `Esc Esc` দিয়ে rewind করে দেখুন।
6. আপনার shell থেকে `claude -p "list 3 improvements for this project"` চালান।

## ✅ Checkpoint

- [ ] Claude Code install করা আছে আর `claude doctor` পরিষ্কার।
- [ ] অন্তত ১০টা slash command আর মূল shortcut গুলো জানি।
- [ ] Plan mode আর Explore → Plan → Code → Verify → Commit flow ব্যবহার করেছি।
- [ ] Permission prompt বুঝি আর git-কে নিরাপত্তা জাল হিসেবে ব্যবহার করি।

**পরবর্তী:** [Module 11: Claude Code advanced](11-claude-code-advanced.md)
