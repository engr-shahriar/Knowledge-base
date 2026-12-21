# Module 03: Prompting Fundamentals

> **Why this matters:** The difference between a mediocre answer and an excellent one is almost always the prompt. Good prompts also save tokens, because you get it right the first time instead of going back and forth.

**Time:** 1–2 hours (with practice) · **Level:** Beginner → Intermediate

---

## 1. The mental model: brief a brilliant new colleague

Imagine you hired a brilliant expert who joined *today*. They know a lot about the world but **nothing about you, your company, your audience or what "good" looks like for you.** Whatever you'd tell that person in a good briefing is what you should tell Claude.

A bad briefing: *"Write an email about the meeting."*
A good briefing: *"Write a short, friendly email to my team (6 engineers) moving Thursday's sprint review to Friday 3 PM because the client demo moved. Keep it under 80 words, no apology tone, end with a question asking if anyone has a conflict."*

## 2. The 6 ingredients of a great prompt

Use as many as the task needs. Simple questions need only the first one.

| # | Ingredient | Question it answers | Example |
|---|---|---|---|
| 1 | **Task** | What exactly do you want? | "Summarize this contract." |
| 2 | **Context** | Why? Who is it for? What's the background? | "I'm a small business owner signing with a new supplier; I'm not a lawyer." |
| 3 | **Input / material** | What should Claude work from? | Attach the PDF, paste the data. |
| 4 | **Format** | What should the output look like? | "A table with columns Clause, What it means, Risk (Low/Med/High)." |
| 5 | **Constraints / quality bar** | Length, tone, what to avoid, what "done" means | "Plain English, max 1 page, flag anything unusual." |
| 6 | **Examples** | Show, don't just tell | "Here's a summary I liked from last time: ..." |

**Template you can copy**

```text
Task: <what you want>
Context: <who you are, who it's for, why it matters>
Material: <attached / pasted below>
Format: <structure, length, style>
Constraints: <must / must not>
Example of what good looks like (optional): <...>
```

## 3. Ten techniques that work (with before/after)

### 3.1 Be specific about the audience and the goal
- ❌ "Explain Kubernetes."
- ✅ "Explain Kubernetes to a Windows sysadmin who has never used containers. Use an analogy to things they know (VMs, services). 300 words."

### 3.2 Say what you *want*, not only what you don't want
- ❌ "Don't be too technical."
- ✅ "Write for a non-technical manager: no jargon, short sentences, one concrete example."

### 3.3 Give the reason behind a rule
Claude follows rules better when it understands *why*.
- ✅ "Keep it under 160 characters, because it will be sent as an SMS."

### 3.4 Use structure (headings or XML-style tags) for long prompts
When you paste several things, label them so Claude doesn't mix them up:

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

### 3.5 Put long documents first, question last
For long material, paste/attach the document first and ask the question at the end. Answers get noticeably better.

### 3.6 Show examples (few-shot)
If you want a specific style, show 1–3 examples. Claude copies patterns very well.

```text
Turn customer comments into tags. Examples:
"App crashes when I upload a photo" → bug, upload, mobile
"Love the new dark mode!" → praise, ui
Now tag these:
1. "Billing page shows wrong currency"
2. "Can you add export to Excel?"
```

### 3.7 Ask Claude to think it through or to plan first
For hard problems: *"Before answering, list the assumptions you are making and the steps you'll follow."* Current models already think internally, but asking for a visible plan lets *you* catch a wrong assumption early.

### 3.8 Give Claude a role (sparingly)
*"You are an experienced tax accountant in Bangladesh reviewing a freelancer's expenses."* A role sets vocabulary and depth. Context about the task matters more than the title, though.

### 3.9 Ask for honesty about uncertainty
*"If you're not sure about a fact, say so and tell me how I could verify it. Don't invent sources."* This reduces hallucinations a lot.

### 3.10 Iterate with targeted feedback
Instead of "make it better", say exactly what to change:
*"Good. Now: make the intro 2 sentences, replace the 3rd bullet with a cost estimate, and keep everything else unchanged."*

## 4. Prompt patterns for everyday jobs

| Job | Pattern |
|---|---|
| **Learn something** | "Teach me X step by step. Start by asking what I already know. After each step, give me a tiny exercise and wait for my answer." |
| **Decide** | "I'm choosing between A and B for <goal>. Ask me up to 5 questions first, then compare them on <criteria> and recommend one." |
| **Write** | "Draft a <type> for <audience> about <topic>. Tone: <tone>. Length: <n>. Include <must-haves>." |
| **Review** | "Review this <document/code> as a strict <expert>. List problems by severity, quote the exact part, and suggest a fix for each." |
| **Summarize** | "Summarize for <audience> in <n> bullets. Then list decisions, deadlines, owners and open questions." |
| **Brainstorm** | "Give me 20 ideas for <X>. Make 5 of them unusual. Then pick your top 3 and explain why." |
| **Extract data** | "From the attached invoices, extract date, vendor, total, currency into a CSV table. If a field is missing, write N/A." |
| **Role-play / rehearse** | "Play a tough hiring manager for a DevOps role. Interview me one question at a time, then score my answers." |

## 5. The interview trick (Claude asks *you*)

When you don't know what to specify, flip it:

```text
I want to <goal>. Before you do anything, ask me the questions you need
answered to do this really well. Ask them all at once, numbered.
```

Answer the questions in one message, and the result is usually excellent.

## 6. Meta-prompting: let Claude write the prompt

```text
I want to use you every week to turn my raw meeting notes into a clean summary
for my manager. Write me the best reusable prompt for that, with placeholders.
```

Save the prompt it gives you. Later you'll turn prompts like this into **Project instructions** (Module 06) or a **Skill** (Module 07).

## 7. Common mistakes

| Mistake | Fix |
|---|---|
| One giant vague question | Break it into steps, or give the 6 ingredients |
| Correcting with "no, wrong" again and again | Edit the original prompt with the missing info |
| Pasting the same long document in every chat | Put it in a Project (Module 06) |
| Accepting the first answer for important work | Ask "What could be wrong with this answer?" or verify |
| Very long, ALL-CAPS, "YOU MUST" rules | Calm, clear instructions with reasons work better |
| Never starting a new chat | New topic = new chat (cheaper, sharper answers) |

---

## 🛠 Hands-on

1. Take a real task from your week. Write the "bad" one-line prompt and send it. Then write a version with all 6 ingredients in a **new chat**. Compare the answers.
2. Use the **interview trick** for something you want to plan (a trip, a learning goal, a project).
3. Do a **few-shot** exercise: give Claude 3 examples of how you like your to-do items written, then give it 10 messy notes to convert.
4. Use **meta-prompting** to create one reusable prompt you'll use weekly. Save it in your notebook.
5. Ask Claude about a topic you know, adding *"If unsure, say so."* Check if it flags uncertainty correctly.

## ✅ Checkpoint

- [ ] I can list the 6 ingredients from memory.
- [ ] I know how to use tags/headings to separate pasted materials.
- [ ] I've used the interview trick and meta-prompting at least once.
- [ ] I edit my prompt instead of arguing with the answer.
- [ ] I have at least 3 saved prompts that work well for me.

**Next:** [Module 04: Tokens, usage limits and saving techniques](04-tokens-and-cost-saving.md)
