# Querying

## Why hybrid retrieval

Pure vector retrieval is strong at semantics but weak at exact tokens.
Pure lexical retrieval is strong at exact tokens but weak at paraphrases.

A memory system needs both.

## Query stages

### 1. Normalization

Normalize the query into a stable form:

- trim whitespace
- standardize punctuation where useful
- tokenize for both lexical and rule-based features

### 2. Alias expansion

Alias expansion is a first-class component, not a workaround.

Examples:

- “database project” → canonical project slug
- “AI database project” → canonical project slug
- shorthand → official project name

Expansion should:

- preserve the original query
- add retrieval hints
- not replace the user’s original intent

## Example alias config

See `examples/query_expansions.example.json`.

## 3. Lexical retrieval

Use FTS5 to retrieve exact or near-exact matches over:

- path
- title
- headings
- content
- aliases

## 4. Vector retrieval

Use a local embeddings endpoint and one stable embedding model.

Retrieve top-N semantic candidates.

## 5. Fusion

Recommended default: **Reciprocal Rank Fusion (RRF)**.

Why:

- lexical scores and vector scores are not naturally comparable
- RRF works well with rank positions instead of raw score calibration

## 6. Evidence-first reranking

After fusion, apply lightweight bonuses for:

- exact alias match
- title hit
- path hit
- token hit count
- document type priors
- freshness priors

## Ranking philosophy

For factual memory queries, prefer:

- concrete daily or topical evidence first
- long-term summary docs in the top group, but not always at rank 1

This keeps results grounded in actual evidence rather than only summaries.
