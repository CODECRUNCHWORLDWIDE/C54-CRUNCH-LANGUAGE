# Mini-Project — A Strong, Interpretable Classical Baseline

## Brief

Build the baseline that keeps you honest. Every deep-learning model you train in later weeks will be compared against this number, so build it well: strong, reproducible, interpretable, and with its failure modes documented.

## Requirements

1. **Data:** a labeled text-classification dataset you are allowed to use, with a fixed train/validation/test split (set seeds).
2. **Baseline:** report the majority-class accuracy so improvement is measurable.
3. **Features:** TF-IDF with tuned `min_df`, stop-word handling you justify, and n-grams (`(1,2)` or higher — justify).
4. **Model:** logistic regression or linear SVM, with any regularization strength chosen on the validation set, then evaluated **once** on the test set.
5. **Report:** accuracy and macro-F1 vs the baseline; a confusion matrix; and the top positive/negative features per class with a paragraph interpreting them.
6. **Error analysis:** at least three misclassified examples, each explained in terms of what bag-of-words cannot represent.

## Stretch

- Add character n-grams and see if they help (they often do for noisy text and morphologically rich languages).
- Calibrate the classifier's probabilities and plot a reliability curve.

## What you're proving

You can build a strong, interpretable NLP system fast — and you understand its limits well enough to know when a Transformer is worth its cost. A team that skips this step ships expensive models that do not beat a linear baseline; you will never be that team.
