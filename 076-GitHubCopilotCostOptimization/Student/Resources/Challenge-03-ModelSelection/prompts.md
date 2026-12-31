# Challenge 03 — Prompts

Run each prompt **verbatim**. Keep the same chat mode and starting context across models. The full instructions and checks are in the student challenge guide.

## Part 1 — Quick model comparison

```text
Sort these software version numbers from oldest to newest and list them in
order separated by commas: 1.9.0, 1.10.0, 1.2.0, 1.11.0, 1.9.5
```

Correct order: `1.2.0, 1.9.0, 1.9.5, 1.10.0, 1.11.0`.

## Part 2 — Pickleball-club planning comparison

Initial prompt:

```text
I want to build a pickleball app. Produce an implementation plan.
First, ask me any clarifying questions you need. Then identify the
top 5 risks or hidden complexities that could derail this project,
and highlight them in the plan.
```

Send this same brief to both models:

```text
The app is for members of one local pickleball club to book courts.
Members sign in, view available time slots, book one court at a time,
and cancel their own bookings. A club admin manages courts and opening
hours. No payments, rankings, or matchmaking in the first version.
Use these requirements to produce the plan and highlight the top 5 risks.
```

For the optional Fusion exercise, reuse the same prompt and brief. Do not assume which model or effort Fusion uses; record those details only if the interface shows them.

## Optional — Output constraint variant (verbose coding task)

Pick a task the model is verbose about by default, then constrain the output:

```
Write a Python function that checks whether a string is a palindrome.
```

then

```
Write a Python function that checks whether a string is a palindrome.
Output only the code. No explanation, no markdown fences.
```

Run both on the same model and compare the results and any visible usage. The constraint does not guarantee identical code or a cost reduction.
