# Appendix X002 — Privacy by Design, GDPR and the Right to Erasure

> **Status:** Proposed mandatory RustCloud architecture and compliance specification. Not a certification or claim that all mechanisms have been implemented. This appendix complements [Chapter 09 — Architecture Layers](09-Architecture-layers.md), [Chapter 28 — Crowdfunding Option](28-Crowdfunding-option.md) and [Appendix X001 — License-Aware Business Blocks](x001-appendix.md). Legal decisions require assessment by the responsible controller and, when needed, qualified counsel or a data protection officer.

## X002.1 Purpose and Scope

RustCloud is intended to let European organizations operate composable Business Building Blocks on infrastructure they control, with local AI where appropriate. **Customer-controlled hosting is not, by itself, GDPR compliance**, and compliant SaaS is possible. The architectural objective is more concrete: make personal data discoverable, access-controlled, portable, subject to lawful retention, and erasable with verifiable evidence across the complete RustCloud assembly.

GDPR Article 17 establishes a conditional **right to erasure (right to be forgotten)**, not an unconditional demand to delete every historic record. The system must support applicable exceptions, such as legal retention obligations and the establishment, exercise or defence of legal claims, and record the reason for any justified partial refusal. This appendix also concerns processors, external recipients, backups and AI-derived data.

**Privacy role boundaries:** A **Data Controller** determines the purposes and essential means of a particular processing operation; a **Data Processor** processes personal data on the controller's behalf under documented instructions and an applicable Article 28 arrangement. One organization may act in different roles for different processing operations. Hosting location, device rental, software authorship and administrative access do not determine the role on their own. A processor that receives a data-subject request should promptly pass it to the responsible controller through the agreed workflow and assist with rights requests; it must not independently invent an erasure basis or override documented lawful instructions. A separately responsible controller must assess its own obligations. The Privacy bounded context coordinates technical work but does not replace the legally responsible controller's decision.

**Mandatory rule X002-001:** Every RustCloud-compatible block processing personal data **MUST** implement the RustCloud privacy contract or provide a documented, tested adapter that does so. Failure in one block must not be hidden by a system-wide success message.

## X002.2 Ubiquitous Language and Data Responsibility

The same DDD business terms must be recognizable in business requirements, application commands, infrastructure events, audit evidence and AI tools. The **Privacy** bounded context coordinates requests; the **responsible data-owning bounded context** authorizes and executes actual modifications to its records.

| Term | Business meaning | Domain responsibility |
| --- | --- | --- |
| `DataSubject` | An identified or identifiable living natural person whose personal data is processed | Subject resolution with minimization and proportionate verification; the requester may be a representative |
| `ErasureRequest` | A data subject’s or authorized representative’s request invoking applicable erasure rights | Record as received even before verification or a decision; track controller, scope and Article 12 response dates |
| `ErasureDecision` | Controller-accountable assessment of Article 17 grounds, holdings, lawful exceptions and applicable measures | Reasoned, reviewable determination, with scope, legal basis, actor and restrictions; not evidence of deletion |
| `DataHolding` | Specific source, replica or derivative in which identifiable data may remain | Owning controller/processor, purpose, subject linkage, records, retention and deletion method |
| `ErasureTask` | Authorized instruction scoped to a holding and its data-owning block | Idempotent operation, stable task ID, retries, status and reconciliation; assigning it is not deleting data |
| `ErasureReceipt` | Attributable evidence of a particular holding-level erasure or restriction result | Authenticated issuer, task/holding reference, outcome, verification method, residuals and exceptions |
| `RetentionException` | Item-specific justification to retain otherwise in-scope personal data under an applicable Article 17(3) ground | Cite precise basis, necessity, scope, permitted use, expiry/review and accountable decision maker |
| `ErasureCase` | Overall coordinated process | Completion only after required tasks and exceptions are reconciled |

**Business event facts are not commands.** A privacy-case event may establish that an erasure request was received or authorized, but it does not prove that every data-owning context erased its records. Each data-owning service must validate and attest its own result; the Privacy context may record an overall completion only after required receipts and exceptions are reconciled. A delivered message or a successful command acknowledgement is not proof of erasure. An LLM can draft an assessment, but must not authorize its own access, execute deletion outside approved domain commands, or publish a false completion event.

## X002.3 Roles, Identity and Guardrails

An OIDC identity asserts who is authenticated; it does not, by itself, prove they are entitled to act for a particular data subject or tenant. The privacy service must:

1. Verify the requester's identity and authority with proportionate methods, minimizing identity-document collection.
2. Record controller/processor responsibility per deployment and integration. Infochain may be a vendor, processor, or neither for particular data, depending on actual access and contractual roles.
3. Evaluate Article 17 grounds and exceptions, retention schedules, and potential rights of other persons; allow human review of disputed cases.
4. Verify the requesting principal, tenant membership, affected data owner, delegated authority and object-level scope using trusted records; enforce policy at each erasure command and downstream access boundary. A user-supplied tenant ID or event-envelope `tenantid` is not proof of permission to erase another tenant's records.
5. Enforce processing restrictions while a request is assessed where required, and communicate outcomes within applicable GDPR deadlines.
6. Notify relevant recipients or processors as required under Articles 17 and 19, with evidence of attempts, failures and exceptions.

Under Article 12(3), the controller normally informs the requester about action taken **without undue delay and within one month of receiving the request**; where necessary because of complexity or request volume, it may extend by **up to two additional months**, but must notify the requester of the extension and reasons within the initial month. If it does not act, Article 12(4) requires a response explaining why and available remedies within the prescribed period. Verification requests must be proportionate and cannot be used to defer an otherwise actionable request indefinitely. These response deadlines are **not** a universal deadline for physically rewriting every offline backup: Article 17 additionally requires applicable erasure *without undue delay*, with safeguarded backup handling and documented restore-time reconciliation.

## X002.4 RustCloud Erasure Workflow

The workflow is a coordinated saga, not an unreviewable monolithic procedure:

1. **Receive** and register `ErasureRequest` at the date received, identifying the legally responsible controller and accountable response clock; issue a case reference without placing directly identifying details on broadly subscribed NATS subjects. A request may be made in ordinary language and need not quote Article 17.
2. **Verify** identity, agency, tenant, request scope and applicable processing restrictions.
3. **Discover** data through registered Business Blocks and their `DataHolding` inventories, including replicas, caches, data exports, document attachments, search indexes, RAG embeddings, agent memories, backup systems and external processors.
4. **Decide** per `DataHolding`: document the applicable Article 17(1) ground and, where relied upon, a **specific** Article 17(3) exception, its necessity, scope, restrictions and review. An exception for one record cannot automatically exempt all personal data or all copies; the accountable controller approves the decision.
5. **Command** each data-owning block by a stable `ErasureTask` identifier to erase, irreversibly anonymize where legally and technically sufficient, or restrict identified holdings as decided; track pending, failed and verified outcomes separately. Pseudonymization is not erasure.
6. **Verify** results through authenticated, holding- and task-specific `ErasureReceipt` records and independent checks of primary and derived stores. A broker acknowledgment, accepted task, processor notification or unverified self-report is not a completed erasure receipt; obtain processor evidence as required.
7. **Protect recovery** with erasure replay checkpoints, so restoring a historical backup does not reintroduce erased data into production.
8. **Close and communicate** a truthful decision and outcome on the applicable Article 12 timeline, distinguishing complete erasure, lawful partial retention, pending processor action and failed tasks. Do not silently call a case complete while required work remains unresolved; give the requester grounds for any refusal or restriction and applicable rights information.

A case may finish with `ErasurePartiallyCompleted` only after in-scope required tasks are reconciled and remaining lawful exceptions are specifically justified; operational failures or unknown outcomes remain **pending or failed**, not legally justified retention. A workflow timeout is never proof of erasure. Assess recipient notification under Article 19 (unless impossible or involving disproportionate effort), and Article 17(2) obligations where the controller made the data public; do not confuse a processor notification with proof that its deletion task succeeded.

## X002.5 Canonical Commands and Business Event Messages

### Commands (requests, subject to authorization)

| Command | Intended handler |
| --- | --- |
| `AssessErasureRequest` | Privacy case service |
| `DiscoverPersonalData` | Participating block / provenance index |
| `AuthorizeErasure` | Authorized privacy policy decision maker |
| `ErasePersonalData` | Data-owning block |
| `RestrictPersonalDataProcessing` | Data-owning block |
| `VerifyPersonalDataErasure` | Independent verification service or block |
| `NotifyPersonalDataRecipient` | Processor / recipient coordinator |

### Events (observed, verified facts)

| Event | Meaning |
| --- | --- |
| `PersonalDataErasureRequested` | Case was registered |
| `PersonalDataHoldingsDiscovered` | Discovery result snapshot committed |
| `PersonalDataErasureScopeDetermined` | Controller-accountable decision and item-specific exception assessment recorded; not yet deletion |
| `PersonalDataErasureAuthorized` | Approved tasks may execute |
| `PersonalDataErasureStarted` | Execution was initiated |
| `PersonalDataErased` | One owning block verified an identified holding-level action with a protected Erasure Receipt |
| `PersonalDataProcessingRestricted` | A block has enforced a restriction |
| `PersonalDataRetentionRequired` | A specific Article 17(3) justification, restrictions and review apply to identified holdings |
| `PersonalDataErasureFailed` | A specified task failed or exhausted retries |
| `PersonalDataRecipientNotified` | External notification was completed |
| `PersonalDataErasurePartiallyCompleted` | In-scope tasks reconciled and justified retained holdings remain; not an unresolved failure |
| `PersonalDataErasureCompleted` | All in-scope data-owning actions verified and recorded; not established by broker delivery |

Use versioned, bounded-context-qualified names: e.g. `rustcloud.privacy.erasure.requested.v1`, `rustcloud.privacy.erasure.completed.v1`. The platform should maintain a registry of event schemas; event strings cannot be freely redefined by each application.

**Illustrative CloudEvents 1.0 JSON envelope** using the Chapter 09 extension profile (pseudonymous references only). The JSON `subject` identifies an erasure-case reference within the producer context, **not** a NATS routing subject; neither should expose directly identifying personal data:

```json
{
  "specversion": "1.0",
  "id": "evt-erasure-001",
  "source": "rustcloud.privacy",
  "type": "rustcloud.privacy.erasure.requested.v1",
  "subject": "erasure-case/case-874",
  "time": "2026-12-02T12:00:00Z",
  "datacontenttype": "application/json",
  "tenantid": "tenant-42",
  "correlationid": "case-874",
  "data": {
    "erasure_case_id": "case-874",
    "subject_ref": "subject-93",
    "scope": "assessment-required"
  },
  "causationid": "cmd-register-erasure-874"
}
```

The `correlationid` links the erasure case across participating contexts; the `causationid` points to the specific validated request that triggered this recorded fact. Neither ID proves erasure occurred. An external request and each downstream completion receipt retain separately attributable source evidence. References, event IDs and case IDs may themselves constitute personal data if linkable to a person; secure and retain them accordingly, including the metadata in this envelope.

## X002.6 NATS, JetStream and Event Sourcing

NATS is the delivery fabric; **it is not the legal policy engine or data owner**. Use tenant-specific access control, minimal payloads, durable delivery where necessary, bounded retention, dead-letter handling, retries, message de-duplication, idempotent handlers and observability without secrets. For state changes, use the Chapter 09 Transactional Outbox rules or equivalent safeguards. An erasure-task consumer must record its task identity and committed local outcome so redelivery cannot falsely produce a new completion; a transport acknowledgment is **not** an erasure receipt. Retry only after determining whether deletion, downstream index updates and processor requests already succeeded. Overall erasure completion requires verified receipts from every responsible data owner and reconciliation of lawful exceptions. Protect the minimal erasure ledger and check it on restores; retention and legal exceptions still apply.

A historical event should, wherever possible, contain an opaque reference rather than a name, email or identifiable business narrative. Identity mappings and other personal details live in separately managed stores with independent retention rules. **Pseudonymization is not anonymization**: remaining event references may still permit re-identification.

Do not assume immutable event sourcing can always retain personal data forever. If personal data has already entered JetStream messages or snapshots, a targeted remediation plan may require deletion, retention expiry, re-projection and verification. JetStream stream purging or message deletion must be assessed for impacts on consumers, replicas and audit integrity.

## X002.7 AI, LLMs and the Meaning of Forgetting

RustCloud must separate four different data locations:

| Location | Typical erasure action | Caveat |
| --- | --- | --- |
| Conversation history / prompts / tool results | Delete authorized records, logs and copies | Check telemetry, traces, processors and retention |
| RAG source documents, chunks, indexes and embeddings | Delete source and all derived retrieval records; rebuild affected indexes | Embeddings and metadata can also be personal data |
| Agent Memory and Company-Specific Learning records | Remove or correct personal memories, derived profiles and preferences under the applicable lawful erasure/retention decision | Keep tenant scope, source lineage and downstream dependency references so edits, caches, projections and copies can be found; do not treat model weights as ordinary deletable memory |
| Model weights, fine-tunes and adapters | Avoid personal-data training by default; assess retraining, verified unlearning or model retirement when necessary | Ordinary database deletion cannot guarantee forgetting from weights |

**Mandatory rule X002-002:** Personal or confidential customer data MUST NOT be used for foundation-model training or fine-tuning by default. Local model execution does not automatically mean prompts, logs or embeddings are private unless the entire data path has been verified.

**Mandatory rule X002-003:** Self-learning applications MUST record provenance for knowledge, preferences and improvement proposals and distinguish generalized, non-personal learning from person-specific profiles. Before retaining a claimed aggregate insight, assess whether it actually permits re-identification.

**Mandatory rule X002-004:** LLMs MAY classify or recommend erasure actions for review, but MUST NOT independently approve exceptions, bypass guardrails, or claim successful deletion. The responsible services emit events only after execution and verification.

Example from tender preparation: a general approved insight such as “technical bids benefit from quantified project references” can be kept if it does not identify individuals. A named contact's preferences, personal history or rejection record is personal data and must follow its lawful lifecycle across the Tender, CRM, Marketplace and AI blocks.

## X002.8 Backups, Snapshots and Restores

Backups are not exempt from privacy requirements. Their handling may require a combination of access restriction, expiry, encryption-key controls, rotation and documented restore-time erasure. Actual feasibility and timelines depend on legal obligations and system design.

**Mandatory rule X002-005:** Any restored data must pass a **reconciliation barrier** before becoming accessible: replay the protected, minimal erasure ledger; reapply all applicable erasure decisions after backup creation; rebuild affected projections and embeddings; and verify that erased or restricted records have not resurfaced.

The ledger is itself governed personal data where linkage remains possible. Maintain a narrow set of identifiers or irreversible matching mechanisms where technically valid, minimum necessary metadata, retention and access controls. Never claim perfect cryptographic erasure if intact copies, keys or replicas remain accessible.

## X002.9 External Blocks, Integrations and Licensing

Every BOBEX, marketplace, office-suite, CRM, communication or web-research adapter must declare its data processing destinations, whether it transmits personal data, processor/recipient relationships, export capabilities, retention policy, and supported privacy commands.

A block's license and its GDPR obligations are distinct concerns: an AGPL, permissively licensed or proprietary component may still need a functional erasure adapter. Architectural modularity neither removes copyright duties nor creates a GDPR exemption. See [Appendix X001](x001-appendix.md).

Scraping and research services must have a lawful basis, respect source restrictions and minimize personal information; source publication does not automatically authorize indefinite copying, profiling or AI training.

## X002.10 Business Block Privacy Contract and Verification

Add to each machine-readable RustCloud Business Block manifest:

```yaml
privacy:
  personal_data_processed: true
  controller_processor_role: deployment_specific
  data_categories: [contact_details, business_correspondence]
  stores: [primary, search_index, cache, backup]
  derived_stores: [rag_chunks, embeddings, agent_memory]
  subject_lookup_supported: true
  erasure_command: ErasePersonalData
  erasure_receipt_event: PersonalDataErased
  processing_restriction_supported: true
  retention_policy_ref: retention-policy-v1
  external_recipients_declared: true
  backup_reconciliation_supported: true
```

**Mandatory certification checklist:**

1. Create a synthetic person in an isolated test tenant.
2. Propagate records through several Business Blocks and NATS flows.
3. Generate documents, searchable chunks, embeddings, permitted memory and audit entries.
4. Submit an authorized request with a mixed case: some data eligible for erasure, some subject to genuine legal retention.
5. Verify per-block outcomes, exception justifications, external-notification status, and appropriate restriction of retained data.
6. Search and test against personal-data remnants in projections, caches, logs, indexes and authorized export paths.
7. Restore a pre-erasure backup in isolation and confirm reconciliation before release.
8. Verify that LLM tools cannot retrieve erased personal details and cannot fabricate completion receipts.
9. Inspect audit evidence, deadlines, tenant separation, retries and failure handling.

**Role and evidence check:** A platform-operated privacy workflow is not a replacement for the controller's Article 12 response duty, Article 17 decision or Article 19 notification duties. Each `DataHolding` and `ErasureTask` has an accountable organization and bounded-context owner; separate processing roles and retention rules may apply to different records. Test that an Article 17(3) legal-claims or statutory-retention exception is applied only where necessary and does not prevent deletion of unrelated contact data.

**Mandatory rule X002-006:** A block MUST NOT receive a RustCloud privacy-compatibility claim until its defined test profile passes. A failing or unreachable block must produce a visible exception, never a false global success.

## X002.11 Implementation Priorities

1. Define canonical privacy vocabulary, event schemas and OIDC/authorization policy contracts.
2. Create the inventory/provenance interface for personal data and derived AI records.
3. Implement a minimal orchestrator for erasure cases with per-block commands and receipts.
4. Prove the flow on CRM, Documents and RAG before extending it to Tender, BOBEX and Marketplace.
5. Implement backup restore reconciliation and third-party notification workflows.
6. Automate synthetic-data certification tests and publish measured coverage; treat untested capabilities as planned.

## X002.12 Normative Rules Summary

| ID | Required behavior |
| --- | --- |
| P-001 | Every personal-data-processing block declares its holdings and processing roles |
| P-002 | Every block implements discover, erase/restrict and verify contracts or a tested adapter |
| P-003 | Events and logs minimize personal data; tenant and subject references remain protected |
| P-004 | Source and derived records, including embeddings and agent memories, have traceable provenance |
| P-005 | Erasure is coordinated across blocks, with reliable retries and visible failures |
| P-006 | Model training on customer personal data is disabled by default |
| P-007 | Retention exceptions state legal basis, scope, restrictions and review points |
| P-008 | Restore-time reconciliation prevents erased data reappearing in production |
| P-009 | External recipients/processors and integration copies are included where applicable |
| P-010 | Completion has verifiable evidence and cannot be asserted solely by an LLM |

**Architectural invariant:** RustCloud's LEGO blocks can be technically and legally independent, but a person's applicable privacy rights must remain enforceable across the composed system. The platform may retain necessary business history under a lawful basis; it must not treat that history as a permanent entitlement to retain all associated personal data.

## X002.13 Legal and Regulatory References

- GDPR Regulation (EU) 2016/679, Articles 4(1), 4(7)–(8), 5, 12, 17, 19, 25, 28 and 32: <https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/>
- European Commission, responding to individuals' data protection requests: <https://commission.europa.eu/law/law-topic/data-protection/information-business-and-organisations/dealing-requests-individuals_en>
- European Data Protection Board, *2025 Coordinated Enforcement Framework report on the right to erasure* (published February 2026): <https://www.edpb.europa.eu/system/files/documents/2026-02/edpb_cef-report_2025_right-to-erasure_en.pdf>
- CNIL, *Ensuring and facilitating the exercise of data subjects' rights* (AI model-specific challenges): <https://www.cnil.fr/fr/node/165882>
