# Challenge 03 - Model Selection & Output Constraints - Coach's Guide

[< Previous Solution](./Solution-02.md) - **[Home](./README.md)** - [Next Solution >](./Solution-04.md)

## Notes & Guidance

This challenge teaches one durable idea: *lower cost per request is not lower cost per result.* Students run the same prompt on a lower-cost model and a premium model across a quick task and an open-ended pickleball-club planning task. Students use observable checks rather than numeric quality scores; there is no predetermined winning model.

### The core mechanic

For the quick task, the correct order is `1.2.0, 1.9.0, 1.9.5, 1.10.0, 1.11.0`. The constrained comma-separated format is part of the check. Ask students to use separate new chats, preserve the same mode and context, and avoid retries.

For the planning task, each model receives the same initial prompt. If it asks clarifying questions and waits, the student supplies the shared club brief; if it has already drafted a plan, the student supplies that same brief once and asks for an update. The student then checks for required booking features, excluded scope, five risks including a concrete booking conflict, implementation steps, and a way to test that conflict. Do not prescribe which model should ask more questions or produce the better plan.

Use the checklist to prompt discussion about requirement coverage and follow-up effort. Treat separate model responses as observations, not a benchmark. Students should report usage or cost only when the interface exposes it, in the displayed unit; otherwise, **not visible** is the correct entry. A displayed rate or multiplier is not measured consumption.

## Expected Time

~45 minutes:
- 10 min: Part 1 (version sort) on both models
- 20 min: Part 2 (pickleball plan) on both models
- 15 min: Compare and discuss results

## Success Criteria Validation

Students should produce a completed comparison of both tasks and explain an observed trade-off. Usage may be **not visible**; do not infer cost from answer length.

## Common Blockers

- **Students retry a model until the answer improves.** Remind them to record the first result and use the same brief for both plans.
- **Organization exposes only one model tier.** Ask the coach to demonstrate a second available model if possible, or record the limitation.
- **Token counts not visible.** Record **not visible** rather than estimating usage from response length.

## Hints to Share

- Lower cost per request is not lower cost per result.
- Match the model to the task and compare results against the requirements.
- Output constraints can help specify the desired response, but they do not guarantee correctness.

## Advanced Challenges

Copilot Fusion is an optional advanced exercise in the student guide, not a required third comparison. If students try it, they reuse the same pickleball prompt, brief, and checks. Record model, effort, and usage only when visible; do not claim a quality or cost advantage from a single attempt. If it is unavailable, continue with the core challenge.

**Coach hint:** [Fusion's workflow patterns](https://docs.github.com/en/copilot/concepts/models/copilot-fusion#workflow-patterns) include single-model, cascade, and critique. Fusion Standard uses one model; higher effort levels can use additional models for review, depending on the task.
