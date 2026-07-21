# Lecture 1 — Bag-of-words: documents as count vectors

The simplest way to turn a document into a fixed-length vector is to *count* its words. Fix a vocabulary of size `V`; represent a document as a length-`V` vector whose `i`-th entry is the number of times vocabulary word `i` appears. That is the **bag-of-words** (BoW) model, and despite its crudeness it powered a generation of working NLP systems.

```mermaid
flowchart LR
  A["Document text"] --> B["Tokenize into words"]
  B --> C["Count against fixed vocabulary"]
  C --> D["Length V count vector"]
  D --> E["Stack n documents"]
  E --> F["Document term matrix n by V"]
```
*From raw text to a row in the sparse document-term matrix.*

## Why "bag"

A bag has no order. `"dog bites man"` and `"man bites dog"` produce the *identical* BoW vector — both contain {dog:1, bites:1, man:1}. You have thrown word order away entirely. This is the model's defining limitation and, paradoxically, part of why it works: for many tasks (is this review positive? is this email spam?), *which* words appear matters far more than their order, and discarding order makes the representation tiny and robust.

## The document-term matrix

Stack `n` documents as rows and `V` vocabulary words as columns and you get an `n × V` **document-term matrix**. Two facts about it dominate everything:

- It is **high-dimensional**: `V` is easily tens of thousands.
- It is **sparse**: any one document uses a few hundred distinct words, so almost every entry is zero.

Store it as a sparse matrix (`scipy.sparse`), never dense — a dense `50000`-column matrix over `25000` documents is gigabytes of mostly zeros.

```python
from sklearn.feature_extraction.text import CountVectorizer
vec = CountVectorizer(lowercase=True, stop_words="english", min_df=5)
X = vec.fit_transform(docs)     # sparse (n_docs, vocab) matrix of counts
print(X.shape, X.nnz / (X.shape[0]*X.shape[1]))   # shape and density
```

## Vocabulary hygiene

Two knobs control the vocabulary and matter a lot:

- **`min_df`** (minimum document frequency): drop words appearing in fewer than, say, 5 documents. This removes typos and one-off tokens that only add noise and dimensions.
- **Stop words:** extremely common words ("the", "of", "and") carry little topic signal for many tasks; removing them shrinks the matrix. But beware — for sentiment, "not" is a stop word in some lists and it flips meaning. Never remove stop words blindly.

## What BoW captures and misses

- **Captures:** topic and vocabulary. Documents about finance and documents about sports use different words, and BoW sees that cleanly.
- **Misses:** order ("not good"), syntax, and synonymy ("good" and "great" are as unrelated as "good" and "aardvark" — different columns, zero shared meaning). Those misses are exactly what embeddings (Week 3) and sequence models (Week 4) fix.

**Takeaway:** bag-of-words represents a document as a sparse vector of word counts over a fixed vocabulary. It ignores order and meaning but captures topic well, is tiny and interpretable, and is the honest baseline every fancier model must beat. Store it sparse and prune the vocabulary.
