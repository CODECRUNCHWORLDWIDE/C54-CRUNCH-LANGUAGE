# Exercise 1 — Zero-shot vs few-shot on a held-out set

**Goal:** run in-context learning properly, with measurement.

## Tasks

1. Pick a classification task and a small instruction-tuned model you can run (a small open chat model locally, or an API). Hold out a labeled set of 50–100 examples.
2. Write a zero-shot prompt and a few-shot prompt (3–5 in-context examples). Constrain the output to the label set.
3. Evaluate both over the whole held-out set with accuracy and macro-F1. Report the numbers.
4. Vary the number of few-shot examples (0, 1, 3, 5) and plot accuracy vs shots. Note diminishing returns and token cost.

## Deliverable

A notebook with held-out metrics for zero- and few-shot and a shots-vs-accuracy plot. The discipline — measuring, not eyeballing — is the whole point.
