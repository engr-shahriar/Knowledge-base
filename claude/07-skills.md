# Module 07: Skills

> **Why this matters:** A Skill lets you teach Claude a procedure *once* (how you write reports, how your team reviews code, how to build your brand's slides) and have it applied automatically, in claude.ai, the desktop app, Cowork, Claude Code and the API.

**Time:** 1.5 hours · **Level:** Power user → Builder · **Plans:** available on all plans (code execution must be enabled)

---

## 1. What is a Skill? (the simple version)

A **Skill** is a folder containing an instruction file (`SKILL.md`) and, optionally, helper files: templates, reference docs, examples and scripts.

Think of it like a **recipe card** in a kitchen drawer:

- Claude sees only the **card titles and one-line descriptions** of all skills (very cheap in tokens).
- When your request matches a description, Claude **opens that card** and follows it.
- If the recipe mentions "see sauces.md" or "run scale.py", Claude opens those files **only when needed**.

This "load only what's needed" design (called *progressive disclosure*) means you can install many skills without filling Claude's context.

```
my-skill/
├── SKILL.md          ← required: name + description + instructions
├── reference.md      ← optional: details loaded only when needed
├── templates/
│   └── report.docx   ← optional: files Claude can use
└── scripts/
    └── check.py      ← optional: code Claude can run
```

## 2. Built-in skills you already have

Anthropic ships skills that power file creation: **Word (docx), Excel (xlsx), PowerPoint (pptx), PDF**. When you ask for a spreadsheet, Claude loads the Excel skill automatically. You can see and toggle skills in **Settings → Capabilities / Skills** (or *Customize → Skills*).

## 3. Skills vs Projects vs Prompts

| | Prompt | Project | Skill |
|---|---|---|---|
| Lives in | One message | One workspace | Your account (any chat), Claude Code, API |
| Best for | One-off request | A subject with files | A repeatable **how-to** |
| Can include code/templates | No | Files only | Yes, scripts and templates |
| Loaded | Always (you typed it) | Always in that project | Only when relevant |

## 4. Anatomy of SKILL.md

```markdown
---
name: meeting-notes-summary
description: Turns raw meeting notes or transcripts into a standard summary with decisions, action items (owner + date) and risks. Use when the user shares meeting notes, a transcript, or asks to summarize a meeting.
---

# Meeting notes summary

## Output format
1. **Title line:** meeting name + date.
2. **Summary:** max 5 bullets, plain language.
3. **Decisions:** numbered list.
4. **Action items:** table with columns Task | Owner | Due date. If no owner is given, write "UNASSIGNED".
5. **Risks / open questions:** bullets.

## Rules
- Never invent owners or dates.
- Convert relative dates ("next Friday") to real dates using the meeting date.
- Keep the whole summary under 300 words.

## Example
See `example-output.md` in this folder for a perfect example.
```

**The frontmatter (between the `---` lines)**

| Field | Required | Rule |
|---|---|---|
| `name` | Yes | lowercase, hyphens, max 64 characters; should match the folder name |
| `description` | Yes | max 1,024 characters. **The most important line:** say *what it does* and *when to use it*. Claude decides to load the skill based on this. |
| `dependencies` | Optional | e.g. `python>=3.8, pandas>=1.5` |

💡 **Writing a good description:** include the words users will actually say ("summarize a meeting", "transcript", "minutes"). A vague description = a skill that never triggers.

## 5. Create and upload a skill in claude.ai (step by step)

1. Make sure **Code execution and file creation** is ON (Settings → Capabilities).
2. On your computer create a folder named exactly like the skill: `meeting-notes-summary/`.
3. Inside, create `SKILL.md` with the content above (any text editor: Notepad, VS Code, gedit).
4. (Optional) add `example-output.md`.
5. **Zip the folder** so the folder itself is inside the zip:
   - 🪟 Windows: right-click the folder → *Send to → Compressed (zipped) folder* (or *Compress to ZIP file* on Windows 11).
   - 🐧 Linux: `zip -r meeting-notes-summary.zip meeting-notes-summary/`
   ```
   ✅ meeting-notes-summary.zip
        └── meeting-notes-summary/
              └── SKILL.md
   ❌ meeting-notes-summary.zip
        └── SKILL.md            (files directly at the root: wrong)
   ```
6. Go to **Settings → Capabilities → Skills** (or claude.ai *Customize → Skills*) → **Add / Upload skill** → choose the zip.
7. Make sure the skill is **enabled** (toggle on).
8. Test: start a new chat, paste some messy meeting notes and say "summarize this meeting". Watch for Claude mentioning it's using the skill.

💡 **Shortcut:** ask Claude to build it for you: *"Help me create a skill that does X. Interview me, then give me the SKILL.md and package it as a zip."* There is also a built-in **skill-creator** skill that guides you.

## 6. Skills in Claude Code (on your computer)

Claude Code reads skills from folders on disk, no zip needed:

| Location | Scope |
|---|---|
| `~/.claude/skills/<name>/SKILL.md` | Personal: all your projects |
| `<your-repo>/.claude/skills/<name>/SKILL.md` | Project: shared with your team via git |

🐧 Linux / macOS:
```bash
mkdir -p ~/.claude/skills/meeting-notes-summary
nano ~/.claude/skills/meeting-notes-summary/SKILL.md     # paste content, save
```

🪟 Windows (PowerShell):
```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills\meeting-notes-summary"
notepad "$env:USERPROFILE\.claude\skills\meeting-notes-summary\SKILL.md"
```

Start `claude` and either describe the task (Claude loads the skill automatically) or call it directly as a slash command: `/meeting-notes-summary`.

## 7. A skill with a script (intermediate)

Skills can include code that Claude runs, which is great for exact, repeatable steps.

```
csv-quality-check/
├── SKILL.md
└── scripts/
    └── check.py
```

`SKILL.md`
```markdown
---
name: csv-quality-check
description: Checks a CSV file for empty cells, duplicate rows and invalid emails and produces a short quality report. Use when the user asks to validate, clean or check a CSV or spreadsheet export.
---
# CSV quality check
1. Run `python scripts/check.py <path-to-csv>`.
2. Read the JSON it prints.
3. Report: total rows, empty cells per column, duplicate rows, invalid emails (show up to 10 examples).
4. Suggest fixes, but do not modify the file unless the user asks.
```

`scripts/check.py`
```python
import csv, json, re, sys
from collections import Counter

path = sys.argv[1]
email_re = re.compile(r"^[^@\s]+@[^@\s]+\.[^@\s]+$")
with open(path, newline="", encoding="utf-8") as f:
    rows = list(csv.DictReader(f))

empty = Counter()
bad_emails = []
for i, row in enumerate(rows, start=2):
    for col, val in row.items():
        if not (val or "").strip():
            empty[col] += 1
        if col and "email" in col.lower() and val and not email_re.match(val):
            bad_emails.append({"line": i, "value": val})

dupes = len(rows) - len({tuple(r.items()) for r in rows})
print(json.dumps({"rows": len(rows), "empty_by_column": empty,
                  "duplicate_rows": dupes, "invalid_emails": bad_emails[:50]}, indent=2))
```

## 8. Best practices (from experience)

1. **One skill = one job.** "Write release notes" is good; "do all my writing" is not.
2. **Description first.** Spend the most time on it. Test with 5 different phrasings.
3. **Keep SKILL.md short** (ideally under ~500 lines); move details into reference files and tell Claude when to read them.
4. **Give examples** of perfect output.
5. **Prefer scripts for exact steps** (calculations, validations, file conversions).
6. **Version your skills in git** (a `skills/` folder in a repo) so you can track changes and share with your team.
7. **Security:** only install skills from sources you trust. A skill can contain code and instructions; read it before installing.
8. **Iterate:** after a few uses, ask Claude *"What in this skill was unclear or slowed you down?"* and improve it.

## 9. Sharing skills with a team

- **Team/Enterprise:** admins can provision skills for the whole organization.
- **Claude Code:** commit `.claude/skills/` to your repo, or distribute skills in a **plugin** (Module 11).
- **API:** upload skills via the Skills API and attach them to requests (Module 14).

---

## 🛠 Hands-on

1. Ask Claude to interview you and design a skill for a task you repeat weekly.
2. Build the folder, write `SKILL.md`, zip it correctly and upload it to claude.ai.
3. Test it with 3 different phrasings. If it doesn't trigger, improve the description.
4. Install the same skill in Claude Code (after Module 10) under `~/.claude/skills/` and run it with `/skill-name`.
5. Add a small script to a skill (copy the CSV checker) and test it on a real CSV.

## ✅ Checkpoint

- [ ] I can explain progressive disclosure in one sentence.
- [ ] I can write valid frontmatter with a strong description.
- [ ] I uploaded a working skill to claude.ai.
- [ ] I know where personal and project skills live for Claude Code.
- [ ] I know when to use a skill instead of a project.

**Next:** [Module 08: Desktop and mobile apps in depth](08-desktop-and-mobile.md)
