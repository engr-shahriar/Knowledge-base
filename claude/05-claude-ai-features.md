# Module 05: claude.ai-এর মূল Feature

> **কেন এটা জরুরি:** বেশিরভাগ মানুষ Claude-এর ক্ষমতার মাত্র ১০% ব্যবহার করেন। এই module আপনাকে claude.ai app-এর প্রতিটা প্রধান feature দেখিয়ে দেবে, যাতে বুঝতে পারেন কোন কাজে কোন tool।

**সময়:** ২ ঘণ্টা · **Level:** Beginner → Power user

> Product উন্নত হওয়ার সাথে feature-এর নাম আর menu সরে যায়। কোনো button ঠিক এই guide-এর জায়গায় না পেলে message box-এর **+** menu, **tools** menu বা **Settings**-এ দেখুন। বর্তমান অবস্থান help center-এ (https://support.claude.com) পাবেন।

---

## ১. File আর ছবি

**কী:** PDF, Word, Excel/CSV, text, code, ছবি আর screenshot attach করুন। Claude সেগুলো পড়ে উত্তর দেয়।

**কীভাবে:** **+** → *Upload a file*-এ click করুন, বা টেনে আনুন, বা screenshot paste করুন (Ctrl+V)।

**ভালো ব্যবহার**
- "এই ৪০ পাতার report আমার boss-এর জন্য summary করো।"
- "আমার screen-এর একটা error message-এর ছবি দিলাম: এর মানে কী আর কীভাবে ঠিক করব?"
- "এই দুটো চুক্তিপত্র তুলনা করে পার্থক্যগুলোর list দাও।"

💡 Spreadsheet-এর ক্ষেত্রে Claude code চালিয়ে হুবহু বিশ্লেষণ করতে পারে (অংশ ৪ দেখুন)।

## ২. Artifacts: Claude আপনার জন্য যা বানায়

**কী:** Claude যখন বড় কিছু তৈরি করে (document, web page, ছোট app, diagram, SVG, chart), সেটা **artifact** নামের একটা আলাদা panel-এ দেখায়। আপনি দেখতে, পরিবর্তন চেয়ে edit করাতে, download, publish/share করতে আর রেখে দিতে পারেন।

**চেষ্টা করুন:**
```text
Build an interactive monthly budget calculator as an artifact: inputs for
income and 8 expense categories, a pie chart, and a "savings rate" result.
```
তারপর উন্নত করুন: *"একটা dark mode toggle যোগ করো"*, *"মানগুলো browser-এ save করো যাতে ফিরে এলে থাকে"*।

**AI-চালিত artifact:** artifact নিজেই Claude-কে call করতে পারে, তাই ছোট AI app (flashcard tutor, document classifier) বানিয়ে share করতে পারেন। Usage গোনা হয় যিনি দেখছেন *তাঁর* account থেকে, আপনার নয়।

## ৩. File তৈরি (Word, Excel, PowerPoint, PDF)

**Code execution and file creation** চালু থাকলে (Settings → Capabilities), Claude আসল download-যোগ্য file বানাতে পারে:

```text
Create an Excel workbook tracking my 5 projects with columns for status,
owner, deadline, and a formula that flags overdue items in red.
```

```text
এই outline থেকে speaker notes সহ ১০ slide-এর একটা PowerPoint বানাও।
```

## ৪. Code execution / analysis

Claude একটা নিরাপদ sandbox-এ code লিখে চালাতে পারে: নিখুঁত হিসাব, data পরিষ্কার, chart বানানো আর file রূপান্তরের জন্য।

- *"এই আমার bank-এর CSV। মাসভিত্তিক category অনুযায়ী খরচ ভাগ করে chart বানাও।"*
- *"ঠিক কতগুলো row-তে email field খালি তা গুনে দাও।"*

💡 যখনই নিখুঁত সংখ্যা জরুরি, বলুন "use code to calculate this"।

## ৫. Web search

**কী:** Claude internet-এ খোঁজে আর source উল্লেখ করে।

**কীভাবে:** Message box-এর tools menu-তে **Web search** চালু করুন।

**কোথায় ব্যবহার:** খবর, দাম, software-এর বর্তমান version, Claude-এর training cutoff-এর পরের যেকোনো কিছু। *"cite your sources"* বলুন আর link-এ click করে যাচাই করুন।

## ৬. Research (deep research)

**কী:** লম্বা, বহু-ধাপের অনুসন্ধান: Claude অনেকগুলো search চালায় (আর connect করা app-ও পড়তে পারে), তারপর citation সহ একটা গোছানো report লেখে। কয়েক মিনিট লাগতে পারে।

**কখন:** market research, product-এর গভীর তুলনা, literature review, due diligence।
**কখন নয়:** সহজ তথ্য (usage নষ্ট; web search ব্যবহার করুন)।

```text
Research the best open-source monitoring stacks for a 20-server Linux
environment in 2026. Compare cost, setup effort, alerting and community.
Finish with a recommendation for a 2-person ops team.
```

## ৭. Memory

**কী:** Claude বিভিন্ন chat জুড়ে আপনার আর আপনার কাজ সম্পর্কে দরকারি তথ্য মনে রাখতে পারে (যেমন আপনার ভূমিকা, পছন্দ, চলমান project)। Project-এর ভেতরে memory প্রতিটা project-এর জন্য আলাদা থাকে।

**নিয়ন্ত্রণ (Settings → Memory / Capabilities):**
- Memory চালু/বন্ধ।
- Claude কী মনে রেখেছে দেখা ও edit করা।
- Chat-এ বলুন: *"মনে রেখো, আমি বাংলায় উত্তর চাই কিন্তু technical term ইংরেজিতে।"* বা *"আমার পুরনো পদবি ভুলে যাও।"*
- এমন কথোপকথনের জন্য **incognito chat** ব্যবহার করুন যা save বা মনে রাখা হবে না।

আপনি Claude-কে **আগের chat খুঁজতেও** বলতে পারেন: *"গত সপ্তাহে database migration নিয়ে আমরা কী ঠিক করেছিলাম?"*

## ৮. Connectors (আপনার app যুক্ত করুন)

**কী:** Connector দিয়ে Claude আপনার অন্য tool পড়তে পারে (কখনো কাজও করতে পারে): Google Drive, Gmail, Google Calendar, GitHub, Notion, Slack, Jira, Asana, Microsoft 365 এবং আরও অনেক। এগুলো **MCP**-এর উপর তৈরি (Module 12)।

**কীভাবে:** Settings → **Connectors** (বা tools menu → *Add connectors*) → বাছুন → sign in → access দিন। তারপর প্রতিটা chat-এ tools menu থেকে চালু করুন।

**উদাহরণ**
- *"আগামী সপ্তাহের calendar দেখে ৫ ঘণ্টা মনোযোগী কাজের সময় বের করার একটা পরিকল্পনা দাও।"*
- *"আমার Drive-এ onboarding doc-এর সর্বশেষ version খুঁজে বের করো আর কী কী পুরনো হয়ে গেছে তার list দাও।"*
- *"আমার repo-তে 'bug' label দেওয়া খোলা GitHub issue গুলো summary করো।"*

⚠️ শুধু দরকারি জিনিস connect করুন, আর permission screen পড়ুন। আপনার account যা দেখতে পারে, connector-ও তা দেখতে পারে।

## ৯. Style আর ব্যক্তিগত পছন্দ

- **Profile preferences** (Settings → Profile): আপনার সম্পর্কে স্থায়ী তথ্য, যা সব chat-এ প্রযোজ্য।
- **Styles:** Claude কীভাবে লিখবে বাছুন (Normal, Concise, Explanatory, Formal), বা নিজের লেখার নমুনা upload করে custom style বানান।

## ১০. Extended thinking আর effort

বর্তমান model গুলো উত্তর দেওয়ার আগে ভাবে। Model menu-তে এমন option দেখতে পারেন যা Claude-কে বেশি সময়/গভীরভাবে ভাবায়। জটিল গণিত, পরিকল্পনা আর জটিল bug-এ বেশি thinking ব্যবহার করুন; দ্রুত প্রশ্নে কম (দ্রুত আর limit কম খরচ হয়)।

## ১১. Voice

Mobile আর desktop-এ Claude-এর সাথে কথা বলতে পারেন (voice mode), আর এটাও কথা বলে উত্তর দেয়: হাঁটতে হাঁটতে brainstorm, ভাষা অনুশীলন বা interview-এর মহড়ার জন্য দারুণ।

## ১২. অন্য জায়গায় Claude

| কোথায় | কী করে |
|---|---|
| **Claude in Chrome** (extension) | Claude আপনার browser tab পড়ে ও কাজ করে: form পূরণ, page তুলনা, site-এ ঘোরা। |
| **Claude for Excel / PowerPoint / Word** (Microsoft 365 add-in) | Office file-এর ভেতরেই সরাসরি Claude-এর সাথে কাজ। |
| **Slack** | Thread summary বা উত্তরের খসড়ার জন্য Slack-এ Claude-কে mention করুন (workspace admin-কে install করতে হবে)। |

## ১৩. কোন কাজে কোন feature?

| আমি চাই... | ব্যবহার করুন |
|---|---|
| দ্রুত একটা প্রশ্ন | সাধারণ chat |
| একটা document বুঝতে | File upload |
| বর্তমান তথ্য | Web search |
| Report সহ গভীর অনুসন্ধান | Research |
| Tool/page/diagram বানাতে | Artifact |
| Excel/Word/PPT file পেতে | File creation |
| Data থেকে নিখুঁত সংখ্যা / chart | Code execution |
| আমার Drive/Gmail/GitHub নিয়ে কাজ | Connectors |
| File + instruction বারবার বিভিন্ন chat-এ | **Projects** (Module 06) |
| Claude-কে একটা পুনরাবৃত্ত procedure শেখাতে | **Skills** (Module 07) |
| কম্পিউটারে বহু-ধাপের কাজ হস্তান্তর | **Cowork** (Module 09) |

---

## 🛠 Hands-on

1. এই সপ্তাহে পড়তে হবে এমন একটা PDF upload করে ৫-bullet summary আর deadline চান।
2. একটা artifact বানান: এমন ছোট tool যা আসলেই ব্যবহার করবেন (habit tracker, unit converter, quiz)। ৩ বার উন্নত করুন।
3. Formula সহ একটা Excel file বানাতে বলুন, download করে খুলুন।
4. Web search চালু করে এই সপ্তাহের কিছু নিয়ে জিজ্ঞেস করুন। ২টা source-এ click করে যাচাই করুন।
5. আপনার ব্যবহৃত একটা app connect করুন (যেমন Google Drive বা GitHub) আর এমন প্রশ্ন করুন যাতে সেটা লাগে।
6. Claude-কে ২টা পছন্দ মনে রাখতে বলুন, তারপর Settings → Memory-তে দেখা যাচ্ছে কিনা যাচাই করুন।

## ✅ Checkpoint

- [ ] File, artifact, file creation, code execution আর web search ব্যবহার করেছি।
- [ ] কখন research আর কখন web search তা জানি।
- [ ] Memory চালু/বন্ধ করতে আর incognito chat ব্যবহার করতে পারি।
- [ ] অন্তত একটা app connect করেছি আর সেটা কী দেখতে পারে তা বুঝি।
- [ ] উপরের table থেকে কাজ অনুযায়ী সঠিক feature বাছতে পারি।

**পরবর্তী:** [Module 06: Projects](06-projects.md)
