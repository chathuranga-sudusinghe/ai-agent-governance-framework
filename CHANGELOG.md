# Changelog

Versions follow [Semantic Versioning](https://semver.org/). Each release is tagged on `main`.

## Unreleased

## v3.4.0

This release updates how projects create and update `AGENTS.md` under the
framework. Projects continue to follow their recorded revision until a new
adoption decision takes effect.

### Changed

- Clarify how project documentation presents human-led decisions, verified outcomes,
  and AI assistance, with verification details where readers need to reproduce or audit a result.
- When generating or updating a project `AGENTS.md`, carry forward all applicable
  framework rules and verify their coverage. Include the writing rule in the project
  file by default and recognize approved adaptations during verification.
- State mandatory safeguards, permission gates and stop conditions directly in the
  instruction files that govern each affected path. Existing projects may retain
  verified direct placement within their effective operational instruction chain.
- Clarify how agents consult supporting procedures at the recorded framework commit,
  including how to verify a readable local copy.
- Document the v3.4.0 adoption checks and reuse of applicable project records
  and verification evidence during an upgrade.
- Direct README readers to the documentation at their selected release tag.
- Ignore the repository-root `tmp/` directory used for temporary review files
  and worktrees.

## v3.3.0

This release updates review requirements for projects that adopt it. Projects
using an earlier pin continue to follow their recorded revision until a new
adoption decision takes effect.

### Added

- Define a Tier 1 path for drafting review-policy amendments after adoption.
- Require clickable citations where authoritative sources are used and matching
  entries in the project reference register.

### Changed

- Make human review optional for solo projects from the effective date in the
  Owner's recorded adoption decision. Require review by a different AI tool,
  applicable checks, documented evidence and explicit Owner approval. See
  [migration guidance](docs/project-adoption.md#migrate-an-existing-project) for
  projects with an existing human review requirement.
- Require at least one human review before merge in team, enterprise and
  contributor projects by a qualified reviewer who did not implement the change.
  This also applies to changes a contributor helped implement in an otherwise
  solo project.
- Require fresh review, rerun affected checks, and renew Owner approval after
  material revisions in both review procedures.

## v3.2.0

This release adds task-specific governance for human-led, AI-assisted engineering.
Existing projects can keep their current pins, records and stricter local rules.
See [migration guidance](docs/project-adoption.md#migrate-an-existing-project).

### Changed

- Base agent assignments on task suitability, applicable `AGENTS.md` instructions,
  execution capabilities and actual risks.
- Simplify project classification, adoption records and verification. Reuse relevant
  evidence, reverify materially affected paths and isolate blocked operations.
- Clarify human accountability, accurate authorship and transparent AI-use disclosure.

### Removed

- Retire the preset risk profiles and the portfolio, personal, experimental and
  learning project-context rule sets. Apply technical requirements and risk-based
  controls to the work. Mandatory safeguards continue to apply.

## v3.1.0

This is the first release of the AI Agent Governance Framework licensed under Apache License 2.0.

### Added

- Adopt [Apache License 2.0](LICENSE) for original framework material and add a
  [copyright notice](NOTICE). The license applies to distributions that include
  it. The tagged releases `v2.0.0`, `v2.1.0`, `v3.0.0`, and `v3.0.1` are outside
  the scope of this license grant.

## v3.0.1 (2026-11-29)

### Fixed

- Distinguish the default, integration and stable release branch roles in each project profile.
  The preferred integration-branch configuration uses `dev` as default and integration, with
  `main` for stable releases. Trunk-based projects and epic workflows remain supported.
- Tie issue closure to approved completion criteria and verified platform behavior. Keep
  intermediate PRs and commits non-closing, including integration and hotfix work awaiting a
  stable release. The Owner closes issues manually after verification when automatic closure
  is unsuitable or unverified.

## v3.0.0 (2026-11-29)

### Breaking changes and migration

- Replace the copy-the-template workflow with [project-specific adoption](docs/project-adoption.md).
  Pin an approved release tag and commit, assess applicability, and use the v2.1.0 clause
  crosswalk to carry forward mandatory safeguards and stricter project rules. Generate and
  independently review the applicable operational instructions, verify instruction discovery,
  budgets and controls on enabled paths, obtain explicit Owner acceptance, and record the
  references, adaptations, evidence and prior pin for rollback. Existing pins stay in effect
  until the adopting project approves and verifies its migration.

### Changed

- Give this repository its own compact operational `AGENTS.md` and move reusable policy,
  adoption procedures, tool guidance and sources into dedicated documents.
- Distinguish safeguards stated in operational instructions from procedures that require
  consultation. Make Git, model execution, approval and evidence limits explicit.
- Extend authoritative source verification to material decisions throughout the engineering
  lifecycle, including testing, deployment, operations, maintenance and upgrades. Allow reuse
  of traceable verification while currency and applicability remain established.
- Require independent reviewers to verify the decisive source sections and their applicability
  to the reviewed snapshot for material technical conclusions. Mark gaps as unverified.
- Allow defined roles such as Owner in governance documents, operational instructions and
  adoption records to identify authority, responsibilities and decisions.
- Limit permitted toy-model checks to interfaces or output shapes. Model training, fitting,
  tuning and evaluation remain Owner-only.
- Document Claude Code discovery by mode, version, scope and execution surface, including
  additional directories and separately authorized delegation.
- Allow issue creation and title/body updates through verified paths after exact, single-attempt
  Owner approval. Require stale-content checks and readback, and reserve all Git state changes
  and other GitHub writes for the Owner.
- Document Owner-operated instruction-loading and enforcement checks for enabled paths.
- Use OWASP's 2026 LLM risk guidance and record IEEE source access limits.

### Added

- Record G01–G06, including current-source verification, instruction loading and context budgets,
  risk-based controls, and evidence for adoption and enforcement.
- Define cumulative [project-type requirements](docs/governance-core.md#12-project-type-rules)
  for applicable engineering domains, project contexts and technology stacks.
- Apply adoption recording to the framework repository's own operational governance.
  Record tool versions by environment and distinguish documentation acceptance from operational
  acceptance and its outstanding instruction-loading and enforcement checks.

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
