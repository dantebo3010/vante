# One SQLite knowledge base per project, shared by its investigations

A project is a case workspace holding several investigations. Entities, relations, evidence and claims live at project level in a single SQLite file; seeds, leads, sessions and reports belong to an investigation. One database makes cross-investigation merging trivial (the graph is shared by construction) and keeps a project portable: zip the directory, hand it over. No database server is needed, and SQLite handles graph-style queries at OSINT scale.

## Considered Options

- One investigation = one directory = one DB: simpler, but investigations into the same subject couldn't share entities.
- Postgres or a graph database (Neo4j, Kùzu): rejected for v1. They need a server, lose portability and add nothing at this scale. A graph DB can be an export target later.
