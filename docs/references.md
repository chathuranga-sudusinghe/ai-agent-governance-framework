# References

This register records sources used by the master framework. Adopting projects keep their
own applicable source register and verification evidence. See the
[adoption procedure](project-adoption.md#2-verify-current-sources-and-determine-applicability).

Sources below were checked on **2026-11-29**. “Living, unversioned” means the cited public
page has no fixed edition recorded here. Product documentation describes published behavior.
Compatibility with the installed version, operating system, surface and settings requires
project-specific verification. Framework requirements are in the [governance core](governance-core.md).

## Format and versioning

| Source and publisher | Version | Relevant section and use | Scope |
| --- | --- | --- | --- |
| [AGENTS.md](https://agents.md/), AGENTS.md project | Living, unversioned | “Why AGENTS.md?” and nested-file guidance inform the operational file format. | Open format guidance. Each tool defines actual discovery, precedence and budgets. |
| [Semantic Versioning](https://semver.org/#semantic-versioning-200), Semantic Versioning project | 2.0.0 | Sections 7–8 and the Summary inform a major release when the published adoption method changes incompatibly. | Formal versioning specification applied to the framework's documented adoption interface. |

## OpenAI Codex

OpenAI's [Help Center Codex overview](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan)
links to the [OpenAI Developers Codex entry](https://developers.openai.com/codex/), which
redirected to [ChatGPT Learn documentation](https://learn.chatgpt.com/docs) when checked on
2026-11-29. The former [Developers AGENTS.md guide](https://developers.openai.com/codex/guides/agents-md)
also redirected to the corresponding ChatGPT Learn page. The working official locations are
the ChatGPT Learn pages listed below. The public routes establish the observed destination.
OpenAI's long-term canonical host for all Codex documentation remains unverified. These are
living, unversioned product pages.

| Source and publisher | Version | Relevant section and use | Scope |
| --- | --- | --- | --- |
| [Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md), OpenAI | Living, unversioned | “How Codex discovers guidance” and “Troubleshoot discovery” support the ordering, override, default budget and launch-directory guidance. | Documented behavior. Record the installed build and surface, effective cap and loaded chain per project. |
| [Configuration Reference](https://learn.chatgpt.com/docs/config-file/config-reference), OpenAI | Living, unversioned | `project_doc_max_bytes`, `project_doc_fallback_filenames`, `projects.<path>.trust_level`, approval and sandbox settings inform compatibility checks. | Validate settings and trust in the installed runtime. |
| [Agent approvals & security](https://learn.chatgpt.com/docs/agent-approvals-security), OpenAI | Living, unversioned | Sandbox, approval and network sections inform local execution boundaries and separate checks for external tool paths. | Approval, egress and desktop, CLI, IDE or hosted support vary by configuration and surface. |
| [Rules](https://learn.chatgpt.com/docs/agent-configuration/rules), OpenAI | Living, unversioned | “Create a rules file” and “Understand rule fields” explain outside-sandbox command rules and restrictive matching. | The rules are experimental. Verify coverage independently for in-sandbox and non-shell paths. |

## Anthropic Claude Code

| Source and publisher | Version | Relevant section and use | Scope |
| --- | --- | --- | --- |
| [How Claude remembers your project](https://code.claude.com/docs/en/memory), Anthropic | Living, unversioned | “When Claude Code reads AGENTS.md,” “When AGENTS.md support is unavailable,” “Share one file with other coding tools,” and the instruction size and auto-memory sections inform discovery, imports and budget checks. | Direct support documented from v2.1.277, with version, settings, plugin and session caveats. Check diagnostics for the actual version. |
| [Settings files and precedence](https://code.claude.com/docs/en/settings), Anthropic | Living, unversioned | “Settings precedence” and “Settings in cloud sessions” inform local, project, managed and hosted scope. | Validate winning settings and exceptions on the actual surface. |
| [Configure permissions](https://code.claude.com/docs/en/permissions), Anthropic | Living, unversioned | “Permission modes,” “Tool-specific permission rules” and Bash coverage inform permission checks. | Rule coverage depends on the tool, form and runtime. |
| [Configure the sandboxed Bash tool](https://code.claude.com/docs/en/sandboxing), Anthropic | Living, unversioned | “What the sandbox restricts,” “What runs outside the sandbox,” and strict sandbox guidance inform filesystem, network and fallback verification. | Applies to sandboxed Bash where supported. Verify other surfaces independently. |
| [Hooks reference](https://code.claude.com/docs/en/hooks), Anthropic | Living, unversioned | `PreToolUse` and hook decision behavior inform candidate tool-call restrictions. | Test hook loading and coverage in the installed environment. |
| [Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp), Anthropic | Living, unversioned | MCP server installation, configuration scopes and managed configuration inform external capability inventory. | Server, transport, identity and effective permissions need separate verification. |
| [Create custom subagents](https://code.claude.com/docs/en/sub-agents), Anthropic | Living, unversioned | “What loads at startup” and “Fork the current conversation” document fresh and forked contexts, built-in agents and `omitClaudeMd`. | Verify mandatory instructions and permissions in the receiving agent before separately authorized delegation. |
| [Tools reference](https://code.claude.com/docs/en/tools-reference), Anthropic | Living, unversioned | “The web-fetch subagent” and “Rules, hooks, and CLAUDE.md with the web-fetch subagent” explain when the delegated fetch path is available and which instructions and controls the vendor documents. Verified 2026-11-29 for the Claude guidance in [AI tool governance](ai-tool-governance.md#anthropic-claude-code). | Actual instruction loading and control coverage for `web-fetch` remain unverified in the applicable local environments. Keep the path unused until verified. |

## Repository and supply chain controls

| Source and publisher | Version | Relevant section and use | Scope |
| --- | --- | --- | --- |
| [About rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets), GitHub | Living, unversioned | “Who can use this feature?” and enforcement and layering guidance inform plan and scope checks. | Feature availability varies by GitHub plan, repository visibility and permissions. |
| [Available rules for rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets), GitHub | Living, unversioned | Pull requests, reviews, merge type, and status check rules inform verification of repository controls. | Check the effective rules, modes and bypass actors in the target repository. |
| [Source Code Management Platform Configuration Best Practices](https://best.openssf.org/SCM-BestPractices/), OpenSSF Best Practices Working Group | 2023-08-29 | GitHub organization and repository recommendations inform branch protection, change review and supply chain controls. | Recommendations. Use current provider documentation for concrete settings. |

## Risk guidance and professional codes

| Source and publisher | Version | Relevant section and use | Scope |
| --- | --- | --- | --- |
| [AI Risk Management Framework](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-ai-rmf-10), NIST | AI RMF 1.0, January 2023 | Govern, Map, Measure and Manage inform risk assessment, control selection and evidence. | Voluntary public framework. |
| [Top 10 Critical Security Risks for LLM Applications](https://genai.owasp.org/top-10-for-llm-applications-2026/), OWASP Gen AI Security Project | 2026 edition | LLM01:2026 Prompt Injection and LLM03:2026 Excessive Agency inform untrusted-input handling and least privilege. | Current community security guidance for applicable LLM systems. |
| [Top 10 Risk & Mitigations for LLMs and Gen AI Apps](https://genai.owasp.org/llm-top-10/), OWASP Gen AI Security Project | 2025 edition | LLM01 Prompt Injection and LLM06 Excessive Agency informed the initial draft. | Historical entry. The framework now references the 2026 edition. |
| [Code of Ethics and Professional Conduct](https://www.acm.org/binaries/content/assets/about/acm-code-of-ethics-and-professional-conduct.pdf), ACM | Adopted 2018 | §§2.8–2.9 inform authorized access and secure design. | Professional code. |
| [IEEE Code of Ethics, Policy §7.8](https://www.ieee.org/about/corporate/governance/p7-8.html), IEEE | Official policy locator, current revision unverified | Canonical source for the professional code. | Direct automated access was blocked by the publisher's robots policy on 2026-11-29. |
| [IEEE Code of Ethics](https://ieee-cas.org/about/ieee-code-ethics), IEEE Circuits and Systems Society | Society publication, edition date unstated | The integrity and responsible-behavior section informs privacy, public safety and ethical design. | Accessible IEEE Society publication. Verify the current canonical edition where formal applicability matters. |
| [IEEE Policies](https://eds.ieee.org/images/files/Conferences/ieee-policies.pdf), IEEE | Policy §7.8, edition date unconfirmed | IEEE-hosted policy compilation used in initial research. | Historical evidence of the earlier source check. |
| [BCS Code of Conduct](https://www.bcs.org/membership-and-registrations/become-a-member/bcs-code-of-conduct/), BCS | Living HTML, edition date unconfirmed | “Public Interest” informs privacy, security and appropriate regard for affected people. | Professional membership code. |

Record any required organizational or formal obligations in the adopting project's profile.
Claims of compliance or certification require evidence for the specific obligation and scope.

## Material engineering decisions and independent review

These sources inform [core §8.5](governance-core.md#85-standards-and-references) and
[§9](governance-core.md#9-reviews). For tool and host decisions, use the applicable
[Codex](#openai-codex), [Claude Code](#anthropic-claude-code) and [GitHub](#repository-and-supply-chain-controls)
documentation and verify the particular version, plan and execution surface. The core sets
the verification and review duties adopted by the Owner. Apply external requirements when the
adopting project's obligations or selected specification make them applicable.

The Owner approved qualified reuse on 2026-11-29 in the Issue #15 remediation decision (F5).
Previously verified sections may be reused while their currency, applicability and traceability
remain established. Identify reused evidence and the verification it relies on. Recheck a
section when any of those conditions is uncertain. Independent reviewers must still verify
decisive sources and their applicability for material technical conclusions under core §9.
The materiality threshold for new source research leaves mandatory security, authorization,
scientific integrity and evidence requirements in force, including G06 for adoption and
material governance updates.

The entries in the table below retain the earlier verification record. During final
remediation on 2026-11-29, the OpenAI documentation routes and the four Codex sections
listed above, Anthropic's project-memory and subagent sections and web-fetch tools reference,
and the major-version rule in Semantic Versioning 2.0.0 were checked directly. The remaining
entries retain their recorded scope and access limits from earlier verification.

| Source and publisher | Edition and publication status | Verified | Section and application | Access and applicability limits |
| --- | --- | --- | --- | --- |
| [Software life cycle processes](https://www.iso.org/standard/90219.html), ISO/IEC/IEEE | 12207:2026, second edition, published | 2026-11-29 | Publisher abstract. The software lifecycle process scope supports a §8.5 rule spanning development, operations and maintenance. | Formal international standard. Public catalog and abstract checked. Full normative text unverified. |
| [SQuaRE product quality model](https://www.iso.org/standard/78176.html), ISO/IEC | 25010:2023, second edition, published. The 2011 edition is withdrawn. | 2026-11-29 | Publisher abstract and its pointer to Annex C. The product quality model informs quality criteria and the choice of measures under §§8.3 and 8.5. | Formal international standard. Public catalog and abstract checked. Annex C text unverified. Quality in use is addressed separately by [ISO/IEC 25019:2023](https://www.iso.org/standard/78177.html). |
| [AI management system](https://www.iso.org/standard/42001), ISO/IEC | 42001:2023, first edition, published | 2026-11-29 | Publisher abstract. Organizational AI management and continual improvement inform the distinction between management-system obligations and engineering guidance in §8.5. | Formal international standard. Public catalog and abstract checked. Full normative text unverified. |
| [Information security management systems](https://www.iso.org/standard/27001), ISO/IEC | 27001:2022, third edition, published, with published [Amendment 1:2024](https://www.iso.org/standard/88435.html) on climate action | 2026-11-29 | Publisher abstract and the [ISO auditing note on §6.1.3 and Annex A](https://committee.iso.org/files/live/sites/jtc1sc27/files/resources/ISO-IECJTC1-SC27-WG1_N3297_Auditing%20Practices%20Note%20-%20Annex%20A.pdf). Risk-based control selection informs security decisions under §8.5. | Formal international standard. Public catalog and auditing guidance checked. Full normative text unverified. |
| [AI RMF Core](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/), NIST | AI RMF 1.0, January 2023, published. [Revision in progress](https://www.nist.gov/itl/ai-risk-management-framework). | 2026-11-29 | GOVERN 6.1, MEASURE 1.3 and 2.1, and MANAGE 4.1 support third-party risk, independent assessment, evaluation evidence, and operational monitoring and change under §§8.5 and 9. | Public voluntary framework. Select outcomes relevant to the AI system and its risks. |
| [Secure Software Development Framework](https://nvlpubs.nist.gov/nistpubs/specialpublications/nist.sp.800-218.pdf), NIST | SP 800-218 v1.1, February 2022, final. The [publication index](https://csrc.nist.gov/projects/ssdf/publications) lists Rev. 1 / v1.2 as an initial public draft dated 2025-12-17. | 2026-11-29 | PW.2.1, PW.4, PW.8 and RV.1–RV.2 support security design review, component reuse, testing and vulnerability response under §§8.5 and 9. | Public secure development recommendations. The cited practices are from the final edition. Adapt to software risk and lifecycle. |
| [Secure Software Development Practices for Generative AI and Dual-Use Foundation Models](https://csrc.nist.gov/pubs/sp/800/218/a/final), NIST | SP 800-218A, July 2024, final | 2026-11-29 | Introduction and Table 1, including PO.3.2, inform role-specific applicability and verification of relevant AI toolchains under §8.5. | Public community profile supplementing SSDF v1.1. Apply relevant guidance to the model producer, AI-system producer or acquirer role and record the scope. |
| [Top 10 for Agentic Applications](https://genai.owasp.org/top-10-for-agentic-applications-2026/), OWASP GenAI Security Project | 2026 edition, published | 2026-11-29 | ASI02–ASI04 inform tool-use, privilege and supply-chain decisions for agentic applications under §§8.5 and 12. | Public community risk guidance. Select risks relevant to the application and verify controls separately. |
| [OSPS Baseline](https://baseline.openssf.org/versions/2026-08-28), OpenSSF | v2026.08.28, current published release | 2026-11-29 | OSPS-AC-03.01 and OSPS-BR-01.03 inform repository protection and CI credential decisions under §§8.5 and 13. | Public community baseline for open-source projects. Its requirements apply to the relevant maturity level where the baseline is adopted. Verify host behavior separately. |
| [Code of Ethics and Professional Conduct](https://acm.org/binaries/content/assets/about/acm-code-of-ethics-and-professional-conduct.pdf), ACM | Adopted June 2018, published | 2026-11-29 | §§2.4–2.5 inform professional review and evaluation under §9. | Public professional code. Applicable membership obligations are distinct from the Owner's decisive-source verification requirement. |

## Framework repository verification record

The master repository applies the [adoption procedure](project-adoption.md) to its own
operational governance. Issue [#15](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/issues/15)
records the approved scope and decisions for the unreleased v3.0.0 candidate. The safeguard
baseline is the v2.1.0 tag at `c2beff30a17f2c441513667851a9c26b1e39ffad`.
The candidate is the seven-file working-tree change on `feat/issue-15-governance-framework`
from `cbb2777432917ced4c6803bdfec599e81b41034a`. v3.0.0 remains Unreleased. The
candidate contains documentation only.

| Acceptance | Interim state |
| --- | --- |
| Framework documentation | Targeted remediation approved by the Owner on 2026-11-29. Final Owner acceptance of the exact documentation snapshot remains pending. The Owner deferred the open [Issue #16](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/issues/16) pilot. Documentation publication can proceed independently of pilot completion after documentation acceptance and release preparation. |
| Operational environment | Pending applicable adoption verification and separate explicit Owner acceptance. Fresh-session discovery, effective instruction budgets, availability of mandatory instructions and technical enforcement across enabled paths remain required. A released tag and resolved commit are required for a released adoption pin. |

| Evidence | Date | Execution surface and working directory | Command or provenance | Result and limits |
| --- | --- | --- | --- | --- |
| Initial research | 2026-11-29 | Codex desktop implementation shell, repository root | `codex --version`, `command -v claude` | Codex CLI `0.171.0-alpha.13` with a read-only PATH alias warning. Claude executable absent from that shell's PATH. |
| Independent review | Report received 2026-11-29. Run date not supplied. | Claude review environment for this repository. Launch surface and exact command working directory not supplied. | Reviewer-reported version observations. Command lines not supplied. | Codex CLI `0.151.0`, Claude Code `2.1.325`. Historical evidence from a separate environment. |
| Remediation | 2026-11-29 | Codex desktop implementation shell, repository root | `codex --version`, `command -v claude` | Codex CLI `0.171.0-alpha.13` with the same warning. Claude executable still absent from that shell's PATH. |
| Evidence-based engineering amendments | 2026-11-29 | Issue #15 working-tree candidate based on `cbb2777432917ced4c6803bdfec599e81b41034a` | Owner's Issue #15 implementation instruction and the material engineering source entries above | Approved scope covers `AGENTS.md`, `docs/governance-core.md` and `docs/references.md`. The amendments extend lifecycle and review duties. Independent review and final acceptance of this amendment snapshot are pending. |
| Amendment documentation checks | 2026-11-29 | Repository root, same Issue #15 working-tree candidate | Read-only comparison to the pre-amendment files, `git show v2.1.0:AGENTS.md`, Python crosswalk and local-link checks, and `git diff --no-ext-diff --no-textconv --check` | Only the approved three files changed. G01–G06 and all 219 baseline clause destinations were preserved. The adaptation entries, operational triggers, Unreleased designation, whitespace and 313 local links passed static checks. No runtime or live-enforcement evidence was produced. |
| Final independent review | Owner report received 2026-11-29. Run date not supplied. | Seven-file Issue #15 working-tree candidate before final remediation, on the branch and base named above. | Owner's summary of the independent Claude review and F1–F7 decisions. Reviewer-supplied hashes, launch details and raw diagnostics were unavailable in the remediation. | Baseline safeguards confirmed by the reviewer, as reported by the Owner. Seven documentation and acceptance-record findings are recorded below. The review precedes the final remediation edits. |
| Final remediation documentation checks | 2026-11-29 | Repository root, seven-file Issue #15 working tree after the F1–F7 edits. | Python static comparison against `git show v2.1.0:AGENTS.md`, local link and content checks, `git diff --no-ext-diff --no-textconv --check`, and `sha256sum` of the seven files. | 219 clause destinations and 37 adapted lines across 10 documented adaptation entries matched. All 317 local links resolved. G01–G06, scope, published changelog, and the two pending acceptance states passed static checks. The handoff identifies the checked snapshot by file hash. Operational verification remains pending. |

Version output establishes the executable seen by the reporting environment. It supplies
no evidence of instruction availability, configured controls or enforcement. The independent
review also reported an accidental restricted `git -c` invocation with no observed persistent
state change. The exact invocation was not supplied. This is a historical incident report
and supplies no authorization or enforcement result.

The independent follow-up review confirmed the architecture, baseline mapping, Git and
execution boundaries, delegation safeguards, file scope, and release history. The previous
findings list was unavailable to the reviewer, so the review did not independently resolve
each historical finding by ID. The reviewer reported an unauthorized temporary-file write
outside the repository and reported no repository changes. The incident remains reviewer-reported.

| Finding | Owner-approved disposition |
| --- | --- |
| F1 — Acceptance scope | Prepare Owner-operated tracker updates. Keep Issue #16 open as a separate operational pilot. |
| F2 — Interim status | Record separate acceptance states, available observations and outstanding verification. |
| F3 — Release preparation | Keep v3.0.0 Unreleased and update publication-specific wording during release preparation. |
| F4 — Changelog | Record the material changes and migration obligations in Unreleased. |
| F5 — Evidence verification | Allow qualified reuse with traceability and retain independent verification of decisive sources. |
| F6 — Unverified tool behavior | Record the local `web-fetch` evidence gap and keep the operational restriction. |
| F7 — Documentation references | Record OpenAI's verified documentation destinations and the unresolved canonical-host question. |

The current Codex desktop task had the repository's operational instructions available in
its supplied context. A static count at the repository root gave 15,528 bytes and 103 lines
for `AGENTS.md`. The file size is below the documented Codex default of 32 KiB. The actual
loading route, combined instruction chain, effective cap and truncation were not measured.
The Claude review establishes that the candidate instructions were available for document
inspection. A fresh-session loading diagnostic, effective instruction mode and budget, and
the availability of all mandatory clauses in that runtime were not supplied. The version
observations above are specific to their reporting environments.

The applicable `AGENTS.md` requirements govern agent behavior and are mandatory. Technical
controls are assessed separately by path under [core §13](governance-core.md#13-enforcement-layers).

| Path | Policy and expected behavior | Available control assessment | Observed enforcement and limits |
| --- | --- | --- | --- |
| Codex desktop implementation shell | Restrict writes to authorized paths and preserve protected metadata, settings and credentials. Deny prohibited Git and execution operations. | The current session declared workspace-write, restricted network access and read-only protection for Git metadata and designated control paths. OpenAI documents separate scope for command rules, sandbox and approval controls. | Declared permissions and successful scoped edits are observations for this session. Required denials, credential isolation, the effective configuration and coverage on other surfaces are unverified. |
| Claude review and delegation | Review read-only. Verify instruction availability and permissions for each separately authorized child path. | Anthropic documents permission rules, hooks and Bash sandboxing. The earlier reviewer reported an out-of-root write. `web-fetch` has separately documented behavior. | The reported write is negative historical evidence, with no verified control coverage for the current candidate. Effective `web-fetch` instruction loading and safeguards remain unverified. Keep that path unused. |
| Tracker, other integrations, repository host and CI | Preserve read-only tracker scope and verify required denials, approval gates, credential isolation and host protections for each applicable path. | The Issue #16 pilot describes proposed isolation and checks. The Issue #15 and #16 reads succeeded through the tracker connector in this task. | Successful reads establish read access. Write denials, rulesets, bypass permissions, CI behavior and control coverage across integrations remain unverified. |

Record the actual surface, start directory, effective settings and results using the
[verification procedure](ai-tool-governance.md#verify-before-use). Resolve gaps in mandatory
safeguards before relying on an affected operational path.
