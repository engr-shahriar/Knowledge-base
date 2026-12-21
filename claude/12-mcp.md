# Module 12: MCP (Model Context Protocol): Connecting Claude to Anything

> **Why this matters:** MCP is the "USB-C port for AI". Once you understand it, you can connect Claude (chat, desktop, Cowork, Claude Code and your own agents) to any database, API, app or internal tool, and even build your own connectors.

**Time:** 2–3 hours · **Level:** Builder → Expert · **Needs:** Python 3.10+ or Node.js 18+ for building

---

## 1. The idea

Without MCP, every AI app needs custom code for every tool. With MCP there is one standard:

```
   Claude apps (hosts/clients)              MCP servers (tools)
 ┌──────────────────────────┐          ┌───────────────────────┐
 │ claude.ai / Desktop      │──MCP────▶│ Google Drive          │
 │ Cowork                   │──MCP────▶│ GitHub                │
 │ Claude Code              │──MCP────▶│ Postgres database     │
 │ Your own agent (SDK/API) │──MCP────▶│ Your company's API    │
 └──────────────────────────┘          └───────────────────────┘
```

An **MCP server** offers three kinds of things:

| Primitive | What | Example |
|---|---|---|
| **Tools** | Actions Claude can call | `create_ticket`, `run_query`, `send_message` |
| **Resources** | Data Claude can read | files, database rows, documents |
| **Prompts** | Reusable prompt templates | "summarize-incident" |

**Two ways servers run**

| Transport | Runs where | Typical use |
|---|---|---|
| **stdio (local)** | A program on your computer, started by the Claude app | Files, local databases, CLIs |
| **Streamable HTTP (remote)** | A web service, often with OAuth login | SaaS connectors (Notion, Jira, Slack...) |

In claude.ai these appear as **connectors** (remote) and in the desktop app also as **extensions** (local).

## 2. Using MCP servers

### 2.1 claude.ai / desktop / mobile: connectors
Settings → **Connectors** → browse → connect → sign in. You can also add a **custom connector** by pasting a remote MCP server URL (paid plans; Team/Enterprise admins may control this).

### 2.2 Desktop app: extensions and config file
See [Module 08, sections 4–5](08-desktop-and-mobile.md#4-desktop-extensions-local-mcp-servers-made-easy).

### 2.3 Claude Code

```bash
# Local (stdio) server: everything after -- is the command to start it
claude mcp add notes -- npx -y @modelcontextprotocol/server-filesystem ~/notes

# Remote HTTP server
claude mcp add --transport http my-tracker https://mcp.example.com/mcp

# With environment variables (e.g. an API token)
claude mcp add weather -e WEATHER_API_KEY=xxxx -- python /path/to/weather_server.py

claude mcp list            # see servers
claude mcp remove notes    # remove
```

Inside a session, `/mcp` shows status and lets you log in to servers that use OAuth.

**Scopes:** `--scope local` (default, just you in this project), `--scope project` (writes `.mcp.json` in the repo for the team), `--scope user` (all your projects).

`.mcp.json` (shareable):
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

🪟 On native Windows, if a local server started with `npx` fails, wrap it: `claude mcp add notes -- cmd /c npx -y @modelcontextprotocol/server-filesystem C:\notes`.

## 3. Build your own MCP server (Python)

We'll build a small "helpdesk" server with two tools.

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

**Key ideas:** the function name becomes the tool name, the **docstring becomes the description** Claude reads, and **type hints become the input schema**. Write docstrings as clearly as skill descriptions.

### Test it with the MCP Inspector
```bash
mcp dev server.py        # opens a web UI to call your tools manually
```

### Connect it to Claude Code
```bash
# 🐧
claude mcp add helpdesk -- /full/path/helpdesk-mcp/.venv/bin/python /full/path/helpdesk-mcp/server.py
# 🪟
claude mcp add helpdesk -- C:\full\path\helpdesk-mcp\.venv\Scripts\python.exe C:\full\path\helpdesk-mcp\server.py
```
Then: *"Create a high-priority ticket: VPN down for the Dhaka office."* → *"List open tickets."*

### Connect it to the desktop app
Add to `claude_desktop_config.json` (Module 08):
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
Restart the app.

## 4. Build one in TypeScript (sketch)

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

Run with `npx tsx index.ts`. Check the SDK README for the latest API (method names evolve): https://github.com/modelcontextprotocol/typescript-sdk

## 5. Going remote (for teams)

To share a server with your team or use it from claude.ai, run it over **Streamable HTTP** on a server, put it behind HTTPS and add authentication (OAuth). In the Python SDK, `mcp.run(transport="streamable-http")` starts an HTTP server; then deploy it like any web app (Docker, a VM, a cloud service). Add it in claude.ai as a **custom connector** with its URL.

## 6. Design and security rules

1. **Few, well-named tools** beat many overlapping ones. Clear descriptions are everything.
2. **Return concise results.** Huge tool outputs eat context (tokens). Paginate and filter.
3. **Validate inputs**, return helpful error messages Claude can act on.
4. **Least privilege:** read-only database user unless writes are needed; scope API tokens tightly.
5. **Never hardcode secrets**; use environment variables.
6. **Treat tool output as untrusted.** Data from the web, emails or tickets can contain prompt-injection text.
7. **Confirm destructive actions** (delete, pay, send) with the user.
8. **Only install servers you trust**, and read what they do. A local server runs with your user's permissions.

---

## 🛠 Hands-on

1. Connect one remote connector in claude.ai and one local server in Claude Code (`server-filesystem` on a test folder).
2. Build the helpdesk server, test it with `mcp dev`, connect it to Claude Code and the desktop app.
3. Add a third tool, `close_ticket(id)`, and a resource listing ticket statistics.
4. Replace the in-memory list with an SQLite database.
5. (Expert) Run it over HTTP and add it as a custom connector.

## ✅ Checkpoint

- [ ] I can explain MCP, tools vs resources vs prompts, and stdio vs HTTP.
- [ ] I can add, list and remove MCP servers in Claude Code with the right scope.
- [ ] I built and connected my own MCP server.
- [ ] I know the security rules for MCP.

**Next:** [Module 13: Claude API fundamentals](13-api-fundamentals.md)
