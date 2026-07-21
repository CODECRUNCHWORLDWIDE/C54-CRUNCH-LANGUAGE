# Challenge 2 — Improve a weak retriever

Retrieval quality caps the system, so improving it has the highest leverage. Take a query your system answers poorly and fix the *retrieval*.

1. Identify 5 queries with low retrieval recall from Exercise 3. Diagnose *why* each fails: chunking too coarse/fine? embedding model too weak? a keyword/identifier that dense retrieval misses?
2. Try at least two improvements and measure each on recall@k: re-chunking (size/overlap), a stronger embedding model, adding BM25 in a hybrid, or adding a cross-encoder **reranker** over the top candidates.
3. Show the recall@k before/after and quantify the answer-quality improvement that follows from better retrieval.
4. Reflect: which intervention gave the most recall per unit of added cost/complexity?

**Deliverable:** a before/after retrieval evaluation with your chosen improvements and their answer-quality effect. Internalizing that *retrieval, not the generator, is usually the bottleneck* is the single most useful RAG debugging instinct.
