# Exercise 1 — Fine-tune for token classification (NER)

**Goal:** handle a per-token task, including the subword-label alignment gotcha.

## Tasks

1. Load a token-labeled dataset (NER, e.g. CoNLL-2003, or POS tagging). Inspect the label set.
2. Tokenize with a subword tokenizer and **align** word-level labels to subword tokens: label the first subword, set continuation subwords to `-100`. Print one aligned example to verify.
3. Fine-tune `AutoModelForTokenClassification`. Report token-level accuracy and entity-level F1 (use `seqeval`).
4. Show one example of what happens if you align labels wrong (e.g. label every subword) — accuracy or F1 should degrade, proving the alignment matters.

## Deliverable

A notebook with a working NER model, entity-level F1, and a demonstration that correct subword-label alignment is load-bearing. This is the shape most people get subtly wrong.
