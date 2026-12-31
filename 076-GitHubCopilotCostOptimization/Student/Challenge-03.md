# Challenge 03 - Model Selection & Output Constraints

[< Previous Challenge](./Challenge-02.md) - **[Home](../README.md)** - [Next Challenge >](./Challenge-04.md)

## Introduction

Not every task needs the most powerful model. A lower-cost model may handle a simple task well, while a more demanding task may benefit from a different model. Extra prompts and rework also affect the total cost of getting a useful result.

In this challenge, you will compare two models on a quick task and an open-ended pickleball app task. You can optionally repeat the open-ended task using **GitHub Copilot Fusion**, which selects models automatically.

> **Key Concept:** Lower cost per request is not the same as lower cost per *result*. Neither a higher price nor automatic model selection guarantees a better answer.

## Description

### Before you start

- Open GitHub Copilot Chat and find the **model picker**, where you choose which model answers your prompt.
- Choose a **lower-cost model** and a **premium (higher-cost) model** available to your organization.
- Use a **new chat for each attempt**, with the same chat mode and no extra file attachments, so earlier answers do not influence later ones. Use a mode that answers in chat without editing your project.

Record only short answers in the tables below. Use actual usage or cost information if your environment exposes it. For organizations and enterprises on usage-based billing, usage is measured in **AI credits**, based on model rates and tokens consumed. If your environment reports premium requests instead, record that unit without converting it to credits.

> **Keep it quick:** Do not search logs for token counts. If per-attempt usage is unavailable, write **not visible**. A displayed rate or multiplier is a pricing reference, not measured consumption. Do not infer cost from answer length or prompt count alone.

---

## Part 1 — Quick Model Comparison

Can both models complete a simple, checkable task?

In two separate new chats, send the prompt below **once**: use the lower-cost model in one chat and the premium model in the other. Compare both responses with the answer key and fill in the table. Do not retry either prompt.

```
Sort these software version numbers from oldest to newest and list them in
order separated by commas: 1.9.0, 1.10.0, 1.2.0, 1.11.0, 1.9.5
```

✅ Correct answer: `1.2.0, 1.9.0, 1.9.5, 1.10.0, 1.11.0`

### Record

| Check | Lower-cost model: ___ | Premium model: ___ |
|---|---|---|
| Correct order? (yes/no) | | |
| Comma-separated list only, as requested? (yes/no) | | |
| Usage/cost | | |

### What to notice

If both answers are correct and follow the requested format, the higher-priced model did not add an observable benefit on this attempt. If the results differ, record what happened rather than trying to make one model win. The request for a list also illustrates an **output constraint**: asking only for the output you need.

---

## Part 2 — Open-Ended Model Comparison

Most real work has no answer key. Here, you will compare how the models handle missing requirements and produce a useful implementation plan. **There is not necessarily one correct solution.**

- In a new chat with the lower-cost model, send this prompt:

```
I want to build a pickleball app. Produce an implementation plan.
First, ask me any clarifying questions you need. Then identify the
top 5 risks or hidden complexities that could derail this project,
and highlight them in the plan.
```

- If the model asks questions and waits, reply with the brief below. If it already produced a plan, send the same brief once and ask it to update the plan. Use this identical reply for both models:

```
The app is for members of one local pickleball club to book courts.
Members sign in, view available time slots, book one court at a time,
and cancel their own bookings. A club admin manages courts and opening
hours. No payments, rankings, or matchmaking in the first version.
Use these requirements to produce the plan and highlight the top 5 risks.
```

- Repeat with the **premium model** in a new chat, using the exact same prompt and brief.

- Compare the plans using the table below. Stop after the shared brief; do not keep prompting for a better answer.

### Record

Use **yes/no** for the checks. For requirement coverage, list any missing items instead of assigning a score.

| Observable check | Lower-cost model: ___ | Premium model: ___ |
|---|---|---|
| Asked clarifying questions before proposing a plan? | | |
| Covers sign-in, availability, booking, own-booking cancellation, and admin court/hours management? (yes, or list gaps) | | |
| Keeps payments, rankings, and matchmaking out of the first version? | | |
| Identifies five risks? | | |
| Names a concrete court-booking risk? (quote one, or "none") | | |
| Gives implementation steps and a way to test booking conflicts? | | |
| Additional prompts sent after the first prompt? (count the shared brief) | | |
| Usage/cost and unit, if visible; otherwise "not visible" | | |

> **Planning, not coding:** You are comparing implementation plans, not building the app. Code functionality is **not tested** in this exercise; generated code is not evidence that the app works.

### What to notice

A concrete risk names a failure that could happen in this app, such as two members booking the same court and time slot. "Scope creep" alone does not explain an app-specific failure. Different plans can satisfy the same requirements: use the checks, not response length or confident wording, to compare them.

The cost trade-off is whether the result meets your needs with less follow-up and rework. Do not assume the premium model will win, and do not claim a cost saving if usage is not visible.

---

## Success Criteria

To complete this challenge successfully, you should be able to:

- Run the same simple prompt with two models and check the answers against the answer key
- Compare both pickleball plans against the same requirements using the checklist, without numerical quality scores
- Record visible usage in its reported unit, or explicitly mark it as not visible
- Explain one observed trade-off between requirement coverage, follow-up effort, and cost, noting where cost could not be measured

## Learning Resources

- [Supported AI Models in GitHub Copilot](https://docs.github.com/en/copilot/reference/ai-models/supported-models)
- [About GitHub Copilot Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion)
- [Models and Pricing for GitHub Copilot](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing)
- [GitHub Copilot Usage-Based Billing](https://docs.github.com/en/copilot/concepts/billing-and-usage/organizations-and-enterprises/billing)

## Tips

- Keep the prompt, chat mode, and starting context the same across attempts.
- Compare results against requirements, not model reputation or answer length.
- Output constraints such as "list only" help communicate what you need; they do not guarantee correctness.
- Count follow-up prompts as effort, not as a substitute for measured cost.
- The best choice meets your quality needs at an acceptable total cost and effort. Fusion can automate model selection, but you still validate the result.

## Reflection Questions

- Did the higher-priced model provide an observable benefit on either task? Point to one checklist result.
- If you tried Fusion, did it change the result or mainly remove the need to choose a model? What could you verify about its usage?

## Advanced Challenges (Optional)

You have seen how choosing different models can affect results. New models are released constantly, so it can be hard to know which model to select. **Copilot Fusion** can help when you are unsure by selecting a model for the task. Try the same pickleball planning task and compare Fusion's result with your hand-picked model results.

- In a new chat, repeat the exact Part 2 prompt and shared brief using the same chat mode and starting context. Select Fusion Standard if it is available.
- Compare its plan with the two hand-picked attempts using the same checks. If the interface shows which model Fusion selected or its effort level, record it; record usage only if visible, otherwise write **not visible**.
- Note your observations and explore what else Fusion can do.
