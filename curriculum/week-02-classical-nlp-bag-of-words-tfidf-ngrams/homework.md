# Week 2 — Homework

Cement the classical baseline before embeddings replace one-hot columns with dense vectors next week.

## Tasks

- Derive by hand the TF-IDF weight of a word that appears 3 times in a document, in a corpus of 100 documents where the word appears in 10 of them (state your TF and IDF formulas).
- Explain in writing why removing stop words can help topic classification but hurt sentiment classification, with a concrete example.
- Extend your mini-project to also try a Naive Bayes classifier and compare it to logistic regression on the same features.
- Read the TF-IDF and text-classification sections in the scikit-learn user guide (resources) and note two options you did not use and what they do.

## Definition of done

A committed repo that builds TF-IDF + n-gram features on a labeled corpus, trains a linear classifier, reports accuracy and macro-F1 on a held-out test set beating the majority baseline, lists top weighted features with interpretation, and includes at least three documented error cases that motivate deep learning — all reproducible from one script.

Submit by committing your work to your course repo under `week-02/`.
