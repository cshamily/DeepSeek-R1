# Platform API (OpenAI-compatible)

DeepSeek Platform exposes an OpenAI-compatible API. Use standard OpenAI SDKs/clients by pointing them to the DeepSeek base URL and providing your DeepSeek API key.

- Base URL: set via environment or client option (e.g., `DEEPSEEK_BASE_URL`). The platform commonly uses a `/v1` prefix. Refer to your account dashboard for the exact URL.
- Authentication: `Authorization: Bearer <DEEPSEEK_API_KEY>`
- Compatibility: Chat Completions (`/v1/chat/completions`), (optionally) Completions (`/v1/completions`), and streaming.

## Quick start

Set your credentials:

```bash
export DEEPSEEK_API_KEY="YOUR_KEY_HERE"
# Optional; if omitted, use your SDK's default
export DEEPSEEK_BASE_URL="https://api.deepseek.com/v1"
```

### Python (chat completions)

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["DEEPSEEK_API_KEY"],
    base_url=os.environ.get("DEEPSEEK_BASE_URL", "https://api.deepseek.com/v1"),
)

response = client.chat.completions.create(
    model="deepseek-r1",
    messages=[
        {"role": "user", "content": "Please reason step by step and put your final answer within \\boxed{}: What is 13*17?"}
    ],
    temperature=0.6,
    top_p=0.95,
)
print(response.choices[0].message.content)
```

### Python (streaming)

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["DEEPSEEK_API_KEY"],
    base_url=os.environ.get("DEEPSEEK_BASE_URL", "https://api.deepseek.com/v1"),
)

with client.chat.completions.stream(
    model="deepseek-r1",
    messages=[{"role": "user", "content": "<think>\nSolve 129 + 348 carefully\n"}],
    temperature=0.6,
    top_p=0.95,
) as stream:
    for event in stream:
        if event.type == "response.delta":
            print(event.delta, end="", flush=True)
```

### JavaScript/TypeScript (chat completions)

```ts
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: process.env.DEEPSEEK_API_KEY,
  baseURL: process.env.DEEPSEEK_BASE_URL || "https://api.deepseek.com/v1",
});

const resp = await client.chat.completions.create({
  model: "deepseek-r1",
  messages: [
    { role: "user", content: "Please reason step by step and put your final answer within \\boxed{}: 23*47?" },
  ],
  temperature: 0.6,
  top_p: 0.95,
});
console.log(resp.choices[0].message?.content);
```

### JavaScript/TypeScript (streaming)

```ts
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: process.env.DEEPSEEK_API_KEY!,
  baseURL: process.env.DEEPSEEK_BASE_URL || "https://api.deepseek.com/v1",
});

const stream = await client.chat.completions.create({
  model: "deepseek-r1",
  stream: true,
  messages: [{ role: "user", content: "<think>\nCompute 58*73." }],
  temperature: 0.6,
  top_p: 0.95,
});

for await (const chunk of stream) {
  const delta = chunk.choices?.[0]?.delta?.content;
  if (delta) process.stdout.write(delta);
}
```

### curl

```bash
curl -sS \
  -H "Authorization: Bearer $DEEPSEEK_API_KEY" \
  -H "Content-Type: application/json" \
  ${DEEPSEEK_BASE_URL:-https://api.deepseek.com/v1}/chat/completions \
  -d '{
    "model": "deepseek-r1",
    "messages": [{"role":"user","content":"<think>\nWhat is 19*31? Put the final numeric answer in \\boxed{}."}],
    "temperature": 0.6,
    "top_p": 0.95
  }'
```

## Request schema (Chat Completions)

- `model` (string): e.g., `deepseek-r1`, or a distill model name
- `messages` (array): role/content pairs
- `temperature` (number): recommended 0.5–0.7 (0.6 default recommended)
- `top_p` (number): commonly 0.95
- `stream` (boolean): enable server-sent events
- `tools` (optional): OpenAI function-calling compatible schema
- `tool_choice` (optional)

Example with tool-calling:

```json
{
  "model": "deepseek-r1",
  "messages": [
    { "role": "user", "content": "What is the weather in Boston?" }
  ],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "Get current weather by city name",
        "parameters": {
          "type": "object",
          "properties": {
            "city": { "type": "string" }
          },
          "required": ["city"]
        }
      }
    }
  ]
}
```

## Response schema (Chat Completions)

OpenAI-compatible. Tool calls appear under `choices[].message.tool_calls` and streaming appears as deltas.

## Best practices

- Prefer `temperature` in [0.5, 0.7], `top_p`≈0.95
- Put instructions in the user message. Avoid system prompts for R1 series
- For math, add: “Please reason step by step, and put your final answer within \\boxed{}.”
- To ensure thinking is engaged, consider starting the user content with `<think>\n`