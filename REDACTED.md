Security-Aware Document Ingestion and RAG APIs at Enterprise Scale

This post aims to describe one possible approach to providing a "Security-Aware Document Ingestion and RAG API" at an enterprise scale.

In an enterprise scenario, it would be unlikely that we could rely solely on the happy path. Simply breaking up and embedding all documents will generally not meet the requirements of most enterprises. At the very least, we would want the ability to apply varying levels of granularity of permissions to individual documents, and likely also to specific sections or attributes within each document. So the task becomes much harder if we want our AI to act accordingly.

Below I outline some considerations when trying to provide this functionality. It goes without saying that I haven't implemented this particular solution myself, although I hope to do so at some point and report on my findings.

Those interested only in examples of document ingestion and RAG APIs should feel free to browse my code at https://github.com/tolga-kabadurmus/enterprise-rag.

1. Issues with the Happy Path

The happy path for ingesting documents and responding to queries would typically consist of:

1. Accept a document.
2. Extract the body of text.
3. Break up into a series of chunks.
4. Generate embeddings.
5. Persist in a vector DB.
6. Find relevant chunks in response to a query.
7. Pass to an LLM.

So far so good. This is very straightforward and logical for a POC. However, we make the implicit assumption that all the information contained in the documents can be made available to all users. This may be completely reasonable in many circumstances, but I would go as far as to say it's unacceptable within most enterprises.

It's very common for a single document to include information suitable for all users, some suitable only to certain groups, and some suitable only to selected individuals. Users will therefore require varying degrees of visibility over the different parts of a document. They may also wish to query information which they previously had access to, but now don't.

So we need to be sure that appropriate levels of authorization are applied throughout each stage:

document → section → chunk → vector search → assemble context → generate answer → cite sources

It's clearly undesirable to leave the determination of whether the user should be allowed access to any information until after it has been passed to the LLM. Equally unsatisfactory is to apply some level of authorization only to documents as a whole, potentially allowing unauthorized access to individual sections.

Thus authorization needs to be embedded into the overall data processing pipeline.

2. Authorization

I would advocate a policy-driven approach. Initially this could just be driven by user, group and role, with no need for more sophisticated ABAC. A summary of terminology used:

Fine-grained: apply to documents, individual sections, chunks, and so on.

RBAC: grant rights to a set of roles.

Group: grant rights to users in particular groups.

ABAC: evaluate various attributes of the subject, object, action and environment.

ReBAC: evaluate relationships between subjects, groups and objects.

Policy-driven: evaluate various policies.

Deny: explicitly deny access.

Default: deny if no applicable policies grant rights.

Fail closed: deny if insufficient information is available to evaluate policies.

Although fine-grained and ABAC are related, they are not equivalent. For instance, we may wish to apply different sets of policies to different chunks, which would constitute fine-grained authorization, regardless of whether any attribute values were considered.

ABAC concerns itself with what values are considered and how. The subject may have an attribute such as "Department", the object may have "Classification" and "Security Level", and there may be others dependent on the action being performed, for example. So continuing with our example of approving funds transfers, User A may be restricted to a maximum of 100,000 and User B up to 1,000,000. This would be determined by evaluating a combination of attributes of the subject and the object, and the amount of funds involved. Analogously, User A may be granted view access to a particular chunk while User B is not.

Policies

Rather than writing a unique set of rules for each chunk, there may well be a number of common sets of rules applicable. For example:

POLICY-GENERAL: applicable to the majority of information.

POLICY-RISK: applicable to higher risk information.

POLICY-MANAGEMENT: applicable to senior management only.

None of these ID names imply a parent-child relationship. There's no reason to assume that POLICY-MANAGEMENT would be above POLICY-GENERAL; what the IDs represent is up to the organization to decide.

Each chunk can be assigned one or many policy IDs. It will be up to each system to determine if this means:

OR: having access to any of the policies listed.

AND: having access to all of the policies listed.

Explicit deny: no matter what other rules apply, this specific user, group, or role will not be allowed.

An explicit deny at the global level should override any other combination of allows. Depending on your chosen engine, you may want to verify this.

3. Components

Although I've identified these areas as having certain functions, there's no requirement to implement them as individual services.

Enterprise Identity Provider
Provide an authenticated user, and return identities, groups, and roles.

AI Gateway
Validate requests, coordinate authorization, perform any required semantic caching, and return results.

Authorization Service
Verify that an appropriate level of trust has been established, invoke the appropriate PDP, normalize the response, generate a scope fingerprint, and log appropriate events.

PAP
Create, review, test, approve, and publish policies.

PDP
Evaluate policies against a request and return a decision, and potentially an authorization plan.

PIP
Return any needed attributes from trusted external systems, typically only applicable with ABAC.

PEP
Enforce the decision returned by the PDP. There may well be a PEP function performed by the AI Gateway and the RAG API.

VectorDB
Store vectors, chunks, and other metadata relating to access control, and apply mandatory filters to all queries.

RAG API
Convert the authorization plan returned by the PDP to a set of filters on the VectorDB, perform retrieval, rerank, and assemble context.

Semantic Cache
Cache responses and the scope under which they were authorized, plus any dependencies.

Audit
Record all authorization decisions and all significant events relating to the life cycle of policies, taking care not to store excessive sensitive information.

I think it's important to decouple the PDP from the rest of the Authorization Service. The PDP simply evaluates policies. Everything else, including verifying inputs, adding further context, normalizing outputs, and defining the output format, belongs in the Authorization Service.

4. Apply permissions to documents as ingested

4.1. Classify as much as possible prior to indexing

It's desirable to have some idea of what policies apply to individual sections, or even smaller units, within a document, prior to indexing.

Some possibilities:

1. Manual assignment by the author, reviewer or some other party.

2. Assign using rules applicable to the type and subject matter of the document.

3. Use an AI model to make suggestions.

Suggestions made by an AI model should be treated as recommendations only. So, for example, the model might indicate a section should be protected using POLICY-RISK, but this would have to be approved by appropriate processes.

There may well be little benefit, and considerable cost, in running an LLM against every chunk to attempt to classify it. I would apply such an approach selectively, subject to an appropriate evaluation gate and level of detail.

4.2. Evaluation and manual intervention

It's insufficient to run a model once and decide it's 'good enough'. It should be evaluated and monitored for its entire lifetime. I would perform an initial evaluation of the model and prompts, and repeat as any of these changed:

- Type and subject matter of documents processed.

- Languages processed.

- Version of the model.

- Version of the prompts.

- Degree of risk associated with incorrect classification.

Evaluation should include a measure of both false allows and false denies. A false allow could result in unwanted disclosure, so this needs particular attention. Also monitor for model drift, changes to types of documents processed, addition of languages or subject matter areas, production failures, and changes to relevant policies.

If at any time it appears the model is performing below an acceptable level, I would suspend or limit AI classification pending investigation. I don't want the system to proceed unchecked with a sub-standard model.

If the AI model fails to meet acceptable levels, I would suppress this information and raise an appropriate operational alert. I don't want to assume the classification is correct.

If any combination of the methods above produces conflicting or uncertain results, I would pass these to a process to resolve. Documents involving a high degree of risk could be held for manual review.

A checkpoint would be persisted against the affected document only. All other jobs should continue. Once the document has been approved, amended, or denied, all subsequent processing can pick up from this point. Content which remains unapproved or denied should be quarantined and not indexed.

4.3. Permission-aware chunking

It is necessary to know the authorization scope(s) applicable to a document prior to determining how it will be chunked.

It is undesirable for any single chunk to span more than one authorization scope. Overlap between adjacent chunks should similarly fall within a single scope. A user could otherwise potentially obtain unauthorized information by accessing an overlapping region.

Embeddings should only be calculated once the appropriate authorization scope has been applied to each chunk.

4.4. Ingestion flow

5. Permission-aware RAG serving and semantic cache

I would expect that an appropriate authorization scope would apply to any data returned to satisfy a query, right up to and including the response returned to the user. That is, data should only be retrieved that lies within the applicable authorization scope(s).

I would expect the following sequence:

1. The user is authenticated, typically via a token provided with the request. A corresponding identity context would be established.

2. Appropriate scope(s) would be determined and returned to the Gateway as part of an effective authorization plan.

3. A search would be made of available semantic caches within the appropriate scope(s).

4. Where an appropriate candidate is found, checks would be made that the user has appropriate access rights to all documents and data required to construct the response.

5. In the absence of an appropriate candidate, or if the candidate was out-of-date or otherwise inaccessible, retrieval would proceed.

6. An updated, current, integrity-protected version of the effective authorization plan would be passed to the RAG API.

7. The RAG API would generate appropriate VectorDB filters.

8. VectorDB would return only those documents and data falling within the relevant scope(s).

9. Reranking and combination would be applied only to this subset of documents.

10. The LLM would then be provided only with documents falling within the appropriate scope(s).

It is desirable to distinguish various error conditions, including lack of authentication, lack of appropriate authorization, empty authorization scope, and absence of documents within the appropriate scope. None of these conditions should result in an unrestricted search. That is, retrieval should fail closed if the authorization plan cannot be applied.

Controls on use of semantic cache

Clearly it is insufficient merely to determine if there is a sufficiently close match to some previously- cached query. Additional information should be included as part of the key, for example:

- a "fingerprint" of the applicable authorization scope(s)

- tenant, application

- model, knowledge-base context

- applicable policies and revision levels of documents

All documents and other information required to construct the cached response should be identified and stored. Where appropriate, access rights to each would again be verified at time of retrieval.

Time-to-live values and event-based invalidation may be helpful, but neither provides complete assurance. Documents may be updated, removed, or reassigned to different scope(s). It would be possible for a cached response to contain incorrect information, even though it has not exceeded its time-to-live.

Similar checks would apply to any previews, citations and links included with the response.

Responses returned to other users, even with identical scope fingerprints, should not normally be shared, if they contain information specific to the original user.

6. Authorization Service (ABAC-free)

I would base this on known users, groups and roles, reusable policies, explicit allow and deny, and at least one search filter.

There would be no ABAC capability. No properties of the user, such as their department, security clearance or other environment factors, would be considered.

With just one PDP, the Gateway would probably want to invoke it directly. But I would continue to use an Authorization Service if I wanted a generic, product-agnostic interface to the authorization functionality, consistent responses, logging, calculation of scope fingerprints, or a single point for adding further attributes.

At a minimum, the response from the Authorization Service should provide all the information necessary to allow or deny combinations of policies, deny certain sections of data, respect boundaries between tenants, and apply at least one VectorDB search filter.

I wouldn't want the Authorization Service to create further rules to deny data beyond what was returned by the PDP.

7. Authorization Service (ABAC)

This builds on the previous model by adding further attributes, dependent on properties of the user, resource and so on, to determine whether access is allowed. For example, a section may be protected by POLICY-GENERAL, but only users from a particular department, country, employed and suitably cleared may be allowed. The classification of a document may be held as metadata in the VectorDB, and the user's department held elsewhere, such as in an HR system.

In our money transfer scenario, we may wish to consider properties of the user (such as role, clearance), properties of the resource (such as amount) and properties of the action (such as type). All these may be considered in determining whether the policy applies.

Clearly there are many situations where it would be desirable to use such attributes. On the other hand, I don't think there would be a desire to consider all possible properties of documents or other data as potential authorization attributes. It would be difficult and undesirable to allow an unbounded number of unknown attributes.

As discussed above, for each type of resource and action, I would want to specify all the attributes that may be relevant. I don't think it would be desirable to have a separate Attribute Contract Registry.

Some sample attributes and sources:

roles (user) from Enterprise IdP
department (user) from HR System
clearance_level (user) from Enterprise IAM
employment_status (user) from HR System
network_zone (environment) from Trusted request context
classification_level (resource) from VectorDB metadata
document_owner (resource) from Approved ingestion metadata
policy_ids (resource) from VectorDB metadata

Again, this is just illustrative; there would be no requirement to hold all these as enterprise-wide attributes. For each attribute I would also specify:
a definition of its meaning;
the type;
the source;
how often the attribute should be refreshed;
what to do if the attribute is not available or cannot be verified. Clearly, in this case, the rule should fail, and the data should not be returned.

If a rule were added to consider another property of a resource, I would first want to extend and test the ingestion metadata before allowing the rule to be used.

PAP would continue to control policies. The Authorization Service would determine what attributes were needed and invoke one or more PIPs. These would typically be responsible for retrieving and verifying the appropriate values from various sources around the enterprise (HR, IAM, IdP, and so on). The PDP would then apply the rules to the combined set of attributes and active policies.

I would expect most PDPs not to know how to retrieve data from external systems. The PIPs, or some other layer, would do so, typically driven by the Authorization Service. The application itself could be responsible for providing some attributes.

Policy refresh involves retrieving a set of policies (typically as a single file) from a source such as GitHub or S3, and loading into memory or some local store. This could occur on first invocation of the PDP, and at any time thereafter if policies were changed. There would be no requirement to read policy information on every request.

8. Attribute discovery

I don't think it would be desirable or feasible to use an LLM to identify all possible attributes of data. Clearly the set of attributes to be considered would depend on the applicable policies.

I distinguish between:

attributes relating to the user and the environment: these would be retrieved from appropriate sources, subject to being up-to-date and held in the verified request context;

attributes relating to the resource: these would be established on ingestion and recorded as metadata in the VectorDB.

Each attribute should have associated information specifying:

meaning
source
data type
units, if applicable
whether required or optional
how fresh the information needs to be
how to handle missing or null values.

The PIP, and any enrichment proxy, will apply whatever mappings are returned from the Authorization Service, and should return no more information than is needed for the current evaluation.

An LLM could be useful in determining and classifying various attributes, but subject to the same level of scrutiny over the results as for policy classification.

9. Authorization Plan and Normalization

Most Authorization Services would return some sort of Authorization Plan detailing the various sets of resources and conditions on which to base access. I would make a point of distinguishing between this and any set of document IDs that may form part of a plan.

This would then be converted by the RAG Serving API to appropriate VectorDB filters.

The Authorization Plan could consist of any combination of:

a 'deny' decision, that is no documents should be retrieved.
one or more sets of documents subject to some condition(s).
one or more sets of documents unconditionally.
an error or other indeterminate status, so no documents should be retrieved.

Any combination of these. Where any conditions cannot be expressed in terms of the available features of the target VectorDB, the appropriate adapter should raise an error, since the ability to apply appropriate filtering is an important criterion to consider when choosing a VectorDB and Authorization Service.

Common authorization response format

A wide variety of formats can be returned from various types of policy engine. It would be useful to normalize this to some degree at the Authorization Service level.

Fields
Decision status: allow, conditional, deny, error.
Principal, Resource kind, Action.
Allow, Deny sets of policies.
Set of documents or other resource- specific information.
Other information defining the scope of authorization, such as tenant, application, exclusions, and so on.
Revisions for policies, identities and metadata.
Scope fingerprint.
Decision ID and any correlation ID.

Clearly this serves to minimize direct dependencies on any particular vendor's output. However care should be taken to ensure no features are added to a given product via this mapping. At minimum the security implications of the original result should be preserved.

Scope fingerprint

This is typically a hash of some combination of information defining the current scope. It is useful for caching and detecting changes.

It may consist of any combination of:

Allow and deny policies.
Effective groups, roles and other ABAC attributes.
Other current contextual information.
Revisions of policies, identities and metadata.
Tenant, application, resource kind, action.
Again, it is just a summary of information in the plan, and so should not be relied upon to determine authorization status. Appropriate token verification, check of plan validity, freshness and source chunk authorization would all still be required.

10. Policy changes

Clearly I would be reluctant to trigger full re-ingestion of all documents on any change to policies or other information affecting authorization. Changes to policies themselves are quite distinct from changes to documents.

Type of change Action

Changes to users, groups and roles Recalculate scope. No re-ingestion expected, so no effect on existing embeddings.
Changes to policies granted or denied to groups and roles Recalculate policy state. Again no effect expected on existing embeddings.
Reclassification of documents Change relevant information and increment revision.
Changes to information about principals or environment Recalculate enrichment information.
Changes to information about documents Change relevant information and increment revision.
Changes to actual document content or security boundaries Re-ingest and re-embed as required.
Deletion of documents Delete document(s) and clear from index.
Events could be published, for example on Kafka or Redis Streams, for any of these. However there may be various issues with delivering such events reliably and in order to all relevant components. So there is no assurance of immediate revocation.

Appropriate version checking, and defaulting to deny on error, would continue to apply. Where appropriate I would order publication of changes to policies and corresponding invalidation of VectorDB entries so as to minimize any period where they were inconsistent.

I think it is most important to check whether the user has current authorization to each individual source document, and to version check as appropriate, on cache hit.

11. Stages of implementation

I would approach implementation in the following stages:

12.

I'd split things up like this. Obviously there will be variations depending on existing capabilities and systems around identity, policies, data stores, RAG, etc.

Phase 1: basic functionality

* common set of policies
* map users, groups, roles
* classify manually, with rules
* classify using AI, gated
* human to review, isolate
* split data into appropriately sized and permissioned pieces
* filter results retrieved
* cache, with permissions taken into account

(No ABAC needed here, although the system should of course be fail-safe, up-to-date, isolated per tenant, and check origins of data in the cache).

Phase 2: robust policies

* create and manage policies, versions
* remove access
* check origins of data
* log activity
* ensure all components act consistently
* provide HA, backup
* test for security, speed

Phase 3: ABAC

* define attributes, how they will be supplied
* fetch additional attributes as required
* define attributes applicable to resources
* translate queries
* manage attributes, update frequency
* authorizing graph structures is another area requiring specific consideration

12. Basic acceptance criteria

Test with:
* document with general, sensitive and top secret sections
* chunks and overlaps none crossing over to other permission levels
* various combinations of policies applied to a chunk, including AND, OR, and EXCLUDE
* no policies applied, bad credentials, PDP down, no associated metadata, other bad query parameters
* policies updated, users removed, chunks re-classified
* data from the cache, where some source chunks are unauthorized
* different tenants, different applications
* individual references to documents and to whole documents
* missing, stale, bad or wrong-type attributes
* various model versions, prompts, document types that may affect gating
* revoke access while processing, in Strict mode
* time to authorize, efficiency of filtering from VectorDB, time to enrich

Also check against expected results from the policies, and from querying VectorDB directly. Just verifying the policy evaluation is insufficient.

13. Things to decide

Some things to decide as development proceeds:
* range and meaning of policies
* PEP, and form of query plan
* storing, managing, logging, retaining and distributing policies
* lifetimes of identities, policies, attributes and chunk metadata
* keys, dependencies, updating and re-validating sources, for the cache
* where ABAC would be useful

I would want to build a simple PoC to inform these decisions, in addition to looking at features.

14. Further reading

Just a few useful resources to look at when developing this:

For implementing various forms of access control:
* Cerbos Hub
* OpenFGA
* Apache Casbin

For an IdP suitable for large organizations:
* Keycloak

Obviously there are many factors to consider when selecting a product, including function, license, support and how it can be deployed, all to be verified against up-to-date information.

Endnote

I don't believe all RAG systems would benefit, or be required, to implement highly sophisticated authorization. Ideally authorization should be applied as early as possible, ideally when loading data and creating the cache. There are many ways data could leak if applied later, for example from surrounding chunks, the cache, references, or other context. I would want to build a simple set of rules to apply to data, and extend with ABAC only as necessary. At all stages of loading data, retrieving it, caching, returning to the user, authorization should be applied.

(Disclaimer: I've used AI to correct some grammar and help form a few arguments.)