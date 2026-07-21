# Exercise 1 — Compute the right metrics, and expose a misleading one

**Goal:** move beyond accuracy to metrics that tell the truth.

## Tasks

1. Take a classifier from an earlier week (Week 2, 6, or 8). Compute accuracy, macro-F1, micro-F1, and per-class precision/recall, plus the confusion matrix.
2. Find a case where accuracy (or micro-F1) is misleadingly high while a minority class is failing. Show the number that reveals it (macro-F1 or the per-class recall).
3. Plot a calibration/reliability curve and state whether the model's confidences are trustworthy.
4. Write two sentences: which metric would you headline for this task, and which hidden failure does it still not show?

## Deliverable

A notebook with the full metric suite, the confusion matrix, the calibration curve, and your reasoning about which metric to trust. The skill is exposing what an aggregate number hides.
