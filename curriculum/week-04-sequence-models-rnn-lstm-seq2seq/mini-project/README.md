# Mini-Project — RNN vs LSTM, and a Seq2seq with the Bottleneck Exposed

## Brief

Build the recurrent models that ruled NLP for two decades, and — just as importantly — build the evidence for why they were replaced. This mini-project is both a working sequence-model toolkit and the motivation for the Transformer half of the course.

## Requirements

1. **RNN and LSTM** on one shared task (character LM, sentiment, or a synthetic long-range task), trained the same way for a fair comparison.
2. **Long-range comparison:** a plot showing the LSTM handling dependencies the vanilla RNN cannot, with a written explanation grounded in vanishing gradients.
3. **Seq2seq:** an encoder–decoder with teacher forcing in training and autoregressive decoding at inference.
4. **Bottleneck evidence:** quantify how output quality falls with input length, and identify one exposure-bias failure.
5. **Report:** explain, using your own plots, the vanishing-gradient problem, the fixed-vector bottleneck, and how attention (previewed) fixes it.

## Stretch

- Add attention to the seq2seq (from Challenge 1) and show the improvement, with an attention heatmap.
- Compare an LSTM against a GRU on the same task and report the parameter/accuracy trade-off.

## What you're proving

You can build and train order-aware models, and you understand — from your own experiments, not from being told — exactly why the field moved to attention. When the Transformer arrives next week, it will feel like the solution to problems you have personally measured.
