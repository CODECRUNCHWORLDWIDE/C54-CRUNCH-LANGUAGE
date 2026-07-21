# Lecture 3 — Presenting the work, and where you go next

You have built, evaluated, and shipped. The last skill is communicating it — to an employer, a teammate, or your future self — and knowing where this course leaves you on the larger map of NLP. Twelve weeks of implementation earn the right to both.

## Present like you would to a hiring panel

Structure the story so a busy person understands it in minutes:

1. **The problem and why it matters** — one or two sentences. What task, for whom, why it is worth solving.
2. **The data** — source, size, provenance and license, and its known limitations. (You only used data you were allowed to.)
3. **The approach** — the system you built and *why* that shape (connect the choice to constraints: data size, latency, need for citations).
4. **The results vs the baseline** — the honest, held-out, disaggregated numbers, and the improvement over the documented baseline. Lead with the comparison, not a bare metric.
5. **The limitations** — where and for whom it fails, from your Week-11 audit. This is a strength in the telling, not a weakness.
6. **The demo** — a live or recorded call to your API showing it work (and, ideally, gracefully abstain or fail on a hard input).

A reviewer should come away knowing exactly what you built, how well it works, where it breaks, and that you evaluated it honestly. That last point — demonstrated honesty — is often what distinguishes a memorable capstone.

```mermaid
flowchart TD
  A["Problem and why it matters"] --> B["The data"]
  B --> C["The approach"]
  C --> D["Results versus baseline"]
  D --> E["The limitations"]
  E --> F["The demo"]
```
*A capstone presentation structured for a busy reviewer, one step at a time.*

## The through-line of the course

Step back and see what you actually did. You started by turning text into tokens and count vectors. You gave words geometry with embeddings, gave sentences memory with RNNs and LSTMs, then replaced recurrence with attention and built a Transformer from the equation up. You pretrained-and-fine-tuned encoders, generated with decoders, adapted models cheaply with PEFT, steered them with prompts, grounded them with retrieval, and — throughout — measured honestly and audited for harm. Every rung of the ladder from Week 1's lecture, climbed. You did not just *use* these systems; you *implemented* their core, which is why none of them is a black box to you.

## Where you go next

This course is a foundation, not a finish line. Natural directions:

- **Scale and systems:** serving large models efficiently, quantization, distributed training, latency and cost optimization — pair with [C28 Crunch MLOps](../C28-CRUNCH-MLOPS/) to ship at production scale.
- **Agents and tools:** LLMs that use tools, plan, and act — a fast-moving area where your prompting, RAG, and (crucially) injection-security knowledge is the foundation.
- **Multimodal models:** text with images, audio, and video — the same Transformer, more modalities; [C53 Crunch Nets](../C53-CRUNCH-NETS/) is the vision-side companion.
- **Alignment and safety research:** making models honest, harmless, and controllable — the deepest open problems, and the ones this course's ethics thread pointed at repeatedly.
- **Efficiency and small models:** distillation, PEFT, and on-device NLP — doing more with less.

Whatever you choose, the habits this course drilled — implement to understand, measure on held-out data, audit for harm, document honestly, and never mistake fluency for truth — are the ones that will keep serving you as the specific models change.

## A final word on honesty

The field moves fast and rewards flashy demos. The engineers who last are the ones who tell the truth about what their systems do and do not do. You have built that reflex over twelve weeks. Keep it. A fluent answer is not a correct answer; a good metric is not a good model; a demo is not a deployment. Knowing the difference — and building anyway — is what this course was for.

**Takeaway:** present the capstone as a tight story — problem, data, approach, results-vs-baseline, limitations, demo — leading with the honest comparison and owning the failure modes. You have climbed the whole ladder from tokens to a shipped, grounded, audited NLP system, implementing every core idea yourself. Where you go next varies; the habits — implement, measure, audit, document, never mistake fluency for truth — do not.
