# performance-patterns.md

Performance policy for this framework.

## Priority Order

1. Quality/correctness
2. Reliability/recovery
3. Cost efficiency
4. Observability
5. Raw speed

Raw speed optimization must not degrade items 1-4.

## Required Patterns

- Explicit orchestration for multi-step workflows (state graph or equivalent)
- Planner/executor separation for complex tasks
- Centralized tool execution path with validation/timeout/retry/logging
- Bounded loops (`max_iterations`, `timeout`, termination condition)
- Retry with backoff and jitter for external calls
- Cache strategy with clear TTL + invalidation rules
- Structured telemetry (`request_id`, `session_id`, `trace_id`, latency, failures, cost)

## Release Check

- Measure before/after for quality, reliability, cost, and latency.
- Reject changes that improve speed but regress quality/reliability/cost.
