# The lead agent's context comes from graph queries and full-text search, not vector RAG

Structured knowledge (entities, relations, leads) has exact answers, so the lead agent gets it through graph query tools that are complete and carry provenance, rather than through approximate embedding retrieval. Unstructured evidence text is searched with SQLite FTS5, which finds the exact strings OSINT usually needs (handles, emails, wallet addresses) and sends nothing off-host. Semantic search may be added later, but only with a local embedding model, so captured text never goes to an embedding API.
