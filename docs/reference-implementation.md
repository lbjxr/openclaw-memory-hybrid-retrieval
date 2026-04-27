# Reference Implementation Skeleton

This document outlines a minimal implementation skeleton for a local-first memory hybrid retrieval system.

The goal is not to prescribe one exact codebase, but to provide a practical baseline that teams can adapt.

---

## 1. Suggested repository layout

```text
memory-hybrid-retrieval/
├─ memory/
│  ├─ MEMORY.md
│  ├─ YYYY-MM-DD.md
│  ├─ weekly/
│  ├─ session-notes/
│  └─ topic-notes/
├─ scripts/
│  └─ memory/
│     ├─ memory_common.py
│     ├─ memory_index.py
│     ├─ memory_lexical_index.py
│     ├─ memory_hybrid_search.py
│     ├─ memory_reindex_if_dirty.sh
│     └─ memory_rebuild_and_verify.sh
├─ config/
│  └─ query_expansions.json
├─ index/
│  ├─ memory.index.jsonl
│  ├─ memory.index.manifest.json
│  └─ memory_lexical.sqlite
└─ reports/
   └─ retrieval-regression.txt
```

---

## 2. Core responsibilities by file

## `memory_common.py`

Shared utilities:

- source file discovery
- file hashing
- document type detection
- query tokenization
- alias loading
- embedding requests
- cosine similarity helpers
- snippet generation
- dirty-check state helpers

## `memory_index.py`

Vector indexing responsibilities:

- scan source files
- compute file hashes
- chunk documents
- reuse old embeddings when possible
- embed only changed chunks
- write JSONL index
- write manifest with rebuild stats

## `memory_lexical_index.py`

Lexical indexing responsibilities:

- scan the same source set
- write one SQLite `docs` table
- write one FTS5 virtual table
- store aliases into lexical index fields
- store compact rebuild metadata in a `meta` table

## `memory_hybrid_search.py`

Query-time responsibilities:

- normalize query
- expand aliases
- run lexical search
- run vector search
- deduplicate vector results by document path
- fuse with RRF
- apply evidence-first reranking bonuses
- print top results and snippets

## `memory_reindex_if_dirty.sh`

Operational responsibilities:

- compare current source state with recorded state
- detect whether rebuild is needed
- skip when clean
- rebuild when dirty
- optionally support `--force`

## `memory_rebuild_and_verify.sh`

Verification responsibilities:

- rebuild vector index
- rebuild lexical index
- run regression queries
- print rebuild summary
- print top1 result paths for quick operator review

---

## 3. Minimal data contracts

## Vector index item

Example:

```json
{
  "id": "chunk-sha1",
  "path": "memory/2026-04-21.md",
  "text": "chunk text...",
  "embedding": [0.01, -0.02, 0.13]
}
```

## Vector manifest

Should include at least:

- generated timestamp
- source files
- file hashes
- source count
- embedding model
- embedding endpoint
- reused/new chunk stats
- alias config hashes

## Lexical row

Suggested fields:

- path
- rel_path
- title
- doc_type
- headings
- content
- aliases
- file hash
- indexed timestamp

## Alias config

Suggested format:

```json
{
  "aliases": [
    {
      "label": "project cluster",
      "keys": ["database project", "project-x"],
      "expand": ["project-x", "snapshot scheduler"]
    }
  ],
  "doc_aliases": {
    "MEMORY.md": ["database project", "project-x"]
  }
}
```

---

## 4. Recommended scoring pipeline

A minimal but effective scoring approach:

1. lexical search top-N
2. vector search top-N
3. RRF fusion
4. rerank bonuses for:
   - exact alias hit
   - title hit
   - path hit
   - token hit count
   - document type prior
   - freshness prior

For factual memory queries, keep the ranking philosophy:

> concrete evidence first, summaries near the top but not always first

---

## 5. Regression query design

Good regression queries should cover:

- alias expansion
- exact slug lookup
- colloquial project references
- recent factual recall

Example categories:

- “database project”
- “AI database project”
- canonical slug query
- topic-specific query

---

## 6. Practical implementation advice

### Start simple

Do not begin with:

- vector databases
- ANN services
- distributed indexing
- model-heavy rerankers

A simple local stack is usually enough for a surprisingly long time.

### Keep evidence and summaries separate

Long-term memory files are useful, but they should not erase concrete daily evidence in ranking.

### Keep rebuild state explicit

If your operator cannot answer “what changed and why did we rebuild?” then your maintenance path is too opaque.

---

## 7. Future upgrades

Common next steps:

- section-level lexical indexing
- incremental lexical updates
- ANN for larger corpora
- configurable document type priors
- optional learned reranking
