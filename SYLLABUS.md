# C54 · Crunch Language — Syllabus

> A free, open-source 12-week course that builds modern natural-language processing from tokens up — preprocessing, embeddings, sequence models, attention, Transformers, BERT and GPT, fine-tuning, prompting, retrieval-augmented generation, evaluation and safety — every idea coded in PyTorch and Hugging Face before you trust it.

**School:** Artificial Intelligence · **Level:** Advanced · **Duration:** ~336 hours over 12 weeks

## Prerequisites

- Comfortable Python: functions, classes, comprehensions, NumPy arrays. ([C1 Crunch Convos](../C1-Code-Crunch-Convos/) or equivalent.)
- Deep-learning basics: tensors, gradient descent, backprop, and training a network. [C53 Crunch Nets](../C53-CRUNCH-NETS/) is the ideal prerequisite; equivalent experience is fine.
- High-school algebra and comfort with the word "vector". We teach the NLP-specific math you need.
- A machine with 8 GB RAM and Python 3.11+. A GPU is optional; every core exercise runs on CPU.

## Grading & completion

You complete C54 · Crunch Language by finishing the twelve weekly mini-projects and
the Week 12 capstone. There is no proctored exam; the quizzes are for you. Each
week's mini-project has a **Definition of Done** — meet it before moving on.

## Weekly plan

| # | Week | Core objectives |
|---|------|-----------------|
| 1 | Week 1 — Text as data: tokenization & preprocessing | **Set up** a reproducible Python + Hugging Face environment and load a text corpus into memory., **Normalize** raw text deliberately — case, Unicode, whitespace, punctuation — and justify each decision., **Tokenize** text three ways (whitespace, word-level, subword/BPE) and compare their vocabularies and sequence lengths. |
| 2 | Week 2 — Classical NLP: bag-of-words, TF-IDF & n-grams | **Build** a bag-of-words document-term matrix and explain why it is sparse and high-dimensional., **Compute** TF-IDF weighting and explain how it down-weights common words and up-weights distinctive ones., **Add** n-gram features to recover a little local word order, and reason about the vocabulary blow-up they cause. |
| 3 | Week 3 — Word embeddings & semantic similarity | **Explain** the distributional hypothesis and how it turns context into meaning., **Train** word embeddings (word2vec-style skip-gram or via a count-based method) on a corpus and inspect them., **Measure** semantic similarity with cosine similarity and retrieve a word's nearest neighbors. |
| 4 | Week 4 — Sequence models for NLP (RNN/LSTM, seq2seq) | **Implement** a recurrent neural network that maintains a hidden state across a token sequence., **Explain** the vanishing/exploding gradient problem in RNNs and why it limits long-range memory., **Build** an LSTM (or GRU) and explain how its gates preserve gradient flow over long sequences. |
| 5 | Week 5 — Attention & Transformers for language | **Explain** self-attention as queries, keys, and values, and why it removes the sequential bottleneck., **Implement** scaled dot-product attention from scratch and verify it against a reference., **Build** multi-head attention and explain what multiple heads buy you. |
| 6 | Week 6 — Pretraining & encoder models (BERT) | **Explain** self-supervised pretraining and why unlabeled text is the key to modern NLP., **Describe** BERT's masked-language-modeling and next-sentence objectives and why bidirectionality matters., **Extract** contextual embeddings from BERT and show the same word getting sense-dependent vectors. |
| 7 | Week 7 — Decoder models & text generation (GPT-style) | **Explain** causal (autoregressive) language modeling and how masked attention enforces it., **Train** a small GPT-style decoder and generate text from it., **Implement** decoding strategies: greedy, beam search, temperature, top-k, and top-p (nucleus) sampling. |
| 8 | Week 8 — Fine-tuning & transfer for NLP tasks | **Fine-tune** pretrained models across task shapes: sequence classification, token classification, and seq2seq., **Apply** parameter-efficient fine-tuning (LoRA / adapters) and explain why it works and when to use it., **Explain** instruction tuning and how it converts a base language model into an instruction-follower. |
| 9 | Week 9 — Prompting & in-context learning | **Explain** in-context learning and how zero-shot and few-shot prompting differ from fine-tuning., **Design** prompts with clear instructions, few-shot examples, and reliable output structure., **Apply** chain-of-thought prompting and explain when step-by-step reasoning helps. |
| 10 | Week 10 — Retrieval-augmented generation (RAG) | **Explain** why RAG grounds generation and reduces hallucination compared to relying on parametric memory., **Build** a retrieval pipeline: chunk documents, embed them, and index them in a vector store., **Retrieve** relevant passages with semantic (dense) search and combine them with a generator to answer. |
| 11 | Week 11 — Evaluation, safety, bias & hallucination | **Select** and compute appropriate metrics for classification (F1, per-class, calibration) and generation (BLEU/ROUGE, and their limits)., **Explain** why automatic generation metrics correlate weakly with human judgment and when to use human or LLM-as-judge evaluation., **Audit** a model for bias by measuring performance and behavior disparities across groups. |
| 12 | Week 12 — Capstone: build & ship an NLP application | **Scope** an NLP project that finishes — a problem narrow enough to complete and clear enough to evaluate., **Build** a working system end to end that beats a documented baseline on held-out data., **Evaluate** it honestly with task-appropriate metrics and a bias/hallucination audit. |

## Capstone

In Week 12 you design, build, evaluate, and ship one NLP application end to end on a problem you choose: frame the task, assemble and clean a corpus you are allowed to use, build a system (a fine-tuned classifier, a generator, or a retrieval-augmented question-answerer) that beats a documented baseline, evaluate it honestly with task-appropriate metrics and a bias-and-hallucination probe, then serve it behind a small API with a model card. The deliverable is a repository someone else can clone, run, and trust.

---

_Part of [Code Crunch Worldwide](https://github.com/CODECRUNCHWORLDWIDE)._
