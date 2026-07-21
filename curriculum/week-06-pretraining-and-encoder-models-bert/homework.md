# Week 6 — Homework

Cement encoders and transfer learning before decoders and generation next week.

## Tasks

- Explain masked language modeling and why bidirectionality would make next-token prediction trivial, in a short paragraph.
- Describe catastrophic forgetting and how the fine-tuning learning rate guards against it.
- Extend your fine-tuning notebook to log and plot a small-data curve (10/50/100% of labels) demonstrating transfer learning's sample efficiency.
- Read the BERT paper abstract and introduction and list its two pretraining objectives and what each was meant to teach.

## Definition of done

A committed repo that fine-tunes a pretrained encoder on a real labeled task, reports test-set accuracy and macro-F1 against majority/TF-IDF/embedding baselines on identical splits with cost noted, demonstrates contextual embeddings resolving polysemy, and includes a short model card stating the model's limits and one probed bias.

Submit by committing your work to your course repo under `week-06/`.
