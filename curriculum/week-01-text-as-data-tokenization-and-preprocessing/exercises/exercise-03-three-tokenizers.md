# Exercise 3 — Compare three tokenizers on the same text

**Goal:** feel the difference between whitespace, word, and subword tokenization.

## Tasks

1. Take one paragraph containing at least one rare or made-up word (e.g. "antidisestablishmentarianism" or a hashtag).
2. Tokenize it three ways: (a) simple whitespace split, (b) a word-level vocabulary built from your corpus with an `[UNK]` fallback, (c) a subword BPE tokenizer trained on your corpus with `tokenizers` (vocab size ~4000–8000).
3. For each, print the tokens and the number of tokens produced. Show explicitly how the rare word is handled: whole, `[UNK]`, or split into subwords.
4. Report each method's vocabulary size and how many test-set tokens fall to `[UNK]` (zero for subword — explain why).

## Deliverable

A notebook with a small comparison table (method, vocab size, tokens for the sample, rare-word handling, `[UNK]` rate). You should be able to explain in one paragraph why subword tokenization is the modern default.
