# Week 7 — Homework

Cement generation and decoding before prompting and fine-tuning turn these decoders into general tools.

## Tasks

- Write the causal language-modeling objective and explain, in a sentence, how the triangular mask enforces it.
- Explain in a short paragraph why beam search is good for translation but bad for storytelling.
- Extend your decoding lab to compute distinct-2 (diversity) and a repetition rate (coherence) and tabulate them per strategy.
- Read the *nucleus sampling* paper (Holtzman et al., 2019) abstract and summarize the 'degeneration' problem it identifies.

## Definition of done

A committed repo that trains a small causal decoder (with held-out perplexity), implements at least four decoding strategies, presents a quantitative coherence–diversity comparison with generated samples, and includes a documented hallucination example with a written responsible-generation note.

Submit by committing your work to your course repo under `week-07/`.
