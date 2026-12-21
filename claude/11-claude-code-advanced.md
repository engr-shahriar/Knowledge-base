# Module 11: Claude Code Advanced

> **কেন এটা জরুরি:** এখান থেকেই আপনি Claude Code "ব্যবহার করা" থেকে "engineer করা"-য় যান: স্থায়ী project knowledge, নিরাপদ permission, স্বয়ংক্রিয় যাচাই, বিশেষজ্ঞ সহকারী, আর script ও CI-তে মানুষের উপস্থিতি ছাড়াই চালানো।

**সময়:** ৩ ঘণ্টা · **Level:** Builder → Expert · **পূর্বশর্ত:** Module 10

---

## ১. Memory: CLAUDE.md file

`CLAUDE.md` হলো একটা markdown file, যা Claude Code **প্রতিটা session-এর শুরুতে** পড়ে। এটা আপনার project-এর স্থায়ী briefing।

| File | পরিধি | Share হয়? |
|---|---|---|
| `~/.claude/CLAUDE.md` | আপনার সব project (ব্যক্তিগত পছন্দ) | না |
| `<repo>/CLAUDE.md` | এই project | হ্যাঁ, commit করুন |
| `<repo>/CLAUDE.local.md` | এই project, শুধু আপনি | না (`.gitignore`-এ যোগ করুন) |
| `<repo>/some/subfolder/CLAUDE.md` | Claude ওই folder-এ কাজ করলে load হয় | হ্যাঁ |

**এতে কী রাখবেন (ছোট রাখুন: প্রতিটা লাইন প্রতি session-এ token খরচ করে)**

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

💡 `/init` আপনার জন্য একটা খসড়া বানিয়ে দেয়। সেটা ছেঁটে ছোট করুন। যখনই দেখবেন একই নির্দেশনা বারবার দিচ্ছেন, একটা লাইন যোগ করুন। `@path/to/file.md` দিয়ে অন্য file import করা যায়। ব্যক্তিগত `~/.claude/CLAUDE.md`-এ লিখে রাখতে পারেন: *"আমাকে বাংলায় ব্যাখ্যা দিও, code আর commit message ইংরেজিতে।"*

## ২. Settings আর permission

Settings হলো JSON file:

| File | পরিধি |
|---|---|
| `~/.claude/settings.json` | আপনি, সব project |
| `<repo>/.claude/settings.json` | Project, git দিয়ে share হয় |
| `<repo>/.claude/settings.local.json` | Project, শুধু আপনি (git-ignored) |
| Managed settings | আপনার IT admin সেট করেন; সবকিছুকে override করে |

**Permission rule** ঠিক করে Claude জিজ্ঞেস না করে কী করতে পারবে:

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

**Permission mode** (`Shift+Tab` দিয়ে বদলান বা `defaultMode` সেট করুন):

| Mode | আচরণ |
|---|---|
| Default | Edit আর command-এর আগে জিজ্ঞেস করে |
| Accept edits | জিজ্ঞেস না করে file edit করে, command-এর আগে এখনও জিজ্ঞেস করে |
| Plan | শুধু পড়ে, একটা পরিকল্পনা দেয় |
| Auto | একটা safety classifier রুটিন কাজ অনুমোদন করে আর ঝুঁকিপূর্ণ কাজ আটকায় (যেখানে আছে) |
| Bypass permissions | কখনো জিজ্ঞেস করে না। ⚠️ শুধু ফেলে দেওয়া যায় এমন container/VM-এ |

## ৩. Hooks: ঘটনায় স্বয়ংক্রিয় কাজ

Hook হলো shell command যা নির্দিষ্ট মুহূর্তে চলে। CLAUDE.md-এর instruction (যা Claude-এর মানা *উচিত*) থেকে আলাদা, hook *সবসময়* চলে।

| Event | কখন চলে | উদাহরণ ব্যবহার |
|---|---|---|
| `PreToolUse` | Tool চলার আগে (আটকাতে পারে) | `.env` edit আটকানো; `rm -rf` আটকানো |
| `PostToolUse` | Tool সফল হওয়ার পর | Edit হওয়া file স্বয়ংক্রিয়ভাবে format |
| `UserPromptSubmit` | আপনি prompt পাঠালে | Context যোগ, prompt-এ secret আটকানো |
| `Stop` | Claude একটা turn শেষ করলে | Test চালানো; notification পাঠানো |
| `SessionStart` | Session শুরুতে | আজকের ticket context-এ load |
| `Notification` | Claude-এর আপনার input লাগলে | Desktop notification |

**উদাহরণ: প্রতিটা edit-এর পর Python স্বয়ংক্রিয়ভাবে format** (`.claude/settings.json`):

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

**উদাহরণ: secret file-এ edit আটকানো**, এমন একটা script দিয়ে যা tool call (stdin-এ JSON) পড়ে আর আটকাতে exit code `2` দেয়:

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

🪟 Windows-এ install অনুযায়ী `python` বা `py` ব্যবহার করুন; JSON-এ backslash সহ path escape করতে হয় (`"C:\\tools\\x.py"`)। Claude Code-এর ভেতরে hook দেখতে `/hooks` ব্যবহার করুন।

## ৪. Subagents: বিশেষজ্ঞ সহকারী

একটা **subagent** হলো আলাদা একটা Claude, যার নিজস্ব instruction, tool আর **নিজস্ব context window** আছে। মূল Claude একটা কাজ হস্তান্তর করে, subagent কাজ করে, আর শুধু তার summary ফিরে আসে। এতে আপনার মূল কথোপকথন ছোট আর কেন্দ্রীভূত থাকে।

`/agents` দিয়ে বানান, অথবা file হিসেবে `.claude/agents/<name>.md` (project) বা `~/.claude/agents/<name>.md` (ব্যক্তিগত):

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

ব্যবহার: *"আমার শেষ পরিবর্তনগুলোতে code-reviewer agent চালাও।"* Description মিলে গেলে Claude নিজেও স্বয়ংক্রিয়ভাবে হস্তান্তর করে। Claude Code-এ built-in subagent-ও আছে (যেমন বড় codebase খোঁজার জন্য *Explore* agent)।

💡 ভালো subagent: researcher/explorer, test-writer, reviewer, docs-writer, migration-checker। যে agent-এর কিছু বদলানো উচিত নয় তাকে শুধু read-only tool দিন।

## ৫. Custom slash command = skill

`.claude/skills/<name>/SKILL.md`-এর যেকোনো skill (Module 07) একটা slash command `/name`-ও। `$ARGUMENTS` দিয়ে argument ব্যবহার করুন:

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

চালান: `/fix-issue 142`। (পুরনো ধাঁচের `.claude/commands/*.md` file-ও এখনও চলে।)

## ৬. Plugins আর marketplace

একটা **plugin** skill, subagent, hook আর MCP server একসাথে প্যাকেজ করে, যাতে পুরো একটা setup share করা যায়।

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
/plugin marketplace add owner/repo         # একটা marketplace যোগ (একটা GitHub repo)
/plugin install plugin-name@marketplace    # install
```

Team গুলো একটা internal marketplace repo প্রকাশ করে, যাতে সবাই একই skill, agent আর hook পায়।

## ৭. Claude Code-এ MCP server

Database, issue tracker, browser, doc ইত্যাদি connect করুন। এক ঝলক (সম্পূর্ণ guide Module 12-এ):

```bash
claude mcp add --transport http my-remote https://example.com/mcp   # একটা remote server (URL vendor-এর docs থেকে)
claude mcp add notes -- npx -y @modelcontextprotocol/server-filesystem ~/notes   # একটা local server
claude mcp list
```

## ৮. Headless mode: script-এ Claude Code

`-p` (print mode) একটা কাজ non-interactively চালিয়ে বের হয়ে যায়। Script, cron আর CI-এর জন্য উপযুক্ত।

```bash
# সাধারণ
claude -p "Summarize the changes in the last 10 commits" > changes.md

# Program-এর জন্য JSON output
claude -p "List TODO comments as JSON array" --output-format json

# কী করতে পারবে তা সীমিত করা
claude -p "Fix lint errors in src/" --allowedTools "Read,Edit,Bash(npm run lint:*)"

# Input pipe করা
cat error.log | claude -p "Explain the root cause of these errors"
```

🐧 **Cron উদাহরণ** (প্রতিদিন সকাল ৭টায় report):
```bash
0 7 * * * cd /srv/app && /home/you/.local/bin/claude -p "Check logs/ for errors in the last 24h and write report-$(date +\%F).md" --allowedTools "Read,Write,Bash(grep:*)" >> /var/log/claude-cron.log 2>&1
```

🪟 **Windows Task Scheduler:** এমন একটা task বানান যা `powershell.exe -Command "cd C:\app; claude -p '...' --allowedTools 'Read,Write'"` চালায়।

## ৯. GitHub-এ Claude Code (CI)

Claude Code-এর ভেতর থেকে GitHub app install করুন: `/install-github-app` চালান। তারপর issue আর PR-এ লিখতে পারবেন `@claude fix this` বা `@claude review`। একটা workflow file দেখতে এরকম:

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

আপনার API key repository secret হিসেবে রাখুন (Settings → Secrets and variables → Actions)। বর্তমান option দেখতে https://github.com/anthropics/claude-code-action দেখুন।

## ১০. Web-এ Claude Code আর সমান্তরাল কাজ

- **claude.ai/code** আপনার GitHub repo-তে Anthropic-এর cloud-এ Claude Code চালায়: browser বা ফোন থেকে কাজ শুরু করুন, একসাথে কয়েকটা চালান, শেষে একটা PR পান।
- **Local-এ সমান্তরালভাবে:** **git worktree** ব্যবহার করুন, যাতে দুটো Claude session একই file edit না করে:

```bash
git worktree add ../myapp-feature-a -b feature-a
git worktree add ../myapp-bugfix -b bugfix-123
# প্রতিটা folder-এ একটা terminal খুলে `claude` চালান
```

## ১১. Expert অভ্যাস

1. **Context পরিচ্ছন্নতা:** প্রতি কাজে `/clear`; বড় search-এ subagent; পরীক্ষা করতে `/context`।
2. **যাচাইয়ের loop:** Claude-কে সবসময় test, build, linter বা screenshot দিন মিলিয়ে দেখার জন্য।
3. **ছোট ধাপ, ঘনঘন commit।** Review সহজ, ফেরানো সহজ।
4. **বড় feature-এর জন্য আগে spec লিখুন** (`SPEC.md`), তারপর "SPEC.md ধাপে ধাপে implement করো, হতে হতে item টিক দাও"।
5. **বারবার করা সংশোধনকে CLAUDE.md-এর লাইন, hook বা skill-এ পরিণত করুন।**
6. **প্রতিটা কাজে model আর effort বাছুন** (`/model`, `/effort`); কঠিন debugging-এ বেশি effort, রুটিন edit-এ কম।
7. **Merge করার আগে প্রতিবার নিজে diff review করুন।**

---

## 🛠 Hands-on

1. একটা আসল project-এর জন্য ছোট একটা `CLAUDE.md` (≤ ৪০ লাইন) লিখুন।
2. `.claude/settings.json`-এ `allow` আর `deny` rule যোগ করুন; deny করা কাজ আটকাচ্ছে কিনা নিশ্চিত হন।
3. একটা `PostToolUse` formatting hook আর একটা `PreToolUse` সুরক্ষা hook যোগ করুন। দুটোই পরীক্ষা করুন।
4. একটা `code-reviewer` subagent বানিয়ে আপনার শেষ পরিবর্তনে চালান।
5. `$ARGUMENTS` সহ `/fix-issue`-ধাঁচের একটা skill বানান।
6. এক লাইনের একটা `claude -p` script লিখে schedule করুন (cron বা Task Scheduler)।
7. (ঐচ্ছিক) একটা test repo-তে GitHub Action সেট করে একটা issue-তে `@claude` উল্লেখ করুন।

## ✅ Checkpoint

- [ ] CLAUDE.md-এর স্তরবিন্যাস ব্যাখ্যা করতে পারি আর এটা ছোট রাখি।
- [ ] Permission rule লিখতে পারি আর permission mode গুলো জানি।
- [ ] অন্তত দুটো hook লিখেছি।
- [ ] একটা subagent আর একটা skill-ভিত্তিক slash command বানিয়েছি।
- [ ] Script, cron আর CI-তে Claude Code headless চালাতে পারি।

**পরবর্তী:** [Module 12: MCP](12-mcp.md)
