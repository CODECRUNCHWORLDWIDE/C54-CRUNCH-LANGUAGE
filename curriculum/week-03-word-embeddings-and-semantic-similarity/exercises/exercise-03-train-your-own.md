# Exercise 3 — Train embeddings on a domain corpus

**Goal:** see embeddings adapt to a domain.

## Tasks

1. Train word2vec (skip-gram) on a specialized corpus of your choice using `gensim` (or a small from-scratch skip-gram in PyTorch for extra credit). Choose window size and dimensionality and justify them.
2. Pick 5 words whose meaning is domain-specific (e.g. "python", "cell", "model", "kernel", "spring") and compare their nearest neighbors in *your* embeddings vs a general pretrained set. Show the domain shift.
3. Vary the window size (small vs large) and show how the flavor of "similar" changes (syntactic vs topical).

## Deliverable

A notebook showing at least three words where your domain embeddings clearly differ from general ones, plus the window-size comparison. You should be able to explain when training your own is worth it.
