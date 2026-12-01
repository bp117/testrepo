I would position the feedback as an evolution of the proposed Knowledge MCP from a code intelligence solution into a reusable Engineering Intelligence & Context Fabric, rather than challenging individual technology choices in isolation.

The current design has good foundations, particularly incremental ingestion, cross-repository linking, hybrid search, provenance tracking and structured MCP tools. However, there are opportunities to simplify the architecture, eliminate duplication and make it production-ready for autonomous software engineering.

### 1\. Architectural feedback and proposed improvements

### A. Architecture, ownership and ingestion

| Current design / pain point                                                                                                                                                          | Proposed improvement                                                                                                                                                       | Benefit                                                                          |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| 1. Overlapping capabilities between Portfolio Kit and Knowledge MCP. Both initiatives address application-level code and dependency discovery.                                       | Establish one enterprise engineering intelligence extraction capability. Retire the generated meta repository and provide hierarchical JSON as an on-demand KG projection. | Eliminates duplicated extraction, storage and maintenance.                       |
| 2. Repository-centric rather than application-centric design. Repository relationships are captured, but the APP ID is not sufficiently established as the primary context boundary. | Establish an APP ID-centric knowledge model integrating all associated repositories, services, contracts, dependencies and business capabilities.                          | Provides complete application context rather than fragmented repository context. |
| 3. Potential onboarding and ingestion overhead. Application teams should not have to manage knowledge-generation processes.                                                          | Centralize ingestion infrastructure with automatic repository discovery from the enterprise application inventory. Federate knowledge ownership across business units.     | Reduces adoption friction and operational overhead.                              |
| 4. Webhook reconciliation is optional. Missed events can leave the graph stale.                                                                                                      | Make reconciliation mandatory. Include idempotency, commit ancestry checks, retry, dead-letter handling and transactional outbox patterns.                                 | Reliable, eventually consistent knowledge ingestion.                             |
| 5. Default-branch-only indexing. Coding agents may work against a different revision from the indexed graph.                                                                         | Maintain canonical graph generations with lightweight branch and workspace overlays.                                                                                       | Accurate context during active development without duplicating entire graphs.    |

### B. Code intelligence and knowledge representation

| Current design / pain point                                                                                                             | Proposed improvement                                                                                                                         | Benefit                                                                |
| --------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| 6. Predominantly syntax-based extraction. Tree-sitter alone cannot reliably resolve all semantic dependencies or runtime relationships. | Combine AST, compiler-based semantic indexing, SCIP, control-flow, data-flow and framework-aware analysis.                                   | More accurate dependency and impact analysis.                          |
| 7. Business rules are not explicitly modeled. Important business logic may be buried in code, APIs, configuration and SQL.              | Introduce a Business Rule Mining Engine that extracts conditions, decisions, calculations, exceptions and associated tests.                  | Enables business-aware coding, modernization and regression testing.   |
| 8. No explicit enterprise ontology. Structural relationships do not necessarily capture business meaning.                               | Introduce a common engineering ontology with federated domain extensions across the five business units.                                     | Consistent interpretation and cross-application reasoning.             |
| 9. Database-centric knowledge representation. Knowledge may become tightly coupled to Spanner's physical model.                         | Introduce OKF for curated semantic knowledge, ADRs, approved business rules and engineering patterns. Use Spanner as a queryable projection. | Portability, human reviewability and technology independence.          |
| 10. Graph clustering is used to identify related code. Structural clusters do not necessarily represent business capabilities.          | Use clustering for discovery, complemented by explicitly governed business capability mappings and domain ontology.                          | Prevents incorrect semantic conclusions.                               |
| 11. LLM-based parser fallback. Schema-constrained responses and temperature zero do not guarantee correctness.                          | Separate deterministic facts from inferred relationships. Require source evidence and validation before promoting inferred knowledge.        | Prevents hallucinated relationships from becoming authoritative facts. |

### C. Context consumption and developer experience

| Current design / pain point                                                                                                     | Proposed improvement                                                                                                                | Benefit                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| 12. MCP primarily exposes retrieval primitives. Agents must discover and assemble their own context through multiple calls.     | Introduce a task-aware Context Compiler with predefined engineering task profiles.                                                  | Reduces agent reasoning overhead, latency and token consumption.                             |
| 13. Limited distinction between relevance and authority. A relevant code comment could compete with an approved ADR or policy.  | Introduce authority-aware retrieval and explicit conflict detection.                                                                | Prevents obsolete comments and implementation defects from overriding approved requirements. |
| 14. No explicit consumption-time context contract. Snapshot timestamps alone do not establish completeness or source freshness. | Return a Context Manifest containing commit SHAs, graph generations, ontology versions, coverage, permissions and freshness status. | Reproducible and evidence-backed agent decisions.                                            |
| 15. Potential query amplification. Agents may make numerous graph traversal and search calls for a single task.                 | Provide higher-level engineering tools such as get_task_context, get_change_impact and get_regression_scope.                        | Lower infrastructure cost and improved agent performance.                                    |
| 16. Repository skills require separate consideration. Discovered skills may contain executable instructions.                    | Introduce governed skill discovery, revision pinning, validation and execution-time authorization.                                  | Safe reuse of application-specific agentic capabilities.                                     |

### D. Security, reliability and governance

| Current design / pain point                                                                                                                          | Proposed improvement                                                                                                                                                | Benefit                                                                    |
| ---------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| 17. Per-user access filtering is optional in the first release.                                                                                      | Make identity-aware authorization mandatory from day one, including graph nodes, edges, intermediate paths, counts and cached results.                              | Prevents cross-application and cross-business-unit information leakage.    |
| 18. Context poisoning controls are not explicitly defined. Secret scanning does not detect malicious instructions in code comments or documentation. | Introduce a Knowledge Admission Controller with provenance, trust classification, injection detection and quarantine. Enforce independent agent execution controls. | Reduces persistent context poisoning risk.                                 |
| 19. Agent feedback directly influences retrieval preferences. Two positive feedback records do not establish correctness.                            | Isolate feedback and memory from authoritative knowledge. Introduce evidence validation, evaluation and governed promotion.                                         | Prevents memory poisoning and reinforcement of incorrect knowledge.        |
| 20. Logging queries and returned context to Splunk may expose sensitive information.                                                                 | Use minimized structured audit logs, source references, policy decisions and context IDs rather than raw code or complete context.                                  | Prevents secondary information leakage.                                    |
| 21. Asynchronous linking can create incomplete graph states.                                                                                         | Introduce versioned graph generations, publication gates, consistency watermarks and rollback.                                                                      | Prevents partially constructed knowledge from influencing high-risk tasks. |
| 22. Cache freshness and permission invalidation need stronger guarantees.                                                                            | Scope caches by identity, entitlements, APP ID, graph generation, workspace and policy version. Revalidate authorization on cache hits.                             | Prevents stale and unauthorized context reuse.                             |

### E. Technology, economics and engineering outcomes

| Current design / pain point                                                                                              | Proposed improvement                                                                                                                                            | Benefit                                                                                       |
| ------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| 23. Spanner selection requires quantitative justification.                                                               | Benchmark Spanner against PostgreSQL, Neo4j and AlloyDB using representative engineering workloads.                                                             | Evidence-based technology selection.                                                          |
| 24. Potentially unnecessary graph and storage growth.                                                                    | Persist meaningful engineering entities and relationships in Spanner. Archive detailed AST, control-flow and intermediate analysis artifacts in object storage. | Reduces graph cardinality and infrastructure costs.                                           |
| 25. Tight coupling to Spanner-specific AI and graph functions.                                                           | Introduce a storage-independent Knowledge Query Service and controlled model-service abstraction.                                                               | Reduces vendor lock-in and model migration friction.                                          |
| 26. Insufficient outcome-based evaluation. Indexing and MCP consumption metrics do not establish developer productivity. | Benchmark native Copilot against graph-assisted and context-compiled approaches.                                                                                | Demonstrates actual improvements in delivery speed, correctness, quality and token economics. |
| 27. Independent verification is not explicitly connected to context consumption.                                         | Integrate context manifests, business-rule traceability, regression coverage and release gates into Verification Engineering.                                   | Enables reliable autonomous software delivery.                                                |

### 2\. What fundamentally changes in the proposed architecture?

### Existing design

Code intelligence and retrieval

Source repositories

Code extraction

Repository & code graph

Spanner

Knowledge MCP

Coding assistants

### Proposed design

Engineering Intelligence Fabric

Enterprise knowledge sources

Shared semantic extraction

Ontology & knowledge admission

APP ID Knowledge Graph

Context Compiler & MCP

Agents + independent verification

The proposed design retains the useful foundations while introducing semantic understanding, trust, task-aware context compilation and verification.

### 3\. Prioritization quadrant

I would not suggest implementing all 27 improvements simultaneously. Some are essential production controls, while others are strategic enhancements.

Illustrative architectural prioritization. Effort estimates should be validated with the implementation teams.

Authorization, context security and memory isolation should be non-negotiable production gates, irrespective of implementation effort.

### 4\. Proposed ownership model across business units

This is an important strategic feedback point. We should avoid creating five separate Knowledge MCP implementations or five incompatible ontologies.

Central Engineering Intelligence Platform

Extraction · Core ontology · KG · MCP · Security · Freshness

Unified coding-assistant experience

Application teams consume context without managing ingestion infrastructure.

The central platform should own the infrastructure, extraction algorithms, core ontology, security and reliability. Business units should own their terminology, business-rule verification, domain-specific extensions and knowledge quality.

### 5\. Feedback email you can send to the architecture team

I would send the following as the initial feedback and attach the detailed architecture blueprint separately. This keeps the discussion strategic without overwhelming the team with all 27 observations in the email.

Hi Team,

I went through the proposed Knowledge MCP ingestion and consumption architecture. There are several good foundational elements, particularly incremental indexing, cross-repository dependency resolution, hybrid search, provenance tracking and the structured MCP tool interfaces.

I would like us to consider a few broader architectural aspects before we converge on the target design, especially given our direction towards an AI-native SDLC and an autonomous software factory.

1. Convergence of engineering intelligence capabilities

There appears to be an overlap between the Portfolio Kit and Knowledge MCP in terms of application-level code and dependency discovery. Rather than maintaining separate extraction mechanisms and generated meta repositories, can we establish a common engineering intelligence extraction capability and use an APP ID-centric Knowledge Graph as the continuously refreshed representation?

Hierarchical JSON can still be generated as an on-demand projection where required.

2. Centralized ingestion with federated knowledge ownership

Can we make application onboarding and knowledge refresh largely transparent to engineering teams? Ideally, repository discovery should happen through the enterprise application inventory, with incremental ingestion triggered by Git events and supported by mandatory reconciliation.

The platform infrastructure should be centrally managed, while domain knowledge ownership should be federated across Claims, Employee Benefits, Small Business, Middle and Large Business, and Global Specialty.

3. Beyond structural code intelligence

While AST-based extraction provides a good foundation, we should consider compiler-based semantic indexing, control-flow analysis, data-flow analysis and framework-aware dependency resolution to improve accuracy.

More importantly, a significant amount of business knowledge resides within application code, API implementations, configuration, SQL and test cases. Can we introduce business-rule mining as a first-class capability and establish traceability between business rules, implementation, contracts and verification?

We should explicitly distinguish observed implementation behavior from approved business intent.

4. Enterprise ontology and portable knowledge representation

I would propose introducing a common enterprise engineering ontology with federated business-domain extensions. This would provide consistent semantics across application IDs, business capabilities, architecture decisions, code, dependencies and tests.

We could also evaluate Open Knowledge Format (OKF) for representing curated semantic knowledge, ensuring that organizational knowledge remains portable and is not tightly coupled to the underlying database.

5. From knowledge retrieval to context engineering

The proposed MCP tools provide useful retrieval primitives. However, we should consider whether agents need to perform multiple discovery and retrieval operations to assemble their own context.

A task-aware Context Compiler could provide curated, authorized and token-budgeted context based on the engineering task, whether it is feature development, modernization, security remediation or regression testing.

This could improve context relevance, reduce query amplification and optimize token economics.

6. Security and trust by design

I have concerns around making per-user authorization optional in the first release, particularly given the possibility of indirect information leakage through graph relationships, search results, caches and derived summaries.

We should also explicitly address context poisoning originating from code comments, README files, documentation, inferred relationships and agent feedback.

I would recommend introducing a Knowledge Admission Controller, mandatory authorization-aware retrieval, knowledge authority classification, provenance validation and isolated memory with governed promotion of validated learnings.

7. Freshness, consistency and reproducibility

Default-branch indexing alone may not provide accurate context for agents working on active feature branches. We should consider canonical graph generations with lightweight branch or workspace overlays.

Every context response should ideally carry a manifest indicating the relevant source revisions, ontology version, graph generation, extraction coverage and freshness status. This would help agents understand whether the context is reliable enough for the task being performed.

8. Technology selection and cost justification

Spanner is a promising candidate, particularly given its multi-model capabilities. However, I would like us to validate the decision through representative workload benchmarks, including graph cardinality, traversal complexity, concurrent agent consumption, ingestion throughput, operational effort and total cost of ownership.

We should also minimize unnecessary storage of intermediate analysis artifacts and avoid tightly coupling the context-serving interfaces to database-specific functionality.

9. Verification engineering and measurable outcomes

Ultimately, the success of this capability should not be measured only by the number of repositories indexed, graph entities created or MCP calls made.

We should demonstrate measurable improvements in feature delivery, first-pass acceptance, business-rule compliance, regression effectiveness, reduction in hallucinated code, developer interventions and overall token economics.

I would also like to see how this capability integrates with independent verification engineering and the software factory, ensuring that context-driven decisions are supported by evidence and appropriate quality gates.

I have put together a reference architecture capturing these considerations, with a proposed evolution towards an Engineering Intelligence & Context Fabric.

The intent is not to discard the existing design, but to build on its strengths while establishing a more converged, secure, low-friction and extensible enterprise capability.

It would be good to collectively review these considerations, validate them against the current implementation and agree on the architectural boundaries and phased roadmap.

Thanks

7. The strongest leadership-level positioning
If you have to summarize your perspective in a leadership meeting, I would articulate it this way:
We should not build a platform that merely tells an agent where the code is. We should build a platform that helps the agent understand what the application does, why it does it, which business rules govern it, what dependencies it has, what constraints must be respected, and how to independently verify that a change is correct.
The objective should be to move from code intelligence to engineering intelligence, and from knowledge retrieval to governed context engineering.
That is the fundamental differentiation I would establish for the proposed Engineering Intelligence & Context Fabric.
The feedback is based on the architecture diagrams and Portfolio Kit details shared so far. Controls not visible in those diagrams should be treated as areas requiring clarification, rather than confirmed implementation deficiencies.
