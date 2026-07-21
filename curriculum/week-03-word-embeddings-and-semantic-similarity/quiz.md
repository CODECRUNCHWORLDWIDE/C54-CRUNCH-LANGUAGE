# Week 3 — Quiz

Ten questions. Answer key below.

**1. The distributional hypothesis states that:**

- A. Words appearing in similar contexts tend to have similar meanings
- B. Meaning requires a dictionary
- C. Words are uniformly distributed
- D. Every word is equally frequent

**2. A word embedding differs from a one-hot bag-of-words column because it is:**

- A. Dense, so similar words are geometrically close
- B. Longer than the vocabulary
- C. Always binary
- D. Sparse and orthogonal

**3. Word2vec skip-gram is trained to:**

- A. Predict context words from a center word
- B. Sort the vocabulary
- C. Predict the document label
- D. Count co-occurrences directly

**4. Negative sampling makes word2vec efficient by:**

- A. Removing rare words
- B. Using GPUs only
- C. Reframing training as real-vs-random-pair binary classification with a few negatives
- D. Using a full softmax over the vocabulary

**5. Cosine similarity is preferred over Euclidean distance for embeddings because:**

- A. It is faster to compute
- B. It returns integers
- C. Direction carries meaning while magnitude often reflects frequency
- D. It ignores the vectors

**6. The analogy 'king - man + woman ≈ queen' works because embeddings encode relationships as:**

- A. Random noise
- B. Document counts
- C. One labeled dimension per relation
- D. Consistent directions in the vector space

**7. Word analogy solving via vector arithmetic is best described as:**

- A. A reliable reasoning engine
- B. A tokenization method
- C. A striking but imperfect demonstration of learned structure
- D. A bias-removal technique

**8. Word embeddings trained on human text reproduce social stereotypes because:**

- A. The math is broken
- B. They ignore context
- C. They add random bias
- D. They faithfully capture the statistical associations present in the corpus

**9. The responsible way to report bias in an embedding space is to:**

- A. Ignore it if the model works
- B. Measure specific associations, report the numbers, and state limitations
- C. Claim the model is unbiased
- D. Delete the biased words

**10. A single static word2vec vector struggles with the word 'bank' because:**

- A. One vector must blend the river and money senses (no context)
- B. It has no neighbors
- C. It is too short
- D. It is a stop word

---

## Answer key

1. **A. Words appearing in similar contexts tend to have similar meanings** — Firth's 'know a word by the company it keeps' — context profiles encode meaning.
2. **A. Dense, so similar words are geometrically close** — Dense vectors place related words near each other, enabling generalization across synonyms.
3. **A. Predict context words from a center word** — Skip-gram maximizes the probability of surrounding words given the center word.
4. **C. Reframing training as real-vs-random-pair binary classification with a few negatives** — It replaces a vocabulary-sized softmax with a handful of negative pairs per positive pair.
5. **C. Direction carries meaning while magnitude often reflects frequency** — The angle between vectors encodes semantic relatedness; magnitude is a less reliable signal.
6. **D. Consistent directions in the vector space** — Relationships like gender and royalty correspond to roughly parallel vector offsets.
7. **C. A striking but imperfect demonstration of learned structure** — It reveals real structure but fails often and the standard method excludes the input words.
8. **D. They faithfully capture the statistical associations present in the corpus** — Embeddings mirror their training data, including its documented human biases (Caliskan et al., 2017).
9. **B. Measure specific associations, report the numbers, and state limitations** — You document what you measured and changed; you never claim to have fully removed bias.
10. **A. One vector must blend the river and money senses (no context)** — Static embeddings assign one vector per word type; contextual embeddings (Week 6) resolve this.
