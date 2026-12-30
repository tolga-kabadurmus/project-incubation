# Security-Aware Document Ingestion and RAG API Pipelines at Enterprise Scale

This post aims to describe one possible approach to providing a “Security-Aware Document Ingestion and RAG API Pipeline at Enterprise Scale.”

In an enterprise scenario, it'd be unlikely that we could rely solely on the happy path. Simply breaking up and embedding all documents will generally not meet the requirements of most enterprises. At the very least, I'd want the ability to apply permissions at document level, and in many cases at section, passage, or attribute level as well. That makes the task much harder for AI practitioners.

Below I outline a conceptual framework for this problem. It's not a finished product or a production reference implementation. Frankly, I haven't developed this pipeline yet. When I do, I hope to share my experience and findings here.

Those interested only in examples of document ingestion and RAG APIs can look at [my GitHub repository](https://github.com/tolga-kabadurmus/enterprise-rag).

## 1. The Problem with the Happy Path

When I reduce a document ingestion and RAG pipeline to its happy path, it looks like this:

1. Accept a document.
2. Extract the body of text.
3. Break up into a series of chunks.
4. Generate embeddings.
5. Persist in a vector DB.
6. Find relevant chunks in response to a query.
7. Pass to an LLM.

For a proof of concept, this flow is fine. It's easy to explain and implement. The problem starts when it assumes that all the content can be treated as one shared knowledge base.

I wouldn't accept that assumption inside an enterprise.

The same document may contain a general introduction, a restricted financial section, and a management-only appendix. Different groups may be allowed to see different passages. A user may be able to see one section but not another. A user may also lose access while a cached answer is still available.

The question I care about is simple: does the authorization boundary survive the whole pipeline?

document → section or passage → chunk → vector search → context assembly → answer → citation

It's clearly undesirable to leave the access decision until after the content has already been passed to the LLM. Applying authorization only at document level may also expose individual sections that shouldn't be visible.

Authorization therefore needs to be part of the overall data processing pipeline.

> Authorization should be treated as part of the data pipeline, not as a final check added to the API.

## 2. Authorization Model and Basic Terms

I'd advocate a policy-driven approach. Initially this could just be driven by user, group and role, with no need for more sophisticated ABAC. 

These are the terms I use in the rest of the article:

**Fine-grained authorization** — Access control at document, passage, chunk, or another small resource level.

**RBAC** — Permissions assigned to roles, with users receiving access through those roles.

**Group-based authorization** — Access based on enterprise group membership.

**ABAC** — Access based on principal, resource, action, and environment attributes.

**ReBAC** — Access based on relationships between users, groups, and resources.

**Policy-based authorization** — Authorization logic managed through explicit policies.

**Explicit deny** — A specific rule that blocks access, even if another rule grants access.

**Default deny** — Access is denied when there's no valid permission.

**Fail closed** — Access is denied when authorization data is missing, stale, invalid, or can't be safely applied.

Although fine-grained and ABAC are related, they aren't equivalent. For instance, we may wish to apply different sets of policies to different chunks, which would constitute fine-grained authorization, regardless of whether any attribute values were considered.

ABAC concerns itself with what values are considered and how. The subject may have an attribute such as "Department", the object may have "Classification" and "Security Level", and there may be others dependent on the action being performed, for example. So continuing with our example of approving funds transfers, User A may be restricted to a maximum of 100,000 and User B up to 1,000,000. This would be determined by evaluating a combination of attributes of the subject and the object, and the amount of funds involved. Analogously, User A may be granted view access to a particular chunk while User B isn't.

### Reusable access policies

Rather than writing a unique set of rules for every chunk, an organization may define common policy IDs, for example:

- POLICY-GENERAL
- POLICY-RISK
- POLICY-MANAGEMENT

These IDs don't necessarily imply a hierarchy. There's no reason to assume that POLICY-MANAGEMENT is above POLICY-GENERAL. Their meaning is for the organization to define.

Each chunk can be assigned one or more policy IDs. The system must define whether multiple IDs mean:

- OR: access to at least one policy is enough.
- AND: access to every required policy is necessary.
- Explicit exclusion: a particular user, group, or role is denied even if an allow rule exists.

An explicit deny at the global level should override any other combination of allows. Depending on your chosen engine, you may want to verify this.

## 3. A Short Component Glossary

Although I've identified these areas as having certain functions, there's no requirement to implement them as individual services.

**Enterprise Identity Provider** — Authenticates users and provides trusted identity, group, and role information.

**AI Gateway** — Validates the request, coordinates authorization, handles semantic cache access, and delivers the response.

**Authorization Service** — Validates trusted context, calls the policy engine, normalizes the result, creates a scope fingerprint, and records audit information.

**Policy Administration Point (PAP)** — Manages policy creation, review, testing, approval, and publication.

**Policy Decision Point (PDP)** — Evaluates policies and returns a decision or authorization plan.

**Policy Information Point (PIP)** — Provides or retrieves required attribute values from trusted enterprise sources when ABAC is used.

**Policy Enforcement Point (PEP)** — Enforces the authorization result. The Gateway and RAG API can both have PEP responsibilities.

**VectorDB** — Stores embeddings, chunks, and access-related metadata, and applies mandatory search filters.

**RAG Serving API** — Converts the authorization plan into a VectorDB filter and performs retrieval, reranking, and context assembly.

**Semantic Cache** — Stores responses together with their authorization scope and source dependencies.

**Audit Sink** — Stores authorization decisions and policy lifecycle events without logging unnecessary sensitive content.

I think it's important to decouple the PDP from the rest of the Authorization Service. The PDP simply evaluates policies. Everything else, including verifying inputs, adding further context, normalizing outputs, and defining the output format, belongs in the Authorization Service.

## 4. Permission-Aware Document Ingestion

### 4.1. Classification before indexing

It's desirable to have some idea of what policies apply to individual sections, or even smaller units, within a document, prior to indexing.

Some practical possibilities are:

1. Manual classification supplied by the document owner or reviewer.
2. Rule-based classification using deterministic enterprise or domain rules.
3. AI-assisted classification when the first two methods aren't enough.

Suggestions made by an AI model should be treated as recommendations only. So, for example, the model might indicate a section should be protected using POLICY-RISK, but this would have to be approved by appropriate processes.

There may be little benefit, and considerable cost, in running an LLM against every chunk to attempt to classify it. I'd apply such an approach selectively, subject to an appropriate evaluation gate and level of detail.

### 4.2. Evaluation gate and human review

It's not sufficient to run a model once and decide that it's “good enough.” I wouldn't enable an AI classifier just because a model can produce a confidence value. The model and prompt need initial evaluation, followed by continuous evaluation and monitoring throughout their lifecycle.

I'd reevaluate them when the relevant combination of the following changes:

- document type or domain
- supported language
- model version
- prompt version
- classification risk

Evaluation should include a measure of both false allows and false denies. A false allow could result in unwanted disclosure, so this needs particular attention. Also monitor for model drift, changes to types of documents processed, addition of languages or subject matter areas, production failures, and changes to relevant policies.

If at any time it appears the model is performing below an acceptable level, I'd suspend or limit AI classification pending investigation. I don't want the system to proceed unchecked with a sub-standard model.

If the AI model fails to meet acceptable levels, I'd suppress this information and raise an appropriate operational alert. I don't want to assume the classification is correct.

If any combination of the methods above produces conflicting or uncertain results, I'd pass these to a process to resolve. If the conflict or uncertainty is high-risk, the affected document should go into Pending Review.

A checkpoint would be persisted against the affected document only. All other jobs should continue. Once the document has been approved, amended, or denied, all subsequent processing can pick up from this point. Content which remains unapproved or denied should be quarantined and not indexed.

### 4.3. Permission-aware chunking

It's necessary to know the authorization boundary before chunking is finalized.

A chunk shouldn't contain content from two different access boundaries. Chunk overlap should respect the same boundary too. Otherwise, a user could obtain restricted information through an adjacent chunk or through an overlap created during splitting.

Embeddings should only be calculated after each chunk's authorization metadata has been reviewed and approved.

### 4.4. Ingestion flow

~~~mermaid
sequenceDiagram
    autonumber
    actor U as Document Owner / Reviewer
    participant I as Ingestion Pipeline
    participant M as Manual Classification
    participant R as Rule-Based Classifier
    participant A as AI-Assisted Classifier
    participant P as Policy Resolution & Approval
    participant V as VectorDB

    rect rgb(226,238,255)
        Note over U,M: 1. Document onboarding and parsing
        opt Manual classification is provided
            U->>M: Assign policies to sections or passages
        end
        U->>I: Submit document
        I->>I: Parse document and extract sections
    end

    rect rgb(255,244,215)
        Note over I,R: 2. Manual and rule-based classification
        I->>M: Retrieve existing assignments
        M-->>I: Manual classification results
        I->>R: Apply enterprise classification rules
        R-->>I: Rule-based classification results
    end

    rect rgb(225,245,230)
        Note over I,A: 3. AI-assisted classification and evaluation gate
        opt Additional classification is required
            I->>A: Check evaluation status
            alt Evaluation is approved
                A->>A: Infer policy recommendations
                A-->>I: Recommendations and confidence estimates
            else Evaluation is missing or below threshold
                A-->>I: Skip classification and raise alert
            end
        end
        Note over I,A: LLM recommendations are not authoritative decisions.
    end

    rect rgb(239,229,252)
        Note over U,P: 4. Policy resolution and human review
        I->>P: Submit classification results
        P->>P: Resolve conflicts and uncertainty
        alt Human review is required
            P-->>I: Suspend document
            I->>I: Persist Pending Review checkpoint
            P->>U: Request review
            U-->>P: Approve, modify, or reject
            P-->>I: Final assignments and status
            I->>I: Resume from checkpoint
        else Automated resolution succeeds
            P-->>I: Approved assignments
        end
    end

    rect rgb(222,244,244)
        Note over I,V: 5. Permission-aware chunking and indexing
        alt Policies are approved
            I->>I: Create boundary-aware chunks
            I->>I: Generate embeddings
            I->>V: Upsert chunk, embedding, policies, and metadata
            V-->>I: Indexing completed
        else Policies are rejected or unresolved
            I->>I: Quarantine document
        end
    end
~~~

## 5. Permission-Aware RAG Serving and Semantic Cache

I'd expect that an appropriate authorization scope would apply to any data returned to satisfy a query, right up to and including the response returned to the user. In other words, data should only be retrieved that lies within the applicable authorization scope(s).

I'd expect the following sequence:

1. The user is authenticated, typically via a token provided with the request. A corresponding identity context is established.
2. Appropriate scopes are determined and returned to the Gateway as part of an effective authorization plan.
3. Available semantic caches are searched within those scopes.
4. If an appropriate candidate is found, access rights to every document and source chunk required to construct the response are checked.
5. If the candidate is missing, stale, or inaccessible, retrieval proceeds.
6. An updated, integrity-protected authorization plan is passed to the RAG Serving API.
7. The RAG API generates mandatory VectorDB filters.
8. VectorDB returns only documents and chunks inside the relevant scope.
9. Reranking and context assembly are applied only to this authorized subset.
10. The LLM receives only documents inside the appropriate scope.

It's desirable to distinguish various error conditions, including lack of authentication, lack of appropriate authorization, empty authorization scope, and absence of documents within the appropriate scope. None of these conditions should result in an unrestricted search. In other words, retrieval should fail closed if the authorization plan can't be applied.

### Runtime flow

~~~mermaid
sequenceDiagram
    autonumber
    actor U as End User
    participant G as AI Gateway
    participant ID as Enterprise IdP
    participant P as Enterprise Authorization Service
    participant C as Semantic Cache
    participant R as RAG Serving API
    participant V as VectorDB
    participant L as LLM

    rect rgb(226,238,255)
        Note over U,P: 1. Authentication and authorization
        U->>G: Query and access token
        G->>ID: Validate identity and token
        ID-->>G: Authenticated identity context
        G->>P: Resolve effective permissions
        P-->>G: Authorization plan, policy version, and scope fingerprint
        break Authentication or authorization fails
            G-->>U: Access denied
        end
        Note over G,P: Empty or invalid scope never enables unrestricted retrieval.
    end

    rect rgb(255,244,215)
        Note over G,C: 2. Authorization-aware semantic cache
        G->>C: Semantic lookup within authorization scope
        C-->>G: Cache candidate or cache miss
        opt Cache candidate exists
            G->>P: Validate all source chunks and revisions
            P-->>G: Cache authorization decision
        end
        break Authorized cache hit
            G-->>U: Cached response
        end
        Note over G,C: Unauthorized or stale candidates fall back to retrieval.
    end

    rect rgb(225,245,230)
        Note over G,V: 3. Permission-aware retrieval
        G->>R: Query and trusted authorization plan
        R->>R: Build mandatory access filter and query embedding
        R->>V: Filtered vector search
        V-->>R: Authorized candidate chunks
        Note over R,V: The plan must be enforced inside the search query.
        break No relevant authorized context
            R-->>G: No relevant context found
            G-->>U: No relevant context found
        end
    end

    rect rgb(239,229,252)
        Note over R,L: 4. Response generation
        R->>R: Rerank candidates and assemble context
        R->>L: Query and authorized context
        L-->>R: Generated response
        R-->>G: Response, source chunk IDs, and revisions
    end

    rect rgb(252,231,231)
        Note over G,P: 5. Optional final authorization check
        opt Strict Security Mode
            G->>P: Revalidate source chunk access
            P-->>G: Final authorization decision
            break Access was revoked or cannot be verified
                G-->>U: Suppress response
            end
        end
    end

    rect rgb(222,244,244)
        Note over G,C: 6. Cache population and delivery
        G->>C: Store response, scope, source IDs, and revisions
        G-->>U: Response and authorized citations
    end
~~~

### Semantic cache controls

Clearly it's insufficient merely to determine if there's a sufficiently close match to some previously- cached query. Additional information should be included as part of the key, for example:

- a "fingerprint" of the applicable authorization scope(s)
- tenant, application
- model, knowledge-base context
- applicable policies and revision levels of documents

A cache record should identify every source chunk used by the cached response, not only the citations displayed to the user. On a cache hit, access rights to every source chunk should be checked again whenever the authorization or metadata freshness contract requires it.

Time-to-live values and event-based invalidation may be helpful, but neither provides complete assurance. Documents may be updated, removed, or assigned to different scopes. A cached response could therefore contain incorrect or unauthorized information even though its time-to-live hasn't expired.

The same checks apply to previews, citations, and links included with a response.

Responses returned to other users, even with identical scope fingerprints, shouldn't normally be shared if they contain information specific to the original user.

## 6. Enterprise Authorization Service — Baseline Without ABAC

For the baseline, I'd use verified user, group, and role identity, reusable access policies, deterministic allow and deny behavior, and mandatory search filters.

ABAC isn't required in this phase. The system doesn't evaluate domain-specific attributes such as department, clearance level, or network zone.

The Gateway can call a PDP directly in a simple deployment. I'd still keep an Authorization Service when I need a product-independent API, a common response contract, audit handling, scope fingerprints, or a place for future attribute enrichment.

~~~mermaid
flowchart LR
    G[AI Gateway / PEP] <-->|Authorization API| A[Enterprise Authorization Service]
    A <-->|Policy Evaluation| P[Policy Decision Point / PDP]
    P --- S[(Policy Store)]

    classDef engine fill:#e2f3e5,stroke:#689b72,color:#234b2c
    classDef storage fill:#e8f0fe,stroke:#6484ba,color:#19365e
    classDef orchestration fill:#fff4d7,stroke:#c5a357,color:#594718
    class A,P engine
    class S storage
    class G orchestration
~~~

### Baseline authorization flow

~~~mermaid
sequenceDiagram
    autonumber
    participant G as AI Gateway / PEP
    box LightSteelBlue Enterprise Authorization Service
        participant S as Authorization API
        participant E as Policy Evaluation Engine / PDP
        participant P as Policy Repository
    end

    Note over G,P: Scope: policy-based authorization, RBAC, and explicit deny.

    rect rgb(226,238,255)
        Note over G,S: 1. Request and identity validation
        G->>S: Resolve scope with trusted identity and read action
        S->>S: Validate caller and context integrity
        break Identity context is invalid or unverified
            S-->>G: Authorization failed
        end
        Note over G,S: Use verified user, group, and role IDs.
    end

    rect rgb(255,244,215)
        Note over S,P: 2. Policy resolution
        S->>E: Resolve permissions
        E->>P: Retrieve assignments and allow or deny rules
        P-->>E: Assignments and policy version
        break Policy data is unavailable or invalid
            E-->>S: Authorization failed
            S-->>G: Authorization failed
        end
    end

    rect rgb(225,245,230)
        Note over S,P: 3. Effective permission evaluation
        E->>E: Resolve role inheritance
        E->>E: Apply explicit deny and default deny
        E->>E: Compute allowed and denied policy IDs
        E-->>S: Authorization scope and policy version
    end

    rect rgb(222,244,244)
        Note over G,S: 4. Scope delivery
        S->>S: Generate scope fingerprint and audit event
        alt Effective scope is not empty
            S-->>G: Allowed and denied policy IDs, revisions, and fingerprint
        else No effective read permission
            S-->>G: Empty authorization scope
        end
        Note over G,S: Empty scope never starts unrestricted retrieval.
    end
~~~

The baseline response must give the PEP enough information to enforce policy combinations, explicit chunk exclusions, tenant boundaries, and the mandatory VectorDB filter.

I wouldn't want the Authorization Service to invent new authorization rules after the PDP has made its decision. Its job is to validate, normalize, and deliver the decision in a form that can be safely enforced.

## 7. Enterprise Authorization Service — ABAC Extension

This builds on the previous model by adding conditions based on properties of the user, resource, action, and environment. For example, a section may be protected by POLICY-GENERAL, but only users from a particular department, country, employment status, and clearance level may be allowed to read it. The document classification may be held as metadata in the VectorDB, while the user’s department may come from an HR system.

In our money transfer scenario, we may wish to consider properties of the user (such as role, clearance), properties of the resource (such as amount) and properties of the action (such as type). All these may be considered in determining whether the policy applies.

Clearly there are many situations where it would be desirable to use such attributes. On the other hand, I don't think there would be a desire to consider all possible properties of documents or other data as potential authorization attributes. It would be difficult and undesirable to allow an unbounded number of uncontrolled attributes.

As discussed above, for each type of resource and action, I'd want to specify all the attributes that may be relevant. I don't think it'd be desirable to have a separate Attribute Contract Registry.

### Attribute contract and configuration

The Authorization Service needs to know which attributes are required for each resource kind and action. I'd keep this information in its configuration and policy lifecycle. I don't think a separate Attribute Contract Registry is required here.

**roles** — Type: Principal. Authoritative source: Enterprise IdP.

**department** — Type: Principal. Authoritative source: HR System.

**clearance_level** — Type: Principal. Authoritative source: Enterprise IAM.

**employment_status** — Type: Principal. Authoritative source: HR System.

**network_zone** — Type: Environment. Authoritative source: Trusted request context.

**classification_level** — Type: Resource. Authoritative source: VectorDB metadata.

**document_owner** — Type: Resource. Authoritative source: Approved ingestion metadata.

**policy_ids** — Type: Resource. Authoritative source: VectorDB metadata.

These are illustrative examples. I wouldn't treat them as a mandatory enterprise-wide attribute list.

For every attribute, I'd define its meaning, type, source, freshness rule, and missing-value behavior. If a required attribute is unavailable or can't be verified, the condition must fail safely. The system mustn't remove the condition and return more data.

If a rule is added for another resource property, I'd first extend and test the ingestion metadata schema before allowing the rule to be used.

### Logical ABAC architecture

~~~mermaid
flowchart LR
    A[Policy Management UI] --> B[Policy Administration API / PAP]
    B --> C[(Policy Store)]
    C --- D[Policy Decision Point / PDP]

    E[AI Gateway and RAG API / PEP] <-->|Authorization request and plan| F[Authorization Service]
    F <-->|Policy evaluation| D

    B -.->|Versioned policy and contract lifecycle| G[Attribute Contract / Configuration]
    F -->|Resolve required attributes| G
    F <-->|Attribute enrichment| H[Policy Information Point / PIP]

    H --> I[Enterprise IdP]
    H --> J[HR System]
    H --> K[Enterprise Data Sources]

    classDef storage fill:#e8f0fe,stroke:#6484ba,color:#19365e
    classDef engine fill:#e2f3e5,stroke:#689b72,color:#234b2c
    classDef orchestration fill:#fff4d7,stroke:#c5a357,color:#594718
    classDef source fill:#efe5fc,stroke:#9980bd,color:#48346b

    class C storage
    class B,D,H engine
    class E,F,G orchestration
    class I,J,K source
~~~

The PAP manages the policy lifecycle. The Authorization Service determines which attributes are required and calls the PIP. In this architecture, the PIP is the Policy Information Point: It's the attribute-provider or attribute-integration role that retrieves and verifies values from trusted sources such as HR, IAM, the IdP, or other enterprise systems. The PDP evaluates the supplied context and active policies.

I wouldn't expect the PDP to know how to fetch data from HR or IAM systems. The PIP, or a configured enrichment layer, performs that integration, usually under the orchestration of the Authorization Service. The application or Authorization Service may implement the PIP directly, or it may call a separate PIP component.

Policy loading and refresh are separate lifecycle operations. At startup or after a policy update, the PDP loads a versioned policy bundle from GitHub, S3, or a dedicated database and prepares the active policy set in memory or a local cache. This is a cold-start or refresh process, whether the policy data is stored in S3, GitHub, or a database. It doesn't need to query the policy repository before every authorization request.

### ABAC authorization flow

~~~mermaid
sequenceDiagram
    autonumber
    participant G as AI Gateway / PEP

    box LightSteelBlue Enterprise Authorization Service
        participant A as Authorization API and Orchestrator
        participant I as PIP
        participant P as Policy Decision Point / PDP
        participant S as Policy Repository
    end

    participant E as Trusted Attribute Sources
    participant L as Audit Sink
    participant R as RAG Serving API / PEP

    Note over G,S: Scope: RBAC, ABAC, policy-based authorization, and explicit deny.

    rect rgb(226,238,255)
        Note over P,S: 1. Policy loading and refresh
        opt Startup or policy update
            P->>S: Load policies and schemas or receive a versioned bundle
            S-->>P: Active policies and schemas
            P->>P: Prepare active policy set
        end
        Note over P,S: This is independent of the request path.
    end

    rect rgb(255,244,215)
        Note over G,E: 2. Trusted context and enrichment
        G->>A: Resolve plan with identity, resource kind, and action
        A->>A: Validate context and resolve required attributes
        opt Required attributes are missing or stale
            A->>I: Enrich principal and environment context
            I->>E: Retrieve required attributes
            E-->>I: Authoritative values
            I-->>A: Verified attribute context
        end
        break Required context is missing or unverified
            A-->>G: Authorization failed
        end
        Note over I,E: Resource attributes remain in VectorDB metadata.
    end

    rect rgb(225,245,230)
        Note over A,P: 3. RBAC and ABAC evaluation
        A->>P: Evaluate plan with identity, attributes, resource kind, and action
        P->>P: Resolve policy scope and version
        P->>P: Resolve roles and applicable grants
        P->>P: Evaluate RBAC and ABAC conditions
        P->>P: Apply conflict rules and default deny
        P->>P: Generate resource access conditions
        P-->>A: Authorization plan or evaluation error
    end

    rect rgb(239,229,252)
        Note over A,L: 4. Normalize, fingerprint, and audit
        A->>A: Normalize product-specific result
        A->>A: Generate authorization scope fingerprint
        A->>L: Record decision and policy context
        alt Evaluation failed
            A-->>G: Authorization failed
        else No effective permissions
            A-->>G: Empty authorization scope
        else Effective permissions exist
            A-->>G: Plan, revisions, fingerprint, and decision ID
        end
    end

    rect rgb(222,244,244)
        Note over G,R: 5. Enforcement outside the Authorization Service
        alt Scope is empty or authorization failed
            G->>G: Block retrieval
        else Plan is valid
            G->>R: Query and trusted authorization plan
            R->>R: Validate plan and build mandatory VectorDB filter
            Note over G,R: Fail closed if a condition cannot be translated faithfully.
        end
    end
~~~

## 8. On-Demand Attribute Enrichment

I wouldn't ask an LLM to discover every possible attribute inside every document. The attributes to be considered should come from actual policy requirements.

I distinguish between:

- Principal and environment attributes: retrieved from appropriate sources, subject to being current and verified in the request context.
- Resource attributes: established during ingestion and recorded as approved VectorDB metadata.

For every attribute, the design should specify:

- meaning
- source
- data type
- unit, if applicable
- whether It's required or optional
- freshness
- how missing or null values are handled

The PIP, and any enrichment proxy, applies the mappings configured by the Authorization Service. It should return no more information than is needed for the current evaluation.

An LLM could help extract or classify attributes when deterministic methods aren't enough, but those results need the same evaluation and approval discipline as AI-assisted policy classification.

## 9. Authorization Plans, Normalization, and Scope Fingerprints

Most Authorization Services would return some kind of authorization plan describing which resources and conditions should be used for access. I'd keep this distinct from any list of document IDs that may form part of the plan. Document IDs alone aren't a safe retrieval plan.

The RAG Serving API converts the authorization plan into mandatory VectorDB filters.

~~~mermaid
flowchart LR
    A[Authorization Plan] --> B[Mandatory Access Control Filter]
    B --> C[(VectorDB)]
    Q[Query Embedding] --> C
    C --> D[Authorized Relevant Chunks]

    classDef auth fill:#e8f0fe,stroke:#6484ba,color:#19365e
    classDef result fill:#e2f3e5,stroke:#689b72,color:#234b2c
    class A,B auth
    class D result
~~~

An authorization plan can represent:

- Denied or empty scope: retrieval must be blocked.
- Conditional access: a mandatory resource condition must be translated into a filter.
- An unconditional allow: only within the requested resource kind and mandatory tenant or application boundaries.
- An evaluation error or unverified result: retrieval must fail closed.

If the VectorDB can't represent a condition correctly, the adapter mustn't silently drop that condition. Safe query-level filtering is an important requirement when selecting a VectorDB and authorization engine.

### Normalized authorization response

Different policy engines return different native outputs. It would be useful to normalize those outputs at the Authorization Service boundary.

**Decision and status** — Distinguishes allow, conditional, deny, and error.

**Principal, resource kind, and action** — Shows what the plan applies to.

**Allowed and denied policy IDs** — Supports the baseline policy filter.

**Resource conditions or authorized IDs** — Preserves product-specific authorization semantics.

**Effective context** — Carries tenant, application, exclusions, and other mandatory boundaries.

**Policy and context revisions** — Supports freshness checks.

**Scope fingerprint** — Isolates semantic cache entries and detects scope changes.

**Decision and correlation IDs** — Supports audit and traceability.

Normalization reduces direct dependencies on a particular vendor’s output. It doesn't add query-planning capabilities that the selected product doesn't have. The translation must preserve the security meaning of the native result.

### Scope fingerprint

A scope fingerprint is typically a deterministic hash of information defining the current authorization scope. It's useful for caching and detecting changes.

It may include:

- allowed and denied policy IDs
- effective groups, roles, and ABAC conditions
- relevant current context values
- policy, identity, and metadata revisions
- tenant, application, resource kind, and action

The fingerprint is only a summary of a trusted plan. It shouldn't replace token verification, plan integrity checks, freshness checks, or source-chunk authorization.

## 10. Policy and Permission Changes

Clearly I'd be reluctant to trigger full re-ingestion of all documents on every change to policies or other information affecting authorization. Changes to policies themselves are quite distinct from changes to documents.

**User, group, or role membership changes** — Recalculate authorization scope; embeddings normally don't change.

**Group or role policy grant/deny changes** — Update policy state; reindexing is normally unnecessary.

**Chunk reclassification** — Update chunk policy metadata and revision.

**Principal or environment attribute changes** — Refresh enrichment and authorization context.

**Resource attribute changes** — Update affected VectorDB metadata and revision.

**Content or security-boundary changes** — Recreate affected chunks and embeddings when necessary.

**Chunk deletion** — Remove the chunk or immediately stop access to it, then clean up the index.

Events could be published, for example, on Kafka or Redis Streams for policy changes, membership changes, attribute changes, reclassification, and chunk updates. However, event delivery can be delayed, duplicated, lost, or received out of order. Therefore, asynchronous invalidation isn't an instant revocation guarantee.

Appropriate version checking and defaulting to deny on error would continue to apply. For restrictive changes, I'd publish policy changes and invalidate the corresponding VectorDB entries in an order that avoids any unsafe window where they disagree.

For me, the most important cache control is source validation. During a cache hit, the system should verify current access to every source chunk and check content and authorization revisions when required.

## 11. Suggested Implementation Phases

I'd approach implementation in the following stages. There will be variations depending on the existing identity, policy, data-store, and RAG capabilities around the enterprise.

### Phase 1 — Basic Functionality

- Reusable policy catalog
- User, group, and role mapping
- Manual and rule-based classification
- Conditional AI-assisted classification with evaluation gates
- Human review and quarantine
- Permission-aware chunking
- Mandatory pre-filtered retrieval
- Authorization-aware semantic cache

No ABAC is needed here, although the system must of course be fail-safe, up-to-date, isolated per tenant, and check the origins of data in the cache from the beginning.

### Phase 2 — Robust Policies

- Policy and revision management
- Revoke semantics
- Source validation
- Audit
- Operational consistency
- High availability and disaster recovery
- Security and performance testing

### Phase 3 — ABAC extension

- Attribute contract and configuration
- On-demand PIP enrichment
- Resource metadata schema
- Query-plan translation
- Attribute freshness and lifecycle management

GraphRAG authorization should be treated as a separate workstream. Entity, edge, traversal, and derived-summary authorization create additional problems that aren't solved by chunk-level authorization alone.

## 12. Basic Acceptance Checklist

The first working version should be tested with:

- A document containing general, restricted, and management-only passages.
- Chunk boundaries and overlap that never cross authorization boundaries.
- Multiple policy labels with AND, OR, and explicit exclusion behavior.
- Empty scope, invalid token, unavailable PDP, missing metadata, and unsupported filters.
- Policy version changes, membership revocation, and chunk reclassification.
- Cache candidates whose source chunks are partly unauthorized.
- Tenant and application isolation.
- Citation and full-document access checks.
- ABAC missing, stale, invalid, or incorrectly typed attributes.
- Model, prompt, and document-type changes that affect the evaluation gate.
- Revocation during inference under Strict Security Mode.
- Authorization latency, VectorDB filter performance, and enrichment cost.

The policy tests and actual VectorDB pre-filter results should be compared. It's not enough to test the policy engine in isolation.

## 13. Things To Decide

Some decisions still need to be made as development proceeds:

1. What are the exact policy names and policy-combination semantics?
2. Which authorization engine and normalized plan format will be used?
3. How will policy storage, administration, audit retention, and deployment be handled?
4. What are the identity, policy, attribute, and chunk-metadata freshness contracts?
5. How will semantic cache keys, dependency indexes, invalidation, and source revalidation work?
6. In which business domains and document types is ABAC actually necessary?

I'd want to build a small proof of concept to inform these decisions, in addition to comparing product features.

## 14. Further Reading

Just a few useful resources to look at when developing this. Don't forget they aren't a product recommendation or a benchmark.

For RBAC/ABAC, PDP, PIP, and PEP integrations:

- [Cerbos Hub](https://docs.cerbos.dev/cerbos/latest/index.html)
- [OpenFGA](https://openfga.dev/docs/fga)
- [Apache Casbin](https://casbin.apache.org/)

For an enterprise-level IdP:

- [Keycloak](https://www.keycloak.org/)

Obviously there are many factors to consider when selecting a product, including function, license, support and how it can be deployed, all to be verified against up-to-date information.

## Closing Note

I don't believe all RAG systems would benefit, or be required, to implement highly sophisticated authorization. Ideally authorization should be applied as early as possible, before chunks are indexed and before the semantic cache is introduced. There are many ways data could leak if applied later, for example from surrounding chunks, the cache, references, or other context. I'd want to build a simple set of rules to apply to data, and extend with ABAC only as necessary. At all stages of loading data, retrieving it, caching, and returning to the user, authorization should be applied.


> Disclosure: While writing this article, I was assisted by AI, especially with English mistakes and some conceptual arguments.
