# git-conventions.md

Git rules for consistent automation and review quality.

## Branch Naming

- `<type>/<topic>`
- Examples: `feat/runtime-routing`, `fix/tool-timeout`, `docs/workflow-trim`

## Commit Message

- `type: summary`
- Allowed types: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`

## Commit Quality Gate

- One logical change per commit.
- No secrets in commits.
- Core logic change requires test update.
- Interface changes require doc + test sync.
