# Challenge 03 - Model Selection & Output Constraints - Coach's Guide

[< Previous Solution](./Solution-02.md) - **[Home](./README.md)** - [Next Solution >](./Solution-04.md)

## Notes & Guidance

This challenge teaches one durable idea: *lower cost per request is not lower cost per result.* Students run the same prompt on a **lower-cost model** and a **premium model** across a quick task and an open-ended pickleball-club planning task. Compare the outcome and, when visible, usage across both attempts. There is no predetermined winning model.

> **Terminology:** the student guide uses **lower-cost model** and **premium (higher-cost) model** for the pair available to the organization. Model availability and billing depend on the plan and environment. Avoid assuming that a specific model is included or has a particular rate.

### The core mechanic

| | Quick task (version sort) | Open-ended task (pickleball plan) |
|---|---|---|
| Lower-cost model | Check the order and format | Check the plan against the shared requirements |
| Premium model | Check the order and format | Check the plan against the same requirements |
| **Lesson** | Compare whether either model added an observable benefit | Compare requirement coverage, follow-up effort, and visible usage |

For the quick task, the correct order is `1.2.0, 1.9.0, 1.9.5, 1.10.0, 1.11.0`. The constrained comma-separated format is part of the check.

For the planning task, each model receives the same initial prompt. If it asks clarifying questions and waits, the student supplies the shared club brief; if it has already drafted a plan, the student supplies that same brief once and asks for an update. The student then checks for required booking features, excluded scope, five risks including a concrete booking conflict, implementation steps, and a way to test that conflict. Do not prescribe which model should ask more questions or produce the better plan.

Use the checklist to prompt discussion about requirement coverage and follow-up effort. Treat separate model responses as observations, not a benchmark. Students should report usage or cost only when the interface exposes it, in the displayed unit; otherwise, **not visible** is the correct entry. A displayed rate or multiplier is not measured consumption.

### Why these specific tasks

- **Version sort:** a practical, checkable task with a clear answer and an output constraint. If both models are correct and follow the requested format, discuss whether the higher-priced model added an observable benefit on that attempt.
- **Pickleball plan:** an open-ended task that asks students to compare how the models handle missing requirements, risks, and implementation planning. Different plans can satisfy the same requirements.

### The "no retry" rule, and the cost-of-retries reasoning

Tell students explicitly: do not retry either prompt to improve the measurement. Use separate new chats with the same mode and starting context. For Part 2, both models receive the same brief once, whether they ask questions or draft immediately.

Then have them reason about retries and follow-up effort: extra attempts can add to the total cost of a useful result. If usage is visible, compare it in the unit shown; otherwise, discuss the trade-off without estimating a cost or assuming retries will succeed or fail.

### Applying the lesson to your own tasks

This is where the skill becomes transferable. Discuss how students might choose a model for real tasks from their own work, considering clarity, complexity, and the checks needed to validate a useful result. A model's price alone does not establish which one will work best.

## How students run it

No codebase is needed. Students use the **VS Code Copilot Chat model picker** to select a lower-cost and a premium model, paste the prompts directly from the student guide into separate new chats, and fill in the comparison tables.

> Organizations expose different models. Coach students to pick an available pair; if only one tier is available, demonstrate a second model if possible or record the limitation.

> **Token visibility caveat:** depending on the Copilot surface and organization, per-attempt usage may not be visible. Record **not visible** rather than inferring tokens or cost from response length, a multiplier, or prompt count.

## Expected Time

~45 minutes:
- 10 min: Part 1 (version sort) on both models
- 20 min: Part 2 (pickleball plan) on both models
- 15 min: Compare and discuss results

## Success Criteria Validation

Students should produce a completed comparison of both tasks and explain an observed trade-off between requirement coverage, follow-up effort, and cost. Check the version-sort answer and the pickleball plans against the student checklist. Usage may be **not visible**; do not infer cost from answer length.

## Common Blockers

- **Students retry a model until the answer improves.** Remind them to record the first result and use the same brief for both plans.
- **Organization exposes only one model tier.** Ask the coach to demonstrate a second available model if possible, or record the limitation.
- **Token counts not visible.** Record **not visible** rather than estimating usage from response length.
- **Students expect one model to win.** Compare the observed answers with the checks; do not assume the premium model will produce the better result.
- **Students treat a longer plan as better.** Look for requirement coverage, concrete risks, and a way to test booking conflicts instead.

## Hints to Share

- Lower cost per request is not lower cost per result.
- Match the model to the task and compare results against the requirements.
- Output constraints can help specify the desired response, but they do not guarantee correctness.

## Copilot Fusion

[Copilot Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion) selects models and a workflow pattern for a task. Fusion Standard uses one model per turn; Fusion High and Max can also use cascade or critique patterns that involve additional models. Coaches can discuss this as another approach to model selection and orchestration, without assuming it guarantees a better result or lower cost. The student challenge compares two hand-picked models; it does not require a Fusion exercise.
