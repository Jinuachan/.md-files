---
name: scaffold
description: "Plan a new project step by step and create its folder structure. Use when the user wants to start or scaffold a project."
argument-hint: "[project idea]"
---

Scaffold a project for: $ARGUMENTS

Work in this order and do not skip ahead:
1. Restate the goal in one sentence and list any assumptions (language, framework, audience). If something essential is missing, ask at most two questions.
2. Give a numbered, step-by-step build plan in phases (Setup, Core features, Testing, Polish). Each step must be small and checkable.
3. Show the proposed folder tree in a code block with a one-line purpose for each file or folder.
4. Wait for the user to confirm the plan.
5. After confirmation, create the folders and starter files one phase at a time, and tell the user what was created and what comes next.
Keep explanations short and use plain language.
