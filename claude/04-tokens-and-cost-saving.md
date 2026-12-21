# Module 04: Token, Usage Limit আর সাশ্রয়ের কৌশল

> **কেন এটা জরুরি:** Token হলো Claude-এর "জ্বালানি"। আপনি subscription-এ থাকুন (limit) বা API-তে (টাকা), token বোঝা মানে হলো "সকাল ১১টায় Claude শেষ" আর "পুরো সপ্তাহ Claude চলে" এর মধ্যের পার্থক্য।

**সময়:** ১ ঘণ্টা · **Level:** Beginner → Expert (শেষের অংশগুলো API ব্যবহারকারীদের জন্য)

---

## ১. Token কী?

Claude লেখা অক্ষরে অক্ষরে বা শব্দে শব্দে পড়ে না। এটা পড়ে **token**: লেখার ছোট ছোট টুকরো।

```
"Unbelievable results today!"
 → ["Un", "believ", "able", " results", " today", "!"]   ≈ ৬টি token
```

**আনুমানিক হিসাব (ইংরেজি)**

| লেখা | আনুমানিক token |
|---|---|
| ১ token | ~৪টি অক্ষর, বা একটা শব্দের ~¾ |
| ১০০ শব্দ | ~১৩০–১৪০ token |
| ১ পাতা লেখা (~৫০০ শব্দ) | ~৭০০ token |
| ১০০ পাতার PDF | ৫০,০০০–১,০০,০০০+ token (ছবি/scan হলে বেশি) |
| ১,০০০ লাইন code | ~১০,০০০–১৫,০০০ token |
| একটা ছবি | আকার অনুযায়ী ~১,০০০–২,০০০ token |

⚠️ **বাংলা ব্যবহারকারীদের জন্য গুরুত্বপূর্ণ:** বাংলা (এবং আরবি, চীনা ইত্যাদি) লেখা, code, সংখ্যা আর অস্বাভাবিক চিহ্নে সাধারণত সাধারণ ইংরেজির চেয়ে **প্রতি শব্দে বেশি token** লাগে। তাই একই কথা বাংলায় লিখলে কিছুটা বেশি usage খরচ হতে পারে। খুব বড় document-এ কাজ করলে এটা মাথায় রাখুন।

## ২. Input token বনাম output token

| ধরন | কী | খরচ |
|---|---|---|
| **Input token** | Claude যা কিছু পড়ে: আপনার message, file, project knowledge, instruction, আর **আগের পুরো chat**। | প্রতি token-এ সস্তা |
| **Output token** | Claude যা লেখে, তার ভেতরের চিন্তাসহ। | প্রতি token-এ input-এর প্রায় **৫ গুণ দামি** |
| **Cached input** | যে input Claude খুব সম্প্রতি দেখেছে আর আবার ব্যবহার করতে পারে (API prompt caching)। | স্বাভাবিক input দামের প্রায় **১০%** |

## ৩. আসলে কীভাবে token খরচ হয় (লুকানো গুণক)

Module 01 মনে করুন: Claude প্রতিবার **পুরো কথোপকথন আবার পড়ে**।

```
Turn 1: আপনি পাঠালেন ৫০০ token                      → Claude পড়ে     ৫০০
Turn 2: + Claude-এর ৮০০ token উত্তর + আপনার ২০০       → Claude পড়ে   ১,৫০০
Turn 3: + ৮০০ + ২০০                                  → Claude পড়ে   ২,৫০০
...
Turn 20:                                             → প্রতি turn-এ Claude পড়ে ~১৯,৫০০
২০ turn মিলিয়ে মোট পড়া ≈ ২,০০,০০০ token, অথচ আসল কথোপকথন হয়তো ২০,০০০ token!
```

আর turn 1-এ যদি ৫০ পাতার PDF attach করে থাকেন, তার পরের **প্রতিটা** turn-এ সেটা আবার পড়া হয়।

**এজন্যই লম্বা chat আপনার limit শেষ করে দেয়।** সমাধান সহজ: প্রায়ই নতুন chat শুরু করুন, আর বড় reference material Projects-এ রাখুন (যেগুলো optimized আর cached)।

## ৪. Context window

**Context window** হলো Claude একসাথে সর্বোচ্চ কত token বিবেচনা করতে পারে: বর্তমান model গুলো support করা plan আর API-তে প্রায় **১০ লাখ (1 million) token** (মোটামুটি ১,৫০০+ পাতা) পর্যন্ত সামলায়। একটা chat limit-এর কাছাকাছি গেলে app স্বয়ংক্রিয়ভাবে পুরনো অংশ summary করে ফেলতে পারে ("compaction"), যাতে চালিয়ে যেতে পারেন, কিন্তু খুঁটিনাটি হারিয়ে যেতে পারে।

💡 বড় context ≠ ভালো উত্তর। Context-এ **শুধু প্রাসঙ্গিক জিনিস** থাকলেই Claude সবচেয়ে ভালো উত্তর দেয়।

## ৫. claude.ai plan-এর usage limit

- Limit মাপা হয় usage দিয়ে (token, model অনুযায়ী ভারযুক্ত), message-এর সংখ্যা দিয়ে নয়।
- একটা **চলমান ৫-ঘণ্টার window** আর একটা **সাপ্তাহিক limit** আছে। কোনোটায় পৌঁছালে দেখাবে কখন reset হবে।
- বড় model আপনার বরাদ্দ দ্রুত শেষ করে: একটা Opus বা Fable message-এর "দাম" একটা Haiku message-এর চেয়ে অনেক বেশি।
- Claude Code, Cowork আর chat আপনার plan-এর **একই বরাদ্দ** ভাগ করে নেয়।
- Paid plan-এ limit শেষ হলে বাড়তি usage কেনা যায় (Settings → Billing / Usage)।
- **Settings → Usage**-এ (আর Claude Code-এ `/usage`) নিজের usage দেখতে পাবেন।

## ৬. Token বাঁচানোর ২৫টি কৌশল

### সবার জন্য (chat, desktop, mobile)

1. **নতুন বিষয় → নতুন chat।** সবচেয়ে বড় সাশ্রয়।
2. **Edit করুন, যোগ করবেন না।** খারাপ prompt শোধরাতে সংশোধনী না পাঠিয়ে edit করুন।
3. **Summary চেয়ে নতুন করে শুরু করুন।** লম্বা chat-এ বলুন *"এ পর্যন্ত জরুরি সবকিছু ১৫টা bullet-এ summary করো"*, copy করুন, নতুন chat শুরু করে paste করুন।
4. **বারবার লাগে এমন reference file Projects-এ রাখুন**, বারবার upload না করে।
5. **শুধু প্রাসঙ্গিক পাতা upload করুন**, chapter 4 লাগলে ৩০০ পাতার manual নয়।
6. **লেখার screenshot-এর বদলে লেখা দিন।** Copy-paste করা লেখা ছবির চেয়ে অনেক সস্তা।
7. **Scan করা PDF অনেকবার ব্যবহার করলে আগে text-এ রূপান্তর করুন।**
8. **কাজ ভালোভাবে করে এমন সবচেয়ে ছোট model বাছুন।** সহজ কাজে Haiku/Sonnet; কঠিন কাজে Opus/Fable।
9. **ছোট উত্তর চান:** *"৫টা bullet-এ উত্তর দাও"*, *"শুধু code, ব্যাখ্যা নয়"*।
10. **দরকার নেই এমন tool বন্ধ রাখুন** (web search, research, connector)। প্রতিটা tool context-এ instruction আর ফলাফল যোগ করে।
11. **প্রশ্ন একসাথে করুন:** ৫টা আলাদা turn-এর বদলে সম্পর্কিত ৫টা প্রশ্ন এক message-এ।
12. **সহজ তথ্যের জন্য "research" mode নয়।** Deep research শক্তিশালী, কিন্তু অনেক usage খরচ করে।
13. **Project knowledge হালকা রাখুন।** পুরনো file project থেকে সরিয়ে দিন।
14. **Team pool ভাগ করলে আর ব্যস্ত সময়ে limit-এ আটকালে, ভারী কাজ ফাঁকা সময়ে করুন।**

### Claude Code / Cowork ব্যবহারকারীদের জন্য

15. **সম্পর্কহীন কাজের মাঝে `/clear`** (নতুন context)।
16. **`/compact`** দিয়ে লম্বা session summary করে কম খরচে চালিয়ে যান।
17. **`CLAUDE.md` ছোট আর কাজের রাখুন;** প্রতিটা session-এ এটা load হয়।
18. **নির্দিষ্ট file দেখিয়ে দিন** (`@src/app.py`), "পুরো repo ঘেঁটে দেখো" নয়।
19. **বড় search-এ subagent ব্যবহার করুন**, যাতে মূল কথোপকথন ছোট থাকে (Module 11)।
20. **প্রতিটা কাজে model আর effort বাছুন** (`/model`, `/effort`): রুটিন edit-এ কম effort।
21. **`/usage` আর `/context` দেখুন**, window কী দিয়ে ভরছে বুঝতে।

### API developer-দের জন্য

22. **Prompt caching:** prompt-এর স্থির শুরুর অংশ (system prompt, tool, বড় document) cacheable চিহ্নিত করুন; বারবার পড়তে খরচ ~১০% (Module 14)।
23. **Batch API:** জরুরি নয় এমন কাজে Message Batches API **৫০% সস্তা**।
24. **`max_tokens` যুক্তিসঙ্গত রাখুন আর সংক্ষিপ্ত output চান**: output token-ই দামি।
25. **`effort` ব্যবহার করুন** (`low`/`medium`/`high`/`xhigh`/`max`), চিন্তার গভীরতার বিনিময়ে খরচ কমাতে, আর পাঠানোর আগে `count_tokens` endpoint দিয়ে **token গুনুন**।

## ৭. API-এর দাম (প্রতি ১০ লাখ token, December 2026)

| Model | Input | Output | মন্তব্য |
|---|---|---|---|
| Claude Haiku 5.5 | $0.10 | $0.50 | ১,০০,০০০-token পর্যন্ত prompt-এ (তার বেশি হলে $0.50 / $2.50) |
| Claude Sonnet 5.5 | $2.00 | $10.00 | অনেক app-এর জন্য দারুণ default |
| Claude Opus 5.5 | $4.00 | $20.00 | উচ্চ দক্ষতা |
| Claude Fable 5.2 | $8.00 | $40.00 | সবচেয়ে দক্ষ |

Batch API = ৫০% ছাড়। Cache read ≈ input দামের ১০%। বর্তমান সংখ্যার জন্য সবসময় https://claude.com/pricing (API অংশ) দেখুন।

### উদাহরণ হিসাব: API-তে একটা কাজের খরচ কত?

আপনি Sonnet 5.5 দিয়ে ২০০টা support ticket summary করবেন, প্রতিটা ~১,৫০০ token input, ~৩০০ token output।

```
Input:  200 × 1,500 = 300,000 tokens × $2.00 / 1,000,000  = $0.60
Output: 200 ×   300 =  60,000 tokens × $10.00 / 1,000,000 = $0.60
মোট ≈ $1.20   → Batch API দিয়ে (৫০% ছাড়) ≈ $0.60
→ এর বদলে Haiku 5.5 দিয়ে: ≈ $0.06 (মান যথেষ্ট ভালো হলে)
```

### নিখুঁতভাবে token গোনা (Python)

```python
import anthropic
client = anthropic.Anthropic()          # reads ANTHROPIC_API_KEY
r = client.messages.count_tokens(
    model="claude-sonnet-5-5",
    messages=[{"role": "user", "content": open("report.txt", encoding="utf-8").read()}],
)
print(r.input_tokens)
```

⚠️ Claude-এর token অনুমান করতে OpenAI-এর `tiktoken` ব্যবহার করবেন না: এটা কম গোনে।

## ৮. বড় কাজের আগে মনে মনে checklist

```
□ এটা কি নতুন বিষয়?               → নতুন chat / /clear
□ এই সব file কি সত্যিই লাগবে?      → শুধু প্রাসঙ্গিকটা attach করুন
□ কোন model যথেষ্ট?               → ছোট থেকে শুরু, দরকার হলে বড়
□ উত্তর কত লম্বা হওয়া উচিত?        → বলে দিন
□ এটা কি প্রতি সপ্তাহে করব?         → Project বা Skill (cached, সামঞ্জস্যপূর্ণ)
```

---

## 🛠 Hands-on

1. **Settings → Usage** খুলে আপনার বর্তমান usage লিখে রাখুন।
2. আপনার সবচেয়ে লম্বা chat-এ "summary করে নতুন করে শুরু" কৌশলটা চালান।
3. একই সহজ প্রশ্ন Haiku আর Opus-কে করুন। গতি আর মান তুলনা করুন। আসলে কোনটা লাগত ঠিক করুন।
4. একই ছোট লেখা বাংলায় আর ইংরেজিতে লিখে (API ব্যবহারকারী হলে) token সংখ্যা তুলনা করুন।
5. (API ব্যবহারকারী) Python SDK install করুন (`pip install anthropic`), key সেট করুন, আর প্রায়ই ব্যবহার করেন এমন document-এ token-গোনা script চালান।
6. নিজের সেরা ৫টা সাশ্রয়ের নিয়ম একটা sticky note-এ লিখে রাখুন।

## ✅ Checkpoint

- [ ] Token কী তা বোঝাতে পারি আর এক পাতা লেখার token আন্দাজ করতে পারি।
- [ ] লম্বা chat কেন দামি তা বুঝি।
- [ ] Input, output আর cached token-এর পার্থক্য জানি।
- [ ] অন্তত ১০টা সাশ্রয়ের কৌশল বলতে পারি আর অন্তত ৫টা ব্যবহার করি।
- [ ] একটা কাজের API খরচ আন্দাজ করতে পারি।

**পরবর্তী:** [Module 05: claude.ai-এর মূল feature](05-claude-ai-features.md)
