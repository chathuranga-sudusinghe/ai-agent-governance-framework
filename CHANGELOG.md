# Changelog

Versions follow [Semantic Versioning](https://semver.org/). Each release is tagged on `main`.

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
