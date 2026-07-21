# Lecture 3 — N-grams, language models, and the wall classical NLP hits

Bag-of-words throws away all order. **N-grams** buy a little of it back — and meeting their limits sets up the entire rest of the course.

## N-grams: contiguous windows

An **n-gram** is a contiguous sequence of `n` tokens. Unigrams are single words; **bigrams** are adjacent pairs ("not good", "New York"); **trigrams** are triples. Add bigram columns to your document-term matrix and suddenly "not good" is its own feature, distinct from "good" — a huge win for sentiment, where negation and multi-word expressions matter.

```python
TfidfVectorizer(ngram_range=(1, 2))   # unigrams AND bigrams
```

## The combinatorial cost

N-grams are not free. The number of *possible* bigrams is `V²`, trigrams `V³`. In practice most never occur, but the vocabulary still explodes, the matrix grows, and higher-order n-grams get sparser and sparser — each specific trigram appears in very few documents, so there is little data to learn its weight. This is the **curse of dimensionality** and the **sparsity** problem, and it caps how much order n-grams can recover. Bigrams and trigrams help; 5-grams rarely pay for themselves.

## N-gram language models

The same idea builds a classical **language model** — a model that assigns probability to text and predicts the next word. Under the Markov assumption, the probability of the next word depends only on the previous `n−1`:

```
P(w_t | w_1 ... w_{t-1}) ≈ P(w_t | w_{t-n+1} ... w_{t-1})
```

Estimate these probabilities by counting n-grams in a corpus (with smoothing, so unseen n-grams do not get probability zero). This is how autocomplete and speech recognition worked for years. But the Markov assumption is exactly the wall: a bigram model cannot connect "keys" to "are" across a long clause, because it only ever looks back one word. Widening the window makes the counts unbearably sparse.

## The wall — and the ladder out

Classical NLP hits a hard ceiling built from two problems it cannot escape:

1. **No notion of similarity.** "good" and "great" are orthogonal columns. The model cannot generalize from one to the other; it must learn each word independently.
2. **No affordable long-range order.** N-grams recover local order at exponential cost and still cannot reach across a sentence.

Both problems have the *same* fix: represent words as **dense vectors** where similar words are close, and use models that **carry context** across long spans. That is the embeddings-and-sequence-models program of Weeks 3–5, and ultimately the Transformer. Everything modern is a response to these two classical limits.

```mermaid
flowchart TD
  A["No notion of similarity"] --> C["Represent words as dense vectors"]
  B["No affordable long range order"] --> D["Models that carry context"]
  C --> E["Embeddings and sequence models"]
  D --> E
  E --> F["Weeks 3 to 5 and the Transformer"]
```
*Both classical limits point to the same fix, which becomes the rest of the course.*

**Takeaway:** n-grams recover local word order and build classical language models, but at exponential vocabulary cost and with hard sparsity limits. Classical NLP cannot represent word *similarity* or affordable *long-range order* — and those two failures are exactly what embeddings, sequence models, and attention exist to fix. Build the baseline, then climb the ladder.
