# Examples: Python

## Basic chat completion

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["DEEPSEEK_API_KEY"],
    base_url=os.environ.get("DEEPSEEK_BASE_URL", "https://api.deepseek.com/v1"),
)

resp = client.chat.completions.create(
    model="deepseek-r1",
    messages=[{"role": "user", "content": "<think>\nPlease factor x^2 - 5x + 6 and put the final answer in \\boxed{}."}],
    temperature=0.6,
    top_p=0.95,
)
print(resp.choices[0].message.content)
```

## Streaming

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["DEEPSEEK_API_KEY"],
    base_url=os.environ.get("DEEPSEEK_BASE_URL", "https://api.deepseek.com/v1"),
)

with client.chat.completions.stream(
    model="deepseek-r1",
    messages=[{"role": "user", "content": "<think>\nCompute 97*103."}],
    temperature=0.6,
    top_p=0.95,
) as stream:
    for event in stream:
        if event.type == "response.delta":
            print(event.delta, end="", flush=True)
```

## Function calling (tools)

```python
import os, json
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["DEEPSEEK_API_KEY"],
    base_url=os.environ.get("DEEPSEEK_BASE_URL", "https://api.deepseek.com/v1"),
)

tools = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "Get current weather by city name",
            "parameters": {
                "type": "object",
                "properties": {"city": {"type": "string"}},
                "required": ["city"],
            },
        },
    }
]

messages = [{"role": "user", "content": "What's the weather in Boston?"}]

resp = client.chat.completions.create(
    model="deepseek-r1",
    messages=messages,
    tools=tools,
)

msg = resp.choices[0].message
if msg.tool_calls:
    for call in msg.tool_calls:
        if call.function.name == "get_weather":
            args = json.loads(call.function.arguments)
            tool_result = {"temperature_c": 5, "condition": "Rain"}  # your function result
            messages.append(msg)
            messages.append({
                "role": "tool",
                "tool_call_id": call.id,
                "name": "get_weather",
                "content": json.dumps(tool_result),
            })
            followup = client.chat.completions.create(
                model="deepseek-r1", messages=messages, temperature=0.6
            )
            print(followup.choices[0].message.content)
```

## JSON response formatting

```python
from openai import OpenAI
import os

client = OpenAI(
    api_key=os.environ["DEEPSEEK_API_KEY"],
    base_url=os.environ.get("DEEPSEEK_BASE_URL", "https://api.deepseek.com/v1"),
)

schema = {
    "type": "object",
    "properties": {
        "title": {"type": "string"},
        "steps": {"type": "array", "items": {"type": "string"}},
    },
    "required": ["title", "steps"],
}

resp = client.chat.completions.create(
    model="deepseek-r1",
    messages=[{"role": "user", "content": "Return a JSON plan to bake bread."}],
    response_format={"type": "json_schema", "json_schema": {"name": "plan", "schema": schema}},
    temperature=0.6,
)
print(resp.choices[0].message.content)
```

## Error handling

```python
from openai import OpenAI, APIError
import os

client = OpenAI(
    api_key=os.environ["DEEPSEEK_API_KEY"],
    base_url=os.environ.get("DEEPSEEK_BASE_URL", "https://api.deepseek.com/v1"),
)

try:
    client.chat.completions.create(
        model="deepseek-r1",
        messages=[{"role": "user", "content": "Hi"}],
    )
except APIError as e:
    print(f"APIError: {e}")
```