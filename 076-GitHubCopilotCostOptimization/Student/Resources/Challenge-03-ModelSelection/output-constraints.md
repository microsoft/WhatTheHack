# Output Constraints — Examples

An output constraint tells a model what form or level of detail you need. It can make a response easier to check or use, but it does not guarantee correctness or lower usage.

| Goal | Example instruction |
|---|---|
| Answer only | "Answer with only the requested value." |
| Code only | "Output only the code. No explanation or markdown fences." |
| Limit detail | "Explain in 50 words or fewer." |
| Structured output | "Respond as JSON matching: `{ \"result\": number }`." |
| Avoid repetition | "Do not repeat the question or summarize the task." |
| Bound a list | "List at most 3 items." |

For example, a comma-separated answer instruction makes the version-sort result easier to compare with its answer key. If you compare usage, use only information the interface actually reports; do not treat a shorter answer as proof of lower cost.
