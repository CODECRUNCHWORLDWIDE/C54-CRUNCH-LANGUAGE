# Exercise 2 — Implement and compare decoding strategies

**Goal:** master the craft of turning probabilities into text.

## Tasks

1. Implement, from the next-token logits, five decoders: greedy, beam search (k=3–5), temperature sampling, top-k, and top-p (nucleus).
2. Generate from the same prompt with each (use your tiny GPT, or a small pretrained model like `gpt2`/`distilgpt2` via Hugging Face for nicer text).
3. For each strategy, generate several samples and qualitatively rate coherence and diversity. Show greedy/beam repeating and high-temperature output degrading.
4. Sweep temperature (0.2, 0.7, 1.0, 1.5) with top-p fixed and describe the effect.

## Deliverable

A notebook with side-by-side samples per strategy and a short coherence/diversity rating table. You should be able to recommend a strategy for a factual task and for a creative task, with reasons.
