# 20 — Application Architecture: The Complete RustCloud Workplace

**RustCloud — an Infochain N.V. initiative**  
**Status:** Architectural overview; implementation choices and interoperability require validation  
**Book licence:** Creative Commons Attribution–ShareAlike 4.0 International (CC BY-SA 4.0)

![RustCloud system overview: clients, collaborative applications, shared platform services, virtualization and hardware](images/20/application-architecture.png)

*Figure 20.1 — A first cartoon of the RustCloud workplace. It illustrates the intended application and infrastructure landscape, rather than a list of finished, integrated products. Integrated, locally operated AI is deliberately **not yet shown**; the next chapter will expand the architecture and replace this illustration with a version that includes AI.*

## 20.1 — From infrastructure to a useful workplace

The preceding chapters established RustCloud's engineering principles, reusable Rust components, appliance hardware, virtualization, networking, data storage, disaster recovery and identity management. None of those components, by itself, is a workplace that a small or medium-sized business can use.

The next architectural question is more practical:

**What does a person actually do with RustCloud, from a browser, a desktop computer or a mobile phone?**

The answer should be recognizable to a customer familiar with Nextcloud or Microsoft 365: access files; create documents; manage email, calendars and contacts; communicate with colleagues; organize projects; join video meetings; and gradually add business applications. RustCloud's distinctive proposition is not to invent every feature again. It is to assemble, integrate, secure and maintain useful components around a local-first, Rust-first platform that customers can control.

This chapter presents the whole workplace before narrowing down the application technology. The cartoon is intentionally a **map of capabilities**, not a claim that every depicted feature already exists or that the selected components have passed production tests.

## 20.2 — One workplace, several clients

RustCloud must present a consistent experience across devices without forcing every client to be identical.

| Client | Intended role | Architectural implications |
|---|---|---|
| **Web** | Everyday access from a standards-compliant browser | Accessible UI, secure browser sessions, HTTPS, responsive layouts |
| **Desktop** | Rich workflows on Linux, Windows and macOS | Native integration, optional local cache and synchronization, secure credential storage |
| **Mobile** | Files, communication, approvals and essential business tasks on Android and iOS | Bandwidth-aware sync, notifications, secure local storage, lost-device handling |
| **External collaborators** | Restricted file sharing and selected applications | Explicit invitations, expiration, least privilege and auditable access |

**Dioxus** is the preferred Rust-first application-framework candidate for web, desktop and mobile clients, subject to validating platform maturity, user experience, packaging and maintenance. Shared Rust domain logic can reduce duplication. It does **not** eliminate the platform-specific work required for file synchronization, background tasks, camera and microphone access, notifications and operating-system integration.

The user should not have to understand whether an operation passes through a desktop client, a browser or a mobile application. Permissions, data ownership and audit expectations remain consistent across them.

## 20.3 — The applications customers expect

The first release should deliver a coherent subset exceptionally well. The complete vision includes:

### Files and file server

A secure place to store, organize, search, preview, share, synchronize and recover business files. Customers need familiar folders and links, desktop and mobile clients, access control, version history and usable external sharing.

**RustFS** is the proposed object-storage foundation, not a finished replacement for the complete file-server application. The feature target is explicitly the everyday file experience documented by [Nextcloud](https://docs.nextcloud.com/server/stable/user_manual/en/files/index.html) and [ownCloud Infinite Scale](https://doc.owncloud.com/ocis/8.2/admin/architecture/architecture.html): browsable folders, restricted shares, usable versions and recovery, search/previews, desktop and mobile clients, and office-editor integration where available. Chapter 11 compares candidate implementations; no candidate has yet passed the full acceptance benchmark. A RustCloud file service must provide folder semantics, object-to-file mappings, permissions, upload handling, version metadata, thumbnails/previews, conflict resolution and supported access protocols. **WebDAV**, where offered, is an application-facing compatibility service; an S3-compatible backend alone does not provide WebDAV.

Start with one small cross-application workflow: a user signs in through OIDC, uploads a file, and grants a colleague access. After the committed version is recorded, the file service may send a **small reference event** through NATS/JetStream. A notification or indexing worker receives the file/version identity, rechecks its permission at the owning service, and retrieves the bytes separately if allowed. Sending file contents or permanent download credentials in NATS is prohibited; failure and retries use Chapter 09's outbox and consumer rules. This does **not** make an OIDC login an automatic right to access another tenant's files.

Two upstream paths deserve a **POC, not selection by assertion**: [OxiCloud](https://github.com/AtalayaLabs/OxiCloud) offers a Rust/PostgreSQL file-server stack with documented OIDC and WOPI; [OpenCloud](https://github.com/opencloud-eu/opencloud) provides a Go-based NATS/OIDC integration example. Neither has been qualified here as an out-of-the-box RustFS/redb replacement or as a publisher of RustCloud's versioned reference-event contracts. Test each through its supported interface before committing to a deployment architecture.

### Office and documents

Word-processing documents, spreadsheets and presentations are core workplace features. RustCloud should integrate a suitable existing office/document engine rather than recreate decades of editing functionality. **ibisOffice** is a component under investigation; compatibility, concurrent editing, deployment requirements, licensing (including AGPL or commercial obligations where applicable) and reliability must be verified before commitment.

An office editor must honor the same document access rules as the file service, with controlled temporary access to objects and well-defined save/version behavior.

### Mail, calendar, contacts and tasks

The workplace needs dependable email and groupware. **Stalwart** is a Rust-based mail-server candidate. Calendar, address-book and task functionality should be evaluated on their own merits and integrated through open protocols where feasible: SMTP, IMAP, CalDAV and CardDAV. A mail engine is not automatically a complete calendar or groupware solution.

Deliverability, spam handling, DNS configuration, backups, user migration and administrative support are major operating responsibilities. RustCloud must not disguise those costs by presenting a mail-server binary as a complete product.

### Chat and team communication

Teams expect direct messages, group discussions, channels, notifications and links to shared documents. The messaging engine may be an independently maintained service integrated by standard interfaces. Its choice must be driven by reliability, security, federation requirements, client support and ongoing maintenance—not by a rule that every dependency must have been written from scratch in Rust.

### Video conferencing

Like Nextcloud's collaboration offering, RustCloud should make it possible to launch a meeting from a project, calendar entry or conversation. Typical capabilities include participant invitations, camera and microphone, screen sharing and meeting links.

One reusable implementation candidate is [videocall-rs](https://github.com/security-union/videocall-rs), introduced in Chapter 11. It already provides Rust-based meeting and media components, browser clients and a mobile SDK. Its media servers relay audio/video over WebTransport (with WebSocket fallback) using NATS; Chapter 09 explains why this short-lived media traffic is not a durable business event. A first RustCloud experiment should be modest: host a two-person meeting, join from a browser and a mobile test device, and measure audio quality, reconnect behavior and resource use on the appliance.

**WebRTC** remains an important standard to evaluate, but it is not the only transport architecture. A WebRTC-based implementation may require signaling, STUN/TURN and an SFU; the `videocall-rs` approach uses server relays instead. Whichever implementation is selected must integrate verified identity, meeting permissions, tenant isolation, consent and capacity limits. Transport encryption is **not automatically end-to-end encryption**. IP voice inside a meeting also does **not** provide SIP/PSTN telephone calling; external telephony would require its own gateway and contracts. Larger meetings and mobile support must be measured, not promised.

### Projects and business applications

Tasks, project boards, workflows, CRM, quotations, accounting integrations, ERP and specialized customer applications expand RustCloud beyond a file-sharing product. These are modular capabilities, not a promise to ship a full ERP in the first release.

**Case Management is a core workplace capability**, particularly when evidence, deadlines or participants change during the work. A user should see an understandable case summary, assigned human tasks, referenced document versions, outstanding decisions and a reliable history—not be forced to operate a process-model editor. Repeatable work can follow a BPMN process within an adaptive CMMN case, with DMN rules evaluated where useful. These notations do not select an execution engine. A first mobile experiment can track one organization's tender participation from preparation through review to **submission recording**; Chapter 25 defines the stricter meaning of verified Tender Submission and Chapter 26 defines BOBEX source mapping. Browser, Android and iOS support must be demonstrated, not assumed from a Rust UI framework.

A documented RustCloud application API and an improvement marketplace should make it possible for customers, integration partners and external developers to extend the workplace safely. The marketplace model described earlier in this book requires testing, review, signed releases and controlled rollout—not arbitrary code installation.

## 20.4 — The application framework connects everything

A collection of independent programs can easily become a collection of separate login screens, inconsistent permissions, incompatible user interfaces and duplicated data. The RustCloud application framework prevents that fragmentation.

Its responsibilities include:

1. **Service discovery and integration:** published, versioned Interface Contracts (Chapter 09) between applications and shared services, with declared capability ownership, authorization, error behavior and compatibility requirements.
2. **Identity context:** the current authenticated user, organization and session assurance level.
3. **Authorization:** consistent checks at each data and operation boundary.
4. **Application APIs:** versioned interfaces and SDKs for supported extensions.
5. **Event delivery:** reliable notification of relevant changes with authorization and replay considerations.
6. **Observability:** logs, health checks, operational metrics and traceable actions.
7. **Lifecycle management:** deployment, configuration, migration, update and rollback.
8. **Marketplace controls:** provenance, validation, approval and safe adoption of modules.

**A single interface does not mean a single giant executable.** The framework can coordinate multiple applications and VMs, provided the contracts are explicit and the user experience remains coherent.

## 20.5 — Respect the three architectural layers

Chapter 9 introduced three architectural layers, each with a service interface. That remains the governing structure.

| Layer | Responsibility | Illustrative interface |
|---|---|---|
| **Business** | User workflows, rules, permissions and business outcomes | File sharing, scheduling, approvals, projects, quotations |
| **Application** | Implementation of functions and orchestration of selected components | File service, office integration, messaging, meeting coordination, application APIs |
| **Infrastructure** | Compute, networking, storage, identity foundations, backup and operations | VM lifecycle, S3-compatible object operations, database access, network configuration |

Each layer should expose documented contracts at its service boundaries and hide implementation detail below. Application APIs and adapters may conform to these contracts without becoming Business Building Blocks. A cross-context integration must translate domain meaning explicitly; a common interface format is not a shared Ubiquitous Language. This limits the damage caused when a component must be replaced or an application requires a different storage engine.

A business application must not call Cloud Hypervisor's management interface merely to read a document. Likewise, an external extension must not obtain unrestricted RustFS or database credentials. Privileged infrastructure operations belong behind narrowly scoped internal services.

## 20.6 — Shared identity and Zero Trust

Chapter 19 discusses **Kanidm** as the first identity-provider candidate, **ZITADEL** as an important alternative, and interoperability with existing **Active Directory** and **Microsoft Entra ID** environments.

RustCloud should use **OpenID Connect (OIDC)** for application login where appropriate, with OAuth 2.0 authorization flows and modern protections such as PKCE for public clients. The application layer must not depend on proprietary identity APIs for basic sign-in.

Zero Trust means that being connected to the office network does not automatically make a person, device or process trustworthy. Every sensitive request needs an authenticated identity, an authorization decision, suitable transport protection and an auditable outcome. Access is granted minimally and can be revoked.

Identity-provider tokens are not blanket permission to read files. OIDC ID tokens authenticate the client session, not arbitrary business API operations; any API access token must be validated for its intended audience and applicable scope, followed by RustCloud resource-level authorization. Application services must resolve trusted tenant membership, ownership, explicit sharing grants and resource-specific rules independently of client-provided tenant IDs. The owning domain still validates business permissions and invariants. Machine-to-machine accounts and delegated AI calls require equally constrained permissions, explicit delegation and credential rotation (Chapters 09 and 19).

An appliance should have an administrative recovery process that is protected against abuse and does not silently bypass ordinary access controls.

## 20.7 — RustFS and redb have different jobs

Chapter 18 made a deliberate division:

- **RustFS** is the object-storage and recovery foundation for files and backup objects.
- **redb** is the chosen pure-Rust transactional key-value store for **RustCloud-owned metadata where suitable**.
- A small **Rust backup controller** coordinates consistent checkpoints, verification and restoration.

The file service might store object IDs, folder hierarchy, ownership, version references and shares in redb, while document bytes live in RustFS. But a transaction in redb cannot atomically commit an object write in RustFS. Applications must implement an explicit, crash-recoverable protocol: stage an object, verify the upload, commit metadata, make it visible, and reconcile or garbage-collect incomplete operations.

redb is an embedded database and does not expose SQL. Complex indexes and relationships therefore need deliberate design and testing. Applications that already require other databases should not be forcibly rewritten around redb; their data and recovery requirements remain the responsibility of their integration contracts.

The recovery objective is simple: **restore a usable, internally consistent workplace**, not just a directory full of file objects. Backups must include relevant application settings, identity configuration and secrets under appropriate protection, database checkpoints, object manifests and the infrastructure definitions needed to rebuild the service.

## 20.8 — Applications are isolated, but not disconnected

The proposed deployment uses **Ubuntu Server, Linux KVM and Rust Cloud Hypervisor**. Virtual machines provide a practical isolation boundary for potentially different application stacks and operational requirements.

A first deployment may run shared framework services and several applications in a small number of appropriately isolated VMs. It should not create a dedicated VM for every microservice purely for conceptual elegance. Resource usage on a customer-owned appliance matters.

Application services should communicate through defined internal APIs, authenticated connections and restrictive network policy. Management ports, hypervisor controls, backup credentials and database files must not be directly exposed to ordinary users or the public internet.

Networking must work with the customer's existing router. **Ubiquiti UniFi** is an optional managed-network integration, not mandatory RustCloud hardware. Host-level protections and application access checks remain necessary in both configurations.

## 20.9 — Collaboration is a set of connected workflows

A useful example illustrates why integration matters:

1. A salesperson receives a customer request and creates a project.
2. The project links a folder of drawings and quotations in the file service.
3. Colleagues open a document in the office editor without needing a second account.
4. The project schedules a meeting and sends calendar invitations.
5. Participants join a video conference and can share only the relevant project materials.
6. Revised documents become new versions, while permissions and activity records remain intact.
7. A suitable business application generates an offer, drawing on approved integrations.

Every step crosses one or more application boundaries. If those boundaries require manual credential exchange or bypass security, the product is not truly integrated. Application coherence matters more than the number of logos on a feature chart.

## 20.10 — Mobile use and offline limitations

The mobile client deserves special attention. It may operate on poor connections, change networks or lose connectivity during an upload. RustCloud should design resumable transfers and conflict detection rather than pretend that all operations can be continuously online.

Some functions can offer a controlled offline cache, with encryption at rest and explicit device revocation policies. Others—such as live video meetings, organization-wide permissions changes and some multi-user editing workflows—necessarily require network connectivity. The user interface must make that distinction understandable.

Mobile application delivery also introduces platform-specific requirements and store policies that cannot be solved solely by reusing Rust source code.

## 20.11 — Open standards are a product strategy

Open interfaces protect customers against lock-in and make the application marketplace possible. The intended standards include:

| Area | Preferred open contract or protocol |
|---|---|
| Identity | OIDC and relevant OAuth 2.0 profiles |
| External files | WebDAV where supported; controlled share links |
| Internal object storage | S3-compatible APIs through RustFS |
| Email | SMTP and IMAP |
| Calendar and contacts | CalDAV and CardDAV where implemented |
| Live meetings | Evaluated WebRTC or WebTransport/WebSocket media transport; separate authenticated meeting APIs |
| Application interfaces | Documented HTTP APIs, and gRPC where justified |
| Export and migration | Documented formats, metadata and reproducible export procedures |

Supporting a standard requires successful interoperability tests. Listing a protocol in a diagram is not equivalent to shipping tested compatibility.

## 20.12 — Operations must be part of the application design

A workplace cannot be reliable if it is only easy to deploy on the first day. Its application architecture needs predictable upgrades, schema and configuration migrations, observability, capacity limits, secure defaults and rollback procedures.

A failed application update should not corrupt unrelated application data or silently break cross-service permissions. Backups must be tested by **actually restoring** a representative system onto another appliance or controlled recovery environment.

The basic recovery proposal remains deliberately modest: locally running production services, encrypted and verified offsite recovery copies, and a pooled or separately available replacement appliance when necessary. No always-running mirror and no unverified promise of a ten-second failover. Recovery time and recovery point targets must be established through tests and reflected honestly in customer agreements.

## 20.13 — Build the smallest useful integrated product first

The cartoon shows the destination. Development should advance through demonstrable vertical slices, not dozens of disconnected installations.

**A sensible first slice:** one user signs in through the chosen identity provider, uploads a file, sees it from a second client, grants restricted access to a colleague, changes the file, retrieves an earlier version, and restores the complete workspace from a recovery checkpoint. The file-service POC adds one explicit integration assertion: the stored version emits a **reference-only** NATS/JetStream notification; a worker with no document access must be denied a fetch, while an authorized worker can resolve the same reference. A second upload/version update must not produce duplicate business effects when the event is redelivered.

Only after that path is stable should the next integration be promoted as production-ready. Office editing, calendars, messaging and video meetings can be introduced incrementally, each carrying its own security, usability, load and backup tests.

### Minimum acceptance criteria

- Browser, desktop and mobile flows have explicit functional and security tests.
- The file service enforces tenant, user and share permissions on **every** operation.
- An interrupted file upload does not leave visible, corrupt metadata.
- An unavailable identity provider results in documented, safe behavior rather than unauthorized fallback.
- One faulty or compromised application cannot acquire hypervisor or global storage privileges.
- Meeting access and media behavior are tested behind common NAT and firewall arrangements.
- Application updates are reproducible, observable and reversible where feasible.
- An independent appliance can recover a consistent set of files, metadata and relevant configurations from verified backups.
- A customer can export its data and understand which features depend on third-party components.

## 20.14 — What the cartoon does not yet show: integrated AI

One vital part of RustCloud's vision is missing from Figure 20.1: **locally operated, integrated artificial intelligence**.

AI is not intended to be an isolated chatbot attached to the side of the workplace. It should eventually assist with permitted file search, knowledge retrieval, drafting and summarization, mail and calendar workflows, business quotations, project assistance and controlled automation. Those capabilities introduce important architectural questions: model deployment on AMD hardware, resource contention, retrieval permissions, data provenance, tool execution, human approval and auditability.

The next chapter will address those subjects and introduce **a second version of the system cartoon** showing AI across the clients, application services and local infrastructure. Until then, Figure 20.1 is intentionally incomplete in that specific respect.

AI access must always respect the same Zero Trust rules as ordinary application access. A model must not be able to retrieve data that the requesting user is not authorized to see.

## 20.15 — Decisions and open work

| Topic | Current direction | Still to prove |
|---|---|---|
| Unified clients | Rust-first, Dioxus candidate | Platform maturity and maintenance effort |
| File platform | RustFS-backed file service | Sync, versioning, WebDAV, conflicts, large uploads |
| Core metadata | redb for suitable RustCloud-owned metadata | Indexing, scale, migrations and crash recovery |
| Office integration | Evaluate reusable editor, including ibisOffice | Licensing, fidelity, collaborative editing |
| Mail | Evaluate Stalwart | Full operations and groupware integrations |
| Video conferences | WebRTC-based integration | Signaling/media solution, TURN, capacity and costs |
| Identity | OIDC-based; evaluate Kanidm first | AD/Entra federation and disaster recovery |
| Business extensions | Versioned APIs and reviewed marketplace | Governance, signatures and safe deployment |
| Hosting | Local appliance with isolated services | Sizing, updates and failure containment |
| Recovery | RustFS-based, verified offsite restore | Measured recovery objectives and regular drills |
| Integrated AI | **Deferred to next chapter** | Models, permissions, workflow controls and revised diagram |

The guiding principle is to **make proven components function as one maintainable, secure workplace**. RustCloud's lasting advantage will come from the architecture, integration quality, local control and continual improvement of the ecosystem—not from pretending that an illustration is already a shipping product.

---

**Copyright © 2026 Infochain N.V.**  
This chapter is licensed under the **Creative Commons Attribution–ShareAlike 4.0 International License (CC BY-SA 4.0)**. Software components retain their own licences; a licence for this book does not grant rights to third-party source code, trademarks or artwork beyond the applicable terms.
