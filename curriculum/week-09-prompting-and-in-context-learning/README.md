# Week 9 — Prompting & in-context learning

> **Goal:** by Sunday you can design effective prompts, use in-context (few-shot) learning and chain-of-thought prompting, structure model output reliably, and measure how sensitive results are to prompt wording — treating prompting as an empirical engineering discipline, not incantation.

Weeks 6–8 adapted models by *training*. This week you steer them with *words alone* — no gradient updates. Large instruction-tuned models exhibit **in-context learning**: describe a task, optionally show a few examples in the prompt, and the model performs it, learning the pattern at inference time. This unlocked NLP for people with no labeled data and no GPUs. But prompting is easy to do badly: results swing wildly with wording, models follow instructions in unexpected ways, and a good demo is not a reliable system. You will learn prompting as an **empirical discipline** — write prompts, measure them on a held-out set, and quantify their fragility — and confront prompt injection, the security problem that comes free with treating text as instructions.

## Learning objectives

By the end of this week, you will be able to:

- **Explain** in-context learning and how zero-shot and few-shot prompting differ from fine-tuning.
- **Design** prompts with clear instructions, few-shot examples, and reliable output structure.
- **Apply** chain-of-thought prompting and explain when step-by-step reasoning helps.
- **Measure** prompt sensitivity and evaluate prompts on a held-out set rather than by vibes.
- **Identify** prompt-injection risks and the security implications of prompt-driven systems.

## Prerequisites

- The previous week's mini-project, committed and working.

## This week

**Lectures**

1. [Lecture 1 — In-context learning: teaching by showing, at inference](lecture-notes/01-in-context-learning.md)
2. [Lecture 2 — Prompt engineering as an empirical discipline](lecture-notes/02-prompt-engineering.md)
3. [Lecture 3 — Chain-of-thought, prompt sensitivity, and prompt injection](lecture-notes/03-cot-sensitivity-injection.md)

**Exercises**

1. [Exercise 1 — Zero-shot vs few-shot on a held-out set](exercises/exercise-01-zero-vs-few-shot.md)
2. [Exercise 2 — Reliable structured output](exercises/exercise-02-structured-output.md)
3. [Exercise 3 — Chain-of-thought on a reasoning task](exercises/exercise-03-chain-of-thought.md)

**Challenges**

1. [Challenge 1 — Quantify prompt fragility](challenges/challenge-01-prompt-sensitivity.md)
2. [Challenge 2 — Break your own prompt with injection](challenges/challenge-02-prompt-injection.md)

**Then:** the [mini-project](mini-project/) is the week's real build. Finish it before Week 10.

## Deliverable

A notebook that solves a task with zero-shot, few-shot, and chain-of-thought prompting on a small instruction-tuned model, evaluates each prompt on a held-out set with a real metric, and includes a prompt-sensitivity study plus a documented prompt-injection example.

See also: [homework](homework.md) · [quiz](quiz.md) · [resources](resources.md).
