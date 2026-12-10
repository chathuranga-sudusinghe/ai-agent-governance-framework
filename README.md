# AI Agent Governance Framework

A personal master governance framework for using AI engineering tools in software development,
AI and machine learning, generative AI and agents, analytics, enterprise and production systems,
scientific research, and learning projects. Maintained by
[Chathuranga Sudusinghe](https://github.com/chathuranga-sudusinghe).

The framework defines what agents can do, when separate approval is required, which
operations belong to the Owner, and what evidence supports a claim. It also explains how to
verify the controls that enforce those boundaries in a particular project and tool.

## Adopt the framework

1. Select an applicable Owner-approved [release](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/releases)
   and record its tag and commit.
2. Follow the [project adoption procedure](docs/project-adoption.md). Review the project's
   risks, current tool versions and authoritative sources, then produce compact operational
   instructions and any justified supporting controls.
3. Review, approve and verify the adoption. Record the project-specific safeguards, references,
   instruction budgets, control evidence, limitations and approved adaptations. Keep the
   adopted version pinned until another adoption decision is made.

The [v3.0.0 changelog](CHANGELOG.md#v300-2026-11-29) describes the move to project-specific
adoption. For each adoption, follow the instructions at the selected release tag and verify
the commit it resolves to.

Start a migration from v2.1.0 with the [clause crosswalk](docs/governance-core.md#v210-clause-crosswalk).
The root [AGENTS.md](AGENTS.md) governs work in this repository. Generate each adopting
project's operational file from its own profile and effective instruction budgets.

## Repository guide

| Document | Purpose |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Operational instructions for this repository. |
| [Governance core](docs/governance-core.md) | Common mandatory safeguards, project-type rules and v2.1.0 crosswalk. |
| [Project adoption](docs/project-adoption.md) | Governance generation, migration, verification and adoption evidence. |
| [AI tool governance](docs/ai-tool-governance.md) | Risk profiles, tool configuration, and verification by execution path. |
| [References](docs/references.md) | Authoritative sources and applicability limits. |
| [Changelog](CHANGELOG.md) | Release history and unreleased changes. |
| [LICENSE](LICENSE) | Apache License 2.0 terms. |
| [NOTICE](NOTICE) | Copyright attribution. |

Verify instruction discovery, effective budgets and mandatory safeguards in a fresh session on
each applicable tool and surface. Record configuration and observed enforcement by execution
path. The [GitHub issue procedure](docs/governance-core.md#57-approved-github-issue-operations)
defines the limited writes an agent can make with exact approval and verified controls.

Framework releases follow [Semantic Versioning](https://semver.org/). This repository integrates
issue branches through reviewed pull requests into `dev`. Tagged releases land on `main`.
Use the documentation at the adopted tag for the applicable framework version.

## License

The [Apache License 2.0](LICENSE) applies to original framework material in
distributions that include the license. See [NOTICE](NOTICE) for copyright
attribution. The tagged releases `v2.0.0`, `v2.1.0`, `v3.0.0`, and `v3.0.1`
are outside the scope of this license grant.
Referenced third-party material remains subject to its applicable terms.
