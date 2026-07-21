# Week 10 — Quiz

Ten questions. Answer key below.

**1. Retrieval-augmented generation reduces hallucination primarily by:**

- A. Making the model larger
- B. Grounding answers in retrieved source passages instead of parametric memory
- C. Lowering temperature only
- D. Removing the decoder

**2. A key advantage of RAG over relying on a model's parametric memory is:**

- A. It needs no corpus
- B. It is always faster
- C. It eliminates the tokenizer
- D. Knowledge can be updated by editing documents, with citations, no retraining

**3. In RAG, chunking documents too large tends to:**

- A. Improve precision
- B. Produce blurry averaged embeddings and imprecise retrieval
- C. Eliminate overlap
- D. Speed up embedding

**4. Dense (semantic) retrieval, compared to sparse BM25 retrieval:**

- A. Matches meaning and finds paraphrases but can miss exact identifiers
- B. Only matches exact keywords
- C. Requires no embedding model
- D. Cannot be indexed

**5. Retrieval quality matters so much in RAG because:**

- A. If the wrong passages are retrieved, the model grounds a confident wrong answer in them
- B. It replaces evaluation
- C. It removes citations
- D. It sets the model's temperature

**6. A grounded-generation prompt should instruct the model to:**

- A. Copy passages verbatim
- B. Answer from memory and ignore sources
- C. Answer only from the provided sources, cite them, and abstain if unsupported
- D. Always produce an answer

**7. Explicit abstention ('I don't have enough information') is:**

- A. A trustworthiness feature that beats fabricating an answer
- B. A tokenization error
- C. Only for classification
- D. A failure to be avoided

**8. The single most important RAG answer-quality check is:**

- A. Vocabulary size
- B. Output length
- C. Verifying that each cited source actually supports the claim it is attached to
- D. Response latency

**9. Recall@k measures:**

- A. Answer fluency
- B. Generation speed
- C. Prompt length
- D. Whether the relevant passage(s) appear in the top-k retrieved results

**10. Faithfulness (groundedness) in RAG evaluation asks:**

- A. Is the answer grammatical?
- B. Is every claim in the answer supported by the retrieved passages?
- C. Is the model large?
- D. Is retrieval fast?

---

## Answer key

1. **B. Grounding answers in retrieved source passages instead of parametric memory** — The model reads provided passages and answers from them, turning recall into grounded reading comprehension.
2. **D. Knowledge can be updated by editing documents, with citations, no retraining** — Decoupling knowledge from the model gives freshness, provenance, and auditability.
3. **B. Produce blurry averaged embeddings and imprecise retrieval** — A chunk spanning many topics has an unfocused embedding; chunk on semantic boundaries with modest size.
4. **A. Matches meaning and finds paraphrases but can miss exact identifiers** — Dense matches semantics (car/automobile); sparse excels at exact terms — hence hybrid retrieval.
5. **A. If the wrong passages are retrieved, the model grounds a confident wrong answer in them** — Garbage retrieval yields garbage answers; retrieval recall caps the whole pipeline.
6. **C. Answer only from the provided sources, cite them, and abstain if unsupported** — Answer-from-sources, cite, and abstain are the three behaviors that make RAG trustworthy.
7. **A. A trustworthiness feature that beats fabricating an answer** — Saying it does not know, when the sources lack the answer, is far safer than hallucinating.
8. **C. Verifying that each cited source actually supports the claim it is attached to** — Models can cite a source that does not support the claim; faithfulness must be spot-checked.
9. **D. Whether the relevant passage(s) appear in the top-k retrieved results** — It evaluates the retriever independently; low recall@k means the generator cannot possibly answer well.
10. **B. Is every claim in the answer supported by the retrieved passages?** — Faithfulness is the anti-hallucination metric: claims must be backed by the retrieved context.
