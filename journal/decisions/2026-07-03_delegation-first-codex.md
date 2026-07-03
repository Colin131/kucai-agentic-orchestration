# Decision — Delegation-First Rule for Codex PM

Date: 2026-07-03  
Owner: CTO + PM  
Status: accepted

## Context

Codex can complete implementation work directly in the main session. That is useful for ordinary coding assistance, but it weakens this template's purpose: proving and improving a multi-agent engineering workflow.

The CTO raised the concern that Codex tends to actively role-play a requested role instead of dispatching work to subagents. If we leave that behavior implicit, the PM session will drift into doing dev/reviewer/qa/explore/retro work itself.

## Decision

Adopt a **delegation-first rule**:

- PM coordinates, scopes, verifies, decides, and reports.
- Role-specific work is delegated to the matching Codex custom agent by default.
- PM may directly edit only PM-owned files or make <=5-line surgical changes when a delegation round trip is clearly more expensive.
- If PM chooses not to delegate, the reason must be recorded in the goal, decision log, or final report.

## Agent Mapping

| Work | Agent |
|---|---|
| code implementation, bug fixes, tests | `dev` |
| UI, UX, visual states | `frontend` |
| exploration and source-backed research | `explore` |
| PR / diff review | `reviewer` |
| outcome testing | `qa` |
| closed-work learning | `retro` |

## Consequences

- The orchestration remains a real multi-agent workflow rather than a single Codex thread doing everything.
- Runtime validation of the template must observe actual subagent dispatch.
- PM can still move quickly for small PM-owned or surgical work, but exceptions are explicit and reviewable.

