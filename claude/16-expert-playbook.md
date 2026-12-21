# Module 16: Expert Playbook

> **Why this matters:** Expertise isn't knowing every feature; it's knowing which one to use, how to use it safely, and how to get consistent results for yourself and your team. This final module pulls everything together: decision guides, security, team rollout, capstone projects and a one-page cheat sheet.

**Time:** ongoing · **Level:** Expert

---

## 1. The decision map: which Claude for which job?

```
Is it a one-off question or a draft?                    → Chat (claude.ai / desktop / mobile)
  └ Needs current info?                                 → + Web search (or Research for depth)
  └ Same subject again and again, with files?           → Project
  └ Same *procedure* in many contexts?                  → Skill
  └ Needs your apps (Drive, Gmail, Jira...)?            → Connectors
Is it multi-step work on files/apps, not code?          → Cowork (schedule it if recurring)
Is it about code, servers or the terminal?              → Claude Code
  └ Repeatable and unattended?                          → claude -p + cron / CI / GitHub Action
Is Claude part of *your* product or pipeline?           → Claude API
  └ Needs to act autonomously with tools?               → Agent SDK, API tool loop, or Managed Agents
Does Claude need a new tool or data source?             → MCP server
```

## 2. Model and effort selection cheat table

| Task | Model | Effort |
|---|---|---|
| Classification, extraction, routing at scale | Haiku | low |
| Everyday writing, chat, simple code | Sonnet | low–medium |
| Real coding, analysis, planning | Sonnet or Opus | medium–high |
| Hard debugging, architecture, long agent runs | Opus | high–xhigh |
| The hardest research/engineering problems | Fable | high |

Always: start cheaper, measure quality, move up only when needed.

## 3. Security and privacy: the professional rules

1. **Classify your data** before sharing it with any AI: public / internal / confidential / restricted. Follow your organization's policy.
2. **Use the right plan for work data:** Team/Enterprise or the API have business data terms; check training/retention settings.
3. **Secrets never go in prompts, CLAUDE.md, skills, project files or git.** Use environment variables and secret managers.
4. **Least privilege everywhere:** connectors, MCP servers, desktop extensions, Claude Code permissions, API keys per workspace.
5. **Prompt injection awareness:** any text Claude reads (web pages, emails, PDFs, tickets, repos) can contain instructions. Keep irreversible actions (send, pay, delete, deploy) behind human approval.
6. **Review before you ship:** diffs, documents, emails, numbers.
7. **Install only trusted skills, plugins, extensions and MCP servers.** Read them first.
8. **Audit:** Team/Enterprise admins can review usage and settings; API users should log usage per user/app.

## 4. Rolling Claude out to a team

| Step | What to do |
|---|---|
| 1. Pick use cases | 3–5 high-value, low-risk workflows (support drafts, code review, meeting notes, reporting) |
| 2. Set guardrails | Data policy, approved connectors, admin settings, spend limits |
| 3. Build shared assets | Team Projects, shared Skills, a plugin/marketplace for Claude Code, a shared `CLAUDE.md` per repo |
| 4. Train | Run Modules 01–05 as a workshop; pair people on real tasks |
| 5. Measure | Time saved, quality, adoption, cost per task |
| 6. Iterate | Collect prompts that work into a team prompt library; turn repeated ones into skills |

## 5. Expert habits (the ones that matter most)

1. **Brief like a manager:** goal, context, constraints, definition of done.
2. **Give Claude a way to check its work:** tests, examples, a rubric, an expected output.
3. **Keep context clean:** new chat / `/clear` per task; projects and skills for reusable knowledge.
4. **Turn repetition into assets:** prompt → project instructions → skill → plugin/agent.
5. **Plan before big changes:** plan mode, a spec file, or "ask me questions first".
6. **Verify important facts:** sources, citations, cross-checks.
7. **Measure:** for anything in production, keep a small evaluation set and re-run it after every change.
8. **Stay current:** read the release notes monthly (models and features change fast).

## 6. Troubleshooting guide

| Symptom | Likely cause | Fix |
|---|---|---|
| Answers are generic | Missing context | Add audience, goal, examples; use a project |
| Claude ignores an instruction | Buried in a long prompt, or conflicting | Put it near the end, give the reason, remove conflicts |
| Hit usage limits early | Long chats, big files, big model | Module 04 techniques |
| Skill never triggers | Weak description | Rewrite the description with the words users say |
| Connector/MCP tool not used | Not enabled in this chat, or poor tool description | Enable it in the tools menu; improve descriptions |
| Claude Code loops on a bug | Not enough feedback or context | Stop, `/clear`, give the error, a failing test and the relevant files |
| API answer cut off | `max_tokens` too low | Raise it; check `stop_reason` |
| API cost too high | No caching, wrong model, verbose output | Caching, batches, smaller model, effort, concise output |
| Agent does something unexpected | Too many tools/permissions | Narrow tools, add deny rules/hooks, require approval |

## 7. Capstone projects (prove your expertise)

Do at least three. Each one exercises several modules.

1. **Personal knowledge assistant** (Modules 05–07): a Project with your notes + a skill that turns raw notes into structured knowledge pages + a weekly review routine.
2. **Automated weekly report** (Module 09 or 11): Cowork scheduled task *or* `claude -p` + cron that pulls data from a spreadsheet/CSV and produces a formatted report with a chart.
3. **Team code assistant** (Modules 10–12): a repo with a lean `CLAUDE.md`, permission rules, a formatting hook, a reviewer subagent, a `/fix-issue` skill and a GitHub Action.
4. **Custom MCP server** (Module 12): connect Claude to a real internal system (an inventory DB, a ticket queue) with read and safe write tools.
5. **Support bot API app** (Modules 13–14): a backend service answering from your docs with prompt caching, citations, structured "escalate/answer" output and an evaluation set of 50 questions.
6. **Ops agent** (Module 15): an Agent SDK agent with custom tools running as a systemd service or Windows scheduled task, with guardrails and daily reports.

## 8. One-page cheat sheet

### claude.ai
```
New chat per topic · Edit don't argue · Projects for recurring subjects
Skills for procedures · Connectors for apps · Web search for current facts
Research for deep reports · Artifacts for tools/pages · Code execution for exact numbers
Settings → Profile (about me) · Memory · Privacy · Usage
```

### Prompt formula
```
Task · Context · Material · Format · Constraints · Example
+ "Ask me questions first" · "If unsure, say so" · "Done when ..."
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

## 9. Where to keep learning

- Anthropic docs: https://platform.claude.com/docs and https://code.claude.com/docs
- Help center: https://support.claude.com
- Anthropic courses: https://anthropic.skilljar.com (free courses on Claude, the API and MCP)
- Claude cookbooks (examples): https://github.com/anthropics/claude-cookbooks
- MCP: https://modelcontextprotocol.io
- Release notes: check the docs' "Release notes" / changelog pages monthly.

---

## ✅ Final checkpoint: you're an expert when you can...

- [ ] Pick the right Claude product, model and effort for any task, and explain why.
- [ ] Get high-quality results consistently with clear briefs and verification.
- [ ] Keep usage and cost under control with the techniques in Module 04.
- [ ] Build projects, skills, Cowork tasks and Claude Code setups that others can reuse.
- [ ] Connect Claude to new systems with MCP.
- [ ] Build API integrations and agents that are reliable, cheap and safe, on Linux and Windows.
- [ ] Teach someone else Modules 01–05.

🎓 **Congratulations.** Go back to [the course index](README.md) whenever you need a refresher.
