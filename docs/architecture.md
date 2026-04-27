# Architecture

## Overview

The system is split into five layers:

1. **Source files**
2. **Vector index**
3. **Lexical index**
4. **Hybrid query layer**
5. **Operations and rebuild workflows**

This separation matters. General workspace search and memory retrieval should not be treated as the same system.

## 1. Source files

Typical inputs:

- `MEMORY.md` or equivalent long-term memory file
- daily notes like `memory/YYYY-MM-DD.md`
- weekly summaries
- session notes
- topic notes

Recommended rule: long-term summary, recent evidence, and thematic notes should all be indexable, but they should not be flattened conceptually.

## 2. Vector index

Purpose:

- semantic retrieval
- concept-level matching
- paraphrase tolerance

Recommended output:

- one JSONL or SQLite-backed vector index
- one manifest file recording source hashes, model, and rebuild state

Important:

- keep model identity explicit
- record file hashes for incremental rebuilds
- deduplicate path/chunk collisions

## 3. Lexical index

Purpose:

- exact identifiers
- aliases
- project names
- literal phrase matching

Recommended implementation:

- SQLite FTS5

Recommended fields:

- path
- title
- document type
- headings
- content
- aliases

## 4. Hybrid query layer

Query flow:

1. normalize input
2. expand aliases
3. run lexical retrieval
4. run vector retrieval
5. fuse results with RRF
6. apply lightweight reranking bonuses

Recommended reranking signals:

- exact alias hit
- title hit
- path hit
- token hit count
- document type prior
- freshness prior

## 5. Operations layer

A production-friendly memory retrieval chain needs:

- dirty-check entrypoint
- full rebuild entrypoint
- regression queries
- explicit summary output

Without this, the system drifts and becomes hard to trust.

## Why not use a single search engine for everything?

Because memory retrieval has different expectations from generic workspace search.

Memory queries often need:

- personal aliases
- recent evidence
- summary docs plus raw logs
- explainable ranking

A dedicated memory chain gives much better control.
