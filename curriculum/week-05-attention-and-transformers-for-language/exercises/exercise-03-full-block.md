# Exercise 3 — Assemble a Transformer encoder block

**Goal:** build the complete block and confirm it trains.

## Tasks

1. Implement a Transformer encoder block: multi-head attention → residual + layer norm → position-wise feed-forward (4× inner dim, GELU) → residual + layer norm. Use pre-norm.
2. Add sinusoidal (or learned) positional encodings to token embeddings before the block.
3. Stack 2–4 blocks into a small encoder, add a classification head (pool + linear), and train it on a small text-classification task.
4. Confirm it learns (loss drops, accuracy beats the majority baseline). It need not beat your Week 2 TF-IDF model on tiny data — correctness of the architecture is the goal.

## Deliverable

A notebook with your from-scratch Transformer encoder training on real text. You built the architecture behind every modern language model — from the equation up.
