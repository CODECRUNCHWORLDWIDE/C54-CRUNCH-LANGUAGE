# Lecture 1 — In-context learning: teaching by showing, at inference

The surprising capability that defines large language models: give a big enough model a task description and a few examples *in the prompt*, and it performs the task — with no weight updates at all. This is **in-context learning** (ICL), demonstrated at scale by GPT-3 (Brown et al., 2020), and it changed who can do NLP.

## Zero-shot, few-shot, and the shift it caused

- **Zero-shot:** describe the task in words, provide no examples. "Classify the sentiment of this review as positive or negative: '...'" The model just does it.
- **Few-shot (in-context):** include a handful of worked examples in the prompt before the real query:

```
Review: "Loved every minute." Sentiment: positive
Review: "A total waste of time." Sentiment: negative
Review: "The plot dragged and the acting was flat." Sentiment:
```

The model infers the pattern from the examples and completes it. No training, no labeled dataset, no gradient step — the "learning" happens entirely in the forward pass, conditioned on the prompt.

## Why this is a big deal

Before ICL, every task needed a labeled dataset and a fine-tuning run. With ICL, a person with *five* examples and an API can build a working classifier in minutes. It collapsed the barrier to entry. It also means one model serves unlimited tasks — you do not ship a model per task, you ship a prompt per task. That is a profound shift in how NLP systems are built and served.

## What is (and is not) happening

Be precise about the mechanism, because loose language causes real confusion. The model's weights do **not** change during in-context learning — nothing is "learned" in the training sense. Instead, the examples in the prompt *condition* the model's next-token distribution so that the pattern-completion it was already capable of aligns with your task. It is closer to *recognition and pattern-matching* than to learning. This framing explains ICL's limits: it works when your task resembles patterns in pretraining, degrades on truly novel tasks, and is capped by the context window (you can only fit so many examples).

## The practical trade-offs vs fine-tuning

- **Prompting/ICL:** zero training cost, instant to change, one model many tasks — but higher per-call cost (examples eat tokens every call), sensitive to wording, and a lower performance ceiling than fine-tuning on large labeled data.
- **Fine-tuning (Weeks 6–8):** needs labeled data and training, but is cheaper per inference (no example tokens), more consistent, and higher-ceiling.

The rule of thumb: **prompt first** to prototype and for low-volume or fast-changing tasks; **fine-tune** when you have the data and the volume to justify it, or when you need reliability and low latency. They are not rivals; they are points on the adaptation spectrum from Week 8.

```mermaid
flowchart TD
  A["Task at hand"] --> B{"Low volume or fast changing"}
  B -->|Yes| C["Prompt to prototype"]
  B -->|No| D{"Have labeled data and volume"}
  D -->|Yes| E["Fine-tune for reliability"]
  D -->|No| C
```
*Prompting and fine-tuning sit on one adaptation spectrum; the choice turns on volume, data, and reliability needs.*

## Example selection matters

In few-shot prompting, *which* examples you show, *how many*, and *in what order* all measurably change results — models are sensitive to recency and to label balance among the examples. This is not a solved, principled thing; it is an empirical knob. Which is exactly why the next lectures treat prompting as something you *measure*, not something you *intuit*.

**Takeaway:** in-context learning lets a large model perform a task from a description and a few in-prompt examples, with no weight updates — pattern recognition conditioned by the prompt, not training. It collapsed the barrier to NLP and made one model serve many tasks, at the cost of per-call tokens, wording sensitivity, and a lower ceiling than fine-tuning. Prompt to prototype; fine-tune to scale.
