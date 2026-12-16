# No third-party integrations in v1

v1 ships only built-in adapters, specialists and entity types; there is no plugin loading or external adapter registry. This keeps the schema, the adapter contract and security hardening under one set of hands until they've been proven. The adapter contract and the specialist file format are kept clean enough that opening them up later is mostly a policy change.
