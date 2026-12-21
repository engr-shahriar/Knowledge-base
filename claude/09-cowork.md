# Module 09: Cowork

> **কেন এটা জরুরি:** Chat আপনাকে *উত্তর* দেয়। Cowork আপনাকে *শেষ করা কাজ* দেয়। আপনি একটা ফলাফল বর্ণনা করেন ("এই ৪০টা রসিদ থেকে একটা খরচের report বানাও", "আমার সোমবারের briefing তৈরি করো"), আর Claude ধাপগুলো পরিকল্পনা করে আপনার file আর app-এ কাজটা করে দেয়।

**সময়:** ১.৫ ঘণ্টা · **Level:** Power user · **লাগবে:** Claude desktop app, একটা paid plan (বর্তমান plan আর platform দেখতে https://claude.com/product/cowork দেখুন)

---

## ১. Cowork কী?

**Cowork** হলো Claude desktop app-এর ভেতরের knowledge-work agent। এটা Claude Code-এর একই engine-এর উপর তৈরি, কিন্তু শুধু programmer নয়, সবার জন্য design করা।

| | Chat | Cowork | Claude Code |
|---|---|---|---|
| আপনি পান | একটা উত্তর | একটা সম্পূর্ণ deliverable | Code-এর পরিবর্তন |
| কাজ করে | আপনি যা paste/upload করেন তা নিয়ে | আপনার folder, connected app, browser | আপনার code repository |
| ধাপ | এক উত্তর | অনেক ধাপ, পরিকল্পনা, নিজের কাজ যাচাই | অনেক ধাপ |
| কার জন্য | সবার | সবার (knowledge work) | Developer / technical ব্যবহারকারী |

Cowork পারে:
- আপনার বাছাই করা folder-এ **file পড়তে ও লিখতে** (document, spreadsheet, PDF, ছবি)।
- আপনার **connector ব্যবহার করতে** (Gmail, Drive, Slack, Calendar, Notion...)।
- কাজে website লাগলে Claude in Chrome দিয়ে **browse করতে**।
- Data process আর Office file বানাতে sandbox-এ **code চালাতে**।
- **বড় কাজ ভাগ করে** একসাথে কাজ করা sub-agent-দের দিয়ে করাতে।
- **নির্দিষ্ট সময়সূচিতে চলতে** (যেমন প্রতি সোমবার সকাল ৮টা)।
- **Plugin ব্যবহার করতে** (কোনো ক্ষেত্রের জন্য skill, connector আর command-এর বান্ডিল: marketing, finance, legal, product, support...)।

## ২. Cowork কীভাবে কাজ করে (নিরাপত্তা মডেল)

```
 আপনি: "আমার Downloads folder গুছিয়ে দাও আর সব invoice-এর একটা summary sheet বানাও"
   │
   ▼
 Claude একটা PLAN বানায়  ─────────────► আপনি পড়ে বদলাতে পারেন
   │
   ▼
 আপনার কম্পিউটারে একটা সুরক্ষিত sandbox-এর ভেতরে কাজ করে
   ├─ শুধু আপনার connect করা folder দেখতে পায়
   ├─ ঝুঁকিপূর্ণ কাজের আগে জিজ্ঞেস করে (মোছা, পাঠানো, কেনাকাটা)
   └─ প্রতিটা ধাপ দেখায়
   │
   ▼
 ফলাফল দেয় (আপনার folder-এ save হওয়া file) + কী কী করল তার summary
```

⚠️ Cowork সত্যিকারের কাজ করে। এটা file সরাতে, rename আর পরিবর্তন করতে পারে, আর connected app দিয়ে জিনিস পাঠাতে পারে। File-এর copy দিয়ে শুরু করুন, সবচেয়ে ছোট সম্ভব folder connect করুন, আর অনুমোদনের prompt পড়ুন।

## ৩. আপনার প্রথম Cowork কাজ (ধাপে ধাপে)

1. **Claude desktop app** খুলে **Cowork** mode-এ যান।
2. কাজের জন্য **একটা folder বাছুন** (একটা test folder দিয়ে শুরু করুন, যেমন Windows-এ `Documents\Cowork-Test` বা Linux-এ `~/Cowork-Test`) আর এতে কয়েকটা file রাখুন (PDF, একটা spreadsheet, কিছু ছবি)।
3. কাজটা **ফলাফল** হিসেবে লিখুন, "শেষ" মানে কী তা সহ (বাংলা বা ইংরেজিতে):

```text
এই folder-এ PDF আর ছবি হিসেবে কিছু invoice আছে।
1. প্রতিটা থেকে তারিখ, vendor, পরিমাণ আর currency বের করো।
2. invoices-2026.xlsx বানাও: প্রতিটা invoice-এর জন্য একটা row, একটা total row,
   আর vendor অনুযায়ী মোট দেখানো একটা আলাদা sheet।
3. প্রতিটা file-এর নাম দাও YYYY-MM-DD_vendor_amount.ext হিসেবে।
4. যা পরিষ্কার পড়তে পারোনি তার list দাও needs-review.md নামের file-এ।
কিছু মুছবে না।
```

4. Claude-এর প্রস্তাবিত **plan** review করুন। দরকার হলে সংশোধন করুন ("USD নয়, BDT ব্যবহার করো")।
5. চলতে দিন। Progress panel দেখুন; চাইলে অনুমোদন দিন।
6. Output file গুলো খুলে যাচাই করুন। একই কাজের ভেতরে সংশোধন চান।

## ৪. দারুণ Cowork কাজ লেখা

এই structure ব্যবহার করুন (Module 03-এর একটা সম্প্রসারণ):

```text
Goal:          শেষ হলে দেখতে কেমন হবে
Inputs:        কোন folder / app / source
Steps (opt.):  যে ধাপগুলো আপনি অবশ্যই চান
Output:        file-এর নাম, format, কোথায় save হবে
Rules:         কী ছোঁয়া যাবে না, কী আগে জিজ্ঞেস করতে হবে
Done when:     একটা checklist যা দিয়ে Claude নিজের কাজ যাচাই করতে পারে
```

💡 "Done when" হলো গোপন উপাদান: শেষ করার আগে Cowork এর সাথে মিলিয়ে নিজের কাজ যাচাই করে।

## ৫. তৈরি workflow-এর আইডিয়া

| Workflow | উদাহরণ কাজ |
|---|---|
| **Research brief** | "আমাদের প্রধান ৫ প্রতিযোগীর pricing page খুঁজে source সহ একটা তুলনামূলক doc বানাও।" |
| **Meeting-এর প্রস্তুতি** | "আমার calendar আর Alex-এর সাথে সাম্প্রতিক email ব্যবহার করে কাল সকাল ১০টার meeting-এর জন্য এক পাতার brief বানাও।" |
| **নিয়মিত report** | "প্রতি সোমবার সকাল ৮টা: sales sheet থেকে গত সপ্তাহের সংখ্যা নিয়ে chart সহ ১ পাতার summary বানিয়ে /Reports-এ save করো।" |
| **File গোছানো** | "এই folder project আর বছর অনুযায়ী subfolder-এ সাজাও, আর একটা index.md বানাও।" |
| **Inbox triage** | "গত ২ দিনের না-পড়া email দেখো, যেগুলোর উত্তর দরকার সেগুলোর খসড়া বানাও, পাঠাবে না।" |
| **Document একত্রিত করা** | "এই ১২টা Word file মিলিয়ে table of contents সহ একটা formatted report বানাও।" |
| **Data পরিষ্কার** | "এই ৩টা CSV export মিলাও, duplicate সরাও, ফোন নম্বর একই format-এ আনো, clean.xlsx output দাও।" |

## ৬. Scheduled কাজ

Cowork-কে বলুন কাজটা কত ঘনঘন চলবে ("প্রতি কর্মদিবস সকাল ৮টায়", "প্রতি মাসের প্রথম দিন"), বা Cowork-এর scheduling option থেকে সেট করুন। প্রতিবার চালানো নতুন করে শুরু হয়, আপনার save করা instruction মানে, আর আপনার বলা folder/app-এ ফলাফল রাখে।

💡 Scheduled কাজ এমনভাবে লিখুন যাতে স্বয়ংসম্পূর্ণ হয়: হুবহু input, output আর নিয়ম বলে দিন, কারণ চলার সময় আগের chat মনে থাকবে না।

## ৭. Plugins

একটা **plugin** একটা ভূমিকার জন্য skill, connector, slash command আর sub-agent একসাথে বান্ডিল করে। Cowork-এর plugin directory থেকে install করুন (যেমন sales, finance, legal, marketing, product management, customer support), তারপর এর command ব্যবহার করুন। নিজেও বানাতে পারেন (plugin-এর গঠন Claude Code-এর সাথে একই, Module 11-এ আছে)।

## ৮. ফোন থেকে Cowork ব্যবহার

আপনার setup অনুযায়ী, Claude mobile app থেকে Cowork কাজ শুরু করতে বা খোঁজ নিতে পারেন, আর কাজটা হয় আপনার কম্পিউটারের desktop app-এ। কম্পিউটার চালু, জাগ্রত আর Claude app চালু থাকতে হবে।

## ৯. Usage আর খরচ

Cowork-এর কাজ লম্বা আর বহু-ধাপের, তাই chat message-এর চেয়ে আপনার plan-এর বরাদ্দ **অনেক বেশি খরচ করে**। সাশ্রয়ের জন্য:
- পরিধি নির্দিষ্ট করুন ("শুধু ২০২৬ সালের PDF গুলো")।
- সবচেয়ে ছোট সম্ভব folder ব্যবহার করুন।
- সম্পর্কিত কাজ এক কাজে একত্র করুন।
- Scheduled কাজ শুধু যেখানে সত্যিই কাজে লাগে সেখানে।

## ১০. নিরাপত্তা checklist

- [ ] জরুরি file-এর **test copy** দিয়ে শুরু করুন।
- [ ] কাজের জন্য যতটুকু দরকার শুধু ততটুকু **folder আর app** connect করুন।
- [ ] স্পষ্টভাবে বলুন: *"কিছু মুছবে না"*, *"খসড়া করো, পাঠাবে না"*।
- [ ] প্রতিটা অনুমোদনের prompt পড়ুন; যা বোঝেন না তা কখনো অনুমোদন করবেন না।
- [ ] অবিশ্বস্ত content পড়ে এমন কাজে (email, website) সতর্ক থাকুন: content-এ লুকানো নির্দেশনা থাকতে পারে ("prompt injection")। Cowork এটা প্রতিরোধের জন্য design করা, তবু ঝুঁকিপূর্ণ কাজ আপনার অনুমোদনের পেছনে রাখুন।
- [ ] জরুরি কিছুতে ব্যবহার করার আগে ফলাফল যাচাই করুন।

---

## 🛠 Hands-on

1. ৫–১০টা মিশ্র file দিয়ে একটা test folder বানান। উপরের invoice কাজটা চালান (বা আপনার file অনুযায়ী বদলে নিন)।
2. একটা "file গোছানো" কাজ চালান আর চালানোর আগে plan review করুন।
3. একটা **scheduled** কাজ বানান (যেমন কোনো folder বা spreadsheet-এর সাপ্তাহিক summary)।
4. আপনার কাজের সাথে সম্পর্কিত একটা plugin install করে এর একটা command চেষ্টা করুন।
5. আপনার notebook-এ নিজস্ব "Cowork task template" লিখে রাখুন।

## ✅ Checkpoint

- [ ] Chat, Cowork আর Claude Code-এর পার্থক্য বোঝাতে পারি।
- [ ] শুরু থেকে শেষ পর্যন্ত একটা Cowork কাজ চালিয়ে ফলাফল যাচাই করেছি।
- [ ] স্পষ্ট "Done when" সহ কাজ লিখি।
- [ ] একটা scheduled কাজ সেট করেছি।
- [ ] নিরাপত্তা checklist মেনে চলি।

**পরবর্তী:** [Module 10: Claude Code basics](10-claude-code-basics.md)
