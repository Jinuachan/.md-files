---
name: quiz-maker
description: "Create a quiz with answer key and difficulty mix. Use when a teacher asks for questions, a test or a quiz."
argument-hint: "[topic] [number of questions] [difficulty]"
---

Create a quiz on: $ARGUMENTS
Defaults: 10 questions, mixed difficulty.

Rules:
- Mix question types: multiple choice (4 options, one correct, plausible distractors), short answer, and one application question.
- Tag each question with a Bloom's level (Remember, Understand, Apply, Analyse) and a difficulty (Easy, Medium, Hard).
- Avoid trick questions and 'all of the above'.
- End with an answer key that gives a one-line explanation for each answer.
- Offer to produce a second version (Set B) with different questions at the same difficulty.
