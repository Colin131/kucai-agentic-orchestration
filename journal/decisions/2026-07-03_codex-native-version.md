# Decision — Codex Native Version

Date: 2026-07-03  
Owner: PM  
Status: accepted

## Context

The original template was built and validated in Claude Code. The CTO requested a full Codex version rather than a superficial rename.

Codex uses different native wiring:

- project instructions: `AGENTS.md`
- project custom agents: `.codex/agents/*.toml`
- custom-agent required fields: `name`, `description`, `developer_instructions`
- optional agent specialization: `model`, `model_reasoning_effort`, `sandbox_mode`

Therefore, keeping `.claude/agents/*.md` as the active wiring would make this branch misleading.

## Decision

Create a Codex-native version side by side with the historical Claude Code version:

- Add `AGENTS.md` as PM operating manual.
- Add `.codex/config.toml`.
- Add six active Codex custom agents:
  - `dev`
  - `reviewer`
  - `explore`
  - `frontend`
  - `qa`
  - `retro`
- Add four inactive Codex slot agents under `templates/codex-slot-agents/`.
- Add `BOOTSTRAP_CODEX.md`.
- Rewrite `README.md` around the Codex version.
- Keep `CLAUDE.md`, `.claude/agents/*.md`, and `BOOTSTRAP.md` as historical reference, not active Codex wiring.

## What Carries Over

The operating philosophy remains unchanged:

- Implemented is not verified.
- Process is not outcome.
- Reviewer is cold-context and read-only.
- Reviewer / QA never commit fixes.
- Retro translates lessons into concrete behavior changes.
- n=1 does not change defaults.

## What Changes

| Claude Code version | Codex version |
|---|---|
| `CLAUDE.md` | `AGENTS.md` |
| `.claude/agents/<role>.md` | `.codex/agents/<role>.toml` |
| markdown frontmatter | TOML custom-agent config |
| native Claude Code agent registry | Codex custom-agent registry |
| `BOOTSTRAP.md` | `BOOTSTRAP_CODEX.md` |

## Consequences

- Codex sessions can load PM guidance directly from `AGENTS.md`.
- Codex subagents can be spawned using project-scoped custom agents.
- Read-only roles use `sandbox_mode = "read-only"` instead of relying only on prompt boundaries.
- The old Claude Code files remain useful for comparison but should not be used as active Codex wiring.

## Validation Required

This is a structural migration. It still needs an outcome test:

1. Start a fresh Codex session in this branch.
2. Confirm instruction sources include `AGENTS.md`.
3. Confirm custom agents include `dev`, `reviewer`, `explore`, `frontend`, `qa`, `retro`.
4. Run a small task through `dev -> reviewer -> retro`.

Until then, status is "structural migration complete, runtime validation pending."

