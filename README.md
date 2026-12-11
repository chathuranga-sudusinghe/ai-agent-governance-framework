# AI Agent Governance Framework

A governance framework for human-led, AI-assisted engineering. Maintained by
[Chathuranga Sudusinghe](https://github.com/chathuranga-sudusinghe).

Choose agent tasks by their engineering outcome, the capability needed and the risk
of the operation. The framework defines authorization, requires agents to follow the
applicable `AGENTS.md`, and shows how to verify safeguards on the paths a task uses.

## Adopt the framework

1. Select an Owner-approved [release](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/releases)
   and record its tag and commit.
2. Follow the [adoption procedure](docs/project-adoption.md) to identify the project's
   technical rule sets, tasks and risks, then prepare compact operational instructions.
3. Verify the relevant instructions and required controls. Record the evidence,
   independent review and Owner decision in the adopting project.

Existing adopters can retain their current records and evidence where applicable.
See [migration guidance](docs/project-adoption.md#migrate-an-existing-project) and the
[v2.1.0 clause crosswalk](docs/governance-core.md#v210-clause-crosswalk).
The root [AGENTS.md](AGENTS.md) governs work in this repository.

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

Framework releases follow [Semantic Versioning](https://semver.org/). This repository integrates
issue branches through reviewed pull requests into `dev`. Tagged releases land on `main`.
Use the documentation at the adopted tag for the applicable framework version.

## License

The [Apache License 2.0](LICENSE) applies to original framework material in
distributions that include the license. See [NOTICE](NOTICE) for copyright
attribution. The tagged releases `v2.0.0`, `v2.1.0`, `v3.0.0`, and `v3.0.1`
are outside the scope of this license grant.
Referenced third-party material remains subject to its applicable terms.
