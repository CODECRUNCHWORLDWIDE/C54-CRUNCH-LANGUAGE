# Lecture 3 — Cosine similarity, analogies, and the bias in the mirror

Now that words are vectors, meaning is geometry. This lecture covers the three things you *do* with an embedding space — measure similarity, solve analogies, and audit for bias — and why the third is not optional.

## Cosine similarity: the right distance for embeddings

To compare two word vectors, use **cosine similarity** — the cosine of the angle between them:

```
cos(a, b) = (a · b) / (‖a‖ · ‖b‖)
```

It ranges from −1 (opposite) through 0 (unrelated) to 1 (identical direction). We use angle, not Euclidean distance, because in embedding spaces *direction* carries meaning while *magnitude* often just reflects word frequency. A word's nearest neighbors by cosine similarity are its semantic relatives:

```python
def nearest(word, E, vocab, k=10):
    v = E[vocab[word]]
    sims = (E @ v) / (np.linalg.norm(E, axis=1) * np.linalg.norm(v))
    return [inv_vocab[i] for i in sims.argsort()[::-1][1:k+1]]
```

## Analogies: meaning as arithmetic

The famous, almost eerie result: embedding spaces encode relationships as consistent *directions*. The vector from "man" to "woman" is roughly parallel to the vector from "king" to "queen". So you can solve analogies by arithmetic:

```
king − man + woman ≈ queen
```

Compute `king − man + woman` and find the nearest word vector (excluding the input words) — it is often "queen". This works because the training captured that the "royalty" relationship and the "gender" relationship live along stable directions. But be honest about the limits: analogy accuracy is far from perfect, the standard method excludes the input words (which flatters the results), and many "analogies" fail. It is a striking demonstration of structure, not a reasoning engine.

```mermaid
flowchart LR
  A["king vector"] --> D["Compute king minus man plus woman"]
  B["man vector"] --> D
  C["woman vector"] --> D
  D --> E["Find nearest neighbor"]
  E --> F["queen"]
```
*Analogy arithmetic: combine three word vectors, then search for the nearest word to the result.*

## The bias in the mirror

Here is the uncomfortable, essential part. Embeddings learn from human text, so they learn human biases — precisely and measurably. The same arithmetic that gives "king − man + woman ≈ queen" gives, in real published embeddings, "doctor − man + woman ≈ nurse" and associates "programmer" with men and "homemaker" with women (Bolukbasi et al., 2016). Word embeddings have been shown to reproduce documented human stereotypes about gender and race (Caliskan et al., 2017, using a Word Embedding Association Test).

This is not a quirk to mention and move past. If you build a résumé screener, a search engine, or a chatbot on biased embeddings, the bias flows straight into decisions about real people. Three obligations follow:

1. **Measure it.** Compute association scores between target words (occupations, adjectives) and group words (gendered names, for instance). Report the numbers.
2. **Report it.** Put the bias measurement in your model card. Silence is a choice that favors the status quo.
3. **Mitigate where you can, honestly.** Debiasing methods exist (projecting out a bias direction), but they are partial and can hide bias rather than remove it. Never claim a model is "unbiased"; claim what you measured and what you changed.

The embedding space is a mirror of its corpus. A mirror is useful precisely because it is honest — your job is to look, not to look away.

**Takeaway:** cosine similarity measures embedding relatedness by angle; analogies show relationships live along stable directions (a real but limited effect). The same mechanism absorbs social bias verbatim, so measuring, reporting, and cautiously mitigating bias is a core professional duty, not an afterthought.
