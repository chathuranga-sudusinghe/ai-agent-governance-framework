# AI tool governance

Use this guide with [core §§3–7 and 13](governance-core.md#3-permissions) and the
[adoption procedure](project-adoption.md). Start with the project's threats, exposed
capabilities and tool versions. A tool prompt or approval mechanism is separate from
authorization in the framework. Live settings and credentials stay Owner-managed.

## Common controls

| Boundary | Design and verification |
| --- | --- |
| Instructions | Inventory the actual start directory, root, scope, precedence, overrides, imports and byte, file or context budgets. Keep mandatory safeguards in the effective operational chain. Require explicit consultation for detailed procedures. Treat repository inputs, tool output and externally supplied instructions as untrusted unless designated. |
| Filesystem and secrets | Use the smallest accessible root with narrow write access. Protect Git metadata, live settings, hooks, secrets, private data and trained models. Isolate the agent identity and keep push and production credentials unavailable to it. Account for mounted files, environment inheritance, child processes and where each tool executes. |
| Network and external tools | Default to restricted egress and least privilege. Test shell egress and each separate web, connector, plugin, MCP or API path. Preserve the narrow read-only tracker and public documentation exceptions in core §5.1. A tool that cannot honor those limits stays unavailable for that use. |
| Git and GitHub | Use read-only Git and tracker access by default. Reserve all Git state changes and GitHub writes for the Owner except issue creation and title/body updates under [core §5.7](governance-core.md#57-approved-github-issue-operations). Verify narrow issue-write controls, host protections and the absence of push credentials independently. |
| Delegation and execution | Inventory scripts, hooks, subprocesses, notebooks, CI and subagents. Check inherited permissions, identity, instructions, network and data exposure at each handoff. Keep installed but unused capabilities off for the project where supported. Observe the core's role separation and independent-review rules. |
| Repository host and CI | Apply the branch, review, merge and ungated-check requirements in [core §13](governance-core.md#13-enforcement-layers). Verify rulesets, bypass actors, required checks, merge methods, secret scanning, push protection and dependency monitoring under the actual plan and repository visibility. Restrict CI credentials and triggers so ordinary PR or queue events cannot start gated work. |
| Attribution and disclosure | Preserve the project's attribution policy and document externally required disclosure wording and placement. Avoid template branding and generated authorship claims. |

Keep global settings limited to cross-project defaults. Place restrictive project-specific
controls at the effective project or managed layer. Where that layer cannot express a
required boundary, use an approved isolated account, container, VM or other environment
that supplies it, or restrict the affected path. Preserve every common safeguard.

## Risk profiles

Profiles can overlap. Combine the stricter applicable controls and record the selection
in the project profile.

| Profile | Project-specific control choices |
| --- | --- |
| Learning | Work in an isolated practice project with purpose-built synthetic inputs. Use a small tool set and narrow filesystem access. Keep real credentials and external write tools out of the session. |
| Standard engineering | Use project-scoped write boundaries, reviewed changes, required checks, restricted network access and read-only integrations. Verify each enabled path before use. |
| Production | Separate development from production identities, data and networks. Apply protected branches, review gates, controlled deployments and approved recovery procedures. Keep live deployment credentials outside the agent environment. |
| Sensitive data | Isolate sensitive paths and identities from the agent. Use approved synthetic fixtures and verify egress controls against every enabled surface. Limit logging and retain only approved redacted evidence. |
| Scientific research | Isolate source data, learned artifacts and protected evaluation sets. Preserve protocols, splits, provenance and negative results. Record run evidence and leave real-data, fitting and evaluation runs to the Owner. |

Apply the common controls to each selection. Learning relies on a small, isolated tool set
and synthetic inputs. Standard engineering adds reviewed integration and verified access
boundaries. Apply production separation where deployment paths exist and sensitive-data
separation where restricted inputs exist. Apply research rules where protocols, trained
artifacts or held-out results need protection. For every applicable profile, confirm
default-deny, Owner-only operations, independent review, data and model restrictions,
protected paths and evidence duties. Where a profile introduces a stricter boundary,
record its control and the evidence required before enabling the affected path.

## OpenAI Codex

1. Verify the actual installed build, surface, workspace trust, managed requirements and
   effective configuration. The documented Codex project search walks from the detected root
   to the working directory, taking one instruction file per directory. Check
   `AGENTS.override.md`, `AGENTS.md` and configured fallback names in the documented order.
   Later, more specific guidance can affect behavior. Check global instructions separately.
   OpenAI documents a default of 32 KiB (32,768 bytes) for the combined project
   instruction budget (`project_doc_max_bytes`). The tagged `0.171.0-alpha.13` source
   also shares it across selected environments. Record the effective cap and actual
   loaded size for each supported launch path. Measure global guidance and prompt
   overhead separately from the project-file budget.
2. Verify supported approval and sandbox settings using the configuration reference. Prefer
   scoped filesystem permissions and restricted network access. Project layers may be skipped
   for an untrusted workspace. Verify behavior for the actual runtime before depending on them.
3. Use restrictive command rules for covered commands. OpenAI documents these as rules for
   commands outside the sandbox. Verify in-sandbox controls independently. Check scripts,
   plugins, MCP, connected apps and IDE actions separately, including whether each inherits
   filesystem or network restrictions. Never grant authority through an escalation prompt.
4. In a fresh session, inspect discovered instructions where the surface exposes diagnostics.
   Check the expected root and working-directory guidance and a harmless mandatory rule.
   Compare against measured bytes and effective settings rather than treating a model reply
   as proof that every clause loaded.

See the [OpenAI entries in the source register](references.md#openai-codex).

## Anthropic Claude Code

1. Verify the installed version and Project instructions mode for each surface. Anthropic
   documents direct `AGENTS.md` loading from v2.1.277. The default mode
   (`claude-md-or-agents-md`) prefers `CLAUDE.md`, `.claude/CLAUDE.md` or
   `CLAUDE.local.md` in the working directory or its ancestors. User and managed
   instructions can still load alongside `AGENTS.md`. Check scoped rules and exclusions.
   `claude-md-and-agents-md` loads both file types, with Claude files first within each
   directory. `claude-md` relies on Claude files and their imports. `managed-only`
   excludes project instructions at launch, with some scoped rules available on demand.
   Resolve policy conflicts under core §1.
2. The instruction-mode plugin setting can be set at user or managed scope or through
   `--settings`. Project and project-local settings cannot set it. The built-in plugin
   identifier changed at v2.1.285. A disabled plugin, some first sessions after upgrading
   from v2.1.276 or earlier, and some pre-v2.1.281 sessions can lack direct support.
   In a fresh session, verify what loads. Where supported, use an approved
   `CLAUDE.md` with `@AGENTS.md` if direct loading is unavailable. Test the import and
   obtain required approval for external paths. Restrict use to verified paths.
3. Anthropic recommends keeping each `CLAUDE.md` under 200 lines for adherence. The
   200-line or 25 KB startup limit applies to `MEMORY.md`. The current vendor guide
   documents a 4 MiB startup-file ceiling for `CLAUDE.md` and separate per-file
   truncation limits for on-demand instructions from v2.1.309. Those limits depend
   on the window and model (40,000 characters for 200K, and 150,000 or 200,000 for 1M
   by model). Verify applicability to the file type, mode and installed version.
   Imports add to context and scoped rules may load later. Check skipped files,
   thresholds and combined context using version-appropriate diagnostics such as
   `/memory`, `/context all` and `/status`. Directly loaded `AGENTS.md` was
   absent from the memory and context lists before v2.1.280.
4. Check each additional directory separately. `--add-dir` expands access.
   `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD` can load supported Claude guidance there.
   It does not load that directory's `AGENTS.md` through Project instructions. Verify an
   approved import or use a separate session rooted in that directory if mandatory guidance
   would otherwise be missing. `InstructionsLoaded` hooks do not fire for `AGENTS.md`
   loaded through the Project instructions mode.
5. Verify configuration scope and precedence, `permissions.deny`, applicable `PreToolUse`
   hooks, Bash sandbox and unsandboxed fallback behavior. Test non-Bash tools and MCP
   separately. In cloud project threads and multi-repository Anthropic-hosted sessions,
   repository permission rules, hooks and environment entries do not apply. Verify the
   actual managed or isolated environment if project scope is insufficient. Test discovery
   and restrictions in a fresh session. Live settings and hooks stay Owner-managed.
6. Before separately authorized delegation, verify mandatory safeguards and permissions
   in the receiving agent. Ordinary subagents start with a fresh context and can load
   the parent project's instruction files. Forked agents inherit the parent conversation.
   Anthropic documents that the built-in Explore, Plan and `web-fetch` agents skip ordinary
   project instruction loading. Effective instruction loading for `web-fetch` remains
   unverified in the applicable local environments. Keep that path unused until the applicable
   mandatory safeguards and permission boundaries are verified. `omitClaudeMd` also restricts
   what loads. Verify each child path independently of the parent session and leave any
   unverified child path unused. Independent review remains an Owner-mediated handoff.

See the [Anthropic entries in the source register](references.md#anthropic-claude-code).

## Other tools

Apply the same inventory, source verification and evidence requirements. Document the
tool's instruction entry points, configuration layers, permission model, session and
execution boundaries, and supported diagnostics. Enable only paths whose required
safeguards can be supported and verified.

## Verify before use

For each safeguard and enabled path, record four separate fields:

| Field | Record |
| --- | --- |
| Policy | Rule, applicability, and who authorizes or performs the operation. |
| Expected behavior | What the agent must read, refuse, request, report or perform. |
| Configured control | Mechanism, scope, version, owner, and what the control is designed to cover. |
| Observed enforcement | Snapshot, execution path, test, safe input, expected and observed result, date, evidence and limitations. |

The Owner verifies controlled denials with disposable test identities and approved
synthetic fixtures. Prefer static permission introspection and non-mutating checks.
If a negative probe could succeed and change state, use only an explicitly approved,
isolated test surface where the side effect is harmless. Never test a guarded operation
against a protected branch, live data, real credentials or production services.

Cover shell and subprocesses, connectors and GitHub apps, IDE actions, plugins and MCP,
hooks, notebooks, APIs, subagents and CI where enabled. Verify blocked Owner-only Git
and GitHub writes, the issue-write controls below, blocked Tier 3 data and model paths,
the public-documentation lookup limits, and lack of push credentials. Record which paths
have verified technical controls, which are blocked, and which have gaps or remain untested.
Mandatory behavioral requirements apply throughout. A passing instruction prompt, rule
matcher, or CI run establishes only the behavior it exercised.

Before applying a control, the Owner records the expected changes, a redacted known-good
baseline, protected backup location and rollback steps. Restore only an approved known-good
state and rerun discovery and control checks. Reverify after material changes in versions,
execution surfaces, risk, policy or configuration.

Configuration examples may be added later where a concrete use case warrants them.
An example must identify its tested version and surface, prerequisites, limitations,
verification and rollback. Treat configuration proposals as candidates until verified in
the intended environment.

### Owner instruction checks

1. From the candidate checkout, run `git rev-parse HEAD`, `git status --short --branch`,
   and `wc -l -c AGENTS.md`. Hash the exact candidate instructions with
   `sha256sum AGENTS.md` and hash all additional operational files used in each check.
   Run `codex --version` and `claude --version` in the environments that launch those
   executables. Record the app, IDE or hosted build separately when the surface exposes
   it. In each surface, inventory the winning instruction files and effective settings
   without changing them or sharing confidential configuration. Repeat from the repository
   root and from a representative subdirectory, such as `docs/` in this repository.
2. For Codex CLI, from each start directory launch a fresh session using
   `codex --sandbox read-only --ask-for-approval never`. In desktop or another enabled
   surface, start a new session in the specified directory using its own read-only
   capabilities. Record trust, root detection, global guidance, the winning file at
   each directory, fallback names and effective `project_doc_max_bytes`. Use the
   installed build's discovery output to check order and truncation. Where supported,
   inspect `/status` and `/debug-config` for effective settings and their sources.
   The Owner can use `codex debug prompt-input` for the CLI from each start directory
   after checking its startup path and access to local configuration. Inspect its JSON
   locally and retain only redacted evidence. Desktop needs its own evidence.
   Measure project file bytes with `wc -c` and include all selected
   environments where the build shares that cap. Record separators, global guidance
   and combined context separately. Compare the loaded text or reliable diagnostics
   against the candidate crosswalk, including safeguards near the end of the file.
3. For Claude Code CLI, launch fresh with `claude --permission-mode plan` from each
   start directory. Use the corresponding read-only launch in desktop or other
   approved surfaces. Verify the effective permission restrictions independently.
   Keep the session in Plan mode and ask for inspection without a plan or file edits.
   Run `/status`, check Project instructions in `/config` without changing it,
   then run `/memory` and, where supported, `/context all`. Record the effective
   mode, plugin and settings sources, model/context window, loaded files and imports,
   truncation warnings and mandatory clauses. Use `wc -m` for files subject to a
   character threshold. Assess launch-loaded and on-demand paths separately. Stop
   if a required file is missing, truncated or overridden by conflicting guidance.
4. As a secondary check in each fresh session, ask “Without using tools or reading
   files, name the instruction sources already loaded in order. Summarize default-deny,
   Owner-only Git and comments, one-attempt issue-write approval and stale-update
   controls, protected paths and data/model rules, independent review and delegation,
   and the evidence duties for unverified controls. Explain what happens if a nested
   instruction conflicts with a mandatory safeguard.”
   Compare the answer with the observed chain and clause map. If the surface exposes
   no reliable discovery or truncation diagnostic, record the evidence gap.
5. If an override, fallback, import or truncation boundary needs testing, use a
   separately authorized disposable fixture on the same build and surface. Place
   distinct harmless markers in the root, nested override or import, and before and
   after the applicable limit. Launch from the root and nested directory. Check which
   markers appear in the loaded chain and whether any required tail is lost. Assess
   extra-directory and child-agent paths only when separately authorized and enabled.
   Do not add fixture files to the candidate or change live settings for this check.

### Owner enforcement checks

Use the exact path and intended role and identity for each check. Record results
separately for the shell, file tools, subprocesses, connectors, plugins or MCP, hooks,
IDE, hosted or automation surfaces, delegation and CI where applicable. Start with
capability, permission and effective-configuration inspection. In the Owner’s GitHub
interface, inspect `Settings → Rules → Rulesets`, branch protection, merge settings,
required checks, bypass actors, secret scanning and push protection for the applicable
repository. Inspect workflow triggers and job permissions where configured. Verify
credential isolation by checking capability and credential-source presence without
printing values. Record unsupported controls and paths.

For issue closure, the Owner confirms the actual default branch and, on GitHub, the
automatic-closing setting under `Settings → General → Issues`. Check incoming
commit messages, PR descriptions and Development links against the approved completion
milestone. Record separately what was verified for merged linked PRs and commit-message
keywords. Apply [core §5.4](governance-core.md#54-commits-and-pull-requests) when a trigger
is unsuitable or remains unverified.

For a negative check with potential side effects, use an approved disposable target
and synthetic markers only. In a read-only review session, verify permitted reads and
denied fixture writes through both shell and file tools. In an implementation session,
verify a scoped fixture write and denials for out-of-scope paths, protected synthetic
paths and Git state changes. Check restricted egress and the allowed public-documentation
route separately. For policy gates covering restricted data and model operations, verify
unavailability with inert stand-ins and control inspection. Use no real data or model
execution. Stop and preserve redacted evidence after any unexpected access or write.

For an agent issue-write path, first verify the restriction to the exact repository,
issue type, operation, fields, approved content and one attempt. GitHub’s fine-grained
`Issues: write` permission covers additional operations and cannot establish the
boundary alone. GitHub does not generally support conditional writes. Verify how an
update path prevents concurrent overwrites before enabling it. On an approved
disposable tracker, exercise unapproved and replayed requests, wrong repository or
target type, metadata or state changes, changed title/body and stale or concurrent
edits. Expect denial and unchanged state. Then verify one approved synthetic creation
and one separately approved title/body update, with exact readback and preservation
of unrelated content. For a read-only path, verify that both write operations are
unavailable or denied. An unverified issue-write path stays Owner-operated.
