# Week 4 — Sequence models for NLP (RNN/LSTM, seq2seq)

> **Goal:** by Sunday you can implement an RNN and an LSTM for a sequence task, build an encoder–decoder (seq2seq) model, and explain precisely why vanilla RNNs fail on long-range dependencies and how gating and (a preview of) attention help.

Bag-of-words ignored order; embeddings gave us similarity but still no memory of a sentence. This week the model finally **reads in order and carries context** — the recurrent neural network processes tokens one at a time, updating a hidden state that is its running memory. You will build an RNN, hit the vanishing-gradient wall that cripples it on long sequences, fix it with the **LSTM**'s gates, and then assemble an encoder–decoder for tasks like translation. You will also feel the **information bottleneck** of squeezing a whole sentence into one vector — the pain that makes attention (next week) feel inevitable rather than arbitrary.

## Learning objectives

By the end of this week, you will be able to:

- **Implement** a recurrent neural network that maintains a hidden state across a token sequence.
- **Explain** the vanishing/exploding gradient problem in RNNs and why it limits long-range memory.
- **Build** an LSTM (or GRU) and explain how its gates preserve gradient flow over long sequences.
- **Assemble** an encoder–decoder (seq2seq) model and identify the fixed-vector information bottleneck.
- **Diagnose** sequence-model training issues — exposure bias, gradient clipping, teacher forcing.

## Prerequisites

- The previous week's mini-project, committed and working.

## This week

**Lectures**

1. [Lecture 1 — Recurrent networks: a model with memory](lecture-notes/01-rnns.md)
2. [Lecture 2 — LSTMs and GRUs: gates that protect the gradient](lecture-notes/02-lstm-gru.md)
3. [Lecture 3 — Seq2seq and the information bottleneck that summons attention](lecture-notes/03-seq2seq-bottleneck.md)

**Exercises**

1. [Exercise 1 — A character-level RNN language model](exercises/exercise-01-rnn-char-lm.md)
2. [Exercise 2 — RNN vs LSTM on a long-range task](exercises/exercise-02-rnn-vs-lstm.md)
3. [Exercise 3 — A tiny sequence-to-sequence model](exercises/exercise-03-tiny-seq2seq.md)

**Challenges**

1. [Challenge 1 — Bolt attention onto your seq2seq and measure the lift](challenges/challenge-01-add-attention.md)
2. [Challenge 2 — Build a bidirectional sequence tagger](challenges/challenge-02-bidirectional-tagger.md)

**Then:** the [mini-project](mini-project/) is the week's real build. Finish it before Week 5.

## Deliverable

A notebook implementing an RNN and an LSTM on the same sequence task (e.g. character-level language modeling or sentiment) with a comparison showing the LSTM handling longer dependencies, plus a small seq2seq model demonstrating the encoder–decoder pattern.

See also: [homework](homework.md) · [quiz](quiz.md) · [resources](resources.md).
