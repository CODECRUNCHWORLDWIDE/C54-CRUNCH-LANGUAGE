# Week 7 — Decoder models & text generation (GPT-style)

> **Goal:** by Sunday you can explain causal (autoregressive) language modeling, train a small GPT-style decoder, and control text generation with greedy/beam/temperature/top-k/top-p decoding — understanding how each strategy trades coherence against diversity.

Encoders (BERT) understand; **decoders** (GPT) generate. This week you build the other half of the Transformer world: a stack of *masked* decoder blocks trained to predict the next token, over and over, until it can write. This deceptively simple objective — **causal language modeling** — is the entire training signal behind every large language model you have heard of. You will train a tiny GPT on a small corpus, then learn the craft of **decoding**: turning the model's next-token probabilities into text, where the choice between greedy, beam, and sampling strategies is the difference between repetitive mush and fluent, varied prose. You will also meet the central honesty problem of generation head-on: a decoder optimizes for *plausible*, not *true*.

## Learning objectives

By the end of this week, you will be able to:

- **Explain** causal (autoregressive) language modeling and how masked attention enforces it.
- **Train** a small GPT-style decoder and generate text from it.
- **Implement** decoding strategies: greedy, beam search, temperature, top-k, and top-p (nucleus) sampling.
- **Analyze** the coherence–diversity trade-off each decoding strategy makes.
- **Explain** why decoders hallucinate and what that means for using them responsibly.

## Prerequisites

- The previous week's mini-project, committed and working.

## This week

**Lectures**

1. [Lecture 1 — Causal language modeling: predict the next token](lecture-notes/01-causal-lm.md)
2. [Lecture 2 — Decoding: turning probabilities into text](lecture-notes/02-decoding-strategies.md)
3. [Lecture 3 — Why decoders hallucinate, and generating responsibly](lecture-notes/03-why-decoders-hallucinate.md)

**Exercises**

1. [Exercise 1 — Train a tiny GPT](exercises/exercise-01-tiny-gpt.md)
2. [Exercise 2 — Implement and compare decoding strategies](exercises/exercise-02-decoding-lab.md)
3. [Exercise 3 — Perplexity and prompt continuation](exercises/exercise-03-perplexity-and-prompt.md)

**Challenges**

1. [Challenge 1 — Match decoding to task, and defend it](challenges/challenge-01-decoding-for-task.md)
2. [Challenge 2 — Characterize a model's hallucinations](challenges/challenge-02-hallucination-hunt.md)

**Then:** the [mini-project](mini-project/) is the week's real build. Finish it before Week 8.

## Deliverable

A notebook that trains a small character- or word-level GPT, generates text with at least four decoding strategies (greedy, beam, top-k, top-p), and includes a written analysis of the coherence–diversity trade-off with concrete generated samples.

See also: [homework](homework.md) · [quiz](quiz.md) · [resources](resources.md).
