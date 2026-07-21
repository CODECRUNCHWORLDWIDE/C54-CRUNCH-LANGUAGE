# Challenge 1 — Read the model's mind, and catch it cheating

A linear model on TF-IDF features is fully interpretable: each feature has a weight, and the biggest-magnitude weights are the words driving predictions. Use that to audit your classifier.

1. Extract the top 20 most positive and top 20 most negative weighted features from your Exercise 3 model. Do they make sense for the task?
2. Hunt for **spurious features** — words the model leans on that reflect a dataset artifact rather than the real task. Classic examples: a movie-review model keying on a studio name, a spam model keying on a specific date, a topic model keying on a source's boilerplate footer.
3. If you find one, explain how it would fail on new data from a different source, and propose a fix (remove the feature, rebalance the data, or gather cleaner data).

**Deliverable:** the two weight lists and a written analysis of at least one spurious or surprising feature. The skill — interrogating *why* a model is right, not just *that* it is — is the core of honest evaluation, and it carries straight into Week 11.
