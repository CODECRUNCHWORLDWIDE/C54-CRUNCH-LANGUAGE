# Mini-Project — A Tiny GPT and a Decoding Study

## Brief

Build the generative half of the Transformer world and the judgment to use it honestly: your own small GPT, a rigorous study of how decoding shapes its output, and a clear-eyed account of when its fluent output can and cannot be trusted.

## Requirements

1. **Model:** a small causal (masked-attention) Transformer decoder trained on a corpus you are allowed to use, reporting held-out perplexity.
2. **Decoding:** implement greedy, beam, top-k, and top-p (with temperature) from the logits yourself.
3. **Study:** a quantitative coherence–diversity comparison (e.g. repetition rate and distinct-n) with representative samples, and a task-based recommendation.
4. **Honesty:** at least one documented hallucination and a short responsible-generation note (label synthetic output, verify facts, human accountability).
5. **Reproducibility:** fixed seeds; greedy path for deterministic evaluation.

## Stretch

- Compare your tiny GPT to `distilgpt2` on perplexity and sample quality, and explain the gap in terms of scale and data.
- Add a repetition penalty and no-repeat-n-gram blocking and show their effect on greedy decoding.

## What you're proving

You understand generative language models from the objective up — the causal mask, autoregressive sampling, the decoding craft — *and* you have internalized the field's hardest lesson: these models produce plausible text, not true text. That pairing of capability and honesty is exactly what Weeks 8–11 build on.
