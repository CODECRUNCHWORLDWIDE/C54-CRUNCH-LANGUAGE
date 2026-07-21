# Exercise 3 — Perplexity and prompt continuation

**Goal:** measure a language model and steer it with a prompt.

## Tasks

1. Load `distilgpt2` (or `gpt2`). Compute its perplexity on a few held-out paragraphs and on a paragraph of very different style (e.g. legal text vs tweets). Explain why perplexity differs.
2. Give it three different prompts and generate continuations with a fixed decoding strategy. Show how the prompt controls the output's topic and register.
3. Construct one prompt that induces a confident **hallucination** (e.g. ask for a specific fake statistic or a citation) and document the fabricated output.
4. Write two sentences connecting the hallucination you produced to Lecture 3.

## Deliverable

A notebook with the perplexity comparison, prompt-controlled generations, and one documented hallucination. This is your first hands-on encounter with both measuring and steering a generative model.
