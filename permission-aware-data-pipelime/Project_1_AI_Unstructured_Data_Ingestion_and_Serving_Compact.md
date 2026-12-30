# PROJECT #1 — AI Unstructured Data Ingestion and Serving Pipeline
## Compact architecture savepoint — 2026-12-30

### 1. Objective and scope
- Enterprise-wide multilingual (e.g. Turkish, English, French) and multi-format document ingestion (PDF, DOCX, HTML) into a shared VectorDB, with a common RAG serving interface.
- Core differentiation: **passage/chunk-level fine-grained authorization**, including different access rights for passages within the same document.
- The user is experienced in ingestion and RAG; discussion focuses on authorization architecture, not implementation code.
- Current baseline: conventional VectorDB RAG; GraphRAG is deferred (entity/edge/traversal/derived-summary authorization requires separate analysis).
- **ABAC/domain-specific attribute extraction and governance are explicitly out of scope for the current baseline.** They can be revisited later. No enterprise attribute registry, PIP service, universal attribute discovery or per-chunk LLM extraction is required in this phase.

### 2. Authorization model (agreed baseline)
- Policy-Based Authorization using reusable Access Policy IDs, RBAC, group-based authorization, explicit deny and deterministic conflict resolution (deny takes precedence in the intended model; enforce this explicitly for the selected engine).
- Example reusable policy IDs: POLICY-GENERAL, POLICY-RISK, POLICY-MANAGEMENT. IDs are not necessarily hierarchical clearance levels. Avoid an uncontrolled/public policy by default; define its semantics if ever required.
- Qdrant chunk payload: Document ID, Chunk ID, Access Policy ID(s), policy combination semantics (AND/OR where multiple apply), explicit group/role exclusions where needed, and necessary metadata. Deny by default; missing/unresolved policy prevents publication. One policy ID can be referenced by many chunks; no requirement to replicate every chunk in the authorization system.
- Authorization Service stores/evaluates subject/group/role-to-policy relationships, including explicit denies. Policy enforcement point (AI Gateway/RAG Serving API) translates effective authorization scope into mandatory VectorDB payload filters. Never fall back to unfiltered search when scope is empty/invalid. Explicit chunk exclusions must be enforced; any parent document-level restrictions, if defined, remain in force.
- Doc/chunk-to-policy membership is stored with chunk metadata in VectorDB, not inferred from user identity alone. Multiple policy tags are not automatically an OR; define combination semantics. Policy semantics and security filters must remain consistent and current.

### 3. Permission-Aware Ingestion Pipeline
1. Optional manual classification by document owner (passages/sections).
2. Parse and extract sections (Docling is a candidate for PDF, DOCX, HTML).
3. Retrieve existing manual assignments and run Rule-Based Classifier.
4. AI-Assisted Classification only when necessary, not every chunk by default. Evaluation gate per document type and model/prompt version: if evaluation missing or below acceptance criteria, skip AI classification and raise alert. LLM proposes access policies and confidence estimates; it never makes the authoritative access decision.
5. Policy Resolution & Approval: combine outputs, resolve conflicts, assess uncertainty. Conditional Human-in-the-Loop review for unresolved, conflicting, or high-risk classifications. Suspend only the affected document, persist checkpoint, continue other jobs; resume after reviewer approval/correction/rejection.
6. Permission-Aware Chunking: no mixing distinct access boundaries or overlap crossing a boundary. Generate embeddings and upsert chunk + embeddings + policy IDs + metadata only for approved policies. Quarantine rejected/unresolved material without indexing.

### 4. Permission-Aware RAG Serving Pipeline
- Enterprise IdP authenticates user. AI Gateway resolves trusted, integrity-protected, current authorization context via Authorization Service. Context includes effective allowed/denied policy IDs, group/role IDs, policy version and authorization-scope fingerprint as appropriate.
- Authorization-aware Semantic Cache lookup must be scoped to authorization context. On cache candidate, verify current permissions to all source/context chunks and policy versions. Valid authorized hit returns cached response; unauthorized/invalid candidate or miss falls back to RAG (not an access-denied error).
- AI Gateway passes verified authorization context to RAG Serving API. Remove redundant Authorization Service calls in retrieval and redundant post-search per-chunk checks, assuming current and consistent mandatory security filtering. RAG Serving builds Qdrant filter and generates query embedding; Vector Search + Mandatory Access Control Filter; empty authorized/relevant results means No Relevant Context Found (not authentication failure).
- Rerank authorized candidates, assemble context, call LLM only with authorized chunks. Return generated response and context chunk IDs/policy versions.
- Optional Final Authorization Check (Strict Security Mode), not default: mitigate revocation during inference by revalidating sources before delivery. Previously streamed tokens cannot be recalled; strict checking should consider buffering. Repeated checks have latency cost.
- Cache population: scope fingerprint, complete context/source IDs, policy versions, response, TTL. Revalidate before cache hit delivery; TTL alone is not a security control. No unauthorized citations/full-document link bypass.

### 5. Permission changes and synchronization
- Identity/group membership changes: refresh current identity/authorization scope; no VectorDB changes needed unless resource assignments change.
- Policy-to-group/role changes: update Authorization Service's policy store; no embeddings regenerated.
- Chunk-to-policy assignment changes: update Qdrant payload only; re-embed only if content or chunk boundaries change.
- Event-driven synchronization (Kafka/Redis Streams) can refresh policy-dependent caches and invalidate semantic cache entries. Asynchronous events alone cannot guarantee immediate revocation; scope/version freshness and fail-closed enforcement are required.

### 6. Product-agnostic Authorization Service (internal sequence)
- Logical components: Authorization API, Policy Evaluation Engine (PDP), Policy Repository. These are not separate mandatory microservices.
- Validate caller and trusted identity context/integrity/freshness. Resolve user/group/role assignments, read grants, inheritance, deny rules and policy version. Invalid context or unavailable/invalid policies: fail closed.
- Compute allowed/denied policy IDs, effective groups/roles, version, scope fingerprint; audit decision. Return empty scope on no permissions. PEP enforces AND/OR, explicit chunk-level exclusions and mandatory search filtering. ABAC explicitly excluded.
- Policy administration can start with versioned configuration/GitOps where relevant; do not add a dedicated PAP or PIP service merely to name a logical responsibility.

### 7. Product evaluation (no final choice)
- IdP: existing enterprise OIDC/AD preferred where available; Keycloak (OSS) or Red Hat Build of Keycloak (supported OpenShift) strong on-prem candidates; authentik / PingFederate / Entra ID alternatives subject to deployment constraints.
- Authorization shortlist: **OpenFGA, Apache Casbin, Cerbos PDP** (all open-source cores; product-specific licensing/support to verify at procurement); OPA and SpiceDB secondary alternatives.
- OpenFGA: Zanzibar-style relationship-based authorization, native relationship store, ListObjects of reusable Access Policy IDs rather than millions of chunk IDs; validate result/latency limits and consistency.
- Casbin/PyCasbin: embedded policy engine or Casbin Server; natural fit with Python/FastAPI custom Authorization Service and RBAC/group-policy relationships. More custom responsibility for effective scope API, synchronization, audit/version and HA; inherited permission records alone do not prove effective access in complex deny models.
- Cerbos PDP: policy-driven/stateless, supports RBAC and ABAC, PlanResources returns query-plan AST; adapter needed for Qdrant. With ABAC parked, the relative advantage of dynamic attribute-based query planning is reduced; no final product ranking/final choice was agreed. PoC must validate deny semantics (including multi-role conflicts), AND/OR, scope/identity freshness, cache invalidation, and prefilter correctness and performance.
- ABAC was explored (principal/resource attributes, core/domain-specific schemas, attribute registry/PIP, Cerbos PlanResources) and deliberately deferred due to complexity. Do not silently reintroduce it in the current baseline.

### 8. Saved Mermaid diagrams (current versions)
- `permission_aware_ingestion_sequence.mmd` — color-coded, industry-standard English; Library ID: libfile_fde3_f-890ec3759e448191bca400497de147f9_b948c3fbcfdc819184b2164dd1a89dc9 (version 1).
- `permission_aware_rag_serving_sequence.mmd` — color-coded English, simplified RAG authorization flow and optional final revalidation; Library ID: libfile_fde3_f-533fd681261081918899bf42e94f128b_b948c3fbcfdc819184b2164dd1a89dc9 (version 2).
- `policy_based_authorization_service_sequence.mmd` — product-agnostic internal flow, explicitly excludes ABAC, participant group color LightSteelBlue; Library ID: libfile_fde3_f-83465b3be13c8191b58275a0d3b98710_b948c3fbcfdc819184b2164dd1a89dc9 (version 1).
- Diagram source changes were saved; renderer visuals were not independently tested. Preferred diagram style: English industry terminology; color-coded rect groups; Note over for key architectural decisions; flatten nested conditions when practical; provide downloadable .mmd.

### 9. Next steps / unresolved decisions
- Choose actual authorization engine via a small PoC; no coding requested yet.
- Define the minimal organization policy catalog and explicit AND/OR/deny semantics; resource metadata contract and safe VectorDB filter translation.
- Define operational policy versioning, identity freshness and cache invalidation behavior, including failure and revocation testing.
- Discuss Projects #2 and #3 separately when the user proposes them. Do not automatically reopen ABAC or GraphRAG.
