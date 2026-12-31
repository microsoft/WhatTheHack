# Output Constraints — Cheat Sheet

An output constraint tells a model what form or level of detail you need. It can make a response easier to check or use, but it does not guarantee correctness or lower usage.

| Goal | Add to your prompt | Effect |
|---|---|---|
| Answer only | "Answer with only the number/value, nothing else." | Requests no restated reasoning or preamble |
| Code only | "Output only the code. No explanation, no markdown fences." | Requests code without surrounding explanation |
| Cap verbosity | "Explain in 50 words or fewer." | Requests a shorter answer |
| Structured output | "Respond as JSON matching: `{ \"result\": number }`" | Requests a format that is easy to parse |
| No restatement | "Do not repeat the question or summarize the task." | Requests no echo of the input |
| Bounded list | "List at most 3 items." | Requests a limited list |

## Why it matters

An output constraint can reduce unnecessary narration when you already know the format you need. It does not guarantee correctness or lower usage.

## Try it

Take a verbose task on the lower-cost model and re-run it with an output constraint appended:

```
Write a Python function that checks whether a string is a palindrome.
Output only the code. No explanation, no markdown fences.
```

Compare the responses and, if visible, their usage. Do not treat a shorter answer as proof of lower cost.

> Notes:
> - An already terse response may leave little room for an output constraint to make a difference.
> - Constraints do **not** fix a wrong answer; validate correctness regardless of output shape.
