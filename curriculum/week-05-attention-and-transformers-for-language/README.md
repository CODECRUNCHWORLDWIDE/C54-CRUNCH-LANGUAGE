# Week 5 — Attention & Transformers for language

> **Goal:** by Sunday you can implement scaled dot-product attention and multi-head self-attention by hand, assemble a full Transformer block (attention + feed-forward + residuals + layer norm + positional encoding), and explain why 'attention is all you need' replaced recurrence.

This is the keystone week. Last week attention patched the seq2seq bottleneck; this week you learn the radical follow-up: throw the recurrence away and keep *only* attention. The **Transformer** (Vaswani et al., 2017) lets every token attend directly to every other token in one parallelizable operation — no sequential bottleneck, no vanishing memory. You will implement **scaled dot-product attention** from its three vectors (query, key, value), stack it into **multi-head** attention, and wrap it with the residuals, normalization, and positional encoding that make a real Transformer block. Every model in the second half of this course — BERT, GPT, and every large language model — is a stack of the block you build this week.

## Learning objectives

By the end of this week, you will be able to:

- **Explain** self-attention as queries, keys, and values, and why it removes the sequential bottleneck.
- **Implement** scaled dot-product attention from scratch and verify it against a reference.
- **Build** multi-head attention and explain what multiple heads buy you.
- **Assemble** a full Transformer block: attention, feed-forward, residual connections, and layer normalization.
- **Justify** positional encodings — why a set-based attention needs order injected back in.

## Prerequisites

- The previous week's mini-project, committed and working.

## This week

**Lectures**

1. [Lecture 1 — Self-attention: queries, keys, and values](lecture-notes/01-self-attention.md)
2. [Lecture 2 — Multi-head attention and positional encoding](lecture-notes/02-multihead-and-positional.md)
3. [Lecture 3 — The Transformer block: residuals, norm, and feed-forward](lecture-notes/03-transformer-block.md)

**Exercises**

1. [Exercise 1 — Implement scaled dot-product attention](exercises/exercise-01-scaled-dot-product.md)
2. [Exercise 2 — Build multi-head attention](exercises/exercise-02-multihead.md)
3. [Exercise 3 — Assemble a Transformer encoder block](exercises/exercise-03-full-block.md)

**Challenges**

1. [Challenge 1 — Visualize and interpret attention heads](challenges/challenge-01-visualize-attention.md)
2. [Challenge 2 — Prove positional encoding matters](challenges/challenge-02-positional-ablation.md)

**Then:** the [mini-project](mini-project/) is the week's real build. Finish it before Week 6.

## Deliverable

A from-scratch implementation of scaled dot-product attention, multi-head attention, and a complete Transformer encoder block, verified numerically against PyTorch's built-in modules, with attention-weight visualizations on real sentences.

See also: [homework](homework.md) · [quiz](quiz.md) · [resources](resources.md).
