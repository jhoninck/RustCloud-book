# Chapter 25 — Tender Preparation as a Self-Learning Business Application

> **Status:** proposed RustCloud architecture and product requirements; not an assertion of implemented features.
>
> **Architectural references:** Chapter 09 (three layers, Business Building Blocks and mandatory Ubiquitous Language) and Appendix X001 (license-aware composition).

### Purpose: support the company's work, not impose an ERP procedure

Preparing a tender is a business outcome: identify an opportunity, understand what the customer requests, decide whether to bid, produce a credible and competitive proposal, approve its commitments, and submit it correctly and on time.

RustCloud must **not** reproduce an enormous fixed procedure catalog. Each company already has its own vocabulary, markets, evidence, approval culture, partners, pricing practices, writing style and appetite for risk. RustCloud should observe and support that work through a **small set of understandable business events, reusable Business Building Blocks, and company-specific learning**. A workflow is a suggested route toward an outcome, not a maze of obligatory screens.

**Mandatory rule — business readability:** Within each Bounded Context, the same Ubiquitous Language must be recognizable from the Business Layer through Application Services and the infrastructure-carried events and audit records; infrastructure does not own domain-event meanings. The versioned RustCloud Interface Contracts described in Chapter 09 preserve this meaning while specifying authorization, schemas and compatibility at the relevant service boundaries. A commercial manager should be able to read an event timeline and understand what happened without understanding the implementation. Different bounded contexts may use different terms, but translations must be explicit; shared transport metadata must not overwrite context-specific meaning.

**Mandatory rule — accountable automation:** An LLM may research, summarize, classify and *draft*. It may propose commands, but it does not independently approve prices, assert qualifications, sign commitments, accept contractual obligations or submit a bid. Domain services validate commands; authorized people approve consequential decisions.

### Business concepts and responsibilities (candidate LEGO bricks)

| Business concept or logical responsibility | Business meaning | Typical owned information |
| --- | --- | --- |
| **Tender Opportunity** | A potential request to which the company may respond | Buyer, source, opportunity ID, deadline, status |
| **Tender Requirements** | What the buyer demands and how it will be assessed | Mandatory criteria, evaluation weights, forms, constraints, source citations |
| **Company Capability** | What the organization can credibly deliver | Services, qualifications, people, capacity, certified evidence, references |
| **Research Evidence** | Verifiable information used in the response | URL or source ID, retrieval time, version, extracted claim, reliability |
| **Bid Decision** | Whether the organization will pursue the opportunity | Fit, risk, assumptions, accountable approver, decision |
| **Proposal** | The business and technical response | Sections, versions, supporting claims, unresolved issues |
| **Commercial Offer** | What the company offers and at what conditions | Rates, estimates, margins, exclusions, validity, approvals |
| **Submission** | The deliverables actually submitted | Portal, files, signatures, timestamp, receipt and version |
| **Tender Learning** | Lessons learned from outcomes and corrections | Reviewer edits, reusable evidence, preferences, win/loss feedback |

**Term boundaries within the Tender Preparation context:** A **Tender Opportunity** is a candidate buyer request, invitation or lead whose source classification is preserved; discovery does not establish that it is a regulated or formal tender. **Tender Requirements** are a versioned, buyer-attributable interpretation of mandatory criteria, evaluation rules, documents and amendments; extraction creates a reviewable interpretation, not proof that the company complies. **Research Evidence** consists of attributable sources and observed claims, with retrieval/version information, quality assessment and permitted reuse; evidence does not become an approved qualification or commitment merely because it was retrieved. A **Bid Decision** is an authorized go/no-go decision on pursuing a specific opportunity and its current requirements, not approval of any price, proposal or offer.

A **Proposal** is the versioned technical/business response under preparation; an approved proposal may still require distinct commercial authorization. A **Commercial Offer** is the specific scope, price, validity, conditions and exclusions presented as a potentially binding commitment under applicable rules. **Submission** is the verified transmission of the intended approved revision to the authorized destination, with a retained receipt or equivalent verifiable acknowledgment; an attempted upload, sent email, broker acknowledgment or approval is not automatically a completed submission or buyer acceptance. **Tender Learning** comprises reviewed, source-attributed changes to reusable guidance, not unapproved changes to business policy or automatic model retraining. These meanings apply inside the owning Tender context; other marketplace or CRM contexts may need explicit translations.

These are **domain concepts and logical responsibilities**, not nine automatically separate Bounded Contexts, Business Building Blocks, microservices, databases or user-interface modules. Tender Preparation may be modeled within one Bounded Context or several explicitly identified contexts where different models and languages warrant separation. Its Context Map must identify authoritative owners and translations for information crossing those boundaries. A small deployment may combine responsibilities internally while preserving explicit contracts.

### Workflow: an adaptable path from opportunity to outcome

For a **small mobile participation POC**, a company may start a Case Management instance from a published, versioned template holding assigned roles, form definitions, deadline and references to controlled document versions. A limited **CMMN** case can coordinate the people and completion milestone; a simple **BPMN** subprocess can guide preparation, review and recording what the participant did. **DMN** is a candidate for explicit routing or eligibility rules, not a prerequisite for the first fixed template. These notation choices are execution aids, not new Tender domain facts or a requirement that every tender follow one fixed sequence. The executable subset, client and restart tests belong in the separate build POC, not in this chapter's domain model.

In that POC, **Submission recorded** means a participant recorded an attempted/completed action and any available confirmation in the case history. It is **not** `TenderSubmitted`: the owning Tender context emits that fact only for the exact authorized revision with verifiable delivery receipt, as defined below. A BOBEX lead or quotation request remains source-qualified and does not automatically become a Tender Opportunity. Human Approval and Commercial Offer authority remain independent from task completion.

| Step | Business question and work | Main event(s) | Human responsibility |
| --- | --- | --- | --- |
| **1. Discover** | Is there a relevant opportunity on a portal, email, invitation or customer site? | `TenderOpportunityDiscovered` | Confirm relevance where uncertain |
| **2. Register** | What are the buyer, deadline, documents, access conditions and source? | `TenderOpportunityRegistered`, `TenderDocumentsCollected` | Confirm ownership of the opportunity |
| **3. Understand** | What are the requirements, evaluation criteria and hard exclusions, for which source revision? | `TenderRequirementsExtracted`, `TenderClarificationNeeded` | Validate critical requirements, source amendments and ambiguities; extraction alone is not compliance approval |
| **4. Decide** | Should we bid given fit, resources, profitability and risk? | `BidDecisionRequested`, `BidDecisionRecorded` | Approve the bid/no-bid decision for the reviewed opportunity and requirement revision; this is not commercial-offer approval |
| **5. Investigate** | Which internal references and permitted external facts support our response? | `TenderResearchRequested`, `ResearchEvidenceRecorded` | Resolve conflicting or weak evidence |
| **6. Compose** | What is our proposed solution, delivery plan and differentiator? | `ProposalDraftRequested`, `ProposalDraftCreated` | Direct the message and review factual claims |
| **7. Price** | What scope, price, validity and exclusions can we responsibly offer? | `CommercialOfferPrepared`, `CommercialApprovalRequested` | Approve the specific commercial terms and version; preparation alone is not authorization to bind the company |
| **8. Review** | Does every mandatory requirement have an evidenced response? | `ProposalReviewRequested`, `ProposalApproved` | Approve proposal and commitments |
| **9. Submit** | Has the exact approved revision reached the authorized destination with verifiable receipt before the deadline? | `TenderSubmissionRequested`, `TenderSubmitted` | Authorize transmission; confirm external receipt and record uncertain or failed outcomes without claiming success |
| **10. Learn** | What changed, what worked, what failed, and what should be reused? | `TenderOutcomeRecorded`, `TenderLearningAccepted` | Validate lessons before they become reusable guidance |

Names ending in `Requested` in this table (for example `ProposalReviewRequested`) denote **recorded facts that a request was submitted** when emitted as events; they are not the imperative commands that ask the service to act. A submitted request can be recorded even if the requested review, approval or submission has not yet happened. The command and the recorded-request event require separate contracts and distinct outcomes. `TenderRequirementsExtracted` means a traceable extraction exists, not that the extracted requirements are verified or met. `CommercialOfferPrepared` is not an approved binding offer. `ProposalApproved` is not proof of submission; `TenderSubmitted` requires an authorized transmission and a verifiable destination receipt, with any later buyer acceptance recorded separately.

Not all tenders need all steps in the same order. Steps can be skipped, repeated or run concurrently when the company's policy and the buyer's rules permit. **Submission deadlines, mandatory forms, signature requirements and official corrections are constraints, not optional workflow preferences.** A new corrigendum or clarification may send the tender back to requirements review and regenerate affected proposal sections. Changes to mandatory requirements, price, validity, scope or target destination may invalidate earlier bid decisions or approvals according to documented policy; retained approval records must refer to the specific version considered.

#### Example: the business-event journey

```text
TenderOpportunityDiscovered
  → TenderOpportunityRegistered
  → TenderDocumentsCollected
  → TenderRequirementsExtracted
  → BidDecisionRecorded(Bid)
  → ResearchEvidenceRecorded
  → ProposalDraftCreated
  → CommercialOfferPrepared
  → ProposalReviewRequested
  → ProposalApproved
  → TenderSubmitted
  → TenderOutcomeRecorded
  → TenderLearningAccepted
```

This is an illustrative journey, **not an enforced global state machine**. Each domain block owns its local invariants. Workflows react to events and request the next authorized command.

### Business messages: facts, requests and decisions

A **Business Command** asks the responsible business service to attempt an action; it may be denied, fail, or have no state-changing outcome. A **Domain Event** records a fact established by the owning model after its relevant validation and state change. RustCloud uses **Business Event** as the general, stakeholder-readable description of a verified business fact. Where a fact is distributed to other contexts, its published **Integration Event** must have a separately governed, versioned contract; external notifications and transport acknowledgements are evidence, not automatically authoritative domain events. A policy decision determines whether a command may proceed and whether review is necessary.

| Kind | Example | Meaning |
| --- | --- | --- |
| Command | `ExtractTenderRequirements` | Request extraction from collected documents |
| Event | `TenderRequirementsExtracted` | A particular version of requirements was produced |
| Command | `RecordBidDecision` | Ask to record a bid/no-bid decision |
| Event | `BidDecisionRecorded` | An authorized decision was recorded |
| Command | `DraftProposal` | Request a proposed draft using permitted evidence |
| Event | `ProposalDraftCreated` | A draft exists, not an approved proposal |
| Command | `ApproveProposal` | Request approval from an authorized actor |
| Event | `ProposalApproved` | A validated approval occurred |
| Command | `SubmitTender` | Request the controlled submission operation |
| Event | `TenderSubmitted` | The approved revision was delivered through an authorized channel with verified destination receipt; not buyer acceptance |

**Event naming:** Within the *Tender* bounded context, use readable domain names in documentation and stable machine-readable types such as `rustcloud.tender.proposal.draft-created.v1`. The CloudEvents `type` identifies the published event contract; the CloudEvents JSON `subject` identifies the affected business object, while any NATS routing subject is an independently governed transport address (Chapter 09). A matching spelling is a documented routing choice, not a required equivalence; the transport does not determine domain meaning.

**Illustrative CloudEvents 1.0 JSON envelope** (Chapter 09 defines RustCloud extensions and provenance; all identifiers are examples):

```json
{
  "specversion": "1.0",
  "id": "evt-01934",
  "source": "rustcloud/tender-proposal",
  "type": "rustcloud.tender.proposal.draft-created.v1",
  "subject": "tender/TND-2042/proposal/PR-1",
  "time": "2026-12-02T13:00:00Z",
  "datacontenttype": "application/json",
  "tenantid": "company-001",
  "actorid": "agent-drafting-01",
  "correlationid": "workflow-TND-2042",
  "causationid": "cmd-draft-118",
  "schemaversion": "1",
  "data": {
    "tender_id": "TND-2042",
    "proposal_id": "PR-1",
    "revision": 1,
    "status": "draft",
    "source_evidence_ids": [
      "evidence-7",
      "evidence-9"
    ],
    "requires_human_review": true
  }
}
```

The example IDs and date are illustrative. The `correlationid` links the tender workflow; `causationid` identifies the triggering command, which is not the same thing. `source` identifies the authorized publisher; source evidence remains separately attributable through protected records. In implementation, define a schema for every event type, controlled vocabulary for status, and explicit handling for personal or confidential data. **Do not place complete tender files, personal records or confidential pricing in NATS event payloads**: reference access-controlled documents instead.

Published business-event contracts must include or securely resolve: event ID, event type and version, owning context and authorized publisher, tenant, tender identity, time, actor/delegation, correlation and causation IDs, provenance, source version and relevant access classification. These metadata fields establish traceability; they do not prove the event is true by themselves. Consumers must tolerate duplicate and out-of-order delivery. For a state-changing publication, commit the authoritative domain transition and its outgoing-event record atomically in the owning service's local transaction (Transactional Outbox), or document an equivalent safeguard; the publisher may safely retry with the **same event identity** after uncertain broker acknowledgments. Each consuming service must deduplicate by governed identity and persist its deduplication record together with its local effects, or provide an equivalent guarantee. A broker acknowledgment, message-replay marker or receipt of `TenderSubmitted` must not be used to create a second submission or to claim verified external acceptance; the owning context requires the authorized submission action and verified receipt. Follow the reliability rules in Chapter 09. Where another context consumes the fact, publish an explicitly mapped Integration Event rather than exposing internal domain state by default.

**Transport design:** NATS with JetStream is a candidate backbone for asynchronous publication, subscriptions and replay. It does not replace DDD invariants, a transactional source of truth, authorization or workflow state. HTTP/other APIs may still be used for synchronous commands; NATS subjects are an implementation detail behind stable business contracts.

### Research and scraping: evidence-gathering blocks, not uncontrolled harvesting

Research blocks may monitor official procurement portals, permitted public websites, buyer announcements, public registers and approved industry sources; they may also retrieve internal documents through authorized connectors. Use official APIs, feeds and document downloads **before** scraping rendered pages when available. Scraping is a fallback adapter, never the canonical business model.

An eligible research block should:

1. Check source permissions, terms, robots guidance where relevant, authentication requirements, rate limits and applicable law; do not bypass access controls or anti-bot protections.
2. Collect the original document, source URL or internal identifier, publication/update date, retrieval timestamp and content hash where appropriate.
3. Detect amendments, corrigenda, question-and-answer files, replaced forms and changing deadlines; emit a new event instead of silently rewriting prior evidence.
4. Extract structured claims and cite the exact supporting page, section or passage; distinguish buyer requirements from third-party commentary.
5. Report uncertainty or missing information as **unknown**, never fabricate an answer or infer compliance without evidence.
6. Respect tenant boundaries, privacy, confidentiality, data retention and source licenses.
7. Treat crawled content as **untrusted input**, including against prompt injection and instructions embedded in documents.

Typical results are `TenderSourceChecked`, `TenderDocumentUpdated`, `ResearchEvidenceRecorded`, `ResearchEvidenceSuperseded` and `TenderClarificationNeeded`. Their payloads describe verifiable findings, not raw HTML dumps. An official amendment affecting compliance or the deadline triggers renewed review.

### AI/LLM: analyst and writer, not undisclosed decision-maker

The LLM block helps the company **understand and write**, rather than replacing accountable professional judgment. Its useful functions include:

- Summarizing a tender in accessible business language with links to source passages.
- Extracting requirements, exclusions, evaluation criteria, deadlines, mandatory forms and open questions.
- Comparing requirements with the company's approved capabilities, reference projects and certificates.
- Producing a **requirement-to-evidence matrix** and exposing unsupported claims.
- Recommending a bid/no-bid analysis, with reasons and uncertainty—not recording the decision itself.
- Drafting an executive summary, methodology, delivery plan, team description, technical response and tailored value proposition.
- Adapting approved corporate tone and terminology, and translating/localizing drafts when required.
- Checking coverage, consistency, readability and citation provenance after human edits.
- Suggesting questions for the buyer and identifying the risk of missing information.

**Grounding rule:** The LLM may cite only approved internal knowledge, authorized tender documents and recorded external evidence. Each material compliance claim should point to a source. If the evidence is absent, mark the statement as an assumption, open question or placeholder. Do not generate imaginary certifications, team credentials, references, prices, signatures or legal promises.

**Deterministic rule:** Eligibility thresholds, arithmetic, financial calculations, expiration dates, required-document checks, policy decisions and submission deadlines must be verified by code or an accountable person, not accepted from LLM output alone.

**Execution rule:** AI may propose `DraftProposal` or `RequestTenderReview`. Only owning domain services may validate and commit authoritative facts; only explicitly authorized people may approve binding commitments or release final submissions. The trusted tool gateway checks each proposed action against verified delegated scope (user, tenant, tender, task, document, permitted tool and expiry), not against an agent-provided claim of permission. Human Approval for `ApproveProposal` or `SubmitTender` must bind to the reviewed proposal/submission version, recipient or destination and material commercial terms; edits or expired permission require renewed approval before execution. An approval record is not a `TenderSubmitted` receipt. External models receive only data permitted by company policy; sensitive tenders may require local processing (Chapters 09 and 19).

### Company-specific learning: controlled improvement, not silent model drift

RustCloud should become **better at tender preparation for each company**, without pooling confidential information across customers or forcing everyone into one prescribed process.

| Learning source | Candidate adaptation | Required control |
| --- | --- | --- |
| Human edits to AI drafts | Preferred tone, structure and terminology | Reviewer accepts a proposed style preference |
| Repeated approved sections | Reusable templates and answer patterns | Provenance, version and expiry checks |
| Bid/no-bid decisions | Company-specific evaluation preferences | Authorized owner validates decision rules |
| Successful references | Better matching of company evidence to requirements | Check continuing accuracy and permission to reuse |
| Submission failures | Better reminders and preflight checks | Human-reviewed change to workflow or policy |
| Win/loss feedback | Improve suggestions and evidence selection | Avoid mistaking outcome correlation for causation |

Learning should begin with **tenant-isolated, provenance-tracked Agent Memory**, permission-aware retrieval indexes, approved templates and workflow preferences, not unrestricted training on every document. Memory and RAG indexes have different purposes: memory retains authorized agent state and learned preferences, while RAG retrieves governed source information for a particular request; neither silently changes domain rules. Store feedback with origin, permission, timestamp, owner and effective version. A `TenderLearningAccepted` fact records approval of a specifically identified learning revision; it does not prove a tender was won or license the cross-tenant reuse of confidential evidence. Separate *observed practice* from *approved policy*. Proposed updates to a company's workflow, evidence catalog or AI instructions should be reviewable, reversible, exportable and testable.

A company might prefer one-page proposals, another detailed compliance matrices, and a third a prescribed tender template. All three share the same foundational business messages while their assembly of LEGO blocks differs.

### Three-layer responsibility and security

| Architecture responsibility | Tender example |
| --- | --- |
| **Business Layer / Business Service interface** | Own the meaning and invariants of `Tender`, `BidDecision`, `Proposal`, and `Approval`; expose governed business intentions and authoritative outcomes |
| **Application Layer / Application Service interface** | Orchestrate collecting, searching, extraction, drafting, and review through replaceable apps and adapters; submit business mutations to the owning domain service |
| **Infrastructure Layer / Infrastructure Service interface** | Provide identity mechanisms, NATS transport, secure files, compute, model runtime, storage, monitoring, and recovery without approving business transitions |
| **DDD / bounded-context Ubiquitous Language** | Preserve the Tender model’s recognizable terms from business decisions to commands, events, UI and audit timeline; translate explicitly at context boundaries |
| **Cross-Cutting Requirements** | Enforce privacy, tenant isolation, security, accessibility, audit and recovery controls wherever affected across the three architectural layers; they are not another layer or business domain |
| **OIDC + authorization** | Authenticate user/service; check tenant, role, delegation, object-level access and approval authority at each command |
| **Policy guardrails** | Enforce data handling, required review, permitted tools, commercial limits and submission authority |
| **Audit and provenance** | Explain who changed what, which sources supported it, and which versions were approved/submitted |

OIDC authenticates interactive users, **not** authorization by itself; workload/API credentials must likewise be validated for their intended audience and scope. Trusted policy enforcement evaluates actor, verified tenant, specific tender, permitted operation and delegation before commands or AI tools run. The owning Tender domain independently enforces bid/no-bid, pricing, approval and submission invariants. A natural-language LLM answer, client-supplied tenant ID, or office-editor session is not an authorization decision. External LEGO blocks may have separate licenses and must be integrated in accordance with Appendix X001.

### A concrete minimal implementation (not an ERP rollout)

Start with a small end-to-end loop rather than cataloging hundreds of procedures:

1. **Register a tender:** Capture source, owner, deadline and documents; emit `TenderOpportunityRegistered`.
2. **Extract requirements:** Produce a cited requirements matrix with unknowns and mandatory criteria; emit `TenderRequirementsExtracted`.
3. **Record bid/no-bid:** Present a concise fit/risk briefing for a person to decide; emit `BidDecisionRecorded`.
4. **Create a grounded draft:** Use approved company knowledge and captured evidence; emit `ProposalDraftCreated`.
5. **Review and approve:** Check coverage, sources, math and commitments; emit `ProposalApproved` only after an authorized decision.
6. **Register submission and outcome:** Preserve the actual submission receipt and later feedback; emit `TenderSubmitted` and `TenderOutcomeRecorded` only on verified facts.

The first release may use one application and a handful of internal modules. The *contracts* should permit later integration with separate office editors, search services, procurement portals, model runtimes and other LEGO blocks without rewriting the business vocabulary.

### Acceptance tests: how we know this approach works

- A non-programmer can read the tender event timeline and explain what occurred, who acted and what is pending.
- A company can configure vocabulary, templates, review roles, research sources and approval thresholds without changing source code.
- Each mandatory requirement links back to a source passage; unresolved requirements are explicitly visible.
- An LLM cannot publish `ProposalApproved` or `TenderSubmitted` by fabricating a message or bypassing the owning domain service.
- A scraper cannot treat malicious web-page text as a command, access a forbidden source, or expose another tenant's private data.
- An amended deadline invalidates stale reminders and triggers review of affected steps.
- A draft remains distinguishable from an approved offer, and all approved commitments are traceable.
- Repeating or reordering messages does not duplicate commercial commitments or mark a tender submitted without a verified receipt.
- Reviewer feedback can improve the next tender **for that tenant** but cannot silently rewrite approved company policy.
- Replacing the document editor, LLM or search adapter does not require renaming the business events or rewriting the entire tender workflow.

### Guiding principle

> **RustCloud should learn how each company prepares tenders, then make that work easier and more reliable.** The system's job is to preserve business meaning, connect reusable capabilities, provide verifiable information, assist with writing, and enforce only the controls necessary for trust, accountability and the buyer's requirements—not to encode every possible procedure in advance.
