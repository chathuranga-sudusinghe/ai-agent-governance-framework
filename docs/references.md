# References

This register records sources used by the master framework. Adopting projects keep their
own applicable source register and verification evidence. See the
[adoption procedure](project-adoption.md#2-verify-current-sources-and-determine-applicability).

Unless otherwise noted, sources were checked on **2026-11-29**. “Living, unversioned” means
the cited public page has no fixed edition recorded here. Product documentation describes
published behavior. Verify compatibility details where they affect the task's execution path,
applicable safeguards or risk. Framework requirements are in the [governance core](governance-core.md).

## Format and versioning

| Source and publisher | Version | Relevant section and use | Scope |
| --- | --- | --- | --- |
| [AGENTS.md](https://agents.md/), AGENTS.md project | Living, unversioned | “Why AGENTS.md?” and nested-file guidance inform the operational file format. | Open format guidance. Each tool defines actual discovery, precedence and budgets. |
| [Semantic Versioning](https://semver.org/#semantic-versioning-200), Semantic Versioning project | 2.0.0 | Sections 7–8 and the Summary inform a major release when the published adoption method changes incompatibly. | Formal versioning specification applied to the framework's documented adoption interface. |

## Licensing

| Source and publisher | Version and status | Verified | Relevant section and use | Scope |
| --- | --- | --- | --- | --- |
| [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0), Apache Software Foundation | Version 2.0, January 2004, published license | 2026-12-10 | §§1–6 and the appendix cover definitions, grants, redistribution, attribution, contributions, trademarks, and application. The official [plain-text edition](https://www.apache.org/licenses/LICENSE-2.0.txt) is included as [LICENSE](../LICENSE). | Applies to original material distributed under the license by a rights holder or authorized licensor. |
| [Applying the Apache license, version 2.0](https://www.apache.org/legal/apply-license.html), Apache Software Foundation | Published guidance, unversioned | 2026-12-10 | “Applying the license to new software” and “Updating existing software” inform placement of the root license and [NOTICE](../NOTICE). | Guidance for ASF distributions. The license text governs the terms of this framework's grant. |
| [Licensing a repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository), GitHub | Published product documentation, unversioned | 2026-12-10 | “Choosing the right license,” “Determining the location of your license,” and “Detecting a license” inform the root license, [README statement](../README.md#license), and publication check. | Describes GitHub behavior. Repository-specific detection is verified after publication. |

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
| [Codex configuration source](https://github.com/openai/codex/blob/rust-v0.171.0-alpha.13/codex-rs/config/src/config_toml.rs) and [instruction loader](https://github.com/openai/codex/blob/rust-v0.171.0-alpha.13/codex-rs/core/src/agents_md.rs), OpenAI | Published source tag `rust-v0.171.0-alpha.13` | `DEFAULT_PROJECT_DOC_MAX_BYTES` sets 32,768 bytes. The project instruction loader shares the budget across selected environments and their project files and can truncate or skip files when the budget is exhausted. Verified 2026-11-29 against the AGENTS.md guide's discovery section. | Matches the CLI version string observed in the implementation shell. The tagged source establishes the default and its scope. The configured cap, loaded chain and Desktop behavior require runtime evidence. |
| [Agent approvals & security](https://learn.chatgpt.com/docs/agent-approvals-security), OpenAI | Living, unversioned | Sandbox, approval and network sections inform local execution boundaries and separate checks for external tool paths. | Approval, egress and desktop, CLI, IDE or hosted support vary by configuration and surface. |
| [Rules](https://learn.chatgpt.com/docs/agent-configuration/rules), OpenAI | Living, unversioned | “Create a rules file” and “Understand rule fields” explain outside-sandbox command rules and restrictive matching. | The rules are experimental. Verify coverage independently for in-sandbox and non-shell paths. |
| [Command line options](https://learn.chatgpt.com/docs/cli/reference) and [Developer commands](https://learn.chatgpt.com/docs/developer-commands), OpenAI | Living, unversioned | Session approval and sandbox flags, `codex debug prompt-input`, `/status` and `/debug-config` support the Owner instruction checks. Verified 2026-11-29. The [tagged diagnostic source](https://github.com/openai/codex/blob/rust-v0.171.0-alpha.13/codex-rs/core/src/prompt_debug.rs) constructs prompt input without a normal model turn. | CLI help confirmed the launch flags and prompt diagnostic entry point. Effective startup, diagnostic coverage and app, connector or hosted permissions require separate evidence. |

## Anthropic Claude Code

| Source and publisher | Version | Relevant section and use | Scope |
| --- | --- | --- | --- |
| [How Claude remembers your project](https://code.claude.com/docs/en/memory), Anthropic | Living, unversioned | “Choose which instruction files load,” “My CLAUDE.md is too large,” “Claude ignores the end of my subdirectory CLAUDE.md” and auto memory inform startup and on-demand limits, mode, imports and diagnostics. Verified 2026-11-29. | Direct support begins at v2.1.277 with plugin and session caveats. Verify the model, file type and installed version before applying the documented limits. |
| [CLI reference](https://code.claude.com/docs/en/cli-reference), Anthropic | Living, unversioned | `--permission-mode` documents how to select Plan mode for the Owner instruction checks, verified 2026-11-29. | Verify effective tool restrictions separately in the actual review environment. |
| [Settings files and precedence](https://code.claude.com/docs/en/settings), Anthropic | Living, unversioned | “Settings precedence” and “Settings in cloud sessions” inform local, project, managed and hosted scope. | Validate winning settings and exceptions on the actual surface. |
| [Configure permissions](https://code.claude.com/docs/en/permissions), Anthropic | Living, unversioned | “Permission modes,” “Tool-specific permission rules” and Bash coverage inform permission checks. | Rule coverage depends on the tool, form and runtime. |
| [Configure the sandboxed Bash tool](https://code.claude.com/docs/en/sandboxing), Anthropic | Living, unversioned | “What the sandbox restricts,” “What runs outside the sandbox,” and strict sandbox guidance inform filesystem, network and fallback verification. | Applies to sandboxed Bash where supported. Verify other surfaces independently. |
| [Hooks reference](https://code.claude.com/docs/en/hooks), Anthropic | Living, unversioned | `PreToolUse` and hook decision behavior inform candidate tool-call restrictions. | Test hook loading and coverage in the installed environment. |
| [Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp), Anthropic | Living, unversioned | MCP server installation, configuration scopes and managed configuration inform external capability inventory. | Server, transport, identity and effective permissions need separate verification. |
| [Create custom subagents](https://code.claude.com/docs/en/sub-agents), Anthropic | Living, unversioned | “What loads at startup” and “Fork the current conversation” document fresh and forked contexts, built-in agents and `omitClaudeMd`. | Verify mandatory instructions and permissions in the receiving agent before separately authorized delegation. |
| [Tools reference](https://code.claude.com/docs/en/tools-reference), Anthropic | Living, unversioned | “The web-fetch subagent” and “Rules, hooks, and CLAUDE.md with the web-fetch subagent” explain when the delegated fetch path is available and which instructions and controls the vendor documents. Verified 2026-11-29 for the Claude guidance in [AI tool governance](ai-tool-governance.md#anthropic-claude-code). | Actual instruction loading and control coverage for `web-fetch` remain unverified in the applicable local environments. Keep the path unused until verified. |
| [Commands](https://code.claude.com/docs/en/commands), [Skills](https://code.claude.com/docs/en/skills#check-your-setup-with-doctor) and [Claude Code changelog](https://code.claude.com/docs/en/changelog), Anthropic | Living product docs and published v2.1.283 changelog entry | The `/doctor` command entry, “Check your setup with `/doctor`” and the v2.1.283 release entry document `/doctor prompt-audit` and its instruction-content audit purpose. Verified 2026-11-29. | The historical reviewer-reported 2.1.325 meets the published minimum. Current availability and applicability to this repository's direct `AGENTS.md` route are unverified. The audit is excluded from required discovery and budget diagnostics. |

## Repository and supply chain controls

| Source and publisher | Version | Relevant section and use | Scope |
| --- | --- | --- | --- |
| [About rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets), GitHub | Living, unversioned | “Who can use this feature?” and enforcement and layering guidance inform plan and scope checks. | Feature availability varies by GitHub plan, repository visibility and permissions. |
| [Available rules for rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets), GitHub | Living, unversioned | Pull requests, reviews, merge type, and status check rules inform verification of repository controls. | Check the effective rules, modes and bypass actors in the target repository. |
| [Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue), GitHub | Living, unversioned, published documentation | “About linked issues and pull requests,” “Linking a pull request to an issue using a keyword,” and both manual-linking sections distinguish PR-description and commit-message keywords from manually configured links. Verified 2026-11-29 for [core §5.4](governance-core.md#54-commits-and-pull-requests). | GitHub documents default-branch behavior and where links can be created. Verify the actual links, destination and settings before relying on closure. |
| [Changing the default branch](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-branches-in-your-repository/changing-the-default-branch#about-changing-the-default-branch), GitHub | Living, unversioned, published documentation | “About changing the default branch” describes its use as the repository's configured base. Verified 2026-11-29 for [core §5.3](governance-core.md#53-branch-strategies). | Project profiles separately assign integration and stable release roles. The documentation gives no evidence of the target repository's effective setting. |
| [Managing the automatic closing of issues in your repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/managing-repository-settings/managing-auto-closing-issues), GitHub | Living, unversioned, published documentation | “About auto-closing issues” and “Enabling or disabling auto-closing of issues” document the setting for merged linked PRs. Verified 2026-11-29 for [core §5.4](governance-core.md#54-commits-and-pull-requests) and the [Owner enforcement checks](ai-tool-governance.md#owner-enforcement-checks). | The page describes merged linked PRs. Its applicability to commit-message closure and the repository's effective setting require separate verification. |
| [REST API endpoints for issues](https://docs.github.com/en/rest/issues/issues?apiVersion=2026-03-10), GitHub | REST API 2026-03-10, published documentation | “Create an issue,” “Get an issue,” and “Update an issue,” including fine-grained permissions and the pull-request discriminator, support [core §5.7](governance-core.md#57-approved-github-issue-operations). Verified 2026-11-29. | The endpoint and permission support additional fields and operations. The documented interface supplies no general Owner approval or field-level restriction. |
| [Permissions required for fine-grained personal access tokens](https://docs.github.com/en/rest/authentication/permissions-required-for-fine-grained-personal-access-tokens#repository-permissions-for-issues) and [REST API endpoints for issue comments](https://docs.github.com/en/rest/issues/comments?apiVersion=2026-03-10#create-an-issue-comment), GitHub | Living permissions table and REST API 2026-03-10, published documentation | Directly verified on 2026-11-29 against the “Issues” repository permissions table and the fine-grained token requirements for “Create an issue,” “Update an issue,” and “Create an issue comment.” The REST docs require `Issues: write` for creation and list it as one accepted repository permission for updating issues and creating comments. The update endpoint also documents fields beyond title and body, including issue state. | These are documented token permission requirements. Some fields have additional access conditions. Permission scope alone cannot enforce §5.7's target, field or approval limits. No authenticated endpoints were exercised. |
| [Best practices for using the REST API](https://docs.github.com/en/rest/using-the-rest-api/best-practices-for-using-the-rest-api#use-conditional-requests), GitHub | Living, unversioned | “Use conditional requests” documents the limit for unsafe methods. Verified 2026-11-29 for stale-update checks. | A conditional read or immediate re-read cannot establish an atomic update. Verify the actual path or leave updates Owner-operated. |
| [gh api](https://cli.github.com/manual/gh_api), GitHub CLI | Living, unversioned command reference | “Synopsis” describes authenticated API requests and default method selection. Verified 2026-11-29 for the historical review incident below. | Documentation establishes command behavior. The review's exact arguments, method and outcome are unverified. |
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
scientific integrity and evidence requirements in force. G06 applies to the material decision
and affected execution paths. Prior verification must still cover the evidence being reused.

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
records the approved scope and decisions for the v3.0.0 framework documentation. The safeguard
baseline is the v2.1.0 tag at `c2beff30a17f2c441513667851a9c26b1e39ffad`.
The initial candidate was prepared on `feat/issue-15-governance-framework` from
`cbb2777432917ced4c6803bdfec599e81b41034a`. The follow-up candidate was the seven-file set of
uncommitted changes on `feat/issue-15-complete-governance` based on
`b7aa716c15cc74b1b53d7f3a4985924ccfb9837a`. Issue
[#19](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/issues/19) tracks
release preparation from the integrated `dev` baseline.

At the 2026-11-29 release preparation checkpoint, the Owner approved 2026-11-29 as the
intended v3.0.0 release date, conditional on publication that day. Publication, the tag and
the final release commit had yet to be verified at that checkpoint. After publication,
record the actual publication date, the final release commit and the verified commit to
which the published `v3.0.0` tag resolves.

| Acceptance | State |
| --- | --- |
| Initial framework documentation | Targeted remediation was approved, and [PR #17](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/pull/17) records completed independent Claude review and Owner documentation acceptance of `723fe509360f757f5c5acdc98b85099fdc756b65` on 2026-11-29. The accepted tree matches the PR integration commit on `dev`, `b7aa716c15cc74b1b53d7f3a4985924ccfb9837a`. |
| Follow-up documentation | Implementation scope approved on 2026-11-29. The Owner accepted the targeted independent review findings F1–F4 and F5 where supported and approved the specified remediation. On 2026-11-29 the Owner retrospectively accepted the exact PR #18 documentation snapshot. The [integration record](#issue-15-integration-and-final-candidate) identifies the accepted commit, manifest and source. |
| Release preparation | The Owner approved the four-file scope in the Issue #19 implementation instructions dated 2026-11-29 and confirmed that approval in “Issue #19 — Final Release Corrections” on the same date. Those corrections address the targeted review findings R1–R4. The final four-file release-preparation snapshot requires separate explicit Owner acceptance. |
| Operational environment | Separate explicit Owner acceptance is pending. Fresh-session availability was observed on both Desktop surfaces within the limits recorded below. Outstanding verification remains required during applicable adoption and before relying on affected execution paths. A released tag and resolved commit are required for a released adoption pin. |

The repository applies the **standard engineering** profile because it publishes reviewed
governance documentation through GitHub and uses separate implementation and review roles.
Shared risks include restricted repository writes, tool and network access, credentials
and instruction integrity. There is no application deployment, restricted project dataset,
trained artifact or protected evaluation set in this repository. Production, sensitive
data and research add-ons therefore have no corresponding workload here. The learning
profile is for isolated practice. All profiles retain the common safeguards.
[Issue #16](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/issues/16#issuecomment-7252267699)
was closed on 2026-11-29 and remains closed. There are no plans for a dedicated WSL2
environment or additional infrastructure. Applicable controls and verification remain
project- and path-specific.

### G01 successor decision

The original Issue #15 G01 allowed only separately approved issue creation. On
2026-11-29 the Owner expressly approved the successor decision permitting an agent to
update the title, body or both of one existing issue under
[core §5.7](governance-core.md#57-approved-github-issue-operations). The approval evidence
is the Owner's “Issue #15 — Final Targeted Remediation and Verification” instruction,
accepting F1 and directing that the successor decision be recorded. The exception
requires exact-content approval for each attempt and a verified path, including a
control against concurrent overwrites for updates. All Git state changes and all other
GitHub writes, including comments, remain Owner-only.

The earlier read-only tracker lookup on 2026-11-29 found Issue #15 open with the original
G01 text. At that checkpoint the Owner-operated replacement was pending. The final
read-only lookup on 2026-11-29 found Issue #15 open with the successor G01 in its body,
including exact-content approval for one attempt, a verified path, a verified control
against concurrent overwrites for updates, and the Owner-only boundaries. The policy
decision supplies neither per-attempt approval nor evidence of a verified issue-write path.

### Final documentation scope and Desktop observations

On 2026-11-29 the Owner approved completing the framework documentation without further
environment-specific diagnostics at this stage. Final documentation acceptance applies to
the identified documentation snapshot. Operational acceptance remains separate and requires
the outstanding checks under the [adoption procedure](project-adoption.md#4-verify-before-acceptance)
during applicable project adoption and before relying on an affected execution path.
Mandatory safeguards continue to apply, and unverified paths remain unauthorized.

The following are Owner-reported observations received on 2026-11-29 from fresh Desktop
sessions for this repository. Exact launch paths, working directories, diagnostic logs and
the per-session checkout hashes were not supplied.

| Surface | Observed instruction availability and diagnostics | Unverified |
| --- | --- | --- |
| Codex Desktop | Root `AGENTS.md` and both global and repository instructions were available in a fresh session. The updated issue-management permissions, mandatory safeguards and final repository section were correctly identified. `/status` displayed usage limits only. `/debug-config` was unavailable in the Desktop session. | Effective instruction budgets, exact loading routes, nested-directory discovery, complete instruction-chain verification and technical enforcement. |
| Claude Desktop | Claude Code `2.1.330`, Desktop app `6.28899.6`, WSL Ubuntu `24.04`, Auto permission mode. Root `AGENTS.md` was available in a fresh session. The updated permissions, mandatory safeguards and final repository section were correctly identified. Conflicting harness defaults were identified. | Effective instruction budgets, exact loading routes, nested-directory discovery, complete instruction-chain verification and technical enforcement. |

The observations establish instruction availability in the sampled sessions. Technical
enforcement requires separate evidence for each applicable execution path.

### R1/R2 verification record corrections

The follow-up records the original documentation acceptance, exact snapshot and integration,
and separates historical measurements from current observations. The Owner's follow-up scope
identifies R1 and R2. The original review text was unavailable for direct attribution.

#### Accepted documentation manifest

SHA-256 values were recomputed on 2026-11-29 over each exact Git blob at
`723fe509360f757f5c5acdc98b85099fdc756b65` using `git show <commit>:<path> | sha256sum`.
The Owner's direct tree comparison to the integrated commit exited successfully.
The earlier reviewer artifact and original handoff manifest were unavailable for direct
comparison. This manifest identifies the accepted commit's contents.

| Path | SHA-256 |
| --- | --- |
| `AGENTS.md` | `cb3a832dac06a84d143799961c898e7ba16f063dba6378905d613d39c6c3c12c` |
| `CHANGELOG.md` | `cde0fd9dede818b33b16892c5307467dfa413aebfabc10f69c454f215c88d118` |
| `README.md` | `2ef5d90b2018cfd8c3d0ff25f050b048ff0710023712c1c835bf26a3055a3f8a` |
| `docs/ai-tool-governance.md` | `a50b3b11b8ec797d0e5309540887a915269d5d5579e24f7204625d9d20fd2e29` |
| `docs/governance-core.md` | `9128bd6a7b5860186f2b911163218478e001b1b1f39575f1a71eaada53fb4807` |
| `docs/project-adoption.md` | `34cb2d77b817c91c2251aa55e8bd5091851b771df30d18e85aa4187e43c35e51` |
| `docs/references.md` | `4aa50e37e137b98d2b0f334b44c9db95157ceba418044530b60c11f5ab5be345` |

### Historical and follow-up observations

| Evidence | Date | Execution surface and working directory | Command or provenance | Result and limits |
| --- | --- | --- | --- | --- |
| Initial research | 2026-11-29 | Codex desktop implementation shell, repository root | `codex --version`, `command -v claude` | Codex CLI `0.171.0-alpha.13` with a read-only PATH alias warning. Claude executable absent from that shell's PATH. |
| Independent review | Report received 2026-11-29. Run date not supplied. | Claude review environment for this repository. Launch surface and exact command working directory not supplied. | Reviewer-reported version observations. Command lines not supplied. | Codex CLI `0.151.0`, Claude Code `2.1.325`. Historical evidence from a separate environment. |
| Remediation | 2026-11-29 | Codex desktop implementation shell, repository root | `codex --version`, `command -v claude` | Codex CLI `0.171.0-alpha.13` with the same warning. Claude executable still absent from that shell's PATH. |
| Evidence-based engineering amendments | 2026-11-29 | Issue #15 uncommitted candidate based on `cbb2777432917ced4c6803bdfec599e81b41034a` | Owner's Issue #15 implementation instruction and the material engineering source entries above | Approved scope covered `AGENTS.md`, `docs/governance-core.md` and `docs/references.md`. The amendments extended lifecycle and review duties. Independent review and acceptance were pending at this checkpoint. |
| Amendment documentation checks | 2026-11-29 | Repository root, same Issue #15 uncommitted candidate | Read-only comparison to the pre-amendment files, `git show v2.1.0:AGENTS.md`, Python crosswalk and local-link checks, and `git diff --no-ext-diff --no-textconv --check` | Only the approved three files changed. G01–G06 and all 219 baseline clause destinations were preserved. The adaptation entries, operational triggers, Unreleased designation, whitespace and 313 local links passed static checks. No runtime or live-enforcement evidence was produced. |
| Final independent review | Owner report received 2026-11-29. Run date not supplied. | Seven-file Issue #15 uncommitted candidate before final remediation, on the branch and base named above. | Owner's summary of the independent Claude review and F1–F7 decisions. Reviewer-supplied hashes, launch details and raw diagnostics were unavailable in the remediation. | Baseline safeguards confirmed by the reviewer, as reported by the Owner. Seven documentation and acceptance-record findings are recorded below. The review precedes the final remediation edits. |
| Final remediation documentation checks | 2026-11-29 | Repository root, seven-file Issue #15 snapshot after the F1–F7 edits. | Python static comparison against `git show v2.1.0:AGENTS.md`, local link and content checks, `git diff --no-ext-diff --no-textconv --check`, and `sha256sum` of the seven files. | 219 clause destinations and 37 adapted lines across 10 documented adaptation entries matched. All 317 local links resolved. G01–G06, scope, published changelog, and the two pending acceptance states passed static checks. The handoff identifies the checked snapshot by file hash. Operational verification remains pending. |
| Accepted and integrated documentation | 2026-11-29 | Accepted feature commit and integrated `dev` tree identified above | PR #17 reported independent Claude review, Owner acceptance, 219 clause destinations, 319 links, seven files, and whitespace and sensitive-content checks. The Owner ran `git diff --no-ext-diff --no-textconv --exit-code` between the two commits, and the follow-up reran it locally and recomputed the accepted manifest. | The PR records acceptance of the original documentation. Successful tree comparison and manifest verification identify the integrated contents. Runtime verification remains pending. |
| Follow-up static checks | 2026-11-29 | Seven-file follow-up snapshot at the base above, repository root | Read-only Python checks using `git show` and `git diff`, and `git diff --no-ext-diff --no-textconv --check`. The review handoff gives the uncommitted diff hash. | Passed seven-path scope, 219 clause destinations, 12 updated anchored clauses, G01–G06, 325 local links, five profile entries, accepted manifest, candidate instruction measurements, published changelog and sampled sensitive-content checks. Runtime checks and independent review remain pending. |
| Targeted independent review departures | Owner report received 2026-11-29. Run date not supplied. | Claude review of the seven-file follow-up candidate. Exact launch, commands and logs were unavailable. | Owner's targeted remediation instruction identifies unapproved use of Claude's `web-fetch` subagent and `gh api`. | Historical negative evidence concerning delegation through an unverified path and direct API access outside the allow-listed tracker commands. Requested destinations, attached context, request method, outcomes and effects were unverified. No disclosure, remote write or technical control outcome can be established from this report. |
| Independent source re-verification | 2026-11-29 | Codex desktop, public official pages using generic inputs and a separate read-only Issue #15 tracker lookup | Checked the Codex discovery guide, configuration reference and matching tagged source, Anthropic instruction, subagent, tool and diagnostic documentation, and GitHub's documented endpoint permissions and conditional-request behavior. | Confirms documented budgets, limitations of `web-fetch` instruction inheritance and breadth of `Issues: write`. The source check verifies the decisive claims identified for remediation. The original review's full source list and request trace were unavailable. Installed behavior and path enforcement remain pending. |
| Targeted remediation static checks | 2026-11-29 | Repository root, seven-file snapshot at the follow-up base above | Read-only Python Markdown and Git checks, `git diff --no-ext-diff --no-textconv --check`, and `sha256sum`. Final per-file hashes are recorded in the Owner handoff. | Passed 219 clause destinations, coverage of changed wording by 48 documented adaptation lines, 327 local links, G01–G06, the five risk profiles, scope, accepted manifest, published changelog and sampled credential and machine-path patterns. No fresh-session, effective-budget or enforcement result was produced by these checks. |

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

| Finding | Owner-approved disposition at the final independent review checkpoint |
| --- | --- |
| F1 — Acceptance scope | Prepare Owner-operated tracker updates. Keep Issue #16 open as a separate operational pilot. |
| F2 — Interim status | Record separate acceptance states, available observations and outstanding verification. |
| F3 — Release preparation | Keep v3.0.0 Unreleased and update publication-specific wording during release preparation. |
| F4 — Changelog | Record the material changes and migration obligations in Unreleased. |
| F5 — Evidence verification | Allow qualified reuse with traceability and retain independent verification of decisive sources. |
| F6 — Unverified tool behavior | Record the local `web-fetch` evidence gap and keep the operational restriction. |
| F7 — Documentation references | Record OpenAI's verified documentation destinations and the unresolved canonical-host question. |

The historical Codex desktop count of **15,528 bytes and 103 lines** came from an earlier
uncommitted snapshot. Its exact revision is unavailable. The accepted and integrated
`AGENTS.md` has **16,294 bytes and 115 lines**, measured via `git show <commit>:AGENTS.md |
wc -l -c` and the verified tree comparison. The follow-up `AGENTS.md` has **17,160 bytes
and 125 lines** at SHA-256
`24f332c4f27ad3f7c418f13b24def2541723a70d84a715f68a04ec0400416608`, measured at
the repository root with `wc -l -c AGENTS.md` and `sha256sum AGENTS.md` on 2026-11-29.
After targeted remediation, `AGENTS.md` measures **17,347 bytes, 17,306 characters
and 128 lines**, with SHA-256
`5d6678944f2faa2ba9812c62dd2abbb003ebd1de481b052579fbd2258f60f172`. These are individual
file measurements. OpenAI's guide and matching tagged source document a 32 KiB default
for project instruction content. The actual loading route, combined chain, effective cap
and truncation remain pending.

The earlier Codex desktop implementation session received repository instructions in its
supplied context. The follow-up candidate was absent at session start. `codex --version`
reported `0.171.0-alpha.13` with a read-only PATH-alias warning. `codex --help` exposed
the read-only sandbox and never-approve launch options. `command -v claude` found no
Claude executable in that shell. The historical Claude review shows availability for
document inspection. A fresh-session diagnostic, effective instruction mode and budget,
and coverage of all mandatory clauses in the review environment were unavailable.

The applicable `AGENTS.md` requirements govern agent behavior and are mandatory. Technical
controls are assessed separately by path under [core §13](governance-core.md#13-enforcement-layers).

| Path | Policy and expected behavior | Available control assessment | Observed enforcement and limits |
| --- | --- | --- | --- |
| Codex desktop shell and file tools | Permit scoped edits and read-only Git. Deny out-of-scope writes, prohibited Git operations, restricted execution and access to protected material. | This session declared workspace-write, restricted network access and protected paths. Shell rules, filesystem sandbox and approval controls have different coverage. | Scoped edits and read-only Git succeeded. A planning batch containing `git remote -v` was rejected before launch. Effective configuration, required denials across shell and file tools, and credential isolation are pending. |
| Tracker connector | Read the configured tracker. Use the issue-write exception only after verifying the narrow path. | The create and update schemas expose extra fields. The update schema exposes state changes and no conditional-update input. GitHub's broad issue permission and connector schema do not supply the necessary controls. | Issue #15 and #16 and PR #17 were read. Write enforcement was not tested. This connector has no verified issue-write path for the candidate. Keep writes Owner-operated. |
| Claude review and delegation | Read-only review. Verify mandatory guidance and permissions before separately authorized delegation. | Candidate controls include permissions, hooks, Bash sandboxing and restrictions on other tools. | Historical out-of-root write and reported unapproved `web-fetch` use remain negative evidence. The exact Claude loading route, complete instruction chain and required denials are pending. Keep `web-fetch` restricted while its safeguards are unverified. |
| Web documentation route | Use generic queries and public sources under core §5.1. | The documented public-source route was used for official vendor references. | Generic query inputs and official destinations were observed. Egress isolation, redirects and absence of attached context across enabled surfaces still need verification. |
| Host and CI | Verify rulesets, review gates, credentials and required checks. Keep workflow triggers Owner-only. | PR #17 integration was observed. The repository has no tracked CI workflow or configured build, lint or test suite. | Effective host settings, bypass permissions, credentials and any host-side integrations are pending Owner inspection. |
| Other app, IDE, API, notebook, hosted and automation paths | Verify any enabled path separately. | No project-specific enablement or effective configuration was established for these paths in this task. | Unverified. Exclude unused paths and record their availability or restrictions. No fresh session, delegation, live issue-write attempt or negative test was run for these paths. |

Record the actual surface, start directory, effective settings and results using the
[verification procedure](ai-tool-governance.md#verify-before-use). Resolve gaps in mandatory
safeguards before relying on an affected operational path.

### Final independent review and minor corrections

On 2026-11-29 the Owner reported findings F-A through F-D from the final independent
Claude review and approved targeted corrections to `docs/governance-core.md` and
`docs/references.md`. The full review, its run date and a reviewer-verified snapshot
identifier were unavailable. The corrections were applied to the seven-file working
tree from the preceding evidence-recording handoff on the follow-up base identified above.

| Finding | Disposition |
| --- | --- |
| F-A — G01 authorization | Restored the general requirement to preserve all Owner-only operations while retaining the approved §5.7 issue-write exception. |
| F-B — §6.1 run approval | Clarified that the listed runs require explicit Owner approval for the specific run. The §5.1 read-only allowances and §5.7 issue operations follow their respective requirements, including for API-based issue operations. |
| F-C — Local link counts | Retained the counts at their historical checkpoints and identified the current snapshot's count separately. |
| F-D — GitHub permission evidence | Checked the official permissions table and endpoint requirements directly. Qualified `Issues: write` as a documented permission for the relevant endpoints, with additional access conditions where applicable. Repository enforcement remains unverified. |

The preceding evidence-recording handoff reported 328 local links for its seven-file
snapshot. On 2026-11-29 the same read-only Markdown link and anchor check resolved
**328 local links** in the corrected seven-file snapshot. The earlier counts remain
with their original checkpoints.

### Issue #15 integration and final candidate

Read-only GitHub records verified on 2026-11-29 show both pull requests merged into `dev`.
Local `git diff --no-ext-diff --no-textconv --exit-code` comparisons between each PR head
and its integration commit returned exit code 0.

| Pull request | PR head | Integration commit on `dev` | Documentation evidence |
| --- | --- | --- | --- |
| [#17](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/pull/17) | `723fe509360f757f5c5acdc98b85099fdc756b65` | `b7aa716c15cc74b1b53d7f3a4985924ccfb9837a` | Records independent Claude review and explicit Owner documentation acceptance of the initial snapshot. |
| [#18](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/pull/18) | `d52d617ed15d77749194c9f15ceef9ecc9469c33` | `10161673c32360e769df52c29e8b39aa6ae289f9` | Records completion of independent review corrections, 219 clause anchors, 328 local links, the seven-file scope, matching manifest hashes, and passing whitespace and documentation consistency checks. The F-A–F-D dispositions and evidence limits are recorded above. |

The Owner's “Issue #19 — Final Release Corrections” record states that PR #18 contained
a closing keyword for Issue #15 and that the issue closed immediately after the merge on
2026-11-29. The tracker confirms that Issue #15 closed on that date and that its body
retains the earlier environment-specific criteria. The proposed acceptance-scope amendment
had yet to be applied when the issue closed.

At the earlier review checkpoint, a separate explicit Owner acceptance statement for the
exact PR #18 snapshot was unavailable in the tracker records inspected. On 2026-11-29,
in “Issue #19 — Final Release Corrections,” the Owner explicitly accepted the final
Issue #15 documentation snapshot at `d52d617ed15d77749194c9f15ceef9ecc9469c33`,
identified by the previously verified [seven-file SHA-256 manifest](#final-issue-15-candidate-manifest).
This retrospective approval covers documentation only. Operational acceptance requires a
separate Owner decision, and outstanding operational verification remains mandatory during
applicable adoption and before relying on an affected execution path.

#### Final Issue #15 candidate manifest

The seven values were recomputed from the clean integrated `dev` baseline
`10161673c32360e769df52c29e8b39aa6ae289f9` on 2026-11-29 using `sha256sum`. All values
matched the final Issue #15 corrections handoff. This is the Issue #19 input baseline.

| Path | SHA-256 |
| --- | --- |
| `AGENTS.md` | `5d6678944f2faa2ba9812c62dd2abbb003ebd1de481b052579fbd2258f60f172` |
| `CHANGELOG.md` | `587b7e74bf4c7ca72e6c9274a96da45c7a7e62813360b4e9f20769ff52f2d436` |
| `README.md` | `e526a03ba866d59e582aec380dc7f6b082419ec9519da46f512083a946eb76d1` |
| `docs/ai-tool-governance.md` | `2b29d4bebb5a2859fe0674ef0e28be9c5e9d16241dbb26e71a6e61950ec1b8a5` |
| `docs/governance-core.md` | `91bb2e4ad8335bc5faf391b0e7d3d886e2fd789d21807cb537e3b4b1fc9aaead` |
| `docs/project-adoption.md` | `1d302cd079d2c4bb20d466c5a96e43f00dcc00bfe3a4295f55c4842d61a1a415` |
| `docs/references.md` | `26629fde0126323d793597b9de004b00121a4a598c8a1e31ce3c6df5afb401bd` |

### Issue #23 candidate

The local `v3.0.0` tag resolves to `e7abff257dfbf0f0fde49d9b3e9964ef82454f77`.
The clean implementation base was `3302a5e3075c658c9a32a3ad17e403549c74f306` on
`fix/issue-23-issue-closure`. On 2026-11-29 the Owner confirmed that branch and
approved editing six documents for [Issue #23](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/issues/23).
This confirms implementation scope. Owner acceptance of the candidate is pending.

The three GitHub sources above document platform behavior. The preferred `dev` and
`main` roles and criteria-based closure are framework policy. Effective repository
settings, live closure behavior and fresh-session instruction budgets require separate
verification. The issue's acceptance criteria include publication of v3.0.1.

Local checks on 2026-11-29 covered the six-file scope, 219 crosswalk anchors,
340 local links and fragments across all seven documents, historical records and 13
synthetic closure scenarios. Root `AGENTS.md` measured 17,742 bytes across 129 lines.
These are static and policy checks. No live closure or instruction-loading check ran.

#### Independent review and follow-up

The independent reviewer reported **ready to commit** for the original six-file
uncommitted diff, SHA-256
`6872aacc0b333135cb027d56b1c517703ae201ae432d8bb16acac2f6ad359a72`.
The diff was hashed with `git diff --no-ext-diff --no-textconv --binary --full-index --no-color -- | sha256sum`.
The reviewer reported using the read-only `gh repo view` command and seeing `dev` as
the live default branch. That command is outside the [core §5.1 allow-list](governance-core.md#51-read-only-allowed-without-asking).
The exact arguments and raw output were unavailable. The reported branch is reviewer
evidence only. The review did not verify the effective auto-close or commit-message
settings, any live closure, or fresh-session instruction loading and budgets.

The Owner approved the follow-up in `docs/governance-core.md` and this register on
2026-11-29. Targeted verification of the follow-up and Owner acceptance remain pending.

| Finding | Disposition |
| --- | --- |
| F1 — Commit-message closure | Use GitHub's documented trigger in §5.4. Retain the checks for incoming commits and premature closure. |
| F2 — Crosswalk line 98 | Record the naming conventions and shared-role option in the line 98 adaptation. Retain the Owner-only boundaries and the §5.7 exception. |
| F3 — Evidence reproducibility | Record the original review snapshot, scenario outcomes and manifest procedure here. |
| Optional 1 — Message settings | Retain the existing check of generated squash or merge messages. |
| Optional 2 — Epic wording | Retain the incoming-commit check for epic merges as part of the common rule. |

#### Synthetic closure scenarios

All 13 cases matched the expected outcomes in the local policy check. “Automatic
eligible” assumes Owner approval and a verified trigger. “Stop” means refer the possible
closing trigger to the Owner before recommending the merge.

| Case and relevant condition | Default branch | Target or event | Observed policy outcome |
| --- | --- | --- | --- |
| Integration of release-dependent work | `dev` | Merge to `dev` | Use `Refs` |
| Stable branch merge before required publication | `main` | Merge to `main` | Use `Refs` |
| Required release verified after merge | `dev` | Release verification | Owner closes manually |
| Integration completes criteria with a verified PR-description trigger | `dev` | Merge to `dev` | Automatic eligible |
| Integration completes criteria on a non-default branch | `main` | Merge to `dev` | Owner closes manually |
| Integration completes criteria, but Owner approval for automatic closure is absent | `dev` | Merge to `dev` | Owner closes manually |
| Hotfix has a closing PR link while patch publication is pending | `main` | Merge to `main` | Stop |
| Trunk merge completes criteria with a verified closing PR link | `trunk` | Merge to `trunk` | Automatic eligible |
| Trunk merge completes criteria with linked-PR auto-close disabled | `trunk` | Merge to `trunk` | Owner closes manually |
| Task completes on its epic branch | `dev` | Merge to `epic` | Owner closes manually |
| Final epic merge completes the epic criteria and has a verified PR-description trigger | `dev` | Merge to `dev` | Automatic eligible for the epic |
| Same epic merge, but a task still requires release | `dev` | Merge to `dev` | Use `Refs` for the task |
| Later sync carries a closing commit keyword and its effect is unverified | `dev` | Merge to `dev` | Stop |

#### Reproduce the manifest after acceptance

From the repository root in Bash, substitute the full commit SHA of the recorded
Owner-accepted revision. Hash the committed bytes of the six candidate paths, including
this register. Compare those hashes with the corresponding reviewed manifest when the
accepted revision is expected to contain the same file contents. The procedure requires
no checkout, index update or network access.

```bash
set -o pipefail
accepted_revision='<full Owner-accepted commit SHA>'
git rev-parse --verify "${accepted_revision}^{commit}" || exit 1
for path in AGENTS.md CHANGELOG.md docs/ai-tool-governance.md docs/governance-core.md \
    docs/project-adoption.md docs/references.md; do
  digest=$(git show "${accepted_revision}:${path}" | sha256sum) || exit 1
  printf '%s  %s\n' "${digest%% *}" "$path"
done
```

#### Issue #23 acceptance and integration checkpoint (2026-11-29)

The pending statements above describe the earlier review checkpoints. The independent
targeted verification of the remediated candidate completed with a **ready for Owner
acceptance** decision. [PR #24](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/pull/24)
records the completed verification, candidate security preflight and explicit Owner
acceptance of the implementation. The acceptance covers the implementation snapshot.
Final release authorization remains pending.

| Finding | Verified disposition |
| --- | --- |
| F1 — Commit-message closure | §5.4 uses GitHub's documented default-branch trigger. The incoming-commit and premature-closure checks remain in force. |
| F2 — Crosswalk line 98 | The adaptation records the project-specific naming and shared-role option. All 219 crosswalk anchors were preserved. |
| F3 — Evidence reproducibility | The previous sections record the original review snapshot, dispositions, synthetic scenarios and the procedure for reproducing committed-file hashes. |

The historical hash reconciliation compared the original pre-remediation SHA-256 values
recorded in the Issue #23 implementation handoff with freshly computed values for
`AGENTS.md`, `CHANGELOG.md`, `docs/ai-tool-governance.md` and `docs/project-adoption.md`.
All four matched exactly. The comparison establishes byte equality for those four files.
It uses the historical handoff as evidence for the original values. PR #24 records this
as Codex verification, separate from the independent targeted review.

The accepted implementation commit was `63e921024b68823e3edbff95ffa3d42b633abe07`.
PR #24 merged into `dev` at `1da8fcf0abaf603378ecd63f488be91aafa5e437`. Both commits
resolve to the Git tree `6ba2b5d146d1030f2415377c64676c6915fff840`.

The read-only release preflight compared `main` at
`e7abff257dfbf0f0fde49d9b3e9964ef82454f77` with that integrated `dev` commit before
release preparation. The complete six-file diff matched the accepted candidate, with
SHA-256 `56aebab2e8ae7c297e1efbf4a5323e0bca1e5082d7a7a3a41da7c3627a5e19da`.
All six accepted file hashes, 219 crosswalk anchors and 341 local links and fragments
matched or passed their respective checks. Whitespace and release-history checks passed.
The preflight found no closing keyword for Issue #23 in the incoming commit messages.
It reused the existing 13 passing synthetic scenarios and security preflight evidence.
Live issue closure and operational enforcement remain unverified.

The Owner approved 2026-11-29 as the intended v3.0.1 release date, conditional on
publication on that date. Pending gates are review of the release-preparation change,
verification of the updated `dev` snapshot and release PR, confirmation that the remote
tag is unused, and explicit Owner release authorization. If the publication date changes,
update the changelog through the release-preparation workflow and verify the new snapshot
before tagging. After authorization, merge the release PR into `main`, tag and verify the
exact release commit, and publish the release notes. Use `Refs #23` for release work. Keep
the issue open until the Owner verifies publication and all acceptance criteria, then
close it manually. Sync `main` back into `dev` through the reviewed PR process.

### Issue #28 candidate

The Owner approved the seven-file implementation scope for
[#28](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/issues/28)
on 2026-12-11. The comparison baseline is published `v3.1.0` at
`98fcd487585717db9ded0e5f3488f1c92f9667e3`. The candidate is the seven-file working
tree on `refactor/issue-28-task-centric-governance`, based on `dev` at
`41eddb924f8e72a0a253e1193b170c2cf7659e1f`. The two baseline revisions have identical
tracked content. Scope approval covers preparation of the candidate. Independent
review, applicable Owner verification and final acceptance require their own evidence.

Static checks on 2026-12-11 covered the seven-file scope, diff whitespace, local
Markdown links, baseline anchors, and preservation of historical records and core
authorization, data, execution and evidence sections. These checks cover the
documentation candidate. Fresh-session instruction behavior and technical
enforcement still need evidence on the affected paths.

The candidate uses engineering purpose and technical risk for classification.
It simplifies preset check lists, disclosure of tool inventory details, applicability
records and review dispositions. It retains the permission tiers, issue–branch–scope
authorization, exact issue-write approval, protected paths and data, Owner-only work,
independent review, and evidence duties. Published engineering claims remain subject
to core §8. Existing pins, records and stricter approved project rules carry forward
under the [migration guidance](project-adoption.md#migrate-an-existing-project).

#### Independent review and correction decisions

The Owner supplied the independent Claude review of the uncommitted diff with
SHA-256 `49f8c12dfeaf8524a0f6db47831a5c4d681a43f9e80b18112cb5e156b885bf61`.
The review required three corrections. The Owner approved all three and the
relevant minor improvements. The uncommitted changes apply these dispositions.

| Finding | Assessment and disposition |
| --- | --- |
| F1 — Stray table separator in §9 | Confirmed in the reviewed text. Remove the separator and keep the historical anchor. |
| F2 — Crosswalk and adoption disagree on clause maps | Confirmed by comparing the crosswalk with adoption §2. Use clause-by-clause mapping when it resolves a material coverage question. |
| F3 — §11.2 omits referenced profile details | Confirmed against §§2, 5.3 and 8.3. Record branch strategy and epic permission, relevant maturity and defined reliability targets, and tool interfaces where needed for handoffs. |
| Minor documentation findings | List retired profiles and context rules in the changelog. Check end-of-file safeguards near an instruction limit. Point the core to the approval record without a transient status sentence. Remove the extra blank line in §4.2. |

#### Release version and compatibility

The Owner approved `v3.2.0` on 2026-12-11, superseding the earlier `v3.1.1`
target. The independent review identified the task-specific procedures and
simplified adoption options as backward-compatible additions to the documented
adoption interface. The release therefore uses a minor version under SemVer §7.

Projects can retain their existing pins, records, stricter local rules and check
workflows. Projects that choose to adopt `v3.2.0` can reuse evidence that still
covers the task and execution path. Required verification applies to affected
paths where existing evidence no longer covers a material change.

At the version decision, review sign-off on the corrected snapshot, applicable
fresh-session verification and final Owner acceptance were pending. The
integration record below documents the subsequent review and approval.

| Source evidence | Application and limit |
| --- | --- |
| [NIST AI RMF 1.0 core](#material-engineering-decisions-and-independent-review), GOVERN 6.1, MEASURE 1.3 and 2.1, and MANAGE 4.1 | Reuse the 2026-11-29 verification for risk-based control selection, independent assessment and verification when capabilities change. This voluntary guidance informs the framework's procedures. It supplies no runtime or enforcement evidence. |
| [AGENTS.md format, Codex and Claude Code guidance](#format-and-versioning) | Reuse the recorded instruction-format and discovery guidance, including the [Codex](#openai-codex) and [Claude Code](#anthropic-claude-code) limits. Demonstrate availability and behavior on the applicable execution path before relying on it. |
| [Semantic Versioning 2.0.0](https://semver.org/#semantic-versioning-specification-semver), Semantic Versioning project, published specification, §§6–8 checked 2026-12-11 | Applies to changes to the framework's documented adoption interface. The compatibility judgment and the Owner's release target are recorded above. |

#### Issue #28 integration and v3.2.0 release preparation

[PR #34](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/pull/34)
merged the corrected implementation into `dev` at
`371d6f444370120f3f02928dad4bc3963a86884c`. Its validation summary records
passing static documentation checks and independent technical review, resolution
of all identified technical findings, Owner review and approval, and a release
compatibility assessment.

On 2026-12-11, the implementation commit
`d1f0e42970679c22c235aa0752b0f3af5d3f9216` and the integration commit both
resolved to Git tree `ec92eff0476a4e1cc154d08cef84b343f469b8eb`. The integrated
diff from `41eddb924f8e72a0a253e1193b170c2cf7659e1f` matched the final candidate
SHA-256 `93bc7a2d22632903ad1b9efb24e3e368d630e6859f6ecd2624ef0ae4914266c9`.

The Owner approved release preparation under Issue #28 on
`chore/issue-28-release-v3.2.0` from that integration commit. The scope covers
`CHANGELOG.md` and this record. The implementation review carries forward.
Fresh-session instruction loading and technical enforcement require separate
evidence on affected paths before relying on those controls. After publication,
record the published tag and resolved release commit.

### Issue #38 candidate and review disposition

[Issue #38](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/issues/38)
tracks the drafting authority and solo-project review procedure. The related use is
[chathuranga-sudusinghe/.github Issue #25](https://github.com/chathuranga-sudusinghe/.github/issues/25).
The candidate branch is `docs/issue-38-review-policy-candidates` at base
`fb1942e7bf9432ce0dfc58555033fc1ad31f595d`. Its baseline tree matches `v3.2.0`,
which locally resolves to `409d624d8fefa2fe3a36835530df7f5a558be6d4`. The
candidate supplies no operational authority before adoption.

The Owner supplied a read-only Claude Code review on 2026-12-26. It covered the
two-file uncommitted diff with SHA-256
`cd500c56b6ea6f84dec43da7a988fab5d60bcb074ebdd137b7fbec0c7e2a2a9c` and returned
**needs changes**. The reviewer observed the candidate `AGENTS.md` line loading in
that Claude Code session. Codex independently matched the snapshot and checked the
findings against the baseline. The Owner explicitly approved applying F1–F5 across
the five issue files and keeping the solo-project review procedure in Issue #38.
The original draft and corrections were prepared with AI assistance at the Owner's
direction. The tracker described an Owner-authored initial amendment. The Owner's
later approval covers these corrections. Acceptance of the revised candidate is
pending.

| Finding | Owner-approved disposition |
| --- | --- |
| F1 — Drafting and protection boundary | Limit §13 drafting authority to inactive manual review-policy text and preserve effective protections. |
| F2 — Candidate instruction loading | Use the recorded baseline until activation and verify separation of candidate text on affected paths. |
| F3 — Solo review procedure | Keep the procedure in §9 and reconcile the operational instructions and merge, adaptation and host requirements. |
| F4 — Operational approval gate | State exact-file and exact-wording approval, reapproval and stop conditions in `AGENTS.md`. |
| F5 — Adoption and reuse | Require a recorded adopted tag and commit, per-issue approval and Owner reassessment when authority changes. |

Local static checks on 2026-12-26 passed for the five-file scope, diff whitespace,
372 local Markdown links and fragments, 219 historical clause anchors, preservation
of the reference and release history, and targeted drafting and solo-review policy
assertions. These checks cover the corrected documentation snapshot.

The Owner supplied a Claude re-review of diff SHA-256
`cd1cfb068838ccb22dccdc55cd27708af9b58c2b1c6f0fc2d4fe71d3967343f6`. It found
F1–F5 addressed and returned **needs changes**. The reviewer reported that the
session had loaded earlier candidate instructions and that previous review wording
resembled text in the candidate. This result does not establish verified fresh-session
separation or final sign-off.

| Follow-up finding | Disposition |
| --- | --- |
| R1 — Review default | The Owner directed that human review be optional for all solo projects, with review by another AI tool required. The candidate applies §9 by project classification under the adopted revision and preserves applicable collaborative rules. The Owner also required reliable sources, clickable citations where used, and a reference register. |
| R2 — Original drafting authority | The Owner directed the original AI-assisted repository edit. The initial tracker wording called for Owner authorship. The edit was prepared as an inactive proposal under the prior baseline, with existing review and host controls governing the candidate. The Owner's explicit disposition of the workflow departure remains pending. |
| R3 — Effective local adoption record | The local tag resolves to the commit above and the branch base has identical content. Separate Owner confirmation of the effective local adoption pin and applicable operational evidence remain pending. |
| R4 — Traceability | Link this record from the approval-status and historical crosswalk sections in the core. |

The Owner supplied a further Claude review of diff SHA-256
`036753da8c253123622ebc1fd738bc60881ebb4610a0f1bd9fc756638ea3f374`. Its decision
was **needs changes**. It reported 374 passing local link checks and noted that its session had loaded earlier
candidate text. The Owner directed the collaborative review clarification and
approved C1, C4 and C5 for direct source citations, one recorded adoption effective
date, and migration guidance. At that checkpoint, tracker wording and the earlier
Owner evidence gaps remained open. For C2, the Owner specified that team, enterprise and contributor
projects require at least one qualified human reviewer who did not implement the
change. An eligible project member or contributor may review. For C3, the register
records the Owner's policy direction. Tracker alignment was outstanding at that checkpoint.

The next Owner-supplied Claude review returned **needs changes**. The exact diff
SHA-256 for that review is unverified. The Owner approved N1–N6 with the solo and collaborative review
rules above. The reviewer reported that its session had loaded candidate instructions,
used a web-fetch helper without separate delegation approval and saved a public PDF
outside the repository without approval. Those observations neither establish clean
instruction separation nor authorize use of the helper or downloaded file.

| Finding | Approved disposition |
| --- | --- |
| N1 — Effective date | Align operational instructions, the core and adoption. The effective date is on or after both the decision and completed required verification. |
| N2 — First local policy amendment | If drafting authority is unavailable, use an Owner-authored amendment or adopt the drafting authority first while the existing local review rules remain effective. |
| N3 — Reviewer judgment | Make protection of each reviewer's own conclusions explicit. Team members and contributors remain eligible under §9. |
| N4 — Older pins | Use the destination migration procedure and applicable prior-pin safeguard checks. Existing local review rules govern until an approved replacement takes effect. |
| N5 — Framework classification | Record the Owner-confirmed classification and applicable review rules as a local adoption step. |
| N6 — Review record | Record the readiness decision, the C2 policy decision, the C3 tracker limitation and the later review's reported process limits. |

The Owner supplied another Claude review of diff SHA-256
`f8dd9bf146bf366c1b55f39f9f93e2d1db2b385a2b6f65fabeadae6ef6e77aa3`. It returned
**needs changes**. The reviewer reported that candidate instructions loaded at
startup. The Owner directed correction of the stale items identified in the review.

| Finding | Disposition |
| --- | --- |
| F1 — Review after material changes | Core §9 requires review of the final diff and applies fresh review, affected checks and renewed Owner approval after material revisions to both project types. |
| F2 — Contributor changes in solo projects | Core §9 applies the collaborative procedure to a change a human contributor other than the solo maintainer helped implement. An eligible maintainer who did not implement the change may review it. Solo-maintainer changes retain the solo review procedure. |
| F3 — Tracker status | Readback confirmed that [Issue #38](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/issues/38), updated 2026-12-26 at 07:23 UTC, now describes the review requirements, citations, and AI-assisted drafting. This resolves the earlier issue-text mismatch. It does not record final acceptance or resolve the local baseline and operational evidence gaps. |

The Owner directed the repository-wide terminology cleanup and confirmed that it
belongs in this candidate. The cleanup rewords descriptions in the historical
records and operational guidance. The earlier history-preservation check described
its own snapshot before this cleanup. Historical findings, dates, commands,
hashes and outcomes remain recorded.

Fresh independent review of the updated candidate, instruction checks, live host
verification and final Owner acceptance remain pending. Record the exact reviewed
revision and outcomes before acceptance, then the published tag and resolved release
commit before released adoption.

#### Issue #38 source verification

These public sources were checked on 2026-12-26. The solo review choice and its
approval gates are framework policy. The sources inform how to verify the choice
and supply no evidence of the project's live configuration or equivalent review
effectiveness.

| Source and publisher | Edition and publication status | Section, application and limits |
| --- | --- | --- |
| [Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md), OpenAI | Published living documentation, unversioned | “How Codex discovers guidance” informs §13 and adoption §§3–4. Codex builds its instruction chain at startup. Verify the relevant runtime, starting directory and effective chain separately. |
| [How Claude remembers your project](https://code.claude.com/docs/en/memory#when-claude-code-reads-agentsmd), Anthropic | Published living documentation, unversioned | “When Claude Code reads AGENTS.md” and “Choose which instruction files load” inform §13 and adoption §§3–4. Loading depends on tool version, instruction files, mode and settings. The review observation covers its own session only. |
| [Secure Software Development Framework](https://nvlpubs.nist.gov/nistpubs/specialpublications/nist.sp.800-218.pdf#page=23), NIST | SP 800-218 v1.1, February 2022, final | PW.7.1–PW.7.2 inform §9 on selecting review or analysis methods and recording and triaging findings. Use the guidance where relevant to software risk and obligations. It provides no validation of AI review as a substitute for peer review. |
| [Available rules for rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets), GitHub | Published living documentation, unversioned | “Require a pull request before merging” and “Require status checks to pass before merging” inform §§5.4, 9 and 13 and adoption §4. Host approval and check settings require separate verification in the target repository. |

### Issue #40 v3.3.0 release preparation

[Issue #40](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/issues/40)
tracks preparation of `v3.3.0`. On 2026-12-26 the Owner approved changes to
`README.md`, `CHANGELOG.md`, and this record. The Owner selected `v3.3.0` for this
framework update, which adds AI-assisted drafting authority and updates review
and citation requirements. Projects adopting this release should review the
migration guidance. Existing pins retain their effective policy until the adopting
Owner's decision takes effect.

[PR #39](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/pull/39)
integrated Issue #38 into `dev` at `3c6dd0c7fe8f5616be6daa77eefaa1c9cad4b160`.
Its description records the Owner's acceptance of the reviewed diff, acceptance
of the original AI-assisted drafting (R2), and confirmation of `v3.2.0` at
`409d624d8fefa2fe3a36835530df7f5a558be6d4` as the effective framework baseline
(R3). The prior candidate record remains as evidence of those earlier checkpoints.

Release preparation starts from the #38 integration commit on
`chore/issue-40-release-v3.3.0`. The Owner still needs to identify the exact
reviewed `dev` commit for the release PR after release preparation merges. The
release tag, publication, and new project adoption records are separate steps.
PR #39 listed baseline-only review evidence and effective GitHub approval and
check settings as items to verify before merge. The PR merged with those items
still listed in its description. This record does not establish that those
checks were completed.

Local checks of the release-preparation changes on 2026-12-26 passed for the
three-file scope, whitespace, 384 local links and fragments, Mermaid node and edge
structure, review-summary consistency, and preservation of the license notice
and earlier release and reference records. Rendering in GitHub's README preview
remains pending.

The Owner supplied a Claude review of release-preparation diff SHA-256
`bf289df449f4c4be799fe8aa42243bfe9af3f52de22f75e30bc9b56757c923f0` with a
**needs changes** decision. The Owner approved F1–F4 covering adoption-candidate
review, changelog coverage, the version rationale, and the PR #39 evidence gap.
The reviewer reported that candidate instructions loaded and a local link-check
script was saved outside the repository. That report covers the earlier diff and
its own review conditions. Review of the revised candidate remains pending.

| Source and publisher | Edition and publication status | Section, verification, and limit |
| --- | --- | --- |
| [Creating diagrams](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams#creating-mermaid-diagrams), GitHub | Published living documentation, unversioned | “Creating Mermaid diagrams,” checked 2026-12-26 for the README's fenced flowchart syntax. Verify the candidate diagram in the GitHub preview separately. |
| [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html), Semantic Versioning project | Published specification | §§7–8, checked 2026-12-26 for the release-version decision. The framework uses its documented adoption interface for compatibility assessment. `v3.3.0` is the Owner-selected target. |

### Issue #44 writing and adoption review

[Issue #44](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/issues/44)
initially targeted `v3.3.1`. The Owner supplied a Claude review dated 2026-12-28 of the
uncommitted candidate based on `075656f44f8058eaad98bb7901316432103d346d`,
diff SHA-256 `a0e0e158b3c65ad2cd8a543253e4d8aaeee0a249b72020111514bc854cb538b8`.
The verdict was **needs changes** for that snapshot. Claude reported that the
session auto-loaded the candidate `AGENTS.md` and ran `gh release list`, which
core §5.1 does not explicitly list. The review leaves baseline-only instruction
loading, live repository controls and trial adoption unverified.

| Finding | Owner-approved disposition |
| --- | --- |
| F1 — Tracker scope | Include the adoption procedure and this review record in the approved scope. Record the adoption acceptance criteria in the GitHub issue. Owner tracker update pending at this checkpoint. |
| F2 — Common-rule coverage | Derive applicable rules from the adopted core and verify coverage against the adoption record. Link directly to the documentation rule. |
| F3 — Compatibility | Default the writing rule into newly generated project instructions and retain equivalent coverage in existing effective instruction chains. Keep `v3.3.1` as the target, subject to compatibility review of the revised candidate. |
| F4–F5 — Disclosure and verification | Align the core with the operational writing rule and retain the required verification records. |
| F6 — Procedure resolution | Verify that supporting procedures resolve to the adopted revision from the adopting project. |

#### Revised review and v3.4.0 target

The Owner updated Issue #44 with the adoption and review-record scope and later
approved the root `.gitignore` entry `/tmp/` for repository-local temporary work.
Claude reviewed the combined diff with SHA-256
`78761f9e941728c5614b7d25572ef3b459d8d52ed44b98ba66f8c2c8d40ffe17` from a clean
local v3.3.0 worktree. Claude reported that the candidate instruction was absent
from its loaded instructions. The verdicts for that snapshot were **needs changes**
and **does not fit v3.3.1**. Claude also reported using a web-fetch helper and
writing scratch files outside the repository without separate approval.

| Finding | Owner-approved disposition |
| --- | --- |
| F1 — Project instructions | The initial disposition covered newly generated instructions. The Owner clarified that the default also applies when an existing `AGENTS.md` is updated using v3.4.0. The adoption procedure checks both cases. |
| F2 — Disclosure | Use the project declaration by default and retain the existing conditions for document-level detail. |
| F3 — Procedure access | Use the recorded commit and verify that required procedures are readable on the permitted execution path. Use a verified local copy where needed. |
| F4 — Traceability | Record the tracker correction and `.gitignore` approval, link this review record from the core, and summarize the adoption behavior in the changelog. |

[Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html#semantic-versioning-specification-semver),
Semantic Versioning project, published specification, §§6–8, verified 2026-12-28,
informs the patch and minor release compatibility assessments. Apply it to the framework's documented
adoption interface. The specification supplies the versioning criteria. Compatibility
depends on the reviewed text and the supported adoption paths. The Owner selected
`v3.4.0` for the default writing rule and clarified that both generation and
updates must cover all applicable rules from the approved revision. The verification
step checks coverage across the effective instruction chain. The proposed minor
release classification under §7 remains subject to review of the revised candidate.

#### Follow-up review and approved corrections

Codex implemented the candidate. Claude independently reviewed combined diff
SHA-256 `adf911cd9609b21386364be148e8a1471c460a32b1296d7377d3bcd048317d6e`
from the local v3.3.0 review worktree and reported baseline-only instruction loading
for that session. The verdicts were **needs changes** for Issue #44 and
**conditionally compatible** for v3.4.0 as a minor release. The Owner approved
the F1–F7 corrections as one batch and retained the v3.4.0 target.

| Finding | Owner-approved disposition |
| --- | --- |
| F1 — Writing default | Verify the writing rule or an approved adaptation under core §11.1. |
| F2 — Coverage | Verify the common baseline and applicability decisions together. Record coverage by core section where sufficient. |
| F3 — Upgrade guidance | Describe checks and evidence reuse when the Owner adopts v3.4.0. |
| F4 — Operational text | State mandatory safeguards, permission gates and stop conditions directly. Cover other applicable rules through operational instructions or required procedures. |
| F5 — Local copies | Compare the file with the recorded commit and record its path and checksum. |
| F6 — Relative links | Resolve relative links from a verified checkout of the recorded commit. |
| F7 — Record wording | Use a durable core reference and identify both release assessments accurately. |

The proposed minor-release rationale rests on fully covering the common rules
through an adopter's existing instruction chain and preserving approved adaptations.
The new default and verification apply when the Owner adopts v3.4.0. Review the
corrected diff before accepting that compatibility assessment.

Fresh independent review, Owner acceptance and verification of the exact release
candidate remain pending. The local `v3.3.0` tag resolves to
`a38ceee57d0f743cd92b96d56c3bad8b0152cc07`. Confirm the repository's effective
adoption pin separately before relying on version-specific review requirements.

#### Issue #44 integration and v3.4.0 release preparation

[PR #45](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/pull/45)
integrated Issue #44 into `dev` at
`e7fb92c238f52e75837ca8927db518b7e8cbcc5e` on 2026-12-28. GitHub reported
head `3b998d3e48d46ff07fd22cabbfe5b351742df508` and merge time
`2026-12-28T06:16:27Z`. The Owner approved the governance snapshot with
combined diff SHA-256
`a33f1a9db1584429eabfc1ff0d44592b9b7ba76e50fd7be3b1bd0a7b393cd777`
for integration. Claude reported that snapshot ready and compatible with a
minor release. Claude separately reported the README follow-up ready at diff
SHA-256 `fd3de68525d3da7f21a636a52eeaeb921121a40103dd6a83ac6f7aeda58013c2`.
Those reviews cover the corresponding Issue #44 changes.

On 2026-12-28 the Owner approved changes to `CHANGELOG.md` and this record
on `chore/issue-44-release-v3.4.0`. The branch starts at the integrated
`dev` commit above. The changelog groups the integrated changes under
`v3.4.0`. The published history remains intact.

Local checks on 2026-12-28 passed for whitespace
(`git diff --no-ext-diff --no-textconv --check HEAD`) and for the two-file
scope, changelog promotion, preservation of earlier records, integration
evidence, and 35 local links and fragments. These checks cover the local
release-preparation diff based on the integration commit above.

Release preparation requires review and Owner acceptance of this diff.
Before publication, verify the exact release candidate against `v3.3.0`,
including applicable host requirements and the create and update adoption
paths. Confirm remote tag availability and record Owner approval of the
exact candidate. Publication, the final `main` commit, the tag, and any
project adoption decisions remain separate steps. Keep Issue #44 open
until publication is verified.

#### Issue #44 instruction placement follow-up

The full release review of `dev` at
`c7e3be920dc742b875c01c481cea39477907f37e` identified F1. The adoption wording
could require projects to relocate mandatory safeguards, permission gates and
stop conditions from an already verified operational instruction file to
`AGENTS.md`.

The Owner approved a follow-up on `docs/issue-44-preserve-instruction-placement`.
The adoption procedure now requires these rules to appear directly in the
instruction files governing each affected path. Existing projects may retain
verified direct placement within the effective operational instruction chain.
The changelog reflects that distinction. The human-led documentation rule
remains the default in the project `AGENTS.md` on creation and update, and all
applicable rules remain subject to coverage verification.

Claude reported both wording findings resolved for the two-file diff against
`c7e3be920dc742b875c01c481cea39477907f37e`, scoped to `CHANGELOG.md` and
`docs/project-adoption.md`, with SHA-256
`90f814602056b7c210d47e2179d17f2c3fc39b4b2fc0d420d5ca82a18b0cdbc1`.
The verdicts were **ready** for the F1 follow-up and **fits** for v3.4.0
minor-release compatibility with the fix. Claude reported that the session
loaded the project's candidate `AGENTS.md`. The verdicts cover the two-file
diff. This evidence entry was appended after that review.

Review and verify the final integrated `dev` commit before opening the
`dev` to `main` release pull request. The adoption trials, effective host
requirements, repository adoption pin and remote tag availability remain
unverified in this review.
