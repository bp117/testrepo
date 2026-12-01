OKF (Open Knowledge Format) fits extremely well into the Knowledge MCP architecture we have been discussing. I would introduce it as the standardized, portable knowledge representation layer between enterprise knowledge sources, Spanner and agent consumption.

In fact, I would recommend making OKF a core part of the Hartford Engineering Context Fabric rather than tightly coupling organizational knowledge to Spanner's database schema.

Google introduced OKF in June 2026, and the latest v0.3 specification has moved to an independent GitHub organization. It uses Markdown, YAML frontmatter, linked concepts and provenance metadata to represent knowledge in a format that both humans and AI agents can consume. Google Cloud Blog +1

### 1\. Where OKF fits in the architecture

These technologies are complementary, not competing.

| Technology       | Responsibility                                                   |
| ---------------- | ---------------------------------------------------------------- |
| OKF              | Standard format for representing knowledge                       |
| Spanner Graph    | Indexing, storing and querying knowledge relationships at scale  |
| MCP              | Standard interface for agents to discover and retrieve knowledge |
| Ontology         | Defines the meaning of entities and relationships                |
| Context Compiler | Determines what knowledge is relevant to a specific task         |
| Agent memory     | Retains scoped experiences and validated learnings               |
| GitHub           | Version control, review and authoritative source references      |

OKF is to knowledge what OpenAPI is to REST APIs — a portable representation contract, not the execution engine.

### OKF-enabled Engineering Context Fabric

Deterministic code graph extraction also feeds Spanner directly. Not every code artifact needs to be converted to OKF.

### 2\. What should be represented in OKF?

I would use OKF extensively in the semantic knowledge layer, selectively in the code context layer, and cautiously in the learning layer.

| Knowledge artifact        | OKF suitability | Recommendation                                    |
| ------------------------- | --------------- | ------------------------------------------------- |
| Application profiles      | Excellent       | One application knowledge bundle per APP ID       |
| Architecture decisions    | Excellent       | Versioned ADR concepts                            |
| Business rules            | Excellent       | Approved rules with implementation references     |
| Business capabilities     | Excellent       | Domain ontology concepts                          |
| Engineering standards     | Excellent       | Enterprise-wide reusable knowledge                |
| Design patterns           | Excellent       | Validated implementation patterns                 |
| Production runbooks       | Excellent       | Operational knowledge                             |
| Data dictionaries         | Excellent       | Business and technical definitions                |
| API contracts             | Good            | Semantic descriptions linked to OpenAPI           |
| Test strategies           | Excellent       | Regression requirements and coverage expectations |
| Code module summaries     | Good            | Curated explanations and rationale                |
| Raw source code           | Not recommended | Retain in GitHub                                  |
| Method-level call graphs  | Not recommended | Retain in Spanner                                 |
| Runtime telemetry         | Not recommended | Retain in observability systems                   |
| Validated agent learnings | Good            | Publish through governed learning pipeline        |
| Agent scratchpad memory   | Avoid           | Keep isolated and ephemeral                       |

The distinction is that OKF should capture meaningful knowledge, not every piece of technical data.

### 3\. APP ID-specific OKF bundles

This is where I see significant value for the AIFEE Portfolio Kit initiative.

Each application could have a standardized, version-controlled knowledge package.

engineering-knowledge/

enterprise/

index.md

security-standards.md

engineering-principles.md

approved-patterns.md

domains/claims/

index.md

business-capabilities.md

domain-glossary.md

claims-ontology.md

applications/APP-10452/

index.md

application-overview.md

architecture/

adrs/

business-rules/

api-contracts/

data-model/

code-modules/

testing/

runbooks/

validated-learnings/

The actual bundle repositories should be separated according to access requirements. The above is a conceptual organization, not a recommendation to put all restricted enterprise knowledge in one GitHub repository.

This provides progressive context discovery. An agent can start with the application index, identify relevant concepts and load only the knowledge it needs.

### 4\. Example: representing an insurance business rule

Consider a hypothetical Claims business rule requiring additional approval for high-value payments.

File: `business-rules/high-value-payment-approval.md`

```markdown
---
type: Business Rule
title: High Value Claim Payment Approval
description: Approval requirements for high-value payments
status: stable
tags: [claims, payment, authorization]

generated:
  by: "human:business-rule-author"
  at: "2026-11-20T10:00:00Z"

verified:
  - by: "human:claims-domain-owner"
    at: "2026-11-25T10:00:00Z"

stale_after: "2027-06-30T00:00:00Z"

sources:
  - id: payment-policy
    resource: https://example.com/claims/payment-policy
    title: Claim Payment Policy

x-hartford-app-id: APP-10452
x-hartford-rule-id: BR-CLAIMS-017
x-hartford-authority: APPROVED_BUSINESS_RULE
x-hartford-classification: INTERNAL
x-hartford-owner: claims-engineering
---

# Business Rule

Payments exceeding the applicable approval
threshold require secondary authorization.
[^payment-policy]

# Constraints

- Thresholds are configuration driven.
- Approval must be recorded for audit.
- Payment cannot proceed before approval.

# Architecture

See [Payment ADR](../adrs/adr-014.md).

# Implementation

See [Payment Service](../code-modules/payment.md).

# Verification

See [Payment Regression](../testing/payment.md).

[^payment-policy]: Claim Payment Policy
```

The rule, identifiers and verification records above are fictional examples, not actual Hartford policy.

Fields beginning with `x-hartford-` are proposed enterprise-specific extensions. OKF v0.3 explicitly supports custom namespaced metadata, which makes it possible to establish a Hartford-specific governance profile without changing the base standard. GitHub

### How this connects to Spanner

OKF supplies the semantic concepts and their references. Spanner supplies the typed relationships and query capabilities.

The typed relationships in this diagram are proposed enterprise ontology relationships. Standard Markdown links in OKF do not, by themselves, establish these specific relationship semantics.

### 5\. Changes to the existing ingestion pipeline

I would introduce two independent but connected ingestion lanes.

Code intelligence lane

GitHub source code

Tree-sitter / SCIP / LSP

Symbols and dependencies

Code graph

Semantic knowledge lane

ADRs, rules, docs, metadata

Extraction and enrichment

OKF validation and approval

Knowledge graph

Spanner — connected engineering graph

Application · Business rules · ADRs · Code · Tests · Dependencies

The proposed new components would be:

| Component                      | Responsibility                                            |
| ------------------------------ | --------------------------------------------------------- |
| OKF Generator                  | Convert source knowledge into standardized concepts       |
| OKF Validator                  | Validate format and Hartford-specific metadata            |
| Ontology Mapper                | Map concepts and references to typed graph entities       |
| Knowledge Admission Controller | Validate authority, provenance and permissions            |
| Bundle Publisher               | Publish approved, immutable OKF revisions                 |
| OKF Graph Indexer              | Index concepts, relationships and embeddings into Spanner |
| Drift Detector                 | Detect changes in underlying source artifacts             |
| Bundle Exporter                | Export authorized knowledge for portable consumption      |

This means Spanner becomes a serving and indexing layer, rather than the only place where enterprise semantic knowledge exists.

### 6\. How OKF helps prevent context poisoning

OKF v0.3 has useful built-in trust and lifecycle signals.

| OKF field     | Purpose                                 |
| ------------- | --------------------------------------- |
| sources       | Evidence and original source references |
| generated     | Who or what produced the knowledge      |
| verified      | Who or what confirmed the knowledge     |
| status        | Draft, stable or deprecated             |
| stale_after   | When knowledge becomes stale            |
| superseded_by | Replacement for retired knowledge       |

One particularly useful feature is that OKF distinguishes between knowledge generation and verification. If an agent modifies a previously human-reviewed concept, an older verification no longer establishes the trust tier of the updated content. GitHub

However, OKF trust metadata is not a security boundary.

An attacker could create a Markdown file containing a fabricated `verified` field. Therefore, I would require signed publication manifests, authenticated reviewer identities, protected branches, source ACL inheritance, content security checks and independent validation.

Never trust a knowledge artifact simply because its YAML declares it trustworthy.

### 7\. OKF in the RSI and dreaming architecture

This is another powerful application.

I would use OKF as the publication format for validated application learnings generated by offline learning agents.

Agent execution traces

Successful and unsuccessful engineering tasks

Dreaming / RSI learning process

Identify reusable patterns and failure modes

Draft OKF concepts

Candidate learnings with source evidence

Independent verification

Regression evaluation and security checks

Governed publication

Application-level or enterprise-level approval

Spanner + Knowledge MCP

Make validated learnings discoverable

For example, after analyzing multiple successful code migrations, an offline learning agent could propose an OKF concept such as:

```yaml
---
type: Engineering Learning
title: Spring Boot migration failure pattern
status: draft
generated:
  by: learning-agent/v1
  at: "2026-12-01T04:00:00Z"
tags: [java, migration, spring-boot]
x-hartford-scope: APP-10452
---
```

The learning should not influence production retrieval until it passes the applicable promotion gates.

This gives organizational learning a portable, reviewable and reversible representation, without turning the shared knowledge graph into an uncontrolled agent memory store.

### 8\. Can OKF reduce Spanner costs?

Potentially, yes.

| Optimization                                                | Benefit                                   |
| ----------------------------------------------------------- | ----------------------------------------- |
| Store full OKF bundles in GitHub or Cloud Storage           | Reduce database content storage           |
| Index only necessary properties and relationships           | Reduce index overhead                     |
| Embed selected semantic concepts                            | Reduce embedding and vector storage costs |
| Load application knowledge directly from authorized bundles | Avoid unnecessary database queries        |
| Use content hashes for incremental updates                  | Reduce repeated indexing                  |
| Archive historical bundle revisions outside Spanner         | Control database growth                   |
| Precompile common application context packages              | Reduce repeated graph traversal           |

For some application-local tasks, an authorized OKF bundle may be sufficient without any live graph queries.

For enterprise-wide change-impact analysis or cross-application dependency discovery, Spanner would still be necessary.

The actual savings would depend on workload measurements. OKF does not inherently reduce infrastructure costs, and maintaining both bundles and graph projections introduces synchronization overhead.

### 9\. My recommended enterprise standards

I would establish the following open standards across the Engineering Context Fabric.

| Standard      | Purpose                                    |
| ------------- | ------------------------------------------ |
| OKF           | Semantic knowledge representation          |
| MCP           | Knowledge and tool consumption             |
| A2A           | Agent-to-agent interoperability            |
| OpenAPI       | REST API contracts                         |
| AsyncAPI      | Event-driven contracts                     |
| SCIP          | Semantic source-code indexing              |
| OpenTelemetry | Execution traces and runtime evidence      |
| JSON Schema   | Enterprise knowledge validation            |
| AGENTS.md     | Repository-specific agent instructions     |
| SKILL.md      | Reusable agent capabilities and procedures |

OKF, AGENTS.md and SKILL.md solve different problems.

OKF

What the agent should know.

AGENTS.md

How the agent should behave in a repository.

SKILL.md

How the agent should perform a task.

### 10\. What I would propose to the architecture team

Rather than building a proprietary knowledge representation inside Spanner, introduce an OKF-compliant enterprise knowledge packaging standard as part of the Portfolio Kit.

Start with five knowledge types: application profiles, ADRs, business rules, architecture standards and validated engineering patterns. Connect these to the existing deterministic code graph.

I would position the overall architecture as:

* Knowledge as Code — OKF and GitHub.

* Knowledge Intelligence — Spanner Graph.

* Knowledge as a Service — MCP.

* Context as a Service — Context Compiler.

* Continuous Learning — governed RSI and dreaming.

This also gives Hartford a degree of independence from Spanner, GitHub Copilot, Devin and individual model providers.

The proposed Hartford extensions, bundle organization and admission pipeline are architectural recommendations, not capabilities provided automatically by OKF. Since OKF is still an evolving specification, I would pin v0.3 and validate its suitability through a pilot before mandating enterprise-wide adoption.

Reference: [Official Open Knowledge Format v0.3 specification](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md?utm_source=chatgpt.com)

My recommendation is to make OKF the portable representation of curated enterprise knowledge, Spanner the queryable projection of that knowledge, and MCP the means by which agents access it securely.
