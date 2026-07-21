# Week 8 — Fine-tuning & transfer for NLP tasks

> **Goal:** by Sunday you can fine-tune pretrained models for classification, token labeling, and sequence-to-sequence tasks, apply parameter-efficient fine-tuning (LoRA/adapters) when full fine-tuning is too costly, and explain what instruction tuning does to a base model.

Week 6 fine-tuned BERT for one task shape (classification). Real NLP has many shapes — token labeling, span extraction, sequence-to-sequence, ranking — and modern models are large enough that fully fine-tuning them for each task is wasteful. This week broadens your fine-tuning toolkit across task types and introduces **parameter-efficient fine-tuning** (PEFT): methods like **LoRA** and **adapters** that adapt a huge model by training a tiny fraction of new parameters, so a laptop can specialize a model a datacenter pretrained. You will also meet **instruction tuning** — the fine-tuning step that turns a raw next-token predictor into the helpful, instruction-following assistant that Weeks 9–10 rely on.

## Learning objectives

By the end of this week, you will be able to:

- **Fine-tune** pretrained models across task shapes: sequence classification, token classification, and seq2seq.
- **Apply** parameter-efficient fine-tuning (LoRA / adapters) and explain why it works and when to use it.
- **Explain** instruction tuning and how it converts a base language model into an instruction-follower.
- **Diagnose** fine-tuning pathologies: catastrophic forgetting, overfitting small data, and data leakage.
- **Choose** deliberately among full fine-tuning, PEFT, feature extraction, and prompting for a given constraint.

## Prerequisites

- The previous week's mini-project, committed and working.

## This week

**Lectures**

1. [Lecture 1 — Fine-tuning across task shapes](lecture-notes/01-task-shapes.md)
2. [Lecture 2 — Parameter-efficient fine-tuning: LoRA and adapters](lecture-notes/02-peft-lora.md)
3. [Lecture 3 — Instruction tuning: from base model to assistant](lecture-notes/03-instruction-tuning.md)

**Exercises**

1. [Exercise 1 — Fine-tune for token classification (NER)](exercises/exercise-01-token-classification.md)
2. [Exercise 2 — LoRA vs full fine-tuning](exercises/exercise-02-lora.md)
3. [Exercise 3 — Fine-tune a seq2seq model](exercises/exercise-03-seq2seq-summarize.md)

**Challenges**

1. [Challenge 1 — One base model, many swappable skills](challenges/challenge-01-adapter-zoo.md)
2. [Challenge 2 — Base model vs instruction-tuned model](challenges/challenge-02-base-vs-instruct.md)

**Then:** the [mini-project](mini-project/) is the week's real build. Finish it before Week 9.

## Deliverable

A notebook that fine-tunes a pretrained model on a non-classification task (token labeling or seq2seq) AND applies LoRA to a model, comparing LoRA's trainable-parameter count and accuracy against full fine-tuning on the same task.

See also: [homework](homework.md) · [quiz](quiz.md) · [resources](resources.md).
