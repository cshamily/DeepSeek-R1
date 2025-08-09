# FAQ

- **Is the API OpenAI-compatible?** Yes. Point your OpenAI SDK to the DeepSeek base URL and use your DeepSeek API key.
- **What base URL should I use?** Check your platform dashboard. A common default is `https://api.deepseek.com/v1`.
- **What temperature should I use?** 0.6 is recommended (range: 0.5–0.7). Use `top_p` around 0.95.
- **Should I use a system prompt?** For R1 series, avoid system prompts; put instructions in the user message.
- **How do I ensure the model engages thinking?** Start content with `<think>\n` when needed.
- **Are Transformers supported?** Direct support is not guaranteed here. Prefer vLLM/SGLang for serving distill checkpoints.
- **How do I run locally?** See `docs/running.md` for vLLM/SGLang commands and notes.
- **Where are full model cards?** On Hugging Face under the DeepSeek organization for each model listed in `docs/models.md`.