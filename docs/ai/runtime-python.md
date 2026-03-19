# runtime-python.md

Python-specific implementation rules.

## Use Python When

- RAG/search/embedding is central.
- Stateful orchestration/checkpointing is required.
- Data-heavy AI logic dominates.

## Stack Baseline (adjustable with validation)

- Python 3.14.x
- LangGraph (primary orchestration)
- LangChain (optional helper layer)
- Pydantic (contract validation)
- FastAPI (API layer)
- httpx (external HTTP)
- pytest + ruff + mypy

## Python Rules

- Keep endpoint layer thin; orchestration stays outside routes.
- Keep explicit state transitions for multi-step flows.
- Do not replace LiteLLM as default path.
- Avoid hidden global mutable state.

## Version Policy

- Treat versions as baseline, not hard lock by default.
- Use lock files for deploy/release environments.
- Record reason and validation results when deviating from baseline.
