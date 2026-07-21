# Lecture 1 — The distributional hypothesis: meaning from context

How can a machine learn what a word *means* from raw text, with no dictionary? The answer is one of the most productive ideas in the history of linguistics, captured in a famous line: "You shall know a word by the company it keeps" (Firth, 1957). This is the **distributional hypothesis** — words that appear in similar contexts tend to have similar meanings.

## Why it works

Consider "tejuino" — a word you likely do not know. Now read: "A bottle of tejuino is on the table"; "Everybody likes tejuino"; "tejuino makes you drunk"; "we make tejuino from corn." Without a definition, you have inferred that tejuino is a corn-based alcoholic drink — purely from the contexts it appears in. A machine can do the same at scale: if "cat" and "dog" both appear near "pet", "vet", "feed", and "fur", their context profiles are similar, so they should get similar representations.

## From contexts to vectors

The oldest form is a **co-occurrence matrix**: count how often each word appears near each other word within a window. Each word's row is a (very long, sparse) context vector. Words with similar rows are similar. This works but the vectors are huge and sparse — the same curse as bag-of-words.

The breakthrough was to **compress** these context statistics into short, *dense* vectors — say 100 to 300 numbers per word — that preserve the similarity structure. These dense vectors are **word embeddings**. Two families produce them:

- **Count-based** (e.g. GloVe): factorize a global co-occurrence matrix so that the dot product of two word vectors approximates the log of how often they co-occur.
- **Prediction-based** (e.g. word2vec): train a tiny neural network to predict a word from its context (or context from a word); the network's learned weight vectors *are* the embeddings.

Both arrive at the same place: a geometric space where distance encodes similarity.

```mermaid
flowchart TD
  A["Raw text corpus"] --> B["Co-occurrence counts"]
  B --> C["Compress to dense vectors"]
  C --> D["Count based - GloVe"]
  C --> E["Prediction based - word2vec"]
  D --> F["Word embeddings"]
  E --> F
```
*Two different routes from raw text co-occurrence to the same dense embedding space.*

## What "dense" buys you

In bag-of-words, "good" is `[0,...,1,...,0]` and "great" is a different one-hot — their dot product is exactly zero, so the model sees no relationship. As embeddings, "good" and "great" are nearby points, so a model can *generalize* from one to the other. A classifier that learned "good" predicts positive sentiment now handles "great", "excellent", and "superb" for free, because they are close in the space. This generalization is why embeddings transformed NLP.

## The dimensions are not labeled

A 300-dimensional embedding does not have an axis for "royalty" or "gender" that you can read off. The structure is *distributed* across all dimensions. You interpret the space through *relationships* — distances and directions — not individual coordinates. That is why every tool this week (cosine similarity, nearest neighbors, analogies) is about relations between vectors, not the vectors' raw values.

**Takeaway:** the distributional hypothesis says meaning comes from context, so words in similar contexts get similar vectors. Embeddings compress co-occurrence statistics into short dense vectors where similarity is geometric distance — which lets models generalize across related words, the exact thing bag-of-words could not do.
