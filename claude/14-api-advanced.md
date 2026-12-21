# Module 14: Claude API Advanced

> **কেন এটা জরুরি:** পেশাদাররা দ্রুত, সস্তা আর নির্ভরযোগ্য Claude app বানাতে এই feature গুলোই ব্যবহার করেন: tool use (Claude আপনার function call করে), streaming, নিশ্চিত JSON, vision আর PDF, prompt caching (input প্রায় ~৯০% পর্যন্ত সস্তা) আর batch (৫০% সস্তা)।

**সময়:** ৪ ঘণ্টা · **Level:** Expert · **পূর্বশর্ত:** Module 13 (উদাহরণ Python-এ; একই feature প্রতিটা SDK-তে আছে)

---

## ১. Streaming: লেখার সাথে সাথে উত্তর দেখানো

Streaming ছাড়া ব্যবহারকারী পুরো উত্তরের জন্য অপেক্ষা করে। Streaming-এ শব্দ সাথে সাথে দেখা যায়। খুব লম্বা output-এর জন্যও এটা দরকার (HTTP timeout এড়াতে)।

```python
import anthropic
client = anthropic.Anthropic()

with client.messages.stream(
    model="claude-sonnet-5-5",
    max_tokens=8000,
    messages=[{"role": "user", "content": "Write a 300-word story about a sysadmin and a haunted server."}],
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
    final = stream.get_final_message()     # শেষে usage সহ পুরো message

print("\n\nTokens:", final.usage.output_tokens)
```

## ২. Tool use (function calling): Claude-কে *আপনার* code call করতে দিন

প্রতিটা agent-এর ভিত্তি এটাই। আপনি function বর্ণনা করেন; Claude ঠিক করে কখন আর কোন argument দিয়ে call করবে; **আপনার code সেগুলো চালায়** আর ফলাফল ফেরত পাঠায়।

```
আপনি ──"Dhaka-র আবহাওয়া কেমন?"──▶ Claude
Claude ──tool_use: get_weather(city="Dhaka")──▶ আপনার code
আপনার code function চালায় ──tool_result: "31°C, humid"──▶ Claude
Claude ──"Dhaka-য় এখন ৩১°C, আর্দ্র।"──▶ আপনি
```

`tools_demo.py`
```python
import json
import anthropic

client = anthropic.Anthropic()

# 1) Describe tools (name, description, JSON Schema of inputs)
tools = [
    {
        "name": "get_weather",
        "description": "Get the current weather for a city.",
        "input_schema": {
            "type": "object",
            "properties": {"city": {"type": "string", "description": "City name"}},
            "required": ["city"],
        },
    },
    {
        "name": "convert_currency",
        "description": "Convert an amount between currencies using today's rate.",
        "input_schema": {
            "type": "object",
            "properties": {
                "amount": {"type": "number"},
                "from_currency": {"type": "string"},
                "to_currency": {"type": "string"},
            },
            "required": ["amount", "from_currency", "to_currency"],
        },
    },
]

# 2) Your real implementations (demo data here)
def get_weather(city: str) -> str:
    return json.dumps({"city": city, "temp_c": 31, "condition": "humid"})

def convert_currency(amount: float, from_currency: str, to_currency: str) -> str:
    rates = {("USD", "BDT"): 120.0, ("BDT", "USD"): 1 / 120.0}
    rate = rates.get((from_currency.upper(), to_currency.upper()))
    if rate is None:
        raise ValueError("unsupported currency pair")
    return json.dumps({"result": round(amount * rate, 2)})

TOOL_FUNCS = {"get_weather": get_weather, "convert_currency": convert_currency}

# 3) The agent loop
messages = [{"role": "user", "content": "Weather in Dhaka? Also convert 50 USD to BDT."}]

while True:
    response = client.messages.create(
        model="claude-sonnet-5-5", max_tokens=4096, tools=tools, messages=messages,
    )
    messages.append({"role": "assistant", "content": response.content})

    if response.stop_reason != "tool_use":
        break                                   # Claude is done

    tool_results = []
    for block in response.content:
        if block.type == "tool_use":
            try:
                output = TOOL_FUNCS[block.name](**block.input)
                tool_results.append({"type": "tool_result", "tool_use_id": block.id, "content": output})
            except Exception as e:
                tool_results.append({"type": "tool_result", "tool_use_id": block.id,
                                     "content": f"Error: {e}", "is_error": True})
    # All results go back in ONE user message
    messages.append({"role": "user", "content": tool_results})

print("".join(b.text for b in response.content if b.type == "text"))
```

**যে নিয়মগুলো ঘণ্টার পর ঘণ্টা বাঁচায়**
- **সব** tool result একটাই user message-এ ফেরত দিন।
- ব্যর্থ হলে সহায়ক message সহ `is_error: True` ফেরত দিন; ফলাফল বাদ দেবেন না।
- Description এখানেও skill/MCP-এর মতোই গুরুত্বপূর্ণ।
- Argument যেন আপনার schema-র সাথে হুবহু মেলে তা নিশ্চিত করতে tool definition-এ `"strict": True` (আর schema-তে `"additionalProperties": False`) যোগ করুন।
- SDK-তে একটা **tool runner** helper-ও আছে যা এই loop আপনার জন্য লিখে দেয় (Python-এ `client.beta.messages.tool_runner`)।

### Server tool (Anthropic চালায়, আপনার দিকে কোনো code লাগে না)

```python
response = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=4096,
    tools=[{"type": "web_search_20260318", "name": "web_search", "max_uses": 5}],
    messages=[{"role": "user", "content": "What changed in the latest Ubuntu LTS release?"}],
)
```

অন্যগুলোর মধ্যে আছে **web fetch** (`web_fetch_20260318`) আর **code execution** (`code_execution_20260521`)। বর্তমান version আর দামের জন্য docs দেখুন।

## ৩. Structured output: নিশ্চিত JSON

আপনার program-এর গদ্য নয়, data দরকার হলে:

```python
import json
response = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=2048,
    messages=[{"role": "user", "content":
        "Extract the fields from: 'Invoice #4471 from Rahim Traders, 12 Dec 2026, total 15,400 BDT'"}],
    output_config={
        "format": {
            "type": "json_schema",
            "schema": {
                "type": "object",
                "properties": {
                    "invoice_number": {"type": "string"},
                    "vendor": {"type": "string"},
                    "date": {"type": "string", "description": "ISO 8601 date"},
                    "total": {"type": "number"},
                    "currency": {"type": "string"},
                },
                "required": ["invoice_number", "vendor", "date", "total", "currency"],
                "additionalProperties": False,
            },
        }
    },
)
text = next(b.text for b in response.content if b.type == "text")
data = json.loads(text)
print(data["vendor"], data["total"])
```

💡 Python SDK-তে `client.messages.parse(...)`-ও আছে, যা একটা Pydantic model-এর সাথে মিলিয়ে যাচাই করে।

## ৪. Vision: ছবি

```python
import base64
with open("diagram.png", "rb") as f:
    img_b64 = base64.standard_b64encode(f.read()).decode()

response = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=2048,
    messages=[{
        "role": "user",
        "content": [
            {"type": "image", "source": {"type": "base64", "media_type": "image/png", "data": img_b64}},
            {"type": "text", "text": "Explain this network diagram and point out single points of failure."},
        ],
    }],
)
```

প্রশ্নের লেখার **আগে** ছবি রাখুন। ছবির token খরচ আকারের উপর নির্ভর করে; বিশাল ছবি resize করুন।

## ৫. PDF আর document

```python
with open("contract.pdf", "rb") as f:
    pdf_b64 = base64.standard_b64encode(f.read()).decode()

response = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=4096,
    messages=[{
        "role": "user",
        "content": [
            {"type": "document",
             "source": {"type": "base64", "media_type": "application/pdf", "data": pdf_b64},
             "citations": {"enabled": True}},
            {"type": "text", "text": "List all payment terms with page references."},
        ],
    }],
)
```

`citations` চালু থাকলে উত্তরে হুবহু উদ্ধৃত অংশ আর page number থাকে। Legal, compliance আর research-এর জন্য আদর্শ।

**Files API:** একটা file একবার upload করুন (`client.files.upload(...)`), একটা `file_id` পান, আর byte বারবার না পাঠিয়ে অনেক request-এ সেটা উল্লেখ করুন।

## ৬. Prompt caching: বারবারের input-এ ~১০% খরচ

অনেক request যদি একই বড় content দিয়ে শুরু হয় (লম্বা system prompt, একটা manual, একটা codebase, tool definition), সেটা cache করুন।

```python
MANUAL = open("product-manual.txt", encoding="utf-8").read()     # e.g. 50,000 tokens

def ask(question: str):
    return client.messages.create(
        model="claude-sonnet-5-5",
        max_tokens=1024,
        system=[
            {"type": "text", "text": "You are a support agent. Answer only from the manual."},
            {"type": "text", "text": MANUAL, "cache_control": {"type": "ephemeral"}},
        ],
        messages=[{"role": "user", "content": question}],
    )

r1 = ask("How do I reset the device?")
r2 = ask("What does error E42 mean?")
print(r1.usage.cache_creation_input_tokens, r2.usage.cache_read_input_tokens)
```

- প্রথম call cache **লেখে** (স্বাভাবিক দামের চেয়ে সামান্য বেশি); cache-এর মেয়াদের ভেতরে (default ৫ মিনিট, প্রতি ব্যবহারে নবায়ন হয়; ১ ঘণ্টার option-ও আছে) পরের call গুলো এটা input দামের ~১০%-এ **পড়ে** আর দ্রুত উত্তর দেয়।
- Cache একটা **হুবহু prefix** মেলায়: ক্রম হলো `tools` → `system` → `messages`। স্থির content আগে রাখুন; বদলায় এমন জিনিস (তারিখ, ব্যবহারকারীর প্রশ্ন) cache করা অংশের পরে রাখুন।
- সবচেয়ে সহজ option: request-এর top level-এ `cache_control={"type": "ephemeral"}` দিলে স্বয়ংক্রিয়ভাবে cache হয়।
- যাচাই: বারবারের call-এ `usage.cache_read_input_tokens` > 0 হওয়া উচিত।

## ৭. Message Batches: জরুরি নয় এমন কাজে ৫০% ছাড়

```python
from anthropic.types.message_create_params import MessageCreateParamsNonStreaming
from anthropic.types.messages.batch_create_params import Request
import time

reviews = ["Great product!", "Arrived broken.", "OK but slow delivery."]

batch = client.messages.batches.create(requests=[
    Request(custom_id=f"review-{i}", params=MessageCreateParamsNonStreaming(
        model="claude-haiku-5-5", max_tokens=50,
        messages=[{"role": "user", "content": f"Sentiment (positive/negative/neutral), one word: {r}"}],
    ))
    for i, r in enumerate(reviews)
])

while client.messages.batches.retrieve(batch.id).processing_status != "ended":
    time.sleep(30)

for result in client.messages.batches.results(batch.id):
    if result.result.type == "succeeded":
        text = "".join(b.text for b in result.result.message.content if b.type == "text")
        print(result.custom_id, "→", text)
```

বেশিরভাগ batch এক ঘণ্টার মধ্যে শেষ হয় (সর্বোচ্চ ২৪ ঘণ্টা)। ফলাফল **যেকোনো ক্রমে** আসতে পারে: `custom_id` দিয়ে মেলান।

## ৮. Thinking আর effort

বর্তমান model উত্তর দেওয়ার আগে ভাবে। `effort` দিয়ে আপনি নিয়ন্ত্রণ করেন *কতটা* ভাববে, আর চিন্তার summary দেখবেন কিনা:

```python
response = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=16000,
    thinking={"type": "adaptive", "display": "summarized"},   # চিন্তার একটা summary দেখাও
    output_config={"effort": "high"},
    messages=[{"role": "user", "content": "Design a backup strategy for 3 PostgreSQL servers with RPO 15 min."}],
)
for block in response.content:
    if block.type == "thinking":
        print("[thinking summary]", block.thinking)
    elif block.type == "text":
        print(block.text)
```

Thinking token output token হিসেবে bill হয়। সহজ কাজে `low` effort, কঠিন কাজে `high` বা তার উপরে ব্যবহার করুন।

## ৯. লম্বা কথোপকথন

- **Compaction (beta):** খুব লম্বা কথোপকথনে API পুরনো context স্বয়ংক্রিয়ভাবে summary করতে পারে।
- **Context editing (beta):** পুরনো tool result স্বয়ংক্রিয়ভাবে সরিয়ে দেয়।
- অথবা নিজে করুন: প্রতি N turn পরপর history summary করে summary দিয়ে নতুন message list শুরু করুন।

## ১০. Production checklist

| ক্ষেত্র | যা করবেন |
|---|---|
| নির্ভরযোগ্যতা | SDK-এর retry (default চালু) ব্যবহার করুন, timeout সেট করুন, `refusal` আর `max_tokens` stop reason সামলান |
| খরচ | Caching, batch, সঠিক model, `effort`, সংক্ষিপ্ত output-এর নির্দেশনা, `usage` log |
| মান | একটা ছোট **evaluation set** বানান (প্রত্যাশিত উত্তর সহ ২০–১০০টা আসল উদাহরণ), আর prompt বা model বদলালেই আবার চালান |
| নিরাপত্তা | Tool input যাচাই করুন, ধ্বংসাত্মক কাজ নিশ্চিত করুন, বাইরের content-কে অবিশ্বস্ত ধরুন (prompt injection) |
| Security | Key secret manager-এ, শুধু backend থেকে call, প্রতি user-এ rate limiting |
| Observability | Request ID, latency, token, stop reason log করুন; error হঠাৎ বাড়লে alert |

---

## 🛠 Hands-on

1. Module 13-এর chat bot-কে streaming-এ উত্তর দেওয়ান।
2. `tools_demo.py` চালান, তারপর নিজের একটা tool যোগ করুন (যেমন `get_disk_usage`, যা `df -h` / `Get-PSDrive` চালায়)।
3. Structured output দিয়ে একটা invoice extractor বানান, যা text invoice-এর একটা folder process করে একটা CSV বানায়।
4. Citations চালু রেখে একটা PDF নিয়ে প্রশ্ন করুন।
5. "Manual-এর সাথে chat" script-এ prompt caching যোগ করে নিশ্চিত হন `cache_read_input_tokens > 0`।
6. Haiku দিয়ে ২০টা classification request-এর একটা batch চালিয়ে সাধারণ call-এর সাথে খরচ তুলনা করুন।

## ✅ Checkpoint

- [ ] Response stream করতে পারি।
- [ ] একটা tool-use loop লিখতে আর tool error সামলাতে পারি।
- [ ] Schema দিয়ে নিশ্চিত JSON পেতে পারি।
- [ ] Citation সহ ছবি আর PDF পাঠাতে পারি।
- [ ] Caching আর batch ব্যবহার করে সাশ্রয় যাচাই করতে পারি।

**পরবর্তী:** [Module 15: Linux ও Windows-এ agent তৈরি](15-building-agents.md)
