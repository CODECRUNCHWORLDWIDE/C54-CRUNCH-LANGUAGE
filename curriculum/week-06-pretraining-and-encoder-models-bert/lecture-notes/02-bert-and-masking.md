# Lecture 2 — BERT: bidirectional masked-language pretraining

BERT — Bidirectional Encoder Representations from Transformers — is a stack of the encoder blocks you built last week, pretrained with a masked objective. Its innovation was letting a token see *both* directions at once during pretraining, which the previous generation of language models could not do.

## Why bidirectionality is the point

A left-to-right language model predicting the next word can only use *left* context. But understanding a word often needs its *right* context too: in "the man went to the [MASK] to deposit money", the word "money" (to the right of the blank) is the strongest clue that the blank is "bank". BERT's whole design lets a token condition on both sides — which is why its encoder blocks use *unmasked* (full) self-attention, unlike the causal decoder in GPT.

## Masked language modeling (MLM)

But there is a problem: if every token can see every other token, a left-to-right prediction is trivial — the model would just read the answer. BERT's solution: **mask** some tokens and predict *those*. Randomly select ~15% of tokens; replace them (mostly with a special `[MASK]` token, sometimes with a random token, sometimes left unchanged — a detail that reduces train/test mismatch), and train the model to recover the originals from the surrounding bidirectional context.

```
Input:  the man went to the [MASK] to deposit money
Target: predict "bank" at the masked position
```

To fill that blank correctly across millions of examples, the model must learn syntax, semantics, and world knowledge. That is the entire pretraining signal — no human labels, just masked text.

```mermaid
flowchart LR
  A["Input sentence"] --> B["Mask about fifteen percent of tokens"]
  B --> C["Bidirectional encoder full self attention"]
  C --> D["Predict original tokens at masked positions"]
```
*BERT's masked language modeling loop: hide tokens, then recover them from bidirectional context.*

## Next-sentence prediction (and its later removal)

The original BERT added a second objective, **next-sentence prediction** (given two sentences, are they consecutive?), intended to teach discourse relationships. Later work (RoBERTa) showed it was largely unnecessary and that training MLM longer on more data worked better — a good lesson that not every clever-sounding objective earns its keep. You should know NSP existed and that the field moved past it.

## The special tokens do real work

BERT prepends `[CLS]` to every input and separates sentence pairs with `[SEP]`. The final-layer vector at the `[CLS]` position is trained to be a summary of the whole input — it is the vector you attach a classifier head to for sentence-level tasks. `[SEP]` marks boundaries for pair tasks (question/passage, sentence entailment). These are the same special tokens you built into your Week 1 pipeline, now doing their intended job.

## The BERT family

BERT-base is 12 layers, ~110M parameters; BERT-large is 24 layers, ~340M. Descendants matter in practice: **RoBERTa** (better-trained BERT), **DistilBERT** (~40% smaller, ~60% faster, ~97% of the performance — ideal for laptops and this course), **ALBERT** (parameter-sharing), and domain variants like **SciBERT** and **BioBERT**. For your exercises, DistilBERT runs comfortably on a CPU.

**Takeaway:** BERT pretrains a Transformer *encoder* by masking ~15% of tokens and predicting them from bidirectional context — forcing it to learn deep language structure from unlabeled text. Bidirectionality (via full attention + masking) is its core idea, `[CLS]` gives a sentence summary for classification, and DistilBERT makes it laptop-friendly. It is the encoder half of the modern NLP world.
