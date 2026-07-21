# Exercise 2 — See why generation metrics are weak

**Goal:** feel the gap between automatic metrics and quality.

## Tasks

1. Take a summarization or translation model from Week 8 (or a small pretrained one). Generate outputs and compute BLEU or ROUGE against references.
2. Construct two revealing cases: (a) a *good paraphrase* that scores *low* (correct but different words), and (b) a *bad output* that scores *high* (wrong but n-gram-overlapping, e.g. a summary with a fabricated fact). Show the scores.
3. Compute BERTScore on the same and note whether it closes the gap.
4. Do a small human (or careful self) rubric rating for fluency and factuality on 10 outputs, and correlate it against BLEU/ROUGE. Show the weak correlation.

## Deliverable

A notebook demonstrating at least one high-metric-bad-output and one low-metric-good-output, plus the metric-vs-human comparison. You should be able to explain why you would never ship on ROUGE alone.
