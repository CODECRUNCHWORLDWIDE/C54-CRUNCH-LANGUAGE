# Week 2 — Quiz

Ten questions. Answer key below.

**1. The bag-of-words representation discards:**

- A. Word order
- B. Word counts
- C. Document labels
- D. The vocabulary

**2. A document-term matrix is typically stored sparse because:**

- A. Any one document uses only a tiny fraction of the vocabulary
- B. Dense storage is faster
- C. It contains only labels
- D. It has no zeros

**3. Inverse document frequency assigns a near-zero weight to:**

- A. Bigrams
- B. Rare, distinctive words
- C. Words appearing in almost every document
- D. Long words

**4. TF-IDF scores a word highly when it is:**

- A. Frequent everywhere
- B. Rare everywhere
- C. A stop word
- D. Frequent in this document but rare across the corpus

**5. Adding bigrams to a bag-of-words model primarily helps by:**

- A. Reducing dimensionality
- B. Recovering a little local word order like 'not good'
- C. Removing stop words
- D. Normalizing case

**6. The main cost of high-order n-grams is:**

- A. They are slower to lowercase
- B. They remove word order
- C. They require a GPU
- D. Combinatorial vocabulary blow-up and extreme sparsity

**7. An n-gram language model's Markov assumption says the next word depends on:**

- A. The entire document
- B. Only the previous n-1 words
- C. No previous words
- D. The document label

**8. A fundamental limitation shared by all bag-of-words / TF-IDF methods is:**

- A. They treat 'good' and 'great' as unrelated orthogonal features
- B. They cannot be trained
- C. They ignore word counts
- D. They require deep learning

**9. The right honest yardstick before deep learning on a classification task is:**

- A. The majority-class baseline and a strong TF-IDF linear model
- B. Another neural network
- C. No baseline at all
- D. A random model

**10. TF-IDF vectors are often L2-normalized so that:**

- A. Document length is factored out and cosine similarity is a plain dot product
- B. They become integers
- C. They fit in memory
- D. Stop words are removed

---

## Answer key

1. **A. Word order** — A bag has no order: 'dog bites man' and 'man bites dog' produce identical BoW vectors.
2. **A. Any one document uses only a tiny fraction of the vocabulary** — Most entries are zero, so a dense matrix would waste gigabytes on zeros.
3. **C. Words appearing in almost every document** — idf(t) = log(N/df(t)); a word in every document has df=N, so idf=log(1)=0.
4. **D. Frequent in this document but rare across the corpus** — Distinctiveness = high term frequency here times high inverse document frequency across the corpus.
5. **B. Recovering a little local word order like 'not good'** — Bigrams make adjacent pairs into features, capturing negation and multi-word expressions.
6. **D. Combinatorial vocabulary blow-up and extreme sparsity** — Possible n-grams grow like V^n and each specific high-order n-gram appears in very few documents.
7. **B. Only the previous n-1 words** — That fixed short window is exactly why it cannot capture long-range dependencies.
8. **A. They treat 'good' and 'great' as unrelated orthogonal features** — Each word is its own column with no notion of similarity, so the model cannot generalize across synonyms.
9. **A. The majority-class baseline and a strong TF-IDF linear model** — You must beat the trivial baseline and a cheap strong baseline to justify a complex model's cost.
10. **A. Document length is factored out and cosine similarity is a plain dot product** — Unit-length vectors make long and short documents comparable and cosine similarity efficient.
