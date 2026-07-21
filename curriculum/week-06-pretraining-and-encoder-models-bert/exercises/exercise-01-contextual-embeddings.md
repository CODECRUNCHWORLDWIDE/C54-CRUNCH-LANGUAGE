# Exercise 1 — See contextual embeddings disambiguate a word

**Goal:** verify BERT solves the polysemy problem static embeddings could not.

## Tasks

1. Load a pretrained BERT (or DistilBERT) with `AutoModel`. Write a helper that returns the last-hidden-state vector for a specific target word in a sentence.
2. Choose a polysemous word ("bank", "bat", "spring", "cell"). Write 4 sentences: two per sense.
3. Compute pairwise cosine similarities among the four "bank" vectors. Show that same-sense pairs are more similar than cross-sense pairs.
4. Repeat with a Week 3 static embedding for the same word and show it cannot make this distinction (one vector regardless of sentence).

## Deliverable

A notebook with the similarity matrix and a two-sentence conclusion: contextual embeddings encode sense from context; static ones cannot. This is the Week 3 'bank' problem, resolved.
