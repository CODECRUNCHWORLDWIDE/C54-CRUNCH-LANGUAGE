# Exercise 1 — Build a bag-of-words matrix by hand, then with sklearn

**Goal:** understand the document-term matrix concretely before letting a library build it.

## Tasks

1. Take 5 short documents. By hand (in a dict), build the vocabulary and the 5×V count matrix. Print it as a small table.
2. Now reproduce it with `CountVectorizer`. Confirm your hand matrix matches (up to tokenization differences you can explain).
3. On your full corpus, build the BoW matrix. Print its shape, its number of stored (non-zero) entries, and its density (fraction non-zero). Confirm it is very sparse.
4. Sweep `min_df` over a few values and plot how vocabulary size shrinks. Pick a value and justify it.

## Deliverable

A notebook with the hand-built and library matrices agreeing, plus the sparsity and `min_df` analysis. You should be able to state your corpus's vocabulary size and matrix density from memory.
