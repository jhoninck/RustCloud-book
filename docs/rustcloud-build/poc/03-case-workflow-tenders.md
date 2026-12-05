# POC 03 — Mobile Tender Participation with BPMN, CMMN and DMN

**Status:** DESIGN / NOT RUN. **Baseline:** RustCloud book through accepted commit `2d90623`; no engine, database, model authoring tool or mobile framework selected for production.

**Read first:** [POC index](README.md); [Chapter 09 — Architecture](../../../book/en/09-Architecture-layers.md); [Chapter 11 — Reusable Rust Components](../../../book/en/11-re-usable-RUST-components.md); [Chapter 20 — Application Architecture](../../../book/en/20-Application-Architecture.md); [Chapter 25 — Tender Preparation](../../../book/en/25-tender-preparation.md); [Chapter 26 — BOBEX Integration](../../../book/en/26-BOBEX-specialization-of-tender-preparation.md); [Appendix X003 — Technical Debt](../../../book/en/x003-appendix.md).

## 1. Purpose, MVP and boundaries

The first product experiment is a **mobile task inbox and case-detail view** for one organization's response to a supplied tender or BOBEX-originated quotation request. Roles, forms and required document classes are configured in a versioned template. The user must see what work remains before an authorized participant records the submission attempt and any receipt. The same application-pattern could later be tested for advertising campaigns; that is a **separate domain model**, not an inheritance relationship.

**Distinguish source classification:** a BOBEX link may point to a lead or quotation request rather than a formal tender. Preserve its classification and provenance. Admit work into the Tender context only through that context's published qualification rules; Marketplace requests stay with the Marketplace owner. No BOBEX API, webhook, online submission capability or receipt is assumed.

**Critical wording:** `Submission recorded` is a **local case milestone** that means the responsible participant recorded what they did and attached any available confirmation. It is **not** the `TenderSubmitted` domain event. Chapter 25 requires a verified authorized destination receipt for `TenderSubmitted`; buyer acceptance is another separate outcome.

## 2. A small end-to-end user journey

| Step | Participant action | Recorded evidence | Required guard |
| --- | --- | --- | --- |
| Open | Authorized user opens one case from a published template | Case ID, source classification/reference, tenant, model revision, roles, deadline if supplied | OIDC identity and tenant checks |
| Prepare | Complete the configured form and attach documents | Form/model revisions; immutable file/version references; outstanding requirements | File access at owning file service |
| Review | Assigned reviewer checks the package | Reviewer identity, decision, time, reviewed file versions | Authorized human decision, not agent assertion |
| Record | Responsible user records external submission action | Attempt time, channel, exact package revision, receipt *if available*, otherwise unverified status | Do not emit `TenderSubmitted` without receipt validation |
| Resume | Restart client/service; retry the same completion command | Stable command ID, one logical task completion and durable history | Duplicate/replay protection and reconciliation |

## 3. Executable notation subset — intentionally narrow

| Notation | POC model subset | Boundary |
| --- | --- | --- |
| CMMN | One case plan, human task, process task, one milestone, completion criterion | One case per participating organization and qualifying opportunity; not yet arbitrary discretionary planning |
| BPMN | Start event, user tasks, sequence flows, end event | Fixed preparation → review → record path *only for this POC*, not a universal Tender workflow |
| DMN | Optional single routing/eligibility decision table | Compare evaluator behavior; do not embed a decision engine in the domain model |

Version the published template and retain its original XML/JSON plus the associated form/document versions. Reject unsupported executable model elements explicitly by type and model ID instead of partially interpreting them. For the first milestone, a **read-only diagram viewer and task inbox suffice**; full graphical authoring and a production workflow engine are not required.

## 4. Reusable implementation candidates — evaluate, do not merge

- **CMMN:** [cmmn-rs](https://github.com/yestechgroup/cmmn-rs) provides a Rust JSON-based case-model/runtime M1 vertical slice. Its upstream README explicitly defers production persistence adapters, CMMN XML import, DMN tasks, discretionary planning and timers. Build a POC adapter and test recovery; **do not claim those features already exist**.
- **BPMN/DMN/FEEL:** [BPMN Kit Rust API](https://docs.rs/bpmnkit/latest/bpmnkit/) documents modeling/rendering, DMN evaluation and FEEL; it does not alone establish durable BPMN execution. A simple POC executor for the fixed path is a **new candidate implementation**, not an established library feature.
- **Reference comparison:** [Flowable OSS](https://github.com/flowable/flowable-engine) implements BPMN, CMMN and DMN in Java (Apache-2.0) and may serve as a behavioral baseline, not a mandatory runtime. Do not copy its database schema or implementation and assume equivalent semantics. Review notices and source licenses before reuse.
- **DMN compatibility:** compare [BPMN Kit DMN](https://docs.rs/bpmnkit/latest/bpmnkit/dmn/index.html) with the `cmmn-rs` FEEL/`dsntk` dependency for decimals, null/undefined, missing inputs, hit policies, errors and serialization. Connect via a typed decision-evaluation port rather than merging repositories prematurely.
- **Mobile:** [Dioxus](https://dioxuslabs.com/) is a Rust-first UI candidate, with browser-first testing then Android/iOS device tests. An SDK or a web view is not proof of a shippable native mobile client. GraphQL (`async-graphql`) versus versioned HTTP APIs remains a POC interface choice.

## 5. RustCloud architectural alignment

**Business Layer:** the Tender or Marketplace Bounded Context remains authoritative for opportunity admission, proposal approvals, Commercial Offers and verified Submission; a case engine is not an alternate Business Service. It may request a Business Command and record its observed outcome only through published interfaces.

**Application Layer:** coordinates case instances, user tasks, authenticated API responses and calls to the owning services. A possible prototype uses Axum/Tokio and distinct `CaseCoordinator`, `ProcessRunner` and `DecisionEvaluator` ports. Form/task updates are scoped by tenant, actor and current definition revision.

**Infrastructure Layer:** PostgreSQL is an **accepted tactical choice**, not an exception, for case instances, command-idempotency keys, model versions and history where justified. The database and its schema belong to the owning case service, not to all RustCloud contexts. Kanidm, if chosen, remains its own identity-provider service; applications use OIDC and enforce object-level authorization. Files are stored and retrieved through the owning file service, with immutable references to committed versions.

**NATS/JetStream:** publish only a versioned, authorized integration representation of a committed outcome or document reference through an outbox/consistent publication boundary. Never send file bytes, credentials or opaque internal DB rows. At-least-once delivery requires idempotent consumers and a recovery policy. An upstream engine's internal events are not automatically RustCloud Domain Events.

**AI:** an AI Agent may prepare evidence, suggest an investigative task or draft form answers; it cannot complete human review, approve an offer, submit externally or falsify a receipt. The tool gateway must validate Human Approval and Delegated Authority immediately before any consequential effect.

## 6. Prototype behavior and recovery gates

A candidate runtime must pass each gate independently. **NOT RUN** is the initial state for all gates.

| Gate | Expected demonstrable result | Status |
| --- | --- | --- |
| 1. Model validation | Invalid or unsupported XML/JSON elements rejected before publication | NOT RUN |
| 2. Case creation | One organization/opportunity creates one correctly scoped case from a pinned template | NOT RUN |
| 3. Human task | Assigned participant sees and completes their task; another actor cannot | NOT RUN |
| 4. Versioned documents | Earlier and newer file versions are distinguishable; no payload sent through NATS | NOT RUN |
| 5. BPMN within CMMN | Fixed preparation/review/record sequence advances milestone once | NOT RUN |
| 6. Submission distinction | Local `Submission recorded` without receipt does not emit `TenderSubmitted` | NOT RUN |
| 7. Retry and restart | Repeated command after disconnect does not double-complete; state survives restart | NOT RUN |
| 8. Isolation | Cross-tenant and revoked-user requests denied at every boundary | NOT RUN |
| 9. Optional DMN | Same test inputs and expected results across evaluators; gaps recorded | NOT RUN |
| 10. Mobile | Browser plus Android/iOS where test devices available; blocked platforms explicitly recorded | NOT RUN |
| 11. Recovery | Backup/restore rehydrates exact case/model/task/history state | NOT RUN |
| 12. NATS publication | Versioned reference event arrives at least once; duplicate consumer effect prevented | NOT RUN |

Capture exact git revisions/versions, configuration, commands, synthetic datasets, permitted screenshots, pass/fail evidence and discrepancies. Never put customer documents, tokens or passwords into Git history. A POC does **not** establish production licensing, availability, regulatory compliance or performance.

## 7. Later extension: advertising campaigns

Reusing the case/task *application pattern* for campaign participation may be useful, but a Campaign/Placement model has different semantics from a Tender/Submission model. It should define its own Bounded Context and Interface Contracts if its language and business authority differ. Individual placements may proceed in parallel through review, launch and measurement; do not simply rename Tender concepts or reuse `TenderSubmitted` for an advertising placement.

## Sources and traceability

The initial problem statement and mobile MVP were adapted from the supplied document **“A Rust Workflow Service for Bobex Tender Participation”** (provided 5 December 2026). This chapter retains its small executable subset but explicitly reconciles business authority, BOBEX source classification and current upstream library limitations with the accepted RustCloud book. Read this chapter alongside Chapters 09, 11, 20, 21, 25 and 26; do not treat it as a new architectural layer or a product selection.
