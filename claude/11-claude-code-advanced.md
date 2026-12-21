# Module 11: Claude Code Advanced

> **Why this matters:** This is where you go from "using" Claude Code to "engineering" it: giving it lasting project knowledge, safe permissions, automatic checks, specialist helpers, and running it unattended in scripts and CI.

**Time:** 3 hours · **Level:** Builder → Expert · **Prereq:** Module 10

---

## 1. Memory: CLAUDE.md files

`CLAUDE.md` is a markdown file Claude Code reads **at the start of every session**. It's your project's permanent briefing.

| File | Scope | Shared? |
|---|---|---|
| `~/.claude/CLAUDE.md` | All your projects (personal preferences) | No |
| `<repo>/CLAUDE.md` | This project | Yes, commit it |
| `<repo>/CLAUDE.local.md` | This project, only you | No (add to `.gitignore`) |
| `<repo>/some/subfolder/CLAUDE.md` | Loaded when Claude works in that folder | Yes |

**What to put in it (keep it short: every line costs tokens every session)**

```markdown
# Project: Inventory API

## Commands
- Install: `pip install -r requirements.txt`
- Run: `uvicorn app.main:app --reload`
- Test: `pytest -q`   (run tests after every change)
- Lint: `ruff check . --fix`

## Architecture
- app/routes: HTTP endpoints only, no business logic
- app/services: business logic
- app/models: SQLAlchemy models; migrations in alembic/

## Conventions
- Type hints everywhere. Pydantic v2 for schemas.
- Never commit to main; create a branch per task.

## Gotchas
- Tests need `DATABASE_URL=sqlite:///test.db`.
```

💡 `/init` drafts one for you. Edit it down. Add a line every time you find yourself repeating an instruction. You can import other files with `@path/to/file.md`.

## 2. Settings and permissions

Settings are JSON files:

| File | Scope |
|---|---|
| `~/.claude/settings.json` | You, all projects |
| `<repo>/.claude/settings.json` | Project, shared via git |
| `<repo>/.claude/settings.local.json` | Project, just you (git-ignored) |
| Managed settings | Set by your IT admin; override everything |

**Permission rules** decide what Claude can do without asking:

```json
{
  "permissions": {
    "allow": [
      "Bash(npm run test:*)",
      "Bash(git status)",
      "Bash(git diff:*)",
      "Read(./src/**)",
      "Edit(./src/**)"
    ],
    "ask": [
      "Bash(git push:*)"
    ],
    "deny": [
      "Read(./.env)",
      "Read(./secrets/**)",
      "Bash(rm -rf:*)",
      "Bash(curl:*)"
    ]
  }
}
```

**Permission modes** (cycle with `Shift+Tab` or set `defaultMode`):

| Mode | Behavior |
|---|---|
| Default | Asks before edits and commands |
| Accept edits | Edits files without asking, still asks for commands |
| Plan | Read-only, produces a plan |
| Auto | A safety classifier approves routine actions and blocks risky ones (where available) |
| Bypass permissions | Never asks. ⚠️ Only in a disposable container/VM |

## 3. Hooks: automatic actions on events

Hooks are shell commands that run at specific moments. Unlike instructions in CLAUDE.md (which Claude *should* follow), hooks *always* run.

| Event | Fires | Example use |
|---|---|---|
| `PreToolUse` | Before a tool runs (can block it) | Block edits to `.env`; block `rm -rf` |
| `PostToolUse` | After a tool succeeds | Auto-format the edited file |
| `UserPromptSubmit` | When you send a prompt | Add context, block secrets in prompts |
| `Stop` | When Claude finishes a turn | Run tests; send a notification |
| `SessionStart` | At session start | Load today's tickets into context |
| `Notification` | When Claude needs your input | Desktop notification |

**Example: auto-format Python after every edit** (`.claude/settings.json`):

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "ruff format . --quiet" }
        ]
      }
    ]
  }
}
```

**Example: block edits to secret files** with a script that reads the tool call (JSON on stdin) and exits with code `2` to block:

`.claude/hooks/protect.py`
```python
import json, sys
data = json.load(sys.stdin)
path = data.get("tool_input", {}).get("file_path", "")
if any(p in path for p in (".env", "secrets/", ".pem")):
    print(f"Blocked: {path} is protected", file=sys.stderr)
    sys.exit(2)          # exit 2 = block, message is shown to Claude
sys.exit(0)
```

```json
{
  "hooks": {
    "PreToolUse": [
      { "matcher": "Edit|Write|Read",
        "hooks": [{ "type": "command", "command": "python .claude/hooks/protect.py" }] }
    ]
  }
}
```

🪟 On Windows use `python` or `py` as installed; paths with backslashes need escaping in JSON (`"C:\\tools\\x.py"`). Use `/hooks` inside Claude Code to view hooks.

## 4. Subagents: specialist helpers

A **subagent** is a separate Claude with its own instructions, tools and **its own context window**. The main Claude delegates a job, the subagent works, and only its summary comes back. This keeps your main conversation small and focused.

Create with `/agents`, or as a file `.claude/agents/<name>.md` (project) or `~/.claude/agents/<name>.md` (personal):

```markdown
---
name: code-reviewer
description: Reviews code changes for bugs, security issues and readability. Use proactively after significant code changes.
tools: Read, Grep, Glob, Bash
model: sonnet
---
You are a senior code reviewer. When invoked:
1. Run `git diff` to see recent changes.
2. Check for bugs, security problems (injection, secrets, auth), missing tests, unclear names.
3. Report findings grouped as Critical / Warning / Suggestion, each with file:line and a fix.
Do not edit files.
```

Use it: *"Use the code-reviewer agent on my last changes."* Claude also delegates automatically when the description matches. Claude Code has built-in subagents too (e.g. an *Explore* agent for searching big codebases).

💡 Good subagents: researcher/explorer, test-writer, reviewer, docs-writer, migration-checker. Give read-only tools to agents that shouldn't change things.

## 5. Custom slash commands = skills

Any skill in `.claude/skills/<name>/SKILL.md` (Module 07) is also a slash command `/name`. Use arguments with `$ARGUMENTS`:

`.claude/skills/fix-issue/SKILL.md`
```markdown
---
name: fix-issue
description: Fix a GitHub issue end to end. Use when asked to fix an issue by number.
---
Fix GitHub issue #$ARGUMENTS:
1. Read it with `gh issue view $ARGUMENTS`.
2. Find the relevant code, write a failing test, fix it, run all tests.
3. Commit with message "Fix #$ARGUMENTS: <summary>" on a new branch.
```

Run: `/fix-issue 142`. (Older-style `.claude/commands/*.md` files still work.)

## 6. Plugins and marketplaces

A **plugin** packages skills, subagents, hooks and MCP servers so you can share a whole setup.

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json       ← {"name": "my-plugin", "version": "1.0.0", "description": "..."}
├── skills/
├── agents/
├── hooks/
└── .mcp.json
```

```text
/plugin                                    # browse/manage
/plugin marketplace add owner/repo         # add a marketplace (a GitHub repo)
/plugin install plugin-name@marketplace    # install
```

Teams publish an internal marketplace repo so everyone gets the same skills, agents and hooks.

## 7. MCP servers in Claude Code

Connect databases, issue trackers, browsers, docs, etc. Quick taste (full guide in Module 12):

```bash
claude mcp add --transport http my-remote https://example.com/mcp   # a remote server (URL from the vendor's docs)
claude mcp add notes -- npx -y @modelcontextprotocol/server-filesystem ~/notes   # a local server
claude mcp list
```

## 8. Headless mode: Claude Code in scripts

`-p` (print mode) runs one task non-interactively and exits. Perfect for scripts, cron and CI.

```bash
# Simple
claude -p "Summarize the changes in the last 10 commits" > changes.md

# JSON output for programs
claude -p "List TODO comments as JSON array" --output-format json

# Limit what it can do
claude -p "Fix lint errors in src/" --allowedTools "Read,Edit,Bash(npm run lint:*)"

# Pipe input in
cat error.log | claude -p "Explain the root cause of these errors"
```

🐧 **Cron example** (daily report at 7 AM):
```bash
0 7 * * * cd /srv/app && /home/you/.local/bin/claude -p "Check logs/ for errors in the last 24h and write report-$(date +\%F).md" --allowedTools "Read,Write,Bash(grep:*)" >> /var/log/claude-cron.log 2>&1
```

🪟 **Windows Task Scheduler:** create a task that runs `powershell.exe -Command "cd C:\app; claude -p '...' --allowedTools 'Read,Write'"`.

## 9. Claude Code in GitHub (CI)

Install the GitHub app from inside Claude Code: run `/install-github-app`. Then in issues and PRs you can write `@claude fix this` or `@claude review`. A workflow file looks like:

```yaml
# .github/workflows/claude.yml
name: Claude
on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]
jobs:
  claude:
    if: contains(github.event.comment.body, '@claude')
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write
      issues: write
    steps:
      - uses: actions/checkout@v4
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
```

Store your API key as a repository secret (Settings → Secrets and variables → Actions). Check https://github.com/anthropics/claude-code-action for current options.

## 10. Claude Code on the web and parallel work

- **claude.ai/code** runs Claude Code in Anthropic's cloud on your GitHub repos: start tasks from a browser or phone, run several in parallel, get a PR at the end.
- **Locally in parallel:** use **git worktrees** so two Claude sessions don't edit the same files:

```bash
git worktree add ../myapp-feature-a -b feature-a
git worktree add ../myapp-bugfix -b bugfix-123
# open a terminal in each folder and run `claude`
```

## 11. Expert habits

1. **Context hygiene:** `/clear` per task; subagents for big searches; `/context` to inspect.
2. **Verification loops:** always give Claude a test, build, linter or screenshot to check against.
3. **Small steps, frequent commits.** Easy to review, easy to undo.
4. **Write the spec first** for big features (`SPEC.md`), then "implement SPEC.md step by step, tick items off as you go".
5. **Turn repeated corrections into CLAUDE.md lines, hooks or skills.**
6. **Choose model and effort per task** (`/model`, `/effort`); higher effort for hard debugging, lower for routine edits.
7. **Review the diff** yourself before merging, every time.

---

## 🛠 Hands-on

1. Write a lean `CLAUDE.md` (≤ 40 lines) for a real project.
2. Add `allow` and `deny` rules in `.claude/settings.json`; confirm a denied action is blocked.
3. Add a `PostToolUse` formatting hook and a `PreToolUse` protection hook. Test both.
4. Create a `code-reviewer` subagent and run it on your last change.
5. Create a `/fix-issue`-style skill with `$ARGUMENTS`.
6. Write a one-line `claude -p` script and schedule it (cron or Task Scheduler).
7. (Optional) Set up the GitHub Action on a test repo and mention `@claude` in an issue.

## ✅ Checkpoint

- [ ] I can explain the CLAUDE.md hierarchy and keep it lean.
- [ ] I can write permission rules and know the permission modes.
- [ ] I've written at least two hooks.
- [ ] I've created a subagent and a skill-based slash command.
- [ ] I can run Claude Code headless in a script, cron and CI.

**Next:** [Module 12: MCP](12-mcp.md)
