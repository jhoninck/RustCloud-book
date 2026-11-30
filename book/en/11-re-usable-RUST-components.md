# Chapter 11 — Reusable Rust Components: Building an Ecosystem Without Reinventing It

**RustCloud — The Open Business Cloud**  
**Copyright © 2026 Infochain N.V. and respective contributors**  
**License:** [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/)

> The most valuable software may be the software we do not have to write. The challenge is knowing what to reuse, how to connect it, and how to keep it maintainable.

## 11.1 From competitor research to component research

Chapter 10 examined established products from the customer's point of view. We now change perspective. Rather than ask which complete product should win, we ask: **which existing components could responsibly become part of the RustCloud ecosystem?**

Rust has a growing collection of libraries, frameworks and complete applications. Some provide infrastructure functions; others are ambitious attempts at familiar business software. The existence of source code, however, is not proof that a component is production-ready, appropriately licensed, or compatible with our architecture.

This chapter is a **candidate survey and evaluation method**, not an architecture decision record. We will not install everything that looks promising, nor assume that every project described as “Rust-based” is entirely implemented in Rust.

A particular risk in fast-moving ecosystems is to confuse an impressive demonstration with a sustainable product. RustCloud's responsibility is greater than merely getting a prototype to run: Infochain N.V. expects to rent and support appliances deployed at customer premises, including environments that may contain commercially sensitive information and personal data.

## 11.2 What does “reuse” really mean?

There are several fundamentally different ways to reuse open-source software:

| Approach | What we actually do | Typical maintenance burden |
|---|---|---|
| **Use unchanged** | Deploy an upstream release with documented configuration | Low to medium, depending on operations |
| **Integrate through an API** | Connect a standalone service to common identity, files or workflows | Medium; interface stability matters |
| **Embed a library** | Link a component into RustCloud code | Medium; version and license compatibility matter |
| **Contribute upstream** | Propose improvements to the original maintainers | Often lower long-term fork burden |
| **Maintain a fork** | Change and redistribute an independent version | Potentially high and continuous |
| **Reimplement a narrow capability** | Rebuild only what cannot be safely reused | High initial engineering cost; may simplify future operations |

Reusing a product *without modification* should normally be the first candidate. Integrating through a stable interface comes next. A fork should be justified by measurable requirements and a plan for tracking upstream security fixes.

“Free to download” is not equivalent to “free to operate,” and “open source” is not equivalent to “may be incorporated into any proprietary product with no conditions.”

## 11.3 The three layers are our map

Chapter 9 separated the architecture into three layers, each with a service interface. Candidate software must be evaluated against these boundaries rather than allowed to redefine them.

### Business layer and business service interface

This level concerns what the business is trying to accomplish: preparing an offer, approving an expenditure, tracking a customer request, managing confidential records or verifying that a contractual obligation was fulfilled.

A quotation service, for example, must describe its inputs, approval rules, state changes and outputs. A particular CRM application should not become the *definition* of the sales process. If we change CRM software, the business service should remain understandable.

### Application layer and application service interface

This is where document editing, mail, tasks, CRM, search, workflow automation and AI capabilities reside. Candidates in this chapter are mainly application components. They need well-defined integration contracts, data formats, access controls and failure behavior.

### Infrastructure layer and infrastructure service interface

Storage, databases, virtualization and deployment services belong here. Their APIs should make capabilities available without leaking implementation choices into every business workflow.

**A component belongs in the architecture because it satisfies a defined responsibility—not because it has an attractive GitHub page or is written in Rust.**

## 11.4 A first catalog of candidates

The following is a research inventory, not an approved bill of materials. Project features, licenses and maturity can change, so the exact version and legal terms must be recorded before adoption.

| Candidate | Potential capability | Key question before adoption |
|---|---|---|
| [ibisOffice](https://github.com/ibisjp/ibis-office) | DOCX, XLSX and PPTX viewing/editing | Accuracy, browser integration, maturity and AGPL/commercial terms |
| [Macro](https://github.com/macro-inc/macro) | Workspace combining mail, chat, tasks, documents and CRM | Can functions be integrated cleanly, and under which license? |
| [Windmill](https://github.com/windmill-labs/windmill) | Workflow orchestration and internal tools | Which execution environments, licenses and operational dependencies are involved? |
| [RustFS](https://github.com/rustfs/rustfs) | S3-compatible object storage | Durability, backup integrity, resource consumption and operational maturity |
| [Turso Database](https://github.com/tursodatabase/turso) | Embedded SQL in Rust | SQL compatibility, transaction semantics, recovery and migration |
| [Kanidm](https://github.com/kanidm/kanidm) | Identity and authentication | OIDC interoperability, operational model and persistence dependencies |
| [Loco.rs](https://github.com/loco-rs/loco) | Rust application framework | Does it simplify a defined application service, or duplicate our chosen stack? |

Other candidates—such as the Rust-based Stalwart mail platform, Dioxus UI framework, Axum backend framework and Candle AI tooling—deserve the same process, but will not be declared mandatory here.

## 11.5 Office documents: the ibisOffice opportunity

Business users expect spreadsheets, presentations and word-processing documents to survive editing. The difficult problem is not simply opening a file. It is preserving structure, formulas, layout, comments, fonts, embedded media and interoperability with people outside RustCloud.

[ibisOffice](https://github.com/ibisjp/ibis-office) is interesting because it is being developed as a Rust-centered office suite targeting familiar Office file formats. Its project documentation describes both AGPL-3.0-only and commercial licensing paths. That makes it a worthwhile candidate, not an automatically approved component.

A responsible evaluation would assemble a representative corpus of customer documents and test:

1. Import and export fidelity for DOCX, XLSX and PPTX.
2. Spreadsheet calculation correctness, including edge cases.
3. Rendering stability across desktop and browser environments.
4. Collaboration, simultaneous editing and conflicting changes.
5. Accessibility, localization and print/PDF output.
6. Recovery following crashes and interrupted saves.
7. Licensing consequences of modification, distribution and network use.

A minimal editor may be preferable to an incomplete “complete suite.” We should distinguish viewing, annotation, editing and collaboration as separate acceptance levels.

**Research outcome sought:** evidence that an existing editor can be integrated, or a documented reason to postpone office editing rather than build an engine from scratch.

## 11.6 Workspace applications: what Macro teaches us

[Macro](https://github.com/macro-inc/macro) presents an integrated workspace concept spanning tasks, channels, mail, documents and CRM. That is attractive to RustCloud because the objective is not merely to store files; it is to connect work and business processes.

Its most important lesson may be *product integration*: a conversation can lead to a task, a task to a document, and a document to a customer opportunity. The user's experience should not resemble a collection of unrelated websites.

We must nevertheless separate three questions:

- **Product inspiration:** Which user interactions are valuable regardless of implementation?
- **Software reuse:** Which services or modules can actually be deployed and integrated?
- **License and ownership:** What does its AGPLv3 license require, especially if modified software is provided over a network?

The project identifies itself as AGPLv3 and invites separate licensing discussions for other arrangements. We cannot assume its code can simply be absorbed into proprietary RustCloud components.

A narrow pilot might test **one** workflow—an email converted into a follow-up task with a linked customer record—before considering a broader workspace integration.

## 11.7 Workflow automation: evaluating Windmill

RustCloud's first AI-assisted sales use case requires multiple kinds of work: receiving a lead, validating it, querying authorized wholesaler feeds, retrieving historical prices, preparing a draft, and requesting approval.

A workflow engine could reduce the amount of custom orchestration code. [Windmill](https://github.com/windmill-labs/windmill) is an appropriate candidate to study because its platform combines workflows, applications and executable tasks and includes Rust in its architecture.

But we must ask whether the resulting system still respects our Rust-first operating policy. A workflow platform that requires customer appliances to run arbitrary Python, JavaScript or third-party scripts might be useful in a restricted environment, but it is not equivalent to a fully Rust-native runtime.

The investigation must include task execution isolation, secrets handling, per-tenant permissions, retry and idempotency behavior, audit logs, licensing by component, backup/restore and the cost of operating the service locally.

An orchestration product is only valuable if it simplifies the business service without becoming a new single point of failure.

## 11.8 Storage: RustFS is not the whole data model

[RustFS](https://github.com/rustfs/rustfs) provides an S3-compatible object-storage approach. That makes it a plausible home for large files, document revisions, attachments and other blob objects.

However, object storage does **not** by itself define folders, user permissions, approvals, retention rules or a consistent application-level backup. These requirements may involve additional metadata and business services.

A RustCloud evaluation should verify:

- S3 API compatibility with the actual client operations we require.
- Integrity checks and behavior after interrupted uploads.
- Versioning, deletion, retention and restore semantics.
- Storage encryption, key ownership and permissions.
- Recovery of metadata and objects at a mutually consistent point.
- Single-node reliability and operational costs on one appliance.

We must not assume asynchronous replication guarantees that a remote dataset is immediately complete or transactionally consistent. Nor should we assume that RustFS's compatibility with S3 means every S3 provider implements exactly the same semantics.

**Research outcome sought:** an agreed storage contract and a measured durability/recovery test, not yet a final storage choice.

## 11.9 Databases: can one Rust-native SQL engine serve everything?

The original question in this chapter is especially important: *Is there a Rust-native database that can serve all the products we want?*

[Turso Database](https://github.com/tursodatabase/turso) is a promising candidate because it is a Rust SQL database developed with SQLite compatibility in mind. Its source is MIT-licensed. But “compatible” is not the same as “drop-in replacement for every existing application.”

A common database *engine* need not mean a shared database *schema*. In fact, separate applications should generally own their own data and migrations, even if they use the same underlying engine.

Before standardizing, we would examine:

1. SQL syntax and feature compatibility.
2. Transaction isolation, durability and crash recovery.
3. Concurrent readers/writers under expected workloads.
4. Schema migrations and upgrades.
5. Backup consistency with documents in object storage.
6. Encryption and access management.
7. Import/export and recovery without vendor-specific services.
8. The effect of dependencies that cannot use this engine.

In particular, replacing the persistence layer of an existing identity system such as Kanidm would be a significant engineering project. RustCloud should not undertake it based on language preference alone.

The best result may be a preferred database for **new RustCloud-owned services** while selected third-party applications continue to operate their own supported datastores.

## 11.10 Identity is a security boundary, not a feature checkbox

[Kanidm](https://github.com/kanidm/kanidm) is a Rust-based identity-management candidate supporting modern authentication and federation patterns. Identity infrastructure is too sensitive for casual adaptation.

We should evaluate the following from the user's viewpoint: enrollment and deprovisioning, multi-factor authentication, account recovery, device trust, groups and permissions, auditability, compatibility with existing organizational identities and behavior during loss of connectivity.

A product can advertise OIDC support and still fail to integrate cleanly with another product's roles, sessions or provisioning conventions. The acceptance test must follow the full account lifecycle, not only a successful login.

Kanidm is licensed under MPL-2.0. Any changes to its internal storage need separate performance, correctness, migration and security tests; Rust does not justify removing proven parts without evidence.

## 11.11 Loco.rs: a framework, not the book translation service

One line of the original outline describes a content-management system named Loco and compares it with Ruby on Rails. Here precision matters.

[Loco.rs](https://github.com/loco-rs/loco) is a Rust web application framework influenced by Rails-style development. It is **not the same product** as the Loco translation service at `localise.biz`, which RustCloud has already excluded from the book translation workflow.

Loco.rs may be useful for rapid development of particular application services. It should not be mistaken for an off-the-shelf content-management system or assumed to replace an entire business application.

Before choosing it, compare its actual conventions, dependencies, migrations, background jobs and security features with our requirements and with simpler Rust web frameworks. Framework choice should follow application design, not precede it.

## 11.12 Application reuse does not mean “one universal codebase”

A tempting vision is to merge office, CRM, mail, storage, identity and workflows into one Rust program with one database. That would be easier to describe than to maintain.

The safer goal is **cohesive services with explicit interfaces**. An application should be replaceable without requiring wholesale data migration in unrelated applications. Business workflows should compose capabilities without depending on private internal tables or undocumented APIs.

That suggests a reusable integration contract describing, at minimum:

| Concern | Questions the interface must answer |
|---|---|
| Identity | Who is calling, and how is their authority established? |
| Data | Who owns the authoritative record and its schema? |
| Authorization | Which user or service may perform the operation? |
| Events | How are changes published, retried and deduplicated? |
| Errors | What happens when the component is unavailable? |
| Versions | Which changes preserve backward compatibility? |
| Observability | How do operators trace failures without exposing personal data? |
| Portability | How can customer data be exported and a component replaced? |

A component which cannot honor an appropriate contract may still be useful, but it should be isolated and its limitations documented.

## 11.13 Legal reality: a reusable license is not automatically a proprietary license

RustCloud has two separate creative assets: the **book**, published under CC BY-SA 4.0, and the **software**, which requires its own license decisions. The book license does not apply to third-party source code.

For every candidate we need to record the exact license and any dependencies, notices, attribution requirements, source-availability obligations, trademark restrictions and commercial licensing options. Special attention is required for GPL and AGPL code, modified network services and linked components.

A sound policy distinguishes:

- **Upstream open source:** maintain notices and comply with the original terms.
- **RustCloud-owned open modules:** license them explicitly and consistently.
- **RustCloud proprietary additions:** keep clear ownership and interface boundaries.
- **Marketplace contributions:** obtain permissions and clear contributor terms before publishing or commercializing work.

The company can own its orchestration layer, brand, customer relationships and original code without owning every open-source project on which its platform depends. Legal review is necessary before distributing complex mixed-license products.

## 11.14 Security, GDPR and the supply chain

Third-party source code is not automatically secure just because it is public. Reuse adds dependencies, release practices and maintainers outside Infochain N.V.'s control.

For every adopted component, we should require a named maintainer, a tracked version, reproducible builds as far as practical, a software bill of materials, vulnerability reporting, a supported patch path, and automated security and regression checks.

The privacy review must determine what personal data a service sees, where it is stored, which remote endpoints it contacts, whether telemetry can be disabled or limited, and how deletion and export requests are supported. Any external AI or SaaS connection needs explicit authorization and appropriate safeguards. Third-party testers should operate on synthetic or authorized datasets.

These are not merely technical nice-to-haves. The public-sector ambitions established earlier in the book demand demonstrable security and governance evidence, including support for relevant GDPR, NIS2 supply-chain and product-security obligations where applicable.

## 11.15 A measurable component acceptance process

We should not promote a candidate directly from a GitHub search result to the production appliance. The minimum process is:

**Stage A — Discovery.** Capture the function, upstream links, maintainers, release cadence, license, language composition and known dependencies.

**Stage B — Fit assessment.** Identify the architectural responsibility, integration boundaries, required interfaces, costs and data flows. Record why reuse may be better than alternatives.

**Stage C — Isolated proof of concept.** Build and run the exact version in a disposable environment. Demonstrate a representative end-to-end user workflow.

**Stage D — Verification.** Run prescribed unit, integration and regression tests; measure performance; examine upgrade and restore behavior; audit security and licenses. Coverage thresholds are useful indicators, not proof of correctness.

**Stage E — Independent acceptance.** Ask people who did not implement the integration to verify user-facing acceptance criteria. Report failures openly and reward credible defect discovery, not favorable reviews.

**Stage F — Controlled release.** Publish a signed, versioned integration with compatibility information, migration instructions, rollback procedures and an accountable maintainer.

**Stage G — Ongoing maintenance.** Monitor upstream vulnerabilities, breaking changes, project health, customer issues and total support burden. Retire components that can no longer be maintained safely.

This is where the RustCloud Improvement Marketplace becomes operationally meaningful: it can propose and fund integrations, but every accepted improvement must pass the same gates.

## 11.16 The importance of upstream relationships

A healthy ecosystem does not succeed by copying code into private forks and abandoning its origins. We should actively engage upstream maintainers, document reproducible bugs, contribute compatible fixes and avoid needless divergence.

This has a practical financial benefit. Every patch accepted upstream is one fewer private patch that RustCloud must repeatedly port, test and secure. Where a fork is unavoidable, the business case should include a realistic long-term maintenance budget and explicit ownership.

Our marketplace could encourage contributors to submit improvements upstream when feasible. RustCloud can still add value through packaging, cross-application workflows, verification, deployment and support.

## 11.17 The first reusable-component experiment

Rather than launch a catalog of dozens of applications, choose **one narrow, visible integration** whose success can be measured. A good example comes from the proposed Bobex quotation workflow:

- Import an authorized quotation request.
- Look up one wholesaler's approved price and availability feed.
- Compare the result against a small historical quotation dataset.
- Prepare a draft offer with deterministic pricing rules.
- Obtain human approval.
- Record the result and a traceable audit event.

The exercise would show whether several reusable capabilities can cooperate across service boundaries without committing RustCloud to a monolithic CRM, office or workflow product. We would also identify exactly which capabilities were developed in Rust and which came from existing components.

Success criteria should cover correctness, privacy, integration effort, maintainability, test coverage, recovery and real user acceptance—not just a successful demonstration.

## 11.18 Questions we deliberately leave open

This chapter has named promising candidates, but it has not approved any of them for production. We still need to answer:

1. Which business services are mandatory for the first useful RustCloud appliance?
2. Which product candidates already satisfy those services without modification?
3. Which APIs are stable enough to support independent upgrades?
4. Which licenses are compatible with our intended distributions and commercial model?
5. Which components can be safely maintained by our expected team and community?
6. Which components handle customer data, and what evidence supports their security and GDPR controls?
7. How do we replace a component if its development stops or its terms change?

Only then can we justify a formal selection.

## 11.19 Conclusion — Curate before we code

RustCloud should not compete with open-source developers by rewriting their achievements. Its opportunity is to **discover good work, connect it to meaningful business services, verify its quality and make improvements available to the wider community**.

The open-source ecosystem supplies possible building blocks. The RustCloud Improvement Marketplace can supply proposals, contributors and incentives. Infochain N.V. supplies the missing discipline: licensing review, architecture boundaries, reliable deployment, controlled updates, independent testing, and ongoing accountability.

> **The true reusable component is not just code. It is code with a clear purpose, a verified contract, a maintainable future and a community that can improve it safely.**

We stop here with a research inventory and an evaluation process. The next step is to examine candidates against documented use cases—not to declare a final stack prematurely.

---

## References and candidate repositories

- RustCloud Chapter 9 — *Architecture Layers*.
- RustCloud Chapter 10 — *Learning from Other Products*.
- [ibisOffice — source, development status and licensing](https://github.com/ibisjp/ibis-office).
- [Macro — unified workspace and AGPLv3 licensing](https://github.com/macro-inc/macro).
- [Windmill — workflow platform](https://github.com/windmill-labs/windmill).
- [RustFS — object storage](https://github.com/rustfs/rustfs).
- [Turso Database — embedded Rust SQL](https://github.com/tursodatabase/turso).
- [Kanidm — identity management](https://github.com/kanidm/kanidm).
- [Loco.rs — Rust web framework](https://github.com/loco-rs/loco).
- [The Rust project](https://www.rust-lang.org/).
- [OpenAlternative — Rust project collection](https://openalternative.co/stacks/rust).

*Editorial note: Features, releases and licenses should be rechecked against a pinned upstream revision before any component is adopted. This chapter is a strategic evaluation, not a product certification or legal opinion.*
