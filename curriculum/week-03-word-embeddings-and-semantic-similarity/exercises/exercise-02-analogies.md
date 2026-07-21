# Exercise 2 — Word analogies by vector arithmetic

**Goal:** reproduce (and stress-test) the analogy result.

## Tasks

1. Implement `analogy(a, b, c)` = nearest word to `vec(b) − vec(a) + vec(c)`, excluding the three input words.
2. Test classic analogies: man:woman :: king:? ; France:Paris :: Japan:? ; walk:walked :: run:? . Report which succeed.
3. Now find analogies that **fail** — construct at least three where the returned word is wrong. Categorize why (polysemy, rare words, relationships not captured).
4. Report an overall success rate on a set of 20 analogies you assemble.

## Deliverable

A notebook with the successes, the failures, and your success rate. The honest framing — that analogies are a striking but imperfect demonstration, not a reasoning engine — is the point.
