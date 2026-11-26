# Changelog

Versions follow [Semantic Versioning](https://semver.org/). Each release is tagged on `main`.

## v2.1.0 (2026-11-26)

Design decisions now rest on published standards, and each project keeps a list of the sources it relies on. Section numbers are unchanged, so projects on v2.0.0 can update the shared sections without replacing the whole file.

### Added

- Section 8.5, Standards and references: design decisions on security, data handling, architecture, performance, dependencies, testing and agent or model behavior follow published standards and official documentation. AI tools show each reference in chat with its version, section and whether it states a requirement or a recommendation, and say so when no standard applies.
- A project reference list, `docs/references.md`, updated in the same PR as the change that uses a reference. A project creates the file when it records its first reference.
- A narrow exception for reading public documentation: AI tools may search and read public documentation for references relevant to the task without per-run approval, within an approved scope or in read-only planning, proposals and reviews the owner asked for. Search terms stay generic, nothing from the repository is sent, and redirects stay on public documentation pages. Downloads, installs, direct API requests and sign-in flows still need approval.

### Changed

- Sections 3, 4.2, 4.4, 5.1, 6.1, 7.1, 11.2 and 13 were updated to match: the permission tiers, the implementation rule, the handoff, the network rules, the layout, the project profile and the enforcement checks.
- The README describes the new rules and adds an adoption step for `docs/references.md`.

## v2.0.0 (2026-11-22)

The template was rewritten for AI/ML engineering projects and reorganized so that each rule appears in one place. Section numbers changed, so projects copying this version should replace their whole `AGENTS.md` rather than patch it.

### Changed

- New 13-section layout: authority, roles, permissions, workflow, Git and GitHub, execution gates, files and data, evidence, reviews, writing, project profile, project-type rules and enforcement.
- Scope narrowed to AI/ML engineering projects. Coursework, research and academic content, and the old module labels, were removed.
- Permission tiers in Section 3 were redefined:
  - Routine checks on synthetic fixtures, stubs or toy models run without separate approval inside the approved scope, followed by commands to re-run them.
  - Network access, downloads, installs, external services and costly runs need approval for each run.
  - Reading or running anything with real or project data, loading a trained project model, and training, fitting, tuning or evaluating a model are never done by AI tools.
- Project files stay inside the repository. Temporary files go in a Git-ignored `tmp/` folder, and drafts stay in chat.
- Wording across the file was tightened without removing protections.

### Added

- Branch strategies: integration branch (default), trunk-based, and epic branches as an add-on to the integration branch, with matching branch table rows and rulesets.
- Roles for Codex and Claude: either tool can be the coding agent or the independent reviewer for a task. Review findings are proposals that each tool checks on its own, and work passes between tools through paste-ready prompts.
- Section 6.3 machine-learning data rules, including the test seal.
- Writing rules for project documents: no AI credit, no role titles or generic stand-ins for people, and a natural style.
- The project profile now carries Chathuranga Sudusinghe's name and GitHub link.

### Removed

- The `CLAUDE.md` import requirement, because the Claude desktop app reads `AGENTS.md` directly.

## v1.4 (2026-11-22)

- Original `AGENTS.md` policy template (untagged).
- `README.md` describing the template.
