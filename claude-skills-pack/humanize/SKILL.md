---
name: humanize
description: "Rewrite text in a natural, plain human voice while keeping meaning and facts. Use when the user says humanize, rewrite naturally or make it sound less robotic."
argument-hint: "[text or file path]"
---

Rewrite the following so it sounds like a thoughtful person wrote it: $ARGUMENTS
(If the argument is a file path, read the file first.)

Rules:
- Keep every fact, number, name, citation and the overall meaning. Never invent details or sources.
- Prefer short, direct sentences; vary sentence length naturally.
- Remove filler, stock phrases and over-polished transitions (for example 'moreover', 'in today's fast-paced world', 'it is important to note').
- Use concrete words instead of vague ones. Keep the author's own voice, vocabulary level and spelling variety (British or American) as in the original.
- Do not add errors on purpose.

Output: the rewritten text first, then a short list of the main changes you made.
Remind the user, in one line, to follow their institution's or publisher's rules on disclosing AI assistance.
