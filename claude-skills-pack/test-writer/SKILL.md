---
name: test-writer
description: "Write clear unit tests for a file or function. Use when the user asks for tests."
argument-hint: "[file or function]"
---

Write tests for: $ARGUMENTS

Steps:
1. Read the code and detect the existing test framework and style in the repo; follow it.
2. List the behaviours to test: normal cases, edge cases, error cases.
3. Write the tests with descriptive names and one clear assertion idea per test.
4. Run the tests and fix failures in the tests (not the code) unless a real bug is found; report real bugs separately.
5. Summarise coverage and what is still untested.
