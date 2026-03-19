# review.md

Use this file only for post-implementation quality checks.

## Required Checks

1. Contract compatibility
   - request/response/status/error unchanged unless requested
2. LiteLLM compliance
   - default path retained, no accidental provider bypass
3. Policy and safety
   - validation before tool calls, explicit side effects, no secret leaks
4. Reliability
   - failure paths handled, no silent exception swallowing
5. Test coverage
   - core logic changes have corresponding test updates
6. Performance fit
   - aligns with `docs/ai/performance-patterns.md`

## Review Output

1. PASS/FAIL
2. Blocking issues
3. Non-blocking improvements
