# Module 16: Expert Playbook

> **কেন এটা জরুরি:** দক্ষতা মানে প্রতিটা feature জানা নয়; মানে কখন কোনটা ব্যবহার করতে হবে, কীভাবে নিরাপদে ব্যবহার করতে হবে, আর নিজের ও team-এর জন্য কীভাবে ধারাবাহিক ফল পেতে হবে তা জানা। এই শেষ module সবকিছু একসাথে আনে: সিদ্ধান্তের guide, security, team rollout, capstone project আর এক পাতার cheat sheet।

**সময়:** চলমান · **Level:** Expert

---

## ১. সিদ্ধান্তের মানচিত্র: কোন কাজে কোন Claude?

```
একবারের প্রশ্ন বা খসড়া?                                 → Chat (claude.ai / desktop / mobile)
  └ বর্তমান তথ্য লাগবে?                                  → + Web search (গভীরতার জন্য Research)
  └ একই বিষয় বারবার, file সহ?                            → Project
  └ একই *procedure* নানা প্রসঙ্গে?                        → Skill
  └ আপনার app লাগবে (Drive, Gmail, Jira...)?             → Connectors
File/app-এ বহু-ধাপের কাজ, code নয়?                       → Cowork (নিয়মিত হলে schedule করুন)
Code, server বা terminal নিয়ে?                            → Claude Code
  └ পুনরাবৃত্ত আর মানুষের উপস্থিতি ছাড়া?                    → claude -p + cron / CI / GitHub Action
Claude আপনার *নিজের* product বা pipeline-এর অংশ?          → Claude API
  └ Tool দিয়ে স্বাধীনভাবে কাজ করতে হবে?                    → Agent SDK, API tool loop, বা Managed Agents
Claude-এর নতুন tool বা data source লাগবে?                → MCP server
```

## ২. Model আর effort বাছাইয়ের cheat table

| কাজ | Model | Effort |
|---|---|---|
| বড় পরিসরে classification, extraction, routing | Haiku | low |
| রোজকার লেখা, chat, সহজ code | Sonnet | low–medium |
| আসল coding, বিশ্লেষণ, পরিকল্পনা | Sonnet বা Opus | medium–high |
| কঠিন debugging, architecture, লম্বা agent run | Opus | high–xhigh |
| সবচেয়ে কঠিন research/engineering সমস্যা | Fable | high |

সবসময়: সস্তা দিয়ে শুরু করুন, মান মাপুন, দরকার হলে তবেই উপরে যান।

## ৩. Security আর privacy: পেশাদার নিয়ম

1. যেকোনো AI-এর সাথে share করার আগে **data শ্রেণিবিন্যাস করুন**: public / internal / confidential / restricted। আপনার প্রতিষ্ঠানের নীতি মানুন।
2. **কাজের data-র জন্য সঠিক plan ব্যবহার করুন:** Team/Enterprise বা API-তে business data-র শর্ত আছে; training/retention settings যাচাই করুন।
3. **Secret কখনো prompt, CLAUDE.md, skill, project file বা git-এ যাবে না।** Environment variable আর secret manager ব্যবহার করুন।
4. **সব জায়গায় least privilege:** connector, MCP server, desktop extension, Claude Code permission, প্রতি workspace-এ আলাদা API key।
5. **Prompt injection সম্পর্কে সচেতনতা:** Claude যা পড়ে (web page, email, PDF, ticket, repo) তাতে নির্দেশনা থাকতে পারে। অপরিবর্তনীয় কাজ (পাঠানো, পেমেন্ট, মোছা, deploy) মানুষের অনুমোদনের পেছনে রাখুন।
6. **Ship করার আগে review করুন:** diff, document, email, সংখ্যা।
7. **শুধু বিশ্বস্ত skill, plugin, extension আর MCP server install করুন।** আগে পড়ে নিন।
8. **Audit:** Team/Enterprise admin usage আর settings review করতে পারেন; API ব্যবহারকারীদের প্রতি user/app-এর usage log করা উচিত।

## ৪. Team-এ Claude চালু করা

| ধাপ | যা করবেন |
|---|---|
| ১. Use case বাছাই | ৩–৫টা বেশি মূল্যের, কম ঝুঁকির workflow (support-এর খসড়া, code review, meeting note, reporting) |
| ২. Guardrail সেট | Data নীতি, অনুমোদিত connector, admin settings, spend limit |
| ৩. Shared asset বানানো | Team Projects, shared Skills, Claude Code-এর জন্য একটা plugin/marketplace, প্রতি repo-তে একটা shared `CLAUDE.md` |
| ৪. প্রশিক্ষণ | Module 01–05 workshop হিসেবে চালান; আসল কাজে জোড়ায় জোড়ায় কাজ করান |
| ৫. মাপা | বাঁচানো সময়, মান, গ্রহণের হার, প্রতি কাজের খরচ |
| ৬. ধাপে ধাপে উন্নতি | কাজ করা prompt গুলো একটা team prompt library-তে জমান; বারবার ব্যবহৃতগুলো skill-এ পরিণত করুন |

## ৫. Expert অভ্যাস (যেগুলো সবচেয়ে গুরুত্বপূর্ণ)

1. **Manager-এর মতো brief করুন:** লক্ষ্য, প্রেক্ষাপট, সীমাবদ্ধতা, "শেষ" মানে কী।
2. **Claude-কে নিজের কাজ যাচাইয়ের উপায় দিন:** test, উদাহরণ, rubric, প্রত্যাশিত output।
3. **Context পরিষ্কার রাখুন:** প্রতি কাজে নতুন chat / `/clear`; পুনরায় ব্যবহারযোগ্য knowledge-এর জন্য project আর skill।
4. **পুনরাবৃত্তিকে asset-এ পরিণত করুন:** prompt → project instruction → skill → plugin/agent।
5. **বড় পরিবর্তনের আগে পরিকল্পনা:** plan mode, একটা spec file, বা "আগে আমাকে প্রশ্ন করো"।
6. **জরুরি তথ্য যাচাই করুন:** source, citation, মিলিয়ে দেখা।
7. **মাপুন:** production-এর যেকোনো কিছুর জন্য একটা ছোট evaluation set রাখুন আর প্রতিটা পরিবর্তনের পর আবার চালান।
8. **হালনাগাদ থাকুন:** প্রতি মাসে release notes পড়ুন (model আর feature দ্রুত বদলায়)।

## ৬. সমস্যা সমাধানের guide

| লক্ষণ | সম্ভাব্য কারণ | সমাধান |
|---|---|---|
| উত্তর গতানুগতিক | প্রেক্ষাপট নেই | শ্রোতা, লক্ষ্য, উদাহরণ যোগ করুন; একটা project ব্যবহার করুন |
| Claude একটা নির্দেশনা উপেক্ষা করছে | লম্বা prompt-এ চাপা পড়েছে, বা পরস্পরবিরোধী | শেষের দিকে রাখুন, কারণ বলুন, বিরোধ সরান |
| তাড়াতাড়ি usage limit শেষ | লম্বা chat, বড় file, বড় model | Module 04-এর কৌশল |
| Skill কখনো চালু হয় না | দুর্বল description | ব্যবহারকারীরা যে শব্দ বলেন তা দিয়ে description আবার লিখুন |
| Connector/MCP tool ব্যবহার হচ্ছে না | এই chat-এ চালু নেই, বা tool description দুর্বল | Tools menu-তে চালু করুন; description উন্নত করুন |
| Claude Code একটা bug-এ ঘুরপাক খাচ্ছে | যথেষ্ট feedback বা প্রেক্ষাপট নেই | থামান, `/clear`, error, একটা ব্যর্থ test আর প্রাসঙ্গিক file দিন |
| API উত্তর কেটে গেছে | `max_tokens` খুব কম | বাড়ান; `stop_reason` যাচাই করুন |
| API খরচ খুব বেশি | Caching নেই, ভুল model, লম্বা output | Caching, batch, ছোট model, effort, সংক্ষিপ্ত output |
| Agent অপ্রত্যাশিত কিছু করছে | খুব বেশি tool/permission | Tool সংকীর্ণ করুন, deny rule/hook যোগ করুন, অনুমোদন বাধ্যতামূলক করুন |

## ৭. Capstone project (আপনার দক্ষতা প্রমাণ করুন)

অন্তত তিনটা করুন। প্রতিটা কয়েকটা module অনুশীলন করায়।

1. **ব্যক্তিগত knowledge assistant** (Module 05–07): আপনার note সহ একটা Project + একটা skill যা কাঁচা note-কে গোছানো knowledge page-এ পরিণত করে + সাপ্তাহিক review রুটিন।
2. **স্বয়ংক্রিয় সাপ্তাহিক report** (Module 09 বা 11): Cowork scheduled task *অথবা* `claude -p` + cron, যা একটা spreadsheet/CSV থেকে data নিয়ে chart সহ formatted report বানায়।
3. **Team code assistant** (Module 10–12): ছোট একটা `CLAUDE.md`, permission rule, একটা formatting hook, একটা reviewer subagent, একটা `/fix-issue` skill আর একটা GitHub Action সহ একটা repo।
4. **Custom MCP server** (Module 12): Claude-কে একটা আসল internal system-এর সাথে যুক্ত করুন (inventory DB, ticket queue), পড়ার আর নিরাপদ লেখার tool সহ।
5. **Support bot API app** (Module 13–14): আপনার doc থেকে উত্তর দেওয়া একটা backend service, prompt caching, citation, structured "escalate/answer" output আর ৫০টা প্রশ্নের একটা evaluation set সহ।
6. **Ops agent** (Module 15): custom tool সহ একটা Agent SDK agent, systemd service বা Windows scheduled task হিসেবে চলে, guardrail আর দৈনিক report সহ।

## ৮. এক পাতার cheat sheet

### claude.ai
```
প্রতি বিষয়ে নতুন chat · তর্ক নয়, Edit · নিয়মিত বিষয়ের জন্য Projects
Procedure-এর জন্য Skills · App-এর জন্য Connectors · বর্তমান তথ্যে Web search
গভীর report-এ Research · Tool/page-এর জন্য Artifacts · নিখুঁত সংখ্যায় Code execution
Settings → Profile (আমার সম্পর্কে) · Memory · Privacy · Usage
```

### Prompt-এর সূত্র
```
Task · Context · Material · Format · Constraints · Example
+ "আগে আমাকে প্রশ্ন করো" · "নিশ্চিত না হলে বলো" · "Done when ..."
```

### Claude Code
```
Install  🐧 curl -fsSL https://claude.ai/install.sh | bash
         🪟 irm https://claude.ai/install.ps1 | iex
Run      claude · claude -c · claude -r · claude -p "task"
Keys     Esc stop · Esc Esc rewind · Shift+Tab modes/plan · @file · !cmd
Cmds     /init /clear /compact /context /model /effort /usage /resume
         /memory /permissions /hooks /agents /mcp /plugin /review
Files    CLAUDE.md · .claude/settings.json · .claude/skills/ · .claude/agents/ · .mcp.json
```

### API
```
POST https://api.anthropic.com/v1/messages
Headers  x-api-key · anthropic-version · content-type: application/json
Body     model · max_tokens · system · messages · tools · output_config{effort, format}
Check    stop_reason (end_turn | max_tokens | tool_use | refusal) · usage
Save $   caching (≈10% reads) · batches (50% off) · right model · effort · concise output
```

### Agents
```
Loop = think → act (tool) → observe → repeat → report
Build    claude -p  →  Agent SDK  →  API tool loop  →  Managed Agents
Guard    least privilege · deny rules/hooks · budgets · human approval · logs · sandbox
```

## ৯. আরও শেখার জায়গা

- Anthropic docs: https://platform.claude.com/docs আর https://code.claude.com/docs
- Help center: https://support.claude.com
- Anthropic course: https://anthropic.skilljar.com (Claude, API আর MCP নিয়ে free course)
- Claude cookbook (উদাহরণ): https://github.com/anthropics/claude-cookbooks
- MCP: https://modelcontextprotocol.io
- Release notes: প্রতি মাসে docs-এর "Release notes" / changelog page দেখুন।

---

## ✅ চূড়ান্ত checkpoint: আপনি expert, যখন আপনি পারেন...

- [ ] যেকোনো কাজের জন্য সঠিক Claude product, model আর effort বাছতে, আর কারণ ব্যাখ্যা করতে।
- [ ] স্পষ্ট brief আর যাচাই দিয়ে ধারাবাহিকভাবে উচ্চমানের ফল পেতে।
- [ ] Module 04-এর কৌশল দিয়ে usage আর খরচ নিয়ন্ত্রণে রাখতে।
- [ ] এমন project, skill, Cowork task আর Claude Code setup বানাতে যা অন্যরাও ব্যবহার করতে পারে।
- [ ] MCP দিয়ে Claude-কে নতুন system-এর সাথে যুক্ত করতে।
- [ ] Linux আর Windows-এ নির্ভরযোগ্য, সস্তা আর নিরাপদ API integration আর agent বানাতে।
- [ ] অন্য কাউকে Module 01–05 শেখাতে।

🎓 **অভিনন্দন।** যখনই ঝালিয়ে নেওয়া দরকার, [course index](README.md)-এ ফিরে যান।

**পরবর্তী (বাস্তব প্রয়োগ):** [Module 17: Claude-কে দৈনন্দিন কাজের assistant বানানো](17-daily-work-assistant.md)
