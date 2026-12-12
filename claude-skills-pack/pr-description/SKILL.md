---
name: pr-description
description: "Draft a clear pull request title and description from the branch changes. Use when the user wants a PR description."
argument-hint: "[base branch, default main]"
---

Draft a pull request description. Base branch: $ARGUMENTS (use main if blank).

Run `git log <base>..HEAD --oneline` and `git diff <base>...HEAD --stat` yourself, and read key diffs as needed.
Output:
- Title (under 70 characters)
- Summary (2-4 sentences)
- Changes (bullet list)
- How to test (numbered steps)
- Risks or notes for reviewers
Do not create the pull request.
