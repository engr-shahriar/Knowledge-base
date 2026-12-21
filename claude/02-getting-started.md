# Module 02: Getting Started (Accounts, Plans, Web, Desktop and Mobile)

> **Why this matters:** Picking the right plan and knowing where every button lives saves you money and frustration. By the end of this module Claude will be installed everywhere you need it.

**Time:** 45 minutes · **Level:** Beginner · **Needs:** email address, phone (optional)

---

## 1. Create your account

1. Open https://claude.ai in any browser.
2. Click **Sign up**. Use Google sign-in or your email address (you'll get a one-time code by email; there is usually no password).
3. Confirm your age and accept the terms.
4. You may be asked to verify a phone number.
5. You land on the chat screen. That's it: you have a free account.

💡 Use the same account everywhere (web, desktop, phone, Claude Code). Your chats and projects sync across all of them.

## 2. Plans explained (prices as of December 2026, USD)

| Plan | Price | Best for | Main extras |
|---|---|---|---|
| **Free** | $0 | Trying Claude | Chat on web/desktop/mobile, web search, file uploads, artifacts, memory, connectors, a few projects. Limited usage per 5 hours and per week. |
| **Pro** | $20/month (or $17/month billed yearly) | Individuals using Claude daily | More usage, **Claude Code**, unlimited Projects, more models, Claude in Chrome, Office add-ins |
| **Max** | $100/month | Heavy users and developers | Everything in Pro with **5×** Pro usage, monthly API credits, priority at busy times |
| **Ultra** | $200/month | Very heavy users | Everything in Max, **10×** Pro weekly usage, no 5-hour window for verified accounts, larger API credits |
| **Team** | from $20–25/seat/month (Standard) or $100–125 (Premium) | Companies of 2–150 people | Shared projects, admin controls, central billing |
| **Enterprise** | Contact sales | Large organizations | SSO, audit logs, compliance, custom limits |

Source and current numbers: https://claude.com/pricing

**How to choose**

- Just exploring? **Free.**
- You use it every day or want Claude Code? **Pro.**
- You keep hitting Pro limits, or you run Claude Code for hours? **Max.**
- Several people at work? **Team.**

⚠️ Paid limits are still limits. They reset on a rolling 5-hour window and also per week. Module 04 teaches you how to make them last.

💡 The **API** (for developers) is billed separately, pay-as-you-go per token, at https://platform.claude.com. A claude.ai subscription and the API are two different things (Max, Ultra and Team include some monthly API credits you can claim in Settings → Billing).

## 3. A tour of claude.ai (web)

```
┌───────────────┬──────────────────────────────────────────────┐
│ ☰ Sidebar     │                                              │
│ + New chat    │        Main chat area                         │
│ Chats         │                                              │
│ Projects      │                                              │
│ Artifacts     │                                              │
│ (Customize:   │                                              │
│  skills,      │  ┌────────────────────────────────────────┐  │
│  connectors)  │  │ Message box                            │  │
│               │  │ [+] attach  [tools]  [model ▾]  [send] │  │
│ Your name ▸   │  └────────────────────────────────────────┘  │
│  Settings     │                                              │
└───────────────┴──────────────────────────────────────────────┘
```

| Area | What it does |
|---|---|
| **New chat** | Starts a clean conversation (empty context = cheapest and freshest). |
| **Chats** | History of all your conversations. Search them, rename, star, delete. |
| **Projects** | Workspaces with their own files and instructions (Module 06). |
| **Artifacts** | Things Claude built for you: documents, web pages, apps, diagrams. |
| **+ button** in the message box | Upload files, photos, screenshots; connect Google Drive or GitHub. |
| **Tools / search-and-tools menu** | Turn on web search, research, connectors, extended thinking style options. |
| **Model picker** | Choose Haiku / Sonnet / Opus / Fable (what you see depends on plan). |
| **Settings** | Profile, appearance, privacy, billing, memory, capabilities, connectors, skills. |

### Settings you should look at on day one

1. **Settings → Profile:** add your name and *what you'd like Claude to know about you* (job, expertise level, preferred language). This makes every answer better.
2. **Settings → Capabilities / Features:** turn on code execution and file creation, artifacts, memory (if you want it) and web search.
3. **Settings → Privacy:** decide whether your chats can be used to improve the models.
4. **Settings → Appearance:** light/dark mode, chat font.

## 4. Install the desktop app

The desktop app gives you Claude in its own window, a global shortcut to call it from anywhere, local extensions (Module 08 and 12), **Cowork** (Module 09) and a graphical **Claude Code**.

### 🪟 Windows 10/11

1. Go to https://claude.com/download
2. Click **Download for Windows** and run the installer (`Claude Setup.exe`).
3. Sign in with the same account.
4. Optional: in the app settings, enable the quick-entry keyboard shortcut and "launch at startup".

Alternative with WinGet (PowerShell): search for the package first, then install the ID it shows.

```powershell
winget search Claude
winget install <ID shown for Claude by Anthropic>
```

### 🐧 Linux

Anthropic publishes a Linux desktop build (check https://claude.com/download and https://code.claude.com/docs/en/desktop-linux for the current package for your distribution, usually `.deb` for Ubuntu/Debian and `.rpm` for Fedora).

```bash
# Ubuntu / Debian example (file name will differ)
sudo apt install ./claude-desktop_*.deb

# Fedora example
sudo dnf install ./claude-desktop-*.rpm
```

Then launch **Claude** from your applications menu and sign in.

💡 If your distribution isn't supported, use claude.ai in the browser (everything except local extensions and Cowork works there), and install **Claude Code** in the terminal (Module 10).

### macOS

Download from https://claude.com/download, open the `.dmg`, drag Claude into Applications.

## 5. Install the mobile app

- **Android:** Google Play Store → search "Claude by Anthropic".
- **iPhone/iPad:** App Store → "Claude by Anthropic".

Sign in with the same account. On mobile you get voice conversations, camera (photograph a document, a whiteboard, a broken appliance), share-sheet ("Share to Claude" from any app) and your synced chats and projects. More in Module 08.

## 6. Your first real conversation

Good first prompts that show what Claude can do:

```text
I'm completely new to AI assistants. Interview me with 5 questions about my job
and daily tasks, one question at a time, then suggest the 5 most useful ways
I could use Claude every week.
```

```text
[attach a PDF] Summarize this document in 5 bullet points, then list anything
that looks like a deadline, a cost, or a risk.
```

```text
Make me a 4-week study plan to learn Excel formulas from zero, 30 minutes a day.
Put it in a table.
```

### Useful chat controls

| Action | How |
|---|---|
| **Edit** a message you sent | Hover your message → pencil icon. Claude answers again from that point (creates a branch). |
| **Retry** an answer | Hover Claude's answer → retry icon. Get a different version. |
| **Copy** | Copy icon under the answer (keeps formatting). |
| **Stop** a long answer | Stop button while it writes. |
| **Share** a chat | Share button (creates a read-only link). |
| **Feedback** | Thumbs up/down helps Anthropic improve. |

💡 **Edit instead of correcting.** If Claude misunderstood you, *edit your original message* rather than sending "no, I meant...". Editing replaces the bad branch, so the mistake doesn't stay in context and cost you tokens forever.

---

## 🛠 Hands-on

1. Create your account and fill in **Settings → Profile** with 3–5 lines about you.
2. Install the desktop app on your computer and the mobile app on your phone. Sign in on both.
3. Start a chat on the web, then open the same chat on your phone. Confirm it synced.
4. Send the "interview me" prompt above and save Claude's 5 suggestions in your Claude notebook.
5. Practice: edit one of your messages, retry one answer, and copy one answer into a document.

## ✅ Checkpoint

- [ ] I have an account, and I know which plan fits me and why.
- [ ] Claude is installed on my computer and phone.
- [ ] I know where Chats, Projects, Artifacts and Settings are.
- [ ] I filled in my profile preferences.
- [ ] I know how to edit, retry, stop and share.

**Next:** [Module 03: Prompting fundamentals](03-prompting-fundamentals.md)
