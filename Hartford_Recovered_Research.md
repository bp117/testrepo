# The Hartford — Enterprise AI Coding Agent Harness Strategy

Recovered research narrative, 6 December 2026. Original attachment links unavailable.

## Executive recommendation

The recommended strategy is a **governed mixed-harness portfolio rather than a single-tool standard**. The enterprise should standardize identity, permissions, context contracts, ontology, MCP/tool access, sandbox/network policy, evaluation, telemetry, audit evidence, human approvals, and autonomy tiers, while allowing different agent surfaces to serve different task and user profiles. This is particularly important because public benchmarks measure different combinations of model, harness, prompt/tool setup and task distribution; SWE-bench itself treats agent systems as distinct configurations rather than reducing performance to the model alone.  [1]

The leading **broad-default hypothesis is GitHub Copilot**, but only if Hartford's internal assessment confirms that GitHub-centric SCM, code review, enterprise identity, policy and security integrations make that the lowest-friction control surface. GitHub's current enterprise offering includes agent workflows, organizational controls, audit capabilities, and enterprise data-use commitments; its cloud-agent controls also include network restrictions and security checks, although GitHub explicitly documents limitations that mean these controls should not be treated as an absolute security boundary.  [2, 3, 4, 5]

**Claude Code and Cursor should be controlled expert/power-user lanes rather than necessarily replacing the default.** Claude Code is especially compelling for deep terminal-centric brownfield work, debugging, refactoring and complex codebase reasoning where expert developers can supervise powerful local/CLI execution; Anthropic documents managed sandboxing, permissions, network controls, MCP/hook governance and enterprise deployment options. Cursor is particularly strong as an editor-native, multi-model environment with enterprise controls including SSO/SCIM, RBAC, Privacy Mode, audit/SIEM integration, model controls, sandboxing and MCP governance.  [6, 7, 8, 9]

**Google Antigravity should be a strategic pilot lane and Devin a bounded asynchronous lane.** Antigravity's current enterprise positioning emphasizes parallel background agents, enterprise workspaces, Google Cloud identity/control integration, data residency, audit controls and model flexibility, making it worth testing for multi-repository and parallel-agent work; however, its enterprise product is newer and therefore carries lower evidence confidence. Devin is better suited to delegated, auditable backlog programs such as migrations, test debt, repetitive modernization and bounded vulnerability-remediation campaigns, where cost per accepted outcome and failure/rework economics can be measured explicitly.  [10, 11, 12, 13, 14]

## Vulnerability remediation conclusion

No general-purpose coding agent should be treated as an authoritative vulnerability-remediation system. The recommended control pattern is **security finding → enrichment and exploitability context → policy/routing → bounded agent patch → deterministic build/test/scanner/exploit verification → independent human security approval → normal PR/merge controls**. This follows secure-development and risk-governance principles in NIST SSDF, NIST's AI RMF/GenAI guidance, and current OWASP MCP guidance on least privilege, independent authorization and prompt/tool risks.  [15, 16, 17]

For **SCA/dependency remediation**, repository-native automation such as Copilot can be attractive where the surrounding GitHub dependency/security workflow is already adopted, while Devin can be useful for a high-volume bounded backlog. For **application-code CVEs and SAST findings**, Claude Code, Cursor and Devin are stronger hypotheses where deeper code/data-flow reasoning and iterative testing are required. **Secrets exposure should never be delegated to an agent as the primary containment mechanism**: revoke/rotate and incident procedures come first. **IaC fixes should remain plan-only or supervised by default**, and exploitability/reachability disposition should remain AppSec-led because false negatives carry disproportionate risk. These are routing hypotheses, not proven universal rankings, and the research therefore proposes a Hartford-private security bake-off. Public security evidence supports that caution: SecureVibeBench reported only 23.8% correct-and-secure for the best tested agent on its 105-task C/C++ benchmark, while Endor Labs' late-2026 third-party benchmark similarly showed a substantial gap between functional and secure correctness.  [18, 19]

## Hartford-specific grounding

The analysis does **not** assume Hartford currently uses GitHub, Copilot, Cursor, Claude Code, Devin, Antigravity, a particular security scanner, cloud provider or mainframe platform. Public Hartford disclosures do establish a relevant governance context: The Hartford describes a defense-in-depth cybersecurity approach aligned with NIST CSF and has publicly emphasized technology modernization, cloud and AI transformation. Its 2025 annual-report material also describes formal AI governance integrated with enterprise risk governance and aligned with the NIST AI Risk Management Framework.  [20, 21, 22, 23]

The research therefore explicitly marks items such as a material COBOL/mainframe estate, current SCM/CI/CD architecture, IDE distribution, cloud footprint, data-classification system, current Copilot contracts, developer telemetry and scanner stack as **internal evidence required before procurement**. Hartford's March 2026 investor material also publicly described approximately $2.3 billion of technology investment over the preceding five years to strengthen its data, cloud and AI foundation, reinforcing the strategic relevance of a reusable enterprise control/context layer rather than a point-tool decision.  [24]

## Evidence and decision methodology

The original research describes a weighted matrix and sensitivity testing, but its separate attachment was not recoverable. The reconstructed matrix below uses qualitative hypotheses instead of unverified scores. Consequently, the recommendation is to approve the operating model first and use a **30/60/90-day matched internal bake-off** to determine the actual default and exceptions. This is consistent with evidence that public coding benchmarks do not necessarily predict real-world developer productivity: METR's 2025 randomized study found experienced open-source developers took 19% longer with the then-current AI tools on tasks in repositories they knew, and its February 2026 follow-up expanded the experiment to 57 developers, 143 repositories and more than 800 tasks as tooling evolved.  [25, 26]

The proposed bake-off measures regression-free task success, reviewer rework, active human time, cycle time, secure correctness, exploit blocking, false-positive quality, agent intervention rate, failed tool calls, context retrieval quality, evidence completeness and **cost per accepted task**. It also requires the same context and tool contracts to be exercised across at least two harnesses to demonstrate portability before enterprise scale-out.

## Enterprise architecture and implementation direction

The durable architecture is a **vendor-neutral context and control plane**: enterprise software catalog and code/dependency graph; architecture and ADRs; API contracts and schemas; insurance vocabulary and business rules covering policy, quote, bind, endorsement, premium, claim, coverage, reserve, billing, producer and underwriting concepts; security knowledge covering CWE/CVE/SBOM/VEX/findings; data classification; provenance and freshness; and access-aware retrieval. Every task receives a machine-readable context contract specifying purpose, repositories, data class, allowed sources and tools, network policy, autonomy tier, verification requirements and reviewer roles.

An enterprise MCP/tool gateway should independently authenticate the human/agent, enforce tool allowlists and granular scopes, validate tool inputs and outputs, redact secrets, prevent tool-to-tool privilege escalation, log every material invocation and apply explicit defenses against prompt injection and confused-deputy behavior. That control model is especially important because OWASP's current MCP guidance identifies prompt injection, supply-chain and confused-deputy risks, while GitHub itself notes that content-exclusion mechanisms are not filesystem security boundaries.  [27, 28]

The proposed rollout starts with 20–40 developers across four to six representative teams, moves into a matched multi-harness and security-task bake-off by day 60, scales to roughly 100–250 controlled users and one bounded asynchronous-agent lane by day 90, and then expands the enterprise context plane, MCP gateway, telemetry and application-persona routing over months four through twelve. The key decision gate is not adoption alone: scale requires no critical control bypasses, complete evidence for autonomous sessions, independent approval of security-sensitive changes, equal-or-better quality at lower human effort, acceptable unit economics and demonstrated portability.

## References
1. SWE-bench Verified — https://www.swebench.com/verified.html
2. Plans for GitHub Copilot - GitHub Enterprise Cloud Docs — https://docs.github.com/en/enterprise-cloud%40latest/copilot/get-started/plans
3. Hosting of models for GitHub Copilot - GitHub Enterprise Cloud Docs — https://docs.github.com/en/enterprise-cloud%40latest/copilot/reference/ai-models/model-hosting
4. Customizing or disabling the firewall for GitHub Copilot - GitHub Enterprise Cloud Docs — https://docs.github.com/en/enterprise-cloud%40latest/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-firewall
5. Application card: GitHub Copilot Agents - GitHub Docs — https://docs.github.com/en/copilot/responsible-use/agents
6. Claude Code for Enterprise | Claude by Anthropic — https://claude.com/product/claude-code/enterprise?fcdaa149_sort_date=desc&lang=null&onlycontent=1&utm_source=chatgpt.com
7. The enterprise guide to securing coding agents | Claude by Anthropic — https://claude.com/resources/articles/enterprise-guide-to-securing-coding-agents
8. Enterprise | Cursor Docs — https://prod.cursor.com/docs/enterprise
9. Cursor · Security — https://cursor.com/en-US/security
10. Google Antigravity - Enterprise — https://antigravity.google/use-cases/enterprise/
11. Enterprise | Google Antigravity Docs — https://antigravity.google/docs/enterprise?linkId=61956604&utm_source=chatgpt.com
12. Expanding Google Antigravity for enterprise customers | Google Cloud Blog — https://cloud.google.com/blog/products/ai-machine-learning/expanding-google-antigravity-for-enterprise-customers
13. Devin: the autonomous software engineer — https://app.devin.ai/
14. Faturamento - Devin Docs — https://docs.devin.ai/pt-BR/admin/billing
15. Secure Software Development Framework | CSRC — https://csrc.nist.gov/Projects/ssdf
16. AI Risk Management Framework | NIST — https://www.nist.gov/itl/ai-risk-management-framework
17. A Practical Guide for Secure MCP Server Development - OWASP Gen AI Security Project — https://genai.owasp.org/resource/a-practical-guide-for-secure-mcp-server-development/
18. SecureVibeBench: Benchmarking Secure Vibe Coding of AI Agents via Reconstructing Vulnerability-Introducing Scenarios — https://aclanthology.org/2026.acl-long.1107/
19. AI Coding Agent Security Benchmark | Endor Labs — https://www.endorlabs.com/research/ai-code-security-benchmark
20. hig-20251231 — https://www.sec.gov/Archives/edgar/data/874766/000087476626000012/hig-20251231.htm
21.  — https://www.sec.gov/Archives/edgar/data/874766/000087476626000012/R36.htm
22. The Hartford - The Hartford Expands Technology Team With New Office In Columbus, Ohio — https://ir.thehartford.com/news/news-details/2026/The-Hartford-Expands-Technology-Team-With-New-Office-In-Columbus-Ohio/default.aspx
23. Innovating to meet customer needs, every day. — https://d18rn0p25nwr6d.cloudfront.net/CIK-0000874766/644eb4f0-6191-4473-b4da-2c4329aec987.pdf#page=309
24.  — https://s203.q4cdn.com/260861639/files/doc_presentations/2026/Mar/30/HIG-101-2025-Final.pdf
25. Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity — https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/?utme77603162b7d9ca65db319791642a3a316source=chatgpt.com&utm_source=chatgpt.com
26. We are Changing our Developer Productivity Experiment Design - METR — https://metr.org/blog/2026-02-24-uplift-update/
27. MCP Security - OWASP Cheat Sheet Series — https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet.html?trk=public_post_comment-text&utm_source=chatgpt.com
28. Content exclusion for GitHub Copilot - GitHub Enterprise Cloud Docs — https://docs.github.com/en/enterprise-cloud%40latest/copilot/concepts/security-governance-and-network-settings/content-exclusion