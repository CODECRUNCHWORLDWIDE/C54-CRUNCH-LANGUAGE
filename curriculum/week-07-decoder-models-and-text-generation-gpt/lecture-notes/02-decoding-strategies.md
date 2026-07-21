# Lecture 2 — Decoding: turning probabilities into text

A trained decoder gives you, at each step, a probability distribution over the whole vocabulary. Turning that stream of distributions into actual text is **decoding**, and it is a craft with real consequences: the same model can produce robotic repetition or fluent prose depending only on how you sample. This is one of the highest-leverage, least-appreciated topics in applied NLP.

## Greedy decoding: always take the top token

Pick the single most probable token at each step. Fast and deterministic — but myopic and repetitive. Greedy decoding gets stuck in loops ("I think that I think that I think...") and misses high-probability *sequences* whose first token was not the most probable. Fine for short, constrained outputs; poor for open-ended text.

## Beam search: keep several hypotheses

Instead of committing to one token, keep the top-`k` partial sequences ("beams") at every step, expanding each and retaining the `k` best by cumulative probability. This finds higher-probability overall sequences than greedy and is excellent for tasks with a single right-ish answer — translation, summarization. But for open-ended generation it produces bland, generic, often repetitive text (the highest-probability continuation of a story is boring), and it is more expensive. Beam search optimizes for likelihood, and the most-likely text is not the most *interesting* text.

## The core insight: likelihood is not the goal for open text

Human text is not the maximum-probability sequence — it is *varied* and slightly surprising. So for creative/open-ended generation we deliberately *sample* from the distribution rather than maximize it. The knobs below control how much we trust the model's confident choices versus inject diversity.

## Temperature: sharpen or flatten the distribution

Before sampling, divide the logits by a **temperature** `T`:

- `T < 1` sharpens (more weight on top tokens → safer, more repetitive).
- `T = 1` samples from the raw distribution.
- `T > 1` flattens (more weight on the tail → more diverse, more errors).
- `T → 0` becomes greedy.

Temperature is your single most useful generation dial.

## Top-k and top-p (nucleus) sampling

Pure sampling from the full distribution occasionally picks a bizarre low-probability token that derails everything. Two fixes truncate the tail before sampling:

- **Top-k:** keep only the `k` most probable tokens, renormalize, sample. Simple, but a fixed `k` is too many when the model is confident and too few when it is uncertain.
- **Top-p (nucleus):** keep the smallest set of tokens whose cumulative probability exceeds `p` (e.g. 0.9), renormalize, sample. The candidate set grows and shrinks with the model's confidence — usually the best default for open-ended generation.

```python
def top_p_filter(logits, p=0.9):
    s, idx = torch.sort(logits, descending=True)
    cum = torch.softmax(s, -1).cumsum(-1)
    s[cum > p] = float("-inf")          # drop the tail beyond p
    out = torch.full_like(logits, float("-inf"))
    return out.scatter(-1, idx, s)
```

## Repetition penalties and stopping

Real systems add **repetition penalties** (down-weight tokens already generated), **no-repeat n-gram** blocking, and sensible **stopping** (an `EOS` token, a max length). Without them, models loop. These are small details that separate demo-quality from usable output.

## Matching strategy to task

- **Translation / summarization / factual answers:** beam search or low-temperature greedy — you want the likely, correct sequence.
- **Story writing / brainstorming / dialogue:** top-p with `T ≈ 0.7–1.0` — you want fluent variety.
- **Reproducibility for evaluation:** greedy (deterministic), so your metrics are stable.

```mermaid
flowchart TD
  Q["What is the generation task"] --> A["Translation summarization or factual answers"]
  Q --> B["Story writing brainstorming or dialogue"]
  Q --> C["Reproducible evaluation run"]
  A --> AA["Beam search or low temperature greedy"]
  B --> BB["Top-p sampling with temperature around 0.7 to 1.0"]
  C --> CC["Greedy deterministic decoding"]
```
*Matching a decoding strategy to the shape of the generation task.*

**Takeaway:** decoding converts next-token distributions into text. Greedy and beam search maximize likelihood (good for translation, bland for open text); temperature, top-k, and top-p sampling inject controlled diversity (good for creative generation). The strategy is a first-class design choice — the same model is eloquent or robotic depending on it, so pick it deliberately and report it.
