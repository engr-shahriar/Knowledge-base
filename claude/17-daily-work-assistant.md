# Module 17: Claude-কে আপনার দৈনন্দিন কাজের Assistant বানানো

> **কেন এটা জরুরি:** আলাদা আলাদা feature জানা এক জিনিস, আর সেগুলো জুড়ে একটা "সবসময় প্রস্তুত personal assistant" বানানো আরেক জিনিস। এই module-এ একবার setup করবেন, তারপর প্রতিদিনের রুটিন (পরিকল্পনা, email, meeting, লেখা, analysis, report) Claude-কে দিয়ে চালাবেন।

**সময়:** setup ১.৫–২ ঘণ্টা, তারপর প্রতিদিন ১০–২০ মিনিট · **Level:** Power user · **লাগবে:** Pro বা উপরের plan (Cowork আর scheduled task-এর জন্য), Claude desktop app, ফোনে Claude app

> এখানে "agent চালু করা" মানে কোনো আলাদা software নয়। আপনার account-এ কয়েকটা জিনিস (profile, memory, connector, project, skill, Cowork schedule) একবার সাজিয়ে রাখলেই Claude আপনার কাজের প্রেক্ষাপট জেনে আপনার হয়ে কাজ করা একটা assistant হয়ে যায়। নিজস্ব code-চালিত agent চাইলে Module 15 দেখুন।

---

## ১. বড় ছবি: আপনার assistant-এর ৬টা স্তর

```
┌───────────────────────────────────────────────────────────────┐
│ 6. Phone + voice      → যেকোনো জায়গা থেকে ডাকা, খোঁজ নেওয়া      │
│ 5. Cowork schedules   → নিজে নিজে চলা রুটিন (প্রতিদিন/সপ্তাহে)    │
│ 4. Skills             → আপনার কাজের "কীভাবে করতে হয়" নিয়ম       │
│ 3. "My Work" Project  → আপনার কাজের file আর স্থায়ী নির্দেশনা       │
│ 2. Connectors         → Gmail, Calendar, Drive, Slack, GitHub...  │
│ 1. Profile + Memory   → Claude আপনাকে চেনে                       │
└───────────────────────────────────────────────────────────────┘
```

নিচ থেকে উপরে একবার সেট করুন। প্রতিটা স্তর পরেরটাকে আরও কার্যকর করে।

## ২. ধাপ ১: Profile আর Memory (১৫ মিনিট)

**Settings → Profile**-এ লিখুন (উদাহরণ, নিজের মতো বদলে নিন):

```text
আমি একজন DevOps engineer, ঢাকায় একটা software কোম্পানিতে কাজ করি।
আমার কাজ: server monitoring, deployment, team-এর জন্য report, client email।
উত্তর বাংলায় দিও, কিন্তু technical term, command আর code ইংরেজিতে রেখো।
Client বা boss-এর জন্য লেখা email/report ইংরেজিতে, professional সুরে।
সংক্ষিপ্ত উত্তর পছন্দ করি: আগে মূল কথা, তারপর বিস্তারিত।
আমার timezone Asia/Dhaka (UTC+6), কর্মদিবস রবি–বৃহস্পতি।
```

তারপর **Memory** চালু করুন (Settings → Memory/Capabilities)। কাজের মাঝে মাঝে বলুন: *"মনে রেখো, আমাদের production release হয় প্রতি বুধবার।"*

## ৩. ধাপ ২: Connector যুক্ত করুন (১৫ মিনিট)

**Settings → Connectors** থেকে শুধু যা আসলেই কাজে লাগে:

| Connector | Assistant কী করতে পারবে |
|---|---|
| Gmail / Outlook | Inbox summary, উত্তরের খসড়া, জরুরি mail খোঁজা |
| Google Calendar / Outlook Calendar | দিনের পরিকল্পনা, meeting-এর প্রস্তুতি, ফাঁকা সময় খোঁজা |
| Google Drive / OneDrive | Document খোঁজা, পড়া, তুলনা |
| Slack / Teams | Thread summary, কী মিস করেছেন |
| GitHub / Jira / Asana / Notion | Task, issue, project status |

⚠️ প্রতিটা connector-এর permission screen পড়ুন। শুরুতে "draft করো, পাঠাবে না" নিয়ম মেনে চলুন।

## ৪. ধাপ ৩: "My Work" Project বানান (২০ মিনিট)

Module 06-এর মতো একটা project বানান, নাম দিন **My Work Assistant**।

**Knowledge-এ রাখুন:** আপনার job description বা ভূমিকা, team-এর সদস্য আর তাদের দায়িত্ব (একটা ছোট table), চলমান project-এর list, report-এর template, ভালো email-এর ২–৩টা উদাহরণ, কোম্পানির জরুরি নীতি।

**Instructions:**

```text
## তুমি কে
তুমি আমার personal work assistant। আমার দিন গুছিয়ে দাও, লেখা আর analysis-এ
সাহায্য করো, আর আমার সময় বাঁচাও।

## কাজের ধরন
- প্রতিটা উত্তর শুরু করো "মূল কথা" দিয়ে (১–৩ লাইন)।
- Task-এর list দিলে priority দাও: 🔴 আজই / 🟡 এই সপ্তাহে / 🟢 পরে।
- Email-এর খসড়া ইংরেজিতে, আমার উদাহরণ email-এর সুরে। কখনো নিজে পাঠাবে না।
- সংখ্যা বা data থাকলে code দিয়ে হিসাব করো, অনুমান নয়।
- তথ্য না পেলে বলো; বানাবে না।

## Team আর project
team.md আর projects.md file দুটো সবসময়ের সত্য উৎস।
```

## ৫. ধাপ ৪: আপনার কাজের Skill (৩০ মিনিট)

যে কাজ প্রতি সপ্তাহে একই নিয়মে করেন, সেগুলোকে skill বানান (Module 07)। শুরু করার মতো ৩টা:

| Skill | কী করে |
|---|---|
| `daily-plan` | Calendar + inbox + task দেখে দিনের পরিকল্পনা, time-block সহ |
| `meeting-notes-summary` | Meeting note থেকে সিদ্ধান্ত, action item (owner + তারিখ), ঝুঁকি |
| `weekly-report` | সপ্তাহের কাজ থেকে boss-এর জন্য নির্দিষ্ট format-এ report |

**`daily-plan/SKILL.md` উদাহরণ:**

```markdown
---
name: daily-plan
description: Builds today's work plan from the user's calendar, unread email and open tasks, with time blocks and priorities. Use when the user asks to plan the day, says good morning, or asks "what should I do today" / "আজকের পরিকল্পনা".
---
# Daily plan
1. Read today's calendar events (connector). Note fixed meetings.
2. Scan unread/flagged email from the last 24h. List only items needing action.
3. Read open tasks (Jira/Asana/Notion or tasks.md in the project).
4. Output in Bengali (technical terms in English):
   - মূল কথা: today's 3 most important outcomes
   - Time-blocked schedule (Asia/Dhaka time), including 2 focus blocks of 90 min
   - Emails to answer today, with a one-line suggested reply each
   - Risks / things that may slip
5. Never send email or change calendar events. Suggest only.
```

## ৬. ধাপ ৫: Cowork দিয়ে রুটিন স্বয়ংক্রিয় করুন (৩০ মিনিট)

Desktop app → **Cowork**-এ scheduled task বানান (Module 09)। প্রতিটা task স্বয়ংসম্পূর্ণ করে লিখুন:

**সকালের briefing (প্রতি কর্মদিবস সকাল ৮:৩০):**
```text
Use the daily-plan skill. Save the plan as Briefings/YYYY-MM-DD.md in my
Work folder. Draft (don't send) replies for urgent emails and list them at
the end. Done when: the file exists and has a schedule, email list and risks.
```

**সাপ্তাহিক report (বৃহস্পতিবার বিকেল ৪টা):**
```text
Use the weekly-report skill. Inputs: this week's Briefings/*.md files,
closed Jira tickets, and my calendar. Create Reports/Week-NN.docx in the
company template. Don't send it. Done when: the docx has Summary,
Completed, In progress, Blockers, Next week sections.
```

**Inbox পরিষ্কার (প্রতিদিন বিকেল ৫টা):** "আজকের unanswered mail-এর list আর খসড়া উত্তর, পাঠাবে না।"

⚠️ Scheduled task চলতে কম্পিউটার চালু আর Claude app খোলা থাকতে হয়। Usage বেশি খরচ হয়, তাই যেগুলো আসলেই সময় বাঁচায় শুধু সেগুলো রাখুন।

## ৭. ধাপ ৬: ফোন আর voice

- ফোনের Claude app-এ একই account; "My Work Assistant" project সেখানেও আছে।
- যাতায়াতের পথে voice-এ: *"আজকের পরিকল্পনা পড়ে শোনাও"*, *"রাশেদকে deployment পিছানোর একটা email-এর খসড়া করো"*।
- Meeting-এর পর ফোনে voice note দিয়ে: *"এই meeting summary করো আর action item বের করো।"*

## ৮. প্রতিদিনের রুটিন (copy করুন)

| সময় | কোথায় | কী বলবেন / কী হয় |
|---|---|---|
| সকাল ৮:৩০ | Cowork (স্বয়ংক্রিয়) | Briefing file তৈরি হয় |
| সকাল ৯:০০ | Desktop, "My Work" project | *"Briefing দেখো। ১ নম্বর কাজটা শুরু করতে সাহায্য করো।"* |
| Meeting-এর আগে | Desktop/ফোন | *"১১টার meeting-এর জন্য এক পাতার prep: অংশগ্রহণকারী, আগের email, আমার ৩টা প্রশ্ন।"* |
| Meeting-এর পরে | ফোন voice বা paste | `meeting-notes-summary` skill |
| লেখার কাজ | Chat | *"এই bullet গুলো থেকে client-এর জন্য professional email, ১৫০ শব্দ।"* |
| Analysis | Chat + file upload | *"এই CSV-তে গত মাসের downtime বিশ্লেষণ করো, chart দাও, মূল ৩টা কারণ বলো।"* |
| দিনের শেষে | Chat | *"আজ কী শেষ হলো, কী বাকি, কাল কী আগে করব: ৫ লাইনে।"* |
| বৃহস্পতিবার | Cowork (স্বয়ংক্রিয়) | সাপ্তাহিক report তৈরি হয় |

## ৯. তৈরি করা আর analysis-এর জন্য কাজের prompt

**তৈরি করা (creation)**
- *"এই ৫টা পয়েন্ট থেকে একটা SOP document বানাও: উদ্দেশ্য, ধাপ, দায়িত্ব, checklist। Word file দাও।"*
- *"আমাদের নতুন backup নীতি নিয়ে team-এর জন্য ১০ slide-এর presentation বানাও, speaker notes সহ।"*
- *"এই technical incident non-technical management-এর জন্য ১ পাতায় ব্যাখ্যা করো।"*

**বিশ্লেষণ (analysis)**
- *"এই দুটো vendor-এর quotation তুলনা করো: খরচ, শর্ত, ঝুঁকি। Table আর সুপারিশ দাও।"*
- *"এই Excel-এ প্রতি মাসের খরচের trend দেখাও, অস্বাভাবিক বাড়তি খরচ চিহ্নিত করো।"* (code দিয়ে হিসাব করতে বলুন)
- *"এই log file থেকে সবচেয়ে বেশি ঘটা ৫টা error আর সম্ভাব্য কারণ বের করো।"*

**সিদ্ধান্ত**
- *"আমি X আর Y-এর মধ্যে বাছাই করছি। আগে আমাকে ৫টা প্রশ্ন করো, তারপর সুপারিশ দাও।"*

## ১০. ভালো অভ্যাস আর সতর্কতা

1. **"Draft, don't send" নিয়ম রাখুন** যতদিন না ভরসা তৈরি হয়; পাঠানো, মোছা, calendar বদলানো সবসময় নিজে অনুমোদন করুন।
2. **সপ্তাহে একবার project knowledge হালনাগাদ করুন** (team, project list)। পুরনো তথ্য = ভুল পরামর্শ।
3. **গোপন তথ্য:** কোম্পানির নীতি মেনে চলুন; কাজের data-র জন্য Team/Enterprise plan ভালো।
4. **Usage বাঁচান:** রুটিনের জন্য নতুন chat, লম্বা chat-এ summary করে নতুন করে শুরু (Module 04)।
5. **প্রতি মাসে পর্যালোচনা:** কোন রুটিন সময় বাঁচাচ্ছে, কোনটা বাদ দেবেন, কোন নতুন কাজ skill বানাবেন।

---

## 🛠 Hands-on

1. Profile লিখুন আর memory চালু করুন।
2. অন্তত ২টা connector যুক্ত করুন (email + calendar)।
3. "My Work Assistant" project বানিয়ে instruction আর ৩টা knowledge file দিন।
4. `daily-plan` skill বানিয়ে upload করুন, তারপর বলুন *"আজকের পরিকল্পনা দাও"*।
5. Cowork-এ সকালের briefing scheduled task বানান আর পরের দিন ফলাফল দেখুন।
6. এক সপ্তাহ রুটিন মেনে চলে লিখে রাখুন কত সময় বাঁচল।

## ✅ Checkpoint

- [ ] Assistant-এর ৬টা স্তর ব্যাখ্যা করতে পারি।
- [ ] Profile, memory, connector আর "My Work" project সেট করা আছে।
- [ ] অন্তত একটা নিজের কাজের skill চলছে।
- [ ] অন্তত একটা Cowork scheduled রুটিন চলছে।
- [ ] তৈরি আর analysis-এর কাজে নিয়মিত Claude ব্যবহার করি, আর পাঠানোর আগে নিজে যাচাই করি।

**পরবর্তী:** [Module 18: YouTube ও social media-র জন্য content তৈরি](18-content-creation-youtube.md)
