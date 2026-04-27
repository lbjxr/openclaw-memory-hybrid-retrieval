# FAQ

## Why not use only vector search?

Because exact names, aliases, and identifiers are common in memory systems.
Vector-only retrieval misses too many of them.

## Why not use only BM25 / keyword search?

Because users often remember concepts, not exact wording.
Keyword-only retrieval fails on paraphrases and semantic reformulations.

## Why use SQLite FTS5?

Because it is local, simple, and operationally lightweight.
It is a strong default for a private Markdown knowledge base.

## Why use RRF instead of weighted score blending?

Because lexical and vector scores often live on incompatible scales.
RRF avoids fragile score calibration.

## Should long-term summary docs always rank first?

Not for factual queries.
For evidence-oriented questions, concrete daily or topical records should often outrank summary docs.

## When should I add ANN or a vector database?

Only after JSONL-based or simple local indexing becomes too slow for your corpus size.
Start simple.
