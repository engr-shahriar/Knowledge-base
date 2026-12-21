# Claude: Zero to Expert

একটি ধাপে ধাপে course, যা আপনাকে "আমি কখনো Claude ব্যবহার করিনি" থেকে "আমি Claude দিয়ে agent বানাই আর নিজের কাজ automate করি" পর্যন্ত নিয়ে যাবে।

প্রতিটি module প্রথমে বিষয়টা সহজ ভাষায় বোঝায় (theory), তারপর আপনাকে নিজের হাতে কিছু করতে দেয় (practice)। Module গুলো ক্রমানুসারে করুন। প্রতিটি module আগেরটার উপর ভিত্তি করে তৈরি।

> **তথ্য দ্রুত বদলায়।** Claude-এর নতুন model, feature আর দাম কয়েক মাস পরপরই আসে। এখানে সবকিছু **December 2026**-এ যাচাই করা। কোনো module-এ দাম, limit বা model-এর নাম থাকলে, তার উপর নির্ভর করার আগে পাশের official link-এ একবার মিলিয়ে নিন।

> **ভাষা নিয়ে একটি কথা:** এই course বাংলায় লেখা, কিন্তু technical term, product-এর নাম, command, code আর prompt-এর উদাহরণ ইংরেজিতেই রাখা হয়েছে। কারণ আপনি app, documentation আর terminal-এ এগুলো ইংরেজিতেই দেখবেন।

---

## এই course কীভাবে ব্যবহার করবেন

1. প্রতিটি module-এর শুরুতে "কেন এটা জরুরি" অংশটা পড়ুন।
2. Theory অংশগুলো ধীরে পড়ুন। উপমাগুলো বাদ দেবেন না; ওগুলো বিষয়টা মনে রাখতে সাহায্য করে।
3. প্রতিটি **🛠 Hands-on** exercise করুন। শুধু পড়লে expert হওয়া যায় না।
4. শেষে **✅ Checkpoint** list-এ টিক দিন। কোনো item-এ টিক দিতে না পারলে ওই অংশটা আবার পড়ুন।
5. একটা "Claude notebook" রাখুন (সাধারণ একটা text file-ই যথেষ্ট), যেখানে ভালো কাজ করা prompt গুলো লিখে রাখবেন।

**ব্যবহৃত চিহ্ন**

| চিহ্ন | অর্থ |
|---|---|
| 💡 | Tip বা shortcut |
| ⚠️ | সতর্কতা: সাধারণ ভুল বা নিরাপত্তার বিষয় |
| 🛠 | Hands-on exercise |
| ✅ | Checkpoint: এখন আপনি যা করতে পারা উচিত |
| 🐧 / 🪟 | Linux-এর ধাপ / Windows-এর ধাপ |

---

## শেখার পথ

### Level 1: Beginner (Claude ভালোভাবে ব্যবহার করা)

| # | Module | যা শিখবেন |
|---|---|---|
| 01 | [Claude কী?](01-what-is-claude.md) | AI model কী, Claude কী পারে আর কী পারে না, model family |
| 02 | [শুরু করা: account, plan, web, desktop আর mobile](02-getting-started.md) | Sign up, plan বাছাই, প্রতিটি app চেনা |
| 03 | [Prompting-এর মূল কথা](03-prompting-fundamentals.md) | কীভাবে চাইলে প্রথমবারেই দারুণ উত্তর পাবেন |
| 04 | [Token, usage limit আর সাশ্রয়ের কৌশল](04-tokens-and-cost-saving.md) | Token কী, কীভাবে খরচ হয়, সাশ্রয়ের ২০+ উপায় |

### Level 2: Power user (কাজ গুছিয়ে নেওয়া ও automate করা)

| # | Module | যা শিখবেন |
|---|---|---|
| 05 | [claude.ai-এর মূল feature](05-claude-ai-features.md) | File, artifact, web search, research, memory, connector, style |
| 06 | [Projects](06-projects.md) | নিজস্ব knowledge আর instruction সহ project বানানো |
| 07 | [Skills](07-skills.md) | Claude-কে একটা পুনরাবৃত্ত procedure শেখানো, নিজের skill লিখে upload করা |
| 08 | [Desktop আর mobile app বিস্তারিত](08-desktop-and-mobile.md) | Windows ও Linux desktop, extension, Chrome, voice, phone |
| 09 | [Cowork](09-cowork.md) | কম্পিউটার আর app-এ Claude-কে আসল বহু-ধাপের কাজ দেওয়া |

### Level 3: Builder (Claude Code আর developer tool)

| # | Module | যা শিখবেন |
|---|---|---|
| 10 | [Claude Code basics](10-claude-code-basics.md) | Linux ও Windows-এ install, প্রথম session, রোজকার command |
| 11 | [Claude Code advanced](11-claude-code-advanced.md) | CLAUDE.md, permission, hook, subagent, plugin, headless mode, CI |
| 12 | [MCP: Claude-কে যেকোনো কিছুর সাথে যুক্ত করা](12-mcp.md) | Model Context Protocol server ব্যবহার ও তৈরি |

### Level 4: Expert (API আর agent)

| # | Module | যা শিখবেন |
|---|---|---|
| 13 | [Claude API fundamentals](13-api-fundamentals.md) | Key, curl-Python-JavaScript-এ প্রথম call, parameter, error |
| 14 | [Claude API advanced](14-api-advanced.md) | Tool, streaming, caching, batch, structured output, vision, file |
| 15 | [Linux ও Windows-এ agent তৈরি](15-building-agents.md) | Agent loop, Agent SDK, Managed Agents, agent-কে service হিসেবে চালানো |
| 16 | [Expert playbook](16-expert-playbook.md) | Security, privacy, team rollout, capstone project, cheat sheet |

### Level 5: বাস্তব প্রয়োগ (রোজকার কাজ আর content)

| # | Module | যা শিখবেন |
|---|---|---|
| 17 | [Claude-কে দৈনন্দিন কাজের assistant বানানো](17-daily-work-assistant.md) | Profile, connector, project, skill আর Cowork মিলিয়ে নিজের work assistant; প্রতিদিনের রুটিন, তৈরি আর analysis |
| 18 | [YouTube ও social media-র জন্য content তৈরি](18-content-creation-youtube.md) | আইডিয়া, research, script, title/thumbnail, SEO, Shorts/Reels-এ রূপান্তর, calendar, AI disclosure আর copyright |

---

## যা যা লাগবে

- Windows 10/11, Linux (Ubuntu, Debian, Fedora...) বা macOS চালিত একটি কম্পিউটার।
- Internet connection আর একটি email address।
- **Level 1 ও 2:** শুরু করতে free claude.ai account-ই যথেষ্ট; কিছু feature-এর জন্য Pro বা তার উপরের plan লাগে।
- **Level 3:** paid plan (Pro বা উপরে) অথবা API account, কারণ free plan-এ Claude Code নেই।
- **Level 4:** [platform.claude.com](https://platform.claude.com)-এ API account আর কয়েক ডলার credit, সাথে Python 3.10+ বা Node.js 18+।

## Official source (এগুলো bookmark করে রাখুন)

- Help center: https://support.claude.com
- Product page আর দাম: https://claude.com/pricing
- Claude Code docs: https://code.claude.com/docs
- API docs: https://platform.claude.com/docs
- Model Context Protocol: https://modelcontextprotocol.io
- Status page (Claude কি down?): https://status.claude.com
