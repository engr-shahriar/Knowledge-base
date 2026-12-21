# Module 04: Tokens, Usage Limits and Saving Techniques

> **Why this matters:** Tokens are the "fuel" of Claude. Whether you are on a subscription (limits) or the API (money), understanding tokens is the difference between "I ran out of Claude at 11 AM" and "Claude lasts all week".

**Time:** 1 hour · **Level:** Beginner → Expert (the last sections are for API users)

---

## 1. What is a token?

Claude doesn't read text letter by letter or word by word. It reads **tokens**: small chunks of text.

```
"Unbelievable results today!"
 → ["Un", "believ", "able", " results", " today", "!"]   ≈ 6 tokens
```

**Rules of thumb (English)**

| Text | Approx. tokens |
|---|---|
| 1 token | ~4 characters, or ~¾ of a word |
| 100 words | ~130–140 tokens |
| 1 page of text (~500 words) | ~700 tokens |
| A 100-page PDF | 50,000–100,000+ tokens (images/scans cost more) |
| 1,000 lines of code | ~10,000–15,000 tokens |
| One image | ~1,000–2,000 tokens depending on size |

⚠️ Other languages (Bangla, Arabic, Chinese, etc.), code, numbers and unusual symbols usually use **more tokens per word** than plain English.

## 2. Input tokens vs output tokens

| Type | What it is | Cost |
|---|---|---|
| **Input tokens** | Everything Claude reads: your message, files, project knowledge, instructions, and **the whole previous chat**. | Cheaper per token |
| **Output tokens** | Everything Claude writes, including its internal thinking. | About **5× more expensive** per token than input |
| **Cached input** | Input Claude has seen very recently and can re-use (API prompt caching). | About **10% of normal input price** |

## 3. How you actually spend tokens (the hidden multiplier)

Remember from Module 01: Claude re-reads the **entire conversation every turn**.

```
Turn 1: you send 500 tokens                       → Claude reads   500
Turn 2: + Claude's 800-token answer + your 200     → Claude reads 1,500
Turn 3: + 800 + 200                                → Claude reads 2,500
...
Turn 20:                                           → Claude reads ~19,500 per turn
Total read across 20 turns ≈ 200,000 tokens, for maybe 20,000 tokens of actual conversation!
```

And if you attached a 50-page PDF at turn 1, it is re-read on **every** turn after that.

**This is why long chats drain your limits.** The fix is simple: start new chats often, and keep big reference material in Projects (which are optimized and cached).

## 4. The context window

The **context window** is the maximum number of tokens Claude can consider at once: current models handle up to around **1 million tokens** (roughly 1,500+ pages) on supported plans and the API. When a chat gets close to the limit, the apps may automatically summarize older parts ("compaction") so you can continue, but details can be lost.

💡 Bigger context ≠ better answers. Claude answers best when the context contains **only what's relevant**.

## 5. Usage limits on claude.ai plans

- Limits are measured in usage (tokens, weighted by model), not by number of messages.
- There is a **rolling 5-hour window** and a **weekly limit**. When you hit one, you see when it resets.
- Bigger models use your allowance faster: one Opus or Fable message "costs" much more than one Haiku message.
- Claude Code, Cowork and chat share the **same allowance** on your plan.
- Paid plans can buy extra usage after hitting a limit (Settings → Billing / Usage).
- You can see your usage in **Settings → Usage** (and `/usage` inside Claude Code).

## 6. 25 token-saving techniques

### For everyone (chat, desktop, mobile)

1. **New topic → new chat.** The single biggest saver.
2. **Edit, don't append.** Fix a bad prompt by editing it rather than sending corrections.
3. **Ask for a summary, then start fresh.** In a long chat, say *"Summarize everything important so far in 15 bullets"*, copy it, start a new chat, paste it.
4. **Use Projects for reference files** you use repeatedly instead of re-uploading them.
5. **Upload only the relevant pages**, not the 300-page manual when you need chapter 4.
6. **Prefer text over screenshots of text.** Copy-paste text is far cheaper than an image of it.
7. **Convert scanned PDFs to text** first if you'll use them many times.
8. **Pick the smallest model that does the job well.** Haiku/Sonnet for simple tasks; Opus/Fable for hard ones.
9. **Ask for shorter answers:** *"Answer in 5 bullets"*, *"Just the code, no explanation"*.
10. **Turn off tools you don't need** (web search, research, connectors) for a given chat. Each tool adds instructions and results to context.
11. **Batch questions:** ask 5 related things in one message rather than 5 separate turns.
12. **Avoid "research" mode for simple facts.** Deep research is powerful but uses a lot.
13. **Keep project knowledge lean.** Remove outdated files from projects.
14. **Do heavy work off-peak** if you share a team pool and hit limits at busy times.

### For Claude Code / Cowork users

15. **`/clear` between unrelated tasks** (fresh context).
16. **`/compact`** to summarize a long session and keep going cheaper.
17. **Keep `CLAUDE.md` short and useful;** it's loaded every session.
18. **Point Claude at specific files** (`@src/app.py`) instead of "look through the whole repo".
19. **Use subagents for big searches** so the main conversation stays small (Module 11).
20. **Choose model and effort per task** (`/model`, `/effort`): lower effort for routine edits.
21. **Watch `/usage` and `/context`** to see what's filling the window.

### For API developers

22. **Prompt caching:** mark the stable start of your prompt (system prompt, tools, big documents) as cacheable; repeated reads cost ~10% (Module 14).
23. **Batch API:** for non-urgent jobs, the Message Batches API costs **50% less**.
24. **Set `max_tokens` sensibly and ask for concise output**: output tokens are the expensive ones.
25. **Use `effort`** (`low`/`medium`/`high`/`xhigh`/`max`) to trade thinking depth for cost, and **count tokens** before sending with the `count_tokens` endpoint.

## 7. API pricing (per 1 million tokens, December 2026)

| Model | Input | Output | Notes |
|---|---|---|---|
| Claude Haiku 5.5 | $0.10 | $0.50 | Up to 100K-token prompts ($0.50 / $2.50 beyond) |
| Claude Sonnet 5.5 | $2.00 | $10.00 | Great default for many apps |
| Claude Opus 5.5 | $4.00 | $20.00 | High capability |
| Claude Fable 5.2 | $8.00 | $40.00 | Most capable |

Batch API = 50% off. Cache reads ≈ 10% of input price. Always check https://claude.com/pricing (API section) for current numbers.

### Worked example: what does a task cost on the API?

You summarize 200 support tickets, each ~1,500 tokens in, ~300 tokens out, with Sonnet 5.5.

```
Input:  200 × 1,500 = 300,000 tokens × $2.00 / 1,000,000  = $0.60
Output: 200 ×   300 =  60,000 tokens × $10.00 / 1,000,000 = $0.60
Total ≈ $1.20   → with the Batch API (50% off) ≈ $0.60
→ with Haiku 5.5 instead: ≈ $0.06 (if quality is good enough)
```

### Count tokens exactly (Python)

```python
import anthropic
client = anthropic.Anthropic()          # reads ANTHROPIC_API_KEY
r = client.messages.count_tokens(
    model="claude-sonnet-5-5",
    messages=[{"role": "user", "content": open("report.txt").read()}],
)
print(r.input_tokens)
```

⚠️ Don't use OpenAI's `tiktoken` to estimate Claude tokens: it undercounts.

## 8. Mental checklist before a big task

```
□ Is this a new topic?            → new chat / /clear
□ Do I need all these files?      → attach only what's relevant
□ Which model is enough?          → start small, go up if needed
□ How long should the answer be?  → say it
□ Will I repeat this weekly?      → Project or Skill (cached, consistent)
```

---

## 🛠 Hands-on

1. Open **Settings → Usage** and note your current usage.
2. Run the "summarize and restart" technique on your longest existing chat.
3. Ask the same simple question to Haiku and to Opus. Compare speed and quality. Decide which you really needed.
4. (API users) Install the Python SDK (`pip install anthropic`), set your key, and run the token-counting script on a document you use often.
5. Write your personal top-5 saving rules on a sticky note.

## ✅ Checkpoint

- [ ] I can explain what a token is and estimate tokens for a page of text.
- [ ] I understand why long chats are expensive.
- [ ] I know the difference between input, output and cached tokens.
- [ ] I can name at least 10 saving techniques and I use at least 5.
- [ ] I can estimate the API cost of a job.

**Next:** [Module 05: Core features of claude.ai](05-claude-ai-features.md)
