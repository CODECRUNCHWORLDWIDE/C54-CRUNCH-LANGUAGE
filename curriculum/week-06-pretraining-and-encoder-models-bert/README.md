# Week 6 — Pretraining & encoder models (BERT)

> **Goal:** by Sunday you can explain masked-language-model pretraining, extract BERT's contextual embeddings and see them resolve word-sense ambiguity, and fine-tune a pretrained BERT to beat your classical baseline on a real classification task.

You built the Transformer encoder from scratch last week. This week you meet the model that made it famous: **BERT** (Devlin et al., 2018), a stack of encoder blocks pretrained on a mountain of unlabeled text with a clever self-supervised objective — **masked language modeling**. The payoff is the **pretrain-then-fine-tune** paradigm that redrew the whole field: instead of training a model from scratch for your tiny labeled dataset, you download one that already learned language from billions of words and cheaply adapt it. You will also see BERT produce **contextual** embeddings that finally solve the 'bank' problem from Week 3 — the same word gets different vectors in different sentences.

## Learning objectives

By the end of this week, you will be able to:

- **Explain** self-supervised pretraining and why unlabeled text is the key to modern NLP.
- **Describe** BERT's masked-language-modeling and next-sentence objectives and why bidirectionality matters.
- **Extract** contextual embeddings from BERT and show the same word getting sense-dependent vectors.
- **Fine-tune** a pretrained BERT on a downstream classification task with Hugging Face.
- **Compare** fine-tuned BERT against your classical and embedding baselines honestly on held-out data.

## Prerequisites

- The previous week's mini-project, committed and working.

## This week

**Lectures**

1. [Lecture 1 — Pretraining: learning language from unlabeled text](lecture-notes/01-pretraining-paradigm.md)
2. [Lecture 2 — BERT: bidirectional masked-language pretraining](lecture-notes/02-bert-and-masking.md)
3. [Lecture 3 — Fine-tuning BERT and reading its contextual embeddings](lecture-notes/03-finetuning-bert.md)

**Exercises**

1. [Exercise 1 — See contextual embeddings disambiguate a word](exercises/exercise-01-contextual-embeddings.md)
2. [Exercise 2 — Fine-tune DistilBERT for classification](exercises/exercise-02-finetune-distilbert.md)
3. [Exercise 3 — BERT vs your baselines, honestly](exercises/exercise-03-honest-comparison.md)

**Challenges**

1. [Challenge 1 — When does a domain-pretrained model win?](challenges/challenge-01-domain-bert.md)
2. [Challenge 2 — Probe what a pretrained model learned](challenges/challenge-02-probe-what-bert-knows.md)

**Then:** the [mini-project](mini-project/) is the week's real build. Finish it before Week 7.

## Deliverable

A notebook that fine-tunes a pretrained BERT (or DistilBERT) on a real classification task, beats the Week 2 TF-IDF baseline on the same test split, and includes a demonstration of contextual embeddings disambiguating a polysemous word across two sentences.

See also: [homework](homework.md) · [quiz](quiz.md) · [resources](resources.md).
