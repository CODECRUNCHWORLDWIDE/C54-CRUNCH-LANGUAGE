# Exercise 3 — Evaluate the retriever

**Goal:** measure retrieval independently, since it caps the whole system.

## Tasks

1. Build a small evaluation set: 20+ queries, each labeled with which chunk(s) contain the answer (annotate by hand or construct queries from known passages).
2. Compute **recall@k** for k = 1, 3, 5, 10 and plot it. How many passages must you retrieve to usually include the answer?
3. Compare dense (embedding) retrieval against a sparse BM25 baseline (your Week-2 TF-IDF heritage) on the same queries. Which wins, and on what kinds of query?
4. Optionally add a hybrid (combine scores) and show whether it beats both.

## Deliverable

A notebook with a recall@k curve and a dense-vs-sparse comparison. You should be able to state your retriever's recall@5 and whether dense, sparse, or hybrid is best for your corpus.
