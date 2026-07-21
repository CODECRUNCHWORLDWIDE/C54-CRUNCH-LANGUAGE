# Exercise 1 — Load pretrained embeddings and explore the space

**Goal:** get fluent with a real embedding space.

## Tasks

1. Load a set of pretrained embeddings (GloVe or word2vec via `gensim`, or fastText). Print the vocabulary size and vector dimensionality.
2. Implement cosine similarity. For 10 probe words (mix concrete nouns, verbs, and an ambiguous word like "bank"), print the 10 nearest neighbors each.
3. For the ambiguous word, note whether its neighbors mix senses (river bank vs money bank) — a limitation of a single static vector per word that Week 6's contextual embeddings will fix.
4. Compute the cosine similarity of a few hand-picked pairs you expect to be similar (cat/dog) and dissimilar (cat/algebra). Confirm the numbers match intuition.

## Deliverable

A notebook with the neighbor lists and similarity numbers. Write two sentences on the ambiguous-word finding — it motivates contextual embeddings later.
