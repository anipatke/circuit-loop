# circuit-loop

`circuit-loop` is a local-first terminal coding agent built around predefined specialist roles and durable session handoff.

It is in the same broad category as Claude Code, Codex, and Pi: it runs in a developer's repository, reads project instructions, edits files, runs commands, and helps complete software work from the terminal. The difference is that `circuit-loop` treats roles as a first-class product concept from the start.

## What We Are Building

`circuit-loop` provides a normal terminal coding-agent experience, plus a structured role loop for multi-step work:

- **Planner** clarifies intent, constraints, and the implementation path.
- **Builder** performs scoped file mutations through controlled tools.
- **Reviewer** checks the result for bugs, regressions, missing tests, and weak assumptions.
- **Doctor** diagnoses runtime, dependency, model, and project health issues.

Roles do not hand off through hidden agent-to-agent chat. Each run creates a session document:

```txt
.circuit/sessions/<session-id>/
  session.md
  events.jsonl
```

`session.md` is the human-readable handoff. It records the objective, constraints, role outputs, files changed, risks, and verification. `events.jsonl` captures runtime events for debugging and future UI surfaces.

## v0.1 Target

The first release is intentionally narrow.

v0.1 should prove that `circuit-loop` can:

- Run in a normal non-Savepoint repository.
- Use fast mode only.
- Invoke Planner, Builder, and Reviewer roles.
- Run a `plan-build-review` workflow.
- Mutate files through Builder-only gated tools.
- Prototype a small concept widget.
- Record the run in `.circuit/sessions/<id>/session.md`.

Savepoint is a first-party companion workflow, not a hard dependency. The core agent must work without `.savepoint/`; Savepoint support should remain adapter-bound.

## Planned CLI Shape

```bash
circuit-loop
circuit-loop "fix the failing tests"
circuit-loop -p "summarize this repository"
circuit-loop run planner "plan a small widget"
circuit-loop run builder "implement the planned widget"
circuit-loop run reviewer "review the current changes"
circuit-loop workflow plan-build-review "prototype a small concept widget"
```

## Current Status

This repository is in planning and early implementation setup.

The canonical product and architecture documents live in:

- `.savepoint/PRD.md`
- `.savepoint/Design.md`
- `.savepoint/releases/v0.1/v0.1-PRD.md`

The active v0.1 implementation plan starts with the CLI and session foundation.
