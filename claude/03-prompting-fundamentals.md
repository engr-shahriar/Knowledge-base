# Module 03: Prompting-এর মূল কথা

> **কেন এটা জরুরি:** সাধারণ মানের উত্তর আর চমৎকার উত্তরের পার্থক্য প্রায় সবসময়ই prompt-এ। ভালো prompt token-ও বাঁচায়, কারণ বারবার আগে-পিছে না করে প্রথমবারেই ঠিক উত্তর পান।

**সময়:** ১–২ ঘণ্টা (অনুশীলনসহ) · **Level:** Beginner → Intermediate

> 💡 Claude বাংলা খুব ভালো বোঝে। Prompt বাংলা বা ইংরেজি যেকোনো ভাষায় লিখতে পারেন। এই module-এর উদাহরণগুলো বেশিরভাগ ইংরেজিতে, যাতে আপনি হুবহু copy করে ব্যবহার করতে পারেন; চাইলে বাংলায় অনুবাদ করে নিন।

---

## ১. মানসিক মডেল: একজন মেধাবী নতুন সহকর্মীকে brief করা

কল্পনা করুন আপনি একজন মেধাবী বিশেষজ্ঞকে নিয়োগ দিয়েছেন, যিনি *আজই* যোগ দিয়েছেন। তিনি পৃথিবী সম্পর্কে অনেক জানেন, কিন্তু **আপনার সম্পর্কে, আপনার কোম্পানি, আপনার শ্রোতা বা আপনার কাছে "ভালো" মানে কী, তা কিছুই জানেন না।** ভালো একটা briefing-এ আপনি ওই মানুষটাকে যা বলতেন, Claude-কেও ঠিক তা-ই বলুন।

খারাপ briefing: *"মিটিং নিয়ে একটা email লেখো।"*
ভালো briefing: *"আমার team-কে (৬ জন engineer) একটা ছোট, বন্ধুত্বপূর্ণ email লেখো যে বৃহস্পতিবারের sprint review শুক্রবার বিকেল ৩টায় সরানো হলো, কারণ client demo সরে গেছে। ৮০ শব্দের কম, ক্ষমা চাওয়ার সুর নয়, শেষে জিজ্ঞেস করো কারও সমস্যা আছে কিনা।"*

## ২. দারুণ prompt-এর ৬টি উপাদান

কাজ যতটা দরকার, ততগুলো ব্যবহার করুন। সহজ প্রশ্নে শুধু প্রথমটাই যথেষ্ট।

| # | উপাদান | যে প্রশ্নের উত্তর দেয় | উদাহরণ |
|---|---|---|---|
| 1 | **Task (কাজ)** | ঠিক কী চান? | "এই চুক্তিপত্রটা summary করো।" |
| 2 | **Context (প্রেক্ষাপট)** | কেন? কার জন্য? পটভূমি কী? | "আমি ছোট ব্যবসার মালিক, নতুন supplier-এর সাথে চুক্তি করছি; আমি আইনজীবী নই।" |
| 3 | **Input / material** | Claude কী থেকে কাজ করবে? | PDF attach করুন, data paste করুন। |
| 4 | **Format** | Output দেখতে কেমন হবে? | "Clause, এর মানে কী, ঝুঁকি (Low/Med/High) column সহ একটা table।" |
| 5 | **Constraints / মানদণ্ড** | দৈর্ঘ্য, সুর, কী এড়াতে হবে, "শেষ" মানে কী | "সহজ ভাষায়, সর্বোচ্চ ১ পাতা, অস্বাভাবিক কিছু থাকলে চিহ্নিত করো।" |
| 6 | **Examples (উদাহরণ)** | শুধু বলবেন না, দেখান | "গতবার যে summary আমার পছন্দ হয়েছিল সেটা এই: ..." |

**Copy করার মতো template**

```text
Task: <what you want>
Context: <who you are, who it's for, why it matters>
Material: <attached / pasted below>
Format: <structure, length, style>
Constraints: <must / must not>
Example of what good looks like (optional): <...>
```

## ৩. দশটি কার্যকর কৌশল (আগে/পরে উদাহরণসহ)

### ৩.১ শ্রোতা আর লক্ষ্য নির্দিষ্ট করে বলুন
- ❌ "Explain Kubernetes."
- ✅ "Explain Kubernetes to a Windows sysadmin who has never used containers. Use an analogy to things they know (VMs, services). 300 words."

### ৩.২ শুধু কী চান না তা নয়, কী *চান* তা বলুন
- ❌ "খুব technical হয়ো না।"
- ✅ "একজন non-technical manager-এর জন্য লেখো: কোনো jargon নয়, ছোট বাক্য, একটা বাস্তব উদাহরণ।"

### ৩.৩ নিয়মের পেছনের কারণ বলুন
কারণ বুঝলে Claude নিয়ম আরও ভালো মানে।
- ✅ "১৬০ অক্ষরের মধ্যে রাখো, কারণ এটা SMS হিসেবে যাবে।"

### ৩.৪ লম্বা prompt-এ structure ব্যবহার করুন (heading বা XML-ধাঁচের tag)
কয়েকটা জিনিস একসাথে paste করলে label দিন, যাতে Claude মিশিয়ে না ফেলে:

```text
Compare the two proposals below for cost, timeline and risk.

<proposal_a>
...paste...
</proposal_a>

<proposal_b>
...paste...
</proposal_b>

Answer in a table, then give your recommendation in 3 sentences.
```

### ৩.৫ লম্বা document আগে, প্রশ্ন শেষে
লম্বা material হলে আগে document paste/attach করুন, প্রশ্নটা একদম শেষে করুন। উত্তর লক্ষণীয়ভাবে ভালো হয়।

### ৩.৬ উদাহরণ দেখান (few-shot)
নির্দিষ্ট একটা style চাইলে ১–৩টা উদাহরণ দেখান। Claude pattern খুব ভালো নকল করে।

```text
Turn customer comments into tags. Examples:
"App crashes when I upload a photo" → bug, upload, mobile
"Love the new dark mode!" → praise, ui
Now tag these:
1. "Billing page shows wrong currency"
2. "Can you add export to Excel?"
```

### ৩.৭ Claude-কে ভেবে দেখতে বা আগে পরিকল্পনা করতে বলুন
কঠিন সমস্যায়: *"উত্তর দেওয়ার আগে তুমি কী কী ধরে নিচ্ছ আর কোন ধাপগুলো অনুসরণ করবে তার list দাও।"* বর্তমান model গুলো ভেতরে ভেতরে এমনিতেই ভাবে, কিন্তু দৃশ্যমান পরিকল্পনা চাইলে *আপনি* ভুল ধারণা আগেভাগে ধরতে পারবেন।

### ৩.৮ Claude-কে একটা ভূমিকা দিন (পরিমিতভাবে)
*"You are an experienced tax accountant in Bangladesh reviewing a freelancer's expenses."* ভূমিকা শব্দভাণ্ডার আর গভীরতা ঠিক করে দেয়। তবে পদবির চেয়ে কাজের প্রেক্ষাপট বেশি গুরুত্বপূর্ণ।

### ৩.৯ অনিশ্চয়তা নিয়ে সৎ থাকতে বলুন
*"কোনো তথ্যে নিশ্চিত না হলে সেটা বলো, আর কীভাবে যাচাই করতে পারি তা জানাও। কোনো source বানিয়ো না।"* এতে hallucination অনেক কমে।

### ৩.১০ নির্দিষ্ট feedback দিয়ে ধাপে ধাপে উন্নত করুন
"আরও ভালো করো" না বলে ঠিক কী বদলাতে হবে বলুন:
*"ভালো হয়েছে। এখন: ভূমিকা ২ বাক্যে আনো, ৩ নম্বর bullet-এর জায়গায় একটা খরচের হিসাব দাও, বাকি সব অপরিবর্তিত রাখো।"*

## ৪. রোজকার কাজের prompt pattern

| কাজ | Pattern |
|---|---|
| **কিছু শেখা** | "Teach me X step by step. Start by asking what I already know. After each step, give me a tiny exercise and wait for my answer." |
| **সিদ্ধান্ত নেওয়া** | "I'm choosing between A and B for <goal>. Ask me up to 5 questions first, then compare them on <criteria> and recommend one." |
| **লেখা** | "Draft a <type> for <audience> about <topic>. Tone: <tone>. Length: <n>. Include <must-haves>." |
| **Review** | "Review this <document/code> as a strict <expert>. List problems by severity, quote the exact part, and suggest a fix for each." |
| **Summary** | "Summarize for <audience> in <n> bullets. Then list decisions, deadlines, owners and open questions." |
| **Brainstorm** | "Give me 20 ideas for <X>. Make 5 of them unusual. Then pick your top 3 and explain why." |
| **Data বের করা** | "From the attached invoices, extract date, vendor, total, currency into a CSV table. If a field is missing, write N/A." |
| **Role-play / মহড়া** | "Play a tough hiring manager for a DevOps role. Interview me one question at a time, then score my answers." |

## ৫. Interview কৌশল (Claude *আপনাকে* প্রশ্ন করে)

কী কী নির্দিষ্ট করে বলতে হবে বুঝতে না পারলে, উল্টে দিন:

```text
I want to <goal>. Before you do anything, ask me the questions you need
answered to do this really well. Ask them all at once, numbered.
```

এক message-এ প্রশ্নগুলোর উত্তর দিন; ফলাফল সাধারণত চমৎকার হয়।

## ৬. Meta-prompting: prompt-টাই Claude-কে দিয়ে লেখান

```text
I want to use you every week to turn my raw meeting notes into a clean summary
for my manager. Write me the best reusable prompt for that, with placeholders.
```

যে prompt দেবে সেটা সংরক্ষণ করুন। পরে এ ধরনের prompt-কে **Project instruction** (Module 06) বা **Skill** (Module 07)-এ রূপান্তর করবেন।

## ৭. সাধারণ ভুল

| ভুল | সমাধান |
|---|---|
| একটা বিশাল অস্পষ্ট প্রশ্ন | ধাপে ভাগ করুন, বা ৬টি উপাদান দিন |
| বারবার "না, ভুল" বলে শোধরানো | হারানো তথ্যসহ মূল prompt edit করুন |
| প্রতিটা chat-এ একই লম্বা document paste করা | Project-এ রাখুন (Module 06) |
| জরুরি কাজে প্রথম উত্তরই মেনে নেওয়া | জিজ্ঞেস করুন "এই উত্তরে কী ভুল থাকতে পারে?" বা যাচাই করুন |
| খুব লম্বা, ALL-CAPS, "YOU MUST" ধরনের নিয়ম | কারণসহ শান্ত, স্পষ্ট নির্দেশনা বেশি কাজ করে |
| কখনো নতুন chat শুরু না করা | নতুন বিষয় = নতুন chat (সস্তা, ধারালো উত্তর) |

---

## 🛠 Hands-on

1. এই সপ্তাহের একটা আসল কাজ নিন। "খারাপ" এক লাইনের prompt লিখে পাঠান। তারপর **নতুন chat-এ** ৬টি উপাদানসহ একটা version লিখুন। উত্তর দুটো তুলনা করুন।
2. পরিকল্পনা করতে চান এমন কিছুতে (ভ্রমণ, শেখার লক্ষ্য, project) **interview কৌশল** ব্যবহার করুন।
3. একটা **few-shot** অনুশীলন করুন: আপনি to-do item কীভাবে লেখা পছন্দ করেন তার ৩টা উদাহরণ দিন, তারপর ১০টা এলোমেলো note রূপান্তর করতে দিন।
4. **Meta-prompting** দিয়ে প্রতি সপ্তাহে ব্যবহার করবেন এমন একটা reusable prompt বানান। Notebook-এ লিখে রাখুন।
5. আপনি জানেন এমন বিষয়ে প্রশ্ন করুন, সাথে যোগ করুন *"নিশ্চিত না হলে বলো।"* Claude অনিশ্চয়তা ঠিকভাবে জানায় কিনা দেখুন।

## ✅ Checkpoint

- [ ] মুখস্থ থেকে ৬টি উপাদান বলতে পারি।
- [ ] Paste করা material আলাদা করতে tag/heading কীভাবে ব্যবহার করতে হয় জানি।
- [ ] অন্তত একবার interview কৌশল আর meta-prompting ব্যবহার করেছি।
- [ ] উত্তরের সাথে তর্ক না করে prompt edit করি।
- [ ] আমার কাছে অন্তত ৩টা সংরক্ষিত prompt আছে যেগুলো ভালো কাজ করে।

**পরবর্তী:** [Module 04: Token, usage limit আর সাশ্রয়ের কৌশল](04-tokens-and-cost-saving.md)
