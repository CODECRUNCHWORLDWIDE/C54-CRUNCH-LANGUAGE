# Lecture 3 — Seq2seq and the information bottleneck that summons attention

Classification maps a sequence to a label. But translation, summarization, and question-answering map a sequence to *another sequence* of different length. The **sequence-to-sequence** (seq2seq) encoder–decoder architecture (Sutskever et al., 2014) is how, and its central flaw is the direct motivation for attention.

## Encoder then decoder

Two RNNs (usually LSTMs) in series:

1. **Encoder:** reads the entire input sequence and compresses it into a fixed-size **context vector** — typically its final hidden state. This vector is meant to summarize the whole input.
2. **Decoder:** starts from that context vector and generates the output sequence one token at a time, feeding each generated token back in as the next input, until it emits an end-of-sequence token.

```mermaid
flowchart LR
  Input["Input sequence"] --> Encoder["Encoder RNN"]
  Encoder --> Context["Fixed size context vector"]
  Context --> Decoder["Decoder RNN"]
  Decoder --> Token["Generated token"]
  Token --> Decoder
  Decoder --> Output["Output sequence"]
```
*The encoder compresses the whole input into one context vector; the decoder unrolls from it, feeding its own output back in.*

```
context = encoder(input_tokens)          # one fixed vector
h = context
for step:
    token, h = decoder(prev_token, h)    # generate one output token
    if token == EOS: break
```

## Teacher forcing and exposure bias

During training we usually feed the decoder the *true* previous token rather than its own prediction — **teacher forcing** — because it makes training stable and fast. But at inference the decoder must consume its *own* previous outputs, including its mistakes. This train/test mismatch is **exposure bias**: the model never practiced recovering from its own errors, so a single early mistake can derail the rest of the generation. It is a real, named limitation you should be able to describe.

## The information bottleneck

Here is the flaw that changed the field. The encoder must cram *everything* about the input — a 40-word sentence, all its nouns, clauses, and nuances — into a *single fixed-size vector*. For short inputs this is fine. For long inputs it is a disaster: the one vector cannot hold it all, and translation quality falls off a cliff as sentences get longer. The decoder, generating the tenth output word, has no way to "look back" at the specific input word it should be translating right now; it only has the one blurry summary.

## The fix, named now, built next week

**Attention** (Bahdanau et al., 2015) removes the bottleneck: instead of one fixed context vector, let the decoder, at *each* output step, look back over *all* the encoder's hidden states and take a weighted combination — focusing on the input words most relevant to the word it is generating now. Translation quality on long sentences jumped immediately. Attention was invented as a patch for the seq2seq bottleneck; within a few years, researchers realized attention was so powerful you could throw the RNN away entirely and keep only the attention — which is the **Transformer**, and the whole back half of this course.

## Decoding: how you turn probabilities into text

A decoder outputs a probability distribution over the vocabulary at each step. Turning that into a sequence is its own craft: **greedy** (take the argmax each step — fast, myopic), **beam search** (keep the top-`k` partial sequences — better for translation), and **sampling** methods (for open-ended generation — Week 7). Decoding strategy materially changes output quality; it is not an afterthought.

**Takeaway:** seq2seq uses an encoder RNN to compress the input into a context vector and a decoder RNN to generate the output. Teacher forcing causes exposure bias, and — decisively — cramming the whole input into one fixed vector is an information bottleneck that cripples long inputs. Attention was invented to fix exactly this, and it grew into the Transformer. You have now earned next week.
