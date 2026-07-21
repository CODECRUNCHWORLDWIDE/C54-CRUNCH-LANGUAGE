# Week 8 — Homework

Cement the adaptation spectrum before prompting (no training at all) takes over next week.

## Tasks

- List the four common NLP task shapes and, for each, the head and loss you would attach to a pretrained encoder.
- Explain LoRA's low-rank idea and compute the trainable-parameter count for rank r=8 on a 1024x1024 weight matrix.
- Extend your LoRA exercise to report a rank-vs-accuracy curve and recommend a default rank.
- Read the InstructGPT (Ouyang et al., 2022) abstract and summarize, in three sentences, how instruction tuning plus RLHF changed model behavior.

## Definition of done

A committed repo that fine-tunes a pretrained model on a non-classification task shape (token labeling or seq2seq) with correct label handling and a task-appropriate metric, applies LoRA with a reported trainable-parameter fraction and accuracy comparison against full fine-tuning, and includes a written guide to choosing among full FT / PEFT / feature-extraction / prompting.

Submit by committing your work to your course repo under `week-08/`.
