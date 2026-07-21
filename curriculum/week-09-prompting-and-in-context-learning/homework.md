# Week 9 — Homework

Cement prompting as measurement before grounding it in real documents next week.

## Tasks

- Explain in a paragraph how in-context learning differs mechanistically from fine-tuning (what changes and what does not).
- Write a prompt-evaluation function that returns a held-out metric, and describe why eyeballing outputs is insufficient.
- Extend your prompt work to report a sensitivity spread across at least four paraphrases of one prompt.
- Read the GPT-3 (Brown et al., 2020) abstract and summarize what 'few-shot learning' meant there and one limitation the paper notes.

## Definition of done

A committed repo that solves a real task with zero-shot, few-shot, and chain-of-thought prompting on a runnable instruction model, evaluates every prompt on a held-out set with a real metric, quantifies prompt sensitivity across paraphrases, produces reliably structured output with a measured parse-success rate, and documents at least two successful prompt injections with partial mitigations.

Submit by committing your work to your course repo under `week-09/`.
