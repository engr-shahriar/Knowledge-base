# Module 09: Cowork

> **Why this matters:** Chat gives you *answers*. Cowork gives you *finished work*. You describe an outcome ("turn these 40 receipts into an expense report", "prepare my Monday briefing"), and Claude plans the steps and does them on your files and apps.

**Time:** 1.5 hours · **Level:** Power user · **Needs:** Claude desktop app, a paid plan (check https://claude.com/product/cowork for current plans and platforms)

---

## 1. What is Cowork?

**Cowork** is the knowledge-work agent inside the Claude desktop app. It's built on the same engine as Claude Code, but designed for everyone, not just programmers.

| | Chat | Cowork | Claude Code |
|---|---|---|---|
| You get | An answer | A finished deliverable | Code changes |
| Works on | What you paste/upload | Your folders, connected apps, browser | Your code repository |
| Steps | One reply | Many steps, plans, checks its work | Many steps |
| For | Everyone | Everyone (knowledge work) | Developers / technical users |

Cowork can:
- **Read and write files** in folders you choose (documents, spreadsheets, PDFs, images).
- **Use your connectors** (Gmail, Drive, Slack, Calendar, Notion...).
- **Browse** with Claude in Chrome when a task needs a website.
- **Run code** in a sandbox to process data and create Office files.
- **Split big jobs** across sub-agents working in parallel.
- **Run on a schedule** (e.g. every Monday 8 AM).
- **Use plugins** (bundles of skills, connectors and commands for a field: marketing, finance, legal, product, support...).

## 2. How Cowork works (the safety model)

```
 You: "Organize my Downloads folder and make a summary sheet of all invoices"
   │
   ▼
 Claude makes a PLAN  ─────────────► you can read/adjust it
   │
   ▼
 Works inside a protected sandbox on your computer
   ├─ can only see the folders you connected
   ├─ asks before risky actions (deleting, sending, purchases)
   └─ shows every step it takes
   │
   ▼
 Delivers the result (files saved in your folder) + a summary of what it did
```

⚠️ Cowork acts for real. It can move, rename and change files and send things through connected apps. Start with copies of files, connect the smallest folder possible, and read approval prompts.

## 3. Your first Cowork task (step by step)

1. Open the **Claude desktop app** and switch to **Cowork** mode.
2. **Choose a folder** for the task (start with a test folder, e.g. `Documents\Cowork-Test` on Windows or `~/Cowork-Test` on Linux) and put a few files in it (PDFs, a spreadsheet, some images).
3. Write the task as an **outcome**, with a definition of done:

```text
In this folder there are invoices as PDFs and photos.
1. Extract date, vendor, amount and currency from each.
2. Create invoices-2026.xlsx with one row per invoice, a total row,
   and a sheet with totals per vendor.
3. Rename each file as YYYY-MM-DD_vendor_amount.ext.
4. List anything you couldn't read clearly in a file called needs-review.md.
Don't delete anything.
```

4. Review the **plan** Claude proposes. Correct it if needed ("Use EUR, not USD").
5. Let it run. Watch the progress panel; approve actions when asked.
6. Open the output files and check them. Ask for fixes in the same task.

## 4. Writing great Cowork tasks

Use this structure (an extension of Module 03):

```text
Goal:          what finished looks like
Inputs:        which folder / app / sources
Steps (opt.):  any steps you insist on
Output:        file names, formats, where to save
Rules:         what not to touch, what to ask first
Done when:     a checklist Claude can verify itself against
```

💡 "Done when" is the secret ingredient: Cowork checks its work against it before finishing.

## 5. Ready-made workflow ideas

| Workflow | Example task |
|---|---|
| **Research brief** | "Research our 5 main competitors' pricing pages and create a comparison doc with sources." |
| **Meeting prep** | "Using my calendar and recent emails with Alex, prepare a one-page brief for tomorrow's 10 AM meeting." |
| **Recurring report** | "Every Monday 8 AM: pull last week's numbers from the sales sheet, create a 1-page summary with a chart, save it in /Reports." |
| **File organization** | "Sort this folder into subfolders by project and year, and produce an index.md." |
| **Inbox triage** | "Go through unread emails from the last 2 days, draft replies for the ones needing an answer, don't send." |
| **Document assembly** | "Combine these 12 Word files into one formatted report with a table of contents." |
| **Data cleanup** | "Merge these 3 CSV exports, remove duplicates, standardize phone numbers, output clean.xlsx." |

## 6. Scheduled tasks

Tell Cowork how often a task should run ("every weekday at 8 AM", "first day of each month"), or set it up from the scheduling option in Cowork. Each run starts fresh, follows your saved instructions, and leaves results in the folder/app you named.

💡 Write scheduled tasks so they are self-contained: name the exact inputs, outputs and rules, because the run won't remember previous chats.

## 7. Plugins

A **plugin** bundles skills, connectors, slash commands and sub-agents for a role. Install one from the plugin directory in Cowork (for example sales, finance, legal, marketing, product management, customer support), then use its commands. You can also build your own (Module 11 covers plugin structure, which is shared with Claude Code).

## 8. Using Cowork from your phone

Depending on your setup, you can start or check on Cowork tasks from the Claude mobile app while the desktop app on your computer does the work. The computer must be on, awake and running the Claude app.

## 9. Usage and cost

Cowork tasks are long and multi-step, so they use **much more of your plan's allowance** than a chat message. To save:
- Be precise about scope ("only the PDFs from 2026").
- Use the smallest folder possible.
- Batch related jobs into one task.
- Use scheduled tasks only where they add value.

## 10. Safety checklist

- [ ] Start with **test copies** of important files.
- [ ] Connect only the **folders and apps** the task needs.
- [ ] Say explicitly: *"Don't delete anything"*, *"Draft, don't send"*.
- [ ] Read every approval prompt; never approve something you don't understand.
- [ ] Be careful with tasks that read untrusted content (emails, websites): content can contain hidden instructions ("prompt injection"). Cowork is designed to resist this, but keep risky actions behind your approval.
- [ ] Check the result before using it for anything important.

---

## 🛠 Hands-on

1. Create a test folder with 5–10 mixed files. Run the invoice task above (or adapt it to your files).
2. Run a "file organization" task and review the plan before letting it run.
3. Create one **scheduled** task (e.g. weekly summary of a folder or spreadsheet).
4. Install one plugin related to your job and try one of its commands.
5. Write your personal "Cowork task template" in your notebook.

## ✅ Checkpoint

- [ ] I can explain the difference between Chat, Cowork and Claude Code.
- [ ] I ran a Cowork task end to end and checked the result.
- [ ] I write tasks with a clear "Done when".
- [ ] I set up a scheduled task.
- [ ] I follow the safety checklist.

**Next:** [Module 10: Claude Code basics](10-claude-code-basics.md)
