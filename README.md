<h1 align="center">AI Agent Governance Framework</h1>

<p align="center"><strong>Human-led, AI-assisted engineering</strong></p>

A governance framework for human-led, AI-assisted engineering. Maintained by
[Chathuranga Sudusinghe](https://github.com/chathuranga-sudusinghe).

Define what AI tools may do in a project, who approves their work, and what
evidence is required before changes are accepted.

> **Release status:** This guide describes `v3.3.0`. Until it is published,
> `v3.2.0` is the release baseline for these changes. See the
> [published releases](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/releases)
> for availability. Projects follow their recorded revision until their Owner
> adopts a replacement and its effective date arrives.

## Contents

- [Overview](#overview)
- [Adopt the framework](#adopt-the-framework)
- [Review requirements](#review-requirements)
- [Repository guide](#repository-guide)
- [License](#license)

## Overview

Choose agent tasks by their engineering outcome, the capability needed and the risk
of the operation. The framework defines authorization, requires agents to follow the
applicable `AGENTS.md`, and shows how to verify safeguards on the paths a task uses.
The [governance core](docs/governance-core.md) defines permissions and approval
gates. The [tool guidance](docs/ai-tool-governance.md) explains how to verify that
the applicable instructions and controls work in the intended environment.

The root [AGENTS.md](AGENTS.md) governs work in this repository.

## Adopt the framework

Select an Owner-approved release and follow the [adoption procedure](docs/project-adoption.md).
Record the tag and commit, identify the project's tasks and risks, prepare the
applicable `AGENTS.md` instructions, and verify the safeguards. Review the adoption
candidate under the applicable rules before the Owner records the adoption decision
and effective date.

```mermaid
flowchart TD
    A["Select an approved release and record its tag and commit"] --> B["Prepare instructions, verify safeguards, and review the candidate"]
    B --> C["Record the Owner decision and effective date"]
    C --> D{"Who implemented this change?"}
    D -->|"Change by the solo maintainer"| E["Review by a different AI tool"]
    D -->|"Team, enterprise, or contributor change"| F["Review by a qualified human who did not implement the change"]
    E --> G["Run applicable checks and record the review and approval"]
    F --> G
```

Existing adopters can retain their current records and evidence where applicable.
See [migration guidance](docs/project-adoption.md#migrate-an-existing-project) and the
[v2.1.0 clause crosswalk](docs/governance-core.md#v210-clause-crosswalk).

## Review requirements

The following requirements apply from the recorded effective date of an adopted
revision that includes these rules. Review the final diff before merge.

| Change | Required review |
| --- | --- |
| [Change by a solo maintainer](docs/governance-core.md#solo-project-review) | At least one suitable AI tool that did not participate in implementation reviews the final diff. Human review is optional. |
| [Team, enterprise, or contributor change](docs/governance-core.md#collaborative-project-review) | At least one qualified human who did not implement the change reviews the final diff. This includes changes a contributor helped implement in an otherwise solo project. |

Run applicable checks and record the review outcome and Owner approval. Applicable
external obligations and configured host approvals continue to apply. Follow the
[source and evidence requirements](docs/governance-core.md#85-standards-and-references)
for material technical claims and decisions, including clickable citations and a
matching entry in the project's `docs/references.md`.

## Repository guide

| Document | Purpose |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Operational instructions for this repository. |
| [Governance core](docs/governance-core.md) | Common mandatory safeguards, project-type rules and v2.1.0 crosswalk. |
| [Project adoption](docs/project-adoption.md) | Governance generation, migration, verification and adoption evidence. |
| [AI tool governance](docs/ai-tool-governance.md) | Task suitability, capability boundaries, and verification by execution path. |
| [References](docs/references.md) | Authoritative sources and applicability limits. |
| [Changelog](CHANGELOG.md) | Release history and unreleased changes. |
| [LICENSE](LICENSE) | Apache License 2.0 terms. |
| [NOTICE](NOTICE) | Copyright attribution. |

Reverify affected paths when a change materially affects execution, instructions,
safeguards or risk. The [GitHub issue procedure](docs/governance-core.md#57-approved-github-issue-operations)
defines the limited writes an agent can make with exact approval and verified controls.

Framework releases follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html). This repository integrates
issue branches through reviewed pull requests into `dev`. Tagged releases land on `main`.
Use the documentation at the adopted tag for the applicable framework version.

## License

The [Apache License 2.0](LICENSE) applies to original framework material in
distributions that include the license. See [NOTICE](NOTICE) for copyright
attribution. The tagged releases `v2.0.0`, `v2.1.0`, `v3.0.0`, and `v3.0.1`
are outside the scope of this license grant.
Referenced third-party material remains subject to its applicable terms.
