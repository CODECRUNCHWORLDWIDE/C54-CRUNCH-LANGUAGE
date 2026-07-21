# Lecture 2 — TF-IDF: weighting words by how much they distinguish

Raw counts have a problem: the most frequent words ("the", "is", "a") dominate every document vector while carrying the least information. TF-IDF fixes this with a simple, powerful idea — weight a word by how *distinctive* it is, not just how often it appears.

## Two factors, multiplied

TF-IDF = **term frequency** × **inverse document frequency**.

- **Term frequency (TF):** how often word `t` appears in document `d`. Often dampened with a log (`1 + log(count)`) because the tenth occurrence of a word adds less than the second.
- **Inverse document frequency (IDF):** how rare word `t` is *across the whole corpus*:

```
idf(t) = log( N / df(t) )
```

where `N` is the number of documents and `df(t)` is how many documents contain `t`. A word in every document (`df = N`) gets `idf = log(1) = 0` — killed. A word in a handful of documents gets a large IDF — amplified.

Multiply them: `tfidf(t, d) = tf(t, d) · idf(t)`. A word scores high only if it is frequent *in this document* and rare *across the corpus* — i.e. it is distinctive to this document. That is exactly the signal a classifier or a search engine wants.

```mermaid
flowchart LR
  A["Word t in document d"] --> B["Term frequency TF"]
  A --> C["Inverse document frequency IDF"]
  B --> D["Multiply"]
  C --> D
  D --> E["TFIDF score"]
```
*TF-IDF multiplies how often a word appears here by how rare it is everywhere.*

```python
from sklearn.feature_extraction.text import TfidfVectorizer
vec = TfidfVectorizer(sublinear_tf=True, min_df=5, ngram_range=(1,2))
X = vec.fit_transform(docs)     # sparse TF-IDF matrix
```

## Why IDF is a log

Document frequencies span orders of magnitude (a word in 1 document vs. 10,000). The log compresses that range so a word that is 10× rarer is *additively* more important, not 10× more important. It is the same instinct as measuring sound in decibels.

## TF-IDF is still bag-of-words

Crucially, TF-IDF changes the *weights* on the columns, not the *structure*. It is still a bag — still orderless, still one column per word, still blind to synonymy. It just makes the numbers far more useful for downstream tasks. For information retrieval and text classification it was the dominant representation for two decades, and it remains a strong, cheap baseline and a common component in retrieval systems (you will meet it again in Week 10's hybrid retrieval).

## L2 normalization

TF-IDF vectors are usually **L2-normalized** (scaled to unit length) so that long and short documents are comparable and cosine similarity between two documents is just their dot product. This is why TF-IDF pairs so naturally with cosine similarity for finding related documents.

**Takeaway:** TF-IDF weights each word by term frequency times inverse document frequency, so distinctive words dominate and ubiquitous words vanish. It is bag-of-words with far better numbers — still orderless and meaning-blind, but a strong, interpretable baseline for classification and retrieval.
