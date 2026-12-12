---
name: commit-msg
description: "Write a concise conventional commit message from the staged git changes. Use when the user asks for a commit message."
---

Current staged changes:
!`git diff --staged`

Write a commit message for the changes above:
- Subject line in the imperative mood, 50 characters or fewer, with a type prefix such as feat, fix, docs, refactor or test.
- A blank line, then a short body explaining what changed and why (not how), wrapped at 72 characters.
- If nothing is staged, say so and suggest what to stage.
Output only the message in a code block. Do not run git commit.
