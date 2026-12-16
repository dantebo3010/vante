# Adapters return vante's schema; vante never parses tool output

Every adapter returns JSONL in vante's entity/relation/evidence schema, and vante only validates and stores it. Container adapters do the parsing inside their image (tool plus wrapper), so vante has no host-side code per tool. Parsing is deterministic, never an LLM transcribing tool output, which prevents hallucinated entities and keeps the provenance rule enforceable. It also means no plugin code is loaded on the host, which keeps a frozen binary possible later.

## Considered Options

- Host-side Python parsers per tool: rejected. Every new tool would need a vante release, and plugins can't be added to a frozen binary.
- Letting agents read raw tool output: rejected. The context fills with noise, and the store would depend on LLM transcription.
