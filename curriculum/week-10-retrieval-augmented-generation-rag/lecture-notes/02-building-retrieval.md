# Lecture 2 — Building the retrieval half: chunk, embed, index, search

The 'R' in RAG is an information-retrieval system, and its quality determines the ceiling of the whole pipeline. This lecture builds it: turning a corpus into a searchable vector index and fetching the right passages for a query. Every step has a design decision that materially affects results.

```mermaid
flowchart LR
  D["Corpus documents"] --> CH["Chunk into passages"]
  CH --> EM["Embed each chunk"]
  EM --> IDX["Index in vector store"]
  IDX --> S["Search top k at query time"]
  S --> CTX["Assemble context for generation"]
```
*The retrieval pipeline: each stage's quality caps everything downstream.*

## Step 1: Chunking

Documents are too long to embed or feed whole, so split them into **chunks** (passages). This is more consequential than it looks:

- **Too large:** a chunk covers many topics, so its single embedding is a blurry average and retrieval is imprecise; it also wastes prompt space.
- **Too small:** a chunk loses the context needed to be meaningful (a sentence referring to "it" without the antecedent).
- **Good practice:** chunk on semantic boundaries (paragraphs, sections) with a modest size (a few hundred tokens) and a small **overlap** between adjacent chunks so a fact spanning a boundary is not lost. Keep metadata (source document, position) with each chunk — you need it for citations.

## Step 2: Embedding

Embed each chunk into a dense vector with a **sentence/passage embedding model** (e.g. `sentence-transformers`) — not the static Week-3 word vectors, but a Transformer trained specifically so that *semantically similar passages have nearby vectors*. These are the contextual descendants of everything you have built. The query is embedded by the same model, so query and passages live in one space where cosine similarity means relevance.

```python
from sentence_transformers import SentenceTransformer
enc = SentenceTransformer("all-MiniLM-L6-v2")
chunk_vecs = enc.encode(chunks, normalize_embeddings=True)   # (n_chunks, d)
query_vec  = enc.encode([question], normalize_embeddings=True)
```

## Step 3: Indexing in a vector store

For a small corpus you can brute-force cosine similarity against every chunk. At scale you need a **vector index** for approximate nearest-neighbor search (FAISS, or a vector database) that finds the top-`k` closest vectors in sub-linear time.

```python
import numpy as np
sims = chunk_vecs @ query_vec.T          # cosine (vectors normalized)
topk = sims.ravel().argsort()[::-1][:k]  # indices of the k best chunks
```

## Step 4: Retrieval strategies and their trade-offs

- **Dense (semantic) retrieval** — what we just built — matches *meaning*, so it finds relevant passages even with no shared words ("car" query matches "automobile" passage). Its weakness: it can miss exact keyword/identifier matches (a specific error code, a name).
- **Sparse (lexical) retrieval** — BM25, the modern heir of your Week-2 TF-IDF — matches *terms*, excelling at exact matches and rare tokens, but missing paraphrase.
- **Hybrid retrieval** combines both (and often a **reranker** — a cross-encoder that re-scores the top candidates by jointly reading query and passage) for the best of each. This is where your Week-2 classical NLP quietly returns as a first-class component of a modern system.

```mermaid
flowchart TD
  Qy["Query"] --> DR["Dense retrieval matches meaning"]
  Qy --> SR["Sparse retrieval matches terms"]
  DR --> HY["Hybrid candidate set"]
  SR --> HY
  HY --> RR["Reranker reads query and passage jointly"]
  RR --> TOPK["Final top k passages"]
```
*Hybrid retrieval blends dense and sparse candidates, then a reranker sharpens the final ranking.*

## Step 5: Choosing k and assembling context

Retrieve the top-`k` chunks (start with `k=3–5`), then concatenate them into the prompt with their source labels. `k` trades coverage against noise and prompt budget: too few risks missing the answer; too many dilutes the prompt with irrelevant text (and can *hurt* — models are distractible, and important context in the middle of a long prompt can be overlooked, the "lost in the middle" effect). Tune `k` on a held-out query set, not by guessing.

## Evaluate retrieval on its own

Crucially, evaluate the retriever *independently* of the generator. With a set of queries whose relevant passages you know, measure **recall@k** (did the right passage make the top-`k`?) and precision. If retrieval recall is low, no amount of prompt-tuning on the generator can save the answer — you must fix retrieval first. Debugging RAG means always asking: *did we retrieve the right thing?* before *did the model answer well?*

**Takeaway:** the retrieval half is chunk → embed → index → search. Chunk on semantic boundaries with overlap and metadata; embed with a passage model so meaning is geometry; index for fast nearest-neighbor search; consider hybrid dense+sparse retrieval with a reranker (your Week-2 TF-IDF returns as BM25). Tune `k`, and evaluate retrieval on its own with recall@k — because retrieval quality caps the entire system.
