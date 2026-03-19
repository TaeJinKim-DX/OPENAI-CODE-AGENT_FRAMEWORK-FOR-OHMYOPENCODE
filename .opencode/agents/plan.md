# plan.md

Use this file only for pre-implementation analysis.

## Goal

Define the smallest safe change before writing code.

## Required Outputs

1. Problem statement (one sentence)
2. In-scope and out-of-scope boundaries
3. Directly impacted files
4. Indirectly impacted files
5. Interface impact (request/response/status/error)
6. Test impact (which tests to add/update)
7. Risk list (policy, side effects, operations)
8. Runtime confirmation (must come from user)

## Hard Rules

- Do not start implementation in this phase.
- Do not let AI pick runtime language.
- Do not widen scope without explicit request.
- Keep LiteLLM default path and contract stability assumptions.
