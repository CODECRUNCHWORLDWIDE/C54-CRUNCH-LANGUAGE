# Lecture 3 — Fine-tuning BERT and reading its contextual embeddings

Pretraining is done for you. This lecture is the part you do: adapt a pretrained BERT to your task, and understand the contextual embeddings that make it so much stronger than Week 3's static vectors.

## Contextual embeddings: the 'bank' problem, solved

In Week 3, "bank" had *one* vector, blending river-bank and money-bank senses into mush. BERT produces **contextual** embeddings: the vector for a token depends on the entire sentence it sits in. Feed BERT "I sat on the river bank" and "I deposited cash at the bank", and the two "bank" vectors are *different* — because self-attention blended each with its actual context. This is the promised fix for polysemy, and you can verify it directly:

```python
from transformers import AutoModel, AutoTokenizer
import torch
tok = AutoTokenizer.from_pretrained("bert-base-uncased")
model = AutoModel.from_pretrained("bert-base-uncased")
def bank_vec(sentence):
    enc = tok(sentence, return_tensors="pt")
    out = model(**enc).last_hidden_state[0]
    i = enc.tokens().index("bank")
    return out[i]
# cosine(bank_vec(river), bank_vec(money)) < cosine within same sense
```

The same word, two contexts, two vectors, low similarity — meaning is now context-dependent, exactly as language actually works.

## Fine-tuning: the mechanics

To fine-tune BERT for classification: load the pretrained model, add a small classification head on top of the `[CLS]` vector, and train the *whole thing* (or just the head) on your labeled data with a small learning rate.

```python
from transformers import AutoModelForSequenceClassification, TrainingArguments, Trainer
model = AutoModelForSequenceClassification.from_pretrained(
    "distilbert-base-uncased", num_labels=2)
args = TrainingArguments(output_dir="out", learning_rate=2e-5,
    per_device_train_batch_size=16, num_train_epochs=3, eval_strategy="epoch")
Trainer(model=model, args=args, train_dataset=train, eval_dataset=val,
        compute_metrics=metrics).train()
```

## The fine-tuning knobs that matter

- **Learning rate:** small — `2e-5` to `5e-5` is standard. The pretrained weights are already good; large steps would destroy them (**catastrophic forgetting**). This is the most important hyperparameter.
- **Epochs:** few — 2 to 4. BERT fine-tunes fast and overfits small datasets quickly. Watch validation loss.
- **Freezing vs full fine-tuning:** you can freeze BERT and train only the head (fast, cheaper, slightly weaker) or fine-tune everything (stronger, standard). Week 8 covers parameter-efficient middle grounds.
- **Sequence length:** BERT's max is 512 tokens; longer inputs must be truncated or chunked. Budget for it.

## Fine-tune vs feature-extract

Two ways to use BERT: (1) **feature extraction** — freeze BERT, use its embeddings as fixed features for any classifier; (2) **fine-tuning** — update BERT's weights for your task. Fine-tuning almost always wins when you have enough data and compute; feature extraction is cheaper and a fine fallback. Try both and measure.

```mermaid
flowchart TD
  A["Pretrained BERT"] --> B{"Choose approach"}
  B --> C["Feature extraction freeze BERT"]
  B --> D["Fine tuning update BERT weights"]
  C --> E["Fixed embeddings plus any classifier"]
  D --> F["Task specific fine tuned model"]
```
*Two ways to reuse pretrained BERT: freeze it for fixed features, or update its weights for the task.*

## Keep your baselines honest

BERT is powerful but not automatically better on *your* data. On small, clean, topically-separable datasets, your Week 2 TF-IDF model may match or beat it — at a thousandth of the cost. Always compare on the *same* test split with the *same* metrics, and count the cost (latency, memory, carbon). "We used BERT" is not a result; "BERT beat our tuned TF-IDF baseline by 6 macro-F1 points on held-out data, at 40× the inference latency" is.

**Takeaway:** BERT gives contextual embeddings (the same word gets sense-specific vectors) and fine-tunes to your task with a *small* learning rate and *few* epochs on top of the `[CLS]` summary. Fine-tuning usually beats feature extraction; both must be compared honestly against your cheap baselines on identical splits, cost included.
