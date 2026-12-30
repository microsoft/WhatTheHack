# Challenge 04 - Session Configuration (Tools + Cache) - Coach's Guide

[< Previous Solution](./Solution-03.md) - **[Home](./README.md)** - [Next Solution >](./Solution-05.md)

## Notes & Guidance

The core exercise is a narrow, read-only lookup: inspect the root `package.json` in `microsoft/TypeScript` at commit `89f33179f4362995cc4a9d523e49493f52127b31`, and report `scripts.build` and `scripts.test` with the exact file path and revision. The expected values are `hereby build` and `hereby test`. Verify them against the pinned file; students should not run either command or edit the repository.

The supplied Codespaces setup installs VS Code and Copilot extensions but does not configure an MCP server. Do not require students to install a server or change shared settings. If their environment already offers a read-only repository tool, have them use it. When per-chat tool selection is available, a controlled comparison may vary only repository-reading access: keep the prompt, model, mode, reasoning settings, starting context, and revision identical. If it cannot be isolated safely, one read-only attempt is sufficient and the comparison should be marked unavailable. A facilitator can demonstrate the tool lookup when no student environment has one.

Coach students to verify the exact repository, path, and commit instead of trusting an unsupported answer. The exercise does not promise that usage or tool-call details will be visible. Record usage in the interface's unit only when shown; otherwise accept **not visible**. Do not infer tool use from a correct answer, output length, or model rate, and do not claim that a tool configuration saved credits.

Cache observation is optional and appears under **Advanced Challenges (Optional)** in the student guide. Prompt caching is not specific to repository tools. Only discuss cache fields already exposed by the environment; **not visible** or **inconclusive** is an acceptable outcome. Do not ask students to alter shared settings, force cache invalidation, or demonstrate a cache hit or savings.
