# C54 · Crunch Language

> A free, open-source 12-week course that builds modern natural-language processing from tokens up — preprocessing, embeddings, sequence models, attention, Transformers, BERT and GPT, fine-tuning, prompting, retrieval-augmented generation, evaluation and safety — every idea coded in PyTorch and Hugging Face before you trust it.

[![License: GPL v3](https://img.shields.io/badge/License-GPL%20v3-blue.svg)](LICENSE)
[![Python · PyTorch · Hugging Face](https://img.shields.io/badge/stack-Python_·_PyTorch_·_HuggingFace-0EA5E9.svg)](#stack)
[![Built in the open](https://img.shields.io/badge/built-in%20the%20open-0EA5E9.svg)](https://github.com/CODECRUNCHWORLDWIDE)

C54 is a Tier-2 natural-language-processing course, sized long (12 weeks) because it goes the whole distance — from "how do you even turn a sentence into numbers?" to fine-tuning encoder models, generating text with decoder models, prompting large language models, grounding them with retrieval, and evaluating all of it for quality, bias, and hallucination. You will **tokenize by hand**, **train embeddings**, **implement self-attention from scratch**, and **fine-tune a real pretrained Transformer** before you lean on any high-level API, so a language model is never a black box you merely call. Everything is in **Python + PyTorch + Hugging Face**, runs on a laptop CPU (a GPU only speeds it up), and pairs naturally with [C53 Crunch Nets](../C53-CRUNCH-NETS/) for the deep-learning foundations, [C5 Crunch AI & Data Science](../C5-CRUNCH-AI-DATA-SCIENCE/) for the data work, and [C28 Crunch MLOps](../C28-CRUNCH-MLOPS/) for shipping what you build.

---

## Pathway summary

- **Full-time:** 12 weeks · ~28 hrs/week · ~336 hours
- **Working-engineer pace:** 6 months · ~14 hrs/week
- **Evening pace:** 12 months · ~7 hrs/week

See [`SYLLABUS.md`](SYLLABUS.md).

---

## What you will be able to do at the end of 12 weeks

- **Turn text into tensors:** tokenize, normalize, and build vocabularies — and explain what every preprocessing choice throws away.
- **Build classical baselines:** represent documents with bag-of-words, TF-IDF, and n-grams, and beat a strong baseline before reaching for deep learning.
- **Train and read embeddings:** build word vectors, measure semantic similarity, and audit them for the biases they encode.
- **Build sequence models:** implement RNNs, LSTMs, and a seq2seq model, and explain why long-range dependencies break them.
- **Implement attention and a Transformer:** code scaled dot-product self-attention and a working Transformer block from scratch.
- **Use encoder and decoder models:** fine-tune BERT for classification and generate text with a GPT-style decoder, understanding pretraining objectives.
- **Fine-tune and transfer:** adapt a pretrained model to a new task with full and parameter-efficient fine-tuning.
- **Prompt and ground LLMs:** design prompts, use in-context learning, and build a retrieval-augmented generation system that cites its sources.
- **Evaluate honestly:** measure NLP systems with the right metrics, and probe for bias, toxicity, and hallucination.
- **Ship an NLP application:** package a model behind an API with a model card that names its limits and failure modes.

---

## The 12 weeks

| # | Week | Focus |
|---|------|-------|
| 1 | [Week 1 — Text as data: tokenization & preprocessing](curriculum/week-01-text-as-data-tokenization-and-preprocessing/) | Turn raw text into tokens and IDs; understand what every preprocessing choice discards. |
| 2 | [Week 2 — Classical NLP: bag-of-words, TF-IDF & n-grams](curriculum/week-02-classical-nlp-bag-of-words-tfidf-ngrams/) | Represent documents as count vectors; build a strong classical baseline before deep learning. |
| 3 | [Week 3 — Word embeddings & semantic similarity](curriculum/week-03-word-embeddings-and-semantic-similarity/) | Replace one-hot columns with dense vectors where similar words sit close; measure and audit them. |
| 4 | [Week 4 — Sequence models for NLP (RNN/LSTM, seq2seq)](curriculum/week-04-sequence-models-rnn-lstm-seq2seq/) | Read text in order with a recurrent memory; build seq2seq; feel why long-range dependence breaks it. |
| 5 | [Week 5 — Attention & Transformers for language](curriculum/week-05-attention-and-transformers-for-language/) | Implement scaled dot-product self-attention and a Transformer block from scratch. |
| 6 | [Week 6 — Pretraining & encoder models (BERT)](curriculum/week-06-pretraining-and-encoder-models-bert/) | Understand masked-language pretraining; use BERT's contextual embeddings; fine-tune it for a task. |
| 7 | [Week 7 — Decoder models & text generation (GPT-style)](curriculum/week-07-decoder-models-and-text-generation-gpt/) | Understand causal language modeling; build a tiny GPT; master decoding strategies for generation. |
| 8 | [Week 8 — Fine-tuning & transfer for NLP tasks](curriculum/week-08-fine-tuning-and-transfer-for-nlp-tasks/) | Adapt pretrained models to many task shapes; use parameter-efficient fine-tuning (LoRA) and instruction tuning. |
| 9 | [Week 9 — Prompting & in-context learning](curriculum/week-09-prompting-and-in-context-learning/) | Steer LLMs with prompts and examples; use zero/few-shot and chain-of-thought; measure prompt sensitivity. |
| 10 | [Week 10 — Retrieval-augmented generation (RAG)](curriculum/week-10-retrieval-augmented-generation-rag/) | Ground a generator in retrieved documents; build embed→index→retrieve→generate with citations. |
| 11 | [Week 11 — Evaluation, safety, bias & hallucination](curriculum/week-11-evaluation-safety-bias-and-hallucination/) | Measure NLP systems with the right metrics; probe for bias, toxicity, and hallucination before shipping. |
| 12 | [Week 12 — Capstone: build & ship an NLP application](curriculum/week-12-capstone-build-and-ship-an-nlp-application/) | Design, build, evaluate, and ship one NLP application end to end, with a model card and a served API. |

---

## Stack

**Python 3.11+**, **PyTorch 2.x**, and the **Hugging Face** stack (`transformers`, `datasets`, `tokenizers`, `sentence-transformers`), plus **scikit-learn**, **NumPy**, and **matplotlib**. Corpora are small and public (movie reviews, news headlines, tiny text collections) so everything runs on a CPU in minutes; a GPU (local or a free cloud notebook) is optional. For the large-language-model weeks you can use a small open model that runs locally, or a hosted API — the concepts are identical either way. No paid tools are required to complete the course.

## How each week is structured

Every week ships the same parts: **lecture notes** (the ideas), **exercises**
(guided, one concept each), **challenges** (open-ended, you make the calls), a
**mini-project** (the week's real build), a **quiz** (check yourself), and
**homework + resources**. Do them in that order.

## Ethics & honest practice

Language models speak in a human voice, which makes their failures uniquely easy to trust. Four rules run through this course: **(1) Measure on held-out text** — a metric on data the model trained on is not a result. **(2) A fluent answer is not a correct answer** — generation models hallucinate confidently, so you verify and, where possible, ground and cite. **(3) Audit for bias** — models learn the prejudices in their corpora; you test for that and report it. **(4) Respect provenance, consent, and copyright** — you train and retrieve only on text you are allowed to use, and you label machine-generated output as machine-generated. Fluency without honesty is not skill.

---

_Part of [Code Crunch Worldwide](https://github.com/CODECRUNCHWORLDWIDE) — free, open-source, built in the open._
