# Operations

## Daily operation model

A stable memory retrieval system should expose two main operational entrypoints:

1. dirty-check / incremental rebuild
2. full rebuild + verify

## Incremental rebuild

The dirty-check entrypoint should inspect:

- source file hash changes
- alias file hash changes
- alias config hash changes
- missing vector manifest
- missing lexical metadata
- obvious count mismatches

If clean:

- print a clear skip message

If dirty:

- rebuild vector index
- rebuild lexical index
- run regression queries

## Full rebuild + verify

A full rebuild workflow should:

- rebuild the vector index
- rebuild the lexical index
- run a small but meaningful regression suite
- print summary counters

Useful summary fields:

- total indexed items
- total chunks
- reused files
- reused chunks
- newly embedded chunks
- lexical docs count
- alias hash in effect
- top1 path for each regression query

## Recommended regression queries

Choose queries that exercise:

- alias expansion
- exact project lookup
- factual retrieval
- ranking quality

Examples:

- “database project”
- “AI database project”
- canonical project slug
- a recent operational topic

## Operational philosophy

If you cannot rebuild and verify the chain with one or two commands, the system is not operationally mature yet.
