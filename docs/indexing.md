# Indexing

## Source discovery

A practical memory system usually indexes multiple note classes:

- long-term memory
- daily notes
- weekly summaries
- session notes
- topic notes

The indexer should treat these as one corpus, but preserve document type metadata.

## Vector indexing

Recommended responsibilities:

- discover source files
- hash each file
- chunk text by paragraph or section boundaries
- reuse old embeddings when chunks are unchanged
- write a manifest with rebuild metadata

Useful manifest fields:

- generated timestamp
- source count
- file hashes
- embedding model
- embedding endpoint
- reused files
- reused chunks
- newly embedded chunks
- alias config hashes

## Lexical indexing

Use SQLite FTS5 as the lexical engine.

Why:

- local-first
- simple to ship
- low operational overhead
- good enough for exact and phrase-heavy retrieval

Recommended stored metadata:

- path
- relative path
- title
- document type
- headings
- content
- aliases
- file hash
- indexed timestamp

Also store a small `meta` table for:

- source count
- alias file hash
- alias config hash
- generated timestamp

This makes dirty-check cheaper and simpler.

## Chunking guidance

For the vector path:

- prefer paragraph or sentence-group chunking
- avoid giant chunks
- preserve headings where possible

For the lexical path:

- document-level indexing is acceptable as a first version
- section-level lexical indexing can be added later if snippets are too coarse

## Incremental rebuild strategy

A good first implementation:

- skip unchanged files completely
- reuse unchanged chunk embeddings
- rebuild lexical index only when source state changes

A more advanced future version can support per-document lexical updates.
