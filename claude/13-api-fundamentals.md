# Module 13: Claude API Fundamentals

> **Why this matters:** The API lets *your own programs* use Claude: a support bot on your website, a script that sorts 10,000 documents, a Slack assistant, an agent that runs your ops checks. This module gets you from zero to your first working integration on Linux and Windows.

**Time:** 2–3 hours · **Level:** Expert track · **Needs:** Python 3.10+ (or Node.js 18+), a card for API credit (a few dollars is plenty to learn)

> API details change. Code here matches the official SDKs as of December 2026. If something errors, check https://platform.claude.com/docs.

---

## 1. Subscription vs API: not the same thing

| | claude.ai subscription | Claude API |
|---|---|---|
| Who uses it | You, through Claude's apps | Your programs |
| Billing | Monthly plan with usage limits | Pay per token used |
| Where | claude.ai | **platform.claude.com** (the Console) |
| Credentials | Your login | API key (or `ant auth login` sign-in on your own machine) |

## 2. Set up your Console account

1. Go to https://platform.claude.com and sign up (separate from claude.ai, though you can use the same email).
2. Create or pick an **organization** and **workspace**.
3. **Billing:** add credit (prepaid). Set a **spend limit** to avoid surprises.
4. **API keys:** https://platform.claude.com/keys/api-keys → *Create key* → name it (e.g. `laptop-dev`) → copy it once (it starts with `sk-ant-`).

⚠️ **Treat the key like a password.** Never paste it into code you commit, chats, screenshots or public places. If it leaks, delete it in the Console and make a new one.

💡 Max, Ultra and Team plans include monthly API credits you can claim in claude.ai *Settings → Billing* by linking to a Console organization.

### Store the key as an environment variable

🐧 Linux (bash):
```bash
echo 'export ANTHROPIC_API_KEY="sk-ant-...your key..."' >> ~/.bashrc
source ~/.bashrc
echo ${ANTHROPIC_API_KEY:0:10}     # shows first 10 chars to confirm
```

🪟 Windows (PowerShell, permanent for your user):
```powershell
[Environment]::SetEnvironmentVariable("ANTHROPIC_API_KEY", "sk-ant-...your key...", "User")
# close and reopen PowerShell, then check:
$env:ANTHROPIC_API_KEY.Substring(0,10)
```

Alternative (no key to copy): install Anthropic's `ant` CLI and run `ant auth login` to sign in through the browser; the SDKs pick that sign-in up automatically on your machine.

## 3. Anatomy of a request

Everything goes to one main endpoint: `POST https://api.anthropic.com/v1/messages`.

```
Request
├── model         which Claude (e.g. "claude-sonnet-5-5")
├── max_tokens    maximum length of the reply
├── system        (optional) standing instructions: role, rules, format
├── messages      the conversation: [{role: "user"|"assistant", content: ...}, ...]
├── tools         (optional) functions Claude may call (Module 14)
└── output_config (optional) effort level, structured output format

Response
├── content       list of blocks: thinking, text, tool_use...
├── stop_reason   why it stopped: end_turn | max_tokens | tool_use | refusal ...
└── usage         input_tokens, output_tokens, cache tokens  → your bill
```

**The API is stateless:** it remembers nothing. To continue a conversation, *you* send the whole history every time (that's exactly why long chats cost more, as Module 04 explained).

## 4. First call with curl

🐧 Linux / WSL / Git Bash:
```bash
curl https://api.anthropic.com/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -d '{
    "model": "claude-sonnet-5-5",
    "max_tokens": 1024,
    "messages": [{"role": "user", "content": "Explain DNS in 3 sentences."}]
  }'
```

Print only the text (install `jq` with `sudo apt install jq`):
```bash
... | jq -r '.content[] | select(.type=="text") | .text'
```

🪟 PowerShell:
```powershell
$body = @{
  model = "claude-sonnet-5-5"
  max_tokens = 1024
  messages = @(@{ role = "user"; content = "Explain DNS in 3 sentences." })
} | ConvertTo-Json -Depth 5

$r = Invoke-RestMethod -Uri "https://api.anthropic.com/v1/messages" -Method Post `
  -Headers @{ "x-api-key" = $env:ANTHROPIC_API_KEY; "anthropic-version" = "2026-10-21" } `
  -ContentType "application/json" -Body $body

($r.content | Where-Object type -eq "text").text
```

## 5. Python

### Setup
🐧
```bash
mkdir claude-api-lab && cd claude-api-lab
python3 -m venv .venv && source .venv/bin/activate
pip install anthropic
```
🪟
```powershell
mkdir claude-api-lab; cd claude-api-lab
py -m venv .venv; .\.venv\Scripts\Activate.ps1
pip install anthropic
```

### `hello.py`
```python
import anthropic

client = anthropic.Anthropic()   # reads ANTHROPIC_API_KEY automatically

response = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=1024,
    system="You are a friendly Linux tutor. Answer in plain English.",
    messages=[{"role": "user", "content": "What does chmod 755 mean?"}],
)

# content is a list of blocks (thinking, text, ...). Print only text blocks.
for block in response.content:
    if block.type == "text":
        print(block.text)

print("\nTokens used:", response.usage.input_tokens, "in /", response.usage.output_tokens, "out")
```

Run: `python hello.py`

⚠️ Don't use `response.content[0].text` blindly: on current models the first block may be a *thinking* block. Always filter by `type == "text"`.

### A command-line chatbot with memory (`chat.py`)
```python
import anthropic

client = anthropic.Anthropic()
history = []          # we keep the conversation ourselves

print("Chat with Claude (type 'exit' to quit)")
while True:
    user = input("\nYou: ").strip()
    if user.lower() in {"exit", "quit"}:
        break
    history.append({"role": "user", "content": user})

    response = client.messages.create(
        model="claude-sonnet-5-5",
        max_tokens=2048,
        system="You are a concise, helpful assistant.",
        messages=history,
    )
    # Keep the full assistant content (all blocks) in history
    history.append({"role": "assistant", "content": response.content})

    text = "".join(b.text for b in response.content if b.type == "text")
    print(f"\nClaude: {text}")
    print(f"[{response.usage.input_tokens} in / {response.usage.output_tokens} out]")
```

Watch the input-token count grow every turn. That's the "re-read everything" effect in real numbers.

## 6. JavaScript / TypeScript (Node.js)

```bash
mkdir claude-js && cd claude-js
npm init -y
npm install @anthropic-ai/sdk
```

`hello.mjs`
```javascript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();   // reads ANTHROPIC_API_KEY

const response = await client.messages.create({
  model: "claude-sonnet-5-5",
  max_tokens: 1024,
  messages: [{ role: "user", content: "Give me 3 tips for writing good commit messages." }],
});

for (const block of response.content) {
  if (block.type === "text") console.log(block.text);
}
```

Run: `node hello.mjs`

Official SDKs also exist for **Java, Go, C#, Ruby, PHP and Rust**.

## 7. Important parameters

| Parameter | What it does | Tip |
|---|---|---|
| `model` | Which model | Start with Sonnet; Haiku for high volume; Opus/Fable for hardest tasks |
| `max_tokens` | Upper limit on reply length (including thinking) | Too low cuts answers mid-sentence (`stop_reason: "max_tokens"`). 1,000–16,000 is typical; use streaming for very large values |
| `system` | Standing instructions | Put role, rules, format here |
| `messages` | Conversation history | Must alternate user / assistant |
| `output_config.effort` | `low` / `medium` / `high` / `xhigh` / `max`: how hard Claude thinks | Lower = faster and cheaper; higher = better on hard problems |
| `stop_sequences` | Stop when this text appears | Rarely needed |

```python
response = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=4096,
    output_config={"effort": "low"},     # quick, cheap answer
    messages=[{"role": "user", "content": "Classify: 'My card was charged twice' → billing / tech / other"}],
)
```

💡 Older tutorials use `temperature` and `top_p`. Current API versions don't accept those; steer style with instructions and `effort` instead.

## 8. Choosing a model (API)

| Need | Model |
|---|---|
| Huge volume, simple tasks (classify, extract, route) | `claude-haiku-5-5` |
| General apps, chatbots, most coding | `claude-sonnet-5-5` |
| Complex reasoning, long agentic tasks | `claude-opus-5-5` |
| The hardest problems, quality above all | `claude-fable-5-2` |

List what your key can use: `client.models.list()`.

## 9. Errors and how to handle them

| HTTP | Meaning | Fix |
|---|---|---|
| 400 | Bad request (invalid parameter, wrong message order) | Read the error message; it says what's wrong |
| 401 | Bad or missing API key | Check `ANTHROPIC_API_KEY` |
| 403 | Key lacks permission | Check workspace/key permissions |
| 404 | Wrong model name or URL | Check spelling of model ID |
| 413 | Request too large | Send less content |
| 429 | Rate limit | Slow down; the SDK retries automatically |
| 500 / 529 | Server error / overloaded | Retry later; SDK retries automatically |

```python
import anthropic
client = anthropic.Anthropic()
try:
    r = client.messages.create(model="claude-sonnet-5-5", max_tokens=500,
                               messages=[{"role": "user", "content": "Hi"}])
except anthropic.AuthenticationError:
    print("Check your API key")
except anthropic.RateLimitError:
    print("Rate limited: slow down or request a higher limit")
except anthropic.APIStatusError as e:
    print("API error", e.status_code, e.message)
except anthropic.APIConnectionError:
    print("Network problem")
```

Also always check `stop_reason`:
- `end_turn`: normal finish.
- `max_tokens`: cut off; raise `max_tokens`.
- `refusal`: Claude declined for safety reasons; don't read the content as an answer.
- `tool_use`: Claude wants to call a tool (Module 14).

## 10. Rate limits, spend and monitoring

- Each organization has **rate limits** (requests and tokens per minute) that grow with usage tier. See them in the Console under *Limits*.
- Set **spend limits** and email alerts in the Console.
- Watch **Usage** and **Cost** pages, and log `response.usage` in your app.
- Use separate **workspaces** and keys for dev / production.

## 11. Security checklist for API apps

- [ ] Key in environment variable or secret manager, **never in code or git**.
- [ ] Add `.env` to `.gitignore` if you use a `.env` file.
- [ ] Call the API from your **backend**, never from browser JavaScript (that would expose the key).
- [ ] Limit `max_tokens` and request sizes to control cost.
- [ ] Validate and sanitize anything Claude outputs before running it or showing it as HTML.
- [ ] Log usage per user to detect abuse.

---

## 🛠 Hands-on

1. Create a Console account, a key, and a spend limit.
2. Set the key as an environment variable on your OS.
3. Make the curl (or PowerShell) call.
4. Run `hello.py` and `chat.py`. Watch token counts grow in the chat.
5. Change `effort` between `low` and `high` on a hard question; compare answers and token usage.
6. Break things on purpose (wrong key, wrong model name, tiny `max_tokens`) and read the errors.

## ✅ Checkpoint

- [ ] I know the difference between a subscription and the API.
- [ ] My key is stored safely as an environment variable.
- [ ] I can call the API with curl/PowerShell, Python and Node.js.
- [ ] I understand `messages`, `system`, `max_tokens`, `effort`, `stop_reason` and `usage`.
- [ ] I handle errors properly.

**Next:** [Module 14: Claude API advanced](14-api-advanced.md)
