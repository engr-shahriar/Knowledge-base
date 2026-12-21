# Module 06: Projects

> **কেন এটা জরুরি:** একটা Project Claude-কে "প্রতি chat-এ অপরিচিত" থেকে "আপনার সব জানা সহকর্মী"-তে পরিণত করে। claude.ai-তে কাজ গোছানোর এটাই সবচেয়ে গুরুত্বপূর্ণ tool।

**সময়:** ১ ঘণ্টা · **Level:** Power user · **Plan:** Free-তে অল্প কয়েকটা project; Pro আর তার উপরে সীমাহীন।

---

## ১. Project কী?

একটা **Project** হলো এমন workspace, যেখানে তিনটা জিনিস একসাথে থাকে:

```
┌───────────────────────── Project: "Website Redesign" ──────────────────────────┐
│                                                                                 │
│  1. Instructions   → "তুমি আমাকে কোম্পানির site redesign করতে সাহায্য করছ।        │
│                       শ্রোতা: ছোট ব্যবসার মালিক। সবসময় আমাদের brand voice..."    │
│                                                                                 │
│  2. Knowledge      → brand-guide.pdf, sitemap.xlsx, competitor-notes.md,        │
│                       Google Drive folder, GitHub repo                          │
│                                                                                 │
│  3. Chats          → "Homepage copy", "SEO plan", "Navigation ideas", ...       │
│                       এখানকার প্রতিটা chat স্বয়ংক্রিয়ভাবে 1 + 2 জানে              │
│                                                                                 │
│  (+ project memory, + teammate-দের সাথে share করার সুবিধা)                       │
└─────────────────────────────────────────────────────────────────────────────────┘
```

Project-এর প্রতিটা নতুন chat **স্বয়ংক্রিয়ভাবে** instruction পায় আর knowledge ব্যবহার করতে পারে। আর বারবার upload বা ব্যাখ্যা করতে হয় না।

## ২. কখন project বানাবেন

একই বিষয়ে **২–৩টার বেশি chat** হবে, বা **বারবার ব্যবহার করবেন এমন reference material** থাকলে project বানান।

ভালো উদাহরণ:
- একটা চাকরি বা client ("Client: ACME Corp")
- একটা শেখার লক্ষ্য ("শূন্য থেকে DevOps শেখা")
- একটা পুনরাবৃত্ত কাজ ("সাপ্তাহিক newsletter")
- একটা codebase ("Inventory app")
- ব্যক্তিগত কোনো বিষয় ("বাড়ি মেরামত", "চাকরি খোঁজা")

## ৩. ধাপে ধাপে project তৈরি

1. Sidebar-এ **Projects → + New project** (বা *Create project*)-এ click করুন।
2. একটা **নাম** আর ছোট **description** দিন (এটা কীসের জন্য)।
3. Project খুলুন। ডানদিকে **Instructions** আর **Files/Knowledge** দেখবেন।
4. **Set project instructions** (বা edit instructions)-এ click করে লিখুন (নিচে template আছে)।
5. Knowledge-এর পাশের **+**-এ click করে **file upload** করুন, text content যোগ করুন, বা **Google Drive** / **GitHub** connect করুন।
6. *Project-এর ভেতর থেকে* একটা chat শুরু করুন।

## ৪. দারুণ project instruction লেখা

Instruction-কে আপনার বিশেষজ্ঞ সহকর্মীর স্থায়ী briefing হিসেবে ভাবুন। Instruction বাংলায় লিখতে পারেন; Claude তা মানবে।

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

**বাস্তব উদাহরণ: "Linux administration শেখা" project (বাংলায়)**

```text
## উদ্দেশ্য
তুমি আমার ধৈর্যশীল Linux শিক্ষক। আমি একজন Windows ব্যবহারকারী, Linux-এর
কোনো অভিজ্ঞতা নেই, ৩ মাসে junior sysadmin হতে শিখছি।

## শেখানোর ধরন
- বাংলায় ব্যাখ্যা করো, কিন্তু technical term আর command ইংরেজিতে রাখো।
- প্রতিটা ধারণা আগে Windows-এর সাথে তুলনা করে বোঝাও।
- প্রতিটা command-এর প্রতিটা flag এক লাইনে ব্যাখ্যা করো।
- প্রতিটা lesson-এর পর ৩টা অনুশীলনী দাও আর আমার উত্তরের অপেক্ষা করো।
- এই project-এর progress.md file দিয়ে আমার অগ্রগতি ট্র্যাক করো।

## নিরাপত্তা
Data মুছে ফেলে বা sudo লাগে এমন যেকোনো command-এর আগে স্পষ্টভাবে সতর্ক করো।
```

## ৫. Project knowledge: পরামর্শ

- **পরিমাণের চেয়ে মান:** ৫০০ পাতার স্তূপের চেয়ে কেন্দ্রীভূত ১০ পাতার guide ভালো।
- **File-এর নাম পরিষ্কার রাখুন** (`pricing-2026-Q4.pdf`, `final_v3_NEW.pdf` নয়)। তাহলে বলতে পারবেন "pricing file-টা ব্যবহার করো"।
- **Markdown আর text** সবচেয়ে কার্যকর; spreadsheet চলে; scan করা ছবিতে খরচ বেশি।
- **সতেজ রাখুন:** পুরনো file মুছে দিন, নইলে Claude পুরনো তথ্য উল্লেখ করতে পারে।
- **বড় knowledge:** project-এর knowledge বড় হয়ে গেলে Claude স্বয়ংক্রিয়ভাবে প্রতিবার সব না পড়ে সেটা *search* করে (retrieval), তাই অনেক বেশি জিনিস রাখা যায়।
- **Sync হওয়া source:** একটা Google Drive folder/doc বা GitHub repo যুক্ত করুন, যাতে project হালনাগাদ থাকে।

## ৬. Project memory আর sharing

- Memory চালু থাকলে প্রতিটা project ওই project-এর chat থেকে সিদ্ধান্ত আর প্রেক্ষাপটের **নিজস্ব memory** তৈরি করে, যা আপনার অন্য project থেকে আলাদা।
- **Team/Enterprise plan:** সহকর্মীদের সাথে project *view* বা *edit* হিসেবে share করুন। সবার chat একই instruction আর knowledge-এর সুবিধা পায়; share না করলে প্রত্যেকের chat ব্যক্তিগত থাকে।

## ৭. Projects বনাম Skills বনাম Profile preferences

| Feature | পরিধি | কীসের জন্য |
|---|---|---|
| **Profile preferences** | সব chat | আপনার সম্পর্কে সবসময় সত্য তথ্য (ভাষা, ভূমিকা) |
| **Project** | একটা workspace | নিজস্ব file আর instruction সহ একটা বিষয় |
| **Skill** (Module 07) | যেকোনো chat, শুধু প্রাসঙ্গিক হলে load হয় | একটা পুনরাবৃত্ত *procedure* (X কীভাবে করতে হয়), script/template সহ হতে পারে |

সহজ নিয়ম: **Project = "আমরা কী নিয়ে কাজ করছি"**, **Skill = "এক ধরনের কাজ কীভাবে করতে হয়"**।

## ৮. Copy করার মতো কিছু project setup

| Project | Instruction-এর মূল বিষয় | Knowledge |
|---|---|---|
| **চাকরি খোঁজা** | প্রতিটা চাকরির জন্য CV আর cover letter মানানসই করা, আবেদন ট্র্যাক করা | আপনার master CV, আগের cover letter, লক্ষ্য কোম্পানির list |
| **ছোট ব্যবসার support desk** | আমাদের নীতি মেনে ভদ্র উত্তরের খসড়া | FAQ, refund policy, product catalog |
| **Codebase সহকারী** | আমাদের coding standard মানা, পরিবর্তনের আগে ব্যাখ্যা | GitHub repo link, architecture.md, style guide |
| **পরীক্ষার প্রস্তুতি** | Quiz নেওয়া, দুর্বল বিষয় ট্র্যাক, spaced repetition | Syllabus, lecture note, আগের প্রশ্নপত্র |
| **Content calendar** | Brand voice, platform অনুযায়ী format | Brand guide, আগের সেরা post, calendar sheet |

---

## 🛠 Hands-on

1. আপনার জীবনের আসল কোনো বিষয়ে অন্তত ৩টা knowledge file সহ একটা project বানান।
2. Template ব্যবহার করে instruction লিখুন। এক পাতার মধ্যে রাখুন।
3. এর ভেতরে ৩টা আলাদা chat শুরু করুন। আপনি না বলে দিলেও Claude instruction মানছে কিনা নিশ্চিত হন।
4. File-এ নেই এমন একটা প্রশ্ন করুন: Claude সেটা বলে কিনা দেখুন (instruction অনুযায়ী)।
5. যা লক্ষ্য করলেন তার ভিত্তিতে instruction একবার উন্নত করুন।
6. (ঐচ্ছিক) Knowledge হিসেবে একটা Google Drive folder বা GitHub repo যুক্ত করুন।

## ✅ Checkpoint

- [ ] Project-এর তিনটা অংশ জানি।
- [ ] Instruction আর knowledge সহ একটা project বানিয়েছি।
- [ ] এমন instruction লিখতে পারি যা নির্ভরযোগ্যভাবে Claude-এর আচরণ বদলায়।
- [ ] কখন project, কখন skill, কখন profile preference তা জানি।

**পরবর্তী:** [Module 07: Skills](07-skills.md)
