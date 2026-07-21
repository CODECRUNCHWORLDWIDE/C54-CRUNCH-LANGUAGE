# Challenge 2 — Beat your Week 2 baseline with embeddings

Put embeddings to work and measure whether they actually beat the classical baseline they were supposed to improve on.

1. Represent each document as the (optionally TF-IDF-weighted) average of its word embeddings — a simple but strong document vector.
2. Train the same classifier type you used in Week 2 on these embedding features. Evaluate on the *same* test split with the *same* metrics.
3. Compare head-to-head with your Week 2 TF-IDF result. Did dense embeddings win? By how much? On which errors did each approach do better?
4. Analyze: averaging embeddings throws away word order again (it is a "continuous bag of words"). Find a case where that hurts, and note that sequence models (next week) address it.

**Deliverable:** a results table comparing embedding-average vs TF-IDF on identical splits, plus an error comparison. Sometimes the classical baseline wins on small data — reporting that honestly, rather than assuming the fancier method is better, is the real skill.
