# Mini-Project — A Documented Text-to-Tensor Pipeline

## Brief

Build the pipeline that every later week depends on: raw text in, model-ready tensors out, fully documented and reversible. This is unglamorous and it is the foundation — a sloppy pipeline poisons every model you train on top of it.

## Requirements

1. **Corpus:** load a real, public text dataset you are allowed to use. State its source and license.
2. **Normalization:** a documented `normalize()` with each step justified in a comment or the README.
3. **Tokenization:** train a subword (BPE or WordPiece) tokenizer on your corpus with special tokens (`[PAD]`, `[UNK]`, and boundary tokens). Save it to disk.
4. **Vocabulary:** built, saved, and loadable; encoding and decoding are exact inverses (use offset mapping if needed).
5. **Batching:** a function that takes a list of strings and returns padded `input_ids` and an `attention_mask` as PyTorch tensors, with truncation to a max length you justify.
6. **Comparison table:** whitespace vs word vs subword on the same sample — vocab size, sequence length, `[UNK]` behavior.

## Stretch

- Add a token-frequency plot (Zipf's law — a near-straight line on a log-log plot) and comment on what a long tail of rare tokens means for training.
- Support two languages and show where a space-based tokenizer breaks.

## What you're proving

You can turn messy human text into clean, model-ready tensors *and account for everything you did to it*. When a model later "won't learn," you will be able to rule out the data pipeline first — because you built it and can inspect every step.
