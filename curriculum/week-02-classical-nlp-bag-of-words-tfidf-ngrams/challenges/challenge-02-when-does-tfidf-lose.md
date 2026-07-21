# Challenge 2 — Find where bag-of-words breaks

Classical methods fail in specific, predictable ways. Construct examples that break yours, so you understand *why* the next weeks exist.

1. Build (or find) example pairs your TF-IDF classifier gets wrong that a human gets trivially right. Aim for at least three categories: **negation** ("not good" vs "good"), **word order** ("dog bites man" vs "man bites dog" for a task where it matters), and **synonymy / paraphrase** (two reviews with the same sentiment but no shared content words).
2. For each, explain in terms of the representation *why* bag-of-words cannot get it right — point to the exact information the model does not have.
3. For each category, name which later technique in this course fixes it (embeddings, sequence models, or attention) and how.

**Deliverable:** a short report with your breaking examples mapped to their fixes. This is the motivation for the entire rest of the course, discovered by your own hand rather than taken on faith.
