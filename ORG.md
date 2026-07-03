# ORG — Team Roster

> PM maintains this as the live organization state. Hiring, deactivation, role changes, and spec changes are recorded here.

## Agent Format — Codex Native Wiring

- **PM = main Codex session**. Its behavior comes from [AGENTS.md](AGENTS.md). PM is not a subagent.
- **Active agents** live in `.codex/agents/<name>.toml`. Each file is one Codex custom agent.
- **Slot agents** live in `templates/codex-slot-agents/` and are not active. Hiring means copying a slot TOML into `.codex/agents/` after a decision.
- Historical Claude Code files remain for reference only: `CLAUDE.md`, `.claude/agents/*.md`, `BOOTSTRAP.md`.

## Current Headcount

### Active

| Role | Agent | Spec | Owner | Joined | Notes |
|---|---|---|---|---|---|
| Project manager | `pm` | [AGENTS.md](AGENTS.md) | CTO | 2026-07-03 | Main Codex session; coordinates but does not normally implement product code |
| Development | `dev` | [.codex/agents/dev.toml](.codex/agents/dev.toml) | PM | 2026-07-03 | Implements code and provides four-piece verification evidence |
| Review | `reviewer` | [.codex/agents/reviewer.toml](.codex/agents/reviewer.toml) | PM | 2026-07-03 | Cold-context, read-only adversarial review |
| Retro | `retro` | [.codex/agents/retro.toml](.codex/agents/retro.toml) | PM | 2026-07-03 | Post-mortems, lessons, calibration |
| Exploration | `explore` | [.codex/agents/explore.toml](.codex/agents/explore.toml) | PM | 2026-07-03 | Read-only research and codebase mapping |
| Frontend / UIUX | `frontend` | [.codex/agents/frontend.toml](.codex/agents/frontend.toml) | PM | 2026-07-03 | UI, UX, accessibility, visual state evidence |
| QA | `qa` | [.codex/agents/qa.toml](.codex/agents/qa.toml) | PM | 2026-07-03 | Outcome testing; writes tests, not fixes |

### Slots

| Role | Draft | Hire trigger |
|---|---|---|
| `algo` | [templates/codex-slot-agents/algo.toml](templates/codex-slot-agents/algo.toml) | Algorithm design, complexity, ML, or measurement-heavy performance work |
| `architect` | [templates/codex-slot-agents/architect.toml](templates/codex-slot-agents/architect.toml) | Cross-module architecture, ADRs, major refactor design |
| `devops` | [templates/codex-slot-agents/devops.toml](templates/codex-slot-agents/devops.toml) | CI, deployment, infrastructure, monitoring |
| `data` | [templates/codex-slot-agents/data.toml](templates/codex-slot-agents/data.toml) | ETL, analytics, dashboards, data quality |

## Hiring Discipline

1. Every new active agent needs a hire case in `journal/decisions/YYYY-MM-DD_hire_<role>.md`.
2. CTO approval is required before copying a slot into `.codex/agents/`.
3. Every agent spec must include scope, writable paths, cannot-do boundaries, and output format.
4. PM explains why existing active agents cannot do the work well enough.
5. Do not add headcount "just in case"; slots are the default resting state.

## Role Boundary Summary

- Product code: `dev` / `frontend` write; `reviewer` / `explore` read only.
- Tests: `qa` may write tests; it does not patch product code.
- `journal/decisions/`: PM writes.
- `journal/post_mortems/`, `memory/eng-lessons.md`, `state/calibration.json`: retro writes.
- `state/board.md`, `ORG.md`: PM writes.
- `state/INBOX.md`: PM owns URGENT; agents may add FYI / WAITING.
- `memory/team-operating-model.md`: CTO + PM.

## Hiring / Deactivation Log

| Date | Action | Role | Reason | Decision Doc |
|---|---|---|---|---|
| 2026-06-26 | Initial Claude Code MVP | dev / reviewer / retro / explore / frontend / qa | CTO approved 6 active agents | [2026-06-26_template_design.md](journal/decisions/2026-06-26_template_design.md) |
| 2026-06-26 | Claude Code native wiring migration | all | Directory-based specs did not register as native agents | [2026-06-26_native_agent_wiring.md](journal/decisions/2026-06-26_native_agent_wiring.md) |
| 2026-07-03 | Codex native version | all | Port PM entry to `AGENTS.md` and agents to `.codex/agents/*.toml` | [2026-07-03_codex-native-version.md](journal/decisions/2026-07-03_codex-native-version.md) |
