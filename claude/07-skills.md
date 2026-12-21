# Module 07: Skills

> **কেন এটা জরুরি:** একটা Skill দিয়ে আপনি Claude-কে একটা procedure *একবার* শেখান (আপনি কীভাবে report লেখেন, আপনার team কীভাবে code review করে, আপনার brand-এর slide কীভাবে বানায়), আর সেটা স্বয়ংক্রিয়ভাবে প্রয়োগ হয়: claude.ai, desktop app, Cowork, Claude Code আর API-তে।

**সময়:** ১.৫ ঘণ্টা · **Level:** Power user → Builder · **Plan:** সব plan-এ পাওয়া যায় (code execution চালু থাকতে হবে)

---

## ১. Skill কী? (সহজ ভাষায়)

একটা **Skill** হলো এমন একটা folder, যাতে একটা instruction file (`SKILL.md`) থাকে, আর ঐচ্ছিকভাবে সহায়ক file: template, reference doc, উদাহরণ আর script।

এটাকে রান্নাঘরের ড্রয়ারে রাখা **রেসিপি কার্ডের** মতো ভাবুন:

- Claude সব skill-এর শুধু **কার্ডের শিরোনাম আর এক লাইনের বর্ণনা** দেখে (token-এ খুবই সস্তা)।
- আপনার অনুরোধ কোনো বর্ণনার সাথে মিলে গেলে Claude **ওই কার্ডটা খোলে** আর অনুসরণ করে।
- রেসিপিতে যদি লেখা থাকে "sauces.md দেখো" বা "scale.py চালাও", Claude সেই file গুলো **শুধু দরকার হলেই** খোলে।

"শুধু দরকারিটা load করা"র এই design-কে বলে *progressive disclosure*। এর মানে, Claude-এর context না ভরিয়েই অনেক skill install করে রাখতে পারেন।

```
my-skill/
├── SKILL.md          ← বাধ্যতামূলক: name + description + instructions
├── reference.md      ← ঐচ্ছিক: বিস্তারিত, শুধু দরকার হলে load হয়
├── templates/
│   └── report.docx   ← ঐচ্ছিক: Claude ব্যবহার করতে পারে এমন file
└── scripts/
    └── check.py      ← ঐচ্ছিক: Claude চালাতে পারে এমন code
```

## ২. আপনার কাছে আগে থেকেই থাকা built-in skill

Anthropic কিছু skill দিয়ে দেয় যা file তৈরির কাজ চালায়: **Word (docx), Excel (xlsx), PowerPoint (pptx), PDF**। আপনি spreadsheet চাইলে Claude স্বয়ংক্রিয়ভাবে Excel skill load করে। **Settings → Capabilities / Skills** (বা *Customize → Skills*)-এ skill দেখতে ও চালু/বন্ধ করতে পারবেন।

## ৩. Skills বনাম Projects বনাম Prompts

| | Prompt | Project | Skill |
|---|---|---|---|
| কোথায় থাকে | একটা message-এ | একটা workspace-এ | আপনার account-এ (যেকোনো chat), Claude Code, API |
| কীসের জন্য সেরা | একবারের অনুরোধ | File সহ একটা বিষয় | একটা পুনরাবৃত্ত **how-to** |
| Code/template রাখা যায় | না | শুধু file | হ্যাঁ, script আর template |
| কখন load হয় | সবসময় (আপনি লিখেছেন) | ওই project-এ সবসময় | শুধু প্রাসঙ্গিক হলে |

## ৪. SKILL.md-এর গঠন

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

💡 Skill-এর ভেতরের instruction বাংলায়ও লিখতে পারেন। তবে `description` ইংরেজি আর বাংলা দুই ভাষার keyword মিশিয়ে লিখলে ভালো, কারণ ব্যবহারকারী যেকোনো ভাষায় অনুরোধ করতে পারেন (যেমন "summarize meeting / মিটিং-এর সারাংশ")।

**Frontmatter (`---` লাইন দুটোর মাঝের অংশ)**

| Field | বাধ্যতামূলক? | নিয়ম |
|---|---|---|
| `name` | হ্যাঁ | ছোট হাতের অক্ষর, hyphen, সর্বোচ্চ ৬৪ অক্ষর; folder-এর নামের সাথে মিল থাকা উচিত |
| `description` | হ্যাঁ | সর্বোচ্চ ১,০২৪ অক্ষর। **সবচেয়ে গুরুত্বপূর্ণ লাইন:** বলুন এটা *কী করে* আর *কখন ব্যবহার করতে হবে*। Claude এর ভিত্তিতেই skill load করার সিদ্ধান্ত নেয়। |
| `dependencies` | ঐচ্ছিক | যেমন `python>=3.8, pandas>=1.5` |

💡 **ভালো description লেখা:** ব্যবহারকারী আসলে যে শব্দগুলো বলবেন সেগুলো রাখুন ("summarize a meeting", "transcript", "minutes")। অস্পষ্ট description = এমন skill যা কখনো চালু হয় না।

## ৫. claude.ai-তে skill তৈরি ও upload (ধাপে ধাপে)

1. **Code execution and file creation** চালু আছে কিনা নিশ্চিত করুন (Settings → Capabilities)।
2. কম্পিউটারে skill-এর নামের সাথে হুবহু মিলিয়ে একটা folder বানান: `meeting-notes-summary/`।
3. ভেতরে উপরের content দিয়ে `SKILL.md` তৈরি করুন (যেকোনো text editor: Notepad, VS Code, gedit)।
4. (ঐচ্ছিক) `example-output.md` যোগ করুন।
5. **Folder-টা zip করুন** যাতে folder নিজেই zip-এর ভেতরে থাকে:
   - 🪟 Windows: folder-এ right-click → *Send to → Compressed (zipped) folder* (Windows 11-এ *Compress to ZIP file*)।
   - 🐧 Linux: `zip -r meeting-notes-summary.zip meeting-notes-summary/`
   ```
   ✅ meeting-notes-summary.zip
        └── meeting-notes-summary/
              └── SKILL.md
   ❌ meeting-notes-summary.zip
        └── SKILL.md            (file সরাসরি root-এ: ভুল)
   ```
6. **Settings → Capabilities → Skills** (বা claude.ai *Customize → Skills*)-এ যান → **Add / Upload skill** → zip বাছুন।
7. Skill **চালু** আছে কিনা নিশ্চিত করুন (toggle on)।
8. পরীক্ষা: নতুন chat শুরু করুন, এলোমেলো কিছু meeting note paste করে বলুন "summarize this meeting"। Claude skill ব্যবহার করছে বলে উল্লেখ করে কিনা খেয়াল করুন।

💡 **Shortcut:** Claude-কে দিয়েই বানিয়ে নিন: *"Help me create a skill that does X. Interview me, then give me the SKILL.md and package it as a zip."* একটা built-in **skill-creator** skill-ও আছে যা ধাপে ধাপে দেখায়।

## ৬. Claude Code-এ Skills (আপনার কম্পিউটারে)

Claude Code disk-এর folder থেকে skill পড়ে, zip লাগে না:

| অবস্থান | পরিধি |
|---|---|
| `~/.claude/skills/<name>/SKILL.md` | ব্যক্তিগত: আপনার সব project |
| `<your-repo>/.claude/skills/<name>/SKILL.md` | Project: git দিয়ে team-এর সাথে share হয় |

🐧 Linux / macOS:
```bash
mkdir -p ~/.claude/skills/meeting-notes-summary
nano ~/.claude/skills/meeting-notes-summary/SKILL.md     # content paste করে save করুন
```

🪟 Windows (PowerShell):
```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills\meeting-notes-summary"
notepad "$env:USERPROFILE\.claude\skills\meeting-notes-summary\SKILL.md"
```

`claude` চালু করুন, তারপর কাজটা বর্ণনা করুন (Claude নিজেই skill load করবে) অথবা slash command হিসেবে সরাসরি ডাকুন: `/meeting-notes-summary`।

## ৭. Script সহ একটা skill (মধ্যম স্তর)

Skill-এ এমন code রাখা যায় যা Claude চালায়; নিখুঁত, পুনরাবৃত্ত ধাপের জন্য দারুণ।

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

## ৮. সেরা অভ্যাস (অভিজ্ঞতা থেকে)

1. **এক skill = এক কাজ।** "Release notes লেখো" ভালো; "আমার সব লেখালেখি করো" নয়।
2. **আগে description।** এতেই সবচেয়ে বেশি সময় দিন। ৫ রকম ভাষায় অনুরোধ করে পরীক্ষা করুন।
3. **SKILL.md ছোট রাখুন** (আদর্শভাবে ~৫০০ লাইনের কম); বিস্তারিত reference file-এ সরান আর Claude-কে বলে দিন কখন পড়তে হবে।
4. **নিখুঁত output-এর উদাহরণ দিন।**
5. **নিখুঁত ধাপের জন্য script ব্যবহার করুন** (হিসাব, যাচাই, file রূপান্তর)।
6. **Skill গুলো git-এ version করুন** (repo-তে একটা `skills/` folder), যাতে পরিবর্তন ট্র্যাক আর team-এর সাথে share করা যায়।
7. **নিরাপত্তা:** শুধু বিশ্বস্ত উৎসের skill install করুন। Skill-এ code আর instruction থাকতে পারে; install করার আগে পড়ে নিন।
8. **ধাপে ধাপে উন্নত করুন:** কয়েকবার ব্যবহারের পর জিজ্ঞেস করুন *"এই skill-এর কোন অংশ অস্পষ্ট ছিল বা তোমাকে ধীর করেছে?"* আর উন্নত করুন।

## ৯. Team-এর সাথে skill share করা

- **Team/Enterprise:** admin পুরো প্রতিষ্ঠানের জন্য skill provision করতে পারেন।
- **Claude Code:** `.claude/skills/` আপনার repo-তে commit করুন, বা **plugin**-এ skill বিতরণ করুন (Module 11)।
- **API:** Skills API দিয়ে skill upload করে request-এ যুক্ত করুন (Module 14)।

---

## 🛠 Hands-on

1. প্রতি সপ্তাহে করেন এমন একটা কাজের জন্য Claude-কে দিয়ে interview নিয়ে একটা skill design করান।
2. Folder বানান, `SKILL.md` লিখুন, ঠিকভাবে zip করে claude.ai-তে upload করুন।
3. ৩ রকম ভাষায় (একটা বাংলায়) অনুরোধ করে পরীক্ষা করুন। চালু না হলে description উন্নত করুন।
4. একই skill Claude Code-এ (Module 10-এর পর) `~/.claude/skills/`-এর নিচে install করে `/skill-name` দিয়ে চালান।
5. একটা skill-এ ছোট একটা script যোগ করুন (CSV checker-টা copy করুন) আর একটা আসল CSV-তে পরীক্ষা করুন।

## ✅ Checkpoint

- [ ] এক বাক্যে progressive disclosure ব্যাখ্যা করতে পারি।
- [ ] শক্তিশালী description সহ সঠিক frontmatter লিখতে পারি।
- [ ] claude.ai-তে একটা কাজের skill upload করেছি।
- [ ] Claude Code-এর জন্য ব্যক্তিগত আর project skill কোথায় থাকে জানি।
- [ ] কখন project-এর বদলে skill ব্যবহার করতে হয় জানি।

**পরবর্তী:** [Module 08: Desktop আর mobile app বিস্তারিত](08-desktop-and-mobile.md)
