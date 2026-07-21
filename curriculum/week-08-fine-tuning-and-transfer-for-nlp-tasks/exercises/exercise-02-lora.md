# Exercise 2 — LoRA vs full fine-tuning

**Goal:** feel parameter-efficient fine-tuning's cost/accuracy trade-off.

## Tasks

1. Take a classification or seq2seq task. Fine-tune a model two ways: (a) full fine-tuning, (b) LoRA via the `peft` library (choose `r`, target the attention projections).
2. Print the trainable-parameter count for each. LoRA should be a tiny fraction (<1–2%).
3. Compare test metrics and approximate training time/memory. Report how close LoRA gets to full fine-tuning and at what fraction of the cost.
4. Sweep LoRA rank `r` (e.g. 2, 8, 32) and show accuracy vs trainable-parameter trade-off.

## Deliverable

A notebook with a table: method, trainable params, test metric, cost. You should be able to state when LoRA is the obviously right call.
