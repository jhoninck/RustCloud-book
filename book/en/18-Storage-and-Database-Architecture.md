# Chapter 18 — Storage and Database Architecture: RustFS as the Foundation for Simple Recovery

**RustCloud — The Open Business Cloud**  
**Copyright © 2026 Infochain N.V. and respective credited contributors**  
**License:** [Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0)

> **Design principle: Keep production local. Keep recoverable copies elsewhere. Rebuild only when necessary.**

## 18.1 Why simplicity matters

RustCloud is intended for small and medium-sized businesses operating a rented AI appliance on their own premises. The purpose of storage is not to demonstrate a sophisticated distributed-systems design. It is to keep business information accessible, private, intact, and recoverable at a predictable price.

Our earlier discussions considered automatic site failover, clustered metadata databases, quorum witnesses, and continuously running disaster-recovery virtual machines. Those approaches can be appropriate for organizations with strict availability requirements, but they also impose recurring infrastructure expenditure, operational overhead, and difficult failure modes. They should not become mandatory features of every RustCloud appliance.

The preferred standard model is deliberately smaller:

1. Production runs on the customer's local appliance.
2. Business files live in a local object store.
3. RustCloud-owned file metadata, indices, and selected application state live in a local **redb** transactional key-value store. Other integrated applications may retain their own databases.
4. A Rust controller creates consistent, versioned recovery checkpoints.
5. Encrypted recovery data is copied to an independent remote storage destination when the customer subscribes to offsite backup.
6. A standby appliance, or optionally a temporary remote VM, is provisioned and restored **only when needed**.

This is **backup and recovery**, not instantaneous high availability. RustCloud must state the distinction plainly in its customer contracts.

## 18.2 Separate business files from transactional metadata

RustCloud distinguishes between *objects* and *metadata*. They have different workloads and consistency needs.

| Data | Candidate owner | Examples |
|---|---|---|
| Business file content | RustFS | Documents, PDFs, scans, attachments, images, exports |
| File and folder metadata | redb | Names, folder hierarchy, ownership, permission references, immutable object IDs |
| RustCloud-owned application state | redb where suitable | Workflow state, references, preferences, audit pointers |
| Integrated application databases | Application-specific, evaluated separately | Identity providers, office tools, mail systems, and third-party products may require SQL or another store |
| VM definitions | Git-managed IaC manifests | VM configuration, allowed networks, versioned deployment settings |
| Recovery packages | RustFS offsite backup namespace | Database snapshots, object manifests, configuration archives, integrity proofs |
| Encryption keys | Separate managed key storage | Recovery key material; never bundled unprotected with encrypted backups |

**RustFS is an object store; redb is a transactional key-value store, not a relational SQL engine.** Their value comes from clear responsibilities and a small, testable interface between them. Neither can substitute automatically for a third-party application’s SQL database.

A file record should reference an immutable object identifier or version, rather than assuming a mutable pathname is sufficient. Moving a document between folders should normally change metadata, not copy its entire contents.

## 18.3 Why RustFS is central

[RustFS](https://github.com/rustfs/rustfs) is a Rust-based, S3-compatible object storage system. Its S3 interface makes it possible to connect applications, backup tooling, and other storage destinations through a documented, widely used protocol.

RustFS is attractive to RustCloud for five reasons:

**First: a common file-storage foundation.** Files can be uploaded, downloaded, versioned, and addressed through an S3-compatible API rather than a custom filesystem interface invented for each application.

**Second: storage portability.** A stable S3-compatible boundary reduces dependence on a single infrastructure provider. Compatibility must still be verified for the particular operations RustCloud uses; S3 compatibility is not identical across products.

**Third: replication options.** RustFS documents bucket replication and site replication, including object versions and delete markers. This can simplify remote-copy delivery compared with implementing a replication engine from scratch. **RustFS site replication is asynchronous:** a confirmed source write does not prove that the other site has received it. The site-replication documentation also describes synchronization of supported IAM configuration, so access-control changes and replication credentials need separate threat and recovery reviews. Site replication is not an application cutover, a measured recovery-point objective or an independent backup. Actual feature behavior, lag monitoring, status reporting, error handling, and upgrade compatibility must be tested against a pinned release.

**Fourth: a possible recovery repository.** Database checkpoints, VM manifests, configuration exports, and backup manifests can be stored as versioned objects alongside business data, with clear namespaces and retention controls.

**Fifth: a Rust-first operational model.** RustFS fits the engineering direction described in earlier chapters, while retaining a standard external protocol.

RustFS should be treated as a **key reusable component**, not as a magical guarantee of recoverability. Replication can spread corruption or accidental deletion unless independent, protected backup versions exist.

## 18.4 Why RustCloud selects redb for its own metadata

RustCloud has reconsidered its original preference for **Turso**, a Rust-based, SQLite-compatible SQL engine. On **2 October 2026**, Turso and Supabase announced that Turso was joining Supabase. An acquisition does **not** make Turso unreliable or remove its open-source license, but it does introduce an additional long-term governance consideration for a product designed to remain provider-independent.

More importantly, our own experience with databases has encouraged a smaller and more explicit persistence boundary. Rather than embed a general-purpose SQL engine into every RustCloud-owned service, the preferred core metadata engine is **[redb](https://github.com/cberner/redb)**.

redb is a **pure-Rust, embedded, transactional key-value database**. It supports ACID transactions and is distributed under permissive MIT/Apache-2.0 licensing. It does not need a separate database server. That aligns with the Rust-first approach and avoids the operational requirements of a database cluster.

### 18.4.1 An important qualification: redb is still embedded

Choosing redb does **not** mean abandoning embedded databases. It means choosing a deliberately smaller data model and taking responsibility for its schema, indexes, transactions, backup procedures, and upgrades. redb does **not** provide SQL queries, relational joins, SQL migrations, or automatic compatibility with applications expecting SQLite or PostgreSQL.

The selection is therefore **redb for RustCloud-owned metadata**, **not redb for every application inside RustCloud**. Mail, identity, office, and third-party marketplace products may keep their own persistence engines behind supported APIs. In particular, replacing Kanidm's internal database is a separate, high-risk project that must not be assumed possible without extensive work and upstream review.

**Database interoperability rule — PostgreSQL is a tactical choice.** RustCloud does **not** mandate a single database engine or a single shared database for all Business Building Blocks. **PostgreSQL is an accepted tactical database choice**, both for independently integrated applications that require it and for RustCloud-owned capabilities whose relational queries, transactional needs, or integration requirements justify it. **redb remains the preferred embedded engine for RustCloud-owned metadata where it fits.** Neither choice is intrinsically technical debt. Select and document the engine per bounded context, subject to version and licensing review, local-first operation, tenant isolation, schema migrations, backup/restore, upgrade paths and resource costs. Do **not** join separate Bounded Contexts through shared SQL tables or impose PostgreSQL on Kanidm or other applications with their own supported persistence.

For example, **Kanidm remains an OIDC identity-provider candidate with its own embedded storage and replication**. Its [upstream FAQ](https://kanidm.github.io/kanidm/stable/frequently_asked_questions.html) explicitly rejects swapping its SQLite-backed key-value store for PostgreSQL or another SQL server. RustCloud applications use Kanidm's published identity protocols and enforce their own authorization; they must **not** read or write Kanidm's internal database. Conversely, an application that needs PostgreSQL may authenticate users via Kanidm OIDC without requiring Kanidm itself to use PostgreSQL.

**Operational boundary:** each application owns its schema and migrations; backups must restore a consistent application state (including relevant file objects) rather than assuming a cross-database atomic transaction. NATS/JetStream may distribute authorized **references and integration events**, not database rows as shared state or file contents. Cross-context data exchange uses versioned Interface Contracts, idempotent consumers and explicitly tested recovery/reconciliation. Any proposed file-server product must show a runnable proof of concept for these boundaries before adoption.


The file-server comparison in Chapters 10 and 11 will therefore test [OxiCloud](https://github.com/AtalayaLabs/OxiCloud), whose upstream Compose configuration uses PostgreSQL, alongside [OpenCloud](https://github.com/opencloud-eu/opencloud), which has its own supported persistence design. Neither product requires RustCloud to replace redb or bypass the application’s supported file API. The acceptance decision follows evidence from a running POC, not database uniformity.

### 18.4.2 What belongs in redb

For the file-management MVP, we can model a small set of explicit tables and indexes:

| Logical record | Example key | Value or reference |
|---|---|---|
| File record | `file/{file_id}` | Parent ID, owner, object version, checksum, state |
| Directory index | `child/{parent_id}/{name}` | File or folder ID |
| Owner index | `owner/{owner_id}/{file_id}` | Reference to file record |
| Permission reference | `acl/{resource_id}/{principal_id}` | Permission flags, policy version |
| Upload intent | `upload/{upload_id}` | Pending object key and expiry |
| Recovery metadata | `checkpoint/{checkpoint_id}` | Backup manifest ID and verification state |

These are **illustrative logical keys**, not a final serialized redb schema. They need a stable encoding, versioned schema, carefully defined transaction boundaries, Unicode-safe file naming rules, and migration tests. Indexes must be maintained transactionally with primary records; otherwise the application could return stale or inconsistent results.

### 18.4.3 Explicit trade-offs

**Advantages:** a small Rust-native persistence API, local ACID transactions, no server process, and transparent ownership of metadata layout and indexing rules.

**Costs:** the RustCloud team must build query helpers, index maintenance, migrations, diagnostics, and recovery tooling. Complex business analytics and SQL-heavy applications should not be forced into key-value storage simply to preserve language uniformity.

The selected redb version, durability settings, filesystem behavior, concurrent workload limits, corruption recovery and backup procedure all require acceptance tests. **A database being written in Rust is not proof that its stored data cannot be lost.**

### 18.4.4 Why Turso is no longer the default

Turso remains a valid open-source SQL technology and may be useful for other components. We are not rejecting it as unsafe. The engineering decision is to avoid making RustCloud's core file metadata depend on a SQL layer whose broader functionality we do not currently require, while minimizing external roadmap dependence. redb is the **chosen implementation candidate**, to be validated through the MVP, not an already production-certified result.

### 18.4.5 File-reference events do not transport files

In the proposed document workflow, an upload or version change first establishes its **authoritative file metadata and accessible object version**. A local transaction then records any outgoing reference event in the same durable boundary as the relevant metadata change, or the integration must provide an explicitly tested equivalent. JetStream may deliver this event at least once. The event contains only opaque file/version identifiers, tenant scope and the minimum metadata required for the consumer's task; it is **not** a substitute for the RustFS object or an access token. A consumer resolves the reference through an authorized file API, checks object-level permissions, and retrieves bytes through a separate authenticated channel. Reconciliation and idempotent processing remain necessary when object writes, metadata commits or publications fail.

A third-party file server with its own PostgreSQL or filesystem persistence cannot be assumed to share RustCloud's redb/outbox transaction. Its connector needs a documented change-feed or reliable reconciliation mechanism, with tests for duplicate, missing and out-of-order notifications. An internal vendor NATS event is not itself an authoritative RustCloud event.

## 18.5 The consistency problem between the database and objects

A file upload may touch two systems:

1. RustFS stores the object's bytes.
2. redb atomically commits the corresponding metadata and its indexes.

No ordinary transaction automatically commits both operations atomically. For example, the appliance might lose power after storing the object but before committing the metadata. Or it might delete an object while the database still refers to it.

RustCloud therefore needs an explicit application-level write protocol:

- Write objects under unique, immutable identifiers.
- Verify the completed object upload, including its integrity digest.
- Commit metadata referring to that verified object.
- Mark temporary or orphaned objects for safe garbage collection.
- Use tombstones and retention delays for deletions so a recovery checkpoint is not invalidated prematurely.
- Test crashes between every important step.

A recovery checkpoint must capture a consistent redb state and **all object versions referenced by that state**. A database file copied at 12:00 and an arbitrary object-store mirror from 11:58 are not necessarily a recoverable pair.

## 18.6 Simple recovery architecture

The proposed deployment has three locations or roles, only two of which exist continuously:

```text
CUSTOMER PREMISES                         REMOTE EU BACKUP STORAGE
+----------------------------+            +--------------------------+
| RustCloud appliance        |            | Encrypted recovery       |
|                            |            | objects and manifests    |
| Business services          |            |                          |
| redb metadata store        |            | No dedicated running VM  |
| RustFS file objects        |----------->| Required only if backup  |
| Rust Backup Controller     |  scheduled | add-on is purchased      |
+----------------------------+  backups   +--------------------------+
              |
              | In a failure: replace and restore
              v
+----------------------------+
| Standby RustCloud appliance|
| or temporary compatible VM |
| Rebuild from manifests     |
| Recover DB + file versions |
+----------------------------+
```

This does **not** require a remote Cloud Hypervisor host running 24 hours a day. It does require enough remote storage, network throughput, reliable backup completion, and access to a compatible replacement system.

A temporary cloud VM may offer reduced AI capability if it lacks AMD-compatible GPU resources. The recovery service specification must say which functions return first.

## 18.7 One small Rust Backup Controller

The backup controller should do a limited number of things well. It is not a new database, a new object store, or a full distributed orchestrator.

Its responsibilities are:

1. **Prepare** — choose a backup point and coordinate application writes.
2. **Capture** — obtain a database-consistent snapshot and inventory the referenced object versions.
3. **Package** — create a signed or authenticated recovery manifest with software versions, schema version, VM definition reference, object identifiers, digests, and encryption metadata.
4. **Encrypt and upload** — protect data before remote transfer, using keys managed independently of the remote provider.
5. **Verify** — check uploaded objects and the completed manifest, not just HTTP success messages.
6. **Retain** — apply documented backup retention and immutable or deletion-protected copy policies where supported.
7. **Restore** — rebuild from a selected **complete and verified** recovery point.

The precise snapshot procedure depends on the selected redb release and a **validated, transactionally consistent backup method**. The controller must not assume that copying an actively changing database file yields a safe restore. Prefer an engine-supported consistent copy or a tested application quiescence/checkpoint protocol, followed by verification on a separate machine.

A completed backup must be published as a recovery point **only after all required objects and database artifacts have passed verification**.

## 18.8 A simple recovery manifest

The example below is illustrative rather than an implemented format:

```toml
schema_version = 1
customer_id = "example-customer"
backup_id = "2026-12-01T120000Z"
status = "complete"
application_release = "rustcloud-example-version"
database_snapshot = "db/snapshot-2026-12-01T120000Z.enc"
object_inventory = "objects/inventory-2026-12-01T120000Z.json.enc"
vm_manifest = "iac/appliance-vm.toml"
created_at = "2026-12-01T12:00:00Z"

[verification]
manifest_digest_algorithm = "sha256"
all_referenced_objects_verified = true
restore_tested = false
```

A production manifest must have a well-defined schema, authenticated integrity, signing-key rotation, clear tenant separation, and handling for incomplete or superseded checkpoints. The example's `restore_tested = false` is intentional: successful backup creation is not the same thing as successful restoration.

## 18.9 Replication is useful; independent backups are necessary

RustFS provides replication mechanisms, but they serve different purposes from historical recovery points.

| Mechanism | What it helps with | What it does not guarantee |
|---|---|---|
| Local object versioning | Retrieve selected previous object versions | Protection if all local disks are destroyed |
| Remote bucket/site replication | Keep remote object copies aligned | A consistent redb checkpoint or full application recovery |
| Immutable/retained backup copies | Recover older known-good data | Instant service failover |
| Database checkpoint | Restore a transactionally valid database state | Availability of matching file objects |
| Full restore exercise | Demonstrate a recoverable environment | Future recovery without monitoring and maintenance |

RustCloud should preserve at least one independently protected historical recovery point. A remote mirror is insufficient when ransomware, malformed updates, or user mistakes are replicated.

Replicated object deletion must be tested against retention policy. The recovery controller should publish only validated backup sets, and a backup repository should be protected from the ordinary production administrator credentials wherever feasible.

## 18.10 Security, GDPR, and data sovereignty

For European business and public-sector customers, storage architecture must be defensible from a privacy and contractual standpoint.

The design requirements include:

- **Data minimization:** do not collect or replicate information without a business purpose.
- **Data location:** document and, where contractually promised, constrain the location of remote backups and any recovery compute.
- **Encryption before upload:** keep recovery decryption keys independent of the remote storage operator.
- **Access control:** isolate customers' buckets, credentials, manifests, and encryption domains.
- **Retention and erasure:** establish lawful retention schedules and a verified deletion process, accounting for historic backup versions.
- **Auditability:** record backup access, restore requests, key changes, and administrative actions.
- **Contractual roles:** verify the relevant controller/processor agreements, subprocessors, breach responsibilities, and international transfers.

Encryption is essential, but encrypted storage in Europe does not by itself establish GDPR compliance. Public-sector and NIS2-relevant customers may require additional assurance and contractual evidence.

## 18.11 Recovery on a standby machine

After a confirmed hardware failure, the recovery sequence should be predictable:

1. Identify and authorize the affected customer and selected recovery point.
2. Prevent the original appliance, if it comes back online, from silently resuming as the authoritative writer.
3. Provision a compatible standby machine from the versioned infrastructure definition.
4. Install or activate the validated software release and required secrets.
5. Fetch and decrypt the selected complete recovery set.
6. Restore the database snapshot and required object versions.
7. Verify schema compatibility, object references, permissions, and application functions.
8. Resume service and document the achieved recovery time and recovery point.

Manual or assisted replacement greatly reduces complexity, but it does not remove the need for **single-writer discipline**. An appliance temporarily thought to be dead must not later overwrite newer restored work.

The standby stock and its delivery model belong in the commercial support contract. A stored spare appliance does not guarantee immediate availability at the customer's location.

## 18.12 The economics: keep backup optional and affordable

The standard RustCloud rental includes reliable local operation and local maintenance capabilities. Encrypted offsite backup is an **optional, separately billed add-on**. Standby restoration may be covered by an optional recovery plan or charged as a service event.

The cost model should be driven by measurable quantities:

- Retained logical bytes and actual remote storage occupied.
- Changed bytes per day and backup frequency.
- Retention period and number of historical recovery points.
- Egress, retrieval, network and encryption overhead.
- Verification and periodic restore testing.
- Expected replacement hardware and service labor.

We should **not** assume that storage is free because replication is supported, or that speculative farming revenue will cover backup costs. A backup subscription should be economically sound without relying on tokens or an unverified infrastructure partner.

## 18.13 Failure cases that the MVP must test

The storage prototype should deliberately inject failures:

| Failure scenario | Expected safe behavior |
|---|---|
| Appliance loses power during upload | No incomplete object is promoted as a valid file |
| Power fails between object upload and metadata commit | Orphan is recoverable or safely collectible |
| Internet fails during remote backup | Checkpoint remains incomplete; previous checkpoint stays recoverable |
| Remote storage corrupts or loses one object | Verification fails; no false successful-backup report |
| Malicious or mistaken deletion is replicated | Protected historical checkpoint remains restorable |
| Database snapshot is newer than object copy | Recovery point is rejected unless all referenced versions are present |
| Encryption key unavailable | Recovery procedure reports failure; key escrow/recovery policy is tested |
| Standby machine has a different release | Compatibility rules are checked before data migration |
| Original machine reconnects after restore | Explicit authority decision prevents conflicting writes |

The acceptance test is not simply “the backup job completed.” It is **“an independent standby machine can reconstruct and operate the customer's required services using only the verified backup set and authorized key material.”**

## 18.14 First implementation milestone

We should start smaller than the full platform:

**Prototype A — Local integrity.** Run RustFS and a redb test database; store a file and metadata reference; verify fetch, rename, delete, restart and injected-crash behavior.

**Prototype B — Consistent checkpoint.** Snapshot redb through a validated mechanism; inventory referenced objects; create a recovery manifest; restore the whole dataset into an empty test environment.

**Prototype C — Remote backup.** Encrypt and upload the checkpoint to an independently administered EU storage endpoint; disconnect the original appliance; verify restore on a separate machine.

**Prototype D — Operational readiness.** Measure backup duration, restore duration, storage consumption and loss of recent changes. Produce customer-facing RPO/RTO figures from observed tests rather than assumptions.

Cloud Hypervisor and Infrastructure as Code make the recovery host reproducible. **RustFS makes the data portable.** The backup controller makes the two meet at a known consistent recovery point.

## 18.15 Decision and boundaries

For RustCloud's standard product, the preferred direction is:

- **Local-first and single-writer** production.
- **RustFS** for business objects and recovery-object storage.
- **redb** for RustCloud-owned local metadata and selected application state, subject to schema, crash-recovery, backup, and workload tests.
- **No forced replacement of third-party SQL databases.** Applications with their own persistence requirements are integrated via APIs.
- **A small Rust backup controller** for consistent manifests, verification, encryption, and restore.
- **No mandatory database cluster, quorum witness, or continuously running DR VM.**
- **Optional, affordable offsite backup and standby restoration** rather than an unproven ten-second failover promise.

This is a selected design direction, not a claim that the complete product has passed recovery testing. RustFS and redb versions, licensing, resource requirements, crash consistency, and failure behavior must be assessed before production approval.

> **The most valuable disaster-recovery feature is not complicated failover. It is a backup that can be trusted, understood, and restored.**

---

## Sources and further reading

- RustFS project: https://github.com/rustfs/rustfs
- RustFS replication overview: https://rustfs.com/product/replication/
- RustFS site replication documentation: https://github.com/rustfs/docs.rustfs.com/blob/main/content/en/operations/high-availability/site-replication.md
- RustFS documentation: https://docs.rustfs.com/en
- redb project, licensing, APIs, and documentation: https://github.com/cberner/redb
- redb documentation: https://www.redb.org/
- Turso acquisition announcement (2 October 2026): https://supabase.com/blog/turso
- Turso project (previous SQL candidate): https://github.com/tursodatabase/turso
- GDPR legal text: https://eur-lex.europa.eu/eli/reg/2016/679/oj

**Attribution:** *RustCloud — The Open Business Cloud*, © 2026 Infochain N.V. and respective credited contributors. Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Changes and third-party material must be attributed according to their respective licenses. This book license does not automatically apply to RustCloud software source code.
