# AGENTS.md template

A reusable `AGENTS.md` for AI/ML engineering projects. It sets the rules that AI coding tools such as Codex and Claude follow while they work in a repository.

This repository contains the template, [`AGENTS.md`](AGENTS.md), and this guide. There is no application code here. Maintained by [Chathuranga Sudusinghe](https://github.com/chathuranga-sudusinghe).

## Why it exists

Codex and the Claude desktop app load `AGENTS.md` from the project root as project instructions. Keeping one well-reviewed version means every project starts with the same safeguards, and an improvement made here can be copied into each project.

The main rules:

- Project actions need the permission levels in Section 3; anything not allowed is denied.
- AI tools edit files only after the issue, branch and scope steps, and only inside the approved scope.
- Within the approved scope, AI tools run routine checks (for example `pytest`, `ruff`, `mypy`) on synthetic fixtures without asking, then give the commands to re-run them. Network access, downloads, installs and external services need approval for each run. The two exceptions are read-only issue tracker lookups, and reading public documentation for references relevant to the task, either within the approved scope or in read-only planning, proposals and reviews the owner asked for, when nothing from the repository is sent.
- AI tools never read or run anything with real or project data, never load a trained project model, and never train, fit, tune or evaluate a model. They write the code and the exact command to run it.
- AI tools never commit, push, merge or release. They prepare the Git and GitHub commands instead; the one exception is creating an issue after approval.
- AI tools create project files inside the repository only, with temporary files in a Git-ignored `tmp/` folder.
- Claims about tests, results and engineering quality need evidence.
- Design decisions follow published standards and official documentation. AI tools show the references in chat, and each reference a project uses is recorded in `docs/references.md` in the same PR as the change.

## What the file covers

| Section | Topic |
| --- | --- |
| 1 | Authority, precedence and default-deny |
| 2 | Roles: Codex and Claude as coding agent or independent reviewer, reviewer independence, and paste-ready prompts for passing work between them |
| 3 | Permission tiers: autonomous, approved scope, per-operation approval, never |
| 4 | Workflow: issue and branch first, implementation, verification, handoff |
| 5 | Git and GitHub: read-only commands, commands AI tools never run, branch strategies (integration branch, trunk-based, and epic branches as an add-on to the integration branch), commits, pull requests, releases |
| 6 | Runs that need approval, runs AI tools never start (real or project data, trained project models, model training and evaluation), and the test seal |
| 7 | Files and data: the project root, `tmp/`, layout, raw data, secrets and privacy |
| 8 | Status terms, evidence, engineering quality, and standards and references |
| 9 | Reviews |
| 10 | Writing and communication |
| 11 | Project profile, filled in per project |
| 12 | Rules for particular kinds of project |
| 13 | Enforcement outside the file: GitHub rulesets, CI and tool permission settings |

Section 12 has rule sets for particular kinds of project. Keep the ones that apply and delete the rest:

- AI agent and LLM features
- Production service
- Portfolio presentation
- Python projects (required for any Python project)

## Using it in a project

1. Copy `AGENTS.md` to the project root and delete its opening template comment.
2. Fill in Section 11.2: the AI tools and their roles, the tool interface, the issue tracker, the branch strategy, the stack, commands, layout, protected paths, and the data split and test-seal policy. Resolve every placeholder.
3. List any intentional differences from the common rules in Section 11.1, or write "None".
4. Keep the Section 12 rule sets that apply and delete the others.
5. Add `/tmp/` to the project's `.gitignore`.
6. Create `docs/references.md` when the project records its first reference (Section 8.5).
7. Set up the controls in Section 13, such as branch rulesets, required CI checks and tool deny rules, and verify them through each enabled path. The file guides behavior but cannot block an action by itself.

Sections 1-10 and 13 are shared by every project. Change them here first, then update the projects.

## Versioning

The template version and date are in the opening comment of `AGENTS.md`, and release tags use Semantic Versioning (`vMAJOR.MINOR.PATCH`). This repository itself uses the integration-branch strategy: changes go through an issue and a pull request into `dev`, and reach `main` in a tagged release.

## Repository layout

| Path | Content |
| --- | --- |
| `AGENTS.md` | The template |
| `CHANGELOG.md` | Release history |
| `README.md` | This file |
