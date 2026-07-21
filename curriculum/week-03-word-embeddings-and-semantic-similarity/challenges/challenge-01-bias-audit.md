# Challenge 1 — Audit an embedding space for social bias

Embeddings encode the biases of their corpus. Measure one, rigorously and responsibly.

1. Choose a bias axis (e.g. gender) and two sets of *group* words (e.g. gendered names or pronouns) and two sets of *target* words (e.g. career words vs family words, or science vs arts).
2. Implement a Word Embedding Association Test (WEAT)-style measurement: compare the average similarity of each target set to each group set, and compute an effect size. Report the number with a plain-English interpretation.
3. Show at least one concrete biased analogy or biased nearest-neighbor result in the embeddings you audited.
4. Write a short "bias statement" as it would appear in a model card: what you measured, what you found, and what a downstream user should watch for.

**Deliverable:** the WEAT-style result, the concrete example, and the model-card bias statement. Handle this seriously — you are documenting real harm potential, not scoring points. Do not claim to have "removed" bias; claim exactly what you measured.
