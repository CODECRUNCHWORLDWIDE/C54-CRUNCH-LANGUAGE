# Exercise 1 — Train a tiny GPT

**Goal:** build and train a causal decoder from the block you already have.

## Tasks

1. Take your Week 5 Transformer block and add a causal (triangular) mask to the self-attention. Stack a few blocks into a decoder with a token-embedding input and a vocabulary-sized output head.
2. Train it on a small character- or word-level corpus with the next-token cross-entropy objective and teacher forcing (whole sequence in one pass).
3. Confirm the loss drops and compute **perplexity** (exp of the mean cross-entropy) on held-out text.
4. Generate a sample with plain greedy decoding. It will be imperfect on a small model — that is expected.

## Deliverable

A notebook with a training curve, a held-out perplexity number, and a generated sample. You now have your own GPT — small, but real, and built from parts you understand.
