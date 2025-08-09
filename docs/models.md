# Models

Below are the public models mentioned in this repository. Refer to the linked model cards for the most up-to-date specs.

## Core

- DeepSeek-R1-Zero — 671B total / 37B activated, 128K context
  - Download: 🤗 Hugging Face — deepseek-ai/DeepSeek-R1-Zero
- DeepSeek-R1 — 671B total / 37B activated, 128K context
  - Download: 🤗 Hugging Face — deepseek-ai/DeepSeek-R1

These are trained based on DeepSeek-V3-Base. See the DeepSeek-V3 repository for architecture details.

## Distilled Models

- DeepSeek-R1-Distill-Qwen-1.5B (base: Qwen2.5-Math-1.5B)
  - 🤗 deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B
- DeepSeek-R1-Distill-Qwen-7B (base: Qwen2.5-Math-7B)
  - 🤗 deepseek-ai/DeepSeek-R1-Distill-Qwen-7B
- DeepSeek-R1-Distill-Llama-8B (base: Llama-3.1-8B)
  - 🤗 deepseek-ai/DeepSeek-R1-Distill-Llama-8B
- DeepSeek-R1-Distill-Qwen-14B (base: Qwen2.5-14B)
  - 🤗 deepseek-ai/DeepSeek-R1-Distill-Qwen-14B
- DeepSeek-R1-Distill-Qwen-32B (base: Qwen2.5-32B)
  - 🤗 deepseek-ai/DeepSeek-R1-Distill-Qwen-32B
- DeepSeek-R1-Distill-Llama-70B (base: Llama-3.3-70B-Instruct)
  - 🤗 deepseek-ai/DeepSeek-R1-Distill-Llama-70B

Notes:
- Distilled checkpoints use DeepSeek-R1 generated data; configs/tokenizers may be slightly changed. Use the provided settings in model cards.
- Transformers direct support is not claimed here; serving via vLLM/SGLang is recommended.