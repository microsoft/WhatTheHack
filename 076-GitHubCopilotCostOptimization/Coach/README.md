# What The Hack - GitHub Copilot Cost Optimization - Coach Guide

## Introduction

Welcome to the coach's guide for the GitHub Copilot Cost Optimization What The Hack. Here you will find links to specific guidance for coaches for each of the challenges.

This hack teaches teams to maximize code quality while minimizing GitHub Copilot credit spend under usage-based billing (UBB). The focus is on practical engineering techniques: context engineering, model selection, session hygiene, and spec-driven development.

**NOTE:** If you are a Hackathon participant, this is the answer guide. Don't cheat yourself by looking at these during the hack! Go learn something. :)

## Coach's Guides

- Challenge 00: **[Prerequisites and Baseline](./Solution-00.md)**
   - Set up the hack environment
- Challenge 01: **[Spec-Driven Development](./Solution-01.md)**
   - Demonstrate that deterministic controls (tests, specs) reduce trial-and-error token burn
- Challenge 02: **[Context Engineering](./Solution-02.md)**
   - Audit and restructure global instructions into scoped files, and replace broad references with pinned attachments
- Challenge 03: **[Model Selection & Output Constraints](./Solution-03.md)**
   - Compare two models on a checkable task and a shared pickleball-club planning task
- Challenge 04: **[Exploring Copilot Tool Usage](./Solution-04.md)**
   - Verify a pinned, read-only repository lookup; optionally observe cache information when visible
- Challenge 05: **[Token Golf Competition](./Solution-05.md)**
   - Complete a coding task with the lowest credit spend while meeting all acceptance criteria

## Coach Prerequisites

This hack has pre-reqs that a coach is responsible for understanding and/or setting up BEFORE hosting an event. Please review the [What The Hack Hosting Guide](https://aka.ms/wthhost) for information on how to host a hack event.

The guide covers the common preparation steps a coach needs to do before any What The Hack event, including how to properly configure Microsoft Teams.

### Student Resources

This hack uses GitHub Codespaces for all student resources. Students should use their personal GitHub accounts to access Codespaces which will provide a configured VS Code developer environment for them that runs in a browser, hosted in the cloud.

Alternatively, students may download the Student Resources package: [Resources.zip](https://aka.ms/wth/ghcpcostoptimization/resources) and use the DevContainer in it to load the pre-configured developer environment on their local workstation.

The links for the Codespace and Student Resources package are in Challenge 00 of the student guide.

The Codespace (and Student Resources package) contains:

- **Starter codebase** with intentionally sub-optimal GitHub Copilot configuration:
  - Bloated `.github/copilot-instructions.md` (~1500 tokens) for Challenge 02
  - Sample code with opportunities for spec-first vs. trial-and-error comparison
- **Baseline coding task** (baseline-task.md) for Challenge 00
- **Model selection prompts + measurement template** (`Challenge-03-ModelSelection/`) for Challenge 03

Historical coach-only model-selection research assets are in `Solutions/Challenge-03-ModelSelection-Solutions/`; they describe earlier tasks and are not an answer key for current Challenge 03.

Challenge 04 uses an already available read-only repository tool when the environment provides one; the Codespace does not configure an MCP server. Do not require students to install one or change shared settings.

Challenge 05 (Token Golf) requires no starter codebase or spec file—the weather dashboard task and its acceptance criteria are described directly in the student's Challenge 05 guide.

Always refer students to the [What The Hack website](https://aka.ms/wth) for the student guide: [https://aka.ms/wth](https://aka.ms/wth)

**NOTE:** Students should **not** be given a link to the What The Hack repo before or during a hack. The student guide does **NOT** have any links to the Coach's guide or the What The Hack repo on GitHub.

### Additional Coach Prerequisites

**Prepare measurement tools:**

- Check whether token or usage details are visible in the target environment; accept **not visible** when they are not exposed
- Test access to GitHub Copilot usage dashboard

## Azure Requirements

This hack does not require Azure resources. Students can work with GitHub Copilot in Visual Studio Code using a GitHub Codespace or a local workstation.

## Suggested Hack Agenda

This hack can be delivered as a half-day or full-day event:

### Half-Day Format (4 hours)
- Challenge 00: Prerequisites and Baseline (30 minutes)
- Challenge 01: Spec-Driven Development (45 minutes)
- Challenge 02: Context Engineering (45 minutes)
- Challenge 03: Model Selection & Output Constraints (45 minutes)
- Challenge 04: Exploring Copilot Tool Usage (30 minutes)
- Challenge 05: Token Golf Competition (45 minutes)

### Full-Day Format (6-7 hours)
- Challenge 00: Prerequisites and Baseline (45 minutes)
- Challenge 01: Spec-Driven Development (60 minutes)
- Challenge 02: Context Engineering (60 minutes)
- Break (15 minutes)
- Challenge 03: Model Selection & Output Constraints (60 minutes)
- Challenge 04: Exploring Copilot Tool Usage (45 minutes)
- Break (15 minutes)
- Challenge 05: Token Golf Competition (60 minutes)
- Debrief & Winning Strategies (30 minutes)

## Repository Contents

- `./Coach`
  - Coach's Guide and related files
- `./Coach/Solutions`
  - Solution files with example measurements and techniques for each challenge
- `./Student`
  - Student's Challenge Guide
- `./Student/Resources`
  - Starter codebase, baseline task, Token Golf specification (Must be packaged up by the coach and provided to students at start of event)