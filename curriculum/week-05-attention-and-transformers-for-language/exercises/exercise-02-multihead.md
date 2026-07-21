# Exercise 2 — Build multi-head attention

**Goal:** assemble multi-head attention from your single-head core.

## Tasks

1. Implement a `MultiHeadAttention` module: linear projections to Q/K/V, reshape into `h` heads, apply your scaled dot-product attention per head, concatenate, and apply the output projection.
2. Confirm shapes: input `(batch, seq, d_model)` → output `(batch, seq, d_model)`, with `d_model` split evenly across heads.
3. Verify numerically against `torch.nn.MultiheadAttention` (mind its argument conventions and `batch_first`).
4. Run it on a real embedded sentence and extract the per-head attention weight matrices.

## Deliverable

A notebook with a working, shape-correct multi-head module matching PyTorch's, plus the extracted per-head weights ready to visualize in Challenge 1.
