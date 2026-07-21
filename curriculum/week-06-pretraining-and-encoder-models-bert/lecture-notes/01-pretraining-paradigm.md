# Lecture 1 — Pretraining: learning language from unlabeled text

The single biggest shift in modern NLP is not an architecture — it is a *training paradigm*. Before ~2018, you trained a model from scratch on your labeled dataset. After, you download a model already pretrained on enormous unlabeled text and adapt it. This lecture explains why that change was so decisive.

## The labeled-data bottleneck

Labeled data is expensive: someone must read each example and annotate it. Most real tasks have a few thousand labels at most. A Transformer has millions of parameters. Training that many parameters on that little data overfits catastrophically — the model memorizes instead of learning language. For years this bottleneck capped NLP progress.

## Self-supervision: labels for free

Unlabeled text, by contrast, is nearly infinite — the whole web, all of Wikipedia, thousands of books. **Self-supervised learning** manufactures a training signal from that raw text with no human annotation: hide part of the text and train the model to predict it. The "label" is just the hidden word, which you already have. Two families of self-supervised objective dominate:

- **Masked language modeling** (BERT): blank out some tokens and predict them from *both* sides of context.
- **Causal language modeling** (GPT, Week 7): predict the next token from everything before it.

Either way, to predict held-out words well, the model is *forced* to learn grammar, facts, word senses, and a great deal about how the world is described — all from raw text. That learned knowledge lives in its weights.

## Transfer learning: pretrain once, adapt many times

The paradigm has two phases:

1. **Pretraining** (done once, expensively, by whoever released the model): train on billions of words of unlabeled text with a self-supervised objective. This produces general language competence.
2. **Fine-tuning** (done by you, cheaply): take the pretrained weights and continue training on your small labeled dataset for your specific task. Because the model already understands language, it needs only a little task-specific data to specialize.

This is **transfer learning**, and it is why a hobbyist with 2,000 labeled reviews can now beat what used to require a research lab. You are transferring the language knowledge learned from billions of words into your tiny problem.

```mermaid
flowchart TD
  A["Billions of unlabeled words"] --> B["Pretraining self supervised objective"]
  B --> C["Pretrained model general language knowledge"]
  C --> D["Fine tuning on your small labeled data"]
  D --> E["Task specific model"]
```
*Pretrain once on unlabeled text, then fine-tune cheaply for your specific task.*

## Why it works so well

A pretrained model starts fine-tuning from a representation where "excellent" and "superb" are already close, negation is already partly understood, and syntax is already encoded. Your labeled data does not have to teach English from scratch; it only has to teach the *mapping* from that rich representation to your labels. The result: far less data needed, far higher accuracy, far faster convergence.

## The honest caveat

Pretrained models inherit everything about their pretraining corpus — its biases, its factual errors, its blind spots, its temporal cutoff. A model pretrained on 2018 web text has 2018's biases and knows nothing after 2018. Transfer learning transfers the good and the bad. This is why Week 11's evaluation and bias auditing is not optional: you are building on a foundation you did not inspect, so you must inspect what you build.

**Takeaway:** self-supervised pretraining turns near-infinite unlabeled text into general language knowledge by predicting hidden words; fine-tuning cheaply adapts that knowledge to your small labeled task. This pretrain-then-fine-tune paradigm broke the labeled-data bottleneck and defines modern NLP — but it transfers the pretraining corpus's flaws along with its strengths.
