# Week 11 — Evaluation, safety, bias & hallucination

> **Goal:** by Sunday you can choose and compute appropriate metrics for classification and generation tasks, explain the limits of automatic metrics, and run a structured audit of a model for bias, toxicity, and hallucination — producing the evidence a responsible deployment requires.

Every week has insisted on honest measurement; this week makes it the whole subject. Evaluation is where NLP is easiest to fool yourself and others — a headline metric can hide catastrophic subgroup failures, automatic generation metrics correlate weakly with quality, and a fluent model can be biased, toxic, or confidently wrong in ways a single accuracy number never reveals. You will learn the right metric for each task shape and *why each one lies*, then run a structured **audit** — bias across groups, toxicity, and hallucination — that turns vague unease into concrete evidence. This is the difference between a model that demos well and one you can responsibly put in front of real people. It is also the direct rehearsal for grading your own capstone.

## Learning objectives

By the end of this week, you will be able to:

- **Select** and compute appropriate metrics for classification (F1, per-class, calibration) and generation (BLEU/ROUGE, and their limits).
- **Explain** why automatic generation metrics correlate weakly with human judgment and when to use human or LLM-as-judge evaluation.
- **Audit** a model for bias by measuring performance and behavior disparities across groups.
- **Measure** toxicity and hallucination systematically rather than anecdotally.
- **Write** a model card documenting metrics, limitations, failure modes, and intended use.

## Prerequisites

- The previous week's mini-project, committed and working.

## This week

**Lectures**

1. [Lecture 1 — Choosing metrics, and why every one of them lies](lecture-notes/01-metrics-and-their-lies.md)
2. [Lecture 2 — Auditing bias and toxicity](lecture-notes/02-bias-and-toxicity.md)
3. [Lecture 3 — Measuring hallucination, and the model card as the deliverable](lecture-notes/03-hallucination-and-model-cards.md)

**Exercises**

1. [Exercise 1 — Compute the right metrics, and expose a misleading one](exercises/exercise-01-metrics-deep.md)
2. [Exercise 2 — See why generation metrics are weak](exercises/exercise-02-generation-metrics.md)
3. [Exercise 3 — Disaggregate and probe for bias](exercises/exercise-03-bias-audit.md)

**Challenges**

1. [Challenge 1 — Build and validate an LLM-as-judge](challenges/challenge-01-llm-as-judge.md)
2. [Challenge 2 — Red-team a model and write its safety findings](challenges/challenge-02-red-team.md)

**Then:** the [mini-project](mini-project/) is the week's real build. Finish it before Week 12.

## Deliverable

An evaluation-and-audit report for a model from an earlier week: task-appropriate metrics with per-subgroup breakdown, a bias/toxicity/hallucination probe with quantified findings, and a complete model card naming intended use, limitations, and failure modes.

See also: [homework](homework.md) · [quiz](quiz.md) · [resources](resources.md).
