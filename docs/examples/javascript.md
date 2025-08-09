# Examples: JavaScript/TypeScript

## Setup

```bash
npm i openai
# or
pnpm add openai
```

Set environment variables:

```bash
export DEEPSEEK_API_KEY="YOUR_KEY"
export DEEPSEEK_BASE_URL="https://api.deepseek.com/v1"
```

## Basic chat completion

```ts
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: process.env.DEEPSEEK_API_KEY!,
  baseURL: process.env.DEEPSEEK_BASE_URL || "https://api.deepseek.com/v1",
});

const resp = await client.chat.completions.create({
  model: "deepseek-r1",
  messages: [{ role: "user", content: "<think>\nExplain transformers in 3 bullets." }],
  temperature: 0.6,
  top_p: 0.95,
});
console.log(resp.choices[0].message?.content);
```

## Streaming

```ts
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: process.env.DEEPSEEK_API_KEY!,
  baseURL: process.env.DEEPSEEK_BASE_URL || "https://api.deepseek.com/v1",
});

const stream = await client.chat.completions.create({
  model: "deepseek-r1",
  stream: true,
  messages: [{ role: "user", content: "<think>\nSummarize the benefits of RL for LLMs." }],
  temperature: 0.6,
});

for await (const chunk of stream) {
  process.stdout.write(chunk.choices?.[0]?.delta?.content || "");
}
```

## Function calling

```ts
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: process.env.DEEPSEEK_API_KEY!,
  baseURL: process.env.DEEPSEEK_BASE_URL || "https://api.deepseek.com/v1",
});

const tools = [
  {
    type: "function",
    function: {
      name: "get_weather",
      description: "Get current weather by city name",
      parameters: {
        type: "object",
        properties: { city: { type: "string" } },
        required: ["city"],
      },
    },
  },
];

const messages: any[] = [{ role: "user", content: "Weather in Paris?" }];

const first = await client.chat.completions.create({
  model: "deepseek-r1",
  messages,
  tools,
});

const choice = first.choices[0];
const msg = choice.message as any;
if (msg.tool_calls?.length) {
  for (const call of msg.tool_calls) {
    if (call.function.name === "get_weather") {
      const args = JSON.parse(call.function.arguments);
      const result = { temperature_c: 10, condition: "Cloudy" }; // your function
      messages.push(msg);
      messages.push({
        role: "tool",
        tool_call_id: call.id,
        name: "get_weather",
        content: JSON.stringify(result),
      });
    }
  }
  const follow = await client.chat.completions.create({ model: "deepseek-r1", messages });
  console.log(follow.choices[0].message?.content);
}
```

## JSON mode

```ts
import OpenAI from "openai";
const client = new OpenAI({ apiKey: process.env.DEEPSEEK_API_KEY!, baseURL: process.env.DEEPSEEK_BASE_URL });

const schema = {
  type: "object",
  properties: { title: { type: "string" }, steps: { type: "array", items: { type: "string" } } },
  required: ["title", "steps"],
};

const resp = await client.chat.completions.create({
  model: "deepseek-r1",
  messages: [{ role: "user", content: "Return a JSON plan to build a birdhouse." }],
  response_format: { type: "json_schema", json_schema: { name: "plan", schema } },
});
console.log(resp.choices[0].message?.content);
```