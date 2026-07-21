# Exercise 3 — A classical text classifier that beats the baseline

**Goal:** train the honest baseline every later model must beat.

## Tasks

1. On a labeled text dataset (e.g. sentiment, topic, or spam), make a train/validation/test split. Compute the **majority-class baseline** accuracy — the score from always predicting the most common label.
2. Build TF-IDF features with `ngram_range=(1,2)` and train a logistic regression (or linear SVM).
3. Report accuracy **and macro-F1** on the test set. Confirm you beat the majority baseline by a clear margin.
4. Add and remove bigrams (`(1,1)` vs `(1,2)`) and report the difference. Did local order help?

## Deliverable

A notebook with a results table (baseline vs your model, accuracy and macro-F1) and the unigram-vs-bigram comparison. This number is your yardstick for the whole course — save it.
