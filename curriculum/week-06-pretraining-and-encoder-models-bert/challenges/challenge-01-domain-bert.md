# Challenge 1 — When does a domain-pretrained model win?

Pretraining corpus matters. Test whether a domain-specific BERT beats a general one on domain text.

1. Pick a specialized domain (biomedical, legal, scientific, social-media) and find a labeled task in it.
2. Fine-tune a general model (DistilBERT/BERT) and a domain-pretrained model (e.g. BioBERT, SciBERT, or a domain checkpoint) on the same task and split.
3. Compare test metrics. Does domain pretraining help? By how much? Relate the result to how differently the two tokenizers split your domain's key terms (connect back to Week 1).
4. Consider small-data behavior: subsample the training set to 10% and re-compare. Does domain pretraining help *more* when labeled data is scarce?

**Deliverable:** a comparison across models and data sizes with an explanation grounded in pretraining-corpus match. The takeaway — that *what* a model was pretrained on can matter as much as its architecture — is easy to forget when everyone reaches for the same default checkpoint.
