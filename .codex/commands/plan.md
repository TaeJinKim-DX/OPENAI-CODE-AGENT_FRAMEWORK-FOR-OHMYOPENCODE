---
description: 작업 분석만 수행
argument-hint: [task]
---

Read `AGENTS.md` and `AI_WORKFLOW.md` first.

Then perform **only the planning phase** for:

$ARGUMENTS

Do not implement yet.

Follow `.opencode/agents/plan.md`.

Runtime rule:
- Do not choose runtime by yourself.
- Use the runtime specified by the user.
- If missing, stop at planning and request runtime confirmation.

Focus on:
- requirements clarification
- impacted files
- interface impact
- runtime confirmation (user-selected)
- test impact
- risks
- implementation outline

Output:
1. task summary
2. impacted files
3. interface impact
4. runtime confirmation
5. test impact
6. risks
7. implementation plan
