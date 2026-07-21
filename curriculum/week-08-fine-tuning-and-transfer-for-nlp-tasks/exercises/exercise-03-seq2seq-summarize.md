# Exercise 3 — Fine-tune a seq2seq model

**Goal:** fine-tune an encoder–decoder for text-to-text.

## Tasks

1. Load a small summarization or translation dataset and an encoder–decoder model (e.g. `t5-small` or `bart-base`).
2. Fine-tune with the text-to-text objective. For T5, prepend the task prefix (e.g. "summarize: ").
3. Generate outputs on held-out inputs with beam search. Compute a task-appropriate metric (ROUGE for summarization, BLEU for translation) — you will study these properly in Week 11; here just compute and report them.
4. Read several outputs and note qualitative failure modes (fabricated details in summaries — a hallucination preview).

## Deliverable

A notebook with a fine-tuned seq2seq model, a ROUGE/BLEU number, and a short qualitative note including at least one hallucinated detail. The text-to-text shape is the bridge to prompting.
