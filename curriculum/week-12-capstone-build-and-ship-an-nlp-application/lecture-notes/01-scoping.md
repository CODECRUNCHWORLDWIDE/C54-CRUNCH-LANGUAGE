# Lecture 1 — Scoping a project that finishes

The most common capstone failure is not a weak model — it is a project scoped so big it never finishes, or so vague it cannot be evaluated. Before you build anything, scope deliberately. A finished, modest, honestly-evaluated project beats an ambitious unfinished one every time.

## Pick a task shape you have already built

You have four families of NLP system from this course; pick one whose shape you understand and whose data you can get:

- **Text classification / token labeling** (Weeks 2, 6, 8): sentiment, topic, intent, NER, content moderation. The most reliable capstone — clear metrics, strong baselines, finishes on time.
- **Text generation / summarization / seq2seq** (Weeks 7, 8): summarize a domain's documents, generate structured text. Higher risk (evaluation is hard, hallucination lurks), higher reward.
- **Retrieval-augmented question answering** (Week 10): a grounded, cited Q&A system over a corpus you assemble. Currently one of the most employable shapes, and a natural showcase of the whole course.
- **A fine-tuned or prompt-driven task** (Weeks 8, 9): adapt a pretrained model to a niche task with PEFT or a measured prompt system.

Match the system to *data you can legally and practically obtain*. The dataset is the constraint, not the architecture — decide it first.

## Make it evaluable from day one

A project you cannot measure is a project you cannot finish or defend. Before building, answer:

- **What is the metric?** The exact number that says whether it works (from Week 11 — the right one, disaggregated).
- **What is the baseline?** The documented, honest comparison you must beat — a majority class, a TF-IDF model (Week 2), a bare prompt, an off-the-shelf model. *No baseline, no result.* You cannot claim improvement without something to improve on.
- **What is held out?** The test set you touch once, and where it came from (watch for contamination).

If you cannot state the metric and the baseline before you start, the project is not scoped yet.

## Scope small, then stretch

Define a **minimum viable version** you are confident you can finish in the week — the smallest thing that is a complete, evaluated, shipped system — and a list of stretch goals you add only if time allows. Get the minimum working end to end *first* (Lecture 2's walking skeleton), including the boring parts (serving, the model card), then improve the model. A shipped B+ system beats an A+ model that never got served or documented.

```mermaid
flowchart TD
  A["Pick a task shape you have built"] --> B["Match to data you can get"]
  B --> C["Define the metric and baseline"]
  C --> D["Define the held out set"]
  D --> E["Scope a minimum viable version"]
  E --> F["Ship it end to end"]
  F --> G["Add stretch goals if time allows"]
```
*The scoping sequence that turns an idea into a capstone that finishes.*

## Good capstone shapes, concretely

- A sentiment or topic classifier for a domain you care about, fine-tuned and compared honestly to a TF-IDF baseline, served behind an API.
- A RAG system over a document set you assemble (a codebase's docs, a set of public papers, a wiki), with cited answers and a faithfulness evaluation.
- A summarizer for a specific document type, with ROUGE *and* a human/LLM-judge factuality rubric and a hallucination audit.
- A PEFT-adapted or measured-prompt system for a niche task, with a sensitivity study and a cost comparison.

**Takeaway:** scope a capstone that finishes — a task shape you have built, on data you can legally get, with the metric and baseline defined before you write code. Define a minimum viable version, ship it end to end first (including serving and the model card), then stretch. A complete, honestly-evaluated modest project always beats an ambitious unfinished one.
