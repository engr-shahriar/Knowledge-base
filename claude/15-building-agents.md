# Module 15: Linux ও Windows-এ Agent তৈরি

> **কেন এটা জরুরি:** একটা agent শুধু উত্তর দেয় না; এটা *কাজ করে*: পরিকল্পনা করে, tool ব্যবহার করে, ফলাফল যাচাই করে, আর কাজ শেষ না হওয়া পর্যন্ত চালিয়ে যায়। এই module Claude দিয়ে agent বানানোর সব উপায় দেখাবে, আর কীভাবে Linux server বা Windows desktop-এ নিরাপদে চালাবেন।

**সময়:** ৪–৬ ঘণ্টা · **Level:** Expert · **পূর্বশর্ত:** Module 10–14

---

## ১. কোন জিনিস একটা "agent"?

```
            ┌──────────────────────────────────────┐
            │              লক্ষ্য (GOAL)            │
            └──────────────────┬───────────────────┘
                               ▼
        ┌──────────► THINK: এরপর কী করা উচিত? ───────────────┐
        │                      │                             │
        │                      ▼                             │
        │          ACT: একটা tool call (file পড়া,            │
        │          command চালানো, web search, API call)     │
        │                      │                             │
        │                      ▼                             │
        └────────── OBSERVE: ফলাফল দেখা                      │
                               │                             │
                   লক্ষ্য পূরণ? ├── না ─────────────────────────┘
                               ▼ হ্যাঁ
                         ফলাফল REPORT করা
```

Agent = **model + tool + একটা loop + guardrail**। এর সবচেয়ে ছোট রূপ আপনি Module 14-এ দেখেছেন (tool-use loop)।

**Agent বানানো কি উচিত?** শুধু তখনই, যখন কাজটা বহু-ধাপের আর আগে থেকে script করা কঠিন, বাড়তি খরচের যোগ্য, আর ভুল ধরা যায় (test, review, undo)। "এই PDF থেকে শিরোনাম বের করো"-র জন্য একটা API call-ই ভালো।

## ২. Claude agent বানানোর চারটা উপায়

| # | পদ্ধতি | আপনি লেখেন | কে চালায় | কীসের জন্য সেরা |
|---|---|---|---|---|
| 1 | **Claude Code (headless)** | একটা prompt + settings | আপনার machine | কোনো code ছাড়াই আপনার machine/server-এ কাজ automate করা |
| 2 | **Claude Agent SDK** (Python/TypeScript) | ছোট একটা program | আপনার machine/server | Claude Code-এর built-in tool (file, bash, web, MCP) সহ custom agent |
| 3 | **Claude API + tool loop** | Loop আর প্রতিটা tool | আপনার machine/server | পূর্ণ নিয়ন্ত্রণ, শুধু আপনার নিজের tool |
| 4 | **Claude Managed Agents** | Agent config + আপনার tool | Anthropic loop আর একটা sandbox host করে | Infrastructure না চালিয়ে লম্বা বা scheduled agent |

সহজ নিয়ম: **1** দিয়ে শুরু করুন; custom logic বা একটা app লাগলে **2**-তে যান; product-এ কড়া নিয়ন্ত্রণের জন্য **3**; কিছু host করতে না চাইলে **4**।

## ৩. উপায় ১: agent হিসেবে Claude Code (কোনো code নয়)

আপনি `claude -p` আগেই জানেন (Module 11)। এর সাথে একটা skill, permission আর schedule মিলিয়ে দিলেই একটা agent।

**উদাহরণ: প্রতিদিনের server health agent (Linux)**

`~/agents/health/CLAUDE.md`
```markdown
You are a Linux server health agent. Each run:
1. Check disk (df -h), memory (free -m), load (uptime), failed services (systemctl --failed),
   and the last 200 lines of /var/log/syslog for errors.
2. Write report-YYYY-MM-DD.md in this folder: status (OK/WARN/CRIT), findings, suggested fixes.
   Write the report in Bengali, keep technical terms and commands in English.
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

cron দিয়ে প্রতিদিন চালান:
```bash
crontab -e
# যোগ করুন:
30 6 * * * cd $HOME/agents/health && $HOME/.local/bin/claude -p "Run today's health check" >> run.log 2>&1
```

🪟 **Windows-এর সমতুল্য:** একই folder-এর ধারণা, `CLAUDE.md`-এ PowerShell command (`Get-PSDrive`, `Get-Counter`, `Get-EventLog -LogName System -Newest 200 -EntryType Error`), আর একটা Task Scheduler job।

প্রথমে ছোট একটা script save করুন, `%USERPROFILE%\agents\health\run.ps1`:

```powershell
Set-Location "$env:USERPROFILE\agents\health"
claude -p "Run the daily health check" *>> run.log
```

তারপর একবার register করুন (PowerShell):

```powershell
$script  = "$env:USERPROFILE\agents\health\run.ps1"
$action  = New-ScheduledTaskAction -Execute "powershell.exe" -Argument "-NoProfile -ExecutionPolicy Bypass -File `"$script`""
$trigger = New-ScheduledTaskTrigger -Daily -At 6:30am
Register-ScheduledTask -TaskName "ClaudeHealthAgent" -Action $action -Trigger $trigger
```

## ৪. উপায় ২: Claude Agent SDK

Agent SDK হলো library হিসেবে প্যাকেজ করা Claude Code: built-in tool (Read, Write, Edit, Bash, Glob, Grep, WebSearch, WebFetch), subagent, hook, MCP, session আর permission, সব আপনার Python বা TypeScript code থেকে নিয়ন্ত্রিত।

⚠️ SDK দিয়ে বানানো agent **API key** (বা Bedrock / Vertex / Foundry credential) দিয়ে authenticate করে, আপনার claude.ai subscription দিয়ে নয়।

### ৪.১ Install

🐧 Linux:
```bash
mkdir my-agent && cd my-agent
python3 -m venv .venv && source .venv/bin/activate
pip install claude-agent-sdk
export ANTHROPIC_API_KEY=sk-ant-...      # বা স্থায়ীভাবে সেট করুন (Module 13)
```

🪟 Windows (PowerShell):
```powershell
mkdir my-agent; cd my-agent
py -m venv .venv; .venv\Scripts\Activate.ps1     # আটকালে: Set-ExecutionPolicy -Scope Process RemoteSigned
pip install claude-agent-sdk
$env:ANTHROPIC_API_KEY = "sk-ant-..."
```

এর বদলে TypeScript:
```bash
npm init -y && npm pkg set type=module
npm install @anthropic-ai/claude-agent-sdk && npm install --save-dev tsx
```

SDK-এর সাথে Claude Code engine bundle করা থাকে, তাই সাধারণত আলাদা install লাগে না।

### ৪.২ আপনার প্রথম SDK agent: একটা bug fixer

Bug সহ `utils.py` বানান:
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

`python agent.py` চালিয়ে তারপর `utils.py` দেখুন: agent এটা পড়েছে, bug খুঁজে পেয়েছে আর ঠিক করেছে।

TypeScript version (`agent.ts`, `npx tsx agent.ts` দিয়ে চালান):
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

### ৪.৩ Tool set = আপনার agent কী করতে পারবে

| Tools | Agent পারে |
|---|---|
| `Read`, `Glob`, `Grep` | শুধু পড়ে বিশ্লেষণ (সবচেয়ে নিরাপদ) |
| `Read`, `Edit`, `Glob` | File বিশ্লেষণ আর পরিবর্তন |
| `Read`, `Edit`, `Bash`, `Glob`, `Grep` | পূর্ণ automation (command চালানো) |
| + `WebSearch`, `WebFetch` | Online research |

`allowed_tools` tool গুলো *আগে থেকে অনুমোদন* করে। কোন built-in tool আদৌ থাকবে তা কঠোরভাবে সীমিত করতে `tools` option ব্যবহার করুন। `permission_mode` অনুমোদন নিয়ন্ত্রণ করে (`default`, `acceptEdits`, `plan`, `bypassPermissions` ⚠️ শুধু ফেলে দেওয়া যায় এমন sandbox-এ)।

### ৪.৪ Agent-কে আপনার নিজের tool দিন

Custom tool একটা in-process MCP server হিসেবে দেওয়া হয়:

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

`mcp_servers` দিয়ে যেকোনো বাইরের MCP server (Module 12)-ও যুক্ত করা যায়, **hook** যোগ করা যায় (যেমন বিপজ্জনক Bash command আটকানো), **subagent** সংজ্ঞায়িত করা যায়, আর বহু-turn agent-এর জন্য **session** রাখা যায়। সম্পূর্ণ reference-এর জন্য https://code.claude.com/docs/en/agent-sdk দেখুন (option-এর নাম বদলায়, তাই Python/TypeScript reference page মিলিয়ে নিন)।

### ৪.৫ একটা বাস্তব project: "Inbox folder" document agent

লক্ষ্য: `inbox/`-এ রাখা প্রতিটা file-এর summary `summaries/`-এ যাবে আর file-টা `processed/`-এ সরে যাবে।

```python
import asyncio, pathlib, shutil
from claude_agent_sdk import query, ClaudeAgentOptions, ResultMessage

BASE = pathlib.Path(__file__).parent
INBOX, OUT, DONE = BASE / "inbox", BASE / "summaries", BASE / "processed"
for d in (INBOX, OUT, DONE):
    d.mkdir(exist_ok=True)

async def process(file: pathlib.Path):
    prompt = (f"Read {file.name} in the inbox folder and write a summary in Bengali to "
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

## ৫. উপায় ৩: Messages API-তে নিজের loop

[Module 14](14-api-advanced.md)-এর tool-use loop ব্যবহার করে এগুলো যোগ করুন:

- একটা **সর্বোচ্চ-iteration** সীমা (যেমন ২৫টা tool call-এর পর থামা)।
- একটা **budget** (`usage` token যোগ করে সীমায় পৌঁছালে থামা)।
- প্রতিটা tool call আর ফলাফলের **log**।
- বিপজ্জনক tool-এর জন্য **মানুষের অনুমোদন** (চালানোর আগে console-এ বা Slack-এ জিজ্ঞেস করা)।
- **Context management** (history বড় হলে পুরনো tool result summary বা clear করা)।

এতে কাজ সবচেয়ে বেশি, কিন্তু পূর্ণ নিয়ন্ত্রণ দেয়: আপনার product-এর ভেতরে agent বসানোর জন্য ভালো।

## ৬. উপায় ৪: Claude Managed Agents (hosted)

Anthropic আপনার জন্য agent loop **আর** প্রতিটা session-এর একটা sandbox (bash, file, code) চালায়। একবার একটা versioned **agent** বানান (model, system prompt, tool, skill, MCP server), তারপর প্রতিটা কাজের জন্য **session** শুরু করুন; event stream করতে, tool call অনুমোদন করতে, agent-কে **schedule**-এ চালাতে আর vault দিয়ে secret দিতে পারবেন। এটা beta-তে আছে আর token-এর উপর বাড়তি session runtime bill করে। শুরু করুন https://platform.claude.com/docs (Managed Agents) বা `ant` CLI দিয়ে।

Server রক্ষণাবেক্ষণ না করে লম্বা সময় চলা বা scheduled agent চাইলে এটা ব্যবহার করুন।

## ৭. আপনার agent-কে service হিসেবে চালানো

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
journalctl -u doc-agent -f          # log দেখা
```

### 🐧 Linux: Docker (ভালো isolation)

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

- **Task Scheduler** (log-on-এ বা schedule অনুযায়ী চলে):
```powershell
$py = "$env:USERPROFILE\my-agent\.venv\Scripts\python.exe"
$action  = New-ScheduledTaskAction -Execute $py -Argument "agent.py" -WorkingDirectory "$env:USERPROFILE\my-agent"
$trigger = New-ScheduledTaskTrigger -AtLogOn
Register-ScheduledTask -TaskName "ClaudeDocAgent" -Action $action -Trigger $trigger
```
- **Windows service হিসেবে:** NSSM-এর মতো একটা service wrapper ব্যবহার করুন (`nssm install ClaudeDocAgent <python.exe> agent.py`), আর `ANTHROPIC_API_KEY` system environment variable হিসেবে বা service-এর environment-এ সেট করুন।
- **WSL 2:** Linux tooling আর sandboxing-এর জন্য WSL-এর ভেতরে Linux version চালান।

## ৮. Guardrail: expert-এর checklist

| ঝুঁকি | Guardrail |
|---|---|
| ধ্বংসাত্মক command | সংকীর্ণ tool list, deny rule, `PreToolUse` hook, root/Administrator নয় |
| লাগামছাড়া খরচ | সর্বোচ্চ turn/iteration, token budget, Console-এ spend limit, উপ-কাজে সস্তা model |
| Prompt injection (web page, email, file-এ ক্ষতিকর লেখা) | বাইরের content-কে data হিসেবে ধরুন, সংবেদনশীল কাজ মানুষের অনুমোদনের পেছনে রাখুন, least-privilege tool |
| Secret ফাঁস | Key env/secret manager-এ, `.env`/key পড়া deny, log পরিষ্কার |
| নিঃশব্দ ব্যর্থতা | প্রতিটা tool call log, error-এ alert, প্রতিবার চালানোর শেষে report |
| ভুল ফলাফল | Agent-কে যাচাইয়ের উপায় দিন (test, check), আর নিয়মিত নমুনা review করুন |
| ক্ষতির পরিধি | Container/VM/আলাদা user-এ চালান, লেখার path সীমিত করুন, edit করা যেকোনো কিছুর জন্য git |

---

## 🛠 Hands-on

1. আপনার OS-এ Claude Code headless দিয়ে **health-check agent** বানিয়ে schedule করুন।
2. Agent SDK install করে Python-এ (আর চাইলে TypeScript-এ) **bug-fixer** agent চালান।
3. একটা **custom tool** যোগ করুন (`disk_free` বা আপনার কাজের জন্য একটা) আর agent সেটা ব্যবহার করছে কিনা নিশ্চিত হন।
4. **Inbox document agent** বানিয়ে **systemd service** (Linux) বা **Task Scheduler** job (Windows) হিসেবে চালান।
5. দুটো guardrail যোগ করুন: একটা deny rule বা hook, আর একটা সর্বোচ্চ-iteration/budget সীমা।

## ✅ Checkpoint

- [ ] think → act → observe loop আর কখন agent বানানো *উচিত নয়* তা ব্যাখ্যা করতে পারি।
- [ ] Claude Code headless, Agent SDK, raw API loop আর Managed Agents-এর মধ্যে বাছাই করতে পারি।
- [ ] Custom tool সহ একটা Agent SDK agent বানিয়ে চালিয়েছি।
- [ ] Linux আর Windows-এ agent-কে service হিসেবে চালাতে পারি।
- [ ] বানানো প্রতিটা agent-এ guardrail checklist প্রয়োগ করি।

**পরবর্তী:** [Module 16: Expert playbook](16-expert-playbook.md)
