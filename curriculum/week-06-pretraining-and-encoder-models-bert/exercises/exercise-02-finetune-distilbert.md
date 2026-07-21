# Exercise 2 — Fine-tune DistilBERT for classification

**Goal:** run the pretrain-then-fine-tune paradigm end to end.

## Tasks

1. Load your Week 2 labeled dataset (same train/val/test split). Tokenize with the model's tokenizer, with truncation to a max length you justify.
2. Load `AutoModelForSequenceClassification` (DistilBERT) with the right `num_labels`. Fine-tune with the `Trainer`, learning rate ~2e-5, 2–4 epochs, evaluating each epoch.
3. Report accuracy and macro-F1 on the **test** split (evaluated once).
4. Plot training vs validation loss; identify whether you are under- or over-fitting and adjust epochs accordingly.

## Deliverable

A notebook with a fine-tuned model and its test metrics. Save the number — Exercise 3 compares it head-to-head with your classical baseline.
