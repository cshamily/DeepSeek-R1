# Run Locally

DeepSeek-R1-Distill models can be served similarly to their base families (Qwen/Llama). Two popular options are vLLM and SGLang.

## vLLM

```bash
vllm serve deepseek-ai/DeepSeek-R1-Distill-Qwen-32B \
  --tensor-parallel-size 2 \
  --max-model-len 32768 \
  --enforce-eager
```

Tips:
- Choose `--tensor-parallel-size` according to your GPUs
- Set `--max-model-len` based on your memory budget and target context length

## SGLang

```bash
python3 -m sglang.launch_server \
  --model deepseek-ai/DeepSeek-R1-Distill-Qwen-32B \
  --trust-remote-code \
  --tp 2
```

General notes:
- Ensure you have enough GPU memory. 32B and 70B models require multi-GPU or CPU offloading.
- Use recent CUDA, drivers, and versions of vLLM/SGLang.
- For client access, point your SDK to the server URL (e.g., vLLM’s OpenAI-compatible endpoint).