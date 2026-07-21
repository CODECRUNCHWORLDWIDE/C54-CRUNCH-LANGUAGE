# Lecture 2 — LSTMs and GRUs: gates that protect the gradient

The vanilla RNN forgets. The **Long Short-Term Memory** network (LSTM; Hochranger & Schmidhuber, 1997) was engineered specifically to remember across long spans, and it dominated NLP for the better part of two decades. Understanding its mechanism explains a general principle you will see again in Transformers: give the network a path along which information and gradient can flow *unchanged*.

## The core idea: a cell state with a highway

The LSTM adds a second memory track, the **cell state** `c_t`, alongside the hidden state. The cell state runs through the sequence with only *additive* interactions and gentle, learned gating — no repeated matrix multiplication squashing it. That additive path is a gradient "highway": gradients can flow back many steps without vanishing, because they are not multiplied by a weight matrix at each step. This is the whole trick.

## The three gates

Three learned **gates** — each a sigmoid producing values in [0,1] that multiply a vector element-wise — control the cell state:

- **Forget gate `f_t`:** what to erase from the old cell state. Near 0 = forget, near 1 = keep.
- **Input gate `i_t`:** what new candidate information to write in.
- **Output gate `o_t`:** what part of the cell state to expose as the hidden state this step.

```
f_t = σ(W_f · [h_{t-1}, x_t] + b_f)        # forget
i_t = σ(W_i · [h_{t-1}, x_t] + b_i)        # input
c~_t = tanh(W_c · [h_{t-1}, x_t] + b_c)    # candidate
c_t = f_t ⊙ c_{t-1} + i_t ⊙ c~_t           # update cell (additive!)
o_t = σ(W_o · [h_{t-1}, x_t] + b_o)        # output
h_t = o_t ⊙ tanh(c_t)                      # hidden state
```

The line that matters is `c_t = f_t ⊙ c_{t-1} + i_t ⊙ c~_t`. The cell state is *added to*, not repeatedly transformed, so a piece of information written early can survive untouched to the end if the gates learn to protect it. That is how an LSTM remembers a subject across a long clause to get the verb agreement right.

```mermaid
flowchart LR
  Prev["Previous cell state"] --> Forget["Forget gate"]
  Forget --> Cell["Updated cell state"]
  Candidate["New candidate info"] --> Input["Input gate"]
  Input --> Cell
  Cell --> Next["Passed on unchanged"]
  Cell --> Output["Output gate"]
  Output --> Hidden["Hidden state this step"]
```
*Forget and input gates update the cell state additively; the output gate exposes part of it as the hidden state.*

## The GRU: a lighter cousin

The **Gated Recurrent Unit** (GRU) merges the forget and input gates into one "update" gate and drops the separate cell state, giving fewer parameters and comparable performance on many tasks. Use a GRU when you want an LSTM's benefits cheaper; try both and measure.

## Practical training notes

- **Gradient clipping:** even LSTMs can suffer exploding gradients; clip the global gradient norm (e.g. to 1.0 or 5.0). One line, prevents blow-ups.
- **Bidirectional RNNs:** for classification/labeling (not generation), run one RNN forward and one backward and concatenate — each token then sees both left and right context. This bidirectional idea reappears as BERT in Week 6.
- **Stacking:** multiple recurrent layers add depth and capacity.

## The honest limitation that remains

LSTMs remember far longer than vanilla RNNs, but not infinitely — very long documents still degrade, and, crucially, recurrence is **inherently sequential**: you must compute step `t` before step `t+1`, so you cannot parallelize across the sequence. On modern hardware that is a fatal efficiency problem for training on huge corpora. Both limits — finite memory and no parallelism — are what the Transformer abolishes next week.

**Takeaway:** the LSTM adds a cell state updated additively and controlled by forget/input/output gates, creating a gradient highway that preserves long-range information. It solved the RNN's memory problem and ruled NLP for years — but its sequential nature (no parallelism) and still-finite memory are exactly what attention and Transformers overcome.
