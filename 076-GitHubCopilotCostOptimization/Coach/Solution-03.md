# Challenge 03 - Model Selection & Output Constraints - Coach's Guide

[< Previous Solution](./Solution-02.md) - **[Home](./README.md)** - [Next Solution >](./Solution-04.md)

## Notes & Guidance

The core challenge compares two available models on the same quick version-sort prompt and the same open-ended pickleball-club planning task. Students use observable checks rather than numeric quality scores; there is no predetermined winning model.

For the quick task, the correct order is `1.2.0, 1.9.0, 1.9.5, 1.10.0, 1.11.0`. The constrained comma-separated format is part of the check. Ask students to use separate new chats, preserve the same mode and context, and avoid retries.

For the planning task, each model receives the same initial prompt. If it asks clarifying questions and waits, the student supplies the shared club brief; if it has already drafted a plan, the student supplies that same brief once and asks for an update. The student then checks for required booking features, excluded scope, five risks including a concrete booking conflict, implementation steps, and a way to test that conflict. Do not prescribe which model should ask more questions or produce the better plan.

Use the checklist to prompt discussion about requirement coverage and follow-up effort. Treat separate model responses as observations, not a benchmark. Students should report usage or cost only when the interface exposes it, in the displayed unit; otherwise, **not visible** is the correct entry. A displayed rate or multiplier is not measured consumption.

Copilot Fusion is an optional advanced exercise in the student guide, not a required third comparison. If students try it, they reuse the same pickleball prompt, brief, and checks. Record model, effort, and usage only when visible; do not claim a quality or cost advantage from a single attempt. If it is unavailable, continue with the core challenge.
