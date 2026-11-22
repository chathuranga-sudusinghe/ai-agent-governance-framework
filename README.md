# AGENTS.md template

A reusable `AGENTS.md` policy for AI coding agents, maintained as a single template that is copied into other projects.

This repository is not an application. It contains no source code, tests or data. Its only deliverable is [`AGENTS.md`](AGENTS.md).

## Purpose

AI coding agents (for example Codex or Claude Code) read `AGENTS.md` from the project root as standing instructions. This template defines a conservative, human-owned way of working:

- the project owner makes every final decision; agent output is a proposal until the owner accepts it;
- anything not explicitly allowed is denied;
- Git state changes and GitHub writes are performed by the owner, not by the agent;
- claims about results, tests and engineering quality need evidence.

Keeping the policy in one place allows it to be improved once and reused consistently across projects.

## What the template covers

| Section | Topic |
| --- | --- |
| 1-2 | Authority, precedence, default-deny posture, and the roles of owner, coding agent and independent reviewers |
| 3 | Permission tiers: autonomous (read-only), approved scope, per-operation approval, never |
| 4 | Git and GitHub rules: read-only Git for agents, issue-first workflow, branch model (`dev` integration, `main` release), commits, pull requests, releases and hotfixes |
| 5 | Costly, data-changing and real-data execution that needs approval of the specific run |
| 6 | Data, security and privacy |
| 7 | Implementation, repository layout, owner-first verification and status terms |
| 8 | Evidence integrity and engineering quality (reliability, scalability, enterprise readiness) |
| 9 | Review workflow |
| 10-11 | Communication, documents and handoff after meaningful work |
| 12 | Project-specific profile and optional modules, filled in per project |
| 13 | Enforcement layers outside the file (GitHub rulesets, CI, tool permission rules) |

Section 12 includes optional modules that are kept or deleted per project:

- **Module A:** academic coursework
- **Module B:** research and machine-learning projects
- **Module C:** AI agent and LLM features
- **Module D:** production service
- **Module E:** portfolio presentation
- **Module F:** Python projects (mandatory for every Python project)

## Using the template in a project

1. Copy `AGENTS.md` to the root of the target project.
2. Fill in Section 12.1 (project profile): owner, assigned agents and reviewers, issue tracker, branch model, stack, commands, repository layout and protected paths.
3. Record any intentional deviations from the common core in Section 12.0, or write "None".
4. Keep the Section 12.2 modules that apply and delete the rest.
5. Set up the enforcement layers described in Section 13, such as branch protection on the protected branches, required CI checks and tool-level deny rules. `AGENTS.md` guides agent behavior; it does not technically prevent actions on its own.
6. If a tool reads a different file (for example `CLAUDE.md`), make that file import or reference `AGENTS.md` instead of duplicating it.

Sections 1-11 and 13 form the common core. Change them in this repository rather than in individual projects, so that improvements are shared.

## Versioning

The template version and date are stated at the top of `AGENTS.md`. Versions follow Semantic Versioning (`vMAJOR.MINOR.PATCH`). Changes are made through issues and pull requests into `dev`, and released to `main`.

## Repository layout

| Path | Content |
| --- | --- |
| `AGENTS.md` | The policy template |
| `README.md` | This file |
