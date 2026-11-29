# Project adoption

Use this procedure for a new adoption, a migration from v2.1.0, or a material update to
approved project governance. Material changes include a new framework version, changed
safeguards or authority, a new tool or execution surface, changes to discovery or permissions
that affect compliance with the policy, and changes to data exposure or operational risk.

The same procedure applies to the master repository when its own operational governance is
adopted or materially updated. Record the effective approved baseline and identify an unreleased
candidate by its review snapshot and approval evidence. Use a released tag and commit for a
released adoption pin. The framework repository keeps its own
[verification record](references.md#framework-repository-verification-record).

## 1. Establish the baseline

1. Inspect the latest applicable framework version approved for consideration. Record the selected
   release tag and resolved commit, the project revision and working-tree state, and the current
   adopted pin, if any. Use the matching [changelog](../CHANGELOG.md) and release contents.
2. Record the project's purpose, architecture, stack, lifecycle, repositories, existing governance
   and controls, data classifications, protected paths, release model, and security and operating
   risks. Record the default, integration and stable release branch roles, including any shared
   branch, and the issue completion criteria and closure authority in the project profile under
   [core §11.2](governance-core.md#112-profile). Identify applicable organizational, privacy,
   licensing, ethics, and review requirements.
   Use permitted documentation and schemas. Protected data and live settings remain outside agent access.
3. Inventory each active or proposed AI tool, its installed or reported version, OS, surface
   (CLI, desktop, IDE, hosted, automation), start directory, trust and managed settings, and
   enabled shell, connector, plugin, MCP, hook and subagent paths. Obtain redacted information
   from the Owner where direct inspection is restricted.

## 2. Verify current sources and determine applicability

For every adoption and material update, verify current official documentation and compare it
with the installed version and actual project surface. Check supported configuration keys and
values, their scope and precedence, automatic discovery, limits and truncation, permission and
sandbox behavior, and coverage of every relevant execution path. Use [the master
register](references.md) as a starting point. Maintain the project's own
`docs/references.md` with the publisher, official URL, release or publication date if available,
verification date, precise section, tool version and surface, project use, and limitations.
Add a new entry for a changed source version and preserve historical entries.

Follow the confidentiality and outbound-access rules in [core §5.1](governance-core.md#51-read-only-allowed-without-asking).
Record supported facts, project assumptions, unavailable sources and unverified behavior.
A documented option is a candidate until compatibility and effective behavior are verified.
Resolve any uncertainty that affects a mandatory safeguard before using that path.

Classify the [core](governance-core.md) clauses as common mandatory, conditional and applicable,
conditional and inapplicable with a reason, or project-specific. Record required permissions,
controls, evidence and consultation for each applicable clause. Select a
[risk profile](ai-tool-governance.md#risk-profiles) and any stricter requirements. Escalate
conflicts to the Owner while preserving all mandatory safeguards.

## 3. Generate and review the candidate

1. Follow the [issue, branch and scope workflow](governance-core.md#41-before-any-file-change)
   under the currently applicable project rules. For a new project, establish and record the
   approval process before agent file changes.
2. Draft a compact project-specific `AGENTS.md` with the resolved project profile and all
   applicable mandatory safeguards, permission gates and stop conditions. Keep security,
   data, execution, Git and evidence rules available in the operational instruction chain.
   Give explicit consultation triggers for separate procedures. A link or a request to read
   a document later cannot substitute for a mandatory safeguard in the loaded instructions.
3. Add scoped instructions, supporting documents or configuration proposals only when justified.
   Use portable paths and no live credentials. Check the actual discovery rules for adapters,
   imports, overrides and nested files. Mark any example with its verified version, scope,
   assumptions and gaps. Only the Owner may change, activate or roll back live enforcement.
4. For a v2.1.0 migration, use the [clause crosswalk](governance-core.md#v210-clause-crosswalk)
   and compare the project's existing rules and adaptations against the new baseline. Record
   each applicable clause's loaded location, related procedure and evidence. Preserve stricter
   rules and earlier adoption history. A new master release leaves a project's pin in place.
5. Obtain applicable independent review of an identified snapshot and explicit Owner approval
   of the candidate and agreed verification plan. Keep reviewer outputs independent under
   [core §9](governance-core.md#9-reviews). Record the decision and any limits. Implementation
   scope approval and final acceptance are separate decisions.

## 4. Verify before acceptance

- For each supported tool, surface and representative starting directory, check the effective
  instruction chain and its size against the configured byte, file and context limits that
  apply. Verify order, overrides, imports, truncation and availability of applicable safeguards
  in a fresh session using the [Owner checks](ai-tool-governance.md#owner-instruction-checks).
  Record the snapshot, version, launch path, starting directory, controlling settings,
  diagnostic output, coverage of mandatory clauses and residual uncertainty. Use harmless
  rule-specific prompts as secondary checks.
  Before any separately authorized delegation, verify the applicable mandatory safeguards
  in each receiving agent's actual instruction chain and verify its permission boundaries.
- Check the clause map, applicability reasons, reference freshness, relative links, settings
  schema and scope, paths, absence of secrets and machine-specific values, and repository state.
  Verify protections across all enabled paths using [tool governance](ai-tool-governance.md#verify-before-use).
  Use an authorized isolated environment and purpose-built synthetic evidence for negative tests.
  The Owner performs restricted or live-control operations.
- Verify the actual default branch and applicability of automatic closure under
  [core §5.4](governance-core.md#54-commits-and-pull-requests). Check that intermediate merges
  leave issues open and any approved automatic trigger coincides with completion. Cover the
  project's integration and release milestones, hotfixes, and epic tasks where applicable.
  Record settings and evidence gaps. Use Owner-operated manual closure where the trigger is
  unsuitable or unverified.
- Mark every path as verified for its stated scope, pending required evidence, unavailable
  or excluded with a reason. If an agent issue-write path is proposed, verify the create
  and update cases separately against [core §5.7](governance-core.md#57-approved-github-issue-operations).
  Keep issue writes Owner-operated wherever the narrow controls are unverified.
- Mark each check passed, failed, skipped, not run or pending with its observed evidence or
  reason. Resolve missing mandatory instructions and unverified required controls by correcting
  or restricting the affected path, or by using an approved verified isolated path. Confirm
  final acceptance for the verified snapshot and scope before relying on it.

## 5. Record adoption and future updates

Keep an Owner-approved adoption record in the adopting project alongside its references.
Include:

- Framework tag and commit, prior pin, project revision, date, issue and approval evidence.
- Project profile, risk assessment, applicable clause map and approved adaptations.
- Tool versions and surfaces, instruction files and their effective budgets, and compatibility
  or enforcement limitations. Link to redacted configuration and verification evidence.
- Independent review snapshot and disposition, Owner decision, enabled paths and pending checks.
- The prior known-good settings and instructions, rollback and re-verification procedure, and
  the events that call for a material update.

Keep superseded records and negative results. Rollback is an explicit Owner decision. Confirm
that the restored state still meets the applicable safeguards before resuming use.
