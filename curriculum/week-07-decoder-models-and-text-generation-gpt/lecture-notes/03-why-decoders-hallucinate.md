# Lecture 3 — Why decoders hallucinate, and generating responsibly

A GPT-style model writes fluently and confidently — and will, with the same fluent confidence, state falsehoods, invent citations, and fabricate facts. This is **hallucination**, and understanding *why* it happens (rather than treating it as a bug to be patched) is essential to using these models honestly. This lecture is the ethical spine of the generation half of the course.

## Hallucination is the objective working as designed

A causal language model is trained to produce *probable* text, not *true* text. Nothing in "maximize P(next token | context)" rewards truth; it rewards plausibility. "The Eiffel Tower, completed in 1889, stands 330 metres tall" and "The Eiffel Tower, completed in 1887, stands 300 metres tall" are *both* fluent, both statistically plausible continuations — the model has no built-in mechanism preferring the true one. When the training data underdetermines an answer, the model generates something that *sounds* right, because sounding right is literally its objective. Hallucination is not a malfunction; it is the training objective revealed.

## Why it is especially dangerous

Three properties make generated falsehoods uniquely hazardous:

1. **Fluency signals confidence to humans.** We are wired to trust articulate, grammatical, well-structured statements. A model's prose triggers that trust regardless of accuracy.
2. **No calibrated uncertainty by default.** A base model does not say "I'm not sure"; it states a guess in the same tone as a fact.
3. **Plausible specifics.** Hallucinations come with realistic-looking details — fake but plausible dates, names, DOIs, court-case numbers — that make them hard to spot and easy to believe.

There are documented real-world harms: lawyers have submitted briefs citing court cases a model invented, and been sanctioned for it. A confidently fabricated citation is worse than "I don't know."

## What actually reduces hallucination

You cannot fully eliminate it, but you can manage it — and this motivates the next three weeks:

- **Grounding / retrieval (Week 10):** give the model real source documents to draw from and require it to cite them. Retrieval-augmented generation is the strongest practical mitigation.
- **Lower temperature** for factual tasks reduces (does not remove) invention.
- **Ask for citations and verify them** — never trust a reference a model produced without checking it exists and says what the model claims.
- **Instruction-tuning and alignment (Week 8–9)** teach models to express uncertainty and refuse when unsure — a partial, imperfect fix.
- **Human verification** for anything consequential. The model drafts; a human is accountable.

```mermaid
flowchart TD
  A["Training objective: maximize probability of next token"] --> B["Model optimizes for plausibility not truth"]
  B --> C["Fluent output that may be false"]
  C --> D["Fluency signals confidence to humans"]
  D --> E["Hallucination risk"]
  E --> F["Grounding and retrieval"]
  E --> G["Ask for citations and verify them"]
  E --> H["Lower temperature for factual tasks"]
  E --> I["Human verification"]
```
*From the training objective to hallucination risk, and the mitigations that manage it.*

## The responsibility rules for generation

This course holds you to concrete standards whenever you ship generated text:

1. **Label machine-generated content as machine-generated.** Do not pass off model output as human-authored or as verified fact.
2. **Never present unverified generated facts as true.** Ground, cite, and check — or clearly mark as unverified.
3. **A fluent answer is not a correct answer.** Build this reflex until it is automatic; it is the single most important habit in the LLM era.
4. **Keep a human accountable** for consequential decisions. The model is a drafting tool, not an authority.

## The honest framing

These models are extraordinary tools for drafting, brainstorming, transforming, and summarizing text you can verify. They are *not* reliable oracles of fact. The skill this course builds is knowing the difference cold — using generation where plausibility is the goal (rewrite this, brainstorm that) and grounding or verifying it wherever truth matters.

**Takeaway:** decoders hallucinate because they are trained for plausibility, not truth — fluency is the objective, and truth is not in the loss. Fluent falsehoods are dangerous precisely because fluency signals confidence. You manage hallucination with retrieval, citation, verification, and human accountability, and you never forget the core rule: a fluent answer is not a correct answer.
