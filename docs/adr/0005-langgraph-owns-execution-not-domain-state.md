# LangGraph owns execution state; the vante store owns domain truth

Agents run on LangGraph, chosen for checkpointing/resume, `interrupt()` for human approval, and subgraphs (which fit a future hierarchical topology). LangGraph state holds only execution concerns: agent loops, conversation history, interrupts and checkpoints (stored in the project's SQLite). Entities, evidence, claims and leads are read and written only through vante tools against the vante store, never kept in graph state. That way the knowledge base isn't tied to LangGraph's internals, and a lost checkpoint loses a conversation, never findings.

## Considered Options

pydantic-ai (lighter, typed), LiteLLM plus a custom loop, OpenAI Agents SDK, and Claude Agent SDK (Claude-only, needs the Claude Code runtime). LangGraph was chosen for its interrupt and checkpoint model.
