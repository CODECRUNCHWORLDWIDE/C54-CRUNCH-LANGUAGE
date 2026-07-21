# Week 6 — Quiz

Ten questions. Answer key below.

**1. Self-supervised pretraining is powerful because it:**

- A. Manufactures a training signal from near-infinite unlabeled text
- B. Needs more labels than supervised learning
- C. Only works on images
- D. Requires no compute

**2. BERT is pretrained with masked language modeling, which means it:**

- A. Predicts the next token left-to-right
- B. Blanks out ~15% of tokens and predicts them from both-side context
- C. Sorts sentences
- D. Translates text

**3. BERT uses bidirectional (unmasked) self-attention because:**

- A. It is faster
- B. It cannot generate text otherwise
- C. Decoders require it
- D. Understanding a token often needs both left and right context

**4. The pretrain-then-fine-tune paradigm helps small-data tasks by:**

- A. Adding more labels automatically
- B. Transferring general language knowledge learned from huge unlabeled corpora
- C. Removing the need for a test set
- D. Shrinking the model

**5. BERT's [CLS] token is used to:**

- A. Separate the vocabulary
- B. Encode positions
- C. Mark padding
- D. Provide a whole-input summary vector for sentence-level classification

**6. A contextual embedding differs from a Week-3 static embedding because it:**

- A. Gives the same word different vectors depending on its sentence
- B. Ignores context
- C. Cannot be fine-tuned
- D. Is always shorter

**7. The recommended learning rate for fine-tuning BERT is small (e.g. 2e-5) because:**

- A. Large steps would destroy the useful pretrained weights (catastrophic forgetting)
- B. The GPU is slow
- C. It increases epochs
- D. It is required by the tokenizer

**8. DistilBERT is useful in this course mainly because it:**

- A. Is much smaller and faster while keeping most of BERT's performance
- B. Needs no tokenizer
- C. Only runs on GPUs
- D. Is more accurate than BERT-large

**9. Compared to fine-tuning, feature extraction (frozen BERT) is:**

- A. The same thing
- B. Always better
- C. Cheaper but usually slightly weaker
- D. Impossible

**10. A fair claim about fine-tuned BERT on your task requires:**

- A. Reporting only that you used BERT
- B. Training-set accuracy
- C. No baseline
- D. Comparing to baselines on the same test split with metrics and cost

---

## Answer key

1. **A. Manufactures a training signal from near-infinite unlabeled text** — Predicting hidden words creates free labels, breaking the labeled-data bottleneck.
2. **B. Blanks out ~15% of tokens and predicts them from both-side context** — Masking enables bidirectional context without the model trivially reading the answer.
3. **D. Understanding a token often needs both left and right context** — Right context (e.g. 'money' after a blank) is often the key clue; encoders exploit both sides.
4. **B. Transferring general language knowledge learned from huge unlabeled corpora** — Fine-tuning only has to learn the mapping to labels, not English from scratch.
5. **D. Provide a whole-input summary vector for sentence-level classification** — A classifier head is attached to the final [CLS] representation.
6. **A. Gives the same word different vectors depending on its sentence** — Self-attention blends each token with its actual context, resolving polysemy like 'bank'.
7. **A. Large steps would destroy the useful pretrained weights (catastrophic forgetting)** — The pretrained weights are already good; you nudge them, not overwrite them.
8. **A. Is much smaller and faster while keeping most of BERT's performance** — ~40% smaller and ~60% faster at ~97% performance makes it laptop-friendly.
9. **C. Cheaper but usually slightly weaker** — Freezing BERT and training only a head is fast but typically loses some accuracy vs full fine-tuning.
10. **D. Comparing to baselines on the same test split with metrics and cost** — 'We used BERT' is not a result; a measured, cost-aware comparison on held-out data is.
