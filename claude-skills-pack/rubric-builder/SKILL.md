---
name: rubric-builder
description: "Build a clear grading rubric with criteria, levels and marks. Use when a teacher wants to grade an assignment, project or presentation fairly."
argument-hint: "[assignment] [total marks]"
---

Build a rubric for: $ARGUMENTS
Default to 20 total marks if none is given.

Output a table with 4-6 criteria as rows and four performance levels as columns (Excellent, Good, Satisfactory, Needs improvement).
- Give marks for each level so that the total matches.
- Describe each cell in observable terms, not vague words like 'good'.
- Add a short 'how to use this rubric' note and a student-friendly version (one line per criterion).
