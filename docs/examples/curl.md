# Examples: curl

## Chat completion

```bash
curl -sS \
  -H "Authorization: Bearer $DEEPSEEK_API_KEY" \
  -H "Content-Type: application/json" \
  ${DEEPSEEK_BASE_URL:-https://api.deepseek.com/v1}/chat/completions \
  -d '{
    "model": "deepseek-r1",
    "messages": [{"role":"user","content":"<think>\nList 3 benefits of curriculum learning."}],
    "temperature": 0.6,
    "top_p": 0.95
  }'
```

## Streaming (Server-Sent Events)

```bash
curl -N -sS \
  -H "Authorization: Bearer $DEEPSEEK_API_KEY" \
  -H "Content-Type: application/json" \
  ${DEEPSEEK_BASE_URL:-https://api.deepseek.com/v1}/chat/completions \
  -d '{
    "model": "deepseek-r1",
    "stream": true,
    "messages": [{"role":"user","content":"<think>\nProvide 5 tips for prompt engineering."}],
    "temperature": 0.6
  }'
```