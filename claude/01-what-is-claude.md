# Module 01: What is Claude?

> **Why this matters:** If you understand *how* Claude works, you will understand *why* it sometimes makes mistakes, why it "forgets", why long chats get slow, and why some prompts work better than others. Everything later in this course builds on these ideas.

**Time:** 30 minutes · **Level:** Absolute beginner · **Needs:** nothing

---

## 1. Claude in one sentence

Claude is an **AI assistant** made by the company **Anthropic**. You talk to it in normal language (typing or voice), and it reads, writes, explains, plans, codes, analyzes files and, with the right setup, can take actions on your computer and in your apps.

## 2. What is a "large language model"? (the simple version)

Imagine someone who has read a huge library: books, websites, code, manuals, in many languages. They never memorized the pages word for word, but they absorbed *patterns*: how sentences flow, how arguments are built, how code is structured, how problems are usually solved.

That is roughly what a **large language model (LLM)** is. It was trained on a very large amount of text, and it learned to predict "what text should come next" extremely well. When that ability is big enough, it turns into something that looks like understanding: it can follow instructions, reason step by step, and write new things it has never seen.

**Key ideas to remember**

| Idea | Plain meaning | Why you care |
|---|---|---|
| **Model** | The "brain" file that was trained. Claude has several models (fast/cheap ones and powerful/slower ones). | You pick a model per task. |
| **Training cutoff** | The date its reading stopped. It doesn't know events after that unless it searches the web. | Turn on web search for recent facts. |
| **Prompt** | What you send to Claude: your question plus any files and instructions. | Better prompt = better answer. |
| **Response** | What Claude writes back. | |
| **Context window** | Claude's short-term memory: everything in the current chat that it can "see" at once. | Long chats eventually fill it. |
| **Token** | The small chunk of text Claude reads and writes (roughly ¾ of a word in English). | Limits and prices are counted in tokens. Module 04 covers this in depth. |

## 3. How a chat actually works

```
 You type a message
        │
        ▼
 ┌──────────────────────────────────────────┐
 │  Everything in the chat so far           │
 │  (your instructions + files + all        │  ← this whole bundle is the "context"
 │   previous messages + your new message)  │
 └──────────────────────────────────────────┘
        │  sent to the model every time
        ▼
   Claude reads it all, thinks, writes a reply
        │
        ▼
   The reply is added to the chat, and the cycle repeats
```

Important consequences:

1. **Claude re-reads the whole conversation every turn.** A chat that is 50 messages long costs much more to continue than a fresh one. (This is the #1 reason people hit usage limits. See Module 04.)
2. **Claude has no memory between separate chats by default.** Each new chat starts empty, unless you use **Projects** (Module 06) or the **memory** feature (Module 05).
3. **Claude "thinks" before answering.** Current models reason internally before they reply. Harder questions get more thinking. You can see a summary of the thinking in the apps.

## 4. What Claude is great at

- **Writing:** emails, reports, summaries, translations, rewriting in a different tone.
- **Understanding documents:** PDFs, spreadsheets, images, screenshots, long contracts.
- **Reasoning and analysis:** comparing options, finding flaws in a plan, math, data analysis.
- **Coding:** writing, explaining, debugging and reviewing code in almost any language.
- **Teaching:** explaining anything at your level, quizzing you, building study plans.
- **Doing tasks (agents):** with Claude Code, Cowork or the API, Claude can run commands, edit files, browse, and use your apps.

## 5. What Claude is *not* good at (or should not be trusted with blindly)

| Limitation | What it looks like | What you do |
|---|---|---|
| **Hallucination** | Confident but wrong facts, fake citations, invented function names. | Ask for sources, turn on web search, verify important facts. |
| **Recent events** | Doesn't know about yesterday's news. | Turn on web search. |
| **Exact counting / long arithmetic in its head** | Miscounts letters or rows in a big table. | Ask it to use code (analysis tool) for math and data. |
| **Your private context** | Doesn't know your company, your files, your preferences. | Give it the files, use Projects, use connectors. |
| **Final responsibility** | It can't be accountable for legal, medical or financial decisions. | Use it to prepare and explain, then decide yourself or ask a professional. |

⚠️ **Rule of thumb:** Treat Claude like a brilliant, fast, very well-read colleague who sometimes misremembers. Trust, but verify anything important.

## 6. The model family (December 2026)

Anthropic names models by size, a bit like T-shirt sizes. Bigger = smarter but slower and costs more usage.

| Family | Think of it as | Use it for |
|---|---|---|
| **Haiku** | Small, very fast, very cheap | Quick answers, classification, simple chat, high-volume automation |
| **Sonnet** | Medium, fast and capable | Everyday work, most coding, a great default for many tasks |
| **Opus** | Large, very capable | Hard reasoning, complex coding, long agent tasks. The default in many Claude apps |
| **Fable** | The most capable widely released model | The hardest, longest problems where quality matters more than cost |

Current versions at the time of writing: **Claude Haiku 5.5, Claude Sonnet 5.5, Claude Opus 5.5, Claude Fable 5.2**. New versions come out regularly, and the apps usually pick a good default for you.

💡 **Beginner tip:** Use the default model. Switch to a smaller one when you want speed or to save usage, and to a bigger one only when the answer isn't good enough.

## 7. The "Claude universe": all the ways to use Claude

```
                         ┌─────────────────────┐
                         │   Claude models     │
                         │ (Haiku/Sonnet/Opus/ │
                         │       Fable)        │
                         └─────────┬───────────┘
          ┌───────────────┬────────┴────────┬────────────────┬──────────────┐
          ▼               ▼                 ▼                ▼              ▼
   claude.ai (web)   Desktop app       Mobile app      Claude Code     Claude API
   chat, projects,   (Win/Mac/Linux)   (iOS/Android)   (terminal, IDE, (for developers:
   artifacts,        + Cowork agent    voice, camera,   desktop, web)   build your own
   skills            + extensions      on the go        coding agent    apps & agents)
```

| Product | Who it's for | Module |
|---|---|---|
| **claude.ai** (web) | Everyone | 02, 05, 06, 07 |
| **Desktop app** | Everyone who wants Claude on their computer | 08 |
| **Mobile app** | Using Claude on your phone | 08 |
| **Cowork** | Hand off multi-step knowledge work (files, apps, reports) | 09 |
| **Claude Code** | Developers, power users, anyone automating with the terminal | 10, 11 |
| **Claude API** | Developers building products and agents | 13, 14, 15 |

## 8. Safety and privacy basics

- Anthropic trains Claude to be **helpful, honest and harmless**. It will decline some requests and may add caveats.
- **Your data:** check *Settings → Privacy* in claude.ai to see whether your chats may be used to improve models, and change it to what you're comfortable with. Business plans (Team, Enterprise) and the API have different defaults. Read the current policy at https://www.anthropic.com/legal/privacy.
- ⚠️ Never paste passwords, private keys, bank details or other people's personal data into any AI chat unless your organization explicitly allows it.

---

## 🛠 Hands-on

1. Go to https://claude.ai (you'll create an account in Module 02; if you already have one, sign in).
2. Ask: *"Explain what a large language model is to a 10-year-old, in 5 sentences."*
3. Then ask: *"Now explain it to a software engineer, in 5 sentences."* Notice how the same knowledge is re-shaped for the audience.
4. Ask: *"What is today's date and what happened in the news this week?"* Notice that without web search it may say it doesn't know, or guess. Turn on web search (Module 05) and ask again.
5. Ask Claude a question about a topic you know well. Look for any mistake. This trains your "verify" muscle.

## ✅ Checkpoint

- [ ] I can explain in my own words what an LLM, a prompt, a token and a context window are.
- [ ] I know why a long chat costs more than a new one.
- [ ] I know the four model families and when to use each.
- [ ] I can name the products (web, desktop, mobile, Cowork, Claude Code, API) and who each is for.
- [ ] I know at least three things I should always double-check.

**Next:** [Module 02: Getting started](02-getting-started.md)
