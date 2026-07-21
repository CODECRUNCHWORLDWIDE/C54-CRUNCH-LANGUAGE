# Week 1 — Text as data: tokenization & preprocessing

> **Goal:** by Sunday you can take raw text, normalize it, tokenize it three different ways (whitespace, word, subword), build a vocabulary, and convert a sentence to a tensor of integer IDs and back — and explain the trade-off behind every step.

Welcome to **C54 · Crunch Language**. Before a single model, we fix the one thing every later week stands on: **text is not numbers, and a neural network only eats numbers.** The bridge is tokenization — splitting text into units and mapping each to an integer ID. It looks trivial and it is not: every choice you make here (lowercasing, splitting on spaces vs. subwords, how you handle unknown words) silently shapes what your model can and cannot learn. This week has no deep network yet — it has the pipeline that makes one possible, and the judgment to know what you threw away.

## Learning objectives

By the end of this week, you will be able to:

- **Set up** a reproducible Python + Hugging Face environment and load a text corpus into memory.
- **Normalize** raw text deliberately — case, Unicode, whitespace, punctuation — and justify each decision.
- **Tokenize** text three ways (whitespace, word-level, subword/BPE) and compare their vocabularies and sequence lengths.
- **Build** a vocabulary with special tokens and convert text to integer-ID tensors and back losslessly.
- **Explain** what information each preprocessing step discards and when that loss helps or hurts.

## Prerequisites

- Python basics and some NumPy.
- No prior NLP experience assumed.

## This week

**Lectures**

1. [Lecture 1 — Why language is hard for machines](lecture-notes/01-why-text-is-hard.md)
2. [Lecture 2 — Normalization and tokenization](lecture-notes/02-normalization-and-tokenization.md)
3. [Lecture 3 — Vocabularies, IDs, and batching into tensors](lecture-notes/03-vocab-ids-and-tensors.md)

**Exercises**

1. [Exercise 1 — Set up and load a corpus](exercises/exercise-01-setup-and-load-corpus.md)
2. [Exercise 2 — Normalize text, and measure what changes](exercises/exercise-02-normalize-deliberately.md)
3. [Exercise 3 — Compare three tokenizers on the same text](exercises/exercise-03-three-tokenizers.md)

**Challenges**

1. [Challenge 1 — Train a domain tokenizer and defend the vocab size](challenges/challenge-01-tokenizer-domain-shift.md)
2. [Challenge 2 — Guarantee a lossless round-trip](challenges/challenge-02-lossless-roundtrip.md)

**Then:** the [mini-project](mini-project/) is the week's real build. Finish it before Week 2.

## Deliverable

A notebook that loads a real text corpus, applies a documented normalization + tokenization pipeline, builds a vocabulary with special tokens, and round-trips a batch of sentences to integer-ID tensors and back — with a short table comparing whitespace, word, and subword tokenization on the same text.

See also: [homework](homework.md) · [quiz](quiz.md) · [resources](resources.md).
