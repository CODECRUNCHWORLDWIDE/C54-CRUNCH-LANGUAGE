# Lecture 3 — Grounded generation, citations, and evaluating RAG

You have retrieved good passages. Now the generator must answer *from them*, *cite them*, and *abstain* when they do not contain the answer — and you must evaluate whether it actually does. This lecture is the 'G' plus the honest measurement that separates a real RAG system from a demo.

## The grounded generation prompt

The generator prompt puts the retrieved passages before the question and instructs the model to answer *only* from them, cite sources, and abstain if unsupported:

```
You are answering strictly from the provided sources. If the sources do not
contain the answer, say "I don't have enough information." Cite sources by [n].

Sources:
[1] {chunk_1}   [2] {chunk_2}   [3] {chunk_3}

Question: {question}
Answer (with citations):
```

Three behaviors this prompt must enforce, each a design goal:

1. **Answer from the sources**, not parametric memory. This is what grounds the answer and cuts hallucination.
2. **Cite** which passage supports each claim, so a human can verify. The citation is the whole value proposition — an answer you can check.
3. **Abstain** when the passages do not contain the answer. A system that says "I don't have enough information" is *far* more trustworthy than one that fabricates. Explicit abstention is a feature, not a failure — and it directly enacts Week 7's rule that a fluent answer is not a correct answer.

```mermaid
flowchart TD
  Src["Retrieved passages plus question"] --> Ck{"Do sources contain the answer"}
  Ck -->|Yes| Ans["Answer using only the sources"]
  Ans --> Cite["Cite the supporting passage"]
  Ck -->|No| Abs["Abstain I do not have enough information"]
```
*Grounded generation branches on whether the retrieved sources actually support an answer.*

## The remaining hallucination risks

Grounding reduces but does not eliminate fabrication, and you must actively guard against:

- **Unsupported claims with real-looking citations:** the model asserts something and cites [2], but [2] does not actually say it. Always spot-check that citations support their claims — this is the single most important RAG quality check.
- **Ignoring the abstain instruction** and answering from memory anyway when retrieval is empty.
- **Over-copying:** pasting passages verbatim (including copyrighted text) instead of synthesizing — a provenance and copyright concern; attribute and paraphrase.

## Evaluating RAG: two stages, two questions

RAG is a pipeline, so evaluate each stage, because a bad answer could be retrieval's fault or generation's:

**Retrieval quality** (from Lecture 2): recall@k, precision@k on queries with known relevant passages. *Did we fetch the right context?*

**Answer quality**, along three axes the RAG-evaluation literature has converged on:

- **Faithfulness / groundedness:** is every claim in the answer supported by the retrieved passages? (The anti-hallucination metric.) Check by verifying each claim against its citation — manually, or with an automated checker.
- **Answer relevance:** does the answer actually address the question?
- **Context relevance / precision:** were the retrieved passages actually relevant, or padded with noise?

Frameworks like **RAGAS** operationalize these; even a careful manual rubric on a held-out query set is worth far more than eyeballing a few answers. And measure the abstention behavior explicitly: on questions your corpus *cannot* answer, does the system correctly say so, or does it hallucinate?

## The end-to-end honesty check

The decisive experiment for this whole course's thesis: take a factual QA set, answer it with the bare model (no retrieval) and with RAG, and measure hallucination/faithfulness for each. RAG should show measurably fewer unsupported claims *when its corpus contains the answers* — and you should also show where RAG fails (answers outside the corpus, retrieval misses). Reporting both the win and the failure modes is the professional standard.

## Where this sits in the toolkit

RAG is the capstone technique of the "use large models responsibly" arc: it combines retrieval (classical + neural IR), generation (decoders), prompting (grounded-answer instructions), and evaluation (faithfulness metrics) into the standard architecture for trustworthy factual LLM applications. Many real capstones — and many real jobs — are some form of RAG.

**Takeaway:** grounded generation instructs the model to answer only from retrieved passages, cite them, and abstain when unsupported — with citation-checking as the key quality guard. Evaluate RAG in two stages: retrieval (recall@k) and answer (faithfulness, relevance, context precision), and prove the hallucination reduction empirically against the bare model while naming where RAG still fails. Grounding plus honest evaluation is the trustworthy-generation endgame.
