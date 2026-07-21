# Challenge 1 — Train a domain tokenizer and defend the vocab size

A tokenizer trained on general English handles domain text poorly — it shatters domain terms into many pieces, lengthening sequences and blurring meaning.

1. Pick a specialized corpus (code, legal text, medical notes, tweets — your choice) and train two BPE tokenizers on it, one small (~2000 merges) and one larger (~16000 merges).
2. Compare average tokens-per-document for each, and compare both against a general pretrained tokenizer (e.g. `bert-base-uncased`) on the same domain text.
3. Inspect ten domain-specific terms: how many pieces does each tokenizer split them into? Which vocabulary size keeps the most domain terms whole?
4. Write a short recommendation: which vocabulary size would you ship for this domain, and what is the cost of going bigger (larger embedding table, rarer tokens seen less often during training)?

There is no single right answer — the skill is reasoning about the trade-off between sequence length, vocabulary size, and how often each token is seen. Defend your pick with your own numbers.
