# Module 06: Projects

> **Why this matters:** A Project turns Claude from a "stranger every chat" into a "teammate who already knows your stuff". It's the most important organizing tool in claude.ai.

**Time:** 1 hour · **Level:** Power user · **Plan:** Free has a small number of projects; Pro and above are unlimited.

---

## 1. What is a Project?

A **Project** is a workspace that bundles three things:

```
┌───────────────────────── Project: "Website Redesign" ──────────────────────────┐
│                                                                                 │
│  1. Instructions   → "You're helping me redesign our company site. Audience:    │
│                       small business owners. Always use our brand voice..."     │
│                                                                                 │
│  2. Knowledge      → brand-guide.pdf, sitemap.xlsx, competitor-notes.md,        │
│                       Google Drive folder, GitHub repo                          │
│                                                                                 │
│  3. Chats          → "Homepage copy", "SEO plan", "Navigation ideas", ...       │
│                       every chat here automatically knows 1 + 2                 │
│                                                                                 │
│  (+ project memory, + optional sharing with teammates)                          │
└─────────────────────────────────────────────────────────────────────────────────┘
```

Every new chat in a project **automatically** gets the instructions and can use the knowledge. No more re-uploading or re-explaining.

## 2. When to create a project

Create a project when you will have **more than 2–3 chats about the same subject**, or you have **reference material you'll use repeatedly**.

Good examples:
- A job or client ("Client: ACME Corp")
- A learning goal ("Learn DevOps from zero")
- A recurring task ("Weekly newsletter")
- A codebase ("Inventory app")
- A personal area ("House renovation", "Job search")

## 3. Create a project step by step

1. In the sidebar click **Projects → + New project** (or *Create project*).
2. Give it a **name** and a short **description** (what it's for).
3. Open the project. On the right you'll see **Instructions** and **Files/Knowledge**.
4. Click **Set project instructions** (or edit instructions) and write them (template below).
5. Click **+** next to knowledge to **upload files**, add text content, or connect **Google Drive** / **GitHub**.
6. Start a chat *from inside the project*.

## 4. Writing great project instructions

Treat instructions as the permanent briefing for your expert colleague.

**Template**

```text
## Purpose
You are helping me with <goal>. I am <role/expertise level>.

## Audience and tone
Outputs are for <audience>. Tone: <tone>. Language: <language>.

## How to use the knowledge
- <file A> is the source of truth for <topic>.
- If the files don't answer a question, say so before using general knowledge.

## Output rules
- Default format: <e.g. headings + bullets, max 1 page>.
- Always end with "Next steps" (max 3).
- Never <things to avoid>.

## Working style
- Ask clarifying questions if a request is ambiguous.
- When you make an assumption, state it.
```

**Real example: "Learn Linux administration" project**

```text
## Purpose
You are my patient Linux tutor. I'm a Windows user with zero Linux experience,
learning to become a junior sysadmin in 3 months.

## Teaching style
- Explain each concept with a Windows comparison first.
- Give every command with a one-line explanation of each flag.
- After each lesson give 3 practice tasks and wait for my answers.
- Track my progress using the file progress.md in this project.

## Safety
Warn me clearly before any command that deletes data or needs sudo.
```

## 5. Project knowledge: tips

- **Quality over quantity:** a focused 10-page guide beats a 500-page dump.
- **Name files clearly** (`pricing-2026-Q4.pdf`, not `final_v3_NEW.pdf`). You can then say "use the pricing file".
- **Markdown and text** are most efficient; spreadsheets work; scanned images cost more.
- **Keep it fresh:** delete outdated files, or Claude may quote old info.
- **Large knowledge:** when a project's knowledge gets large, Claude automatically switches to *searching* it (retrieval) instead of reading everything every time, so you can store much more.
- **Synced sources:** link a Google Drive folder/doc or a GitHub repo so the project stays up to date.

## 6. Project memory and sharing

- With memory on, each project builds its **own memory** of decisions and context from your chats in that project, separate from your other projects.
- **Team/Enterprise plans:** share a project with colleagues as *view* or *edit*. Everyone's chats benefit from the same instructions and knowledge; each person's chats stay private unless shared.

## 7. Projects vs Skills vs Profile preferences

| Feature | Scope | Use for |
|---|---|---|
| **Profile preferences** | All chats | Facts about you that are always true (language, role) |
| **Project** | One workspace | A subject with its own files and instructions |
| **Skill** (Module 07) | Any chat, loaded only when relevant | A reusable *procedure* (how to do X), possibly with scripts/templates |

Rule of thumb: **Project = "what we're working on"**, **Skill = "how to do a type of task"**.

## 8. Example project setups you can copy

| Project | Instructions focus | Knowledge |
|---|---|---|
| **Job search** | Tailor CVs and cover letters to each job, track applications | Your master CV, past cover letters, target-company list |
| **Small business support desk** | Draft polite replies using our policies | FAQ, refund policy, product catalog |
| **Codebase helper** | Follow our coding standards, explain before changing | GitHub repo link, architecture.md, style guide |
| **Exam prep** | Quiz me, track weak topics, spaced repetition | Syllabus, lecture notes, past papers |
| **Content calendar** | Brand voice, platform-specific formats | Brand guide, past top posts, calendar sheet |

---

## 🛠 Hands-on

1. Create a project for something real in your life with at least 3 knowledge files.
2. Write instructions using the template. Keep them under one page.
3. Start 3 different chats in it. Confirm Claude follows the instructions without you repeating them.
4. Ask a question the files *don't* answer: check Claude says so (as instructed).
5. Improve the instructions once based on what you noticed.
6. (Optional) Link a Google Drive folder or GitHub repo as knowledge.

## ✅ Checkpoint

- [ ] I know the three parts of a project.
- [ ] I created a project with instructions and knowledge.
- [ ] I can write instructions that change Claude's behavior reliably.
- [ ] I know when to use a project vs a skill vs profile preferences.

**Next:** [Module 07: Skills](07-skills.md)
