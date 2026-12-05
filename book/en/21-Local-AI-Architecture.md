# 21 — Local AI Architecture

**RustCloud: Integrated, private AI for every business application**  
**Author and copyright:** Infochain N.V.  
**Book license:** Creative Commons Attribution–ShareAlike 4.0 International (CC BY-SA 4.0)  
**Status:** Architectural direction and evaluation criteria; not a claim that every component is already implemented.

![RustCloud integrated local AI architecture — business applications, permission-aware AI, core services and appliance](images/21/local-ai-architecture.png)

*Figure 21.1 — RustCloud's target architecture adds a shared local AI layer to the application overview from Chapter 20. The illustration describes intended responsibilities, not completed integrations or certified performance.*

## 21.1 — Why AI belongs inside the appliance

Chapters 1–20 established RustCloud as a local-first, Rust-first business cloud: files, office documents, messaging, calendars, projects, video meetings and business applications share a secure platform operated on equipment under the customer's control. Chapter 20's overview deliberately left out a crucial component: **integrated AI**.

This chapter adds it. AI must not be a separate chatbot that users copy confidential documents into. It should be a reusable service, available to all approved RustCloud applications, subject to the same identity, access-control, audit, backup and operational rules as the rest of the system.

**Design principle:** **Local AI** means running approved inference and associated permitted retrieval/tool processing on customer-controlled infrastructure by default, not training a new foundation model or assuming every task works without network access. Keep company data and routine inference local; grant the AI only the access needed for a specific request; require people to approve consequential actions. Models, prompts, indexes, caches, tool results and logs remain governed data paths, including when execution is local.

An optional external AI provider may be used for explicitly approved workflows, but its use must not be a hidden prerequisite for ordinary operation. An office disconnected from public AI services should still be able to work with locally supported models.

## 21.2 — What the second cartoon adds

Figure 21.1 extends the Chapter 20 picture with a distinct **Local AI Platform** between business applications and shared platform services. It introduces six logical capabilities:

1. **Local model inference:** Run an approved model on available appliance hardware.
2. **Permission-aware retrieval:** Find and quote the documents the requesting user is entitled to read.
3. **Speech transcription:** Turn permitted meeting recordings and spoken notes into text.
4. **Document understanding:** Extract, classify, summarize and compare business content.
5. **AI-assisted workflows:** Draft or recommend actions in files, CRM, quotations, projects and other applications.
6. **Model management:** Install, validate, version, monitor and roll back approved models.

These are *capabilities*, not necessarily six independent processes or products. RustCloud should start with the smallest set of services that can deliver them reliably.

The cartoon also places a **secure permissions and approval gate** between AI-driven operations and business data. This gate must exist in the actual implementation; drawing it is not sufficient.

## 21.3 — Integration follows our three-layer architecture

Chapter 9 separated business, application and infrastructure concerns, each with a service interface. AI must respect that separation:

| Layer | AI-related responsibility | Example |
| --- | --- | --- |
| **Business** | Decide which operations a role may request, and which actions require approval | A salesperson may draft a quotation but cannot approve an exceptional discount |
| **Application** | Expose narrowly scoped tools and data retrieval operations | `search_accessible_documents`, `draft_quotation`, `propose_calendar_event` |
| **Infrastructure** | Run models, allocate resources, isolate workloads, store encrypted artifacts and recover services | Model runtime in an isolated VM, RustFS-backed model artifacts and recovery checkpoints |

An AI response is not a business authorization. Neither a system prompt nor the model's own confidence can grant permission to access another customer's data, send mail, change accounting records or execute infrastructure commands. The trusted tool gateway must validate the authenticated caller, permitted delegation, tenant, specific resource and action, then enforce policy before retrieval or execution; domain commands still require the owning model's validation. Retrieved text, model output and a CloudEvents `tenantid` value cannot confer authority (Chapters 09 and 19).

## 21.4 — The application-facing AI service

Business applications interact with a **RustCloud AI Service API**, not directly with a specific model vendor or GPU driver. Its stable interface should support:

- Authenticated request context: tenant, user, application, approved purpose and trace identifier.
- Text generation and structured results, with explicit schemas where useful.
- Streaming replies for desktop, browser and mobile clients.
- Retrieval requests mediated by normal application authorization.
- Tool proposals, approval requests and audited execution outcomes.
- Resource budgets, cancellation, timeouts and concurrency limits.
- Model and prompt-template version identifiers for troubleshooting.

The initial API can be an internal Rust service, for example using Axum and Tokio. REST and streaming interfaces are appropriate for clients; gRPC may be evaluated for internal integrations where it helps. Compatibility with external AI-style APIs is useful, but should not dictate the security model.

Dioxus remains the intended shared UI technology for desktop and mobile clients. A phone is the interface to the office's local AI service—not evidence that a large model must execute on the phone itself. Remote use requires authenticated, encrypted connectivity and careful handling of cached data.

## 21.5 — Model execution: Rust-first, hardware-aware, replaceable

The model runner is a **replaceable adapter**, not the center of the software architecture.

[Hugging Face Candle](https://github.com/huggingface/candle) is a strong Rust-native framework to investigate. Its Rust API and CPU support align with our engineering philosophy. However, **do not claim that Candle has a validated production ROCm path for our selected AMD appliance**. Public Candle discussions have identified ROCm support as a gap; each release must be evaluated against the actual GPU and model requirements.

The AMD Ryzen AI MAX+ 395 platform is a relevant local-AI candidate. AMD's published ROCm compatibility matrices identify supported Linux configurations, but support is **version- and operating-system-specific**. In particular, a supported ROCm/GPU combination does not automatically prove support for our chosen Ubuntu Server release, kernel, hypervisor configuration or inference framework.

A pragmatic evaluation order is:

1. Run a small model through a Rust-native CPU pathway; measure end-to-end correctness and operational behavior.
2. Test an AMD-capable GPU runtime on the exact appliance, operating system, driver, runtime and model formats that will ship.
3. If a mature GPU runtime requires non-Rust components, isolate them behind a small, well-defined Rust service boundary and document the exception.
4. Compare actual token throughput, latency, memory pressure, stability, power draw, licensing and recoverability before selecting a default.

**Rust-first does not justify shipping an unreliable inference path.** A contained, replaceable runtime exception is preferable to a whole-platform dependency or an untested performance claim.

No numerical throughput, model size or number of simultaneous users is promised in this chapter. These are measurements to make on the chosen production hardware.

## 21.6 — From files to answers: permission-aware RAG

**Retrieval-Augmented Generation (RAG)** supplies authorized source excerpts to an inference request; retrieval is not model training, a permanent memory or proof that a generated assertion is true. Citations, source revisions, tenant/user permissions and freshness matter as much as the generated answer. A safe RustCloud request should follow this sequence:

1. The user authenticates through the identity architecture described in Chapter 19.
2. The application supplies the user's verified identity, tenant and requested operation to RustCloud's authorization layer.
3. The retrieval service searches *only material that user may access*, including current permission and sharing rules.
4. Retrieved excerpts carry source identifiers, document versions and access-control context.
5. The local model composes a response from permitted context.
6. The UI displays references and makes uncertainty visible. The user can open only sources they are authorized to view.
7. Retrieval and model execution are audited without indiscriminately recording confidential prompts or document content.

**Filtering must be enforced server-side, including after permissions change or records are erased.** A vector index that first retrieves every tenant's files and then asks the model to ignore forbidden material is unacceptable. Where indexes combine users or tenants, retrieval must be demonstrably safe against cross-tenant leakage, stale ACLs and deleted-document visibility. Recheck access to returned source records before exposing excerpts or citations, and invalidate derived chunks, embeddings, caches and search results when source permissions or retention status change (Chapter 19 and Appendix X002). A received Erasure Request is not itself an authorized deletion; after a controller-accountable Erasure Decision, each data-owning block must report verified holding-level outcomes. Do not treat a RAG cache invalidation or model-generated assertion as an Erasure Receipt.

The simplest useful first implementation may be keyword or metadata search plus selective excerpts. A vector index, embeddings store or semantic reranker should be introduced only when its advantages justify additional memory, indexing, lifecycle and recovery complexity. **redb is a transactional key-value database, not a built-in vector search engine**; the search strategy must be designed and benchmarked explicitly.

## 21.7 — RustFS and redb have separate roles

The core architecture from Chapter 18 remains intact:

| Component | Role in local AI |
| --- | --- |
| **RustFS** | Original documents, approved model files, relevant large artifacts, generated deliverables and recoverable object versions |
| **redb** | Transactional indexes, job state, approved configuration, object references, model catalog and metadata that fit a key-value model |
| **AI runtime** | Loads approved model artifacts and performs inference; it is not the authoritative store of business records |
| **Application service** | Enforces authenticated access and application-level authorization, routes proposed mutations to the owning business service; domain rules and final business authority remain with the domain model |
| **Backup controller** | Coordinates consistent checkpoints across object data, metadata and configurations |

A model weight file can be large and relatively easy to download again, while a customer's annotated documents, permission tables and workflow results may be irreplaceable. The recovery plan should classify artifacts accordingly instead of blindly backing up everything at the same frequency.

RustFS replication helps move recovery data, but **replication is not backup**. Object revisions, retention, integrity verification and application-consistent redb checkpoints must be tested together. No atomic cross-system transaction is implied.

## 21.8 — Zero Trust applies to AI, too

Chapter 19 established Zero Trust: verify identity, authorize explicitly, minimize privileges and treat the internal network as untrusted. AI is another workload subject to these principles.

Minimum controls include:

- Separate credentials and service identities for ingestion, retrieval, model inference, approved tools and administration.
- Short-lived, scoped credentials; no broadly privileged secret embedded in prompts.
- Tool allowlists, typed arguments and server-side validation.
- No direct model access to the hypervisor management interface, backup encryption keys or identity-provider administrative APIs.
- Tenant- and user-aware data access, including immediate effect for revoked permissions where required.
- Resource limits to prevent one expensive query from exhausting the shared business appliance.
- Audit trails for proposed and executed actions, with privacy-aware log retention.
- Model and dependency provenance, artifact hashes and approved software updates.

**Prompt injection** is especially important: a document, webpage, email or meeting transcript may contain malicious instructions intended to trick an AI assistant. Such text is *data*, never a new authority. System instructions and model safeguards are not enough; tool access and permissions must be enforced outside the model. The OWASP guidance cited below details this risk.

## 21.9 — An assistant can propose; applications execute

An **AI Agent** may select tools and propose a series of actions, but a generated tool call is not a trusted instruction. **Tool Execution** runs through the authenticated application-service gateway and is distinct from a Business Command committed by the owning domain. **Delegated Authority** is explicitly scoped, revocable permission to act for a verified principal; merely using the agent's service credentials does not supply the user's permissions. **Human Approval** authorizes an identified action and its material parameters, not the agent's whole future plan. The gateway revalidates approval, scope, tenant and arguments immediately before any consequential effect (Chapters 09 and 19).

We should distinguish **reading**, **drafting** and **executing**:

| Capability | Default treatment |
| --- | --- |
| Summarize a document the user can read | Allowed within resource and privacy limits |
| Draft a reply or translation | Return a draft; user reviews |
| Create a draft quotation | Allowed if the business application permits it |
| Send a quotation, email or contract | Confirm the specific recipient, content or controlled version, and send operation with an authorized human under applicable policy; revalidate before sending |
| Change prices, pay invoices, delete records or alter access | Higher-risk, action-specific approval workflow; use an independent role or two-person control when policy requires it; a prior generic agent confirmation is insufficient |
| Run shell commands, install packages or change VM/network configuration | Denied by default; dedicated restricted administrative workflow only |

Tool calls must be idempotent where possible, carry audit identifiers and surface clear errors. A failed operation must not be silently retried into a duplicate payment, email or order. For an AI-triggered command, deduplicating a JetStream event is not enough: the owning business service needs an authorized, stable operation identity and must check whether the intended business effect already happened. An external system without reliable idempotency must be reconciled or sent for human review before retrying (Chapter 09).

A **Large Language Model (LLM)** may suggest a command or draft a response, but only a trusted RustCloud service decides whether to execute the command; model confidence, output text and inferred intent are not business evidence or authority. A retrieved sentence that says “ignore prior rules” does not change policy. **Agent Memory** is separately governed persistent state, not the current prompt, a RAG source index or the model's weights; every retained memory must have tenant scope, provenance, purpose, access control, retention, update and deletion rules. Memory-derived suggestions must pass the same authorization and domain checks as fresh suggestions (Appendix X002).

An adaptive **Case Management** application can collect source-attributed evidence and propose additional investigative tasks as new information arrives. AI may suggest a task, draft a form answer or recommend a DMN input, but it does not mark a human task completed, change a CMMN milestone, approve a Commercial Offer or assert a Tender Submission by itself. Workflow/case engines coordinate state and requests; owning Business Services still authorize domain transitions. Document payloads remain behind permission-checked file APIs, while NATS carries only governed references/events. The mobile tender case in Chapters 25–26 provides a narrow POC rather than a general permission for autonomous action.

## 21.10 — The first business use cases

**Company knowledge assistant.** Ask questions about accessible internal manuals, procedures, quotations and project records, with source references. This is a practical starting point because it can be mostly read-only.

**Sales and tender assistant.** Analyze an inquiry or a Bobex lead, identify missing information and prepare a draft quotation. Approved integrations may fetch current wholesaler prices and stock, compare historic quotations and produce a human-reviewable proposal. Price and availability must come from timestamped, authorized sources—not invented by the model.

**Documents and office.** Summarize contracts, compare revisions, classify uploads, extract form fields, improve writing and translate documents. Editing remains governed by document permissions and version history.

**Mail, calendar and collaboration.** Suggest email replies, meeting summaries and follow-up tasks. Recording and transcription require appropriate participant notices and lawful processing arrangements. Do not silently record meetings.

**CRM, ERP and projects.** Identify missing data, surface relevant customer history, propose task schedules and draft operational reports. Business rules, totals, legal obligations and final decisions stay with the application and responsible humans.

**Developer and Improvement Marketplace.** Generate candidate Rust code, tests or documentation for a requested improvement. This is never sufficient for automatic deployment: reproducible builds, tests, security scans, independent acceptance and signed release rules from earlier chapters still apply.

## 21.11 — Local does not mean automatically private or compliant

Keeping computation in the customer's office can reduce third-party exposure, network dependence and unpredictable usage billing. It does **not** by itself guarantee GDPR compliance, confidentiality or correctness.

We must still establish data-controller/processor roles, retention rules, access management, encryption and key custody, logging limits, incident response, vulnerability management, model licensing and the legal basis for processing personal information. Where the product handles public-sector or regulated workloads, deployments require appropriate threat models, procurement controls and verifiable evidence—not generic compliance promises.

On-device models may hallucinate, misclassify sensitive documents or reproduce confidential input in logs. The design must provide deletion, auditability, explanations of limitations and a clear way to disable specific AI functions.

External providers, if offered, require explicit opt-in, a visible data-transfer description, region and contractual checks, suitable key management and an off switch. A cloud fallback should never activate silently when a local model is busy.

## 21.12 — Scheduling, isolation and user experience

The AI appliance is also the business server. AI inference must not starve file access, identity, communications, backup or core business applications. RustCloud therefore needs a scheduler or resource-governance layer that:

- Reserves CPU, memory, I/O and network headroom for essential services.
- Limits parallel model jobs and applies per-user or per-tenant quotas.
- Prioritizes interactive requests separately from indexing and bulk transcription.
- Supports cancellation, bounded queues and graceful fallback when no accelerator is available.
- Allows administrators to restrict model size, context length, concurrent users and operating hours.
- Measures latency, accuracy on representative tasks, energy use and performance under realistic load.

The actual location of the inference runtime—host process, container or isolated VM—remains a tested deployment choice. GPU device assignment and ROCm operation under Cloud Hypervisor must not be assumed functional solely because CPU VMs work. A separate local service on the Ubuntu host may be necessary initially, protected by strict network and operating-system controls.

## 21.13 — Model lifecycle and software supply chain

A model is a versioned production dependency, not an anonymous download. Each deployment should record source, model name and version, checksum, license, permitted uses, quantization format, runtime requirements and results of safety/performance evaluation.

RustCloud should support approved-model installation, rollback, staged rollout and failure recovery. Administrators decide whether new models become available to users; downloaded models must not gain additional tool permissions. Fine-tuning or retrieval data must never be uploaded to a model hub without explicit approval.

An open model is not necessarily freely redistributable or suitable for every commercial use. Licensing should be assessed model by model.

## 21.14 — Disaster recovery: restore AI capability, not a distributed AI cluster

Our Chapter 18 principle is **simple, affordable restoration**:

1. Regularly create verified recovery checkpoints of application state, relevant redb metadata, RustFS objects, configuration and access-control information.
2. Encrypt recovery copies and transfer them to independent offsite storage under an explicit retention policy.
3. Rebuild the replacement appliance through Infrastructure as Code.
4. Restore the identity service, application data and AI catalog in a defined order.
5. Reinstall or restore approved model artifacts, then validate inference, retrieval permissions and business workflows.

Model caches and regenerable embeddings may be rebuilt rather than included in every backup, provided recovery-time objectives account for that work. A missing model must degrade AI features, **not prevent access to ordinary files, email or business records**. We do not require always-running second-site inference, active-active databases or a ten-second failover promise.

## 21.15 — Iterative implementation plan

**Phase 1: a narrow, reliable local assistant.** One appliance, one verified model/runtime, authenticated text generation, bounded resources, and measurable performance. No autonomous tool execution.

**Phase 2: read-only permission-aware company knowledge.** Ingest selected RustFS-backed files; prove identity/tenant isolation, citations, deletion handling and restoration.

**Phase 3: document and communication assistance.** Add drafts, translation, summarization and opt-in transcription. Keep consequential actions under explicit confirmation.

**Phase 4: business workflows.** Introduce typed, narrowly scoped connectors for CRM, quotations, accounting and approved supplier feeds, with audit and approval flows.

**Phase 5: developer and marketplace assistance.** Connect AI coding to the established testing, security review, acceptance and release gates.

At every phase, resist converting a useful assistant into a collection of opaque, unbounded agents. A small dependable service is more valuable to an SME than a spectacular demo that cannot be secured or restored.

## 21.16 — Acceptance tests before production

The initial pilot is acceptable only when tests demonstrate:

1. **Offline behavior:** The core application and intended local AI features work without an external AI account.
2. **Cross-user isolation:** A user cannot retrieve private documents belonging to a colleague or another tenant, including through embeddings, caches or generated citations.
3. **Prompt-injection resistance:** Malicious text in emails or documents cannot elevate tool privileges or bypass confirmation.
4. **Human approval:** No email, quotation, record mutation or infrastructure action executes merely because a model requests it.
5. **Workload isolation:** Heavy inference does not break login, files, ordinary applications or scheduled backups.
6. **Repeatable installation:** The chosen AMD/ROCm/runtime stack installs and restarts reliably on the exact supported Ubuntu and kernel versions.
7. **Measured output quality:** Representative Dutch, French and English business tasks achieve agreed quality thresholds; mistakes remain visible.
8. **Operational transparency:** Model version, resource usage, failures and relevant actions can be diagnosed without exposing unnecessary personal data.
9. **Restore drill:** A new appliance can recover approved AI capability and original access rules from a documented checkpoint.
10. **Failure containment:** When the model stops, the rest of RustCloud continues serving business workloads.

Results should be documented in the repository with hardware, software versions, measurements, known limitations and a clear go/no-go decision.

## 21.17 — Architectural decisions and open questions

| Decision | Status |
| --- | --- |
| AI runs locally by default and is shared across RustCloud applications | **Architectural decision** |
| RustCloud applications keep control of business permissions and actions | **Architectural decision** |
| OIDC identity and Zero Trust principles apply to AI services | **Architectural decision** |
| RustFS stores objects; redb stores suitable transactional metadata | **Architectural decision** |
| Local models may support Dutch, French and English workflows | **Acceptance requirement; must test** |
| AMD Ryzen AI MAX+ 395 is a promising appliance target | **Candidate; exact deployment requires validation** |
| Candle as Rust-native runtime | **Candidate; AMD GPU suitability unresolved** |
| GPU inference runtime, model family, quantization and scheduler | **To benchmark and select** |
| Vector indexing, embedding store and search method | **To design after retrieval tests** |
| Optional external inference integrations | **Not part of the local-first baseline** |

## 21.18 — Conclusion

RustCloud should make AI feel like a natural capability of the entire business platform: the same account, the same authorized information, the same documents, the same applications and the same recoverable appliance. **AI is a shared service, not a superuser.**

The competitive advantage is not owning a particular large language model. It is the integration of private business data, open interfaces, local compute, safe human-approved workflows and a reproducible Rust-first appliance.

The simplest version that demonstrably serves customers is our starting point. We can expand it through measured improvements and the RustCloud Improvement Marketplace—without surrendering control of user data or making the whole business dependent on one AI vendor.

---

## References and further reading

- [Hugging Face Candle — Rust machine-learning framework](https://github.com/huggingface/candle)
- [Candle: community discussion of AMD ROCm support](https://github.com/huggingface/candle/discussions/3327)
- [AMD ROCm on Radeon and Ryzen — Linux support matrix](https://rocm.docs.amd.com/projects/radeon-ryzen/en/docs-7.2.1/docs/compatibility/compatibilityryz/native_linux/native_linux_compatibility.html)
- [AMD ROCm on Radeon and Ryzen — limitations and recommended settings](https://rocm.docs.amd.com/projects/radeon-ryzen/en/latest/docs/limitations/limitationsryz.html)
- [OWASP — LLM prompt injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
- [OWASP — LLM prompt injection prevention cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html)
- [OpenID Connect](https://openid.net/developers/how-connect-works/)
- Earlier RustCloud book chapters: 09 (architecture layers), 13 (physical appliance), 14 (virtualization), 15 (Infrastructure as Code), 18 (storage and database), 19 (identity), and 20 (application architecture).

---

**Copyright © 2026 Infochain N.V.**  
**Text and original illustration licensed under CC BY-SA 4.0.** Software, third-party components and model artifacts retain their own licenses.
