# Mini-Project — An Embedding Explorer with a Bias Audit

## Brief

Build a small toolkit for exploring, using, and *auditing* a word-embedding space — the representation that underlies everything from Week 4 onward — and hold it to the same honesty standard you will apply to large models later.

## Requirements

1. **Embeddings:** load pretrained vectors and/or train your own on a corpus you are allowed to use; state which and why.
2. **Similarity tools:** cosine similarity, nearest neighbors, and analogy solving, with a clean API.
3. **Bias audit:** a quantitative WEAT-style measurement on at least one axis, a concrete biased example, and a model-card bias statement.
4. **Downstream test:** an embedding-average document classifier compared head-to-head with your Week 2 TF-IDF baseline on the same test split and metrics.
5. **Report:** an honest write-up of what embeddings gained you, where they lost to the baseline, and what bias you found.

## Stretch

- Visualize the embedding space with t-SNE or UMAP, coloring a few semantic clusters. Note that these projections distort distances and should not be over-read.
- Implement a simple debiasing projection and *measure* whether it reduced your bias metric — and discuss whether it truly removed bias or merely hid it.

## What you're proving

You can turn words into a geometric space, use it, and interrogate it for harm. The pairing of capability (analogies, classification) with responsibility (bias audit) is the professional posture this whole course trains — capability without the audit is not competence.
