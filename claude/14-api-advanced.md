# Module 14: Claude API Advanced

> **Why this matters:** These are the features professionals use to build fast, cheap, reliable Claude apps: tool use (Claude calls your functions), streaming, guaranteed JSON, vision and PDFs, prompt caching (up to ~90% cheaper input) and batches (50% cheaper).

**Time:** 4 hours · **Level:** Expert · **Prereq:** Module 13 (Python examples; the same features exist in every SDK)

---

## 1. Streaming: show the answer as it's written

Without streaming, the user waits for the whole answer. With streaming, words appear immediately. Also required for very long outputs (to avoid HTTP timeouts).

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
    final = stream.get_final_message()     # full message with usage at the end

print("\n\nTokens:", final.usage.output_tokens)
```

## 2. Tool use (function calling): let Claude call *your* code

This is the foundation of every agent. You describe functions; Claude decides when to call them and with what arguments; **your code runs them** and sends back the result.

```
You ──"What's the weather in Dhaka?"──▶ Claude
Claude ──tool_use: get_weather(city="Dhaka")──▶ Your code
Your code runs the function ──tool_result: "31°C, humid"──▶ Claude
Claude ──"It's 31°C and humid in Dhaka."──▶ You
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

**Rules that save you hours**
- Return **all** tool results in a single user message.
- On failure, return `is_error: True` with a helpful message; don't drop the result.
- Descriptions matter as much as in skills/MCP.
- Add `"strict": True` on a tool definition (and `"additionalProperties": False` in its schema) to guarantee arguments match your schema exactly.
- The SDKs also include a **tool runner** helper that writes this loop for you (`client.beta.messages.tool_runner` in Python).

### Server tools (run by Anthropic, no code on your side)

```python
response = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=4096,
    tools=[{"type": "web_search_20260318", "name": "web_search", "max_uses": 5}],
    messages=[{"role": "user", "content": "What changed in the latest Ubuntu LTS release?"}],
)
```

Others include **web fetch** (`web_fetch_20260318`) and **code execution** (`code_execution_20260521`). Check the docs for current versions and pricing.

## 3. Structured output: guaranteed JSON

When your program needs data, not prose:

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

💡 The Python SDK also has `client.messages.parse(...)` that validates against a Pydantic model.

## 4. Vision: images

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

Put images **before** the text question. Images cost tokens based on size; resize huge images.

## 5. PDFs and documents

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

With `citations` enabled, answers include exact quoted passages and page numbers. Ideal for legal, compliance and research.

**Files API:** upload a file once (`client.files.upload(...)`), get a `file_id`, and reference it in many requests instead of re-sending bytes.

## 6. Prompt caching: pay ~10% for repeated input

If many requests start with the same big content (a long system prompt, a manual, a codebase, tool definitions), cache it.

```python
MANUAL = open("product-manual.txt").read()     # e.g. 50,000 tokens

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

- First call **writes** the cache (slightly more than normal price); later calls within the cache lifetime (5 minutes by default, refreshed on each use; a 1-hour option exists) **read** it at ~10% of the input price and respond faster.
- The cache matches an **exact prefix**: order is `tools` → `system` → `messages`. Keep stable content first; put changing things (dates, user question) after the cached part.
- Simplest option: `cache_control={"type": "ephemeral"}` at the top level of the request caches automatically.
- Verify: `usage.cache_read_input_tokens` should be > 0 on repeat calls.

## 7. Message Batches: 50% off for non-urgent work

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

Most batches finish within an hour (max 24h). Results can come back **in any order**: match by `custom_id`.

## 8. Thinking and effort

Current models think before answering. You control *how much* with `effort`, and whether you see a summary of the thinking:

```python
response = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=16000,
    thinking={"type": "adaptive", "display": "summarized"},   # show a summary of the reasoning
    output_config={"effort": "high"},
    messages=[{"role": "user", "content": "Design a backup strategy for 3 PostgreSQL servers with RPO 15 min."}],
)
for block in response.content:
    if block.type == "thinking":
        print("[thinking summary]", block.thinking)
    elif block.type == "text":
        print(block.text)
```

Thinking tokens are billed as output tokens. Use `low` effort for simple tasks, `high` or above for hard ones.

## 9. Long conversations

- **Compaction (beta):** the API can automatically summarize old context in very long conversations.
- **Context editing (beta):** automatically clear old tool results.
- Or do it yourself: summarize the history every N turns and start a new message list with the summary.

## 10. Production checklist

| Area | Do this |
|---|---|
| Reliability | Use SDK retries (on by default), set timeouts, handle `refusal` and `max_tokens` stop reasons |
| Cost | Caching, batches, right model, `effort`, concise output instructions, log `usage` |
| Quality | Build a small **evaluation set** (20–100 real examples with expected answers) and re-run it whenever you change prompts or models |
| Safety | Validate tool inputs, confirm destructive actions, treat external content as untrusted (prompt injection) |
| Security | Keys in a secret manager, backend-only calls, per-user rate limiting |
| Observability | Log request IDs, latency, tokens, stop reasons; alert on error spikes |

---

## 🛠 Hands-on

1. Make the chat bot from Module 13 stream its answers.
2. Run `tools_demo.py`, then add a tool of your own (e.g. `get_disk_usage` that runs `df -h` / `Get-PSDrive`).
3. Build an invoice extractor with structured output that processes a folder of text invoices into a CSV.
4. Ask questions about a PDF with citations enabled.
5. Add prompt caching to a "chat with the manual" script and confirm `cache_read_input_tokens > 0`.
6. Run a batch of 20 classification requests with Haiku and compare the cost to normal calls.

## ✅ Checkpoint

- [ ] I can stream responses.
- [ ] I can write a tool-use loop and handle tool errors.
- [ ] I can get guaranteed JSON with a schema.
- [ ] I can send images and PDFs, with citations.
- [ ] I can use caching and batches and verify the savings.

**Next:** [Module 15: Building agents on Linux and Windows](15-building-agents.md)
