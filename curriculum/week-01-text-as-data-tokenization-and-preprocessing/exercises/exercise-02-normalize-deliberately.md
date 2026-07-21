# Exercise 2 — Normalize text, and measure what changes

**Goal:** see normalization as a set of decisions, not a default.

## Tasks

1. Write a `normalize(text)` function with switchable steps: lowercase, Unicode NFC, collapse whitespace, strip or separate punctuation.
2. Apply it to 20 sample documents and print before/after pairs. Find at least one case where each step changes the text meaningfully.
3. Measure the effect on vocabulary size: count unique whitespace-split tokens with lowercasing **on** vs **off**. Report the two numbers and the percentage reduction.
4. Find one example where lowercasing *destroys* signal (a proper noun, an acronym like "US" vs "us") and write two sentences on when you would keep case.

## Deliverable

A notebook with the before/after examples, the vocabulary-size comparison, and your written note on the case-folding trade-off. The point is that normalization is reversible-information-loss you choose on purpose.
