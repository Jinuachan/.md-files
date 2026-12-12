---
name: summarize-changes
description: "Summarise uncommitted changes in plain language with risks. Use when the user asks what changed."
---

Uncommitted changes:
!`git diff HEAD`

Summarise the changes above:
1. Three-line overview.
2. Changes grouped by purpose (feature, fix, cleanup), naming the files.
3. Anything risky, incomplete or missing tests.
Keep it under 250 words.
