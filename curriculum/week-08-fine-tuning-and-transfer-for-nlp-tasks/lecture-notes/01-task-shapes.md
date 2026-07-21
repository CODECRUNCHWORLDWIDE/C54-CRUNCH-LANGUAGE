# Lecture 1 — Fine-tuning across task shapes

Text tasks come in a handful of structural shapes, and fine-tuning adapts a pretrained model to each by changing only the *head* and the *loss* — the Transformer body is the same. Knowing the shapes lets you map almost any NLP problem onto a model you can fine-tune.

## The four common shapes

- **Sequence classification** (one label per text): sentiment, topic, spam. Head: a linear layer on the pooled representation (BERT's `[CLS]`). Loss: cross-entropy. You did this in Week 6.
- **Token classification** (one label per token): named-entity recognition, part-of-speech tagging. Head: a linear layer applied at *every* token position. Loss: per-token cross-entropy (masking padding and, carefully, subword continuation tokens). The subtlety: your Week-1 subword tokenizer splits words into pieces, so you must align word-level labels to subword tokens (label the first subword, mask the rest, or propagate).
- **Span extraction** (find a substring): extractive question answering — predict the start and end token of the answer span in a passage. Head: two linear layers predicting start-logits and end-logits. Loss: cross-entropy over positions.
- **Sequence-to-sequence** (text in, text out): translation, summarization, style transfer. Use an encoder–decoder model (T5, BART) and fine-tune with next-token loss on the target text.

```mermaid
flowchart TD
  T["Pretrained Transformer body"] --> S["Sequence classification head - one label per text"]
  T --> K["Token classification head - one label per token"]
  T --> Q["Span extraction head - start and end logits"]
  T --> G["Sequence to sequence head - encoder decoder"]
```
*The same pretrained body is reused; only the head and loss change per task shape.*

```python
from transformers import AutoModelForTokenClassification
model = AutoModelForTokenClassification.from_pretrained(
    "distilbert-base-uncased", num_labels=len(tag_set))
# labels aligned to subword tokens; -100 marks positions to ignore in the loss
```

## The recurring gotcha: label alignment

The single most common bug in token-level fine-tuning is misaligned labels. When "Washington" tokenizes to `["Wash", "##ing", "##ton"]`, your one NER label must be mapped onto three subword positions. The standard convention: label the first subword with the real tag and set the others to `-100` (Hugging Face's "ignore in loss" index). Get this wrong and your model trains on garbage labels while the code runs happily — a silent failure of exactly the kind Week 1 warned about.

## Everything-as-text: the T5 insight

A powerful unifying idea (T5, "Text-to-Text Transfer Transformer"): cast *every* task as text-in, text-out. Classification becomes "generate the label word"; regression becomes "generate the number as a string"; NER becomes "generate the entities." One model, one format, many tasks. This reframing foreshadows the prompting paradigm of Week 9, where a single decoder does every task with no task-specific head at all — you just describe the task in words.

## Choosing what to fine-tune

For each shape you still choose *how much* to adapt: the whole model, just the head, or something in between (next lecture). More trainable parameters means more capacity to fit your task and more risk of overfitting and forgetting. Match the amount of adaptation to the amount of labeled data you have — a few hundred labels rarely justify updating 100M parameters.

**Takeaway:** most NLP tasks reduce to four shapes — sequence classification, token classification, span extraction, and seq2seq — each fine-tuned by swapping the head and loss on a shared Transformer body. Token-level tasks demand careful subword-label alignment (the classic silent bug). The text-to-text framing unifies them all and points toward prompting.
