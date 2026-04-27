# OpenClaw Memory Hybrid Retrieval

A local-first documentation project for building a hybrid retrieval stack over Markdown-based memory or knowledge files, inspired by practical OpenClaw memory operations.

This project describes a practical architecture that combines:

- vector retrieval over local embeddings
- lexical retrieval with SQLite FTS5
- query normalization and alias expansion
- reciprocal rank fusion (RRF)
- lightweight evidence-first reranking
- dirty-check based rebuild and verification workflows

It was designed for personal memory systems, local AI assistants, and Markdown knowledge bases that need better recall than pure vector search alone.

## Why this exists

Pure embedding search is often not enough for queries like:

- project nicknames
- internal shorthand
- exact identifiers
- mixed natural-language + exact-token queries

Examples:

- “database project”
- “AI database project”
- a specific project slug
- a colloquial name that should map to one canonical project

Hybrid retrieval fixes this by combining semantic and lexical signals instead of forcing one technique to do everything.

## What this repo contains

- `docs/architecture.md` — overall architecture and component boundaries
- `docs/indexing.md` — source discovery, vector indexing, lexical indexing
- `docs/querying.md` — hybrid querying, alias expansion, RRF, reranking
- `docs/migration.md` — how to migrate the stack to a new machine
- `docs/operations.md` — rebuild, dirty-check, verification, maintenance
- `docs/faq.md` — practical questions and trade-offs
- `examples/query_expansions.example.json` — example alias expansion config

## Design principles

1. Keep the memory retrieval chain separate from general workspace search.
2. Treat alias expansion as a first-class retrieval component.
3. Prefer evidence-first ranking over summary-first ranking for factual queries.
4. Make rebuild and verification explicit and automatable.
5. Stay local-first: avoid heavyweight external services unless necessary.

## Recommended stack

- Markdown source files
- local OpenAI-compatible embeddings endpoint
- one embedding model for the vector path
- SQLite FTS5 for the lexical path
- a lightweight application-side fusion layer

## License

MIT
