# Lecture 2 — Prompt engineering as an empirical discipline

Prompting has a bad reputation as folklore — "magic words" traded like spells. Done well, it is the opposite: a disciplined loop of writing a prompt, measuring it on held-out data, and iterating. This lecture is the craft, and the measurement mindset that keeps it honest.

## The anatomy of a good prompt

Effective prompts tend to share structure:

- **Clear instruction:** state the task explicitly and unambiguously. "Summarize the following article in exactly three bullet points, each under 15 words" beats "summarize this."
- **Role/context (when useful):** "You are a careful medical editor" can set register and care level — though do not over-rely on personas; they help less than clear instructions.
- **Examples (few-shot):** demonstrate the exact input→output mapping and format you want.
- **Output format specification:** tell the model precisely how to respond — "Respond with only the label word" or "Return JSON with keys `sentiment` and `confidence`." This is the difference between parseable output and a paragraph you cannot use.
- **Constraints and edge cases:** "If the article is not in English, respond 'UNSUPPORTED'." Anticipate the inputs that break naive prompts.

## Getting structured, reliable output

A model that answers "Well, I'd say this is fairly positive!" is useless in a pipeline. Techniques that make output machine-parseable:

- **Explicit format instructions** plus a **one-shot example** of the exact format.
- **Ask for JSON** (and validate it; retry or repair on parse failure — models sometimes emit almost-JSON).
- **Constrain the label space:** "Answer with one of: POSITIVE, NEGATIVE, NEUTRAL." Then check membership.
- **Prefill / stop sequences** where the API supports them, to bound the output.

Reliable structure is often more valuable in production than a few points of accuracy — a correct answer you cannot parse is a failed answer.

## The cardinal rule: evaluate on held-out data

Here is where most prompt "engineering" goes wrong: people tweak a prompt, eyeball three outputs, declare victory, and ship. That is overfitting to three examples. Treat a prompt like any other model:

1. Hold out a labeled evaluation set (even 50–100 examples).
2. Run each candidate prompt over the *whole* set and compute a real metric (accuracy, F1, exact-match).
3. Compare prompts by their held-out numbers, not by the vibe of a couple of outputs.
4. Only then choose. And keep a *final* test set you look at once, exactly as with fine-tuning.

```mermaid
flowchart LR
  A["Write candidate prompt"] --> B["Run on held out set"]
  B --> C["Compute real metric"]
  C --> D["Read the failures"]
  D --> E["Revise prompt"]
  E --> A
```
*Prompt engineering as a measure-and-iterate loop, not a one-shot guess.*

```python
def eval_prompt(prompt_template, examples, model):
    correct = 0
    for x, gold in examples:
        pred = parse(model(prompt_template.format(input=x)))
        correct += (pred == gold)
    return correct / len(examples)     # a number, not a vibe
```

## Iterate against errors, not against luck

Improve prompts by reading the *failures* on your eval set and addressing them: the model ignored a constraint → state it more firmly; it confused two labels → add a discriminating example; it rambled → tighten the format spec. This is error-driven iteration, the same discipline as debugging a model — not trial-and-error guessing at magic phrases.

## A note on cost and reproducibility

Every few-shot example is tokens paid on *every* call, so there is a real accuracy-vs-cost trade-off in how many examples you include. And set a low/zero temperature when you want reproducible outputs for evaluation, or your metrics will wobble between runs for reasons that have nothing to do with the prompt.

**Takeaway:** prompt engineering is an empirical loop — clear instructions, examples, explicit output format, then *measure on a held-out set with a real metric* and iterate against actual errors. Structured, parseable output often matters more than a couple accuracy points. Reject the folklore: a prompt is a system component you evaluate, not a spell you chant.
