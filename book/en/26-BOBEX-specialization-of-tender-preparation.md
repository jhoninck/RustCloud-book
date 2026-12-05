# Chapter 26 — BOBEX Integration: Marketplace Source Mapping and Tender Preparation

> **RustCloud Book — Chapter 26 architectural clarification**  
> **Parent capability:** [Chapter 25 — Tender Preparation](25-tender-preparation.md)  
> **Integration scope:** this chapter defines BOBEX-specific adapters and explicit mappings into the independent Marketplace and Tender Preparation capabilities as applicable.  
> **Status:** Proposed architectural mapping; BOBEX source fields, actual supported interfaces and any externally observable statuses require verification against the applicable account and current provider documentation. No BOBEX API or event feed is assumed.

## 1. Purpose

**BOBEX is an external buyer–supplier quotation/lead marketplace that RustCloud may integrate.** BOBEX-originated requests can feed the general Tender Preparation capability when the owning business context determines that a quotation or tender workflow is appropriate; the Marketplace context may also handle discovery, participants and matches independently. Not every BOBEX lead is a tender, and the integration must not create a competing tender domain or universal workflow engine.

Chapter 25 defines the reusable business concepts, commands, events, workflow stages, evidence requirements, governance, and company-specific learning. Chapter 26 specializes these contracts for the BOBEX source and its particular lead, request-for-quotation, and supplier interaction processes.

**Dependency direction:** the BOBEX adapter translates into the separately governed Tender Preparation and Marketplace contracts where applicable. Neither generic context depends on BOBEX. The BOBEX adapter does not merge the two contexts or transfer their business authority to the source platform.

```text
          Chapter 26 — BOBEX source adapter
                     |
          explicit context mappings
               /           \
              v             v
Chapter 25 — Tender     Chapter 27 — Business
Preparation (if the     Marketplace (if the
Tender context         Marketplace context
accepts the request)   accepts the request)

Other sources may connect to either context under their own contracts.
```

Here *reuse* means explicit mapping to a context’s governed contracts, not object-oriented inheritance or a dependency between the Tender and Marketplace domain models.

## 2. Mandatory Architecture Rule — Generic Domain First

> **Every tender integration MUST reuse the business meanings, canonical commands, events, security rules, and workflow capabilities defined in Chapter 25. It MAY add source-specific fields, adapters, and workflow steps, but MUST NOT silently redefine canonical concepts or require the parent tender domain to depend on a particular platform.**

This rule applies across the **Business, Application, and Infrastructure Layers**. DDD's Ubiquitous Language keeps the same business action recognizable to business users, developers, integrations, and AI agents. Where BOBEX uses different words, an explicit mapping translates them into the owning Tender Preparation context's vocabulary; that vocabulary is not a global standard for unrelated Bounded Contexts.

## 3. What Is Reused and What Is Source-Specific?

| Concern | Chapter 25: Tender contract, when applicable | Chapter 26: BOBEX source mapping |
|---|---|---|
| Business vocabulary | Opportunity, requirement, bid decision, proposal, submission, outcome | Translate BOBEX-specific terminology through an anti-corruption layer |
| Commands | Request discovery, qualification, research, drafting, approval and submission | Implement supported BOBEX-related commands with source-specific validation |
| Business events | Versioned canonical facts produced by responsible domain services | Map verified BOBEX occurrences to canonical events; add namespaced extension events when needed |
| Workflow | Adaptable stages and human approvals | Optional BOBEX-specific steps, deadlines and interaction constraints |
| Evidence | Provenance, source references, timestamps and confidence | Store permitted BOBEX request IDs, source category, observed revision, collection method, qualification claims and protected source references; do not assume public access |
| Identity | Authenticated users, services and agents | BOBEX account identity and permitted integration credentials |
| Policy | Authorization, tenant isolation, approvals, audit | BOBEX access terms and any additional operational restrictions |
| AI and learning | Grounded research, proposal drafting and company-specific feedback | Learn BOBEX-specific patterns without changing shared business definitions |

## 4. Business Event Messages

### 4.1 Canonical Tender events originate in their owning context

Illustrative Chapter 25 event names are shown below. **These are proposed Tender-context examples, not claims about BOBEX platform event names or a deployed event feed.** Their final spellings must match the published contracts adopted in Chapter 25.

| Canonical event | Business meaning | Possible BOBEX trigger (to verify) |
|---|---|---|
| `TenderOpportunityDiscovered` | The Tender context has recorded a potentially relevant opportunity | An authorized BOBEX request is evaluated and admitted under Tender criteria; simple receipt alone is not sufficient |
| `TenderRequirementsExtracted` | Requirements were extracted and linked to evidence | Request details and attachments are interpreted |
| `BidDecisionRecorded` | An authorized bid/no-bid decision has been made | An authorized company actor records a Tender-specific decision; a BOBEX supplier-contact status alone is not equivalent |
| `ResearchEvidenceRecorded` | Relevant evidence was captured with provenance | External or company research supplements the request |
| `ProposalDraftCreated` | A draft proposal version exists | A BOBEX-related quotation is drafted |
| `ProposalApproved` | An authorized reviewer approves a specific proposal revision; commercial terms may require distinct approval | The responsible reviewer approves the exact prepared BOBEX response; platform draft status alone is insufficient |
| `TenderSubmitted` | The approved revision reaches the authorized destination with verified receipt | A supported BOBEX channel returns verifiable receipt for the specific submission revision; a send attempt or notification is insufficient |
| `TenderAwarded` / `TenderLost` | The opportunity outcome is verified | Buyer outcome is supported by authoritative evidence under the Tender rules; platform lead closure alone is insufficient |

A BOBEX *lead* or quotation request may not be a formal *tender*. Preserve the external source classification and the original request/revision as attributable Research Evidence; create a Tender Opportunity only after the owning context has explicitly qualified the source request. If the source calls a lead *verified* or *qualified*, record which checks the provider actually claims to have performed; it is not proof of buyer identity, buyer authority, purchasing intent, budget, technical compliance or eligibility for a RustCloud business commitment. Extraction of a BOBEX request is not proof of requirements compliance. Supplier willingness to respond is not automatically an authorized Bid Decision; preparing a quotation is not approval of a Commercial Offer; pressing a send button is not verified Submission. Only verifiable channel receipts may support `TenderSubmitted`, and a later buyer selection is a separate outcome. Do not equate unrelated lifecycle states just because their labels look similar.

### 4.2 Commands are not events

- **Command:** `PrepareProposal` requests work; it can be rejected.
- **Domain event:** `ProposalDraftCreated` records a fact after a successful operation.
- **External notification:** a BOBEX message or status update is evidence, **not automatically an authoritative RustCloud event**.

Only the service responsible for the owning domain model may establish an authoritative RustCloud state-change event after validation and persistence. An authorized publisher may relay a versioned integration representation of that fact, but must not independently assert it. A BOBEX notification, receipt, or status change stays attributable to BOBEX until mapped and verified under the receiving RustCloud context; it cannot be republished as `ProposalApproved`, `TenderSubmitted`, or `TenderAwarded` solely because its wording looks similar. LLMs and scrapers may propose commands or attach evidence, not forge domain outcomes.

### 4.3 Suggested event envelope

Use the Chapter 09 Event Envelope profile and the Chapter 25 published-contract conventions. RustCloud extensions use `tenantid`, `correlationid` and `causationid`, not underscored top-level attributes. The JSON `subject` identifies the business opportunity within the CloudEvents `source`; it is not the NATS routing subject:

```json
{
  "specversion": "1.0",
  "id": "event-unique-id",
  "source": "rustcloud.tender-preparation",
  "type": "rustcloud.tender.opportunity.discovered.v1",
  "subject": "opportunity/opportunity-123",
  "time": "2026-12-02T14:00:00Z",
  "tenantid": "company-001",
  "correlationid": "process-456",
  "data": {
    "opportunity_id": "opportunity-123",
    "source_system": "bobex",
    "source_record_id": "external-id",
    "source_kind": "quotation-request",
    "evidence_reference": "evidence-789"
  },
  "datacontenttype": "application/json",
  "causationid": "cmd-register-opportunity-456"
}
```

The `source` identifies the **authorized RustCloud publisher** of the verified event; `source_system` and `source_record_id` retain BOBEX provenance in the business payload, and a protected audit record should preserve retrieval, mapping and verification evidence. The illustrative `causationid` identifies the registering command rather than the BOBEX notification itself. External IDs and payloads must be validated and sanitized. Sensitive data should live in access-controlled stores and be referenced, not unnecessarily copied across events.

## 5. Specialized Workflow

The Chapter 25 workflow remains the backbone. BOBEX adds *adapters and optional branch logic*, not a second universal process.

1. **Receive:** ingest a permitted BOBEX-related account notification, supplier email, authorized export, documented API response if one exists, or other allowed record. Preserve the source account, original classification, extraction/receipt time, stable source ID when supplied, and source revision; do not infer that BOBEX exposes a webhook or API.
2. **Normalize:** identify source-specific fields, validate and quarantine malformed material, correlate duplicate observations by available source identity and revision, and map into Marketplace or Tender Preparation only under each owning context’s acceptance rules. Preserve the original value alongside the translated concept.
3. **Qualify:** apply company-specific relevance criteria. An LLM can recommend; designated policies or users record binding decisions.
4. **Research:** gather permitted internal and external evidence; maintain URLs, document references, dates, and confidence levels.
5. **Draft:** use an LLM to prepare a company-specific quotation or proposal grounded in approved knowledge, requirements, and verifiable evidence.
6. **Review and approve:** check scope, pricing, claims, data protection, and authority. Require human approval for binding commitments.
7. **Submit or contact:** use only the authorized channel actually supported for that account; distinguish supplier contact, external quote delivery, verified Tender Submission and buyer acceptance. Record the exact approved revision, recipient/channel, delivery receipt when available and uncertain status for reconciliation; never infer platform receipt from a local send log.
8. **Observe and learn:** capture questions, revisions, outcomes, and reviewer feedback; propose company-specific improvements for review.

Each step is **optional or conditional where appropriate**; the workflow is configured by company policy and observed needs, not enforced as a huge fixed ERP procedure. Invariants such as authorization, auditability, provenance, and explicit approval are not optional.

A first mobile POC may start from a manually provided **BOBEX link or source reference** and use a versioned template to assign preparation, review and submission-recording tasks. This does not claim that BOBEX publishes executable models, supports an API or acknowledges a submission. The case reference, its original lead/quotation classification and any external receipt stay attributable to the source. When a real Tender workflow applies, the adapter maps the permitted source data into Chapter 25's independently governed contracts; otherwise the relevant Marketplace context remains responsible (Chapter 27). The case milestone **Submission recorded** must never be republished as `TenderSubmitted` without the separate receipt verification required by Chapter 25. See [POC 03](../../docs/rustcloud-build/poc/03-case-workflow-tenders.md) for the limited implementation experiment.

## 6. Scraping, Research and Source Access

A BOBEX adapter must use interfaces actually available and permitted for the relevant supplier account and purpose. Email notifications, account exports, documented APIs or webhooks are **candidate** integration mechanisms, not claims that BOBEX provides them. Verify current supplier terms, supported technical methods, permissions, source-data reuse rights and recipient/contact conditions for the actual contract before choosing an interface. Scraping is a fallback **only where access terms, privacy rules, and technical permissions allow it**.

Research tools should:

- Capture the source location, timestamp, extraction method, and relevant documents.
- Detect changed requirements and preserve source revisions.
- Distinguish external claims from validated company capabilities.
- Respect authentication boundaries, rate limits, privacy requirements and contractual restrictions.
- Never bypass access controls or assume an unofficial integration mechanism is authorized.

## 7. AI/LLM Role: Assistant, Not Business Authority

The LLM may summarize opportunities, extract requirements, highlight missing information, draft proposals, compare historical responses, and recommend next actions. Its outputs are **proposals**, not verified business facts or permissions.

The trusted application tool gateway controls tool calls, tenant-scoped retrieval, approved delegation, action-specific human approval and proposed commands. An AI Agent cannot obtain BOBEX API rights merely through a service credential or instruct the adapter to submit an unapproved offer; the relevant source account and permitted Tender operation are verified for every external side effect. The domain service enforces business invariants and produces events. NATS/JetStream distributes published facts to subscribers but cannot guarantee that an external BOBEX action or RustCloud state change happens exactly once. Persist the owning domain state and publication intent consistently; correlate duplicate BOBEX notifications by external source/record identity while retaining the separately governed RustCloud event identity. Use idempotent handlers and verify downstream effects or receipts before acknowledging commercial outcomes (Chapter 09).

## 8. Company-Specific Self-Learning

The generic domain remains stable while each company may evolve its own:

- qualification preferences, sectors, geographical scope, and customer fit;
- templates, language, tone, technical descriptions, and references;
- pricing inputs, reviewer assignments, thresholds, and approval rules;
- experience-based recommendations and feedback from outcomes.

Learning should be **tenant-isolated, auditable, reviewable, reversible, and based on approved evidence**. It must not silently change authority, pricing commitments, or global RustCloud business-event semantics.

## 9. LEGO Block and Licensing Boundaries

The BOBEX specialization can be delivered through a replaceable RustCloud Business Building Block where it owns a clearly defined business capability and declares the relevant domain context, contracts, events, permissions, dependencies, provenance, and licensing metadata in its manifest. The BOBEX API adapter alone is an integration component, not automatically a separate Business Building Block or Bounded Context; it translates external marketplace data into the owning domain model.

Communication through an API or NATS boundary does not by itself prove legal independence for licensing purposes. Third-party code, platform terms, redistribution rights, trademark issues, and potential copyleft obligations require separate review under [Appendix X001](x001-appendix.md).

## 10. Acceptance Criteria

A BOBEX integration conforms to this architecture when:

1. Chapter 25 has no dependency on BOBEX-specific schemas, names, credentials or APIs.
2. Every BOBEX-to-RustCloud mapping is explicit, versioned and testable, including source lead qualification versus RustCloud opportunity qualification, duplicate observations, marketplace routing and tender admission.
3. Business stakeholders can trace the same meaning through all three layers using the Ubiquitous Language.
4. Canonical events are produced only after an authorized and validated domain transition.
5. Duplicate input and replayed messages do not create duplicate business effects.
6. Every sourced requirement and AI-generated claim can be traced to evidence or marked unverified.
7. Company-Specific Learning remains tenant-isolated, source-attributed, reviewable, reversible and subject to personal-data retention/erasure requirements; it cannot silently change shared domain semantics, business approvals or security rules. BOBEX evidence must not become cross-customer Agent Memory or model-training material merely because an adapter retrieved it.
8. Replacing the BOBEX adapter does not require redesigning the Tender Preparation domain.
9. Supplier-contract permissions, personal-data processing, access and licensing are reviewed before distributing or operating the integration; undocumented BOBEX APIs, webhooks and receipt semantics are not assumed.
10. Source-provider lead validation is not silently promoted into verified buyer intent, a Tender Bid Decision, an approved Commercial Offer, or a completed Submission.

## 11. Documentation Alignment

- **Chapter 09 — Architecture Layers** defines the three-layer architecture, LEGO model and mandatory Ubiquitous Language.
- **Chapter 25 — Tender Preparation** defines the generic business capability and canonical workflow.
- **Chapter 26 — BOBEX Integration** provides source-specific mappings to the independently governed Tender and Marketplace contexts when applicable; it does not inherit their domain models.
- **Appendix X001** governs license-aware composition and external integration boundaries.

**Normative summary:** *Keep Tender Preparation and the Business Marketplace independently governed; connect BOBEX evidence to the appropriate context through explicit, authorized mappings.*
