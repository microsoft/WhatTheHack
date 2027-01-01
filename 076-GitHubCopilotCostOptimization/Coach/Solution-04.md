# Challenge 04 - Exploring Copilot Tool Usage - Coach's Guide

[< Previous Solution](./Solution-03.md) - **[Home](./README.md)** - [Next Solution >](./Solution-05.md)

## Notes & Guidance

This challenge introduces MCP tool overhead and cache reuse through a TypeScript repository lookup.

### Key Concepts to Explain

**MCP Tool Overhead:**
- Tool definitions include a name, description, and parameter schema and may add context to a request
- Tool activity and per-request usage may not be visible; an answer alone does not prove a tool was invoked

**Cache Invalidation:**
- Changes to a cached prompt prefix may affect reuse, but behavior depends on the provider and environment
- Cache data may be unavailable; usage differences alone do not prove a cache miss

### The Scenario

Students use a read-only repository tool, if available, to inspect the root `package.json` in `microsoft/TypeScript` at commit `89f33179f4362995cc4a9d523e49493f52127b31`, and report `scripts.build` and `scripts.test` with the exact file path and revision. The expected values are `hereby build` and `hereby test`. Verify them against the pinned file; students should not run either command or edit the repository.

The supplied Codespaces setup installs VS Code and Copilot extensions but does not configure an MCP server. Do not require students to install a server or change shared settings. If their environment already offers a read-only repository tool, have them use it. When per-chat tool selection is available, a controlled comparison may vary only repository-reading access: keep the prompt, model, mode, reasoning settings, starting context, and revision identical. If it cannot be isolated safely, one read-only attempt is sufficient and the comparison should be marked unavailable. A facilitator can demonstrate the tool lookup when no student environment has one.

### Expected Time

30 minutes for the core lookup and discussion; the cache experiment is optional.

### Common Blockers

**Students Don't See Tool Invocations:**
- Tool calls may not be exposed in the VS Code Output panel or other interface
- If no read-only repository tool is available, record the limitation or offer a demonstration

**Students Can't Measure Credits Accurately:**
- Record usage in the interface's unit only when shown; otherwise accept **not visible**
- Do not infer tool use from a correct answer, output length, or model rate, or claim that a tool configuration saved credits
- GitHub Copilot CLI is useful for exploring tool-related context and usage: [`/context`](https://docs.github.com/en/copilot/concepts/prompting-and-context/context-management#context-usage-using-the-context-command) shows system and MCP tool-definition tokens, and [`/session info`](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/chronicle#viewing-details-of-a-session) shows session credits and tokens. These session totals are not exact costs attributed to individual tools.

### Hints to Share

- "Look for tools that appear during your lookup, if tool activity is visible"
- "For a read-only repository lookup, use a read-only tool and verify the repository, path, and revision"

### Success Criteria Validation

Students should show which repository tools were enabled if visible, report and verify the script values, and document visible activity and usage. Accept an unavailable tool or comparison and **not visible** usage when the environment does not expose them.

### Extension Challenges

The **Break the Cache** exercise is optional. It asks students to propose an action and design an experiment, not follow a prescribed procedure. Prompt caching is not specific to repository tools.

For coaches, [GitHub's cache guidance](https://docs.github.com/en/copilot/tutorials/optimize-ai-usage#4-preserve-the-cache) notes that changing models or enabled tools may invalidate cache reuse. It lists these examples:
- Switching models during a session
- Changing reasoning effort, context size, or enabled tools and MCP servers
- Pausing long enough for the cache to expire

Cache behavior and expiration can vary by model and Copilot surface; none of these examples guarantees an observable cache miss.

Encourage controlled comparisons and changes that do not affect shared settings. Cache metrics may be unavailable or inconclusive; in that case, accept an explanation of how the student would validate their hypothesis. A change in total usage alone does not establish a cache miss, and neither a cache hit nor savings is required.

### Additional Resources for Students

Share after they complete the challenge:

- [Managing Context in GitHub Copilot CLI](https://docs.github.com/en/copilot/concepts/agents/copilot-cli/context-management) - Official docs on context window and compaction
- [MCP Tools Specification](https://modelcontextprotocol.io/specification/2025-06-18/server/tools.md) - Details on what's included in tool schemas
