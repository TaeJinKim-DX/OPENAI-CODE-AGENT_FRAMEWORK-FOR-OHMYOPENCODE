# runtime-typescript.md

TypeScript-specific implementation rules.

## Use TypeScript When

- Product/web integration is central.
- Streaming UX is central.
- Tight coupling with Node.js services is required.

## Stack Baseline (adjustable with validation)

- Node.js 24.x LTS
- TypeScript
- LangGraph.js (primary orchestration)
- LangChain.js (optional helper layer)
- Zod (runtime schema validation)
- Fastify or Hono (API layer)

## TypeScript Rules

- Keep UI/gateway concerns separate from agent core logic.
- Keep explicit state transitions for multi-step workflows.
- Do not replace LiteLLM as default path.
- Avoid spreading business logic across routes/components.

## Version Policy

- Treat versions as baseline, not hard lock by default.
- Use lock files for deploy/release environments.
- Record reason and validation results when deviating from baseline.
