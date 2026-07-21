# Challenge 2 — Guarantee a lossless round-trip

A tokenizer you cannot invert exactly is a liability — you will one day need to map model output back to precise input spans (for highlighting, redaction, or citation).

1. Build an encode/decode pair for your chosen tokenizer and test it on 100 documents: does `decode(encode(text))` recover the original *exactly*? Almost certainly not at first — lowercasing, whitespace collapsing, and subword joining all lose information.
2. Catalogue every source of loss you find (case, whitespace, punctuation spacing, special-token insertion).
3. Redesign the pipeline so the round-trip is exact — e.g. keep an offset mapping from tokens back to character spans (Hugging Face fast tokenizers expose `return_offsets_mapping=True`) rather than trying to reconstruct the string from tokens.
4. Demonstrate the exact round-trip on the same 100 documents and report a 0-mismatch count.

**Deliverable:** a note listing each loss source and how you eliminated it, plus the passing round-trip test. Offset mapping is the professional tool for this — reaching for it is the lesson.
