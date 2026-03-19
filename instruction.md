# instruction.md

User guide for requesting work from Codex in this repository.

## Required Input

Include all four items in every task request:

1. Task scope
2. Constraints
3. Expected output format
4. Runtime (`python` or `typescript`)

## Recommended Prompt Template

```text
Task:
- [what to implement/fix]

Runtime:
- [python | typescript]

Constraints:
- preserve existing interfaces
- keep LiteLLM as default path
- update tests for core logic changes
- avoid unrelated refactoring
- prioritize performance quality/stability/cost before raw speed

Output:
- changed files
- implementation summary
- test results
- remaining risks
```

## Reference Order

`AGENTS.md` -> `AI_WORKFLOW.md` -> `.opencode/agents/plan.md` -> `docs/ai/runtime-language.md` -> selected runtime doc -> `.opencode/agents/build.md` -> `.opencode/agents/review.md` -> `docs/ai/git-conventions.md` -> `docs/ai/performance-patterns.md`
