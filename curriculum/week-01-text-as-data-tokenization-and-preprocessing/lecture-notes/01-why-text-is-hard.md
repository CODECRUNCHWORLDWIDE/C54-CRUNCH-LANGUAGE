# Lecture 1 — Why language is hard for machines

Natural-language processing is the branch of machine learning that works on human text and speech. It is worth starting with *why it is hard*, because every technique in this course is a response to a specific difficulty — and if you understand the difficulty, the technique is obvious instead of arbitrary.

## Text is discrete, symbolic, and sequential

An image is already numbers: a grid of pixel intensities you can feed straight into a network. Text is a sequence of **symbols** — characters, words — that mean nothing numerically. `"cat"` and `"cot"` differ by one letter but not by one "unit" of meaning; `"good"` and `"great"` share no letters but are close in meaning. There is no built-in notion of distance. Our whole first half of the course is about *manufacturing* a useful notion of distance for language.

## The hard properties of language

- **Ambiguity.** "I saw her duck" — did she lower her head, or do you see her waterfowl? Words have multiple senses; sentences have multiple parses.
- **Compositionality.** Meaning is built from parts, but not simply. "not bad" is positive; "bad" is negative; the word "not" flips it.
- **Long-range dependence.** "The keys that the man who owns the house left on the table *are* missing" — "keys" and "are" agree across a dozen words. Models that only look nearby fail here.
- **Open vocabulary.** People coin words constantly (hashtags, names, typos). Any fixed word list will meet words it has never seen.
- **Scale of the space.** English has hundreds of thousands of word forms; the number of possible sentences is effectively infinite.

## The plan of attack

The history of NLP — and the arc of this course — is a ladder of representations, each fixing a weakness of the last:

1. **Counts** (Weeks 1–2): treat a document as a bag of word counts. Crude, but a shockingly strong baseline.
2. **Embeddings** (Week 3): give each word a dense vector so that similar words sit close together. Distance is now meaningful.
3. **Sequence models** (Week 4): read words in order and carry a memory, so context matters.
4. **Attention & Transformers** (Weeks 5–7): let every word look directly at every other word, at scale. This is the architecture behind every modern language model.
5. **Transfer & prompting** (Weeks 8–10): reuse a model pretrained on the whole internet, adapt it cheaply, and steer it with instructions and retrieved facts.
6. **Evaluation & safety** (Week 11): measure whether any of it actually works, and where it harms.

```mermaid
flowchart TD
  A["Counts bag of words"] --> B["Embeddings dense vectors"]
  B --> C["Sequence models with memory"]
  C --> D["Attention and Transformers"]
  D --> E["Transfer and prompting"]
  E --> F["Evaluation and safety"]
```
*Each rung of the course ladder fixes a specific weakness of the one below it.*

Every rung is a response to a limitation of the rung below. Keep that ladder in your head; it is the map for the whole course.

## A word of honesty up front

None of these systems "understand" language the way you do. They model the *statistics* of which symbols follow which. That is astonishingly powerful — it produces fluent translation, useful summaries, working code — but it is also why they confidently produce fluent nonsense. Throughout this course we will say precisely what a model computes and how we measured it, and we will never dress up "predicts the next token well" as "understands."

**Takeaway:** language is discrete, ambiguous, compositional, long-range, and open-vocabulary. Every technique in C54 is a specific fix for one of those difficulties. NLP is the craft of manufacturing useful numerical structure over symbols — starting, this week, with turning text into tokens.
