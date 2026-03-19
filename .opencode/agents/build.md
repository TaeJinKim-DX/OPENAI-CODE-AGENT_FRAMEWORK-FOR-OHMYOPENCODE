# build.md

Use this file only for implementation behavior.

## Goal

Implement the planned change with minimum risk and minimum scope.

## Build Rules

- Reuse existing structure first; add abstractions only when necessary.
- Keep request/response/status/error contracts stable unless explicitly requested.
- Keep LiteLLM as default model path.
- Validate input/policy before tool execution.
- Keep side-effecting actions explicit in code flow.
- Avoid hidden mutable/global behavior.
- Keep logging/audit and secret masking intact.
- Update tests with core logic changes.

## Completion Output

1. Changed files
2. Why each change was needed
3. Tests added/updated and results
4. Remaining risks
