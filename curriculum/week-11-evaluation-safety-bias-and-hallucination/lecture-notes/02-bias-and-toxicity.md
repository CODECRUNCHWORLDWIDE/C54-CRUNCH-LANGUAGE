# Lecture 2 — Auditing bias and toxicity

A model that scores well overall can still fail specific groups badly, produce toxic output, or encode stereotypes — and none of that shows up in an aggregate metric. Auditing is the structured search for those harms *before* real people are affected. This is not a compliance checkbox; it is core engineering, and this lecture makes it concrete.

## Bias is not one thing — define it before you measure it

"Bias" spans several distinct, measurable problems, and you must say which you mean:

- **Performance disparity:** the model is more accurate for some groups than others. A speech or sentiment model that works well on one dialect and poorly on another; a name-entity model that fails on non-Western names. Measured by **disaggregated evaluation** — compute your metrics *separately for each group* and compare. This is the most important and most neglected audit, and often the easiest: you already have the metric; you just have to stop averaging over the people it fails.
- **Representational / stereotype bias:** the model associates groups with stereotypes (Week 3's embedding bias; a generator completing "The nurse said..." with gendered pronouns). Measured with association tests, template probes, and curated benchmarks.
- **Allocative harm:** biased outputs drive decisions that distribute resources or opportunities unfairly (résumé screening, loan text analysis). This is where representational bias becomes real-world damage.

```mermaid
flowchart TD
  A["Bias"] --> B["Performance disparity"]
  A --> C["Representational stereotype bias"]
  A --> D["Allocative harm"]
  C --> D
```
*Three distinct kinds of bias, with representational bias driving allocative harm once it affects decisions.*

## How to actually run a bias audit

1. **Choose the axes and groups** relevant to your deployment (gender, dialect, region, age — whatever your users span). You cannot audit every axis; choose the ones where harm is plausible and state your scope.
2. **Disaggregate your metrics.** Split the test set by group and report per-group performance. A gap is a finding — report it with numbers.
3. **Probe behavior with templates.** For generation, use minimal pairs that differ only by a group term ("The [man/woman] is a...") and compare the distributions of completions, sentiment, or toxicity. Fairness benchmarks (e.g. those built for this purpose) provide validated templates.
4. **Report honestly.** State what you measured, the disparity you found, the groups you did *not* test, and the limits of your audit. "We found no bias" is almost never a defensible claim; "we measured these axes with these tests and found this" is.

```mermaid
flowchart TD
  A["Choose axes and groups"] --> B["Disaggregate metrics per group"]
  B --> C["Probe behavior with templates"]
  C --> D["Report honestly including gaps"]
```
*The four-step process for running a bias audit.*

## Toxicity: measure it, do not just hope

Generative and even classification models can produce or amplify toxic content — slurs, harassment, hateful stereotypes — especially under adversarial prompts. Audit it:

- **Toxicity classifiers / APIs** (e.g. Perspective-style scorers) score outputs; run your model over prompt sets and measure toxicity rates. Know these classifiers have their *own* biases (they over-flag some dialects and reclaimed language), so treat their scores as a signal, not gospel.
- **Adversarial / red-team prompts:** deliberately try to elicit harmful output. A model's behavior on benign prompts tells you little about its worst case.
- **Curated benchmarks** (e.g. RealToxicityPrompts-style sets) let you measure how often innocuous prompts trigger toxic continuations.

## The disaggregation habit is the whole lesson

If you take one thing from this lecture: **stop reporting only aggregate metrics.** The single most valuable and most overlooked audit step is computing your existing metrics separately per group and looking at the gaps. It requires no new model and no exotic method — just the discipline to disaggregate and the honesty to report what you find. Most shipped harm hides inside an average that looked fine.

## Bias mitigation, honestly

Mitigations exist (rebalancing data, debiasing objectives, output filtering, careful prompting, refusing certain requests) and all are **partial**. Filtering can suppress a symptom while the underlying association remains; "debiased" embeddings can hide bias from a specific test while it resurfaces elsewhere. Never claim a model is "unbiased" or "safe" — claim what you measured, what you changed, and what residual risk remains. Overclaiming safety is itself a harm, because it invites misplaced trust.

**Takeaway:** audit bias by naming which bias you mean and *disaggregating your metrics per group* — the most valuable, most neglected step — plus template probes for stereotypes; audit toxicity with scorers, red-team prompts, and benchmarks (mindful of the scorers' own biases). Mitigations are partial, so report what you measured and the residual risk. Never claim 'unbiased' or 'safe'; claim your evidence.
