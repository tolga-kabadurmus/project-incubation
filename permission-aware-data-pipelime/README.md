# PROJECT #1 — AI Unstructured Data Ingestion and Serving Pipeline

**Architecture compact / savepoint:** 30 Aralık 2026  
**Odak:** Enterprise Fine-Grained Data Authorization  
**Durum:** Conceptual architecture — ürün seçimi ve implementasyon henüz yapılmadı.

Bu README, çalışmanın devamında referans alınacak mimari kararları, bileşen sorumluluklarını, best practice'leri ve üzerinde uzlaşılan Mermaid diyagramlarının güncel kavramsal sürümlerini bir arada tutar. Açıklamalar Türkçe, diyagram terminolojisi İngilizcedir.

## İçindekiler

1. [Amaç ve kapsam](#1-amaç-ve-kapsam)
2. [Authorization model ve temel kavramlar](#2-authorization-model-ve-temel-kavramlar)
3. [Permission-Aware Data Ingestion](#3-permission-aware-data-ingestion)
4. [Permission-Aware RAG Serving ve Semantic Cache](#4-permission-aware-rag-serving-ve-semantic-cache)
5. [Enterprise Authorization Service — ABAC hariç](#5-enterprise-authorization-service--abac-hariç)
6. [Enterprise Authorization Service — ABAC dahil](#6-enterprise-authorization-service--abac-dahil)
7. [On-Demand Attribute Enrichment](#7-on-demand-attribute-enrichment)
8. [Authorization plan, normalization ve scope fingerprint](#8-authorization-plan-normalization-ve-scope-fingerprint)
9. [Policy ve permission değişikliklerinin yönetimi](#9-policy-ve-permission-değişikliklerinin-yönetimi)
10. [Ürün alternatifleri ve seçim kriterleri](#10-ürün-alternatifleri-ve-seçim-kriterleri)
11. [Uygulama yol haritası ve kabul kriterleri](#11-uygulama-yol-haritası-ve-kabul-kriterleri)
12. [Referanslar ve devam notu](#12-referanslar-ve-devam-notu)

---

## 1. Amaç ve kapsam

Kurum içinde dağınık halde bulunan çok dilli (Türkçe, İngilizce, Fransızca vb.) ve farklı formattaki (PDF, DOCX, HTML vb.) dokümanların ortak bir VectorDB üzerinde indekslenmesi ve ortak bir RAG Serving arayüzünden sorgulanması amaçlanmaktadır.

**Temel problem:** Aynı dokümanın farklı pasajlarına farklı personel gruplarının erişebilmesi. Doküman seviyesindeki yetkilendirme tek başına yeterli değildir. Yetki, passage/section ve nihayetinde chunk düzeyinde korunmalıdır.

Bu çalışmada ingestion, embedding, retrieval ve LLM implementasyonunun ayrıntılarından çok erişim kontrolünün tasarımına odaklanılmıştır. Referans bir VectorDB olarak Qdrant düşünülebilir; mimari mümkün olduğunca product-agnostic kalacaktır.

| Kapsam | Karar |
|---|---|
| Conventional VectorDB RAG | Başlangıç modeli |
| Passage/chunk-level authorization | Temel gereksinim |
| Policy-Based Authorization + RBAC + group-based authorization + Explicit Deny | Başlangıç mimarisi |
| ABAC | Ayrı, genişletilmiş tasarım olarak ele alındı. İlk faza alınması zorunlu değil. |
| Attribute enrichment | ABAC fazında, on-demand model |
| Ayrı Attribute Contract Registry | Eklenmeyecek. Gereksinimler ve kaynak eşleştirmeleri Authorization Service konfigürasyonunda tutulabilir. |
| GraphRAG | Ertelendi. Entity, edge, traversal ve derived summary authorization ayrı ele alınacak. |
| Authorization engine seçimi | Açık; OpenFGA, Apache Casbin ve Cerbos PDP shortlist'te. |
| Kod geliştirme / deployment | Bu çalışmanın kapsamı dışında. |

## 2. Authorization model ve temel kavramlar

### 2.1. Fine-Grained Authorization, RBAC ve ABAC

| Kavram | Anlamı |
|---|---|
| Fine-Grained Authorization | Erişim kontrolünün granularity'si: document, passage, chunk veya daha küçük kaynak düzeyi. |
| RBAC — Role-Based Access Control | Yetkilerin rollere bağlanması ve kullanıcıların roller üzerinden yetkilendirilmesi. |
| Group-Based Authorization | Enterprise IdP veya yetki sistemindeki grup üyeliği üzerinden erişim. |
| ABAC — Attribute-Based Access Control | Principal, resource, action ve environment attribute'ları üzerinden koşullu erişim. |
| ReBAC — Relationship-Based Access Control | User, group ve resource arasındaki ilişkiler üzerinden erişim (ör. owner, member, viewer). |
| Policy-Based Authorization | Yetkilendirme mantığının tanımlı politikalarla yönetilmesi; RBAC, ABAC ve diğer modellerle birlikte kullanılabilir. |
| Explicit Deny | Belirli bir kapsam için açık erişim engeli. Hedef mimaride deny override davranışı deterministik ve test edilmiş olmalıdır. |
| Default Deny | Açık ve geçerli bir izin yoksa erişim verilmemesi. |
| Fail Closed | Yetki bilgisi eksik, doğrulanmamış, güncel değil veya güvenilir şekilde uygulanamıyorsa erişimin engellenmesi. |

Fine-grained ve ABAC eş anlamlı değildir. Örneğin, RBAC ile bir dokümanın her chunk'ına ayrı policy atanarak fine-grained erişim sağlanabilir. ABAC ise erişim kararının hangi veriler/koşullar üzerinden hesaplandığını tanımlar.

### 2.2. Reusable Access Policy IDs

Kurum veya iş alanı genelinde reusable access policy catalog oluşturulması önerilir:

- `POLICY-GENERAL`
- `POLICY-RISK`
- `POLICY-MANAGEMENT`

Bunlar örnek authorization resource ID'leridir; zorunlu olarak hiyerarşik clearance seviyeleri değildir. Kontrolsüz/public erişim sağlayan bir policy varsayılan olarak tanımlanmamalıdır. Böyle bir ihtiyaç varsa anlamı ve kapsamı açıkça belirlenmelidir.

Her chunk bir veya birden fazla Access Policy ID ile etiketlenebilir. Çoklu etiketlerin **AND/OR** semantiği açıkça tanımlanmalıdır. Örneğin:

- OR: İki policy'den en az birine izin yeterli.
- AND: Tüm gerekli policy'lere izin olmalı.
- Explicit exclusion: İzinli policy'ye sahip olsa bile belirli bir user/group/role için erişim engellenebilir.
- Global deny/exclusion, alternatif allow yollarından da bypass edilememelidir. Ürünün doğal deny davranışının hedef kurumsal modele uyduğu varsayılmamalıdır.

Document ve chunk ID'leri VectorDB'de kalabilir. Authorization sisteminde her chunk için ayrı kayıt oluşturulması zorunlu değildir; reusable policy'ler işlevsel erişim kaynakları olarak modellenebilir.

### 2.3. VectorDB ile Authorization Service ilişkisi

| Metadata / veri | Sorumluluk |
|---|---|
| Document ID, Chunk ID, parent ve source reference | VectorDB / ingestion |
| Access Policy ID(s) ve combination semantics | VectorDB / approved classification |
| Explicit chunk/group/role exclusions | VectorDB metadata veya eşdeğer, zorunlu authorization mekanizması |
| User/group/role-to-policy assignments | Authorization Service / PDP'nin yetki modeli |
| Principal attributes (ABAC) | Enterprise authoritative sources / PIP |
| Resource attributes (ABAC) | Ingestion tarafından doğrulanmış VectorDB chunk metadata'sı |
| Policy/assignment ve metadata revision bilgileri | Yetki ve veri katmanlarının tutarlı versioning mekanizması |

Doküman düzeyinde ayrıca bir kısıt varsa bu kısıt chunk düzeyindeki izinle ortadan kaldırılamaz. Zorunlu tenant, domain ve application sınırları her erişim filtresinin parçası olmalıdır.

### 2.4. Bileşen sözlüğü

| Bileşen | Görev ve sorumluluk |
|---|---|
| Enterprise Identity Provider (IdP) | Authentication, OIDC/OAuth2 token, doğrulanmış principal, group/role claims. |
| AI Gateway | Authentication ve authorization orchestration çağrıları, semantic cache kontrolü, yanıt teslimi. PEP görevini de üstlenir. |
| Enterprise Authorization Service | Ürün bağımsız authorization API, trusted context validation, gerekli enrichment, PDP çağrısı, sonuç normalizasyonu, scope fingerprint ve audit. |
| PAP — Policy Administration Point | Policy'lerin oluşturulması, değiştirilmesi, onaylanması, test edilmesi ve yayınlanması. Policy Management UI veya API ile erişilebilir. |
| PDP — Policy Decision Point | Policy Evaluation Engine; access decision veya sorgulanabilir authorization plan üretir. |
| PIP — Policy Information Point | Güvenilir enterprise kaynaklarından gerekli authorization attribute'larının doğrulanarak toplanması. ABAC fazında devreye girer. |
| PEP — Policy Enforcement Point | Kararın uygulanması. Gateway cache ve response kontrolünü yapar; RAG Serving API zorunlu VectorDB filtresini uygular. |
| Policy Repository / Store | Policy definitions, role/group assignments (ürün modeline göre), schemas ve version bilgileri. |
| Attribute Contract / Configuration | ABAC için resource/action bazında hangi principal/environment attribute'larının gerekli olduğu, kaynak eşleştirmeleri, tip ve güncellik kuralları. Ayrı registry/microservice zorunlu değil. |
| Enterprise Data Sources | IdP, HR System, IAM, directory ve yetkili domain sistemleri. Keycloak tek PIP kaynağı olmak zorunda değil. |
| Policy Resolution & Approval | Ingestion sırasında policy önerileri arasındaki çakışmaları çözer, insan onayı ve karantina süreçlerini yönetir. Runtime PDP ile aynı sorumluluk değildir. |
| VectorDB | Content chunks, embeddings ve erişim metadata'sını depolar; güvenlik filtresiyle arama yapar. |
| RAG Serving API | Authorization plan'ı zorunlu filtreye dönüştürür, retrieval + rerank + context assembly yapar. |
| Semantic Cache | Yetki kapsamına göre izole edilmiş response, source chunk IDs ve revision bilgilerini saklar. |
| LLM | Yalnızca yetkili context üzerinden cevap üretir. Erişim kararını kendisi vermez. |
| Audit Sink | Authorization decisions, policy changes, çağrı ve revision bilgilerini kaydetmeye yönelik audit hedefi. Hassas attribute'lar ve prompt/context gereksiz yere loglanmamalıdır. |

Bu bileşenler **mantıksal sorumluluklardır**. Hepsini ayrı microservice olarak geliştirmek gerekmez. Bir ürün birden fazla sorumluluğu karşılayabilir.

## 3. Permission-Aware Data Ingestion

### 3.1. Classification yaklaşımları

| Yöntem | Ingestion içindeki konum | Best practice |
|---|---|---|
| Manual Classification | Document owner, bölüm/pasaj seviyesinde önceden tanımlar. Pipeline mevcut tanımları alır. | Manuel tanım otomatik olarak diğer kuralları bypass etmez; kurumsal zorunlu kısıtlar korunur. |
| Rule-Based Classification | Parsing sonrasında kurumsal/domain kurallarını çalıştırır. | Deterministik, test edilebilir, düşük maliyetli ve öncelikli yöntem. |
| AI-Assisted Classification | Manuel ve rule-based sonuçlar yeterli değilse koşullu LLM çağrısı. | LLM policy önerir, authoritative authorization decision vermez. |

LLM ile her chunk için zorunlu classification yapılması maliyetli ve gereksizdir. Gerekli durumlara sınırlamak, uygun candidate scope/passage seçmek ve evaluation gate uygulamak esastır. Parsing için Docling adaydır; ingestion teknolojisi bu çalışmada detaylandırılmamıştır.

### 3.2. Evaluation Gate ve Human-in-the-Loop

- Evaluation, doküman türü/domain, desteklenen dil ve model/prompt versiyonu gibi ilgili kombinasyonlarda yapılır.
- Policy önerilerinin güvenilirliği, false-permit ve false-deny riskleri ile ölçülür. Modelin kendi confidence beyanı tek başına yeterli değildir.
- Evaluation kabul eşiğinin altında veya mevcut değilse AI classification devre dışı kalır ve alarm üretilir.
- Manual/Rule-Based/AI sonuçları Policy Resolution & Approval aşamasında birleştirilir.
- Çakışma, belirsizlik veya high-risk durumunda human review gerekir; güvenli otomatik çözüm mümkünse onay otomatik tamamlanabilir.
- Sadece ilgili doküman `Pending Review` durumuna alınır. Checkpoint persist edilir, diğer ingestion işleri devam eder.
- Onay/düzeltme/ret sonrasında pipeline checkpoint'ten devam eder.
- Onaylanmamış veya policy'si çözülemeyen içerik indekslenmez; karantinaya alınır.

### 3.3. Permission-Aware Chunking

İndeksleme öncesinde pasajların erişim sınırları kesinleşmelidir. Tek chunk farklı erişim seviyelerindeki içerikleri karıştırmamalı; overlap da authorization boundary'yi geçmemelidir. Embedding, onaylanmış chunk ve metadata üzerinden üretilir.

### 3.4. Sequence diagram — ingestion

```mermaid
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
        Note over U,M: 1. Document Onboarding & Parsing
        opt Manual classification provided by document owner
            U->>M: Assign access policies to sections or passages
        end
        U->>I: Submit document for ingestion
        I->>I: Parse document and extract content sections
    end

    rect rgb(255,244,215)
        Note over I,R: 2. Manual & Rule-Based Classification
        I->>M: Retrieve existing manual policy assignments
        M-->>I: Manual Classification Results (if available)
        I->>R: Apply enterprise data classification rules
        R-->>I: Rule-Based Classification Results
    end

    rect rgb(225,245,230)
        Note over I,A: 3. AI-Assisted Classification & Evaluation Gate
        opt Additional classification required
            I->>A: Check evaluation status for document type<br/>and model/prompt version
            alt Evaluation approved and acceptance criteria met
                A->>A: Infer passage-level access policies using LLM
                A-->>I: Policy Recommendations + Confidence Estimates
            else Evaluation unavailable or below acceptance threshold
                A-->>I: Skip AI classification and raise an alert
            end
        end
        Note over I,A: AI-assisted classification is conditional.<br/>Unresolved policy assignments require review.<br/>LLM recommendations are not authoritative access decisions.
    end

    rect rgb(239,229,252)
        Note over U,P: 4. Policy Resolution & Human-in-the-Loop Approval
        I->>P: Submit classification results
        P->>P: Resolve policy conflicts and assess uncertainty
        alt Human review required
            P-->>I: Suspend document processing
            I->>I: Persist checkpoint (Pending Review)
            P->>U: Request human review
            Note over I,P: Only the affected document is suspended.<br/>Other ingestion jobs continue independently.
            U-->>P: Approve / Modify / Reject
            P-->>I: Final Policy Assignments + Approval Status
            I->>I: Resume processing from checkpoint
        else Automated policy resolution successful
            P-->>I: Approved Access Policy Assignments
        end
    end

    rect rgb(222,244,244)
        Note over I,V: 5. Permission-Aware Chunking & Vector Indexing
        alt Access policies approved
            I->>I: Permission-Aware Chunking
            Note over I,V: Chunk boundaries must respect access policy boundaries.<br/>Chunk overlap must not cross authorization boundaries.
            I->>I: Generate embeddings
            I->>V: Upsert Chunk + Embedding + Access Policy IDs + Metadata
            V-->>I: Indexing Completed
        else Access policies rejected or unresolved
            I->>I: Quarantine document without indexing
        end
    end
```

## 4. Permission-Aware RAG Serving ve Semantic Cache

### 4.1. Runtime akışın esasları

1. Gateway, token'ı doğrular ve güvenilir identity context elde eder. Token doğrulama mevcut IdP mekanizmasına göre local JWT signature/claim verification veya introspection olabilir.
2. Enterprise Authorization Service, principal ve action/resource kapsamı için efektif authorization plan üretir.
3. Yetki kapsamı, güncellik ve data/security partition bilgileriyle semantic cache lookup yapılır. Cache adayının tüm source chunks'larına güncel erişim doğrulanır.
4. Cache miss veya yetkisiz/stale cache adayı RAG retrieval'a düşer; yalnızca cache yetkisizliği, kullanıcının tüm sorguya yetkisiz olduğu anlamına gelmez.
5. Gateway, integrity-protected, güncel ve güvenilir authorization plan'ı RAG Serving API'ye iletir. RAG Serving bunu zorunlu VectorDB filtresine dönüştürür.
6. VectorDB yalnızca hem erişilebilir hem ilgili candidate chunks'ı döndürür. Reranking ve context assembly bu güvenli küme üzerinde yapılır.
7. LLM'e yalnızca yetkili context verilir.
8. Opsiyonel Strict Security Mode, inference sırasında gerçekleşen revoke olaylarına karşı kaynak erişimini yanıt tesliminden önce tekrar kontrol eder. Streaming yapılmış token'lar geri alınamaz; strict mode'da gerekirse buffering gerekir.
9. Cache'e yanıt, tüm kaynak chunk ID'leri, source/content ve authorization revision'ları ile scope kaydedilir. Citation erişimi de aynı yetki kapsamına tabidir.

**5. adım ile 12. adım arasındaki ilişki (sequence diagram):** 5. adımda genellikle tek tek erişilebilir chunk ID'leri değil, hangi koşulları sağlayan chunk'ların erişilebilir olacağı belirlenmiştir. 12. adımda plan RAG Serving API'ye aktarılır. 13. adımda filtre oluşturulur, 14. adımda filtered vector search yapılır ve 15. adımda gerçek candidate chunk'lar gelir. OpenFGA gibi ID listesi temelli bir ürün seçilirse planın temsil biçimi farklı olabilir.

Authentication/authorization failure, no effective permissions ve no relevant authorized context birbirinden ayrılmalıdır. Boş scope veya çevrilemeyen filtre, hiçbir durumda unrestricted search başlatmamalıdır. Error durumunda fail closed uygulanır.

### 4.2. Sequence diagram — runtime RAG

```mermaid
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
        Note over U,P: 1. Authentication & Authorization
        U->>G: Query + Access Token
        G->>ID: Validate identity and access token
        ID-->>G: Authenticated Identity Context
        G->>P: Resolve effective access permissions
        P-->>G: Effective Authorization Plan<br/>+ Policy Version + Scope Fingerprint
        break Authentication or authorization fails
            G-->>U: Access Denied
        end
        Note over G,P: Empty scope or invalid plan must never allow unrestricted retrieval.
    end

    rect rgb(255,244,215)
        Note over G,C: 2. Authorization-Aware Semantic Cache
        G->>C: Semantic lookup within authorization scope
        C-->>G: Cache Candidate or Cache Miss
        opt Cache candidate found
            G->>P: Validate all source chunk permissions and revisions
            P-->>G: Cache Authorization Decision
        end
        break Authorized Cache Hit
            G-->>U: Cached Response
        end
        Note over G,C: Cache miss or unauthorized cache candidate<br/>falls back to the RAG retrieval flow.
    end

    rect rgb(225,245,230)
        Note over G,V: 3. Permission-Aware Retrieval
        G->>R: Query + Trusted Authorization Plan
        Note over G,R: Authorization plan must be integrity-protected and current.<br/>Reject invalid or unverified plans.<br/>No redundant authorization service call is required.
        R->>R: Build mandatory access control filter<br/>and generate query embedding
        R->>V: Filtered Vector Search<br/>(Query Embedding + Mandatory Access Control Filter)
        V-->>R: Authorized Candidate Chunks
        Note over R,V: Apply access control within the search query.<br/>Fail closed if the plan cannot be translated faithfully.<br/>No separate chunk authorization lookup is required<br/>if policy consistency and freshness are guaranteed.
        break No authorized and relevant context found
            R-->>G: No Relevant Context Found
            G-->>U: No Relevant Context Found
        end
    end

    rect rgb(239,229,252)
        Note over R,L: 4. RAG Response Generation
        R->>R: Rerank candidates and assemble context
        R->>L: Query + Authorized Context
        L-->>R: Generated Response
        R-->>G: Response + All Context Chunk IDs + Revisions
    end

    rect rgb(252,231,231)
        Note over G,P: 5. Optional Final Authorization Check
        opt Strict Security Mode
            Note over G,P: Mitigates permission revocation during inference.<br/>Previously streamed tokens cannot be recalled.
            G->>P: Revalidate source chunk access permissions
            P-->>G: Final Authorization Decision
            break Access revoked or cannot be verified
                G-->>U: Suppress Response
            end
        end
    end

    rect rgb(222,244,244)
        Note over G,C: 6. Cache Population & Response Delivery
        G->>C: Store response + Authorization Scope<br/>+ Source Chunk IDs + Revisions
        G-->>U: Response and Authorized Citations
    end
```

### 4.3. Semantic Cache — gerekli güvenlik kontrolleri

- Cache lookup partition/key: authorization scope fingerprint, tenant/application ve ilgili model/knowledge-base context. Semantik benzerlik tek başına yeterli değildir.
- Cache kaydı yalnızca citations değil, LLM'in kullandığı **tüm kaynak chunk'ların** ID'lerini ve ilgili revision/dependency bilgilerini taşımalıdır.
- Cache hit sırasında kaynaklara güncel erişim doğrulanamıyorsa cached response teslim edilmez. Doğrulama güncel chunk-to-policy metadata'sına güvenilir erişim gerektirir; yalnızca eski policy ID'leri veya scope fingerprint yeterli değildir.
- Source content değişmiş, silinmiş veya reclassified olmuşsa cached response da stale olabilir.
- TTL ve event-driven invalidation performans ve operasyon için faydalıdır; tek başına güvenlik garantisi değildir.
- Model response, citation preview veya tam doküman linki üzerinden yetki sınırı bypass edilememelidir.
- Scope fingerprint aynı olsa bile kullanıcıya özel içerik veya farklı data context içeren response'lar otomatik olarak paylaşılmamalıdır.

## 5. Enterprise Authorization Service — ABAC hariç

Başlangıç modeli kapsamında sadece doğrulanmış user/group/role kimliği, reusable access policy assignments, RBAC, deterministic allow/deny semantics ve zorunlu search filter kullanılır. Domain-specific attribute extraction, PIP enrichment ve ABAC devre dışıdır.

### 5.1. Doğrudan PDP entegrasyonu veya Authorization Service

Basit senaryoda Gateway doğrudan PDP'ye çağrı yapabilir. Ancak product abstraction, ortak authorization response contract, audit, cache fingerprint veya ileride ABAC enrichment sorumlulukları açısından üst katman yararlı olabilir.

```mermaid
flowchart LR
    G[AI Gateway / PEP] <-->|Authorization API| P[Policy Decision Point / PDP]
    P --- S[(Policy Store)]

    classDef engine fill:#e2f3e5,stroke:#689b72,color:#234b2c
    classDef storage fill:#e8f0fe,stroke:#6484ba,color:#19365e
    class P engine
    class S storage
```

**Authorization Service, PDP değildir.** PDP'yi kullanan product-agnostic API ve orchestration layer'dır. Tek bir seçilmiş PDP kullanılıyor ve gereken fonksiyonlar Gateway'de karşılanıyorsa ayrı service zorunlu değildir.

### 5.2. Logical architecture — policy management

```mermaid
flowchart LR
    A[Policy Management UI] --> B[Policy Administration API / PAP]
    B --> C[(Policy Store)]
    C --- D[Policy Decision Point / PDP]
    E[AI Gateway and RAG Serving API / PEP] <-->|Authorization Request / Access Plan| F[Enterprise Authorization Service]
    F <-->|Policy Evaluation| D

    classDef storage fill:#e8f0fe,stroke:#6484ba,color:#19365e
    classDef engine fill:#e2f3e5,stroke:#689b72,color:#234b2c
    classDef orchestration fill:#fff4d7,stroke:#c5a357,color:#594718
    class C storage
    class B,D engine
    class E,F orchestration
```

Policy Administration UI opsiyonel bir arayüzdür; mevcut ürün, API ya da GitOps üzerinden bu sorumluluk karşılanabilir. PAP ve PDP birbirinden farklı kavramlardır. PDP karar verir, PAP policy yaşam döngüsünü yönetir.

### 5.3. Sequence diagram — RBAC + Policy-Based Authorization

```mermaid
sequenceDiagram
    autonumber
    participant G as AI Gateway / PEP
    box LightSteelBlue Enterprise Authorization Service (Product-Agnostic)
        participant S as Authorization API
        participant E as Policy Evaluation Engine (PDP)
        participant P as Policy Repository
    end

    Note over G,P: Scope: Policy-Based Authorization + RBAC + Explicit Deny.<br/>Attribute-Based Access Control (ABAC) is explicitly out of scope.<br/>Components represent logical responsibilities, not separate microservices.

    rect rgb(226,238,255)
        Note over G,S: 1. Authorization Request & Identity Context Validation
        G->>S: Resolve Authorization Scope<br/>(Trusted Identity Context + Action: read)
        S->>S: Validate caller, identity context integrity and freshness
        break Identity context invalid or unverified
            S-->>G: Authorization Failed (Fail Closed)
        end
        Note over G,S: Use verified user, group and role IDs.<br/>No domain-specific attributes are evaluated.
    end

    rect rgb(255,244,215)
        Note over S,P: 2. Policy Resolution
        S->>E: Resolve effective permissions for user, groups and roles
        E->>P: Retrieve applicable role/group assignments and allow/deny rules
        P-->>E: Policy Assignments + Policy Version
        Note over E,P: Logical policy access may be served by the active policy cache.
        break Policy data unavailable or invalid
            E-->>S: Authorization Failed
            S-->>G: Authorization Failed (Fail Closed)
        end
    end

    rect rgb(225,245,230)
        Note over S,P: 3. Effective Permission Evaluation
        E->>E: Resolve role inheritance and applicable read grants
        E->>E: Apply explicit deny overrides and default deny
        E->>E: Compute Effective Allowed Policy IDs + Denied Policy IDs
        Note over E,P: Access Policy IDs are reusable logical resources.<br/>Document and chunk IDs remain in the VectorDB.<br/>Policy conflicts are resolved deterministically.
        E-->>S: Authorization Scope + Policy Version + Effective Group/Role IDs
    end

    rect rgb(222,244,244)
        Note over G,S: 4. Authorization Decision & Scope Delivery
        S->>S: Generate Authorization Scope Fingerprint<br/>and record authorization audit event
        alt Effective scope is not empty
            S-->>G: Allowed Policy IDs + Denied Policy IDs<br/>+ Effective Groups/Roles + Policy Version + Scope Fingerprint
        else No effective read permissions
            S-->>G: Empty Authorization Scope (No Resource Access)
        end
        Note over G,S: The PEP enforces policy combinations (AND/OR),<br/>explicit chunk-level exclusions and mandatory VectorDB filtering.<br/>An empty scope must never trigger an unrestricted search.
    end
```

Bu diyagram yalnızca effective authorization plan üretimini gösterir. Semantic cache source validation ve opsiyonel final authorization check için ayrı source-specific authorization API/operation sağlanması gerekebilir. Explicit deny ve role inheritance davranışları seçilen motorun özelliklerine uygun modellenip test edilmelidir; PEP karardan bağımsız yeni yetki kuralları uydurmaz.

## 6. Enterprise Authorization Service — ABAC dahil

ABAC kapatılmış başlangıç modeline ek olarak, domain-specific koşullar ve dinamik principal/resource/environment attribute'ları ile daha esnek yetkilendirme yapılabilir.

### 6.1. Neden ABAC ve fine-grained aynı şey değil?

Örneğin bir dokümanın pasajı `POLICY-GENERAL` ile etiketlenebilir, ancak yalnızca belirli birim, coğrafya, clearance veya diğer iş alanı koşullarını sağlayan personelin görmesi istenebilir. İşlem yapma yetkisi ve doküman okuma yetkisi her zaman aynı değildir; birinin diğerini kısıtlaması ancak açıkça tanımlanmış business/security policy ile gerçekleşir.

ABAC bu koşulların değerlendirilmesini sağlar. Ancak her dokümanda keşfedilebilecek sınırsız iş kavramını otomatik olarak authorization attribute'ına dönüştürmek enterprise ölçekte yönetilemez. Sadece gerçek policy gereksinimi olan attribute'lar, doğrulanmış anlamı, tipi ve kaynağı ile modele alınmalıdır.

### 6.2. Attribute Contract / Configuration

Her resource kind ve action için policy ile uyumlu gerekli attribute'lar ve kaynak eşleştirmeleri tanımlanır. Yeni, ayrı bir Attribute Registry servisi veya veritabanı açılması kararlaştırılmamıştır.

| Örnek attribute | Type | Authoritative source |
|---|---|---|
| roles | Principal | Enterprise IdP |
| department | Principal | HR System |
| clearance_level | Principal | Enterprise IAM |
| employment_status | Principal | HR System |
| network_zone | Environment | Trusted request context |
| classification_level | Resource | VectorDB metadata |
| document_owner | Resource | Approved ingestion metadata |
| policy_ids | Resource | VectorDB metadata |

Bunlar örneklerdir; mandatory enterprise attribute listesi olarak kabul edilmemelidir. ABAC policy tanımları, kullanılan attribute'lar, kaynakların güvenilirliği, tipler ve required/optional semantiği konfigürasyonla uyumlu olmalıdır. Enrichment ihtiyacı konfigürasyon veya policy lifecycle ile belirlenir; PIP kendi başına gereken attribute'ları otomatik keşfetmek zorunda değildir.

Özellikle yeni policy için yeni resource attribute gerekiyorsa ilgili ingestion metadata schema ve mevcut chunk metadata'sı da güncellenmelidir. Böyle bir policy gerekli veriler güvenilir hale gelmeden aktive edilmemelidir.

### 6.3. Enterprise Attribute Registry, PAP, PIP, PDP, PEP ilişkisi

- **PAP** policy yaşam döngüsünü yönetir; yeni policy ile birlikte attribute contract/schema da versiyonlanmalı ve uyumluluğu test edilmelidir.
- **Authorization Service** gerekli attribute'ları belirler, PIP'i çalıştırır ve PDP'ye enriched context iletir.
- **PIP** doğrudan veya enrichment proxy aracılığıyla doğru kaynaklardan gerekli bilgileri toplar.
- **PDP** yalnızca kendisine sağlanan context ve aktif policy'lerle karar/plan üretir. Ürün aksi yönde özel bir entegrasyon sağlamıyorsa, PDP'nin HR/IAM gibi sistemlere kendiliğinden gidip veri toplaması varsayılmamalıdır.
- **PEP** authorization plan'ı uygular. Resource içeriğine ve metadata'sına ilişkin bilinmeyen koşullar query planning yaklaşımında filtre olarak korunur.

### 6.4. Flowchart — logical architecture with ABAC

Bu diyagramda Attribute Contract / Configuration, Authorization Service'in bir iç konfigürasyonudur. Ayrı registry/store veya ayrı network servisi değildir. PAP ile konfigürasyon bağlantısı policy-contract uyumlu yönetimini ifade eder. PIP için isteğe bağlı bir enrichment-layer ürünü olarak Cerbos Synapse örnek gösterilebilir.

```mermaid
flowchart LR
    A[Policy Management UI] --> B[Policy Administration API / PAP]
    B --> C[(Policy Store)]
    C --- D[Policy Decision Point / PDP]

    E[AI Gateway and RAG Serving API / PEP] <-->|Authorization Request / Access Plan| F[Authorization Service]
    F <-->|Policy Evaluation| D

    B -.->|Versioned policy and contract lifecycle| G[Attribute Contract / Configuration]
    F -->|Resolve Required Attributes| G
    F <-->|Attribute Enrichment| H[Policy Information Point / PIP]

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
```

Renkler: mavi = policy storage, yeşil = authorization components, sarı = orchestration/configuration/enforcement, mor = authoritative attribute sources.

### 6.5. Policy Loading & Refresh

Cerbos PDP gibi ürünler kendi configurable policy storage mekanizmasına sahip olabilir. Storage backend olarak local disk, Git, blob storage, dinamik veritabanı veya merkezi policy distribution yaklaşımı tercih edilebilir. Mutable database backend ile Admin API üzerinden runtime policy değişikliği mümkün olabilir.

**Policy Loading & Refresh request path üzerinde her sorguda çalışması gereken bir işlem değildir.** Startup veya policy update sırasında çalışan ayrı bir policy lifecycle sorumluluğudur. Bu nedenle son karara göre ABAC sequence diagram'ında ayrı renkli blok olarak korunmuştur. Policy erişimi ve refresh mekanizması ürün ve storage modeline bağlıdır. Uygulamanın ayrıca her authorization request öncesinde refresh tetiklemesi gerekmez.

### 6.6. Sequence diagram — Enterprise Authorization Service with RBAC + ABAC

Son mutabakata göre Attribute Contract Registry eklenmedi, attribute enrichment Authorization Service'e taşındı, policy loading/refresh korundu, Cerbos Synapse yalnızca PIP enrichment proxy örneği olarak gösterildi. Policy evaluation ve authorization plan terminolojisi ürün bağımsızdır. Normalize/fingerprint adımlarının amaçları `Note over` ile açıklandı.

```mermaid
sequenceDiagram
    autonumber
    participant G as AI Gateway / PEP

    box LightSteelBlue Enterprise Authorization Service
        participant A as Authorization API and Orchestrator
        participant I as PIP (e.g. Cerbos Synapse)
        participant P as Policy Decision Point / PDP
        participant S as Policy Repository
    end

    participant E as Trusted Attribute Sources
    participant L as Audit Sink
    participant R as RAG Serving API / PEP

    Note over G,S: Scope: RBAC + ABAC + Policy-Based Authorization + Explicit Deny.<br/>Components represent logical responsibilities, not separate microservices.

    rect rgb(226,238,255)
        Note over P,S: 1. Policy Loading and Refresh
        opt Startup or policy update
            P->>S: Load or refresh policies and attribute schemas<br/>or receive a versioned policy bundle
            S-->>P: Active Policy Definitions and Schemas
            P->>P: Prepare and cache active policy set
        end
        Note over P,S: Policy loading is independent of the authorization request path.<br/>Policies are not fetched from the repository for every request.
    end

    rect rgb(255,244,215)
        Note over G,E: 2. Trusted Authorization Context and Attribute Enrichment
        G->>A: Resolve Authorization Plan<br/>(Trusted Identity Context + Resource Kind + Action)
        A->>A: Validate identity context and resolve required attributes

        opt Required attributes not already available or current
            A->>I: Enrich Principal and Environment Context
            I->>E: Retrieve required attributes
            E-->>I: Authoritative Attribute Values
            I-->>A: Verified Attribute Context
        end

        break Required context missing or unverified
            A-->>G: Authorization Failed (Fail Closed)
        end

        Note over A,I: Attribute requirements and source mappings<br/>are managed through Authorization Service configuration.
        Note over I,E: Resource attributes remain in VectorDB metadata.<br/>Only principal and environment attributes are enriched.
    end

    rect rgb(225,245,230)
        Note over A,P: 3. RBAC and ABAC Policy Evaluation
        A->>P: Evaluate Authorization Plan<br/>(Principal + Roles + Attributes + Resource Kind + Action)

        P->>P: Resolve applicable policy scope and version
        P->>P: Resolve role inheritance and applicable grants
        P->>P: Evaluate RBAC grants and ABAC conditions
        P->>P: Apply configured policy conflict resolution<br/>and default deny
        P->>P: Generate resource access conditions

        Note over A,P: Individual chunk attributes are not fetched by the PDP.<br/>Resource-dependent conditions are preserved<br/>in the authorization plan.

        P-->>A: Authorization Plan or Evaluation Error
    end

    rect rgb(239,229,252)
        Note over A,L: 4. Authorization Decision and Audit Logging

        A->>A: Normalize product-specific authorization result
        Note over A: Convert PDP-specific outputs into a standardized<br/>authorization response contract to avoid vendor coupling.
        A->>A: Generate Authorization Scope Fingerprint
        Note over A: Generate a deterministic hash of effective permissions<br/>for authorization-aware semantic cache isolation<br/>and permission change detection.
        A->>L: Record authorization decision and policy context

        alt Authorization evaluation failed
            A-->>G: Authorization Failed (Fail Closed)
        else No effective access permissions
            A-->>G: Empty Authorization Scope
        else Effective access permissions available
            A-->>G: Authorization Plan + Policy Version<br/>+ Scope Fingerprint + Decision ID
        end
    end

    rect rgb(222,244,244)
        Note over G,R: 5. Authorization Enforcement (Outside Authorization Service)

        alt Authorization failed or scope is empty
            G->>G: Block retrieval
        else Valid Authorization Plan available
            G->>R: Query + Trusted Authorization Plan
            R->>R: Validate authorization context
            R->>R: Translate authorization plan into<br/>mandatory VectorDB access control filter

            Note over G,R: Fail closed if any authorization condition<br/>cannot be translated faithfully.<br/>Mandatory tenant boundaries must always be enforced.
        end
    end
```

Bu sequence diagram plan çözümleme ve cache miss sonrası retrieval enforcement bağlamını gösterir; cache hit ve source revalidation akışları Bölüm 4'te çizilmiştir. Policy'yi değiştiren işlemler ile policy evaluation ayrı lifecycle'lardır. Başarısız isteklerin ve yetki reddinin audit kayıtları da tutulmalıdır (diyagramda okunabilirlik için tüm error path'lerde ayrı audit arrow çizilmemiştir).

## 7. On-Demand Attribute Enrichment

### 7.1. Attribute yelpazesinin yönetimi

Her dokümanın içindeki potansiyel attribute'ları LLM ile her chunk için keşfetmek gerekmez ve böyle bir yaklaşım tek başına güvenilir ABAC sağlamaz. İş alanı tarafından tanımlanmış gerçek erişim koşulları temel alınmalıdır.

- Principal/environment attribute'ları: on-demand PIP çağrısı ile trusted sources üzerinden alınır. Zaten doğrulanmış ve güncel context'te mevcut olan bilgi yeniden toplanmaz.
- Resource attribute'ları: ingestion sırasında onaylanmış schema ve extraction/classification mekanizması ile VectorDB metadata'sına yazılır.
- LLM yalnızca rule-based/manual yöntemler yeterli değilse attribute extraction veya policy classification önerileri için kullanılabilir. Yetkilendirme verisi kalite/evaluation ve approval süreçlerinden geçirilmelidir.
- Her yeni attribute için anlam, kaynak, tip, unit (gerekiyorsa), required/optional statüsü, güncellik ve eksik/null davranışı tanımlanır.
- Resource attribute metadata'sı eksik veya güvenilmezse ilgili koşul güvenli biçimde başarısız olmalıdır; predicate'in kaldırılıp izinsiz sonuç döndürülmesine izin verilmemelidir.

### 7.2. PIP ve kurumsal veri kaynakları

Enterprise IdP (ör. Keycloak), kimlik, rol ve grup bilgilerinin authoritative kaynağı olabilir. Ancak bütün business/domain attribute'ları IdP'de tutmak zorunlu veya her zaman uygun değildir. HR, IAM, directory ve ilgili domain systems kendi sorumluluğundaki güvenilir attribute'ları sağlar.

PIP veya enrichment proxy, hangi kaynaktan hangi veriyi alacağını Authorization Service konfigürasyonundan bilir. Cerbos Synapse bu enrichment katmanı için örnek bir üründür; kendi başına kurumsal attribute source discovery veya otomatik policy-contract yönetimi sağladığı varsayılmamalıdır.

### 7.3. Sequence diagram — attribute discovery and enrichment

```mermaid
sequenceDiagram
    autonumber
    participant G as Policy Enforcement Point / PEP
    participant A as Authorization Service
    participant C as Attribute Contract / Configuration
    participant I as Policy Information Point / PIP
    participant E as Enterprise Data Sources
    participant P as Policy Decision Point / PDP
    participant V as VectorDB

    rect rgb(226,238,255)
        Note over G,C: 1. Attribute Requirement Resolution
        G->>A: Request Authorization Plan<br/>(Principal + Resource Kind + Action)
        A->>C: Resolve required principal and environment attributes
        C-->>A: Required attributes and source mappings
    end

    rect rgb(255,244,215)
        Note over A,E: 2. Attribute Enrichment
        opt Required attributes not already available or current
            A->>I: Enrich authorization context
            I->>E: Fetch required attributes
            E-->>I: Authoritative attribute values
            I-->>A: Verified attribute context
        end

        break Required attributes missing or unverified
            A-->>G: Authorization Failed (Fail Closed)
        end

        Note over I,E: Collect only required principal and environment attributes.<br/>Resource attributes are already indexed in VectorDB.
    end

    rect rgb(225,245,230)
        Note over A,P: 3. Policy Evaluation
        A->>P: Evaluate authorization plan with enriched context
        P->>P: Evaluate RBAC and ABAC policies
        P-->>A: Authorization Plan
        A-->>G: Effective Authorization Plan
    end

    rect rgb(239,229,252)
        Note over G,V: 4. Authorization Enforcement
        alt Authorization plan valid and faithfully translatable
            G->>G: Translate and validate mandatory access control filter
            G->>V: Filtered Vector Search
            V-->>G: Authorized and Relevant Chunks
        else Plan denied, invalid or not translatable
            G->>G: Block retrieval
        end
    end
```

Bu diyagramda Attribute Contract / Configuration bir **logical configuration responsibility** olarak gösterilmiştir. Son uygulama tasarımı, ayrı bir Attribute Contract Registry eklenmesini gerektirmez. PEP bu özet akışta Gateway ve RAG Serving API'nin ortak sorumluluğunu temsil eder.

## 8. Authorization plan, normalization ve scope fingerprint

### 8.1. Authorization Plan ile gerçek erişilebilir chunk'ların farkı

Authorization Service, örneğin `document_chunk` resource kind için read/view action'ına uygun izin koşullarını döndürür. PDP'nin her chunk'ı tek tek bilmesi veya VectorDB'yi sorgulaması gerekmez (query planning/metadata-filter modeli).

RAG Serving API, policy IDs, explicit denials, ABAC koşulları ve diğer zorunlu sınırları VectorDB'nin native filter semantiğine çevirir.

```mermaid
flowchart LR
    A[Authorization Plan] --> B[Mandatory Access Control Filter]
    B --> C[(VectorDB)]
    Q[Query Embedding] --> C
    C --> D[Authorized Relevant Chunks]

    classDef auth fill:#e8f0fe,stroke:#6484ba,color:#19365e
    classDef result fill:#e2f3e5,stroke:#689b72,color:#234b2c
    class A,B auth
    class D result
```

Authorization plan aşağıdakilerden biri olabilir (ürüne/adapter'a bağlı, normalize edilmiş kavramlar):

- **Denied / Empty Scope:** retrieval engellenir.
- **Conditional:** resource-access condition veya yetkili ID setinden zorunlu filtre oluşturulur.
- **Unconditional Allow:** sadece istenen resource kind/action ve zorunlu tenant/application sınırları içinde erişim.
- **Evaluation Error / Unverified:** fail closed.

Authorization plan, sonucun tüm güvenlik koşullarını korumalıdır. Qdrant veya seçilen VectorDB'de bir condition'ın semantiği eksiksiz temsil edilemiyorsa condition sessizce atılmamalıdır. Ürün/adapter seçiminin temel şartı safe query-level filtering kabiliyetidir.

### 8.2. Normalize product-specific authorization result

PDP'nin native response formatını ortak kurumsal Authorization Response Contract'a çevirir.

| Ürün | Örnek native output yaklaşımı |
|---|---|
| Cerbos | PlanResources koşul ağacı (AST), veya belirli kaynaklar için CheckResources kararı |
| OpenFGA | ListObjects ile authorized object IDs, Check ile kaynak/ilişki bazlı decision |
| Casbin | Policy modeline göre enforcement decision; effective scope çıkarımı için uygun custom orchestration gerekebilir |

Bu işlemle Gateway/RAG Serving API'nin seçilen ürüne doğrudan bağımlılığı azaltılır. Normalizasyon ürünün sağlamadığı query planning kabiliyetini kendiliğinden yaratmaz. Yetki semantiği kaybolmamalıdır.

### 8.3. Generate Authorization Scope Fingerprint

Effective authorization scope'un deterministik fingerprint/hash değeri üretilir. Özellikle authorization-aware semantic cache partitioning, permission scope isolation ve permission change detection için kullanılır.

Örnek kapsama dahil edilebilecek bilgiler:

- Allowed/denied policy IDs, effective groups/roles (scope'a etkili olanlar).
- Effective ABAC conditions ve bunların referans aldığı güncel context değerleri.
- Policy ve authorization-relevant revision/version bilgileri.
- Tenant, application, resource kind/action ve diğer güvenlik sınırları.

Kanonik/deterministik temsil kullanılmalıdır. Fingerprint, güvenilir authorization plan'ın güvenli bir özeti olabilir; kimlik doğrulamasının, imzanın veya güncel source authorization kontrolünün yerine geçmez. Planın bütünlüğü, kaynak bağlamı ve freshness ayrıca doğrulanmalıdır.

### 8.4. Önerilen normalized response contract — kavramsal alanlar

| Alan | Amaç |
|---|---|
| Decision / Status | Allow, Conditional, Deny, Error ayrımı |
| Principal / Resource Kind / Action | Planın hangi kapsam için hesaplandığı |
| Allowed / Denied Policy IDs (uygunsa) | Başlangıç RBAC/Policy-Based filtreleme |
| Resource Access Conditions veya Authorized IDs | Product-dependent çıktıların eksiksiz normalized temsili |
| Effective Authorization Context | Zorunlu tenant, exclusion ve policy semantiği |
| Policy / Context Revision ve Freshness | Geçerlilik ve güncellik kontrolü |
| Scope Fingerprint | Cache isolation ve scope change detection |
| Decision ID / Correlation ID | Audit ve traceability |

Bu bir product-agnostic conceptual contract'tır; bir ürünün native API formatı veya hazır implementasyonu değildir.

## 9. Policy ve permission değişikliklerinin yönetimi

### 9.1. VectorDB etkisi

Her yetki güncellemesi için dokümanın ingestion pipeline'ı baştan çalıştırılmak zorunda değildir.

| Değişiklik | Yetki sistemi | VectorDB | Embedding |
|---|---|---|---|
| User/group membership/role değişikliği | Identity ve authorization scope güncellenir. | Genellikle işlem gerekmez (resource assignment değişmediyse). | Gerekmez. |
| Group/role-to-policy grant/deny değişikliği | Policy store/model güncellenir. | Chunk policy assignment değişmediyse gerekmez. | Gerekmez. |
| Chunk-to-policy reclassification | Gerekirse policy mapping güncellenir. | Chunk payload ve revision güncellenir. | Content ve chunk boundaries aynıysa gerekmez. |
| ABAC principal/environment attribute değişikliği | On-demand enrichment/cache freshness güncellenir. | Resource metadata değişmediyse gerekmez. | Gerekmez. |
| ABAC resource attribute değişikliği | Policy uyumluluğu kontrol edilir. | İlgili chunk metadata ve revision güncellenir. | Content ve chunk boundaries aynıysa gerekmez. |
| Chunk content veya security boundary değişikliği | Policy resolution yeniden yapılabilir. | Etkilenen chunk'lar yeniden oluşturulur. | Etkilenen chunk'lar yeniden embed edilir. |
| Doküman/chunk silinmesi | İlgili policy/relationship bağlantıları gerekiyorsa temizlenir. | Chunk kaldırılır veya erişim durdurulur. | Kalıcı içerik silme ve index cleanup. |

### 9.2. AI Gateway Semantic Cache etkisi

Yetki değişikliklerinin yayılımında event-driven invalidation (örn. Kafka veya Redis Streams) kullanılabilir:

- Policy changed / membership changed
- Attribute changed
- Document reclassified
- Chunk modified / removed

Event consumer, etkilenen authorization plan cache'lerini geçersizleştirebilir ve kaynak chunk veya policy ID üzerinden semantic cache invalidation yapabilir. Bu olaylar örnek mantıksal event türleridir; belirli bir event bus seçimi yapılmamıştır.

Ancak distributed event delivery eventual-consistency oluşturabilir. Event kaybı, gecikme, duplicate event ve out-of-order update olasılıkları hesaba katılmalıdır. **Asenkron event invalidation tek başına anlık revocation garantisi değildir.** Bu nedenle current identity/permission/metadata version doğrulaması ve fail-closed davranışı gerekir. Policy ve VectorDB metadata değişiklikleri arasında tutarsız güvenlik penceresi oluşmaması için restrictive değişikliklerde güvenli publication/invalidation sıralaması veya geçici erişim engeli uygulanabilir.

Semantic cache hit sırasında güncel source-chunk authorization ve content revision kontrolü yapılması, eski izinli cevabın yeni yetkisiz kapsamda sunulmasını önlemeye yönelik temel kontroldür.

## 10. Ürün alternatifleri ve seçim kriterleri

### 10.1. Enterprise Identity Provider

| Aday | Değerlendirme |
|---|---|
| Existing Enterprise IdP / AD-backed OIDC | Kurumun mevcut kimlik ve access-token ekosistemiyle entegrasyon öncelikli. |
| Keycloak | Open-source, on-premise OIDC/SSO, group/role yönetimi için güçlü aday. |
| Red Hat build of Keycloak | Kurumsal destek ve OpenShift uyumu için değerlendirilebilir. |
| authentik | Alternatif open-source IdP. |
| PingFederate, Microsoft Entra ID vb. | Enterprise alternatifleri; on-prem, cloud, lisans ve entegrasyon kısıtları değerlendirilmelidir. |

IdP'nin authentication ve principal identity rolü vardır. Tüm business/resource attribute'ların kaynağı olması beklenmemelidir. Enterprise IdP ve PDP farklı sorumlulukları yerine getirir.

### 10.2. PDP / Authorization Engine shortlist

| Kriter | Cerbos PDP | OpenFGA | Apache Casbin / PyCasbin |
|---|---|---|---|
| Temel yaklaşım | Policy-driven authorization | Zanzibar-style relationship model (ReBAC) | Model/policy tabanlı enforcement engine |
| RBAC | Güçlü | Role/group ilişkileri ile | Güçlü |
| ABAC | Native conditional policy değerlendirmesi | Belirli ABAC senaryoları contextual/conditional tuples ile | Model ve matcher koşulları ile |
| User-resource relationships | Principal/resource/context bilgisinin uygulama veya harici kaynaklarca sağlanması gerekebilir | Native relationship tuples/store | Policy model ve adapter üzerinden |
| Search authorization | PlanResources ile resource condition AST | ListObjects / Check ile erişilebilir resource ID'leri | Custom scope derivation / filter adapter gerekebilir |
| VectorDB integration | AST → native filter adapter | Örneğin reusable policy IDs → mandatory payload filter | Effective permission scope → mandatory payload filter |
| Runtime yaklaşımı | Stateless evaluation, configured policy storage | Authorization store + relationship queries | Embedded library veya server yaklaşımı |
| Python/FastAPI entegrasyonu | HTTP/gRPC SDK | HTTP/SDK | Python için PyCasbin doğal bir embedded alternatif |
| Policy management | Admin API (uygun storage ile), GitOps veya Cerbos Hub | Authorization model ve tuple management API; UI alternatifleri ayrı değerlendirilebilir | Adapter/model yönetimi ve custom administration gerekebilir |
| Audit / UI | Cerbos Hub merkezi yönetim ve gözlemlenebilirlik seçenekleri sunar; kullanım ve lisans doğrulanmalı | Log/audit entegrasyonu ve varsa yönetim UI'sı doğrulanmalı | Application-level audit ve yönetim katmanı daha fazla custom sorumluluk getirebilir |

**Henüz bir ürün seçilmedi.** Başlangıç modelinde ABAC kapalı olduğu için Cerbos'un query-plan/ABAC avantajının ağırlığı değişebilir. OpenFGA native relationship store ile özellikle user-group-policy ilişkisi için doğal seçenek olabilir. Casbin düşük bileşen sayısı ve mevcut Python/FastAPI ekosistemine yakınlığı nedeniyle değerlendirmede tutulmalıdır. Üç ürün aynı API ve output'u sunmaz; birebir interchangeable oldukları varsayılmamalıdır.

OPA ve SpiceDB ikincil alternatifler olarak incelenebilir. OSS core lisansları, commercial/support seçenekleri, güncel UI, audit retention ve enterprise deployment özellikleri procurement aşamasında resmi kaynaklar üzerinden yeniden doğrulanmalıdır.

### 10.3. Cerbos neden harici attribute/relationship bilgisine ihtiyaç duyabilir?

Cerbos PDP policy engine'dir, kurumun tüm kullanıcı-kaynak ilişkilerini veya business data'sını otomatik olarak tutan bir directory/relationship database değildir. Policy'leri kendi configurable policy store'da saklayabilir, ancak policy'nin ihtiyaç duyduğu principal/resource attribute ve relationship bilgisi uygulama veya authoritative source tarafından sağlanır.

Cerbos storage seçenekleri arasında disk, Git, blob storage, SQLite/PostgreSQL/MySQL ve Cerbos Hub ile dağıtım bulunabilir. Dinamik storage ve Admin API üzerinden yönetim, GitOps ve merkezi bundle distribution farklı deployment seçenekleridir; her policy'nin harici veritabanında tutulması şart değildir.

Cerbos Hub, policy lifecycle/dağıtım ve audit gibi platform yetenekleri sunabilir. Bu durum Hub'ın kendi başına universal Attribute Registry veya authoritative business attribute source olduğu anlamına gelmez. Cerbos Synapse, configurable enrichment proxy örneğidir; PIP sorumluluğunun gerçekleştirilmesine yardımcı olabilir.

### 10.4. PoC seçim kriterleri

- Resource-level ve reusable policy ID semantics.
- Multi-policy AND/OR, explicit deny override, policy inheritance, multi-role conflicts.
- Pre-filtered vector search, eksik/null metadata, tenant boundaries.
- Plan translation doğruluğu ve ifade kapsamı (AST / ID sets).
- High-cardinality policy/resource results için latency ve limits.
- Policy update / membership revoke / attribute freshness.
- Source-specific checks ve semantic cache validation.
- Admin API, UI, audit, versioning ve GitOps yetenekleri.
- OpenShift deployment, HA, DR, operational support ve lisanslama.

## 11. Uygulama yol haritası ve kabul kriterleri

### 11.1. Önerilen fazlar

| Faz | Kapsam |
|---|---|
| Phase 1 — Baseline | Policy catalog, user/group/role mapping, manual/rule-based/conditional AI classification, approval, permission-aware chunking, pre-filtered RAG, authorization-aware semantic cache. ABAC zorunlu değil. |
| Phase 2 — Policy lifecycle hardening | Policy/version management, revocation semantics, source validation, audit, operational consistency, HA/DR ve security testleri. Phase 1'de gereken temel fail-closed ve freshness kontrolleri ertelenmez. |
| Phase 3 — ABAC extension | Attribute contract/configuration, PIP on-demand enrichment, resource metadata schema, query planning/adapter, attribute lifecycle. |
| Future / separate workstream | GraphRAG authorization. |

Bu fazlama bir öneridir, kesin teslimat/implementasyon planı değildir. Proje #2 ve #3 ayrı ele alınacaktır.

### 11.2. Kritik kabul testleri

- Aynı dokümanda public/general, restricted ve management/risk pasajları olan örneklerle chunk separation.
- Overlap veya adjacent chunk expansion yoluyla yetkisiz bilgi sızıntısı olmaması.
- Multiple policy labels için AND/OR ve explicit exclusions, özellikle birden fazla role sahip principal.
- Empty scope, invalid token, unavailable PDP, missing metadata ve unsupported filter koşullarında fail closed.
- Policy version değişikliği, user/group membership revoke ve chunk reclassification sonrası eski plan/cache kullanımının engellenmesi.
- Cache adayında kullanılan tüm source chunks'a erişim doğrulaması; yetkisiz adayın retrieval fallback yapması.
- Tenant/application izolasyonu ve citation/full-document access kontrolü.
- ABAC için missing/invalid/stale principal attributes, resource attribute schema değişikliği ve type/units doğrulaması.
- Policy testleri ile gerçek VectorDB prefilter sonuçlarının eşleşmesi.
- Evaluation gate'in model/prompt/document type değişiklikleri ve yetersiz değerlendirme durumunda güvenli şekilde çalışması.
- Strict Security Mode seçildiğinde revocation-during-inference ve streaming/buffering davranışının test edilmesi.
- Authorization latency, vector filter performance ve PIP enrichment maliyetinin ölçülmesi.

### 11.3. Açık kararlar

1. Policy catalog'un kesin isimleri, grant hierarchy, combination/deny semantics.
2. Authorization product seçimi ve plan output/adapter modeli.
3. Policy management UI, audit retention, storage backend ve deployment yaklaşımı.
4. Identity, policy, attribute ve chunk metadata freshness/revision contract'ları.
5. Semantic cache key, dependency index, invalidation ve source revalidation uygulaması.
6. ABAC'ın hangi business domain ve document type'larda gerçekten gerekli olduğu.
7. GraphRAG ve diğer projelerin kapsamı; bu README'de açılmamıştır.

## 12. Referanslar ve devam notu

### 12.1. Resmi ürün referansları

Aşağıdaki bağlantılar önceki ürün incelemelerinde kullanılan veya ilgili resmi dokümantasyon girişleridir. Bu README bir güncel ürün benchmark'ı veya kesin lisans/feature taahhüdü değildir.

- [Cerbos PDP — Policies and schemas](https://docs.cerbos.dev/cerbos/latest/policies/schemas)
- [Cerbos PDP — Filtering resources by permission](https://docs.cerbos.dev/cerbos/latest/recipes/filtering-resources)
- [Cerbos PDP — Query plan adapters](https://docs.cerbos.dev/cerbos/latest/recipes/query-plan-adapters/)
- [Cerbos PDP — Storage configuration](https://docs.cerbos.dev/cerbos/latest/configuration/storage.html)
- [Cerbos PDP — Admin API](https://docs.cerbos.dev/cerbos/latest/api/admin_api)
- [Cerbos Synapse — Enrichment proxy](https://docs.cerbos.dev/synapse/latest/)
- [Cerbos Hub — Reliability](https://docs.cerbos.dev/cerbos-hub/reliability)
- [OpenFGA — Introduction](https://openfga.dev/docs/fga)
- [OpenFGA — API interactions](https://openfga.dev/docs/interacting/overview)
- [Apache Casbin](https://casbin.apache.org/)
- [Keycloak](https://www.keycloak.org/)

### 12.2. Compact/savepoint

Bu README, ilk compact kaydındaki ABAC'sız başlangıç tasarımı ile sonraki ABAC/PIP incelemesinin birleştirilmiş referansıdır. Öncelik: fine-grained authorization, basit ve güvenli enterprise mimari. ABAC genişletmesi anlaşılmış ve çizilmiştir, ancak Phase 1 için zorunlu hale getirilmemiştir.

Diyagramlar önceki onaylanan akışlardan güncellenerek alınmıştır: Ingestion, RAG Serving, RBAC-only service internals, ABAC logical architecture, ABAC service internals, On-Demand Attribute Enrichment, authorization filter ilişkisi, PDP/Authorization Service ayrımı. Gerekli düzeltmeler olarak product-agnostic isimlendirme, zorunlu fail-closed, PEP sınırları, revision ve conditional cache delivery vurguları korunmuştur.

Mermaid kaynakları Markdown içinde standart mermaid fenced code block olarak saklanmıştır. Render desteği kullanılan Markdown görüntüleyiciye ve Mermaid sürümüne bağlıdır. Renkli `rect` blokları, `Note over` açıklamaları ve mantıksal `box` grupları kullanılmaktadır.

