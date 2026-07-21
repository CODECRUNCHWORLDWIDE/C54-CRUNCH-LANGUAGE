# Exercise 1 — Set up and load a corpus

**Goal:** a working environment and a real corpus in memory.

## Steps

1. Create a virtual environment and install `torch`, `transformers`, `datasets`, `tokenizers`, `scikit-learn`, `numpy`, and `matplotlib`.
2. Load a small public text dataset with `datasets.load_dataset` — e.g. a few thousand movie reviews (`imdb`), news headlines, or a tiny text file you supply. Print the number of documents and one full example.
3. Compute and print basic corpus statistics: total documents, total characters, and the distribution of document lengths (min, median, max) measured in whitespace-split words. Plot a histogram of lengths.
4. Note the single longest and shortest document and eyeball whether they are real text or junk (empty strings, HTML tags, encoding errors).

## Deliverable

A notebook that loads the corpus and prints its statistics with a length histogram. You should be able to state, in one sentence, what kind of text this is and roughly how long a typical document is — you will design every later choice around that.
