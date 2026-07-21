# Lecture 2 — Normalization and tokenization

A network eats integers, so text must become a sequence of integer IDs. That happens in two stages: **normalize** (clean and standardize the raw string) then **tokenize** (split it into units and map each unit to an ID). Both stages are lossy, and knowing what you lose is the skill.

## Normalization: standardizing the string

Raw text is messy — mixed case, curly vs. straight quotes, accented characters encoded two different ways, stray whitespace. Normalization makes "the same thing" look the same:

- **Case folding:** `"Apple"` → `"apple"`. Helps when case is noise (sentiment), hurts when case is signal (Apple the company vs. apple the fruit, or proper nouns).
- **Unicode normalization (NFC/NFKC):** the character `é` can be one code point or `e` + a combining accent; NFC collapses them so string equality works.
- **Whitespace and punctuation:** collapse runs of spaces, decide whether punctuation is its own token or gets stripped.

Every one of these is a **judgment call**, not a default. Write your choices down; they are part of your experiment and they change your results.

## Tokenization: three strategies

**1. Whitespace / rule-based.** Split on spaces and punctuation. Simple, transparent, and language-dependent — it fails on languages that do not use spaces (Chinese) and mangles contractions ("don't").

**2. Word-level.** A fixed vocabulary of whole words. Intuitive, but two fatal problems: the vocabulary is huge (hundreds of thousands of words) and it still meets **out-of-vocabulary** words at test time, which all collapse to a single `[UNK]` token — throwing away information exactly when a rare, informative word appears.

**3. Subword (BPE / WordPiece / Unigram).** The modern default, used by BERT and GPT. Start from characters and *learn* to merge frequent pairs into subword units. Common words stay whole (`"the"`); rare words split into pieces (`"tokenization"` → `"token"`, `"##ization"`). This gives a fixed, modest vocabulary (say 30k–50k) with **no out-of-vocabulary problem** — any string can be built from subwords, down to single characters.

## Byte-Pair Encoding in one paragraph

BPE is a compression algorithm repurposed for text. Count all adjacent symbol pairs in your corpus; merge the most frequent pair into a new symbol; repeat until you hit your target vocabulary size. The learned merge list *is* the tokenizer. It is greedy, deterministic, and trained on your corpus, so it adapts to your domain — a tokenizer trained on medical text keeps `"cardiomyopathy"` whole where a general one would shatter it.

```mermaid
flowchart TD
  A["Start from characters"] --> B["Count adjacent pairs"]
  B --> C["Merge most frequent pair"]
  C --> D{"Target vocab size reached"}
  D -- No --> B
  D -- Yes --> E["Merge list is the tokenizer"]
```
*BPE learns its merge list by repeating count-and-merge until the vocabulary hits its target size.*

```python
from tokenizers import Tokenizer
from tokenizers.models import BPE
from tokenizers.trainers import BpeTrainer
from tokenizers.pre_tokenizers import Whitespace

tok = Tokenizer(BPE(unk_token="[UNK]"))
tok.pre_tokenizer = Whitespace()
tok.train(["corpus.txt"], BpeTrainer(vocab_size=8000,
          special_tokens=["[UNK]", "[PAD]", "[CLS]", "[SEP]"]))
print(tok.encode("tokenization is learnable").tokens)
```

## Special tokens

Real pipelines add reserved tokens: `[PAD]` (fill short sequences to a common length), `[UNK]` (fallback), `[CLS]`/`[SEP]` (sentence boundaries for BERT), `[BOS]`/`[EOS]` (begin/end for generation). They have IDs like any token; the model learns their meaning from how they are used.

**Takeaway:** normalization standardizes the string and tokenization splits it into IDs — both lossy, both judgment calls. Subword tokenization (BPE/WordPiece) is the modern default because it gives a fixed vocabulary with no out-of-vocabulary cliff. Whatever you choose, write it down: it silently shapes everything downstream.
