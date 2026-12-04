# Appendix X003 — Managing Technical Debt and Technology Decisions

> **Status:** RustCloud engineering and editorial governance proposal. It defines decision and evidence requirements; it does not claim that proposed components have been deployed or certified.  
> **Purpose:** Protect a modular, local-first RustCloud from avoidable long-term maintenance costs while allowing deliberate, evidence-based technology choices.

## X003.1 Why this appendix exists

RustCloud combines independent Business Building Blocks, local infrastructure and reusable open-source components. A new component can speed delivery, but a shortcut that crosses a domain boundary or hides an operational dependency can make future changes expensive. **Technical debt** is the future cost and risk created by a design, implementation or operational compromise that has not been adequately controlled. It is not simply the use of an older technology, a non-Rust component or a SQL database.

The governing question is: **can we maintain, test, secure, upgrade, recover and eventually replace this choice without rewriting unrelated bounded contexts?** Chapters [09](09-Architecture-layers.md), [11](11-re-usable-RUST-components.md), [18](18-Storage-and-Database-Architecture.md) and [20](20-Application-Architecture.md) provide the architecture and product context; this appendix sets out how decisions are evaluated and revisited.

## X003.2 A tactical choice is not automatically debt

RustCloud is **Rust-first, not Rust-only**. Its technology decisions are selected for their fitness to a defined responsibility, not for uniformity at any price.

| Example | Valid tactical position | When debt could arise |
| --- | --- | --- |
| **redb** | Preferred embedded transactional metadata engine for suitable RustCloud-owned services | Forcing complex relational workloads into custom indexes without testing, migrations or recovery tooling |
| **PostgreSQL** | **Accepted tactical choice** for relational RustCloud services and third-party applications when their needs justify it | Shared cross-context tables, unowned schemas, untested migrations or unmanaged service operations |
| **Kanidm** | Candidate Rust-native identity provider using its supported embedded store and published OIDC interfaces | Reaching into internal identity tables or attempting an unsupported database swap |
| **RustFS** | Proposed S3-compatible file-object foundation | Treating replication as a backup, or confusing object storage with a full document-management application |
| **NATS / JetStream** | Infrastructure for authorized messages, references and integration events, with distinct transient and durable roles | Sending file bytes or credentials in events, assuming exactly-once business effects or letting consumers bypass authorization |
| **Reusable video/file projects** | Evaluate upstream code and APIs to avoid unnecessary reimplementation | An unmaintained fork, unreviewed license, proprietary coupling or unsupported platform promises |

**A technology is not approved merely because this table names it.** Its scope, actual version, license, deployment and operational fit must still be evaluated. In particular, PostgreSQL is not a temporary exception to be eliminated: the default for *suitable embedded metadata* and the tactical choice for *relational needs* can coexist.

## X003.3 Where technical debt usually begins

A capability becomes difficult to maintain when its boundaries are unclear. Typical warning signs are:

1. **Business authority leaks:** an adapter, event broker, AI agent or UI decides a domain transition that belongs to the owning Business Building Block.
2. **Hidden coupling:** two contexts rely on each other's private tables, database migrations, classes or unversioned event names rather than documented Interface Contracts.
3. **Unvalidated reuse:** a repository README is treated as proof of integration, security, scale, mobile completeness or local-appliance compatibility.
4. **Unsafe data movement:** file contents, bearer tokens or unrestricted download URLs are placed in NATS messages rather than passing references through an authorized service.
5. **Operations deferred:** upgrades, backup consistency, restore tests, storage growth, monitoring, offline behavior and incident recovery are omitted from acceptance criteria.
6. **License and source ambiguity:** dependencies, generated code, forks and redistributed packages lack source provenance or an applicable-license review; see [Appendix X001](x001-appendix.md).
7. **Privacy postponed:** retention, erasure, tenant isolation, recording consent and access controls are treated as future features; see [Appendix X002](x002-appendix.md).

These are **risks to investigate**, not claims that a named upstream product already has the problem.

## X003.4 Decide in small, traceable steps

For each consequential technology or integration decision, record the following **before production code becomes dependent on it**:

| Question | Required evidence |
| --- | --- |
| What user need does it satisfy? | Observable feature benchmark and scope, e.g. Nextcloud/ownCloud file workflows or two-person video calling |
| Who owns the decision and data? | Bounded Context, business authority, technical owner and lifecycle owner |
| What will be reused? | Upstream project, pinned revision, license and dependency inventory |
| Which contracts must remain stable? | Versioned APIs, commands, integration events and anti-corruption mappings |
| What about identity and isolation? | OIDC authentication, per-request authorization, tenant/object access tests |
| Where is state stored? | Supported database/object store, transaction boundaries, schema and migration plan |
| How will it fail and recover? | Retry/idempotency behavior, backup/restore, upgrade and incident tests |
| How can it be replaced? | Export formats, migration path, documented interfaces and exit cost |
| What has actually been proved? | POC command/configuration, result, known limitations and responsible reviewer |

**Decision states:** `proposed` → `evaluated` → `POC-validated` → `approved for implementation` → `operationally accepted`. A failed POC may instead lead to `rejected` or `deferred`. State changes need evidence; an architectural proposal does not become an operational fact just because it appears in the book.

A small decision record should include: **ID, date, scope, status, owner, alternatives, selected option, rationale, risks, contracts, POC evidence, review trigger and replacement path**. Keep the record near the relevant design or implementation documentation, with a link to the authoritative book section; do not duplicate the whole architecture in each record.

## X003.5 Record deliberate debt instead of hiding it

A temporary compromise is permissible only when its impact is explicit. Maintain a concise debt register with:

| Field | Meaning |
| --- | --- |
| ID and affected component | Stable reference to the actual compromise |
| Why it exists | The immediate requirement and why the preferred solution is deferred |
| Consequence | Security, correctness, performance, maintainability or operating risk |
| Owner and deadline/trigger | Who resolves or re-evaluates it, and on what evidence or milestone |
| Mitigation and verification | Temporary safeguards and tests that establish acceptable risk |
| Exit criteria | Observable condition for repayment, replacement or documented acceptance |

Do not label all PostgreSQL deployments, non-Rust software or open-source dependencies as debt. **Debt is the unmanaged cost of a particular decision**, not a blanket judgement on the chosen technology. An unresolved critical security or data-loss risk is a release blocker, not ordinary debt to be carried indefinitely.

## X003.6 POCs should retire uncertainty, not become production by accident

Use **small vertical proofs of concept** to test the uncertain boundary rather than rebuilding an entire product. For the file service, compare candidate deployments against Nextcloud/ownCloud user workflows, OIDC authorization, version recovery, backup and a **reference-only** NATS event whose consumer must reauthorize before fetching bytes. For video, begin with a two-person meeting, an actual browser/mobile connection and observable recovery and resource measurements. A POC does not automatically settle licensing, accessibility, large-scale performance or all privacy obligations.

Keep exploratory code, credentials, data and settings separate from production defaults. When a POC succeeds, deliberately decide whether to reuse the upstream product, write a bounded adapter or develop a missing module. **Do not silently promote experimental code into a supported appliance.**

## X003.7 Documentation and publication discipline

When the architecture changes, update the **existing authoritative chapter first**, then any necessary cross-references. New chapters and appendix material must serve a distinct purpose and preserve the reader's progression from business need to concept, component and implementation. Follow [the translation policy](translation.md) and the canonical [terminology register](terminology.yml); do not introduce competing definitions.

Before accepting a documentation change, verify that it preserves earlier decisions, links to relevant upstream evidence, distinguishes requirements from tested outcomes and includes only necessary file changes. Before implementing, confirm that contracts, operational responsibilities and tests are sufficiently defined.

**Review triggers:** upstream license or API changes, unsupported releases, security incidents, failed recovery tests, new privacy obligations, major workload changes or a cheaper replacement strategy. Decisions are revisited when these occur—not on an arbitrary requirement to standardize all technologies.

**Bottom line:** RustCloud should reuse good components, accept fit-for-purpose tactical choices (including PostgreSQL), keep bounded contexts independent and pay down *specific, evidenced* technical debt before it becomes structural dependence.
