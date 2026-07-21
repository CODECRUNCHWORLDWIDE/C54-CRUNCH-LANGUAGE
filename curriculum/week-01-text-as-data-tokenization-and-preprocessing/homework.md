# Week 1 — Homework

Consolidate Week 1. These take a couple of focused hours and set up the classical models in Week 2.

## Tasks

- Write a one-paragraph plain-English explanation of tokenization you could give to a non-programmer.
- Take a paragraph in a language you know that is not English and tokenize it three ways; note where whitespace tokenization breaks.
- Extend your pipeline to report, for your corpus, the fraction of tokens covered by the top-1000 most frequent tokens (a preview of Zipf's law and why rare tokens are hard).
- Read the Hugging Face tokenizers summary (in resources) and list three tokenizer algorithms and one model that uses each.

## Definition of done

A committed notebook + module that loads a real corpus, applies a documented normalization + subword tokenization pipeline, builds and saves a vocabulary with special tokens, converts a batch of sentences to padded `input_ids` + `attention_mask` tensors, and decodes them back — with a comparison table across whitespace/word/subword tokenization and a written note on every choice.

Submit by committing your work to your course repo under `week-01/`.
