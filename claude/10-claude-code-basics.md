# Module 10: Claude Code Basics

> **Why this matters:** Claude Code is Claude as a hands-on agent. It reads your project, runs commands, edits files, runs tests and uses git, while you supervise. It's the most powerful way to use Claude, and you don't need to be a professional programmer to benefit.

**Time:** 2 hours · **Level:** Builder · **Needs:** Pro/Max/Ultra/Team/Enterprise plan **or** an API (Console) account. The free plan does not include Claude Code.

---

## 1. What is Claude Code?

An **agentic coding tool**: you describe what you want, and Claude:

1. Explores your files to understand the project.
2. Makes a plan.
3. Edits files, runs commands (build, tests, git), reads the output.
4. Fixes what broke and repeats until done.
5. Asks your permission before risky actions.

**Where you can use it**

| Surface | How |
|---|---|
| **Terminal (CLI)** | `claude` command on Linux, Windows, macOS: the most complete |
| **IDE** | VS Code / Cursor extension, JetBrains plugin: diffs inside your editor |
| **Desktop app** | *Code* tab: graphical, no terminal needed |
| **Web** | claude.ai/code: runs in the cloud on your GitHub repos, from any browser or your phone |
| **CI / automation** | GitHub Actions, headless `claude -p` (Module 11) |

## 2. Install

### 🐧 Linux (Ubuntu, Debian, Fedora, Alpine...) and WSL

Requirements: 4 GB+ RAM, Ubuntu 20.04+ / Debian 10+ / Alpine 3.19+, internet.

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Open a **new** terminal, then check:

```bash
claude --version
claude doctor          # checks your installation and settings
```

If you get `command not found`, add `~/.local/bin` to your PATH:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

Package-manager alternatives (signed repos): `apt`, `dnf`, `apk`. See https://code.claude.com/docs/en/setup.

### 🪟 Windows 10/11 (native)

1. (Recommended) install **Git for Windows** from https://git-scm.com/downloads/win so Claude can use Git Bash. Without it, Claude uses PowerShell.
2. Open **PowerShell** (not as Administrator) and run:

```powershell
irm https://claude.ai/install.ps1 | iex
```

Or from **CMD**:

```batch
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

Or with **WinGet**:

```powershell
winget install Anthropic.ClaudeCode
```

3. Open a **new** terminal and run `claude --version`.

💡 How to tell PowerShell from CMD: PowerShell shows `PS C:\Users\You>`. If you see *"'irm' is not recognized"*, you're in CMD.

### 🪟 Windows with WSL 2 (best for Linux-style development)

```powershell
wsl --install          # once, then reboot; installs Ubuntu
```
Open Ubuntu from the Start menu and use the **Linux** command above inside it.

### Other options

- **npm** (Node.js 18+): `npm install -g @anthropic-ai/claude-code@latest` (never with `sudo`).
- **macOS:** same `curl` command, or `brew install --cask claude-code`.
- **IDE:** install the "Claude Code" extension from the VS Code marketplace or JetBrains marketplace.

### Updating

Native installs auto-update. Manual: `claude update`. WinGet: `winget upgrade Anthropic.ClaudeCode`.

## 3. First login

```bash
cd ~/projects/my-app        # 🐧   or   cd C:\Users\You\projects\my-app   🪟
claude
```

The first time, Claude Code opens a browser to sign in. Choose:
- **Claude account** (Pro/Max/Team...): uses your subscription's allowance.
- **Console account** (API): pay-per-token from your API credits.

## 4. Your first session: a guided walkthrough

Make a practice folder:

```bash
mkdir ~/claude-practice && cd ~/claude-practice && git init && claude
```

Then type these, one at a time, and watch what Claude does:

```text
> Create a small Python command-line to-do app that stores tasks in a JSON file.
  It should support add, list, done and delete. Include a README.

> Run it and show me that adding and listing works.

> Write tests with pytest and run them.

> Commit everything with a good commit message.
```

You'll see Claude **propose file edits** (with a diff) and **ask permission** to run commands. You can answer:
- **Yes** (once),
- **Yes, and don't ask again** for this kind of action in this project,
- **No**, and tell it what to do instead.

## 5. The interface: what you need to know

### Keyboard and input

| Key / input | Does |
|---|---|
| `Enter` | Send |
| `Shift+Enter` (or `\` then Enter) | New line |
| `Esc` | Stop Claude right now (it keeps what it did so far) |
| `Esc` `Esc` | Rewind: go back to an earlier message/state |
| `Shift+Tab` | Cycle modes: normal → auto-accept edits → **plan mode** |
| `@` | Mention a file or folder: `@src/app.py explain this` |
| `!` | Run a shell command yourself: `! git status` |
| `/` | Slash commands (below) |
| `Ctrl+C` twice / `/exit` | Quit |
| Up arrow | Previous prompts |
| Paste an image / drag a file | Claude can see screenshots and mockups |

### Essential slash commands

| Command | What it does |
|---|---|
| `/help` | List commands |
| `/init` | Analyze the project and create a `CLAUDE.md` memory file |
| `/clear` | Fresh conversation (saves tokens; use between tasks) |
| `/compact` | Summarize the conversation to free context |
| `/context` | See what's filling the context window |
| `/model` | Switch model (Opus, Sonnet, Haiku...) |
| `/effort` | Set how hard Claude thinks (low → max) |
| `/usage` | See your plan usage / limits |
| `/resume` | Pick up an earlier session |
| `/memory` | Edit memory (CLAUDE.md) files |
| `/permissions` | See and edit what Claude may do without asking |
| `/config` | Settings (theme, auto-update channel, etc.) |
| `/mcp` | Manage MCP servers (Module 12) |
| `/agents` | Manage subagents (Module 11) |
| `/review` | Ask for a code review of your changes |
| `/login`, `/logout` | Switch accounts |

### Useful command-line flags

```bash
claude                       # interactive session
claude "explain this repo"   # start with a first prompt
claude -c                    # continue the most recent session
claude -r                    # choose a session to resume
claude -p "summarize README.md"   # print mode: answer and exit (scripts)
claude --model sonnet        # choose model at start
claude doctor                # diagnose installation
```

## 6. Plan mode: think first, then act

Press `Shift+Tab` until you see **plan mode**. Claude will only read and investigate, then present a plan. You approve or edit the plan before any file changes.

Use it for anything bigger than a small fix: *"Plan how to add user login to this app."*

## 7. The golden workflow: Explore → Plan → Code → Verify → Commit

```text
1. Explore: "Read the code related to payments. Don't change anything yet. Explain how it works."
2. Plan:    (plan mode) "Plan how to add PayPal as a second payment method."
3. Code:    "Implement step 1 of the plan."
4. Verify:  "Run the tests and the linter; fix anything that fails."
5. Commit:  "Commit with a clear message and open a pull request."
```

💡 Giving Claude a way to **check its own work** (tests, a build, a screenshot, an expected output) is the biggest quality booster.

## 8. Non-programmer uses of Claude Code

Claude Code is also great for:
- **Sysadmin:** *"Check why nginx won't start and fix the config"*, *"Write a backup script for /var/www with 7-day rotation and a cron entry."*
- **Data:** *"Merge all CSVs in this folder, clean them, produce a summary chart."*
- **Writing:** a folder of markdown files is a "repo" too: *"Restructure these notes into a book with chapters and a table of contents."*
- **Learning:** *"Explain this project to me as if I'm new to programming. Start with the folder structure."*

## 9. Safety basics

- Claude asks before running commands or editing files, unless you allowed it. **Read before approving**, especially `rm`, `sudo`, `git push --force`, database commands.
- Use **git**: commit often, so any change can be undone (`git diff`, `git restore`).
- Don't run Claude Code as root/Administrator.
- Keep secrets out of the repo; Claude can read files in the folder you start it in.
- On Linux/WSL 2/macOS you can enable **sandboxing** for extra isolation of commands.

## 10. Troubleshooting quick table

| Problem | Fix |
|---|---|
| `claude: command not found` | Open a new terminal; add `~/.local/bin` (Linux) or the install dir (Windows) to PATH; run `claude doctor` |
| Login loop / wrong account | `/logout` then `/login` |
| "Usage limit reached" | Wait for reset (shown), switch to a smaller model, `/compact`, or use API credits |
| Claude goes in circles | `Esc`, then `/clear` and restate the task with more detail, or use plan mode |
| Windows: Bash tool missing | Install Git for Windows or set `CLAUDE_CODE_GIT_BASH_PATH` in settings |

---

## 🛠 Hands-on

1. Install Claude Code on your OS and run `claude doctor`.
2. Do the to-do app walkthrough in section 4.
3. Use `/init` in that folder and read the `CLAUDE.md` it creates.
4. Use **plan mode** to add a feature ("due dates for tasks"), approve the plan, implement, test, commit.
5. Try `Esc Esc` to rewind after a change you don't like.
6. Run `claude -p "list 3 improvements for this project"` from your shell.

## ✅ Checkpoint

- [ ] Claude Code is installed and `claude doctor` is clean.
- [ ] I know at least 10 slash commands and the key shortcuts.
- [ ] I've used plan mode and the Explore → Plan → Code → Verify → Commit flow.
- [ ] I understand permission prompts and use git as my safety net.

**Next:** [Module 11: Claude Code advanced](11-claude-code-advanced.md)
