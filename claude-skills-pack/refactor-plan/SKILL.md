---
name: refactor-plan
description: "Plan a safe, incremental refactor without editing code. Use when the user wants to restructure or clean up code."
argument-hint: "[file or module]"
---

Plan a refactor of: $ARGUMENTS

Read the code first. Do not edit anything. Produce:
1. What is wrong today (duplication, long functions, tight coupling), with examples.
2. The target structure in a short description.
3. A numbered list of small steps, each leaving the code working.
4. Tests to add or run before and after each step.
5. Risks and how to roll back.
Ask for approval before making any change.
