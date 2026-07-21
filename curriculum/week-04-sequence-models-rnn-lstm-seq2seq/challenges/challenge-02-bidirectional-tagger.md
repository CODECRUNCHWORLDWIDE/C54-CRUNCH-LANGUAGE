# Challenge 2 — Build a bidirectional sequence tagger

Many NLP tasks label every token: part-of-speech tagging, named-entity recognition, chunking. Build one and reason about directionality.

1. Take a token-labeled dataset (POS tags or NER). Build a bidirectional LSTM that emits a label per token.
2. Train it and report token-level accuracy and, for NER, entity-level F1 (look up why entity-level differs from token-level).
3. Ablate directionality: train a *forward-only* LSTM tagger and compare. Show where the bidirectional model wins and explain why right-context helps (e.g. disambiguating "book" as noun vs verb).
4. Inspect errors: find a token the model tags wrong and reason about what context it needed.

**Deliverable:** a metrics comparison (bidirectional vs forward-only) and an error analysis. The insight that seeing both sides of a token helps is exactly the intuition BERT industrializes in Week 6.
