# Lecture 1 — Choosing metrics, and why every one of them lies

A metric is a lossy compression of "is this model good?" into one number. Every compression discards something, so every metric can be gamed and every metric can mislead. Professional evaluation means picking the metric that discards the *least* of what you care about — and knowing exactly what it still hides.

## Classification metrics, and when each fails

- **Accuracy:** fraction correct. Lies on **imbalanced data** (Week 2's trap: 95% accuracy by always predicting the majority class). Almost never sufficient alone.
- **Precision / recall:** precision = of predicted positives, how many are right; recall = of actual positives, how many you caught. They trade off. *Which matters* is a domain decision: a cancer screen wants high recall (do not miss cases); a spam filter deleting mail wants high precision (do not lose real mail). Report both, and be explicit about which you optimized and why.
- **F1:** harmonic mean of precision and recall — one number when you need a single summary, but it hides the trade-off it averages over.
- **Macro vs micro F1:** **macro** averages F1 per class equally (so rare classes count as much as common ones — usually what you want when minorities matter); **micro** aggregates over all instances (dominated by frequent classes). Choosing the wrong one can make a model that fails on every minority class look excellent.

```mermaid
flowchart TD
  A["Per class F1 scores"] --> B["Macro average"]
  A --> C["Micro aggregate"]
  B --> D["Each class counts equally"]
  C --> E["Dominated by frequent classes"]
```
*Macro versus micro F1 aggregate the same per-class scores differently, changing who counts.*

- **Per-class breakdown and the confusion matrix:** the antidote to averaged metrics. Always look at where the errors actually land — a single number cannot tell you the model is 99% on class A and 12% on class B.
- **Calibration:** does a predicted 0.9 probability mean right 90% of the time? A model can be accurate but badly calibrated, which matters whenever you act on its confidence. Check a reliability curve.

## Generation metrics, and why they are weak

Evaluating generated text is genuinely hard because there is no single correct output. The classical automatic metrics compare against reference texts:

- **BLEU** (translation): n-gram precision overlap with references. **ROUGE** (summarization): n-gram/overlap recall against references.
- **The core problem:** they measure *surface overlap*, not meaning. A perfect paraphrase using different words scores low; a fluent-but-wrong output sharing n-grams scores high. They correlate only weakly with human judgment of quality, and not at all with *factual accuracy* — a summary can score high ROUGE while hallucinating a fact. Report them for comparability with prior work, but never mistake them for "the summary is good."
- **Embedding-based metrics** (BERTScore) improve on surface overlap by comparing meaning in embedding space, but still cannot judge factual correctness or usefulness.
- **Perplexity** measures how well a language model predicts held-out text (lower = better) but says nothing about whether generations are truthful or useful.

## Human and LLM-as-judge evaluation

Because automatic metrics are weak for generation, serious evaluation uses **human judgment** (rubrics for fluency, relevance, factuality; pairwise preference between two systems) — the gold standard, but slow and costly. A middle path is **LLM-as-judge**: use a strong model to score or rank outputs against a rubric. It scales and correlates better with humans than BLEU/ROUGE — but carries real caveats you must state: judge models have **biases** (favoring longer answers, their own style, first-presented options), can be gamed, and should be validated against human labels on a sample before you trust them. Never present an LLM-judge score as ground truth without that validation.

```mermaid
flowchart LR
  A["Automatic metrics BLEU ROUGE"] --> B["Weak correlation with quality"]
  B --> C["Human judgment"]
  B --> D["LLM as judge"]
  C --> E["Gold standard slow and costly"]
  D --> F["Scalable but needs validation against humans"]
```
*Weak automatic metrics push serious evaluation toward human judgment or a validated LLM judge.*

## The meta-rule: measure on held-out data, once

Everything above is worthless if computed on data the model saw in training, or if you tune against your test set until it looks good. Keep a held-out test set, look at it *once*, and beware **data contamination** — for large pretrained models, your "test" set may have been in their pretraining corpus, silently inflating scores. Ask where your evaluation data came from.

**Takeaway:** pick the metric that hides the least of what you care about — accuracy lies on imbalance, F1 hides its trade-off, macro vs micro changes who counts, and generation metrics (BLEU/ROUGE) measure surface overlap not meaning or truth. Use per-class breakdowns, calibration, and human/validated-LLM judgment for generation, and always measure on truly held-out data, once. Every metric lies; know how yours does.
