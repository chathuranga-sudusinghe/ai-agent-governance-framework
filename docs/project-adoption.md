# Project adoption

Use this procedure for first adoption and material updates. A new framework release
does not change a project's approval or pin. Use the same procedure for the framework
repository's operational governance. Identify an unreleased candidate by its review
snapshot and keep the effective approved baseline in the
[local verification record](references.md#framework-repository-verification-record).

## 1. Establish the baseline

Record the Owner-approved framework tag and resolved commit, the project revision, and
the prior pin when there is one. Use the matching release contents and [changelog](../CHANGELOG.md).
For an existing project, start from its current instructions, safeguards and evidence.

Use the [project profile](governance-core.md#112-profile) to describe what the project
builds or studies, the technical rule sets and risks that apply, and who is accountable.
Identify the planned agent tasks, capabilities and execution paths, including inherited
access that could affect their safeguards. Use permitted documentation and schemas.
Protected data and live settings stay outside agent access.

## 2. Verify current sources and determine applicability

Apply the mandatory common safeguards and the [technical rule sets](governance-core.md#12-project-type-rules)
that fit the work. Record the relevant requirements, material exclusions and approved
adaptations in the profile or adoption record. Link existing project material and
[reference evidence](references.md#material-engineering-decisions-and-independent-review).
A clause-by-clause map is needed only when it resolves a material coverage question.

Use [core §8.5](governance-core.md#85-standards-and-references) to verify material decisions
and reuse applicable sources. Confirm instruction discovery, effective authority, and
required controls for the paths the project will use. Record versions, settings,
working directories or limits where they affect that evidence. Restrict any operation
whose required safeguards cannot be verified. Follow [core §5.1](governance-core.md#51-read-only-allowed-without-asking)
for source lookups.

## 3. Generate and review the candidate

1. Apply the current [issue, branch and scope workflow](governance-core.md#41-before-any-file-change).
   Agree on how scope will be approved in a new project before agent file changes.
2. Create or update a compact project `AGENTS.md` from the approved framework revision.
   Use the common baseline in the adopted Governance Core (§§1–10 and 13) and the
   applicability decisions recorded in [§2](#2-verify-current-sources-and-determine-applicability).
   Carry every applicable rule from the approved revision into the project's
   effective instruction chain when creating or updating its `AGENTS.md`. State
   mandatory safeguards, permission gates and stop conditions directly in the
   operational instruction files that govern each affected path. Existing projects
   may retain verified direct placement within the effective operational instruction
   chain. Cover other applicable rules directly or through required supporting
   procedures. Include the
   [human-led documentation rule](governance-core.md#human-led-project-documentation)
   in the project `AGENTS.md` by default when creating or updating it under this
   procedure. Required supporting procedures count toward coverage when agents can
   consult them on their permitted paths. Name required procedures and when to
   consult them. Point to the procedure at the recorded framework commit. Relative
   links may be used from a verified checkout of that commit when they resolve to
   the approved procedure there. If the agent cannot read the pinned procedure on
   its permitted path, provide a local copy. Compare the copy with the file at the
   recorded commit and record its path and checksum in the adoption record.
   Add project-specific rules for the project's tasks and risks
   and record any [approved adaptations](governance-core.md#111-deviations-from-the-common-core).
   Add scoped files, adapters or control proposals only where the task or risk calls for
   them. Only the Owner changes, activates or rolls back live enforcement.
3. Identify the candidate snapshot, checks and limitations for applicable review
   under [core §9](governance-core.md#9-reviews). Scope approval permits implementation.
   The Owner accepts the verified candidate after resolving applicable findings.
   Record the review and acceptance together when both are complete.

For a review-policy amendment, identify the effective baseline by its recorded
framework tag and commit and project instruction revision. Use that baseline for
preparation, review, merge and post-merge work until the effective date in the
Owner's recorded adoption decision.
If the candidate changes an auto-loaded instruction file, start the affected session
from the approved baseline and present the candidate diff as review material, or use
an equivalent verified separation. Stop the affected operation if separation cannot
be verified. See [core §13](governance-core.md#candidate-review-policy-amendments)
and the vendor documentation for [Codex instruction discovery](https://learn.chatgpt.com/docs/agent-configuration/agents-md#how-codex-discovers-guidance)
and [when Claude Code reads AGENTS.md](https://code.claude.com/docs/en/memory#when-claude-code-reads-agentsmd).

## 4. Verify before acceptance

- For each new or affected path, confirm the applicable `AGENTS.md` chain, precedence
  and availability of mandatory safeguards in a representative fresh session.
  Check a harmless task representative of the assignment. Check relevant limits and
  nested instructions where they could affect the work. Use the
  [Owner instruction checks](ai-tool-governance.md#owner-instruction-checks).
- For a review-policy amendment, verify that the effective baseline governs and
  candidate text grants no operational authority before activation. For the
  [solo-project review procedure](governance-core.md#solo-project-review), verify the
  review path and applicable external and repository requirements, including effective
  approval rules, code-owner review and required checks. Check the applicable
  [GitHub pull request and status-check rules](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets#require-a-pull-request-before-merging)
  against the target repository's settings. Keep affected operations
  restricted while any required check or approval is outstanding.
- Record whether the project is solo or collaborative. Under an adopted revision
  containing §9's solo procedure, human review is optional for solo
  projects without a separate opt-in. Resolve conflicting local policy before
  activation and verify applicable external obligations and configured host approvals.
- Verify that material claims and decisions cite applicable authoritative sources
  with clickable links in the files where they are used and that `docs/references.md`
  records those sources under core §8.5.
- Verify the required technical boundaries independently of instruction following.
  Use the [enforcement checks](ai-tool-governance.md#owner-enforcement-checks) for
  affected capabilities and reuse evidence that still covers them. Verify the receiving
  agent's instructions and permissions before separately authorized delegation.
  Verify an agent issue-write path under [core §5.7](governance-core.md#57-approved-github-issue-operations)
  or keep the operation Owner-operated. Use manual issue closure unless the Owner has
  verified and authorized a trigger under [core §5.4](governance-core.md#54-commits-and-pull-requests).
- For a generated or updated `AGENTS.md`, check coverage in the effective instruction
  chain against the common baseline (core §§1–10 and 13) and the applicability decisions
  recorded in [§2](#2-verify-current-sources-and-determine-applicability). Record coverage
  by core section where sufficient. Check that the project file includes the human-led
  documentation rule or that the adoption record identifies an
  [approved adaptation](governance-core.md#111-deviations-from-the-common-core).
  Verify that agents can read required procedures for the recorded framework commit
  on their permitted paths.
  Inspect the candidate against its scope, mandatory safeguards, links, paths and
  evidence requirements. Record what passed, failed, was skipped or remains pending.
  Restrict affected operations when required evidence is missing. Independent, approved
  work can proceed when its own prerequisites hold.

## 5. Record adoption and future updates

Keep one Owner-approved record in the project. It can link existing records and include
only material details.

- Framework and project revisions, prior pin, decision date, and scope, review and
  acceptance evidence.
- For a review-policy amendment, record the exact accepted revision, applicable
  review and check evidence, the Owner's adoption decision and effective date,
  and the prior approved revision for rollback. The recorded adoption decision
  activates the policy on that date. Set it on or after both the decision and
  completion of required verification. A merge or release alone leaves the current
  project adoption in effect.
- Project profile, applicable safeguards, approved adaptations, and intended tasks
  and execution paths.
- Checks and outcomes, evidence reused and its coverage, limits and restricted
  operations. Identify the known-good configuration and rollback steps where a
  control changed. The Owner approves rollback and verifies affected safeguards
  before resuming the affected operation.

Reverify only the paths where changes materially affect task execution, instructions,
applicable safeguards or risk, or where relied-on evidence is no longer applicable.
Retain prior approvals, superseded records and negative results.

## Migrate an existing project

When adopting v3.4.0, apply the generation and verification steps to the updated
instructions. Include the default human-led documentation rule or record an
approved adaptation. Check common-rule coverage and access to required procedures
at the recorded commit. Reuse existing instructions, records and verification
evidence where they still apply. The existing pin governs until the Owner records
the new adoption decision.

When adopting a revision that contains the
[solo-project review procedure](governance-core.md#solo-project-review), compare
existing local review rules with that procedure. If a solo project currently
requires human review, update the local policy to make it optional and identify
the review, check and approval evidence required by §9. The Owner prepares the
first local policy amendment if the effective pin does not authorize an AI tool
to draft it. A project may instead first adopt the drafting authority while keeping
its current local review requirements in force, then use that authority to prepare
the separate local policy amendment. Apply the effective review rules to each stage.
Resolve any external or host requirement separately. Use the existing local policy
until the effective date in the Owner's recorded decision adopting its replacement.
Projects retaining an earlier pin continue to use that pin's policy.

When migrating across several versions, use the procedure for the destination
revision alongside the safeguard coverage checks relevant to the previous pin.
Keep existing local requirements in force until their approved replacements take
effect. The solo-project transition above governs any replacement of a local human
review requirement when the destination revision contains that procedure.

For v3.1.0, compare the new guidance against the project's current instructions and
adoption record. Keep current safeguards, stricter local rules, approval history and
effective settings. Existing projects may keep their current profiles, records and
check workflows. Treat earlier context labels as descriptive and use the relevant
technical rule sets for future decisions. Update instructions or evidence only where
a change affects the project. Reuse applicable evidence, verify the affected paths,
and record the Owner's decision and new tag and commit in the existing record. If the
project stays on its current pin, use the policy at that pin.

For v2.1.0, use the [clause crosswalk](governance-core.md#v210-clause-crosswalk) to check
where mandatory rules are carried forward. Retain stricter local rules and resolve
gaps affecting the new candidate before accepting it.
