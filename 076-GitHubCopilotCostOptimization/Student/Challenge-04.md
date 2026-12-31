# Challenge 04 - Exploring Copilot Tool Usage

[< Previous Challenge](./Challenge-03.md) - **[Home](../README.md)** - [Next Challenge >](./Challenge-05.md)

## Introduction

MCP tools and Skills can add context to agent requests. A tool's name, description, and parameter schema may be made available to the model, even if the tool is never invoked. A session with many unused tools burns credits before you've written a line of code.

In this challenge, you'll measure the real cost of tool sprawl and observe how session hygiene affects your credit spend.

## Description

Use GitHub Copilot to find the `build` and `test` script values in the root `package.json` of the `microsoft/TypeScript` repository at [the pinned revision](https://github.com/microsoft/TypeScript/blob/89f33179f4362995cc4a9d523e49493f52127b31/package.json) and report back. If you don't have MCP servers enabled already, try the GitHub MCP server with all its tools. Complete the task with all tools enabled and record your credit spend.

Use this exact prompt:

```text
Inspect only the root package.json in microsoft/TypeScript at commit
89f33179f4362995cc4a9d523e49493f52127b31. Use an available read-only
repository tool to retrieve the file at that exact revision. Report the
scripts.build and scripts.test values exactly as written, with the file path
and revision. Do not run commands, edit files, or guess. If you cannot access
the pinned file with a read-only repository tool, say so.
```

Next, identify which MCP tools and skills were actually used.

Disable the unused tools and skills, repeat the scan, and measure the credit difference. Each unused tool adds token overhead on every agent step because its schema is included in the system prompt.

## Success Criteria

To complete this challenge successfully, you should be able to:

- Show which MCP tools were enabled at the start
- Complete the TypeScript repository scan and generate a report with file paths and dependencies
- Identify which tools were actually invoked by examining VS Code Output panel logs
- Demonstrate measurable credit savings from disabling unused tools on the same scan task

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
