# Module 13: Claude API Fundamentals

> **কেন এটা জরুরি:** API দিয়ে *আপনার নিজের program* Claude ব্যবহার করতে পারে: আপনার website-এ একটা support bot, ১০,০০০ document সাজানো একটা script, একটা Slack assistant, আপনার ops check চালানো একটা agent। এই module আপনাকে Linux আর Windows-এ শূন্য থেকে প্রথম কাজের integration পর্যন্ত নিয়ে যাবে।

**সময়:** ২–৩ ঘণ্টা · **Level:** Expert track · **লাগবে:** Python 3.10+ (বা Node.js 18+), API credit-এর জন্য একটা card (শিখতে কয়েক ডলারই যথেষ্ট)

> API-এর খুঁটিনাটি বদলায়। এখানকার code December 2026-এর official SDK-এর সাথে মেলে। কিছু error দিলে https://platform.claude.com/docs দেখুন।

---

## ১. Subscription বনাম API: এক জিনিস নয়

| | claude.ai subscription | Claude API |
|---|---|---|
| কে ব্যবহার করে | আপনি, Claude-এর app দিয়ে | আপনার program |
| Billing | Usage limit সহ মাসিক plan | ব্যবহৃত token অনুযায়ী টাকা |
| কোথায় | claude.ai | **platform.claude.com** (Console) |
| Credential | আপনার login | API key (বা নিজের machine-এ `ant auth login` sign-in) |

## ২. Console account সেট করুন

1. https://platform.claude.com-এ গিয়ে sign up করুন (claude.ai থেকে আলাদা, যদিও একই email ব্যবহার করা যায়)।
2. একটা **organization** আর **workspace** বানান বা বাছুন।
3. **Billing:** credit যোগ করুন (prepaid)। হঠাৎ বেশি খরচ এড়াতে একটা **spend limit** সেট করুন।
4. **API keys:** https://platform.claude.com/keys/api-keys → *Create key* → নাম দিন (যেমন `laptop-dev`) → একবারই copy করা যায় (এটা `sk-ant-` দিয়ে শুরু হয়)।

⚠️ **Key-কে password-এর মতো রাখুন।** Commit করা code, chat, screenshot বা প্রকাশ্য কোনো জায়গায় কখনো paste করবেন না। ফাঁস হলে Console-এ মুছে নতুন একটা বানান।

💡 Max, Ultra আর Team plan-এ মাসিক API credit থাকে, যা claude.ai *Settings → Billing*-এ একটা Console organization-এর সাথে link করে claim করা যায়।

### Key-কে environment variable হিসেবে রাখুন

🐧 Linux (bash):
```bash
echo 'export ANTHROPIC_API_KEY="sk-ant-...your key..."' >> ~/.bashrc
source ~/.bashrc
echo ${ANTHROPIC_API_KEY:0:10}     # নিশ্চিত হতে প্রথম ১০টা অক্ষর দেখায়
```

🪟 Windows (PowerShell, আপনার user-এর জন্য স্থায়ী):
```powershell
[Environment]::SetEnvironmentVariable("ANTHROPIC_API_KEY", "sk-ant-...your key...", "User")
# PowerShell বন্ধ করে আবার খুলুন, তারপর যাচাই করুন:
$env:ANTHROPIC_API_KEY.Substring(0,10)
```

বিকল্প (কোনো key copy করতে হয় না): Anthropic-এর `ant` CLI install করে `ant auth login` চালান, browser দিয়ে sign in হবে; আপনার machine-এ SDK গুলো সেই sign-in স্বয়ংক্রিয়ভাবে ব্যবহার করে।

## ৩. একটা request-এর গঠন

সবকিছু যায় একটাই মূল endpoint-এ: `POST https://api.anthropic.com/v1/messages`।

```
Request
├── model         কোন Claude (যেমন "claude-sonnet-5-5")
├── max_tokens    উত্তরের সর্বোচ্চ দৈর্ঘ্য
├── system        (ঐচ্ছিক) স্থায়ী নির্দেশনা: ভূমিকা, নিয়ম, format
├── messages      কথোপকথন: [{role: "user"|"assistant", content: ...}, ...]
├── tools         (ঐচ্ছিক) যে function Claude call করতে পারে (Module 14)
└── output_config (ঐচ্ছিক) effort level, structured output format

Response
├── content       block-এর list: thinking, text, tool_use...
├── stop_reason   কেন থামল: end_turn | max_tokens | tool_use | refusal ...
└── usage         input_tokens, output_tokens, cache tokens  → আপনার bill
```

**API stateless:** এটা কিছুই মনে রাখে না। কথোপকথন চালিয়ে যেতে *আপনাকে* প্রতিবার পুরো history পাঠাতে হয় (ঠিক এজন্যই লম্বা chat বেশি খরচ করে, যেমন Module 04-এ বলা হয়েছে)।

## ৪. curl দিয়ে প্রথম call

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

শুধু লেখাটা print করতে (`sudo apt install jq` দিয়ে `jq` install করুন):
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
  -ContentType "application/json; charset=utf-8" -Body ([System.Text.Encoding]::UTF8.GetBytes($body))

($r.content | Where-Object type -eq "text").text
```

💡 বাংলা লেখা পাঠালে PowerShell-এ উপরের মতো UTF-8 encoding ব্যবহার করুন, নইলে বাংলা অক্ষর ভেঙে যেতে পারে।

## ৫. Python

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
    system="You are a friendly Linux tutor. Answer in Bengali, keep technical terms in English.",
    messages=[{"role": "user", "content": "chmod 755 মানে কী?"}],
)

# content is a list of blocks (thinking, text, ...). Print only text blocks.
for block in response.content:
    if block.type == "text":
        print(block.text)

print("\nTokens used:", response.usage.input_tokens, "in /", response.usage.output_tokens, "out")
```

চালান: `python hello.py`

⚠️ চোখ বুজে `response.content[0].text` ব্যবহার করবেন না: বর্তমান model-এ প্রথম block একটা *thinking* block হতে পারে। সবসময় `type == "text"` দিয়ে filter করুন।

🪟 Windows terminal-এ বাংলা ঠিকমতো না দেখালে, চালানোর আগে `$env:PYTHONIOENCODING="utf-8"` সেট করুন, আর Windows Terminal ব্যবহার করুন।

### Memory সহ একটা command-line chatbot (`chat.py`)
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

প্রতিটা turn-এ input-token সংখ্যা বাড়ছে দেখুন। "সব আবার পড়ো" প্রভাবটা বাস্তব সংখ্যায় এটাই।

## ৬. JavaScript / TypeScript (Node.js)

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

চালান: `node hello.mjs`

**Java, Go, C#, Ruby, PHP আর Rust**-এর জন্যও official SDK আছে।

## ৭. গুরুত্বপূর্ণ parameter

| Parameter | কী করে | Tip |
|---|---|---|
| `model` | কোন model | Sonnet দিয়ে শুরু করুন; বিপুল পরিমাণ কাজে Haiku; সবচেয়ে কঠিন কাজে Opus/Fable |
| `max_tokens` | উত্তরের দৈর্ঘ্যের ঊর্ধ্বসীমা (thinking সহ) | খুব কম দিলে উত্তর মাঝপথে কেটে যায় (`stop_reason: "max_tokens"`)। সাধারণত ১,০০০–১৬,০০০; খুব বড় মানের জন্য streaming ব্যবহার করুন |
| `system` | স্থায়ী নির্দেশনা | ভূমিকা, নিয়ম, format এখানে রাখুন |
| `messages` | কথোপকথনের history | user / assistant পালাক্রমে থাকতে হবে |
| `output_config.effort` | `low` / `medium` / `high` / `xhigh` / `max`: Claude কতটা গভীরভাবে ভাববে | কম = দ্রুত আর সস্তা; বেশি = কঠিন সমস্যায় ভালো |
| `stop_sequences` | এই লেখা এলে থামবে | কদাচিৎ দরকার হয় |

```python
response = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=4096,
    output_config={"effort": "low"},     # দ্রুত, সস্তা উত্তর
    messages=[{"role": "user", "content": "Classify: 'My card was charged twice' → billing / tech / other"}],
)
```

💡 পুরনো tutorial-এ `temperature` আর `top_p` ব্যবহার করা হয়। বর্তমান API version এগুলো গ্রহণ করে না; style নিয়ন্ত্রণ করুন instruction আর `effort` দিয়ে।

## ৮. Model বাছাই (API)

| প্রয়োজন | Model |
|---|---|
| বিপুল পরিমাণ, সহজ কাজ (classify, extract, route) | `claude-haiku-5-5` |
| সাধারণ app, chatbot, বেশিরভাগ coding | `claude-sonnet-5-5` |
| জটিল যুক্তি, লম্বা agentic কাজ | `claude-opus-5-5` |
| সবচেয়ে কঠিন সমস্যা, মান সবার আগে | `claude-fable-5-2` |

আপনার key কোনগুলো ব্যবহার করতে পারে দেখুন: `client.models.list()`।

## ৯. Error আর সেগুলো সামলানো

| HTTP | মানে | সমাধান |
|---|---|---|
| 400 | ভুল request (অবৈধ parameter, message-এর ভুল ক্রম) | Error message পড়ুন; কী ভুল তা বলে দেয় |
| 401 | ভুল বা অনুপস্থিত API key | `ANTHROPIC_API_KEY` যাচাই করুন |
| 403 | Key-এর অনুমতি নেই | Workspace/key permission যাচাই করুন |
| 404 | ভুল model-এর নাম বা URL | Model ID-এর বানান যাচাই করুন |
| 413 | Request খুব বড় | কম content পাঠান |
| 429 | Rate limit | গতি কমান; SDK স্বয়ংক্রিয়ভাবে retry করে |
| 500 / 529 | Server error / overloaded | পরে আবার চেষ্টা করুন; SDK স্বয়ংক্রিয়ভাবে retry করে |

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

সবসময় `stop_reason`-ও যাচাই করুন:
- `end_turn`: স্বাভাবিকভাবে শেষ।
- `max_tokens`: কেটে গেছে; `max_tokens` বাড়ান।
- `refusal`: নিরাপত্তার কারণে Claude প্রত্যাখ্যান করেছে; content-কে উত্তর হিসেবে পড়বেন না।
- `tool_use`: Claude একটা tool call করতে চায় (Module 14)।

## ১০. Rate limit, খরচ আর পর্যবেক্ষণ

- প্রতিটা organization-এর **rate limit** (প্রতি মিনিটে request আর token) আছে, যা usage tier-এর সাথে বাড়ে। Console-এর *Limits*-এ দেখুন।
- Console-এ **spend limit** আর email alert সেট করুন।
- **Usage** আর **Cost** page দেখুন, আর আপনার app-এ `response.usage` log করুন।
- dev / production-এর জন্য আলাদা **workspace** আর key ব্যবহার করুন।

## ১১. API app-এর নিরাপত্তা checklist

- [ ] Key environment variable বা secret manager-এ, **কখনো code বা git-এ নয়**।
- [ ] `.env` file ব্যবহার করলে `.env`-কে `.gitignore`-এ যোগ করুন।
- [ ] API call করুন আপনার **backend** থেকে, কখনো browser JavaScript থেকে নয় (তাতে key ফাঁস হয়ে যাবে)।
- [ ] খরচ নিয়ন্ত্রণে `max_tokens` আর request-এর আকার সীমিত রাখুন।
- [ ] Claude-এর output চালানোর বা HTML হিসেবে দেখানোর আগে যাচাই ও পরিষ্কার করুন।
- [ ] অপব্যবহার ধরতে প্রতি user-এর usage log করুন।

---

## 🛠 Hands-on

1. একটা Console account, একটা key আর একটা spend limit বানান।
2. আপনার OS-এ key-কে environment variable হিসেবে সেট করুন।
3. curl (বা PowerShell) call-টা করুন।
4. `hello.py` আর `chat.py` চালান। Chat-এ token সংখ্যা বাড়ছে দেখুন।
5. একটা কঠিন প্রশ্নে `effort` একবার `low` আর একবার `high` দিন; উত্তর আর token usage তুলনা করুন।
6. ইচ্ছা করে ভাঙুন (ভুল key, ভুল model-এর নাম, খুব ছোট `max_tokens`) আর error গুলো পড়ুন।

## ✅ Checkpoint

- [ ] Subscription আর API-এর পার্থক্য জানি।
- [ ] আমার key নিরাপদে environment variable হিসেবে রাখা আছে।
- [ ] curl/PowerShell, Python আর Node.js দিয়ে API call করতে পারি।
- [ ] `messages`, `system`, `max_tokens`, `effort`, `stop_reason` আর `usage` বুঝি।
- [ ] Error ঠিকভাবে সামলাই।

**পরবর্তী:** [Module 14: Claude API advanced](14-api-advanced.md)
