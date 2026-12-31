# Challenge 03 — Model Selection — Resources

This folder contains resources for Challenge 03. There is **no codebase to run** — the challenge is about sending the same prompts to two different models and comparing what comes back. The student challenge guide is the source of truth for the required comparisons and optional Fusion exercise.

## What's here

| File | Purpose |
|---|---|
| `prompts.md` | Prompts and shared pickleball-club brief used in the challenge |
| `measurements-template.md` | Optional worksheet for recording observable results |
| `output-constraints.md` | Examples of concise output instructions |

Record usage only when the interface exposes it, in the unit shown. Otherwise, use **not visible**; do not infer usage from a model rate, response length, or number of prompts.

## How to run it (VS Code + GitHub Copilot Chat)

- Open GitHub Copilot Chat in VS Code. Start a **new conversation for every model/prompt pair**.
- Use the **model picker** to select a lower-cost model available to your organization.
- Paste the prompt from `prompts.md` and record the answer and usage if visible.
- Start another **new conversation**, select a premium model, and run the **same** prompt. Keep the chat mode and starting context the same.
- Repeat for both tasks and fill in `measurements-template.md`. Follow the student guide for the shared pickleball brief and optional Fusion exercise.
