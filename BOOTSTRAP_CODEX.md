# BOOTSTRAP_CODEX — Install This Orchestration Into a Codex Project

This is the Codex-native install guide for the orchestration template.

## What Gets Installed

- `AGENTS.md` as the PM operating manual
- `.codex/config.toml` for subagent limits
- `.codex/agents/*.toml` for six active custom agents
- `templates/codex-slot-agents/*.toml` for four inactive slot agents
- `ORG.md`, `memory/`, `state/`, `journal/`, and `goals/`

Codex reads `AGENTS.md` as project guidance and loads project-scoped custom agents from `.codex/agents/*.toml`.

## Critical Codex Differences

1. Project guidance is `AGENTS.md`, not `CLAUDE.md`.
2. Custom agents are standalone TOML files under `.codex/agents/`, not markdown files under `.claude/agents/`.
3. Each custom agent TOML must include `name`, `description`, and `developer_instructions`.
4. Optional fields such as `model`, `model_reasoning_effort`, and `sandbox_mode` can specialize an agent.
5. Restart / start a fresh Codex session after adding or changing custom agents, then confirm the custom agents are available.

## Install Steps

1. Create the structure:

   ```bash
   mkdir -p .codex/agents templates/codex-slot-agents memory state goals \
     journal/decisions journal/post_mortems journal/reviews journal/qa-reports
   ```

2. Add `AGENTS.md` from this repository.
3. Add `.codex/config.toml`.
4. Add the active agent TOML files:

   - `.codex/agents/dev.toml`
   - `.codex/agents/reviewer.toml`
   - `.codex/agents/explore.toml`
   - `.codex/agents/frontend.toml`
   - `.codex/agents/qa.toml`
   - `.codex/agents/retro.toml`

5. Add slot drafts under `templates/codex-slot-agents/`.
6. Seed:

   - `ORG.md`
   - `memory/team-operating-model.md`
   - `memory/eng-lessons.md`
   - `state/INBOX.md`
   - `state/board.md`
   - `state/calibration.json`
   - `goals/GOAL_TEMPLATE.md`
   - journal directory READMEs / `.gitkeep` files

7. Commit on a feature branch.
8. Restart Codex or open a fresh Codex session.
9. Ask Codex to list active instruction sources and available custom agents. Confirm `dev`, `reviewer`, `explore`, `frontend`, `qa`, and `retro` appear.

## First Run

Use a small but complete task. The objective is to verify the chain:

`PM goal contract -> dev -> PM evidence check -> reviewer -> dev fixes -> PM final check -> retro`

Do not start with a large product rewrite. The first task validates orchestration before it validates ambition.

## Non-Negotiable Rules

- PM delegates by default; implementation/review/testing/research/retro work goes to the matching custom agent unless explicitly PM-owned or <=5-line surgical
- never commit directly to main/master
- PM writes goals before delegation
- dev self-reports four-piece evidence
- reviewer is cold-context and read-only
- reviewer/QA never commit fixes
- retro separates process from outcome
- n=1 produces observations, not default changes

If PM decides not to delegate, the reason must be written in the goal, decision log, or final report. This prevents Codex from quietly turning the PM session into an all-purpose implementation thread.

## Compatibility Note

This repository keeps the older Claude Code files as historical reference. For Codex projects, use:

- `AGENTS.md`
- `.codex/config.toml`
- `.codex/agents/*.toml`
- `BOOTSTRAP_CODEX.md`

Do not use `.claude/agents/*.md` as the active Codex wiring.
