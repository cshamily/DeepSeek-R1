# Usage Recommendations

For best results with DeepSeek-R1 series (including benchmarking):

1. Use temperature in [0.5, 0.7]. 0.6 is recommended to avoid endless repetition or incoherence.
2. Avoid system prompts. Put all instructions in the user prompt.
3. For math questions, add: “Please reason step by step, and put your final answer within \\boxed{}.”
4. Average results over multiple runs when evaluating.

Additional observation:
- Some queries may bypass the thinking pattern. To ensure thorough reasoning, start the user content with `<think>\n`.

Example user message content:

```text
<think>
Solve the integral of x^2 from 0 to 3 and put the final answer in \boxed{}.
```

Tuning tips:
- Prefer `top_p ~ 0.95` with the recommended temperature range.
- Keep prompts concise and unambiguous; avoid contradictory instructions.
- For tool-calling, provide clear JSON schemas and deterministic tooling behavior.