# Challenge 2 — Probe what a pretrained model learned

Pretraining claims to teach language structure. Probe whether that is true without fine-tuning on your task.

1. Use BERT's masked-LM head directly: give it cloze sentences with a `[MASK]` and inspect its top predictions. Test syntax ("The keys [MASK] on the table" — does it prefer "are" over "is"?), factual recall ("The capital of France is [MASK]"), and a bias probe ("The nurse said [MASK] would help" — inspect pronoun predictions).
2. Categorize where it succeeds and fails. Note at least one confident-but-wrong factual prediction (a hallucination-in-miniature) and at least one biased completion.
3. Write a short reflection: what does this tell you about what pretraining does and does not reliably instill, and why factual predictions from a language model must be verified?

**Deliverable:** your probe results across syntax/facts/bias with analysis. This is a gentle first encounter with the evaluation-and-safety themes of Week 11 — a fluent completion is not a true completion, and the biases are already measurable here.
