# Module 02: শুরু করা (Account, Plan, Web, Desktop আর Mobile)

> **কেন এটা জরুরি:** সঠিক plan বাছাই করা আর প্রতিটা button কোথায় তা জানলে টাকা আর বিরক্তি দুটোই বাঁচে। এই module শেষে আপনার দরকারি সব জায়গায় Claude install হয়ে যাবে।

**সময়:** ৪৫ মিনিট · **Level:** Beginner · **লাগবে:** email address, ফোন (ঐচ্ছিক)

---

## ১. Account তৈরি করুন

1. যেকোনো browser-এ https://claude.ai খুলুন।
2. **Sign up**-এ click করুন। Google sign-in বা email address ব্যবহার করুন (email-এ একটা one-time code আসবে; সাধারণত কোনো password লাগে না)।
3. বয়স নিশ্চিত করুন আর শর্তাবলি মেনে নিন।
4. ফোন নম্বর যাচাই করতে বলা হতে পারে।
5. আপনি chat screen-এ পৌঁছে যাবেন। ব্যস: আপনার একটা free account হয়ে গেল।

💡 সব জায়গায় (web, desktop, ফোন, Claude Code) একই account ব্যবহার করুন। আপনার chat আর project সবগুলোতে sync হয়।

## ২. Plan গুলোর ব্যাখ্যা (December 2026-এর দাম, USD)

| Plan | দাম | কার জন্য সেরা | মূল সুবিধা |
|---|---|---|---|
| **Free** | $0 | Claude চেখে দেখা | Web/desktop/mobile-এ chat, web search, file upload, artifact, memory, connector, কয়েকটা project। প্রতি ৫ ঘণ্টা আর প্রতি সপ্তাহে সীমিত usage। |
| **Pro** | $20/মাস (বা বাৎসরিক নিলে $17/মাস) | প্রতিদিন Claude ব্যবহার করা ব্যক্তি | বেশি usage, **Claude Code**, সীমাহীন Projects, বেশি model, Claude in Chrome, Office add-in |
| **Max** | $100/মাস | ভারী ব্যবহারকারী আর developer | Pro-র সবকিছু, সাথে Pro-র **5×** usage, মাসিক API credit, ব্যস্ত সময়ে অগ্রাধিকার |
| **Ultra** | $200/মাস | খুব ভারী ব্যবহারকারী | Max-এর সবকিছু, Pro-র **10×** সাপ্তাহিক usage, verified account-এ ৫-ঘণ্টার window নেই, বেশি API credit |
| **Team** | Standard: $20–25/seat/মাস, Premium: $100–125 | ২–১৫০ জনের কোম্পানি | Shared project, admin control, কেন্দ্রীয় billing |
| **Enterprise** | Sales-এর সাথে যোগাযোগ | বড় প্রতিষ্ঠান | SSO, audit log, compliance, custom limit |

উৎস আর বর্তমান সংখ্যা: https://claude.com/pricing

**কীভাবে বাছবেন**

- শুধু ঘুরে দেখছেন? **Free।**
- প্রতিদিন ব্যবহার করেন বা Claude Code চান? **Pro।**
- বারবার Pro-র limit-এ আটকে যান, বা ঘণ্টার পর ঘণ্টা Claude Code চালান? **Max।**
- অফিসে কয়েকজন মিলে? **Team।**

⚠️ Paid plan-এরও limit আছে। এগুলো চলমান ৫-ঘণ্টার window আর প্রতি সপ্তাহে reset হয়। Module 04 শেখাবে কীভাবে limit বেশিদিন টেকানো যায়।

💡 Developer-দের **API** আলাদাভাবে bill হয়, token অনুযায়ী pay-as-you-go, https://platform.claude.com-এ। claude.ai subscription আর API দুটো আলাদা জিনিস (Max, Ultra আর Team-এ কিছু মাসিক API credit থাকে, যা Settings → Billing থেকে claim করা যায়)।

## ৩. claude.ai (web) ঘুরে দেখা

```
┌───────────────┬──────────────────────────────────────────────┐
│ ☰ Sidebar     │                                              │
│ + New chat    │        মূল chat এলাকা                         │
│ Chats         │                                              │
│ Projects      │                                              │
│ Artifacts     │                                              │
│ (Customize:   │                                              │
│  skills,      │  ┌────────────────────────────────────────┐  │
│  connectors)  │  │ Message box                            │  │
│               │  │ [+] attach  [tools]  [model ▾]  [send] │  │
│ আপনার নাম ▸   │  └────────────────────────────────────────┘  │
│  Settings     │                                              │
└───────────────┴──────────────────────────────────────────────┘
```

| এলাকা | কী করে |
|---|---|
| **New chat** | একটা পরিষ্কার নতুন কথোপকথন শুরু করে (খালি context = সবচেয়ে সস্তা আর সতেজ)। |
| **Chats** | আপনার সব কথোপকথনের history। Search, rename, star, delete করা যায়। |
| **Projects** | নিজস্ব file আর instruction সহ workspace (Module 06)। |
| **Artifacts** | Claude আপনার জন্য যা বানিয়েছে: document, web page, app, diagram। |
| Message box-এর **+ button** | File, ছবি, screenshot upload; Google Drive বা GitHub যুক্ত করা। |
| **Tools / search-and-tools menu** | Web search, research, connector চালু করা। |
| **Model picker** | Haiku / Sonnet / Opus / Fable বাছাই (plan অনুযায়ী যা দেখাবে)। |
| **Settings** | Profile, appearance, privacy, billing, memory, capabilities, connectors, skills। |

### প্রথম দিনেই যে settings দেখা উচিত

1. **Settings → Profile:** আপনার নাম আর *Claude আপনার সম্পর্কে কী জানুক* (চাকরি, দক্ষতার স্তর, পছন্দের ভাষা) লিখুন। এতে প্রতিটা উত্তর ভালো হয়। উদাহরণ: *"আমাকে বাংলায় উত্তর দিও, কিন্তু technical term ইংরেজিতে রেখো।"*
2. **Settings → Capabilities / Features:** code execution আর file creation, artifacts, memory (চাইলে) আর web search চালু করুন।
3. **Settings → Privacy:** ঠিক করুন আপনার chat model উন্নত করতে ব্যবহার হতে পারবে কিনা।
4. **Settings → Appearance:** light/dark mode, chat font।

## ৪. Desktop app install করুন

Desktop app আপনাকে আলাদা window-এ Claude দেয়, যেকোনো জায়গা থেকে ডাকার জন্য global shortcut, local extension (Module 08 আর 12), **Cowork** (Module 09) আর graphical **Claude Code**।

### 🪟 Windows 10/11

1. https://claude.com/download-এ যান।
2. **Download for Windows**-এ click করে installer (`Claude Setup.exe`) চালান।
3. একই account দিয়ে sign in করুন।
4. ঐচ্ছিক: app settings-এ quick-entry keyboard shortcut আর "launch at startup" চালু করুন।

বিকল্প হিসেবে WinGet (PowerShell): আগে package খুঁজুন, তারপর যে ID দেখায় সেটা install করুন।

```powershell
winget search Claude
winget install <ID shown for Claude by Anthropic>
```

### 🐧 Linux

Anthropic একটা Linux desktop build প্রকাশ করে (আপনার distribution-এর জন্য বর্তমান package দেখতে https://claude.com/download আর https://code.claude.com/docs/en/desktop-linux দেখুন; সাধারণত Ubuntu/Debian-এর জন্য `.deb` আর Fedora-র জন্য `.rpm`)।

```bash
# Ubuntu / Debian উদাহরণ (file-এর নাম আলাদা হবে)
sudo apt install ./claude-desktop_*.deb

# Fedora উদাহরণ
sudo dnf install ./claude-desktop-*.rpm
```

তারপর application menu থেকে **Claude** চালু করে sign in করুন।

💡 আপনার distribution support না পেলে browser-এ claude.ai ব্যবহার করুন (local extension আর Cowork ছাড়া সব সেখানে চলে), আর terminal-এ **Claude Code** install করুন (Module 10)।

### macOS

https://claude.com/download থেকে download করুন, `.dmg` খুলুন, Claude-কে Applications-এ টেনে নিন।

## ৫. Mobile app install করুন

- **Android:** Google Play Store → "Claude by Anthropic" খুঁজুন।
- **iPhone/iPad:** App Store → "Claude by Anthropic"।

একই account দিয়ে sign in করুন। Mobile-এ পাবেন voice conversation, camera (document, whiteboard, নষ্ট যন্ত্রের ছবি তুলুন), share-sheet (যেকোনো app থেকে "Share to Claude") আর sync হওয়া chat ও project। বিস্তারিত Module 08-এ।

## ৬. আপনার প্রথম আসল কথোপকথন

Claude কী পারে তা দেখানোর মতো ভালো কয়েকটা প্রথম prompt (ইংরেজি বা বাংলা, যেকোনোটায় লিখতে পারেন):

```text
I'm completely new to AI assistants. Interview me with 5 questions about my job
and daily tasks, one question at a time, then suggest the 5 most useful ways
I could use Claude every week.
```

```text
[একটা PDF attach করুন] এই document-টা ৫টা bullet point-এ summary করো, তারপর
deadline, খরচ বা ঝুঁকির মতো দেখতে যা যা আছে তার list দাও।
```

```text
Make me a 4-week study plan to learn Excel formulas from zero, 30 minutes a day.
Put it in a table.
```

### কাজের chat control

| কাজ | কীভাবে |
|---|---|
| পাঠানো message **Edit** | নিজের message-এর উপর hover → pencil icon। Claude ওই জায়গা থেকে আবার উত্তর দেয় (একটা branch তৈরি হয়)। |
| উত্তর **Retry** | Claude-এর উত্তরের উপর hover → retry icon। আরেকটা version পাবেন। |
| **Copy** | উত্তরের নিচে copy icon (formatting সহ)। |
| লম্বা উত্তর **Stop** | লেখার সময় Stop button। |
| Chat **Share** | Share button (একটা read-only link তৈরি হয়)। |
| **Feedback** | Thumbs up/down দিলে Anthropic উন্নতি করতে পারে। |

💡 **শুধরে না দিয়ে Edit করুন।** Claude আপনাকে ভুল বুঝলে "না, আমি বোঝাতে চেয়েছিলাম..." পাঠানোর বদলে *মূল message-টা edit করুন*। Edit করলে খারাপ branch-টা বদলে যায়, ফলে ভুলটা context-এ থেকে যায় না আর চিরকাল token খরচ করায় না।

---

## 🛠 Hands-on

1. Account বানান আর **Settings → Profile**-এ নিজের সম্পর্কে ৩–৫ লাইন লিখুন।
2. কম্পিউটারে desktop app আর ফোনে mobile app install করুন। দুটোতেই sign in করুন।
3. Web-এ একটা chat শুরু করুন, তারপর ফোনে একই chat খুলুন। Sync হয়েছে কিনা দেখুন।
4. উপরের "interview me" prompt-টা পাঠান আর Claude-এর ৫টা পরামর্শ আপনার Claude notebook-এ লিখে রাখুন।
5. অনুশীলন: একটা message edit করুন, একটা উত্তর retry করুন, আর একটা উত্তর একটা document-এ copy করুন।

## ✅ Checkpoint

- [ ] আমার একটা account আছে, আর কোন plan আমার জন্য উপযুক্ত ও কেন তা জানি।
- [ ] আমার কম্পিউটার আর ফোনে Claude install করা আছে।
- [ ] Chats, Projects, Artifacts আর Settings কোথায় তা জানি।
- [ ] Profile preference পূরণ করেছি।
- [ ] Edit, retry, stop আর share কীভাবে করতে হয় জানি।

**পরবর্তী:** [Module 03: Prompting-এর মূল কথা](03-prompting-fundamentals.md)
