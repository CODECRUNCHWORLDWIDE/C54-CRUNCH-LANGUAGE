# Exercise 3 — BERT vs your baselines, honestly

**Goal:** put BERT to the honest test against cheaper methods.

## Tasks

1. On the *same* test split and metrics, tabulate: majority baseline, Week 2 TF-IDF linear model, Week 3 embedding-average model, and fine-tuned DistilBERT.
2. Also record cost for each: approximate training time, model size, and inference latency per example.
3. Write a recommendation: given this dataset's size and the accuracy-vs-cost trade-off, which model would you actually ship, and why?
4. Try feature-extraction BERT (frozen) vs full fine-tuning and add both to the table.

## Deliverable

A single comparison table (accuracy, macro-F1, cost) across all models, plus your shipping recommendation. The skill is choosing the *right* model for the constraints, not the fanciest one.
