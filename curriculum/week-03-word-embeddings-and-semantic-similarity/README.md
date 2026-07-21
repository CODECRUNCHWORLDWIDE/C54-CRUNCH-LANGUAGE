# Week 3 — Word embeddings & semantic similarity

> **Goal:** by Sunday you can train and load word embeddings, measure semantic similarity with cosine distance, solve word-analogy problems, and audit an embedding space for the social biases it has absorbed from its training corpus.

Classical NLP's fatal flaw was that 'good' and 'great' were orthogonal — no notion of similarity. **Embeddings** fix this by giving every word a dense vector, learned so that words used in similar contexts land near each other. This is the single most important idea in the first half of the course: once words are vectors, meaning becomes geometry — similarity is distance, and even analogies become arithmetic. But the same training that captures 'king is to queen as man is to woman' also captures society's biases verbatim, so this week you also learn to measure and report them. Meaning as geometry is powerful and it is not neutral.

## Learning objectives

By the end of this week, you will be able to:

- **Explain** the distributional hypothesis and how it turns context into meaning.
- **Train** word embeddings (word2vec-style skip-gram or via a count-based method) on a corpus and inspect them.
- **Measure** semantic similarity with cosine similarity and retrieve a word's nearest neighbors.
- **Solve** word-analogy tasks with vector arithmetic and explain when the trick works and when it fails.
- **Audit** an embedding space for gender, racial, or other social bias and report it responsibly.

## Prerequisites

- The previous week's mini-project, committed and working.

## This week

**Lectures**

1. [Lecture 1 — The distributional hypothesis: meaning from context](lecture-notes/01-distributional-hypothesis.md)
2. [Lecture 2 — Training embeddings: skip-gram and negative sampling](lecture-notes/02-word2vec-and-training.md)
3. [Lecture 3 — Cosine similarity, analogies, and the bias in the mirror](lecture-notes/03-similarity-analogies-bias.md)

**Exercises**

1. [Exercise 1 — Load pretrained embeddings and explore the space](exercises/exercise-01-load-and-explore.md)
2. [Exercise 2 — Word analogies by vector arithmetic](exercises/exercise-02-analogies.md)
3. [Exercise 3 — Train embeddings on a domain corpus](exercises/exercise-03-train-your-own.md)

**Challenges**

1. [Challenge 1 — Audit an embedding space for social bias](challenges/challenge-01-bias-audit.md)
2. [Challenge 2 — Beat your Week 2 baseline with embeddings](challenges/challenge-02-embedding-classifier.md)

**Then:** the [mini-project](mini-project/) is the week's real build. Finish it before Week 4.

## Deliverable

A notebook that loads or trains word embeddings, retrieves nearest neighbors and solves analogies for a set of probe words, and includes a bias audit measuring and reporting at least one social bias axis with a written interpretation.

See also: [homework](homework.md) · [quiz](quiz.md) · [resources](resources.md).
