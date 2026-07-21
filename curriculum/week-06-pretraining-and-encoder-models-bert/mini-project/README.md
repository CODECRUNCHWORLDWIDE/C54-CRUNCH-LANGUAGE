# Mini-Project — Fine-Tune BERT and Earn the Comparison

## Brief

Run the paradigm that defines modern applied NLP — pretrain-then-fine-tune — and hold it to the honesty standard the whole course demands: measured against real baselines, with cost and limitations named.

## Requirements

1. **Fine-tune** a pretrained encoder (DistilBERT/BERT/RoBERTa) on a real labeled dataset with a fixed train/val/test split.
2. **Compare** on the same test split and metrics against majority, TF-IDF (Week 2), and embedding-average (Week 3) baselines, with approximate cost (time, size, latency) for each.
3. **Contextual embeddings:** demonstrate a polysemous word getting sense-specific vectors, contrasted with a static embedding.
4. **Model card:** intended use, training data and its provenance/license, test metrics, at least one probed bias or failure mode, and a "do not use for" line.
5. **Reproducibility:** one script/notebook, fixed seeds, saved model.

## Stretch

- Try a domain-pretrained checkpoint if your data is specialized, and report whether it helped (Challenge 1).
- Add a small-data curve: fine-tune on 10%, 50%, 100% of labels and plot accuracy vs data size to show transfer learning's sample efficiency.

## What you're proving

You can wield the pretrain-then-fine-tune paradigm and *justify* it — showing exactly when a 100M-parameter model is worth its cost over a linear baseline, and naming what it inherited from its pretraining. That judgment, not the mere ability to call `.train()`, is what makes you dangerous in the good way.
