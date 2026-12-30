# What The Hack - GitHub Copilot Cost Optimization

## Introduction

GitHub Copilot transforms developer productivity, but with usage-based billing (UBB), every token counts. This What The Hack teaches engineering teams how to maximize code quality while minimizing AI credit spend through smart engineering practices.

You'll learn to control the three cost levers: what enters the context (instructions, attachments, available tools), what the model produces (model selection, output constraints), and how efficiently you use the session (deterministic feedback loops and optional observation of prompt-cache information). By the end, you'll understand that most Copilot cost optimization isn't about restricting usage, it's about engineering better inputs and workflows that help the agent succeed faster.

## Learning Objectives

In this hack, you will learn practical techniques to optimize GitHub Copilot usage costs:

- Reduce persistent instruction overhead through scoped, path-specific configuration files
- Choose appropriate models and apply output constraints to control generation costs
- Use available read-only repository tools and observe prompt-cache information when visible
- Leverage deterministic feedback loops (tests, linters, type checks) as token controls
- Measure and compare credit spend across different coding workflows

## Challenges

- Challenge 00: **[Prerequisites and Baseline](Student/Challenge-00.md)**
   - Set up the hack environment
- Challenge 01: **[Spec-Driven Development](Student/Challenge-01.md)**
   - Demonstrate that deterministic controls (tests, specs) reduce trial-and-error token burn
- Challenge 02: **[Context Engineering](Student/Challenge-02.md)**
   - Audit and restructure global instructions into scoped files, and replace broad references with pinned attachments
- Challenge 03: **[Model Selection & Output Constraints](Student/Challenge-03.md)**
   - Compare model responses on a checkable task and an open-ended planning task
- Challenge 04: **[Session Configuration (Tools + Cache)](Student/Challenge-04.md)**
   - Verify a read-only repository lookup and optionally observe visible cache information
- Challenge 05: **[Token Golf Competition](Student/Challenge-05.md)**
   - Complete a coding task with the lowest credit spend while meeting all acceptance criteria

## Prerequisites

- GitHub Copilot subscription
- GitHub Copilot Fundamentals
- Visual Studio Code OR IDE of choice with GitHub Copilot extension installed


## Contributors

- [Andy Huang](https://github.com/whowong)
- [Andressa Siqueira](https://github.com/AndressaSiqueira)
- [Anastasia Nefedova](https://github.com/ana-codes-1)
- [Anahita Afshari](https://github.com/anahitaafsh)
- [Devanshi Thakar](https://github.com/devanshithakar12)
