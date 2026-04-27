# OpenClaw Memory Hybrid Retrieval

A local-first documentation project for building a hybrid retrieval stack over Markdown-based memory or knowledge files, inspired by practical OpenClaw memory operations.

English | [中文说明](./README.zh-CN.md) | [中文总览](./docs/overview.zh-CN.md)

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
- `docs/reference-implementation.md` — minimal implementation skeleton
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

## Architecture at a glance

![Architecture diagram](./docs/architecture.svg)

```mermaid
flowchart TD
    A[Markdown memory sources] --> B[Vector index builder]
    A --> C[Lexical index builder]
    A --> D[Alias expansion config]
    B --> E[Vector index]
    C --> F[SQLite FTS5 index]
    D --> G[Query normalization + alias expansion]
    E --> H[Hybrid query layer]
    F --> H
    G --> H
    H --> I[RRF fusion]
    I --> J[Evidence-first reranking]
    J --> K[Top results + verification]
```

## How to adapt this to your own assistant

You do not need to use OpenClaw specifically.

The ideas in this repo can be adapted to any assistant or local knowledge system that has:

- a Markdown note corpus
- a local or remote embeddings endpoint
- one place to run rebuild scripts
- one place to store lexical index artifacts

A minimal adaptation path is:

1. define your memory source globs
2. build one vector index with file-hash reuse
3. build one SQLite FTS5 lexical index
4. add a small alias expansion config
5. fuse lexical + vector retrieval with RRF
6. add a dirty-check entrypoint and a full rebuild + verify entrypoint

## Roadmap

- [x] architecture, indexing, querying, migration, operations docs
- [x] example alias expansion config
- [x] public, path-scrubbed documentation layout
- [ ] reference implementation skeleton
- [ ] sample verification script templates
- [ ] optional section-level lexical indexing notes
- [ ] optional ANN / vector-db scaling notes

## License

MIT
