# Migration

## Goal

Move the memory hybrid retrieval stack to a new machine without carrying over private environment assumptions.

## What to migrate

Minimum useful set:

- source files (`MEMORY.md`, daily notes, weekly notes, session notes, topic notes)
- retrieval scripts
- alias expansion config

Optional:

- existing vector index artifacts
- lexical SQLite index
- manifests and verification logs

In most cases, the safest strategy is:

> migrate source files + scripts, then rebuild on the target machine

## Prerequisites on the target host

- Python 3
- SQLite with FTS5 support (Python sqlite3 is usually enough)
- local OpenAI-compatible embeddings endpoint
- embedding model available on that endpoint

## Migration steps

### 1. Copy source files

Copy:

- long-term memory file
- daily notes
- weekly notes
- session notes
- topic notes

### 2. Copy retrieval scripts

Copy the scripts for:

- vector indexing
- lexical indexing
- hybrid querying
- dirty-check rebuild
- full rebuild and verify

### 3. Copy alias expansion config

Do not forget the alias config.
This is a real part of retrieval quality.

### 4. Configure embedding endpoint

Set environment variables as needed, for example:

- `EMBED_URL`
- `EMBED_MODEL`
- `INDEX_DIR`
- `WORKSPACE`

### 5. Rebuild on target host

Run the full rebuild + verification workflow.

### 6. Validate with regression queries

Use representative queries such as:

- project nicknames
- exact project slugs
- recent activity questions
- thematic memory questions

## Migration anti-patterns

Avoid:

- hard-coded private absolute paths in docs
- mixing general workspace search with memory retrieval
- relying only on summary docs for alias mapping
- skipping verification after rebuild
