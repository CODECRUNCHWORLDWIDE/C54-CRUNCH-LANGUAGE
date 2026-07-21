# Exercise 2 — TF-IDF and document similarity

**Goal:** see TF-IDF change which words matter and power document search.

## Tasks

1. Build a TF-IDF matrix on your corpus. For one document, print its 10 highest-weighted terms and its 10 highest raw *counts*. Show that TF-IDF surfaces distinctive words while raw counts surface "the", "and", etc.
2. Verify that a word appearing in every document gets IDF ~0.
3. Implement cosine similarity between TF-IDF vectors and, for a query document, retrieve its 5 nearest neighbors. Read them — are they actually related?
4. Compare the neighbors you get from raw-count vectors vs TF-IDF vectors. Which are more sensible, and why?

## Deliverable

A notebook showing the top-terms comparison and a small document-retrieval demo. Write two sentences on why TF-IDF neighbors beat raw-count neighbors.
