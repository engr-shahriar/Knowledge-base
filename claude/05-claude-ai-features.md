# Module 05: Core Features of claude.ai

> **Why this matters:** Most people use 10% of what Claude can do. This module walks you through every main feature of the claude.ai apps so you know which tool to reach for.

**Time:** 2 hours · **Level:** Beginner → Power user

> Feature names and menus move around as the product evolves. If a button isn't exactly where this guide says, look in the **+** menu, the **tools** menu in the message box, or **Settings**. The help center (https://support.claude.com) has the current location.

---

## 1. Files and images

**What:** Attach PDFs, Word, Excel/CSV, text, code, images and screenshots. Claude reads them and answers about them.

**How:** Click **+** → *Upload a file*, or drag and drop, or paste a screenshot (Ctrl+V).

**Good uses**
- "Summarize this 40-page report for my boss."
- "Here's a photo of an error message on my screen: what does it mean and how do I fix it?"
- "Compare these two contracts and list differences."

💡 For spreadsheets, Claude can run code to analyze them exactly (see section 4).

## 2. Artifacts: things Claude builds for you

**What:** When Claude creates something substantial (a document, a web page, a small app, a diagram, an SVG, a chart), it appears in a separate panel called an **artifact**. You can view it, edit it by asking for changes, download it, publish/share it, and keep it.

**Try:**
```text
Build an interactive monthly budget calculator as an artifact: inputs for
income and 8 expense categories, a pie chart, and a "savings rate" result.
```
Then iterate: *"Add a dark mode toggle"*, *"Save the values in the browser so they're still there when I return"*.

**AI-powered artifacts:** artifacts can themselves call Claude, so you can build small AI apps (a flashcard tutor, a document classifier) and share them. Usage counts against the *viewer's* account, not yours.

## 3. File creation (Word, Excel, PowerPoint, PDF)

With **code execution and file creation** enabled (Settings → Capabilities), Claude can produce real downloadable files:

```text
Create an Excel workbook tracking my 5 projects with columns for status,
owner, deadline, and a formula that flags overdue items in red.
```

```text
Turn this outline into a 10-slide PowerPoint with speaker notes.
```

## 4. Code execution / analysis

Claude can write and run code in a secure sandbox to do exact math, clean data, make charts and convert files.

- *"Here is my bank CSV. Group spending by category per month and chart it."*
- *"Count exactly how many rows have an empty email field."*

💡 Whenever exact numbers matter, say "use code to calculate this".

## 5. Web search

**What:** Claude searches the internet and cites sources.

**How:** Turn on **Web search** in the tools menu of the message box.

**Use it for:** news, prices, current software versions, anything after Claude's training cutoff. Ask *"cite your sources"* and click the links to verify.

## 6. Research (deep research)

**What:** A longer, multi-step investigation: Claude runs many searches (and can read your connected apps), then writes a structured report with citations. It can take several minutes.

**When:** market research, comparing products in depth, literature reviews, due diligence.
**When not:** simple facts (wastes usage; use web search).

```text
Research the best open-source monitoring stacks for a 20-server Linux
environment in 2026. Compare cost, setup effort, alerting and community.
Finish with a recommendation for a 2-person ops team.
```

## 7. Memory

**What:** Claude can remember useful facts about you and your work across chats (for example your role, your preferences, ongoing projects). In projects, memory is kept separately per project.

**Controls (Settings → Memory / Capabilities):**
- Turn memory on/off.
- View and edit what Claude remembers.
- Say in chat: *"Remember that I prefer answers in Bangla with English technical terms."* or *"Forget my old job title."*
- Use **incognito chat** for a conversation that won't be saved or remembered.

You can also ask Claude to **search your past chats**: *"What did we decide about the database migration last week?"*

## 8. Connectors (link your apps)

**What:** Connectors let Claude read (and sometimes act in) your other tools: Google Drive, Gmail, Google Calendar, GitHub, Notion, Slack, Jira, Asana, Microsoft 365 and many more. They are built on **MCP** (Module 12).

**How:** Settings → **Connectors** (or the tools menu → *Add connectors*) → choose → sign in → allow access. Then enable it per chat from the tools menu.

**Examples**
- *"Check my calendar for next week and draft a plan to fit in 5 hours of focus time."*
- *"Find the latest version of the onboarding doc in my Drive and list what's outdated."*
- *"Summarize the open GitHub issues labeled 'bug' in my repo."*

⚠️ Connect only what you need, and read the permissions screen. A connector can see what your account can see.

## 9. Styles and personal preferences

- **Profile preferences** (Settings → Profile): standing info about you that applies to all chats.
- **Styles:** choose how Claude writes (Normal, Concise, Explanatory, Formal), or create a custom style by uploading samples of your own writing.

## 10. Extended thinking and effort

Current models think before they answer. In the model menu you may see options that make Claude think longer/harder. Use more thinking for complex math, planning and tricky bugs; use less for quick questions (faster and uses less of your limit).

## 11. Voice

On mobile and desktop you can talk to Claude (voice mode) and have it talk back: great for brainstorming while walking, or for practicing a language or an interview.

## 12. Claude in other places

| Where | What it does |
|---|---|
| **Claude in Chrome** (extension) | Claude reads and acts in your browser tabs: fill forms, compare pages, navigate sites. |
| **Claude for Excel / PowerPoint / Word** (Microsoft 365 add-ins) | Work with Claude directly inside Office files. |
| **Slack** | Mention Claude in Slack to summarize threads or draft replies (workspace admin must install it). |

## 13. Which feature for which job?

| I want to... | Use |
|---|---|
| Ask a quick question | Plain chat |
| Understand a document | File upload |
| Get current info | Web search |
| Deep investigation with a report | Research |
| Build a tool/page/diagram | Artifact |
| Get an Excel/Word/PPT file | File creation |
| Exact numbers / charts from data | Code execution |
| Work with my Drive/Gmail/GitHub | Connectors |
| Reuse files + instructions across chats | **Projects** (Module 06) |
| Teach Claude a repeatable procedure | **Skills** (Module 07) |
| Hand off a multi-step task on my computer | **Cowork** (Module 09) |

---

## 🛠 Hands-on

1. Upload a PDF you need to read this week and ask for a 5-bullet summary plus deadlines.
2. Build an artifact: a small tool you'd actually use (habit tracker, unit converter, quiz). Iterate 3 times.
3. Ask Claude to create an Excel file with formulas, download it and open it.
4. Turn on web search and ask about something from this week. Click 2 sources to verify.
5. Connect one app you use (e.g. Google Drive or GitHub) and ask a question that needs it.
6. Tell Claude 2 preferences to remember, then check they appear in Settings → Memory.

## ✅ Checkpoint

- [ ] I've used files, artifacts, file creation, code execution and web search.
- [ ] I know when to use research vs web search.
- [ ] I can turn memory on/off and use an incognito chat.
- [ ] I connected at least one app and understand what it can access.
- [ ] I can pick the right feature for a job from the table above.

**Next:** [Module 06: Projects](06-projects.md)
