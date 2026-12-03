# 24 — Customer Relationship Management: From Data Entry to Business Intelligence

*RustCloud — Architecture and Product Research*  
*Infochain N.V. — 2 December 2026*  
*Status: architectural and licensing research; no CRM product selected*  
*Book text: Creative Commons Attribution–ShareAlike 4.0 International (CC BY-SA 4.0). Software and third-party projects retain their own licenses.*

## 24.1 Why revisit CRM at all?

Customer Relationship Management (CRM) systems promised to bring together contacts, conversations, opportunities, quotations, sales activities and customer service. Salesforce and Microsoft Dynamics 365 are prominent examples of how far enterprise CRM has developed: sophisticated platforms with automation, security controls, reporting and extensive integration ecosystems. They are valuable products for many organizations; describing them as technically obsolete would be an unsupported conclusion.

Nevertheless, for a small or medium-sized business, the *work required to make a CRM useful* can become an important part of the cost. The CRM may know the customer's name but not the latest purchase order; record an opportunity while its actual negotiation sits in email; or report activity that staff have had to copy manually from another system. In such cases, the database is centralized, but the **business context is not**.

This criticism is not merely rhetorical. Salesforce's own total-cost-of-ownership guidance says customers must account for **licensing, implementation, integration, ongoing maintenance and future upgrades**. Microsoft's Dynamics 365 implementation guidance identifies dedicated data, integration, architecture and administration responsibilities; Microsoft also notes that data migration to Dataverse can range from simple to highly complex. These are general project considerations, not proof that any particular customer deployment has failed. [1–4]

The RustCloud challenge is therefore not to reproduce Salesforce or Dynamics feature by feature. It is to ask a more fundamental question:

> **What if the CRM could observe permitted business activity where it already happens, build a traceable understanding of customer relationships, and help employees act — without turning the CRM into a second full-time data-entry job?**

This chapter examines the possibilities and their legal and architectural constraints. It does **not** choose a product or schedule an MVP. The eventual MVP and performance testing belong to later work.

## 24.2 Why conventional CRM implementations can disappoint

### The integration tax

A complete view of a customer may involve email, calendar invitations, shared files, video meetings, quotations, accounting, orders, help-desk tickets, websites and public business information. Connecting these systems can demand identity matching, data mapping, synchronization rules, error handling, connector maintenance and security review. An API existing is not equivalent to a working, consistent business process.

### The completeness problem

Information arrives at different times and in different formats. A salesperson may call a client, receive a revised specification in a PDF, obtain new supplier prices, and issue a quotation. A conventional CRM often knows only what someone entered or an integration explicitly copied into it. If that entry is late or incomplete, forecasts and automated recommendations are built on incomplete evidence.

### The maintenance problem

Integrations change as vendors update endpoints, permissions, data structures and subscription plans. Businesses also change processes, people and suppliers. Maintaining a customized CRM therefore involves more than keeping the application running. Salesforce explicitly counts ongoing operations and upgrades among ownership costs. [1]

### The knowledge problem

Traditional CRM fields record **facts and statuses**, but seldom preserve the evidence behind every interpretation. A promising lead may have been classified as “hot” without retaining which conversation, pricing request, customer announcement or recurring behavior justified the classification. When an employee leaves, that implicit knowledge is easily lost.

### The cost and lock-in problem

Subscription costs are visible. Less visible are migration, consulting, integration, retraining, workflow customization, data-extraction and switching costs. Large platforms often mitigate some of these challenges with mature tooling and extensive ecosystems; the trade-off is that the ecosystem itself may become a dependency.

**RustCloud's hypothesis:** a shared local workplace with permission-aware AI, open interfaces and evidence-backed updates can reduce the need for repeated manual integration and data entry. This is a hypothesis requiring real evaluation, not a proven savings estimate.

## 24.3 Applying Ivar Jacobson's principles — not attributing CRM opinions to him

Ivar Jacobson did **not** declare Salesforce, Dynamics or CRM products dead. No such statement is attributed to him in this book. Instead, we apply his broader software-engineering work as a lens for evaluating CRM design.

Jacobson's published work on use cases, the Essential Unified Process and architecture emphasizes **stakeholder value, the bigger picture, use-case-driven development, incremental progress, component-based architecture and explicit architectural thinking**. The following interpretations are *RustCloud's application* of those principles, not quotations from Jacobson. [5–7]

1. **Start with business outcomes, not database screens.** The relevant use case may be “prepare a defensible quotation from a customer request,” not “create a contact and six custom fields.”
2. **Preserve the complete business context.** The architecture must support workflows spanning messages, documents, accounts and people, even when those functions remain separate components.
3. **Avoid unnecessary coupling.** Identity, file storage, CRM data, research and AI should communicate through defined interfaces, with clear ownership of records.
4. **Build iteratively, validate with users.** An impressive demo is not evidence that sales teams will trust or adopt an automated workflow.
5. **Make maintainability an architectural requirement.** Every connector, model, data structure and automation carries a long-term obligation to test, upgrade and repair.

Under that interpretation, the issue with a CRM is not its age or brand. It is whether the architecture makes the *actual business use cases* easier or harder to implement and maintain.

## 24.4 Definitions: AI, self-learning, enrichment and pattern recognition

These terms are often used interchangeably in product marketing. They should mean different things in RustCloud.

**Integrated AI** means an assistant or agent can understand CRM records and authorized associated material; summarize, search, draft, classify or propose actions. A chat interface alone is the weakest form of this capability. Integration is meaningful only if the assistant can interact with useful business workflows under appropriate controls.

**External enrichment and social-media research** means updating CRM records from outside sources: for example official company websites, public announcements, business registers, professional profiles, LinkedIn, GitHub or licensed data providers. Storing a LinkedIn URL is **not** the same as retrieving or continuously monitoring its content. A LinkedIn enrichment provider is also not necessarily a compliant direct scraper.

**Self-learning**, for this chapter, means a system that **improves its customer knowledge over time** through authorized research, recorded interactions, periodic rechecking, corrections and evidence-linked updates. This is **Company-Specific Learning** when improvements are tenant-scoped, reviewable, attributable and reversible; an observed preference is not automatically an approved business policy. It does *not* automatically mean retraining a language model on customer data. Improvements can come from better records, rules, indexes and retrieved context rather than weight updates.

**AI-based pattern recognition** means detecting meaningful relationships and changes across multiple observations. Examples include an increase in quotation requests preceding an order, persistent delays in replies, recurring service complaints, a company expanding into a relevant market, or similar opportunities across customer accounts. This is distinct from merely summarizing one document. Pattern claims must be explainable, time-bounded and tested for false positives.

**Autonomy and approval** describe who may act. Reading evidence, suggesting a contact change, editing an opportunity, emailing a customer and publishing a quotation carry very different risks. RustCloud should distinguish **observe → propose → review → approve → execute → audit**. An AI Agent may prepare a CRM tool call, but the application verifies the caller's Delegated Authority and Tool Execution scope; sending mail, publishing a quotation or changing a customer record requires the specific authorization and any risk-based Human Approval before execution. A reviewer must see the actual recipient, business record and material content; approval of a draft is not proof of delivery or acceptance (Chapter 09).

**RustCloud suitability** is a preliminary architectural judgment, not a measured benchmark. It includes local operation, integration effort, commercial licensing, maintainability, Rust-first compatibility, data ownership and operational burden. A useful feature does not automatically make a product suitable for inclusion in the appliance.

## 24.5 Candidate comparison

**Reading the table:** “Documented” indicates a feature described in the project's publicly available materials; “possible” or “potential” means it could be built using APIs or agents, but should *not* be mistaken for a verified built-in feature. No project below has yet passed RustCloud installation, security, disaster-recovery or licensing acceptance tests. Licenses identify the published core repository and must be rechecked for the exact version, subpackages, external services and dependencies before distribution.

| Candidate | Published license | Integrated AI | LinkedIn / outside enrichment | Self-learning / periodic updates | AI-based pattern recognition | Preliminary RustCloud fit |
|---|---|---|---|---|---|---|
| **[Macro](https://github.com/macro-inc/macro)** | **AGPL-3.0** | **Documented:** unified workspace; agents and shared AI memory across mail, chat, documents, calls, tasks and CRM | **Not verified** as a native LinkedIn scraper | Shared workspace memory supports context; autonomous research and rechecking **not verified** | **Potentially strong** cross-application correlations; CRM-specific predictive detection **unverified** | **Strategically important** whole-workplace benchmark; copyleft and integration review |
| **[Comp AI CRM](https://github.com/trycompai/crm)** | **MIT** | **Documented:** evidence-led autonomous research agent | **Documented:** LinkedIn profile enrichment through a third-party provider; optional web/company research | **Documented:** evidence ledger and `schedule_recheck` workflow | Can correlate research and changes; specific predictive lead-scoring accuracy **unverified** | **Promising** for agent research; check cloud services, data boundaries and local replacement costs |
| **[Zentrik Open CRM](https://github.com/Zentrik-AI/zentrik-open-crm)** | **Apache-2.0** | **Documented:** agents propose source-linked changes; humans approve | Direct LinkedIn scraping **not verified**; outside inputs are possible | **Documented:** account review and source-backed proposals; general automatic social monitoring **unverified** | Source and account signals can be assessed; predictive models **unverified** | **Promising** philosophy and permissive license; Node/TypeScript and file-based data model need evaluation |
| **[Twenty](https://github.com/twentyhq/twenty)** | **Mixed:** AGPL-3.0 core with a published application exception; MIT packages and commercially licensed files | **Documented:** AI agents and CRM workflows | Integration ecosystem; native direct social scraping **not verified** | Workflows/extensions possible; continuous autonomous research **not verified** | AI pipeline analysis is described; verified predictive accuracy **not established** | **Feature-rich benchmark**, but larger operational stack |
| **[Relaticle](https://github.com/Relaticle/relaticle)** | **AGPL-3.0**, with an API/MCP integration exception | **Documented:** agent access through MCP and REST | Through separately developed integrations; built-in scraping **not verified** | Agent-driven updates possible; automated research scheduler **not verified** | Agents can analyze records; autonomous cross-source signal detection **unverified** | **Interesting self-hosted API candidate**, but PHP/PostgreSQL and license review needed |
| **[Atomic CRM](https://github.com/marmelab/atomic-crm)** | **MIT** | An extensible CRM; dedicated self-learning AI **not verified** | No native scraper verified | Would require external enrichment logic | Would require additional AI implementation | **Useful conventional CRM baseline**; Supabase dependencies |
| **[NakatomiCRM](https://github.com/mrdulasolutions/NakatomiCRM)** | **MIT** | **Documented:** headless, agent-first interfaces through MCP/REST/A2A | External sourcing must be integrated; native LinkedIn scraping **not verified** | Persistent structured business state for agents; autonomous periodic research **unverified** | Conceptually extensible; specific detection features **unverified** | **Interesting agent-state reference**, but small/early-stage project and integration effort |

**Sources:** upstream project READMEs and license files; see [8–14]. The assessments above are **RustCloud's analysis**, not certifications or vendor guarantees.

### Why Macro remains in this list

Macro should not disappear from the investigation simply because it is broader than a conventional CRM. RustCloud itself aims to bring files, email, meetings, tasks, AI and customer work into one cohesive environment. Macro directly addresses this same fragmentation problem. Its cross-application approach could teach us as much about **application architecture** as about CRM. However, that does not prove that Macro's full stack can be reused inside RustCloud, or that its shared AI memory provides validated CRM forecasting. Its AGPL obligations also require a deliberate commercial decision. [8]

### Why Comp AI CRM stands out

Comp AI CRM's published design explicitly discusses an **evidence ledger**, research tools, optional LinkedIn profile enrichment through Context, and scheduled rechecks. These mechanisms come close to our working definition of “self-learning.” The project also distinguishes strong evidence from suggestions requiring a person's decision. Those are compelling design ideas, but local inference, third-party data licensing, privacy, source permissions and reliability must still be validated. [9]

### Why Zentrik stands out

Zentrik focuses on **local-first source ownership, attribution and approval** rather than silent updates to CRM records. Its Apache 2.0 licensing offers a relatively straightforward basis for commercial code reuse, subject to the applicable notices and licenses. Its present stack and local-folder workspace may not suit a multiuser RustCloud appliance without considerable engineering. [10]

### Why Twenty and Relaticle stay in scope

Twenty is a comparison point for configurable CRM records and modern workflows, while Relaticle provides a self-hosted agent interface. Neither should be dismissed because its runtime differs from RustCloud's preferred Rust stack; equally, neither should be selected just because an API or MCP endpoint exists. Relaticle documents six containers for a typical Docker deployment, including PostgreSQL and Redis. That overhead counts. [11–12]

## 24.6 The social-media question: LinkedIn and others

A self-learning CRM could benefit from public business announcements, product launches, job listings, company registry changes, LinkedIn profiles, GitHub activity, trade-show information and customer-permitted communication histories. But each source has different licensing, terms of service, reliability and personal-data implications.

**RustCloud must not equate public visibility with a blanket right to collect, profile and retain personal information.** For EU customers, each processing activity requires an appropriate GDPR legal basis and observance of transparency, purpose limitation, data minimization, accuracy, retention and data-subject rights. Social-platform terms and API/provider contracts are separate constraints. Data from a licensed enrichment provider does not automatically grant unlimited reuse.

Rather than bake one scraper into the CRM, prefer a **research connector layer** with per-source policy: allowed fields, provenance, authentication method, lawful purpose, collection rate, retention period and the customer's authorization. The connectors may include approved APIs, licensed company databases, business registers, websites that permit access, and direct customer-provided information. A disabled connector should not prevent the core CRM from operating.

Scraping LinkedIn without authorization should not become a promised core capability. The value is **continuously improving customer understanding**, not a particular harvesting technique.

## 24.7 Pattern recognition: the capability we actually want

A useful CRM should eventually identify patterns across **time, sources and business processes**. Consider illustrative situations:

- A customer requests prices for the same product family every quarter, and the next quarter is approaching.
- A company announces a new branch while its employees have been requesting installation information.
- Several service tickets precede reduced purchasing activity, suggesting an account needs attention.
- Supplier price movements create a margin risk in open quotations.
- Emails, meeting notes and quotations indicate a project phase change that no one has reflected in the CRM.

These are **hypotheses**, not facts simply because a model detected them. Each proposed signal should show its evidence, which records it considered, the analysis date, the uncertainty and the recommended next step. A human must be able to reject an inference, correct the underlying data and prevent the same misleading pattern from recurring.

This is different from opaque “lead scores” that cannot be explained. RustCloud should favor **auditable signals over unexplained predictions**, and measure the cost of false positives as well as missed opportunities. The right to view source documents remains subject to each user's existing permissions; a cross-customer signal must not reveal private data from another customer or department.

## 24.8 Alignment with RustCloud's current architecture

The CRM must be **one application within the RustCloud platform**, not an architecture that overrides the platform.

| RustCloud component | CRM responsibility or integration |
|---|---|
| **Dioxus desktop and mobile clients** | User interfaces suited to office and mobile sales work; candidate technology, not yet validated CRM implementation |
| **Kanidm / standards-based identity** | OIDC-based login and federated identity where appropriate; final identity provider remains test-dependent |
| **Local AI service** | Permission-aware retrieval, extraction, summaries, proposed record changes and pattern analysis |
| **redb** | RustCloud-owned transactional metadata where a key-value model is suitable; does **not** automatically replace an imported CRM's relational database |
| **RustFS** | Customer documents, supporting evidence, export packages and consistent offsite recovery points |
| **Email, calendar, office and video applications** | Authorized events and artifacts connected through common interfaces and identity; no assumption that a universal connector already exists |
| **Rust management agent** | Operational health, updates and restore status — not customer-content surveillance |
| **Infrastructure as Code** | Reproducible installation, configuration, migration, testing and restoration |

**Rust-first is an architectural constraint, not just a preference.** Adding Node.js, Python, PHP, Java or a second SQL/database cluster to the core RustCloud appliance has a continuing security, patching, observability and recovery cost. A non-Rust application may be studied as a functional benchmark or, exceptionally, run as a separately isolated optional service after explicit approval and lifecycle assessment; it must not silently become part of the core. Rust also needs dependency inventories, vulnerability management and security updates. A Rust-written component with a proprietary external service dependency is not automatically independent.

## 24.9 Technology provenance and the Rust-first compatibility filter

A compelling AI demonstration and a permissive top-level license tell us little about the cost of operating a CRM on hundreds of local appliances. The existing candidate list therefore needs **two more evaluation columns** before any procurement or reuse decision: **implementation language / runtime footprint** and **source-code independence**. The first tracks operating-system packages, runtimes, databases, background services, required cloud accounts and their security/patch burden. The second asks whether Infochain can inspect, modify, maintain and replace the component without taking on an unavoidable dependency on its upstream roadmap.

The following is a **technology-screening table**, not a software bill of materials. Exact versions, transitive dependencies, deployment manifests, licenses and proprietary hosted services must be audited at a pinned upstream revision.

| Candidate | Primary implementation and extra runtime footprint | Rust-first core eligibility | Independence and reuse decision |
|---|---|---|---|
| **[Macro](https://github.com/macro-inc/macro)** | Substantial Rust services/crates **plus** TypeScript/web components and deployment infrastructure; not a pure-Rust CRM | **Component-level investigation only** | Analyze Rust modules and contracts separately; AGPL provenance, interfaces and data export are decisive |
| **[Comp AI CRM](https://github.com/trycompai/crm)** | TypeScript/JavaScript services, PostgreSQL and optional external AI/data services | **Not eligible unchanged** | Learn from research agents, evidence ledger and scheduled rechecks; reimplement selected ideas in Rust |
| **[Zentrik](https://github.com/Zentrik-AI/zentrik-open-crm)** | Node.js/TypeScript and file-oriented workspace | **Not eligible unchanged** | Research reference for source-backed changes and human approval |
| **[Twenty](https://github.com/twentyhq/twenty)** | TypeScript/NestJS; PostgreSQL and Redis in typical deployment | **Not eligible unchanged** | Functional benchmark for CRM workflows and pipeline analysis |
| **[Relaticle](https://github.com/Relaticle/relaticle)** | PHP/Laravel with PostgreSQL and supporting services | **Not eligible unchanged** | Research its API/MCP separation and workflows; do not inherit PHP runtime by default |
| **[Atomic CRM](https://github.com/marmelab/atomic-crm)** | React/TypeScript with Supabase-oriented backend | **Not eligible unchanged** | UI/workflow benchmark, not a RustCloud platform component |
| **[NakatomiCRM](https://github.com/mrdulasolutions/NakatomiCRM)** | Python/FastAPI and PostgreSQL | **Not eligible unchanged** | Agent-first design reference; Python runtime conflicts with core policy |

**CVE exposure is a lifecycle problem, not an accusation about a language.** PHP, Python, JavaScript and Rust all have vulnerabilities; the question is how many separately managed components must be inventoried, updated, retested and restored for every customer. For any imported component, demand a complete dependency inventory / SBOM, reproducible build, vulnerability scanning, patch ownership, egress map, incident response procedure and recovery test. The component is not approved merely because its repository is public.

## 24.10 Case study: Nextcloud, ONLYOFFICE and Euro-Office

The **2026 Euro-Office dispute** offers an unusually practical warning about using source code from an open-source product. Nextcloud and IONOS launched Euro-Office as a separately branded office suite derived from the AGPLv3-licensed **ONLYOFFICE** editors. **Euro-Office was not simply a proprietary wrapper around AGPL code:** the project retained an open-source AGPL approach. The dispute instead involved the legal status of ONLYOFFICE's additional conditions, trademark and logo requirements, required credit, and how the downstream fork handled them. [16–19]

- **ONLYOFFICE's position:** certain additional terms and acknowledgments were valid and required; its representatives alleged that the fork failed to comply with licensing and attribution obligations. This is the rights holder's allegation, not an established court finding. [16–17]
- **Nextcloud's position:** portions of those additional requirements are incompatible with AGPLv3 and can be removed as further restrictions, while proper authorship notices remain important. This is Nextcloud's legal position, not a universal waiver of attribution obligations. [18]
- **Independent commentary:** analysis of the license terms has also questioned whether logo-retention requirements and trademark restrictions can operate together under AGPLv3 Section 7. Legal opinion does not substitute for a binding resolution in the relevant jurisdiction. [19]

**RustCloud's interpretation:** this appears to be a situation where more careful provenance review, clarification of disputed terms, explicit attribution and a negotiated permission or alternative integration route *might* have reduced the conflict. We cannot assert that the parties could have **easily** resolved it or that a particular workaround would certainly have been lawful: their positions concern real interpretive disagreements. The engineering lesson is to resolve the license interface **before** the code interface, not after a product launch.

This also corrects a tempting but mistaken inference: a branded interface, an API gateway, a Docker container or a distinct marketing name does **not** by itself relicense someone else's code or eliminate the conditions on a derivative/combined work. On the other hand, independent programs merely deployed on the same appliance do not automatically become one AGPL program. The legal analysis depends on the copyrightable code, nature of integration and license terms. [20–21]

## 24.11 Macro: openness without dependency

Macro should remain in the research because its combination of CRM, conversations, files, tasks and shared AI memory is closer to **RustCloud's full workplace vision** than a conventional CRM alone. Its upstream repository is AGPLv3, includes substantial Rust work, and publicly discusses self-hosting and possible commercial licensing arrangements. It must not be described as a pure-Rust, dependency-free CRM. [8, 22]

The intention to keep a Macro-derived module open is compatible in principle with AGPL. The risk we want to avoid is **source-code dependence**: needing Macro's internal code structures, development schedule, cloud services or database to keep the rest of RustCloud functioning. Open source permits a fork; it does not guarantee that maintaining the fork will be affordable.

The integration alternatives should be compared **before** importing code:

| Approach | What stays open or independently licensed? | Risk / condition |
|---|---|---|
| **Separate, unmodified Macro service** | Macro remains under its AGPL; RustCloud services may remain separately licensed if truly independent | Still requires distribution compliance, security/operations review, interface stability and data portability |
| **Forked or modified Macro service** | Covered modifications stay subject to AGPL obligations, including relevant source offers | Infochain inherits upstream merge, patch and maintenance obligations |
| **Independent RustCloud connector via documented API** | Independent code *may* retain its own license when it genuinely remains a separate work | API use is not automatic legal immunity; tight coupling and embedded code change the analysis |
| **Copy Macro Rust crates into RustCloud core** | The copied or derivative code remains covered by its applicable license | Strong copyleft/combined-work concerns; avoid without specific legal review or alternate license |
| **Negotiate separate commercial terms** | Rights depend on a signed agreement, affected versions, patents and sublicensing scope | Costs and terms may compromise independence; make any agreement explicit |
| **Reimplement useful concepts independently** | Original new RustCloud code can follow Infochain's own license policy | Requires genuine independent development; no copying protected implementation |

For **each** code-based integration, Infochain should maintain a small, auditable **component independence dossier**:

1. **Provenance and rights:** repository commit, SPDX identifiers, copyright headers, NOTICE file, third-party packages, model/data licenses, contributor agreements, optional enterprise modules, trademark restrictions and any negotiated permissions.
2. **Technical boundary:** documented protocol and data contracts, independent processes where appropriate, versioned API/schema and no hidden direct dependence on another application's internal database or undocumented libraries.
3. **Data sovereignty:** customer-controlled export of contacts, account history, activities, evidence, permissions and provenance in documented formats; import/rebuild path if the component disappears.
4. **Lifecycle control:** self-hosted build and tests, SBOM, security scanning, source availability process, update/signing mechanism and a named party responsible for future CVEs and patches.
5. **Replaceability test:** disable or swap the candidate in a test deployment and establish what RustCloud functions remain available, how the data is migrated and whether recovery still works.
6. **Written legal assessment:** review how the deployed, distributed and network-accessed software is actually combined; document AGPL obligations and any exception with competent counsel before commercial rollout.

The separation is not just a license maneuver; it must deliver genuine **operational independence**. We should not build a dependency on Macro's hosted SaaS even if Macro's open-source license would permit an entirely local installation. A cloud service or proprietary enrichment API can be a lock-in point even when the core code is AGPL.

> **Open source gives access to code. Good architecture, provenance discipline and exportable data provide independence from that code.**

This chapter **does not select Macro** or define an MVP. The purpose is to keep the attractive features in view while preventing legal assumptions and imported runtimes from silently dictating RustCloud's future.

## 24.12 License and commercial-distribution considerations

Infochain N.V.'s planned appliance offering is commercial. All of the open-source licenses in the comparison can permit commercial activity, but under **different conditions**.

- **MIT and Apache 2.0** are permissive licenses that generally make reuse easier, while still requiring applicable notices, attribution and license compliance. Apache 2.0 adds explicit patent terms.
- **AGPL-3.0** is not a ban on selling software or renting hardware. It does impose copyleft and network-interaction source-availability obligations under specified circumstances; distributing appliances with covered software and modifying it both require analysis.
- **Relaticle's documented REST/MCP integration exception** may allow independently licensed client software communicating only through those interfaces; it does not eliminate the underlying AGPL obligations on Relaticle itself. [12]
- **Mixed-license repositories, proprietary hosted services, trademarks, model weights, training datasets, scrapers and API agreements** must be examined separately. A permissive top-level repository license does not license a third-party provider's data.

The **RustCloud book** remains CC BY-SA 4.0, which says nothing about the license under which any CRM code is shipped. There is no selection or legal clearance in this chapter.

## 24.13 What remains undecided

Before committing to any CRM, further architecture work should establish:

1. Which business processes must be supported across mail, files, quotations and customer communication.
2. Which information may be automatically collected, from which sources, under which lawful purpose and contractual rights.
3. How evidence, timestamps, corrections, human approvals and audit history are represented.
4. Whether AI pattern recognition is trustworthy enough to improve decisions rather than generate noise.
5. Which open standards and APIs keep customer records portable if the chosen CRM is replaced.
6. Whether a candidate's stack, upgrade path, licenses, privacy posture and recoverability fit a commercially rented local appliance.
7. Whether the exact code provenance, AGPL compliance plan, independent API boundary and full customer data-export procedure have been verified.
8. Whether the component can be removed or replaced without taking down RustCloud's core services or forcing a non-Rust runtime into the base image.

These are **evaluation questions**, not an MVP specification. The MVP, test environment, comparative proof of concept and implementation plan will be considered later.

## 24.14 Architecture position

RustCloud should not try to win by building another isolated customer database with a fashionable AI chat button. The opportunity is to create an **evidence-based, permission-aware, continuously updated relationship workspace** that benefits from information already flowing through the business.

The guiding questions are straightforward:

> Can we avoid entering the same fact repeatedly?  
> Can every AI-generated claim be traced back to evidence?  
> Can the application notice valuable changes without constant manual checking?  
> Can the customer retain control of the data, the automation and the commercial risk?  
> Can Infochain maintain and recover the system without a web of fragile dependencies?

Macro remains a **conditional source-code reuse candidate** because it contains substantial Rust code; the other CRM projects are primarily **functional benchmarks** under RustCloud's strict core-language policy. None has been selected. The Euro-Office case shows why legal provenance, service separation, data portability and written license review belong inside architecture—not in a last-minute release checklist. Jacobson's engineering principles remind us to evaluate the business use cases and architecture rather than begin with a fashionable technology or a feature checklist.

The conclusion is not that Salesforce and Dynamics are “dead.” It is that their familiar integration and administration challenges give RustCloud a reason to investigate a more integrated, local-first and AI-assisted approach — and to demand evidence before claiming it is better.

---

## References and research sources

*Accessed or checked 2 December 2026. Project capabilities and licensing may change; verify the exact revision before reuse.*

1. Salesforce, [Evaluating Enterprise CRM Total Cost of Ownership](https://www.salesforce.com/au/crm/crm-total-cost-of-ownership/) — licensing, implementation, integrations and operations.
2. Salesforce, [CRM Pricing Comparison and Total Cost](https://www.salesforce.com/crm/crm-pricing-comparison/) — subscription, integration and support considerations.
3. Microsoft, [Dynamics 365 CRM Implementation Guide](https://www.microsoft.com/en-us/dynamics-365/resources/crm-implementation) — delivery roles, data migration and integration.
4. Microsoft Learn, [CRM Data Migration to Dataverse](https://learn.microsoft.com/en-us/power-platform/architecture/key-concepts/data-migration/) — migration complexity.
5. Ivar Jacobson International, [Essential Unified Process](https://www.ivarjacobson.com/services/essential-unified-process) — lightweight architecture and use-case practices.
6. Ivar Jacobson International, [Use Cases: The Ultimate Guide](https://www.ivarjacobson.com/publications/articles/use-cases-ultimate-guide) — use-case principles and stakeholder value.
7. Ivar Jacobson International, [Process and Product: Two Sides of the Software Engineering Coin](https://www.ivarjacobson.com/publications/news/process-and-product-two-sides-software-engineering-coin) — architectures, components and practices.
8. Macro, [repository and AGPL-3.0 license](https://github.com/macro-inc/macro).
9. Comp AI CRM, [repository and MIT license](https://github.com/trycompai/crm) — evidence ledger, research tools, LinkedIn enrichment and scheduled rechecks.
10. Zentrik Open CRM, [repository and Apache 2.0 license](https://github.com/Zentrik-AI/zentrik-open-crm) — source evidence and human-approved agent updates.
11. Twenty, [repository](https://github.com/twentyhq/twenty) and [license policy](https://github.com/twentyhq/twenty/blob/main/LICENSE). The current repository policy distinguishes AGPLv3-covered code with a defined application-interface exception, identified MIT packages, and separately marked enterprise files under commercial terms; verify the exact revision and included files before any reuse.
12. Relaticle, [repository, AGPL license and integration exception](https://github.com/Relaticle/relaticle) — self-hosting and agent APIs.
13. Atomic CRM, [repository and MIT license](https://github.com/marmelab/atomic-crm).
14. NakatomiCRM, [repository and MIT license](https://github.com/mrdulasolutions/NakatomiCRM).
15. European Union, [General Data Protection Regulation (EU) 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/oj) — lawful processing, transparency, minimization, accuracy and individual rights.
16. ONLYOFFICE, [Interview with Lev Bannov on Euro-Office (30 March 2026)](https://www.onlyoffice.com/blog/2026/03/interview-with-lev-bannov-ceo-at-onlyoffice-on-the-euro-office-situation) — upstream interpretation and licensing complaints.
17. ONLYOFFICE, [Open Letter to the Euro-Office Team (April 2026)](https://www.onlyoffice.com/blog/2026/04/open-letter-to-the-euro-office-team) — rights-holder position; contested.
18. Nextcloud, [Euro-Office: License Compliance and What Open Source Means (17 April 2026)](https://nextcloud.com/blog/euro-office-license-compliance-and-what-open-source-means/) — fork maintainers' position and explanation of disputed additional terms.
19. Maurits Westerik, [AGPLv3 Logo Trap: Legal Analysis (14 April 2026)](https://www.itenrecht.nl/documents/2026-04-14-itenrecht-nl-opinion-agplv3-logo-trap-4f02b5e1-30e9-483f-9b85-0afc90791dce.pdf) — independent legal analysis; not a binding judgment.
20. Open Source Initiative, [GNU Affero General Public License version 3](https://opensource.org/license/agpl-3-0) — license text, including Sections 7 and 13 and the aggregate concept.
21. Free Software Foundation, [Frequently Asked Questions About the GNU Licenses](https://www.gnu.org/licenses/gpl-faq.html) — guidance on combining works, separate programs, network access and corresponding source.
22. Macro, [Contributor Guidance and AGPL Commitments](https://github.com/macro-inc/macro/blob/main/CONTRIBUTING.md) — AGPL and contribution rules; cross-check repository README for self-hosting and commercial licensing.

---

*© Infochain N.V. This chapter is licensed under Creative Commons Attribution–ShareAlike 4.0 International (CC BY-SA 4.0). Third-party software, trademarks and referenced sources retain their respective terms.*
