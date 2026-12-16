# LangSmith tracing forced off; no vante telemetry

LangChain/LangGraph send traces off-host whenever `LANGCHAIN_*`/`LANGSMITH_*` environment variables are set, which is common on developer machines. For an OSINT tool that would leak subjects and findings. vante therefore forces tracing off unless it is enabled in vante's own config, and sends no telemetry of its own.
