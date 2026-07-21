# Week 2 — Classical NLP: bag-of-words, TF-IDF & n-grams

> **Goal:** by Sunday you can turn a corpus into bag-of-words and TF-IDF matrices, add n-gram features, train a linear classifier that beats a majority baseline, and explain exactly what these representations capture and what they throw away.

Before you reach for a Transformer, earn the right to. Classical count-based NLP — bag-of-words, TF-IDF, n-grams — is simple, fast, interpretable, and a shockingly strong baseline that modern systems must beat to justify their cost. This week you build that baseline. You will also meet the core weakness these methods share (they ignore word order and meaning), which is precisely the weakness every later technique in this course is designed to fix. A baseline you built by hand is the honest yardstick for everything that follows.

## Learning objectives

By the end of this week, you will be able to:

- **Build** a bag-of-words document-term matrix and explain why it is sparse and high-dimensional.
- **Compute** TF-IDF weighting and explain how it down-weights common words and up-weights distinctive ones.
- **Add** n-gram features to recover a little local word order, and reason about the vocabulary blow-up they cause.
- **Train** a linear classifier (logistic regression / linear SVM) on these features and beat a majority-class baseline.
- **Interpret** the model's learned weights to see which words drive its predictions — and audit them for spurious signal.

## Prerequisites

- The previous week's mini-project, committed and working.

## This week

**Lectures**

1. [Lecture 1 — Bag-of-words: documents as count vectors](lecture-notes/01-bag-of-words.md)
2. [Lecture 2 — TF-IDF: weighting words by how much they distinguish](lecture-notes/02-tfidf.md)
3. [Lecture 3 — N-grams, language models, and the wall classical NLP hits](lecture-notes/03-ngrams-and-limits.md)

**Exercises**

1. [Exercise 1 — Build a bag-of-words matrix by hand, then with sklearn](exercises/exercise-01-bow-matrix.md)
2. [Exercise 2 — TF-IDF and document similarity](exercises/exercise-02-tfidf-and-similarity.md)
3. [Exercise 3 — A classical text classifier that beats the baseline](exercises/exercise-03-classifier-baseline.md)

**Challenges**

1. [Challenge 1 — Read the model's mind, and catch it cheating](challenges/challenge-01-interpret-the-weights.md)
2. [Challenge 2 — Find where bag-of-words breaks](challenges/challenge-02-when-does-tfidf-lose.md)

**Then:** the [mini-project](mini-project/) is the week's real build. Finish it before Week 3.

## Deliverable

A text-classification notebook that builds TF-IDF + n-gram features, trains a linear classifier that beats a majority baseline on held-out data, reports accuracy and macro-F1, and lists the top positive/negative weighted features with a short interpretation.

See also: [homework](homework.md) · [quiz](quiz.md) · [resources](resources.md).
