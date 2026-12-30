# Challenge 04 - Session Configuration (Tools + Cache)

[< Previous Challenge](./Challenge-03.md) - **[Home](../README.md)** - [Next Challenge >](./Challenge-05.md)

## Introduction

Copilot can use repository tools to look up source files. Tool definitions may add context to a request, but a response alone does not show which tools were used or how much usage they consumed. In this challenge, you will verify a small read-only lookup against a pinned source revision and record only what your environment actually exposes.

## Description

Use an already available read-only repository tool, if one is provided in your Copilot environment, to inspect the root `package.json` in [microsoft/TypeScript at the pinned revision](https://github.com/microsoft/TypeScript/blob/89f33179f4362995cc4a9d523e49493f52127b31/package.json). Do not run scripts, edit files, or change shared tool settings. If no repository-reading tool is available, record that limitation; do not install or configure one for this challenge.

Use this exact prompt:

```text
Inspect only the root package.json in microsoft/TypeScript at commit
89f33179f4362995cc4a9d523e49493f52127b31. Use an available read-only
repository tool to retrieve the file at that exact revision. Report the
scripts.build and scripts.test values exactly as written, with the file path
and revision. Do not run commands, edit files, or guess. If you cannot access
the pinned file with a read-only repository tool, say so.
```

If your environment lets you select repository tools per chat without changing shared settings, compare an attempt without repository-reading access with an attempt using one available read-only repository tool. Keep the prompt, model, chat mode, reasoning settings, starting context, and source revision identical; vary only repository-reading access. Otherwise, make one attempt with the tool if it is available and mark the comparison **unavailable**.

### Record

| Observation | Without repository-reading access | With read-only repository tool |
|---|---|---|
| `scripts.build` and `scripts.test` reported, or "unable to verify" | | |
| File path and pinned revision cited? (yes/no) | | |
| Repository tool invocation visible? (yes/no/not visible) | N/A | |
| Usage/cost and unit, if visible; otherwise "not visible" | | |

Validate any reported values against the pinned `package.json` linked above. Tool activity and per-request usage may not be exposed; record **not visible** rather than inferring them from the answer, output length, or displayed model rates.

## Success Criteria

To complete this challenge successfully, you should be able to:

- Verify the reported script values against the root `package.json` at the specified commit, or show that the file could not be accessed
- Demonstrate a read-only repository lookup, or record that no such tool was available
- Show that any comparison kept the prompt and other settings the same, varying only repository-reading access; otherwise mark comparison unavailable
- Record tool activity and usage only when visible, using **not visible** when the interface does not show them

## Learning Resources

- [TypeScript root package.json at the pinned revision](https://github.com/microsoft/TypeScript/blob/89f33179f4362995cc4a9d523e49493f52127b31/package.json)
- [Model Context Protocol Tools Specification](https://modelcontextprotocol.io/specification/2025-06-18/server/tools.md)
- [GitHub Copilot Usage-Based Billing](https://docs.github.com/en/copilot/concepts/billing-and-usage/organizations-and-enterprises/billing)

## Tips

- Confirm the repository, file path, and commit before trusting a result.
- Keep the task read-only; the build and test scripts are values to inspect, not commands to run.
- A displayed model rate is not measured usage, and an answer by itself does not prove a tool was called.

## Advanced Challenges (Optional)

If your environment already exposes prompt-cache details, observe them during a repeated read-only lookup. Prompt caching is not specific to repository tools, and usage differences alone do not prove a cache hit or invalidation.

- Record only cache or usage fields the interface actually shows. **Not visible** or **inconclusive** is a valid result; no cache hit or savings is required.
- Do not alter shared settings, change models, or modify the prompt to force a cache outcome.
