# Lecture 1 — Why retrieval-augmented generation

A large language model is a compressed, lossy memory of its training data — with three crippling properties for factual work: its knowledge is *frozen* at training time, *uncitable* (it cannot point to a source), and *unreliable* (it hallucinates plausibly). RAG addresses all three by separating *knowledge* (in a document store you control) from *language ability* (in the model). This lecture is the case for that separation.

## The three problems with parametric knowledge

1. **Staleness.** A model trained with a 2023 cutoff knows nothing after it. Your company's document written yesterday is invisible to it. Retraining to add knowledge is enormously expensive.
2. **No provenance.** Ask a model a fact and it gives you an answer with no source. You cannot verify it, cite it, or audit it. For anything consequential — medicine, law, finance, internal docs — an unciteable answer is unusable.
3. **Hallucination.** As Week 7 established, the model will confidently fabricate when its memory is thin, and you cannot tell from the fluent output which answers are grounded and which are invented.

## The RAG idea: retrieve, then generate

RAG restructures the system: keep the knowledge *outside* the model, in a searchable corpus, and fetch the relevant pieces at query time.

```
question → retrieve relevant passages from your corpus
         → put passages + question in the prompt
         → model answers USING the passages, and cites them
```

The model's job shifts from "recall the fact from memory" to "read these provided passages and answer from them" — a *reading comprehension* task, which models are far better and more faithful at than open-ended recall. The knowledge comes from documents you trust; the model supplies fluency and synthesis.

```mermaid
flowchart LR
  Q["User question"] --> R["Retrieve passages from corpus"]
  R --> P["Assemble prompt with passages plus question"]
  P --> M["Model reads and answers"]
  M --> C["Answer with citations"]
```
*Retrieve-then-generate: knowledge lookup happens before the model writes.*

## What this buys you

- **Fresh, updatable knowledge:** add or edit a document and the system knows it immediately — no retraining. Knowledge and model are decoupled.
- **Provenance and citations:** answers point to the passages they came from, so a human can verify. This alone makes generation usable for serious domains.
- **Reduced (not eliminated) hallucination:** grounding the model in real text sharply cuts fabrication *when retrieval succeeds*. The failure mode shifts from "invents facts" to "retrieves the wrong passage" — which is at least *inspectable*.
- **Access control and scoping:** you decide what corpus the model can see, which matters for private or sensitive data.

## The honest caveats, stated up front

RAG is not magic, and this course insists you know its failure modes:

- **Garbage retrieval → garbage answer.** If retrieval surfaces irrelevant or wrong passages, the model grounds its answer in them faithfully — and is confidently wrong. Retrieval quality caps everything.
- **The model can still ignore the context** and answer from parametric memory, or blend the two, producing a citation that does not actually support the claim. You must check that citations support their claims.
- **Conflicting sources** confuse the model; it may pick arbitrarily.
- **It is a pipeline**, so errors compound: chunking, embedding, retrieval, and generation each add failure modes.

The overall picture: RAG is the strongest *practical* hallucination mitigation and the standard architecture for factual LLM applications — *and* it demands evaluation at every stage, which is exactly what the rest of this week builds.

**Takeaway:** RAG separates knowledge (a searchable document store you control) from language ability (the model), turning factual answering into grounded reading comprehension with citations. It fixes staleness and provenance and sharply reduces hallucination — but only as far as retrieval is good, so retrieval quality caps the whole system and every stage must be evaluated.
