# Exercise 1 — Chunk, embed, and index a corpus

**Goal:** build the retrieval index that everything else sits on.

## Tasks

1. Take a document corpus you are allowed to use (docs, articles, a book, a wiki export). Chunk it into passages of a few hundred tokens with a small overlap, keeping source metadata per chunk.
2. Embed all chunks with a `sentence-transformers` model; store the vectors and metadata.
3. Build top-`k` cosine retrieval (brute force is fine for a small corpus; use FAISS for a larger one).
4. Sanity-check: for 5 hand-written queries, print the top-3 retrieved chunks and judge whether they are relevant.

## Deliverable

A notebook that indexes your corpus and returns sensible passages for sample queries. Note one query where retrieval clearly succeeds and one where it struggles — you will fix the struggle later.
