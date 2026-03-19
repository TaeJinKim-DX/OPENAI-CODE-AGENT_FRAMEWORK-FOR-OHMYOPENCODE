# AI_WORKFLOW.md

Execution hub for Codex-based development in this repository.

## Flow

1. Read `AGENTS.md`.
2. Run analysis using `.opencode/agents/plan.md`.
3. Read `docs/ai/runtime-language.md`.
4. Use only the runtime doc selected by the user:
   - `docs/ai/runtime-python.md`, or
   - `docs/ai/runtime-typescript.md`
5. Implement using `.opencode/agents/build.md`.
6. Validate using `.opencode/agents/review.md`.
7. Apply commit/branch rules from `docs/ai/git-conventions.md`.
8. Apply performance checks from `docs/ai/performance-patterns.md`.
9. Run tests and report results.

## Non-Negotiable Rules

- Runtime language is user-selected. AI does not choose runtime.
- LiteLLM Gateway is the default LLM path.
- Keep request/response contracts and status semantics stable.
- Validate policy/input before tool execution.
- Keep structured logging/audit traceability and secret masking.
- Update tests when core logic changes.
- Keep side effects explicit and controllable.
- Prioritize quality, stability, and cost efficiency before raw latency.
