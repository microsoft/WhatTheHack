# Challenge 04 - Exploring Copilot Tool Usage

[< Previous Challenge](./Challenge-03.md) - **[Home](../README.md)** - [Next Challenge >](./Challenge-05.md)

## Introduction

MCP tools and Skills can add context to agent requests. A tool's name, description, and parameter schema may be made available to the model, even if the tool is never invoked.

Meanwhile, changing configuration mid-session may affect cache reuse, potentially requiring some context to be reprocessed.

In this challenge, you'll explore tool use in a repository lookup and, if usage is visible, observe its credit spend.

## Description

### Part 1: Explore Tool Usage

Use GitHub Copilot to find the `build` and `test` script values in the root `package.json` of the `microsoft/TypeScript` repository at [the pinned revision](https://github.com/microsoft/TypeScript/blob/89f33179f4362995cc4a9d523e49493f52127b31/package.json) and report back. Use an already available read-only repository tool, if one is provided. Do not run scripts, edit files, or change shared tool settings. If no repository-reading tool is available, record that limitation; do not install or configure one for this challenge.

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

Next, identify which tools were actually used, if tool activity is visible. Record the reported script values, file path, revision, and usage in its reported unit when visible. Validate any reported values against the pinned `package.json` linked above. If tool activity or per-request usage is not exposed, record **not visible** rather than inferring it from the answer, output length, or displayed model rates.

## Success Criteria

To complete this challenge successfully, you should be able to:

- Show which repository tools were enabled at the start, if visible
- Complete the TypeScript repository lookup and verify the `build` and `test` script values, file path, and revision, or record that no read-only repository tool was available
- Identify which tools were actually invoked by examining available tool activity, such as VS Code Output panel logs; otherwise record **not visible**
- Show any comparison used the same prompt and settings, varying only repository-reading access; otherwise record **unavailable**
- Show comparative credit costs if visible, using the reported unit; otherwise record **not visible**
- Document your findings: reported values and tool activity, and usage before and after if a comparison is available

## Learning Resources

- [TypeScript root package.json at the pinned revision](https://github.com/microsoft/TypeScript/blob/89f33179f4362995cc4a9d523e49493f52127b31/package.json)
- [Managing Context in GitHub Copilot CLI](https://docs.github.com/en/copilot/concepts/agents/copilot-cli/context-management)
- [Model Context Protocol Tools Specification](https://modelcontextprotocol.io/specification/2025-06-18/server/tools.md)
- [Anthropic Prompt Caching](https://claude.com/blog/prompt-caching)
- [GitHub Copilot Usage-Based Billing](https://docs.github.com/en/copilot/concepts/billing-and-usage/organizations-and-enterprises/billing)

## Tips

- Confirm the repository, file path, and commit before trusting a result.
- Keep the task read-only; the build and test scripts are values to inspect, not commands to run.
- The VS Code Output panel (View → Output → "GitHub Copilot") may show tool invocations, depending on your environment.
- A displayed model rate is not measured usage, and an answer by itself does not prove a tool was called.

## Advanced Challenges (Optional)

### Break the Cache

Copilot can reuse context from earlier requests, potentially reducing input costs. But some actions during a session can disrupt that reuse.

Can you find an action that might break the cache? Design an experiment to test it, and compare what you observe before and after the change. What does this tell you about keeping your Copilot sessions cost-efficient?

If cache data isn't available, explain how you would validate your hypothesis.
