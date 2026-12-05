# 09 — Architecture Layers

RustCloud distinguishes **three architectural layers** and **three corresponding service interfaces**. The service interfaces are boundaries of their respective layers, **not three additional architectural layers**:

1. **Business Layer — Business Service interface:** defines the domain's business concepts, rules, decisions, authority, and outcomes within each Bounded Context. People and authorized clients request business capabilities through governed Business Service contracts; the domain model retains authority over business invariants.
2. **Application Layer — Application Service interface:** coordinates use cases, integrations, user interaction, and AI tools. Application Services offer documented capabilities to their consumers and invoke authorized domain operations; they neither redefine domain meaning nor independently approve business decisions.
3. **Infrastructure Layer — Infrastructure Service interface:** supplies compute, storage, messaging, identity mechanisms, and operations through controlled technical contracts. Infrastructure transports and stores authorized results but does not decide whether a business transition is valid.

These are **RustCloud's architectural distinctions**, not a claim that Eric Evans defined this exact three-layer diagram. **Domain-Driven Design (DDD)** is the collaborative approach of exploring the business domain and making its model explicit in software. Domain experts and developers refine a Ubiquitous Language within each Bounded Context, distinguish domain rules from infrastructure choices, and map relationships between contexts. DDD does **not** prescribe a fixed RustCloud layer count, one universal vocabulary, one microservice per bounded context, or a particular event broker. The interfaces are specified through RustCloud Interface Contracts (defined below).

**Cross-Cutting Requirements**—including security, privacy, tenant isolation, accessibility, auditability, data retention and operational resilience—apply to relevant responsibilities and interfaces **across all three layers**. They are not a fourth layer, an additional service interface, a replacement for bounded-context domain rules or proof that a system already complies. Assign enforceable controls, accountable owners and verification criteria at every affected boundary; Appendix X002 and the policy rules below provide concrete examples.

## Business Building Blocks: The Composable Architecture

![RustCloud business building blocks: business, application, and infrastructure layers connected through governed domain capabilities](images/9/rustcloud-business-blocks-overview.png)

*Figure 1 — The LEGO model: composable business capabilities across RustCloud’s three architecture layers.*

### Purpose

RustCloud treats business capabilities as composable **Business Building Blocks (BBBs)**. Like LEGO bricks, each block has a clear purpose and standardized connections. A block can be developed, deployed, tested, secured, upgraded, or replaced independently as far as its declared contracts and dependencies permit. The whole system is assembled from blocks rather than hard-wired around one application.

The LEGO analogy is a model of *compatibility*, not of interchangeable source code: blocks interoperate only when their business semantics, interface versions, security requirements, and operational guarantees are compatible.

This is a **foundational architectural requirement** of RustCloud, not a claim that every element is already implemented. It applies across the three layers defined above.

### Relationship to the three layers

| Architectural layer | Service interface responsibility | Illustrative capabilities and components |
| --- | --- | --- |
| **Business** | Business Service contracts expose governed business intentions and outcomes while the domain model enforces its rules. | Contract approval, customer management, project decisions — possible Business Building Blocks when Chapter 09's block criteria are met |
| **Application** | Application Service contracts expose and coordinate use cases, applications, and authorized adapters. | Workflow coordinator, office-editor adapter, search projection, agent tool gateway — not automatically Business Building Blocks |
| **Infrastructure** | Infrastructure Service contracts expose technical facilities without authority over domain outcomes. | NATS/JetStream, OIDC integration, policy decision service, database adapters, audit storage — infrastructure components, not automatically Business Building Blocks |

**Dependency direction:** Business rules must not depend on NATS, a particular identity provider, an LLM, or a particular editor. Business and application layers define ports and contracts; adapters in the appropriate layer implement them. Infrastructure does not acquire authority to decide domain facts merely because it delivers messages.

### The LEGO roles

- **The brick — a Business Building Block:** a separately governable business capability with a clear responsibility, accountable owner, and versioned public contracts. It operates within a declared Bounded Context, or explicitly identifies the contexts it integrates; a block is not necessarily a Bounded Context or a DDD Aggregate. Domain state and invariants remain owned by the appropriate domain model.
- **The studs — commands, events, queries, and APIs:** standardized and documented ways to interact. A `ApproveContract` command requests a transition; a `ContractApproved` event reports a transition that actually occurred. Events are immutable facts, not instructions.
- **The assembly instructions — business processes:** policies and workflows define valid compositions. Long-running processes may use orchestration or sagas, with explicit compensation and failure handling.

A business case is not always a predefined sequence of tasks. **Case Management** coordinates work whose next step depends on new evidence and authorized human judgment; **CMMN** can describe its available tasks and milestones. **BPMN** can describe repeatable processes within a case, while **DMN** can express explicit, testable decision rules. These are complementary modeling standards, not new RustCloud architectural layers, and no engine's task completion alone establishes a domain fact. Case/workflow coordination belongs to Application Services; the owning Business Service still checks approval, submission and other business invariants. A workflow runtime's internal history is not automatically a published Integration Event (Chapters 20 and 25).
- **The transmission system — NATS and JetStream:** optional implementation choices for routing and durably distributing messages. NATS subjects do not define business meaning; schemas and bounded contexts do.
- **The identity badge — OIDC and workload identity:** OIDC authenticates human users; services and agents require appropriately scoped workload identities and delegation. Tokens and claims do not replace domain authorization.
- **The safety rules — deterministic guardrails:** authorization, tenant isolation, consent, data classification, approvals, rate limits, and auditability are enforced at service and command boundaries.
- **The intelligent builder — LLM-driven agents:** agents can discover permitted capabilities, interpret context, propose actions, and invoke tools, but cannot create authoritative facts by generating event messages directly.
- **The replaceable assemblies — application integrations:** Macro, ibisOffice, and other products are potential external capability providers connected through documented, authorized adapters, subject to technical feasibility and their own licensing terms.

### Domain contracts and RustCloud Interface Contracts

A **RustCloud Interface Contract** is the versioned, documented agreement through which a capability is invoked or observed. It states the owning or participating Bounded Context, the meaning of operations and outcomes, typed request/response or event schemas, authorization and tenant requirements, failure and retry behavior, compatibility expectations, and the accountable owner. It is an architectural specification, **not** a new DDD tactical building block and not a promise that a particular transport or implementation is permanent.

The three service boundaries expose different responsibilities: **Business Service** contracts express authorized business intentions and observable business outcomes; **Application Service** contracts expose or orchestrate use cases and integrations without redefining those intentions; **Infrastructure Service** contracts expose technical facilities without becoming the authority on business facts. A Business Building Block may publish several interface contracts. Conversely, an adapter or infrastructure component may implement a contract without itself being a Business Building Block.

**Standardized interfaces do not imply one universal domain model.** A DDD **Bounded Context** explicitly defines where a particular domain model and its Ubiquitous Language apply; it is a semantic and organizational boundary, not automatically a process, server, Business Building Block, or RustCloud architectural layer. RustCloud standardizes contract metadata, discoverability, versioning, security declarations and verification requirements; each context retains responsibility for its own model, rules and event meanings. A **Context Map** documents the relationships and integration arrangements between contexts, including which models supply or consume information and where translation is needed. An **Anti-Corruption Layer** is one possible translation and isolation mechanism; it is not mandatory at every boundary. Contract evolution must define compatibility, migration and tests; matching field names or JSON structures alone does not establish semantic compatibility.

Each Business Building Block declares the Bounded Context or contexts in which it operates and uses the owning context’s Ubiquitous Language; it does not create a new domain model merely by being packaged separately. A context may contain several blocks, and a cross-context composition must document its mappings. A shared event envelope provides consistent metadata, while each context owns the meaning and evolution of its event payloads. Cross-context integrations use explicit translation or **anti-corruption layers**; they do not assume that two applications use words such as “document,” “workspace,” or “approval” identically.

The distinction between commands and events is mandatory. A **Business Command** is a request to attempt a business action; it is not evidence that the action occurred. A **Domain Event** describes a relevant fact that has occurred within the owning Bounded Context. **Business Event** is RustCloud's reader-facing general term for a verified business fact; not every technical notification or externally supplied message qualifies. An **Integration Event** is a deliberately published, versioned representation of an authoritative fact for authorized consumers across a service or context boundary. An internal domain event does not automatically become a public integration contract, and the published representation may need an explicit context mapping and privacy filtering.

1. A user, service, workflow, or agent submits a **command** to the responsible business service.
2. The service authenticates the caller and checks tenant scope, authorization, policy, and domain invariants.
3. The owning domain model (an Aggregate or an appropriate Domain Service, according to its model) validates and performs or rejects the transition. A rejected request is not a successful business event; a recorded rejection or review request may itself be a distinct event if that fact matters to the domain.
4. The responsible service persists the authoritative outcome and its domain event(s) consistently, using a transactional outbox or equivalent reliable publication mechanism when distributing events asynchronously.
5. The publishing boundary maps validated outcomes into approved Integration Event contracts, where needed. Subscribed consumers build projections or initiate subsequent authorized commands; they cannot create or change the source context's facts merely by publishing to a subject.

### Event envelope, correlation, causation and provenance

A published RustCloud event uses a versioned **Event Envelope** to identify the occurrence and publisher separately from the business-specific `data`. The CloudEvents 1.0 JSON format is the reference for the examples in this book: `specversion`, `id`, `source`, `type` are its required context attributes; `subject`, `time`, `datacontenttype` and `dataschema` are optional context attributes. RustCloud examples use documented lowercase-alphanumeric extensions such as `tenantid`, `actorid`, `correlationid`, `causationid` and `schemaversion`. An extension is a RustCloud contract choice, not a claim that CloudEvents requires it. Top-level extension names with underscores (for example `tenant_id`, `correlation_id` or `schema_version`) are **not** valid CloudEvents attribute names; underscores may still occur inside application-defined `data` fields.

- **Event ID** (`id`): identifies one published occurrence within the uniqueness scope of its `source`. It supports deduplication but does not prove the event is true. Re-delivery or replay of the *same* event retains its original `source` and `id`; a new fact receives a new identity.
- **Correlation ID** (`correlationid`): groups related work in one business journey, potentially spanning several commands, events and contexts. It does not imply direct causality or serve as an authorization token.
- **Causation ID** (`causationid`): identifies the specific preceding command or event that directly triggered this published fact. Where no single predecessor exists (for example, independently initiated work), the contract documents omission or a defined root cause; correlation and causation are not interchangeable.
- **Event provenance:** records which authorized RustCloud service published the verified fact (`source`), the owning domain context, the responsible actor or delegation (through trusted, access-controlled metadata), and references to external evidence, original source systems, validation and source versions as needed. An external system's assertion remains attributable to that system and does not become an authoritative RustCloud event merely by being wrapped in an envelope.

**CloudEvents versus RustCloud messaging:** CloudEvents specifies interoperable event context attributes and serialization/bindings; it does not prescribe a RustCloud domain model, tenant authorization scheme, NATS subject, stream, delivery guarantee or event schema registry. In the JSON examples, the top-level CloudEvents `subject` identifies the event's subject *within the `source` context* (for example `opportunity/opp-203`); it is **not** the NATS routing subject. `type` names the published event contract, independently of the transport destination. The `source` value is a URI-reference identifying the producing context; consumers distinguish occurrences by the pair `source` + `id`. RustCloud's extensions require documented types, allowed values and versioning, with contract validation at ingestion and publication. A structurally valid CloudEvent is not automatically an authorized or trustworthy business fact.

The event type's version is part of the governed domain/integration contract; `schemaversion` in these examples is a RustCloud extension for the published payload schema version and must not silently conflict with its `type` or any `dataschema` reference. Cross-context publishing may map and redact data, but it must preserve traceability to the authoritative outcome through protected records. The envelope alone does not establish trusted identity, validity, consent, delivery order or consumer success. Sensitive tokens, unrestricted personal data, and confidential documents must not be copied into widely subscribed messages. Event IDs, correlation IDs and actor references may themselves be personal data when linkable to a person; apply tenant scoping, retention and erasure rules from Appendix X002. Observability trace IDs (for example OpenTelemetry traces) are related technical diagnostics, not substitutes for business correlation or causation.


For example, `rustcloud.contracts.contract.approved.v1` is a proposed published event type, not a global instruction. The Contracts Bounded Context owns the meaning and validation of contract approval; its authorized publisher owns the publication contract, not the underlying business fact. External systems, adapters and LLMs may supply evidence or request commands, but must not assert `ContractApproved` as if they were the owning domain.

### Event backbone and reliability

NATS Core may support request/reply and transient notifications. **JetStream** may support durable delivery, replay, and consumer checkpoints. These are infrastructure facilities; they do not replace databases or aggregate invariants.

The same distinction applies to a file service. After a successful, authorized document-version change, an application may publish a **versioned file-reference integration event** for indexing, notifications or another participating bounded context. The event carries identifiers (including tenant scope and file/version references) and limited operational metadata—**never file bytes, embedded content, credentials, or unrestricted download URLs**. The publisher must preserve an authoritative metadata record and use the outbox/idempotent-consumer rules below for durable notifications. A reference is **not** an access grant: consumers resolve it through the owning file service and must pass fresh tenant- and object-level authorization before fetching content. Chapter 18 covers storage consistency; Chapter 20 covers file-sharing behavior. A candidate's internal NATS messages are not automatically compatible with RustCloud's CloudEvents contracts.


A practical example beyond business events is a video meeting. A conferencing service may use **NATS Core pub/sub to relay short-lived audio/video packets** between media servers, as the Rust project [videocall-rs](https://github.com/security-union/videocall-rs) does. This is a separate, latency-sensitive **media path**: dropped or late media packets must not be replayed as durable business events. Meeting creation, participant permissions and any recording decision remain governed application/business operations, with their own authorized contracts and audit requirements. The component evaluation follows in Chapter 11; the user-facing meeting workflow follows in Chapter 20.

**Delivery reliability is a sequence of separate obligations, not an exactly-once business-effect guarantee:**

1. **Transactional Outbox:** when a domain transition commits, store the authoritative state change and an immutable outgoing-event record in the *same local durable transaction*, or provide a demonstrably equivalent consistency guarantee. An outbox relay publishes only committed records and retries failures. If the broker stored a publication but its acknowledgment was lost, the relay may publish it again; retain the stable event identity and avoid issuing a second business fact.
2. **Publishing through JetStream:** use confirmed stream publish acknowledgments for durable publication; optionally provide a stable `Nats-Msg-Id` for broker-side duplicate suppression, which is bounded by the stream's configured duplicate window and is **not** a substitute for application deduplication. Distinguish the CloudEvents `source` + `id` event identity from JetStream's publish-deduplication header and delivery sequence numbers. No broker acknowledgment proves a consumer completed its business work.
3. **Idempotent Consumer:** identify a delivered occurrence by the governed event identity (typically `source` + `id`) scoped to the consuming handler/tenant, and atomically record its processing decision with the consumer's local business effects, or use an equivalently safe design. A replay must not repeat a payment, invoice approval, contract commitment, external email, or erasure declaration. External irreversible side effects require their own stable idempotency key, recipient reconciliation, or manual recovery when downstream systems offer no idempotency guarantee.
4. **Acknowledgment and recovery:** acknowledge a message only after the relevant durable local processing succeeds. A lost acknowledgment can trigger redelivery; retries are bounded, failures quarantined for supervised reconciliation, and poison messages do not silently disappear. If processing spans distinct systems, use explicit workflow state, compensations or verified receipts rather than pretending the message broker provides an atomic cross-system transaction.
5. **Ordering and replay:** do not assume one global order across streams, contexts or independent consumers. Where business decisions require order, document aggregate/version checks or other explicit sequencing rules. Replays must honor tenant permissions, contract versions, retention, privacy requirements and the same domain invariants as live processing.

NATS Core is generally at-most-once while JetStream normally provides durable at-least-once delivery when configured for it. JetStream also offers publication deduplication and acknowledgment mechanisms sometimes described as *exactly-once messaging*; these do **not** guarantee exactly-once effects in external databases or business systems. A delivered, published or acknowledged event is not evidence that the underlying business operation or downstream action succeeded.

**NATS Subject** is a transport routing address composed of dot-separated tokens. RustCloud may choose a versioned routing convention such as `rustcloud.tender.proposal.draft-created.v1`, but the name is not automatically the CloudEvents `type`, the JSON `subject`, or the authority that establishes a domain fact. Producers must publish only on explicitly authorized subjects and consumers must subscribe only within permitted tenant/context scopes. NATS subscription wildcards (`*` for one token, `>` for a trailing sequence of tokens) and stream subject filters must be reviewed as part of the authorization design; a broad wildcard is not a grant of business access. Do not put personal data, secrets or untrusted tenant names in routing tokens. Record the mapping among published event type, publisher identity, NATS routing subject and event-schema version in the Interface Contract; changing a routing subject requires a compatible subscriber migration rather than a silent change to business meaning.

Subject naming is only one part of defense in depth: configure transport publish/subscribe permissions and application-level tenant and business authorization independently. A syntactically valid CloudEvents message delivered on an allowed NATS subject can still be unauthorized, forged or semantically invalid.

### Identity, authorization, and trust

OpenID Connect (OIDC) authenticates signed-in people through a trusted identity provider and returns identity claims; an OIDC ID token is not an API authorization token. OAuth 2.0 access tokens or separately authenticated workload credentials may establish the caller and intended API audience, but **neither establishes permission for a business action by itself**. RustCloud verifies the issuer, audience, token validity, tenant mapping and delegation as applicable, then independently authorizes the specific resource and operation; the owning Bounded Context still enforces domain invariants.

Every request or command must preserve enough **verified**, tenant-scoped context to answer: **Who is acting? On whose behalf? In which tenant? On which resource? For what operation? Under what policy and approval?** The tenant must be resolved from trusted identity, membership and resource ownership—not simply an untrusted request field or the CloudEvents `tenantid` extension. Verify both tenant and object ownership at every applicable entry point and downstream retrieval boundary. Delegated actions require an identifiable principal, explicit permitted delegation, scope and expiration; agents and administrators do not inherit unrestricted customer access. Deny when identity, tenant mapping, permission, or required approval is absent or ambiguous.

A **Policy Guardrail** is an enforceable constraint on data access, tool invocation, commercial authority or required review; a prompt or advisory model instruction alone is not enforcement. Trusted **policy enforcement points** at application APIs, business-service commands, data retrieval and agent-tool boundaries must apply the decisions, including tenant scoping and human-approval gates. A central decision service (for example one using Cedar or OPA) can evaluate access policy; the owning domain model separately validates business invariants and authoritative transitions. Policy changes and delegated permissions themselves require authorization, audit and version control. Test denial and cross-tenant cases as well as approved paths. Agent autonomy never implies unlimited authority.

### LLMs and guarded execution

An **AI Agent** is a goal-directed software component using an LLM or other models to select steps and propose tools or commands. It may summarize event histories, search permission-filtered context, recommend workflows and compose documents, but its plan, confidence and model identity never establish business authority. The term does not include every deterministic Rust management agent (Chapter 23).

**Tool Execution** occurs only at a trusted application-service or tool-gateway boundary. The gateway validates typed input, the verified caller and applicable **Delegated Authority** (actor, tenant, permitted action and resource, purpose, expiry and revocation); it rechecks resource access and enforcement policy for each invocation. Models, prompts, retrieved documents, other agents and tool outputs are untrusted as authorization sources. Restricted tools use allowlists, bounded network/egress access, timeouts, audit IDs and idempotent operation identifiers; the owning business service alone validates and commits domain transitions.

**Human Approval** is a recorded decision by an authorized person for a specifically identified proposed action, its relevant parameters and consequences, under an applicable risk policy. High-impact actions (such as external payments, binding offers, access changes or deletion) require approval before execution where the governing policy demands it; low-risk read-only steps need not all be manually approved. Approval must be checked at execution time for the same actor/delegate, tenant, resource, action, material arguments, time window and approval version. Material changes, revocation or expiry require a fresh decision; a general chat confirmation is not an unlimited grant.

A safe agent execution loop is: **observe authorized context → plan → propose a typed command → evaluate policy → obtain action-specific approval when required → revalidate and execute via the owning service → record the result and audit trail**. Approval of a proposed action does not itself constitute its successful outcome. Defend against prompt injection and indirect tool misuse, impose tool allowlists and budgets, and allow authorized interruption. Human review remains meaningful only when the reviewer can inspect evidence, intended effects and uncertainties.

### External applications, interoperability, and licensing

Macro, ibisOffice, and similar systems may serve as workspace, collaboration, and office-editing modules only where practical interfaces and permission models support integration. They do not automatically become RustCloud Business Building Blocks merely because they expose an API; adapters must translate their behavior into explicit RustCloud contracts.

A DDD adapter is **not a license-conversion mechanism**. Renaming classes, replacing event names, moving source into a service, or wrapping AGPL-licensed code does not erase AGPL obligations. RustCloud must record the license and provenance of every integrated component, assess the actual integration and distribution model, and either comply with upstream requirements, obtain suitable commercial rights, or independently implement the needed functionality. The separation of processes or APIs is not by itself a legal guarantee.

### RustCloud Business Block Specification (RBBS)

Every conforming block should publish a **Business Block Manifest**—a machine-readable, versioned declaration of the block’s ownership, bounded-context relationships, business capabilities, Interface Contracts, security, dependencies, operations and source/license provenance—along with corresponding human-readable documentation containing at least:

| Contract area | Required declaration |
| --- | --- |
| Identity | Block name, accountable owner, owning or participating bounded context(s), semantic version, lifecycle status |
| Business semantics | Purpose, aggregates/entities, invariants, terminology |
| Interfaces | Published Interface Contract identifiers and versions; commands, queries, APIs, event schemas, owning contexts, compatibility and deprecation/migration rules |
| Security | Required scopes, resource policies, tenant boundaries, actor/delegation rules |
| AI interoperability | Discoverable tools, input/output schemas, risk level, approval gates |
| Operations | Dependencies, failure behavior, idempotency, observability, retention |
| Compliance | License, source provenance, redistribution constraints, data classifications |

The manifest is a declaration for validation, cataloguing and lifecycle governance, **not** the executable domain model, an automatic certification, a substitute for versioned Interface Contracts, or evidence that software licensing is resolved. Appendix X001 gives an illustrative YAML shape; it is **not yet a ratified parser schema**. Manifest content must be reconciled with actual implementations, contract tests, permission rules, distributed artifacts and licenses.

A block is **replaceable** only if a replacement passes contract, semantic, authorization, data-migration, and operational compatibility tests. Matching an API shape alone is not sufficient.

### Reference business flow: contract approval

1. A user requests approval in an editor or workspace application.
2. Its authorized adapter calls the Contracts business service with `ApproveContract` and trusted identity context.
3. The Contracts block verifies policy, actor authority, expected revision, and domain invariants.
4. If valid, the state transition commits; an outbox publishes `ContractApproved.v1` through the event infrastructure.
5. A workflow block reacts, sends notifications, and updates read models using idempotent consumers.
6. An authorized LLM agent may produce a summary or recommend the next action, but any further state change must pass through its owning service and guardrails.
7. Audit records correlate the command, policy decision, state transition, event, and downstream effects.

### Ubiquitous Language Across All Three Architectural Layers

![RustCloud shared business language: identities, domain commands, events, policy guardrails, and AI assistants across the architectural layers](images/9/rustcloud-ubiquitous-language.png)

*Figure 2 — Shared business terminology and governed operations connect people, applications, and AI agents.*

**Mandatory RustCloud architecture rule — one recognizable business language across the three layers.** Within each DDD bounded context, the same business concepts and operation names **MUST** remain recognizable in the Business Layer, Application Layer, and Infrastructure Layer, including their services, interfaces, documentation, commands, events, and audit records. Technical implementation details may differ, but they must not replace or obscure the underlying business meaning.

DDD calls this model-based vocabulary the **Ubiquitous Language**: the language shared by domain experts and the development team **within a particular Bounded Context**. Business experts, product owners, architects, developers, and AI-agent designers refine it together. It is not merely a glossary: it informs domain objects, actions, event types, interfaces, documentation, and observable behavior. RustCloud additionally requires recognizable business meaning across its three layers; this is a traceability rule, **not** a requirement that every Bounded Context adopt identical words or schemas. A reader without a coding background should be able to trace a familiar business operation through the system and understand *what* is happening, even if they do not understand *how* the infrastructure executes it.

For example, the business phrase **“approve an invoice”** remains evident from intention to execution and evidence:

| Layer or boundary | Recognizable expression | Meaning |
| --- | --- | --- |
| Business Layer | Invoice approval is permitted only under the owning domain's rules | Business meaning and approval policy remain authoritative within the Invoice Bounded Context. |
| Business Service interface | `ApproveInvoice` | A governed request for approval; the owning domain model/aggregate enforces its invariants. |
| Application Layer | `ApproveInvoice` use case | Orchestrates the approval request without redefining its meaning. |
| Infrastructure Layer | `InvoiceRepository` persistence adapter; publication of `InvoiceApproved` | Stores the committed state and transports the domain-produced event without redefining its meaning. |
| Audit and monitoring | `InvoiceApproved` with invoice ID, actor, and correlation ID | Makes the action understandable and traceable to non-developers. |
| Authorized AI tools | `approve_invoice` tool mapped to `ApproveInvoice` | Uses the same business concept behind a policy-enforced interface. |

The layers do **not** have to expose identical code signatures, nor must an infrastructure event be emitted independently of a domain transition. The language stays aligned while responsibilities remain separate: a command requests approval, the domain validates it, and an event records that approval occurred.

#### Rules for readable, traceable business language

1. **Name operations for business intent.** Prefer `ApproveInvoice`, `PublishDocument`, and `AssignTask` to vague labels such as `ProcessItem` or `DoAction`.
2. **Preserve traceability across layers.** A business term in a user-facing service must map to clearly named application operations, domain behavior, infrastructure contracts, and audit evidence.
3. **Do not leak infrastructure vocabulary into business meaning.** Terms such as subject, stream, payload, database row, token, or prompt may describe implementation, but they must not replace `Invoice`, `Approval`, `Contract`, or other domain concepts.
4. **Respect Bounded Contexts.** The same word can legitimately have different meanings in different models. Maintain a Context Map recording boundaries, relationships and translation responsibilities; document and version the mappings exposed through RustCloud contracts. Use an Anti-Corruption Layer where isolation from an external model is needed, rather than assuming it is the only DDD context-mapping pattern.
5. **Use the same semantics in automation and AI.** NATS event types, agent tools, policy resources, approval screens, and logs must preserve the domain meaning so people can inspect and verify machine-initiated work.
6. **Test language consistency.** Architecture reviews and contract tests should verify that operations, schemas, documentation, and event names correspond to the canonical vocabulary owned by each context.

**Review criterion:** A non-programmer familiar with the business domain should be able to follow a documented scenario from user intention to authorized command, domain decision, resulting event, and audit trail without having to translate between unrelated technical names. The goal is business readability, not the elimination of necessary technical concepts.

This also completes the LEGO model: **DDD describes what each brick means; interfaces and events describe how it connects; NATS moves messages; OIDC establishes identity; guardrails control permitted actions; and LLMs assist through the same business vocabulary.** Shared language makes the assembly intelligible to human participants as well as machine consumers.

### Architectural invariants

The following rules apply to all conforming RustCloud blocks:

1. **Business semantics are owned by bounded contexts**, not inferred from transport topics or LLM prompts.
2. **Commands request; events report.** No agent or external adapter may forge domain facts.
3. **Every state-changing command is authenticated, authorized, validated, and auditable.**
4. **Infrastructure is replaceable behind explicit ports.** NATS, an identity provider, and an LLM model are implementation choices, not the domain itself.
5. **Messages are handled defensively.** Consumers are idempotent and failures/replays are explicitly designed for.
6. **Cross-context semantics are translated explicitly**, including schema versions and policy boundaries.
7. **Compatibility is demonstrated through tests**, not assumed from common labels or APIs.
8. **Licensing boundaries are reviewed separately from software architecture.** Technical modularity alone does not determine legal obligations.
9. **Ubiquitous Language is mandatory across all three layers.** Within each bounded context, business terms and actions remain recognizable from business services through application orchestration and infrastructure contracts, including events, AI tools, and audit trails. Cross-context translations are explicit.

**Foundational principle:** RustCloud is not primarily a collection of applications. It is a composable business operating environment in which independently developed capabilities cooperate through stable business contracts, trusted identity, governed commands and events, and policy-controlled intelligence. Applications may change; business meaning and accountable control must remain coherent.
