# AGENTS.md

Codex-first entrypoint for this repository.

Read these in order before implementation:
1. `AI_WORKFLOW.md`
2. `.opencode/agents/plan.md`
3. `docs/ai/runtime-language.md` (runtime is user-selected)
4. `docs/ai/runtime-python.md` or `docs/ai/runtime-typescript.md` (as explicitly requested by user)
5. `.opencode/agents/build.md`
6. `.opencode/agents/review.md`
7. `docs/ai/git-conventions.md`
8. `docs/ai/performance-patterns.md`

Core invariants that must remain unchanged:
- Keep LiteLLM Gateway as the default LLM path.
- Preserve request/response contracts and status semantics.
- Keep policy validation before tool execution.
- Keep structured logging/audit traceability and secret masking.
- Update tests with core logic changes.
- Keep side effects explicit and controllable.
- Prioritize output quality/stability/cost efficiency before raw latency tuning.

Scope note:
- This file is intentionally lightweight and link-only.
- Detailed rules live in the linked documents above.
