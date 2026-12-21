# Module 12: MCP (Model Context Protocol): Claude-কে যেকোনো কিছুর সাথে যুক্ত করা

> **কেন এটা জরুরি:** MCP হলো "AI-এর USB-C port"। এটা বুঝলে Claude-কে (chat, desktop, Cowork, Claude Code আর আপনার নিজের agent) যেকোনো database, API, app বা internal tool-এর সাথে যুক্ত করতে পারবেন, এমনকি নিজের connector-ও বানাতে পারবেন।

**সময়:** ২–৩ ঘণ্টা · **Level:** Builder → Expert · **লাগবে:** বানানোর জন্য Python 3.10+ বা Node.js 18+

---

## ১. মূল ধারণা

MCP ছাড়া প্রতিটা AI app-কে প্রতিটা tool-এর জন্য আলাদা code লিখতে হয়। MCP দিয়ে একটাই standard:

```
   Claude app (host/client)                  MCP server (tool)
 ┌──────────────────────────┐          ┌───────────────────────┐
 │ claude.ai / Desktop      │──MCP────▶│ Google Drive          │
 │ Cowork                   │──MCP────▶│ GitHub                │
 │ Claude Code              │──MCP────▶│ Postgres database     │
 │ আপনার নিজের agent (SDK/API)│──MCP────▶│ আপনার কোম্পানির API    │
 └──────────────────────────┘          └───────────────────────┘
```

একটা **MCP server** তিন ধরনের জিনিস দেয়:

| Primitive | কী | উদাহরণ |
|---|---|---|
| **Tools** | যে কাজ Claude call করতে পারে | `create_ticket`, `run_query`, `send_message` |
| **Resources** | যে data Claude পড়তে পারে | file, database row, document |
| **Prompts** | পুনরায় ব্যবহারযোগ্য prompt template | "summarize-incident" |

**Server চলার দুটো উপায়**

| Transport | কোথায় চলে | সাধারণ ব্যবহার |
|---|---|---|
| **stdio (local)** | আপনার কম্পিউটারের একটা program, Claude app এটা চালু করে | File, local database, CLI |
| **Streamable HTTP (remote)** | একটা web service, প্রায়ই OAuth login সহ | SaaS connector (Notion, Jira, Slack...) |

claude.ai-তে এগুলো **connector** (remote) হিসেবে দেখায়, আর desktop app-এ **extension** (local) হিসেবেও।

## ২. MCP server ব্যবহার করা

### ২.১ claude.ai / desktop / mobile: connector
Settings → **Connectors** → browse → connect → sign in। একটা remote MCP server-এর URL paste করে **custom connector**-ও যোগ করা যায় (paid plan; Team/Enterprise admin এটা নিয়ন্ত্রণ করতে পারেন)।

### ২.২ Desktop app: extension আর config file
[Module 08-এর অংশ ৪–৫](08-desktop-and-mobile.md) দেখুন।

### ২.৩ Claude Code

```bash
# Local (stdio) server: -- এর পরের সবকিছু হলো এটা চালু করার command
claude mcp add notes -- npx -y @modelcontextprotocol/server-filesystem ~/notes

# Remote HTTP server
claude mcp add --transport http my-tracker https://mcp.example.com/mcp

# Environment variable সহ (যেমন একটা API token)
claude mcp add weather -e WEATHER_API_KEY=xxxx -- python /path/to/weather_server.py

claude mcp list            # server দেখা
claude mcp remove notes    # সরানো
```

Session-এর ভেতরে `/mcp` status দেখায় আর OAuth ব্যবহার করা server-এ login করতে দেয়।

**Scope:** `--scope local` (default, এই project-এ শুধু আপনি), `--scope project` (team-এর জন্য repo-তে `.mcp.json` লেখে), `--scope user` (আপনার সব project)।

`.mcp.json` (share করা যায়):
```json
{
  "mcpServers": {
    "notes": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "./docs"]
    }
  }
}
```

🪟 Native Windows-এ `npx` দিয়ে চালু করা local server ব্যর্থ হলে wrap করুন: `claude mcp add notes -- cmd /c npx -y @modelcontextprotocol/server-filesystem C:\notes`।

## ৩. নিজের MCP server বানান (Python)

আমরা দুটো tool সহ ছোট একটা "helpdesk" server বানাব।

### 🐧 Linux setup
```bash
mkdir helpdesk-mcp && cd helpdesk-mcp
python3 -m venv .venv && source .venv/bin/activate
pip install "mcp[cli]"
```

### 🪟 Windows setup (PowerShell)
```powershell
mkdir helpdesk-mcp; cd helpdesk-mcp
py -m venv .venv; .\.venv\Scripts\Activate.ps1
pip install "mcp[cli]"
```

### `server.py`
```python
from datetime import datetime
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("helpdesk")

TICKETS: list[dict] = []   # demo storage; use a real database in production


@mcp.tool()
def create_ticket(title: str, description: str, priority: str = "medium") -> dict:
    """Create a helpdesk ticket. priority is one of: low, medium, high."""
    if priority not in {"low", "medium", "high"}:
        raise ValueError("priority must be low, medium or high")
    ticket = {
        "id": len(TICKETS) + 1,
        "title": title,
        "description": description,
        "priority": priority,
        "status": "open",
        "created": datetime.now().isoformat(timespec="seconds"),
    }
    TICKETS.append(ticket)
    return ticket


@mcp.tool()
def list_tickets(status: str = "open") -> list[dict]:
    """List tickets filtered by status (open or closed)."""
    return [t for t in TICKETS if t["status"] == status]


@mcp.resource("helpdesk://policy")
def policy() -> str:
    """The helpdesk response-time policy."""
    return "High: 4h response. Medium: 1 business day. Low: 3 business days."


if __name__ == "__main__":
    mcp.run()          # stdio transport by default
```

**মূল ধারণা:** function-এর নাম tool-এর নাম হয়, **docstring হয় description** যা Claude পড়ে, আর **type hint হয় input schema**। Docstring skill description-এর মতোই স্পষ্ট করে লিখুন।

### MCP Inspector দিয়ে পরীক্ষা
```bash
mcp dev server.py        # আপনার tool হাতে call করার জন্য একটা web UI খোলে
```

### Claude Code-এর সাথে যুক্ত করা
```bash
# 🐧
claude mcp add helpdesk -- /full/path/helpdesk-mcp/.venv/bin/python /full/path/helpdesk-mcp/server.py
# 🪟
claude mcp add helpdesk -- C:\full\path\helpdesk-mcp\.venv\Scripts\python.exe C:\full\path\helpdesk-mcp\server.py
```
তারপর: *"একটা high-priority ticket বানাও: Dhaka অফিসের VPN বন্ধ।"* → *"খোলা ticket গুলোর list দাও।"*

### Desktop app-এর সাথে যুক্ত করা
`claude_desktop_config.json`-এ যোগ করুন (Module 08):
```json
{
  "mcpServers": {
    "helpdesk": {
      "command": "C:\\full\\path\\helpdesk-mcp\\.venv\\Scripts\\python.exe",
      "args": ["C:\\full\\path\\helpdesk-mcp\\server.py"]
    }
  }
}
```
App আবার চালু করুন।

## ৪. TypeScript-এ একটা বানানো (খসড়া)

```bash
mkdir weather-mcp && cd weather-mcp && npm init -y
npm install @modelcontextprotocol/sdk zod
```

```typescript
// index.ts
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";

const server = new McpServer({ name: "weather", version: "1.0.0" });

server.tool(
  "get_forecast",
  "Get a short weather forecast for a city",
  { city: z.string() },
  async ({ city }) => ({
    content: [{ type: "text", text: `Forecast for ${city}: sunny, 28°C (demo data)` }],
  })
);

await server.connect(new StdioServerTransport());
```

`npx tsx index.ts` দিয়ে চালান। সর্বশেষ API-এর জন্য SDK README দেখুন (method-এর নাম বদলায়): https://github.com/modelcontextprotocol/typescript-sdk

## ৫. Remote-এ নেওয়া (team-এর জন্য)

Team-এর সাথে server share করতে বা claude.ai থেকে ব্যবহার করতে, এটা একটা server-এ **Streamable HTTP**-তে চালান, HTTPS-এর পেছনে রাখুন আর authentication (OAuth) যোগ করুন। Python SDK-তে `mcp.run(transport="streamable-http")` একটা HTTP server চালু করে; তারপর অন্য যেকোনো web app-এর মতো deploy করুন (Docker, একটা VM, একটা cloud service)। claude.ai-তে এর URL দিয়ে **custom connector** হিসেবে যোগ করুন।

## ৬. Design আর নিরাপত্তার নিয়ম

1. **কম কিন্তু ভালো নামের tool** অনেক overlapping tool-এর চেয়ে ভালো। স্পষ্ট description-ই সব।
2. **সংক্ষিপ্ত ফলাফল ফেরত দিন।** বিশাল tool output context (token) খেয়ে ফেলে। Paginate আর filter করুন।
3. **Input যাচাই করুন**, এমন error message দিন যা দেখে Claude পদক্ষেপ নিতে পারে।
4. **Least privilege:** লেখা দরকার না হলে read-only database user; API token-এর পরিধি সংকীর্ণ রাখুন।
5. **কখনো secret hardcode করবেন না**; environment variable ব্যবহার করুন।
6. **Tool output-কে অবিশ্বস্ত ধরুন।** Web, email বা ticket-এর data-তে prompt-injection লেখা থাকতে পারে।
7. **ধ্বংসাত্মক কাজ** (মোছা, পেমেন্ট, পাঠানো) ব্যবহারকারীর কাছে নিশ্চিত করুন।
8. **শুধু বিশ্বস্ত server install করুন**, আর এগুলো কী করে পড়ে নিন। একটা local server আপনার user-এর permission নিয়ে চলে।

---

## 🛠 Hands-on

1. claude.ai-তে একটা remote connector আর Claude Code-এ একটা local server (একটা test folder-এ `server-filesystem`) যুক্ত করুন।
2. Helpdesk server বানান, `mcp dev` দিয়ে পরীক্ষা করুন, Claude Code আর desktop app-এর সাথে যুক্ত করুন।
3. তৃতীয় একটা tool `close_ticket(id)` আর ticket-এর পরিসংখ্যান দেখানো একটা resource যোগ করুন।
4. In-memory list-এর বদলে একটা SQLite database ব্যবহার করুন।
5. (Expert) HTTP-তে চালিয়ে custom connector হিসেবে যোগ করুন।

## ✅ Checkpoint

- [ ] MCP, tool বনাম resource বনাম prompt, আর stdio বনাম HTTP ব্যাখ্যা করতে পারি।
- [ ] সঠিক scope সহ Claude Code-এ MCP server যোগ, list আর remove করতে পারি।
- [ ] নিজের একটা MCP server বানিয়ে যুক্ত করেছি।
- [ ] MCP-এর নিরাপত্তার নিয়ম জানি।

**পরবর্তী:** [Module 13: Claude API fundamentals](13-api-fundamentals.md)
