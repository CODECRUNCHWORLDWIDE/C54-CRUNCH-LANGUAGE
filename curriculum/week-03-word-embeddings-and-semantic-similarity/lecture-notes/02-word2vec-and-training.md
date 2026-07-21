# Lecture 2 — Training embeddings: skip-gram and negative sampling

Word2vec (Mikolov et al., 2013) is the classic recipe for learning embeddings by prediction. Understanding it demystifies every embedding you will ever use, because the modern contextual embeddings from Transformers are the same idea scaled up.

## Skip-gram: predict the context from the word

The **skip-gram** objective: given a center word, predict the words around it. Slide a window over the corpus; for each center word `w` and each nearby context word `c`, train so the model assigns high probability to the true `(w, c)` pairs. Each word gets a vector; the training signal pushes vectors of words that share contexts together.

Formally, the probability of context word `c` given center `w` uses a softmax over the whole vocabulary — which is far too expensive (a sum over tens of thousands of words per step). Two tricks make it tractable.

## Negative sampling: the key efficiency trick

Instead of the full softmax, reframe as binary classification: is this `(word, context)` pair a *real* co-occurrence or a *fake* one? For each true pair, draw a handful of **negative** pairs by pairing the center word with random words from the vocabulary. Train the model to score real pairs high and random pairs low:

```
maximize   log σ(v_c · v_w)  +  Σ_{k negatives} log σ(−v_{n_k} · v_w)
```

This replaces a sum over the whole vocabulary with a sum over ~5–20 negatives — a massive speedup — and it works beautifully. Negatives are sampled with a frequency-smoothed distribution so common words are not over-sampled.

```mermaid
flowchart LR
  A["Center word"] --> B["True context pair"]
  A --> C["Sampled negative pairs"]
  B --> D["Score pair high"]
  C --> E["Score pair low"]
  D --> F["Update word vectors"]
  E --> F
```
*Negative sampling turns skip-gram into binary classification: push true pairs up, random pairs down.*

```python
# conceptually, per (center, context) pair:
loss = -logsigmoid(dot(v_context, v_center))
for n in sample_negatives(k=5):
    loss += -logsigmoid(-dot(v_n, v_center))
```

## Two vectors per word

Word2vec learns *two* embeddings per word — one as a center word, one as a context word. The center-word matrix is usually kept as the final embedding (sometimes they are averaged). This detail matters when you implement it and surprises people who assume one vector per word.

## Hyperparameters that matter

- **Window size:** small windows (2–3) capture syntactic/functional similarity ("run"/"running"); large windows (5–10) capture topical similarity ("run"/"race"). The window *defines* what "similar" means.
- **Dimensionality:** 100–300 is standard. More dimensions capture finer distinctions but need more data and cost more.
- **Minimum count:** drop very rare words — too few contexts to learn a good vector.

## You usually download, not train

In practice you often load pretrained vectors (GloVe, word2vec, or fastText) trained on billions of words, because your corpus is too small to learn good general vectors. You train your own when your domain is specialized (the vectors for "python" differ wildly between a programming corpus and a zoology one). fastText adds a nice twist: it embeds *subword* character n-grams, so it can build a vector for a word it never saw — echoing Week 1's subword tokenization.

**Takeaway:** word2vec learns embeddings by predicting context words from center words, made efficient with negative sampling (real vs. random pairs instead of a full softmax). Window size defines what 'similar' means. You usually download pretrained vectors, and train your own only for specialized domains.
