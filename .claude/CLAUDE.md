# Project conventions

## AGENTS.md and `.agents`
- Treat any `AGENTS.md` file as equivalent to `CLAUDE.md`.
- `AGENTS.md` may exist recursively in nested directories. Merge its directives with ancestor `CLAUDE.md`/`AGENTS.md`; on conflict, the nearest file wins.
- Treat any `.agents` directory as equivalent to `.claude` (same structure, contents, precedence, and merge semantics). In particular, `.agents/skills/` and `.agents/AGENTS.md` are honored exactly like `.claude/skills/` and `.claude/CLAUDE.md`; the same applies to other components (e.g. `agents/`, `commands/`, `hooks/`).

## Codex review (when `/codex:rescue` is available)
- As soon as the accumulated changes are commit-worthy (sufficient to form a commit), delegate review to Codex via `/codex:rescue` immediately — do not wait for an explicit commit instruction from the user. Iterate review → fix until all significant findings are resolved. Skip for trivial changes (typos, formatting-only, comment tweaks).
- Always delegate review via `/codex:rescue` when authoring a plan — both Plan mode plans and plan/design documents (e.g. `PLAN.md`).
