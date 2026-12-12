---
name: standup
description: "Create a short daily status update from recent git activity or notes. Use when the user asks for a standup update."
argument-hint: "[optional notes]"
---

Write a standup update. Extra notes from the user: $ARGUMENTS

Run `git log --since=yesterday --oneline` for the current author if inside a git repo.
Format:
- Done: 2-4 bullets
- Doing next: 1-3 bullets
- Blockers: bullets or 'None'
Keep the whole update under 100 words and in plain language.
