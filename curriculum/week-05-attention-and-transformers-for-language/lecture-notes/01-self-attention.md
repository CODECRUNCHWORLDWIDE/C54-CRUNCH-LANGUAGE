# Lecture 1 — Self-attention: queries, keys, and values

Attention, last week, let a decoder look back at encoder states. **Self-attention** turns that lens inward: let every token in a sequence look at every other token in the *same* sequence, and build a new representation of each token as a weighted blend of all the others. This one operation is the entire engine of modern NLP.

## The intuition: soft, content-based lookup

Think of a Python dictionary lookup: you have a **query**, you compare it to every **key**, and you retrieve the matching **value**. Self-attention is the *soft, differentiable* version: instead of retrieving one value where the key matches exactly, it retrieves a *weighted average* of all values, weighted by how well each key matches the query.

For each token we compute three vectors by multiplying its embedding by three learned matrices:

- **Query `q`** — what this token is looking for.
- **Key `k`** — what this token offers to others searching.
- **Value `v`** — the information this token contributes if attended to.

## The mechanism

To build token `i`'s new representation: compare its query `q_i` to *every* token's key `k_j` (dot product = similarity), turn those similarities into weights with a softmax, and take the weighted sum of all the values:

```
scores_ij = q_i · k_j
weights_i = softmax(scores_i)          # over all j, sums to 1
output_i  = Σ_j weights_ij · v_j
```

So the word "it" in "the dog chased the ball because it was fast" can form a query that matches the key of "dog" (or "ball"), and pull that word's value into its own representation — the model *resolves the reference* by attending. Every token does this simultaneously.

```mermaid
flowchart LR
  Q["Token i query qi"] --> S["Compare to every key kj dot product"]
  S --> W["Softmax over scores"]
  W --> O["Weighted sum of values vj"]
  O --> R["New representation of token i"]
```
*Token i's query, all keys, and all values combine into its new, attended representation.*

## In matrices, for the whole sequence at once

Stack all queries into `Q`, keys into `K`, values into `V` (each shape `seq_len × d`):

```
Attention(Q, K, V) = softmax( Q Kᵀ / √d_k ) V
```

That is the single most important equation in modern NLP. `Q Kᵀ` is a `seq × seq` matrix of all pairwise similarities; softmax over each row turns it into attention weights; multiplying by `V` produces the blended outputs. Crucially, this is **all matrix multiplies** — massively parallel on a GPU, with no step-by-step recurrence. Every token is processed at once.

## Why divide by √d_k

The `√d_k` scaling is not cosmetic. Dot products of `d_k`-dimensional vectors grow with `d_k`; large scores push softmax into saturated regions where gradients vanish. Dividing by `√d_k` keeps the scores in a sane range so training stays healthy. It is the "scaled" in scaled dot-product attention, and forgetting it breaks training on larger dimensions.

## The two superpowers over RNNs

1. **Direct long-range connections.** Any token can attend to any other in *one* step — the path length between two tokens is constant, not proportional to their distance. Long-range dependencies that crippled RNNs are trivial here.
2. **Full parallelism.** No `h_t` depends on `h_{t-1}`; the whole sequence is one batched matrix operation. This is what let Transformers train on internet-scale corpora, which is what made large language models possible.

**Takeaway:** self-attention represents each token as a softmax-weighted blend of all tokens' values, with weights from query–key similarity, scaled by √d_k. `softmax(QKᵀ/√d_k)V` connects any two tokens in one parallel step — abolishing both the RNN's vanishing memory and its sequential bottleneck. This equation is the heart of the course's second half.
