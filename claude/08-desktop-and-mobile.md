# Module 08: Desktop and Mobile Apps in Depth

> **Why this matters:** The desktop app is where Claude becomes part of your computer: it can use local tools, your files (with permission), Cowork and Claude Code. The mobile app puts Claude in your pocket with voice and camera.

**Time:** 1 hour · **Level:** Power user

---

## Part A: The desktop app (Windows, Linux, macOS)

### 1. Why use the desktop app instead of the browser?

| Feature | Browser | Desktop app |
|---|---|---|
| Chats, projects, artifacts, skills, connectors | ✅ | ✅ |
| Global keyboard shortcut / quick entry from anywhere | ❌ | ✅ |
| **Local extensions** (MCP servers on your own computer: files, terminal, local apps) | ❌ | ✅ |
| **Cowork** (agent that works on your files and apps) | ❌ | ✅ |
| **Claude Code** with a graphical interface | Partial (web version) | ✅ |
| Screenshot / window sharing into chat | Limited | ✅ |
| Voice dictation | ✅ | ✅ |

Installation was covered in [Module 02](02-getting-started.md#4-install-the-desktop-app).

### 2. The three modes inside the desktop app

Recent versions of the desktop app have a mode switcher (names may vary slightly):

```
┌────────┬─────────┬────────┐
│  Chat  │ Cowork  │  Code  │
└────────┴─────────┴────────┘
```

- **Chat:** the normal claude.ai experience.
- **Cowork:** give Claude a task and a folder; it plans and does the work (Module 09).
- **Code:** Claude Code with a visual interface: pick a folder/repo, review diffs, approve changes (Module 10).

### 3. Quick entry and shortcuts

- Enable the **global shortcut** in the app's settings so you can summon Claude over any window (for example a double-tap of a modifier key or a key combination you choose).
- Use it to ask quick questions, paste a screenshot, or send selected text without switching apps.
- `Ctrl+N` / `Cmd+N` usually starts a new chat; `Ctrl+K` / `Cmd+K` opens search. Check *Help → Keyboard shortcuts* in your version.

### 4. Desktop extensions (local MCP servers made easy)

**What:** Extensions let Claude use tools that run **on your computer**: read/write a folder, query a local database, control an app, use a CLI. They are packaged **MCP servers** (Module 12) that install with one click.

**Install an extension**

1. Open the desktop app → **Settings → Extensions** (or *Connectors → Browse extensions*).
2. Browse the directory (for example *Filesystem*, *Windows/Mac control*, database tools).
3. Click **Install**, then configure it (e.g. choose which folders Filesystem may access).
4. In a chat, enable it from the tools menu and ask: *"List the PDFs in my Downloads folder and group them by topic."*

You can also install an extension file (`.mcpb`) someone gave you: *Settings → Extensions → Advanced → Install extension...*.

⚠️ **Safety:** an extension can do what it says on your computer. Only install from the official directory or people you trust, give the narrowest folder access, and read approval prompts before clicking *Allow*.

### 5. Manually adding a local MCP server (advanced)

If a tool isn't packaged as an extension, you can add it to the desktop config file:

| OS | Config file |
|---|---|
| 🪟 Windows | `%APPDATA%\Claude\claude_desktop_config.json` |
| 🐧 Linux | `~/.config/Claude/claude_desktop_config.json` |
| macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |

Open it from **Settings → Developer → Edit Config**. Example (needs Node.js installed):

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "C:\\Users\\YOU\\Documents\\Notes"]
    }
  }
}
```

On Linux the path would look like `"/home/you/Documents/Notes"`. Fully quit and restart the app; the tools appear in the chat's tools menu. Full details in Module 12.

### 6. Claude in Chrome

The **Claude in Chrome** extension (Pro and above) lets Claude see and act in your browser: navigate, click, fill forms, compare tabs. Install it from the Chrome Web Store, sign in, and give it site permissions. Combine it with Cowork or Claude Code for tasks that need a website.

⚠️ Watch what it does on sensitive sites (banking, admin consoles). It asks before risky actions; keep it that way.

### 7. Linux tips

- If your distribution has no official package, use the browser for chat and install **Claude Code** in the terminal: it gives you a powerful agent on any Linux box, including servers without a GUI (Module 10).
- On Wayland, global shortcuts may need to be set up through your desktop environment's keyboard settings.

---

## Part B: The mobile app (Android and iPhone)

### 8. What mobile is best at

| Feature | Use it for |
|---|---|
| **Voice mode** | Hands-free conversations: brainstorm on a walk, practice a language, rehearse an interview |
| **Camera / photos** | Photograph a document, receipt, whiteboard, error screen, plant, broken part |
| **Share sheet** | "Share → Claude" from any app: a web article, a PDF, a screenshot |
| **Synced chats and projects** | Continue on your phone what you started on your laptop |
| **Connectors** | Ask about your calendar, email, Drive on the go |
| **Phone integrations** (where available) | Create reminders, calendar events, set alarms, find locations; widgets on your home screen |

### 9. Mobile workflows that work well

- 📸 *"Here's a photo of a bill. Extract amount, due date and account number, and create a reminder 3 days before it's due."*
- 🎙️ *"Let's do a 10-minute mock interview for a DevOps role. Ask one question at a time and give feedback."*
- 📄 Share a long article → *"3-bullet summary and whether it's worth reading fully."*
- 🛒 *"Look at this shelf photo: which of these products has the lowest sugar per 100 g?"*
- 🧑‍💻 Check on a long-running Claude Code or Cowork task from your phone and approve the next step (where your setup supports remote access).

### 10. Mobile settings worth checking

- Voice: choose the voice and language.
- Notifications: get notified when a long task (research, Cowork) finishes.
- Permissions: camera, microphone, calendar/reminders only if you use them.

---

## 🛠 Hands-on

1. In the desktop app, set up the global shortcut and use it 5 times today.
2. Install one desktop extension (e.g. Filesystem for a single test folder) and ask Claude to organize the files in it.
3. Open the config file (Settings → Developer → Edit Config) and just look at it, so you know where it lives.
4. On your phone, take a photo of a document and extract information from it.
5. Have a 5-minute voice conversation with Claude about something you want to learn.

## ✅ Checkpoint

- [ ] I know what the desktop app can do that the browser can't.
- [ ] I installed an extension and know how to limit its access.
- [ ] I know where `claude_desktop_config.json` lives on my OS.
- [ ] I've used voice and camera on mobile.

**Next:** [Module 09: Cowork](09-cowork.md)
