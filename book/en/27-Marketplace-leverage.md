# Marketplace Leverage — A Composable, Self-Learning Business Marketplace

> **RustCloud Book — Chapter 27**  
> **Status:** Proposed architecture and business-event specification; not a claim of implemented functionality.  
> **Related chapters:** [09 — Architecture Layers](09-Architecture-layers.md), [25 — Tender Preparation](25-tender-preparation.md), [26 — BOBEX Specialization](26-BOBEX-specialization-of-tender-preparation.md), and [X001 — License-Aware Business Building Blocks](x001-appendix.md).

## 1. Purpose and scope

**Terminology boundary:** This chapter defines the **Business Marketplace**: a marketplace for commercial opportunities among buyers, suppliers, and other authorized participants. It is distinct from the **RustCloud Improvement Marketplace** (Chapter 07), which governs proposals, sponsorship, implementation, testing, and release of software improvements. These are separate business contexts, even when they share RustCloud identity, policy, messaging, and Business Building Block interfaces. An integration between them requires an explicit context mapping; neither reuses the other's domain-event names merely because both are called marketplaces.

A marketplace is more than a catalog of listings. It coordinates **business opportunities among multiple independent participants**, from discovery and matching through offers, acceptance, delivery, feedback, and possible disputes. RustCloud should provide these capabilities as **reusable LEGO Business Building Blocks**, governed by a shared DDD vocabulary, business-event contracts, identity, authorization, and company-specific learning.

This chapter defines a **separate Business Marketplace bounded context**, which may coordinate with the generic Tender Preparation capability of Chapter 25 when a particular opportunity actually enters a tender workflow. It does not inherit the Tender domain model or redefine that context’s commands or events. Marketplace-specific concepts have their own business meaning and accountable owners. The result must remain readable by business stakeholders without a coding background.

> **Mandatory architecture rule — compose, do not conflate.** Marketplace processes MUST retain their own governed meanings for listings, participants, matching, offers, commitments, fulfillment, disputes, and reputation. Where an authorized workflow actually enters Tender Preparation, it MUST use Chapter 25’s published contracts through explicit, auditable, versioned context mappings. A Marketplace offer, acceptance or submission is not automatically a Tender proposal, Bid Decision or `TenderSubmitted` fact.

This is **cross-context composition and translation**, not object-oriented class inheritance and not a requirement to deploy a particular microservice layout.

### BOBEX is also a marketplace

**BOBEX (Chapter 26) is a buyer–supplier quotation marketplace and a potential input to Tender Preparation.** Its external leads, buyer requests and supplier introductions belong to source-specific Marketplace integration until an owning context admits a request to the Tender workflow. The adapter may translate permitted source records into either context, but no BOBEX lead, match or quoted price automatically becomes an authorized Tender decision or completed contract. It MUST NOT duplicate the generic tender engine or invent alternate meanings for shared events.

```text
                  Chapter 25 — Tender Preparation
            Opportunity → Requirements → Bid → Proposal
                                 |
                          shared contracts
                                 v
                 Chapter 27 — Marketplace Leverage
          Participants → Listing → Match → Offer → Fulfillment
                                 ^
                                 |
                  Chapter 26 — BOBEX Integration
                    (uses both capabilities)

Other integrations: industry marketplaces, procurement portals,
partner networks, and company-specific marketplaces.
```

The diagram illustrates a possible integration, **not** a required dependency or a claim that every Marketplace offer passes through Tender Preparation. The Tender and Marketplace bounded contexts remain independent of one another and of any external vendor.

## 2. Historical illustration and explicit disclaimer

**Historical example only — Silk Road:** The former Silk Road online marketplace is sometimes cited in discussions of generic marketplace mechanisms such as listings, matching, seller reputation, and dispute handling. It was associated with illegal trade, including illicit drug sales, and is **not** a model for RustCloud's permitted commercial activities.

**RustCloud and Infochain have no affiliation with Silk Road, do not endorse it, and do not support, facilitate, or seek involvement in drug trafficking, illicit commerce, money laundering, or circumvention of law enforcement.** No historical reference in this chapter authorizes prohibited goods, illegal payments, anonymous illicit dealing, or concealment of unlawful activity.

Any architectural observation is strictly limited to **general, lawful marketplace concepts** that also appear in legitimate B2B platforms. RustCloud's intended domain is **lawful, accountable business collaboration and procurement**, including participant verification, traceability, consumer/business protections where applicable, privacy, and regulatory compliance. When a listing is unlawful, restricted, fraudulent, or otherwise impermissible, the policy layer must prevent publication or execution and route it for authorized review.

## 3. Context-owned business vocabulary and mappings

| Business term | Plain-language meaning | DDD owner / contract |
| --- | --- | --- |
| **Participant** | A buyer, supplier, operator, or authorized representative | Marketplace Identity context |
| **Marketplace** | A governed venue connecting participants | Marketplace context |
| **Listing** | A published request or offer discoverable by permitted participants | Listing context |
| **Opportunity** | A business request that may merit a response | Tender context when applicable |
| **Match** | A proposed relationship between a listing and an eligible participant | Matching context |
| **Offer** | Proposed terms for delivering a product or service | Marketplace Offers; mapped explicitly to Tender Commercial Offer where appropriate |
| **Proposal** | A structured response explaining how requirements will be met | Tender Proposal context, Chapter 25 |
| **Commitment** | Terms accepted by authorized parties | Agreement / Commitment context |
| **Fulfillment** | Performance of an agreed delivery or service | Fulfillment context |
| **Dispute** | A disagreement requiring documented resolution | Dispute context |
| **Reputation** | Evidence-based account of verified marketplace performance | Trust and Reputation context |
| **Evidence** | Source material supporting claims, decisions, or outcomes | Research Evidence, Chapter 25, and relevant owner |

This table is a **cross-context vocabulary map**, not one shared Ubiquitous Language spanning all listed contexts. Its named owners are proposed modeling boundaries, to be validated through domain modeling and recorded in a Context Map. A **listing is not necessarily a tender**, a **match is not a bid decision**, an **offer is not necessarily an accepted contract**, and an **external status message is not automatically a verified RustCloud business event**. Terms must remain consistent within each Bounded Context; documented adapters translate differences between contexts and external platforms.

## 4. LEGO blocks and responsibilities

| Logical capability or supporting integration | Owns | Does not own |
| --- | --- | --- |
| Participant & Organization | Identity links, organizational membership, verification status | Arbitrary access to other tenants |
| Listing & Discovery | Listings, visibility, revisions, availability | Acceptance of legal commitments |
| Matching | Eligibility criteria and explainable match recommendations | Final commercial decisions |
| Tender Preparation (Chapter 25) | Opportunity, requirements, bid/no-bid, proposal, approval, submission | Marketplace reputation and platform administration |
| Offers & Negotiation | Marketplace offer versions and counteroffers | Unilateral alteration of accepted terms |
| Commitment & Fulfillment | Accepted obligations, delivery milestones, confirmation | Unverified claims of successful delivery |
| Dispute & Resolution | Cases, evidence, decisions, appeals where applicable | Secret or unreviewable adjudication by an LLM |
| Trust & Reputation | Verified feedback, moderation outcomes, reputation projections | Inference of guilt from unverified allegations |
| Research Connectors | Permitted retrieval, provenance, source revisions | Policy bypass or fabricated evidence |
| AI Assistant & Learning | Recommendations, drafts, feedback-driven suggestions | Binding approvals, policy changes, unauthorized actions |

These are **logical boundaries**, not a mandated number of servers, databases, screens, or processes. A small installation may combine them while retaining clear business meaning and ownership. Domain capabilities are candidates for Business Building Blocks when they meet the Chapter 09 contracts; research connectors and AI integration components are supporting adapters or application services unless they independently satisfy those business-capability criteria.

## 5. Business events: established facts, not instructions

Commands request an action and may be denied. Domain events record facts validated by their owning Bounded Context. A published marketplace event is a versioned Integration Event when consumed across service or context boundaries; the publisher must derive it from an authorized, committed outcome with explicit mapping. An external marketplace notification or delivery acknowledgement is evidence, not itself proof of a RustCloud business transition. Policy decisions determine whether the requested action is permitted or requires approval.

### 5.1 Reused events from Chapter 25

When marketplace participation leads to a tender or quotation workflow, reuse Chapter 25's established names and meanings:

| Canonical Tender event | Marketplace relevance |
| --- | --- |
| `TenderOpportunityDiscovered` | A marketplace request is recognized as a potential tender opportunity |
| `TenderOpportunityRegistered` | The opportunity is formally recorded by the Tender context |
| `TenderRequirementsExtracted` | Buyer requirements have been extracted with supporting evidence |
| `BidDecisionRecorded` | An authorized bid/no-bid decision has been recorded |
| `ResearchEvidenceRecorded` | Relevant evidence has been registered with provenance |
| `ProposalDraftCreated` | A company-specific proposal draft exists |
| `CommercialOfferPrepared` | Commercial terms have been prepared for approval |
| `ProposalApproved` | A specified proposal revision has been approved |
| `TenderSubmitted` | The submission channel has confirmed receipt |
| `TenderOutcomeRecorded` | The tender outcome has been verified and recorded |
| `TenderLearningAccepted` | A reviewed learning suggestion has been accepted |

Not all marketplace offers are tenders. A listing or request for quotation may remain entirely within the Marketplace bounded context until an owning service determines that Tender Preparation is needed. Map source requests, research evidence and requirements explicitly; `MarketplaceOfferSubmitted` is a fact in the Marketplace context and must not automatically be translated to `TenderSubmitted`. A Tender Bid Decision does not authorize Marketplace Offer Acceptance or a binding Commercial Offer. **Do not emit `TenderSubmitted` merely because a marketplace message was sent; require the Chapter 25 approved revision, authorized destination, receipt and validation criteria.**

### 5.2 Marketplace-specific events

The following are **proposed canonical event contracts**, not assertions about any external marketplace's API. Names are in past tense. Their machine-readable forms are versioned independently of the transport.

| Event | Occurs when | Minimum business facts |
| --- | --- | --- |
| `MarketplaceParticipantRegistered` | An organization or user joins a marketplace | `marketplace_id`, `participant_id`, `role` |
| `MarketplaceParticipantVerified` | An authorized verification process confirms status | `participant_id`, `verification_type`, `validity_reference` |
| `MarketplaceListingPublished` | A permitted listing becomes visible to its intended audience | `listing_id`, `publisher_id`, `listing_type`, `revision` |
| `MarketplaceListingUpdated` | The authoritative listing revision changes | `listing_id`, `revision`, `changed_fields` |
| `MarketplaceListingWithdrawn` | Publication ends by an authorized action | `listing_id`, `reason_code` |
| `MarketplaceMatchSuggested` | A candidate match is computed and recorded | `listing_id`, `participant_id`, `match_reference`, `basis` |
| `MarketplaceMatchAccepted` | An authorized participant accepts a match or introduction | `match_id`, `participant_id` |
| `MarketplaceOfferSubmitted` | A verified offer reaches the intended marketplace destination | `offer_id`, `listing_id`, `revision`, `receipt_reference` |
| `MarketplaceCounterofferRecorded` | A counteroffer version is recorded | `offer_id`, `previous_revision`, `new_revision` |
| `MarketplaceOfferAccepted` | Acceptance is verified under applicable rules | `offer_id`, `accepted_revision`, `authorized_party_id` |
| `MarketplaceCommitmentRecorded` | A binding obligation is independently validated and stored | `commitment_id`, `accepted_terms_reference`, `parties` |
| `MarketplaceFulfillmentReported` | A party reports completion or delivery | `commitment_id`, `report_id`, `evidence_reference` |
| `MarketplaceFulfillmentConfirmed` | Authorized verification confirms fulfillment | `commitment_id`, `confirmation_reference` |
| `MarketplaceDisputeOpened` | A disagreement is formally registered | `dispute_id`, `commitment_id`, `reason_code` |
| `MarketplaceDisputeResolved` | A permitted resolution is finalized | `dispute_id`, `decision_reference`, `authorized_actor` |
| `MarketplaceFeedbackRecorded` | Reviewable feedback is submitted | `participant_id`, `related_transaction_id`, `feedback_reference` |
| `MarketplaceReputationUpdated` | A transparent, governed reputation projection changes | `participant_id`, `calculation_version`, `evidence_reference` |
| `MarketplaceLearningAccepted` | Company-specific learning is reviewed and accepted | `tenant_id`, `learning_id`, `approver_id` |

**Avoid event inflation:** a real state change or accountable business decision merits an event; every UI click, search query, token streamed by an LLM, or temporary draft does not. Operational telemetry is not automatically a business event.

### 5.3 Commands versus events

| Command (request) | Business event (validated result) |
| --- | --- |
| `PublishMarketplaceListing` | `MarketplaceListingPublished` |
| `SuggestMarketplaceMatch` | `MarketplaceMatchSuggested` |
| `SubmitMarketplaceOffer` | `MarketplaceOfferSubmitted` |
| `AcceptMarketplaceOffer` | `MarketplaceOfferAccepted` |
| `ConfirmMarketplaceFulfillment` | `MarketplaceFulfillmentConfirmed` |
| `OpenMarketplaceDispute` | `MarketplaceDisputeOpened` |
| `RecordMarketplaceFeedback` | `MarketplaceFeedbackRecorded` |
| `AcceptMarketplaceLearning` | `MarketplaceLearningAccepted` |

An accepted offer **does not automatically prove payment, delivery, or lawful completion**. These are separate concepts requiring their own validation, evidence, and where appropriate events.

### 5.4 Proposed event envelope

Use the Chapter 09 Event Envelope profile and Chapter 25 conventions, preserving tenant, actor, correlation, causation, provenance, access classification, and version. The JSON `subject` identifies the listing in the producing context, not the NATS routing destination. Example:

```json
{
  "specversion": "1.0",
  "id": "evt-marketplace-00042",
  "source": "rustcloud/marketplace-listings",
  "type": "rustcloud.marketplace.listing.published.v1",
  "subject": "marketplace/M-01/listing/L-202",
  "time": "2026-12-02T15:00:00Z",
  "datacontenttype": "application/json",
  "tenantid": "company-001",
  "actorid": "user-17",
  "correlationid": "workflow-L-202",
  "causationid": "cmd-publish-202",
  "schemaversion": "1",
  "data": {
    "marketplace_id": "M-01",
    "listing_id": "L-202",
    "publisher_id": "participant-55",
    "listing_type": "request-for-quotation",
    "revision": 1,
    "visibility": "verified-suppliers",
    "source_system": "rustcloud-native",
    "evidence_reference": "evidence-L-202"
  }
}
```

Example values are illustrative. The `source` identifies the authorized RustCloud publisher of the validated event; the original external platform is captured separately in source provenance. The `correlationid` follows the listing journey and `causationid` identifies its triggering command; the IDs are not interchangeable. Define schemas and compatibility rules before implementation; do not silently rename Chapter 25 fields. Event payloads should reference protected records instead of distributing personally identifiable information, confidential bids, or contract documents on the bus.

## 6. Workflow: small, understandable, adaptive steps

| Step | Business purpose | Typical event(s) | Human or policy gate |
| --- | --- | --- | --- |
| 1. Onboard | Register and verify legitimate participants | `MarketplaceParticipantRegistered`, `MarketplaceParticipantVerified` | Identity, legality, permissions |
| 2. Publish | Create a lawful, accurately described listing | `MarketplaceListingPublished` | Listing policy and publication authority |
| 3. Discover | Find relevant listings and possible partners | `MarketplaceMatchSuggested` | Explainability and anti-discrimination checks where relevant |
| 4. Qualify | Decide whether an opportunity merits a bid | `TenderOpportunityDiscovered`, `BidDecisionRecorded` | Company-specific criteria and authorized decision |
| 5. Research and draft | Gather evidence, write proposal/quotation | `ResearchEvidenceRecorded`, `ProposalDraftCreated` | Source verification, claim review |
| 6. Negotiate | Submit offer and revise terms if appropriate | `MarketplaceOfferSubmitted`, `MarketplaceCounterofferRecorded` | Pricing and commitment approval |
| 7. Commit | Verify acceptance and agreed terms | `MarketplaceOfferAccepted`, `MarketplaceCommitmentRecorded` | Authorized parties and legal terms |
| 8. Fulfill | Deliver and confirm work or goods | `MarketplaceFulfillmentReported`, `MarketplaceFulfillmentConfirmed` | Evidence-backed confirmation |
| 9. Resolve and review | Handle disagreement and verified feedback | `MarketplaceDisputeOpened`, `MarketplaceDisputeResolved`, `MarketplaceFeedbackRecorded` | Fair, documented process |
| 10. Learn | Improve matching, drafting, and coordination for this company | `MarketplaceLearningAccepted` | Tenant-approved, reversible changes |

**This is a menu of business outcomes, not an SAP-style universal procedure.** Each company may rearrange, combine, or omit optional stages. Mandatory legal checks, verification, approvals, and audit requirements cannot be learned away.

Illustrative flow:

```text
MarketplaceListingPublished
     → MarketplaceMatchSuggested
     → TenderOpportunityDiscovered           (only if tender preparation applies)
     → BidDecisionRecorded                   (Chapter 25)
     → ProposalDraftCreated                  (Chapter 25)
     → ProposalApproved                      (Chapter 25)
     → MarketplaceOfferSubmitted
     → MarketplaceOfferAccepted              (only after verified acceptance)
     → MarketplaceCommitmentRecorded         (only after legal/authority checks)
     → MarketplaceFulfillmentConfirmed       (only after evidence verification)
     → MarketplaceFeedbackRecorded
     → MarketplaceLearningAccepted           (only after review)
```

## 7. Where BOBEX fits

BOBEX is an important example of **two LEGO capabilities combined in one integration**:

1. **Marketplace capability (Chapter 27):** supply/demand discovery, participant roles, requests, match/lead context, and source-specific transaction or feedback information where available.
2. **Tender Preparation capability (Chapter 25):** qualification, requirements, bid decision, evidence, proposal generation, approvals, and verified submission.
3. **BOBEX adapter (Chapter 26):** translates documented or authorized BOBEX records into those contracts, retaining BOBEX IDs, source timestamps, and audit evidence.

| BOBEX-related occurrence (illustrative) | RustCloud interpretation | Owning context |
| --- | --- | --- |
| Buyer quotation request becomes available to an authorized supplier | A source-attributed request observation; `MarketplaceListingPublished` only if a distinct, verified Marketplace-domain publication actually occurred | Marketplace / external source |
| A request is identified as a bidding opportunity | `TenderOpportunityDiscovered` | Tender Preparation |
| Supplier is recommended for a request | `MarketplaceMatchSuggested` if a match is actually recorded | Marketplace |
| Supplier expresses interest or prepares a quotation | Supplier-interest/quotation activity in the appropriate owning context; `BidDecisionRecorded` only after a separately authorized Tender bid/no-bid decision | Marketplace or Tender Preparation |
| Proposal draft is generated | `ProposalDraftCreated` | Tender Preparation |
| Approved offer delivered and receipt verified | `MarketplaceOfferSubmitted` or `TenderSubmitted`, depending on the business contract; do not automatically emit both | Owning submission context |
| Customer accepts confirmed terms | `MarketplaceOfferAccepted`, then possibly `MarketplaceCommitmentRecorded` | Marketplace / Commitment |

**These mappings are architectural examples, not claims that BOBEX exposes events, a public API, webhooks, or confirmation receipts.** An external lead labelled *qualified* may only reflect the provider's own validation criteria, not an authorized buyer commitment. Verify supported interfaces and current supplier-account terms, preserve raw source status and evidence, and perform explicit context-owned transitions. BOBEX's model may not include every generic marketplace stage.

## 8. Scraping, connector research, and evidence

A research block may find marketplace listings, procurement requests, company references, public registers, commercial information, and source amendments. Prefer **official APIs, feeds, authorized exports, and permitted document retrieval**; use scraping only when allowed by site rules, access permissions, contractual terms, privacy law, and relevant rate limits. Do not circumvent paywalls, login protections, CAPTCHAs, or anti-bot controls.

Every research result should include **source ID/URL, retrieval time, source revision, extraction method, tenant authorization, evidence reference, and confidence/verification status**. An extracted statement is not a verified business fact merely because a scraper or LLM returned it. When source content changes, generate a reviewed update rather than silently rewriting past decisions.

For illicit or prohibited listings, the system must refuse participation and record a policy outcome accessible to authorized reviewers, without treating prohibited content as a valid business opportunity.

## 9. AI/LLM role and company-specific self-learning

AI assistants may classify listings, detect likely matches, compare requirements with company capabilities, draft business proposals and counteroffer text, summarize permitted source material, identify inconsistencies, and suggest improved workflows. They must use **tenant-scoped, authorized evidence**, produce reviewable references, and signal uncertainty rather than inventing qualifications, pricing, delivery commitments, or claims.

The company chooses its own industry language, ideal customer profile, matching preferences, templates, services, approval thresholds, negotiation style, and quality criteria. RustCloud **Company-Specific Learning** uses corrections and verified outcomes through **proposed, reviewable, reversible, tenant-isolated updates** with accountable evidence and retention. Learned preferences are not automatically domain policy; any proposed policy or commitment change needs explicit approval. Source retrieval, Agent Memory and model fine-tuning are distinct operations with separate access, provenance and deletion obligations. A small company should not need to configure hundreds of screens to start working.

An AI model **must not** directly emit authoritative approval, acceptance, payment, submission, fulfillment, or dispute-resolution events. An AI Agent may request a typed operation through a restricted tool; the trusted gateway validates the specific participant, tenant, listing/offer, delegated action and material terms. Binding acceptance, payments or dispute outcomes require the authorized Human Approval and domain decision applicable to that exact operation, not a blanket agent permission. OIDC-backed identity, policy guardrails, and the responsible service determine what happens. Company-specific learning cannot amend legal requirements, grant permissions, or change global event semantics (Chapter 09).

## 10. Identity, policy, event delivery, and audit

- **OIDC / service identities:** establish who is acting, including delegated agents. Authenticate external integration accounts using their supported mechanism; do not assume OIDC is available on every marketplace.
- **Guardrails:** trusted enforcement checks verified tenant and participant membership, specific listing/resource, permitted trading category, commercial limits, and auditable time-bounded delegation at each command and data-access boundary. Cross-tenant matches disclose only explicitly permitted information; marketplace membership or an OIDC login never grants blanket access. The owning domain separately validates binding approvals, fraud restrictions and legal commitments.
- **DDD:** domain services own invariants and authoritative state. Events are facts committed after validation.
- **NATS / JetStream:** transport published events asynchronously under Chapter 09 reliability rules: atomic domain-state/outbox recording, stable publication identity, consumer-side deduplication committed with local effects, bounded retries and supervised quarantine/reconciliation. A listing publication, offer acceptance, payment or fulfillment must not be repeated solely because an acknowledgment was lost. Broker delivery or acknowledgment does not equal business success.
- **Audit:** capture the responsible actor, source evidence, policy decision, relevant versions, and verified external receipts; retain sensitive material in access-controlled stores and apply data-retention rules.
- **Licensing:** each integration block retains its own source and licensing obligations under Appendix X001; composability does not by itself neutralize copyleft obligations.

## 11. Business Block manifest (illustrative)

```yaml
block_id: rustcloud.marketplace
name: Marketplace Leverage
version: 0.1.0
status: proposed
extends_capabilities:
  - rustcloud.tender-preparation # when the listing is a tender/RFQ
composes_with:
  - rustcloud.identity
  - rustcloud.research-evidence
  - rustcloud.policy
commands:
  - PublishMarketplaceListing
  - SubmitMarketplaceOffer
  - AcceptMarketplaceOffer
events:
  - MarketplaceListingPublished
  - MarketplaceMatchSuggested
  - MarketplaceOfferSubmitted
  - MarketplaceOfferAccepted
  - MarketplaceCommitmentRecorded
security:
  tenant_isolation: required
  actor_identity: required
  approval_for_binding_commitments: required
  lawful_trade_policy: required
integrations:
  - bobex # specialized Chapter 26 adapter; interface requires verification
license:
  implementation: to-be-declared-per-block
  external_dependencies: reviewed-separately
```

This is a **conceptual Business Block Manifest**, not a valid or approved deployment manifest. Field names, event schemas, bounded-context ownership, Interface Contracts, tenant/authorization rules, source provenance and license declarations must be aligned with the eventual RustCloud Business Block Specification (RBBS), Chapter 09 and Appendix X001 before implementation. This example does not by itself establish interoperability, source-code independence or license compliance.

## 12. Acceptance criteria

A marketplace integration is ready for RustCloud only if:

1. Its business terms and events are recognizable to a non-programmer and mapped explicitly to Chapter 25 where applicable.
2. Its listing, match, offer, commitment, and fulfillment states are not conflated with one another.
3. External facts and receipts are validated before authoritative RustCloud events are emitted.
4. Tenant isolation, actor identity, policy guardrails, and human approval of binding decisions are enforced.
5. Research and source access are permitted, traceable, and reproducible where practical.
6. AI drafts and recommendations are evidence-backed and never silently become commitments.
7. Company-specific improvements are auditable, approved, reversible, and isolated from other companies.
8. Restricted and illegal trade is excluded by policy and appropriate review.
9. Source-code licenses, trademarks, and integration rights are reviewed independently for each LEGO block.
10. BOBEX remains one specialized adapter **using the reusable Tender Preparation and Marketplace capabilities**, not an alternative foundation.

## 13. Foundational conclusion

> **RustCloud does not build a separate monolithic system for every marketplace. It composes reusable business capabilities through context-specific Ubiquitous Languages, explicit mappings, governed business events, and replaceable integration components.**
>
> Chapter 25 defines how a company prepares a response. Chapter 27 defines how a marketplace connects participants and coordinates lawful exchange. Chapter 26 illustrates how BOBEX can use both, while each company retains its own way of working and learning.
