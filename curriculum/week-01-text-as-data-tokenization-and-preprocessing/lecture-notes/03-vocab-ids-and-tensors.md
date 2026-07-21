# Lecture 3 — Vocabularies, IDs, and batching into tensors

Tokens are still strings. The last step of the pipeline maps each token to an integer and packs sequences into a rectangular tensor the model can process. This lecture is that bridge — plus the two practical headaches (padding and truncation) that every NLP data loader must solve.

## The vocabulary is a two-way map

A **vocabulary** assigns each token a unique integer ID. You need it in both directions: `token → id` to encode, and `id → token` to decode model output back to text.

```python
vocab = {tok: i for i, tok in enumerate(sorted(unique_tokens))}
inv_vocab = {i: tok for tok, i in vocab.items()}
ids = [vocab.get(t, vocab["[UNK]"]) for t in tokens]   # encode
text = " ".join(inv_vocab[i] for i in ids)             # decode
```

Reserve the first few IDs for special tokens by convention (`[PAD]`=0 is common, so that padding is a harmless zero). The vocabulary is an artifact you *save*: the model's weights are meaningless without the exact vocabulary they were trained with.

## Sequences have different lengths; tensors are rectangular

Ten sentences will have ten different token counts, but a tensor is a rectangle. Two operations fix this:

- **Padding:** append `[PAD]` IDs to short sequences until every sequence in the batch has the same length. You then pass an **attention mask** — a 0/1 tensor marking real tokens vs. padding — so the model ignores the padding.
- **Truncation:** cut sequences longer than a chosen maximum length. Every model has a maximum context length; you must decide what to drop (usually the tail, sometimes the middle).

```mermaid
flowchart TD
  A["Sequences of different lengths"] --> B["Find max length in batch"]
  A --> E["Truncate sequences over max length"]
  B --> C["Pad short sequences with PAD ID"]
  C --> D["Build attention mask"]
  D --> F["Rectangular tensor for the model"]
  E --> F
```
*Padding and truncation are the two fixes that turn ragged sequences into one rectangular tensor.*

```python
batch = ["short one", "a considerably longer sentence than the first"]
enc = [encode(s) for s in batch]
maxlen = max(len(e) for e in enc)
padded = [e + [PAD_ID]*(maxlen-len(e)) for e in enc]
mask   = [[1]*len(e) + [0]*(maxlen-len(e)) for e in enc]
```

## Let the library do it — but know what it does

In practice a Hugging Face tokenizer does all of this in one call, returning `input_ids` and `attention_mask` tensors ready for a model:

```python
from transformers import AutoTokenizer
tok = AutoTokenizer.from_pretrained("bert-base-uncased")
out = tok(batch, padding=True, truncation=True, return_tensors="pt")
out["input_ids"], out["attention_mask"]   # both (batch, seq_len) tensors
```

You are using the library from Week 6 on. We build the pieces by hand first *precisely so* that `input_ids` and `attention_mask` are never mysterious — you will know exactly what padding, truncation, and special-token insertion did to your text.

## Why this matters more than it looks

Silent tokenization bugs are among the most common and most invisible failures in NLP. A model that "won't learn" often has a broken vocabulary, mismatched special-token IDs, or padding that isn't masked. Because the pipeline runs without error and produces plausible-looking tensors, the bug hides. Print your IDs, decode them back, and confirm the round-trip is exact before you train anything.

**Takeaway:** a vocabulary is a saved two-way map from tokens to integer IDs; padding + an attention mask make ragged sequences into a rectangular tensor without letting the model attend to filler; truncation enforces a maximum length. The Hugging Face tokenizer does all this in one call — but you now know what that call actually did.
