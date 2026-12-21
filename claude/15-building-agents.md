# Module 15: Building Agents on Linux and Windows

> **Why this matters:** An agent doesn't just answer; it *works*: plans, uses tools, checks results and keeps going until the job is done. This module shows you every way to build one with Claude, and how to run it on a Linux server or a Windows desktop, safely.

**Time:** 4–6 hours · **Level:** Expert · **Prereq:** Modules 10–14

---

## 1. What makes something an "agent"?

```
            ┌──────────────────────────────────────┐
            │                GOAL                  │
            └──────────────────┬───────────────────┘
                               ▼
        ┌──────────► THINK: what should I do next? ──────────┐
        │                      │                             │
        │                      ▼                             │
        │          ACT: call a tool (read file, run          │
        │          command, search web, call API)            │
        │                      │                             │
        │                      ▼                             │
        └────────── OBSERVE: look at the result              │
                               │                             │
                     goal met? ├── no ───────────────────────┘
                               ▼ yes
                         REPORT the outcome
```

An agent = **model + tools + a loop + guardrails**. You saw the smallest version in Module 14 (the tool-use loop).

**Should you build an agent?** Only if the task is multi-step and hard to script in advance, the value justifies the extra cost, and mistakes can be caught (tests, review, undo). For "extract the title from this PDF", a single API call is better.

## 2. Four ways to build a Claude agent

| # | Approach | You write | Who runs it | Best for |
|---|---|---|---|---|
| 1 | **Claude Code (headless)** | A prompt + settings | Your machine | Automating tasks on your machine/server with zero code |
| 2 | **Claude Agent SDK** (Python/TypeScript) | A small program | Your machine/server | Custom agents with Claude Code's built-in tools (files, bash, web, MCP) |
| 3 | **Claude API + tool loop** | The loop and every tool | Your machine/server | Full control, your own tools only |
| 4 | **Claude Managed Agents** | Agent config + your tools | Anthropic hosts the loop and a sandbox | Long-running or scheduled agents without running infrastructure |

Rule of thumb: start with **1**; move to **2** when you need custom logic or an app; use **3** for tight control in a product; use **4** when you don't want to host anything.

## 3. Approach 1: Claude Code as an agent (no code)

You already know `claude -p` (Module 11). Combine it with a skill, permissions and a schedule and you have an agent.

**Example: daily server health agent (Linux)**

`~/agents/health/CLAUDE.md`
```markdown
You are a Linux server health agent. Each run:
1. Check disk (df -h), memory (free -m), load (uptime), failed services (systemctl --failed),
   and the last 200 lines of /var/log/syslog for errors.
2. Write report-YYYY-MM-DD.md in this folder: status (OK/WARN/CRIT), findings, suggested fixes.
3. Never change system state. Read-only commands only.
```

`~/agents/health/.claude/settings.json`
```json
{
  "permissions": {
    "allow": ["Bash(df:*)", "Bash(free:*)", "Bash(uptime)", "Bash(systemctl --failed)",
              "Bash(tail:*)", "Write(./report-*.md)"],
    "deny": ["Bash(sudo:*)", "Bash(rm:*)", "Bash(systemctl restart:*)"]
  }
}
```

Run it daily with cron:
```bash
crontab -e
# add:
30 6 * * * cd $HOME/agents/health && $HOME/.local/bin/claude -p "Run today's health check" >> run.log 2>&1
```

🪟 **Windows equivalent:** same folder idea, with PowerShell commands (`Get-PSDrive`, `Get-Counter`, `Get-EventLog -LogName System -Newest 200 -EntryType Error`) in `CLAUDE.md`, and a Task Scheduler job:

First save a small script, `%USERPROFILE%\agents\health\run.ps1`:

```powershell
Set-Location "$env:USERPROFILE\agents\health"
claude -p "Run the daily health check" *>> run.log
```

Then register it once (PowerShell):

```powershell
$script  = "$env:USERPROFILE\agents\health\run.ps1"
$action  = New-ScheduledTaskAction -Execute "powershell.exe" -Argument "-NoProfile -ExecutionPolicy Bypass -File `"$script`""
$trigger = New-ScheduledTaskTrigger -Daily -At 6:30am
Register-ScheduledTask -TaskName "ClaudeHealthAgent" -Action $action -Trigger $trigger
```

## 4. Approach 2: the Claude Agent SDK

The Agent SDK is Claude Code packaged as a library: built-in tools (Read, Write, Edit, Bash, Glob, Grep, WebSearch, WebFetch), subagents, hooks, MCP, sessions and permissions, controlled from your Python or TypeScript code.

⚠️ Agents you build with the SDK authenticate with an **API key** (or Bedrock / Vertex / Foundry credentials), not your claude.ai subscription.

### 4.1 Install

🐧 Linux:
```bash
mkdir my-agent && cd my-agent
python3 -m venv .venv && source .venv/bin/activate
pip install claude-agent-sdk
export ANTHROPIC_API_KEY=sk-ant-...      # or set it permanently (Module 13)
```

🪟 Windows (PowerShell):
```powershell
mkdir my-agent; cd my-agent
py -m venv .venv; .venv\Scripts\Activate.ps1     # if blocked: Set-ExecutionPolicy -Scope Process RemoteSigned
pip install claude-agent-sdk
$env:ANTHROPIC_API_KEY = "sk-ant-..."
```

TypeScript instead:
```bash
npm init -y && npm pkg set type=module
npm install @anthropic-ai/claude-agent-sdk && npm install --save-dev tsx
```

The SDK bundles the Claude Code engine, so you usually don't need a separate install.

### 4.2 Your first SDK agent: a bug fixer

Create `utils.py` with bugs:
```python
def calculate_average(numbers):
    total = 0
    for num in numbers:
        total += num
    return total / len(numbers)

def get_user_name(user):
    return user["name"].upper()
```

`agent.py`
```python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, AssistantMessage, ResultMessage


async def main():
    async for message in query(
        prompt="Review utils.py for bugs that would cause crashes. Fix any issues you find.",
        options=ClaudeAgentOptions(
            allowed_tools=["Read", "Glob", "Edit"],
            permission_mode="acceptEdits",          # auto-approve file edits
            system_prompt="You are a careful senior Python developer.",
        ),
    ):
        if isinstance(message, AssistantMessage):
            for block in message.content:
                if hasattr(block, "text"):
                    print(block.text)
                elif hasattr(block, "name"):
                    print(f"→ Tool: {block.name}")
        elif isinstance(message, ResultMessage):
            print(f"Done: {message.subtype}")

asyncio.run(main())
```

Run `python agent.py` and then look at `utils.py`: the agent read it, found the bugs and fixed them.

TypeScript version (`agent.ts`, run with `npx tsx agent.ts`):
```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "Review utils.py for bugs that would cause crashes. Fix any issues you find.",
  options: { allowedTools: ["Read", "Glob", "Edit"], permissionMode: "acceptEdits" },
})) {
  if (message.type === "assistant" && message.message?.content) {
    for (const block of message.message.content) {
      if ("text" in block) console.log(block.text);
      else if ("name" in block) console.log(`→ Tool: ${block.name}`);
    }
  } else if (message.type === "result") {
    console.log(`Done: ${message.subtype}`);
  }
}
```

### 4.3 Tool sets = what your agent may do

| Tools | Agent can |
|---|---|
| `Read`, `Glob`, `Grep` | Read-only analysis (safest) |
| `Read`, `Edit`, `Glob` | Analyze and modify files |
| `Read`, `Edit`, `Bash`, `Glob`, `Grep` | Full automation (run commands) |
| + `WebSearch`, `WebFetch` | Research online |

`allowed_tools` *pre-approves* tools. To strictly limit which built-in tools exist at all, use the `tools` option. `permission_mode` controls approval (`default`, `acceptEdits`, `plan`, `bypassPermissions` ⚠️ only in a throwaway sandbox).

### 4.4 Give the agent your own tools

Custom tools are exposed as an in-process MCP server:

```python
import asyncio, shutil
from claude_agent_sdk import (query, ClaudeAgentOptions, tool, create_sdk_mcp_server,
                              AssistantMessage, ResultMessage)

@tool("disk_free", "Return free disk space in GB for a path", {"path": str})
async def disk_free(args):
    usage = shutil.disk_usage(args["path"])
    return {"content": [{"type": "text", "text": f"{usage.free / 1e9:.1f} GB free"}]}

ops_server = create_sdk_mcp_server(name="ops", version="1.0.0", tools=[disk_free])

async def main():
    async for message in query(
        prompt="How much free space is on / (or C:\\ on Windows)? Warn me if under 10 GB.",
        options=ClaudeAgentOptions(
            mcp_servers={"ops": ops_server},
            allowed_tools=["mcp__ops__disk_free"],     # naming: mcp__<server>__<tool>
        ),
    ):
        if isinstance(message, AssistantMessage):
            for block in message.content:
                if hasattr(block, "text"):
                    print(block.text)
        elif isinstance(message, ResultMessage):
            print("Done:", message.subtype)

asyncio.run(main())
```

You can also connect any external MCP server (Module 12) through `mcp_servers`, add **hooks** (e.g. block dangerous Bash commands), define **subagents**, and keep **sessions** for multi-turn agents. See https://code.claude.com/docs/en/agent-sdk for the full reference (option names evolve, so check the Python/TypeScript reference pages).

### 4.5 A practical project: "Inbox folder" document agent

Goal: every file dropped into `inbox/` gets summarized into `summaries/` and moved to `processed/`.

```python
import asyncio, pathlib, shutil
from claude_agent_sdk import query, ClaudeAgentOptions, ResultMessage

BASE = pathlib.Path(__file__).parent
INBOX, OUT, DONE = BASE / "inbox", BASE / "summaries", BASE / "processed"
for d in (INBOX, OUT, DONE):
    d.mkdir(exist_ok=True)

async def process(file: pathlib.Path):
    prompt = (f"Read {file.name} in the inbox folder and write a summary to "
              f"summaries/{file.stem}.md with: 5-bullet summary, action items, deadlines.")
    async for msg in query(prompt=prompt, options=ClaudeAgentOptions(
            cwd=str(BASE), allowed_tools=["Read", "Write"], permission_mode="acceptEdits")):
        if isinstance(msg, ResultMessage):
            print(file.name, "→", msg.subtype)
    shutil.move(str(file), DONE / file.name)

async def main():
    while True:
        for f in sorted(INBOX.iterdir()):
            if f.is_file():
                await process(f)
        await asyncio.sleep(30)

asyncio.run(main())
```

## 5. Approach 3: your own loop on the Messages API

Use the tool-use loop from [Module 14](14-api-advanced.md#2-tool-use-function-calling-let-claude-call-your-code) and add:

- A **max-iterations** guard (e.g. stop after 25 tool calls).
- A **budget** (sum `usage` tokens; stop at a limit).
- **Logging** of every tool call and result.
- **Human approval** for dangerous tools (ask on the console or via Slack before executing).
- **Context management** (summarize or clear old tool results when the history grows).

This is the most work but gives total control: good for embedding an agent inside your product.

## 6. Approach 4: Claude Managed Agents (hosted)

Anthropic runs the agent loop **and** a per-session sandbox (bash, files, code) for you. You create a versioned **agent** (model, system prompt, tools, skills, MCP servers) once, then start **sessions** for each job; you can stream events, approve tool calls, run agents on a **schedule**, and give secrets via vaults. It's in beta and bills session runtime on top of tokens. Start at https://platform.claude.com/docs (Managed Agents) or with the `ant` CLI.

Use it when you want long-running or scheduled agents without maintaining servers.

## 7. Running your agent as a service

### 🐧 Linux: systemd

`/etc/systemd/system/doc-agent.service`
```ini
[Unit]
Description=Claude document agent
After=network-online.target

[Service]
User=agent
WorkingDirectory=/opt/doc-agent
EnvironmentFile=/etc/doc-agent.env          # contains ANTHROPIC_API_KEY=... (chmod 600)
ExecStart=/opt/doc-agent/.venv/bin/python /opt/doc-agent/agent.py
Restart=on-failure
RestartSec=10
# Hardening
NoNewPrivileges=true
ProtectSystem=strict
ReadWritePaths=/opt/doc-agent
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

```bash
sudo useradd --system --create-home agent
sudo chmod 600 /etc/doc-agent.env
sudo systemctl daemon-reload
sudo systemctl enable --now doc-agent
journalctl -u doc-agent -f          # watch logs
```

### 🐧 Linux: Docker (good isolation)

```dockerfile
FROM python:3.12-slim
RUN useradd -m agent
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
USER agent
CMD ["python", "agent.py"]
```

```bash
docker build -t doc-agent .
docker run -d --name doc-agent --restart unless-stopped \
  -e ANTHROPIC_API_KEY -v $PWD/inbox:/app/inbox -v $PWD/summaries:/app/summaries doc-agent
```

### 🪟 Windows desktop/server

- **Task Scheduler** (runs at log-on or on a schedule):
```powershell
$py = "$env:USERPROFILE\my-agent\.venv\Scripts\python.exe"
$action  = New-ScheduledTaskAction -Execute $py -Argument "agent.py" -WorkingDirectory "$env:USERPROFILE\my-agent"
$trigger = New-ScheduledTaskTrigger -AtLogOn
Register-ScheduledTask -TaskName "ClaudeDocAgent" -Action $action -Trigger $trigger
```
- **As a Windows service:** use a service wrapper such as NSSM (`nssm install ClaudeDocAgent <python.exe> agent.py`), and set `ANTHROPIC_API_KEY` as a system environment variable or in the service's environment.
- **WSL 2:** run the Linux version inside WSL for Linux tooling and sandboxing.

## 8. Guardrails: the expert checklist

| Risk | Guardrail |
|---|---|
| Destructive commands | Narrow tool list, deny rules, `PreToolUse` hooks, no root/Administrator |
| Runaway cost | Max turns/iterations, token budgets, spend limits in the Console, cheaper model for sub-tasks |
| Prompt injection (malicious text in web pages, emails, files) | Treat external content as data, keep sensitive actions behind human approval, least-privilege tools |
| Secrets leakage | Keys in env/secret manager, deny reading `.env`/keys, scrub logs |
| Silent failure | Log every tool call, alert on errors, write a final report each run |
| Wrong results | Give the agent a way to verify (tests, checks), and review samples regularly |
| Blast radius | Run in a container/VM/separate user, limit writable paths, use git for anything it edits |

---

## 🛠 Hands-on

1. Build the **health-check agent** with Claude Code headless on your OS and schedule it.
2. Install the Agent SDK and run the **bug-fixer** agent in Python (and optionally TypeScript).
3. Add a **custom tool** (`disk_free` or one for your job) and confirm the agent uses it.
4. Build the **inbox document agent** and run it as a **systemd service** (Linux) or **Task Scheduler** job (Windows).
5. Add two guardrails: a deny rule or hook, and a max-iterations/budget limit.

## ✅ Checkpoint

- [ ] I can explain the think → act → observe loop and when *not* to build an agent.
- [ ] I can choose between Claude Code headless, the Agent SDK, a raw API loop and Managed Agents.
- [ ] I built and ran an Agent SDK agent with a custom tool.
- [ ] I can run an agent as a service on Linux and on Windows.
- [ ] I apply the guardrail checklist to every agent I build.

**Next:** [Module 16: Expert playbook](16-expert-playbook.md)
