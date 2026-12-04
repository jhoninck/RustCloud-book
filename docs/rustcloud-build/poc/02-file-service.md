# RustCloud POC 02 — Integrated File Service and Collaboration

**Status:** specified, not yet executed.  
**Target:** Ubuntu 26.04.1 LTS on AMD Ryzen AI Max+ 395, 128 GB unified RAM, 4 TB NVMe.  
**Candidates:** [OxiCloud](https://github.com/AtalayaLabs/OxiCloud) (Rust-first) and [OpenCloud](https://github.com/opencloud-eu/opencloud) (NATS/OIDC integration reference).  
**Feature benchmarks:** [Nextcloud Files](https://docs.nextcloud.com/server/stable/user_manual/en/files/index.html) and [ownCloud Infinite Scale](https://doc.owncloud.com/ocis/8.2/admin/architecture/architecture.html).  
**Architectural references:** `book/en/09-Architecture-layers.md`, `10-Learning-from-other-products.md`, `11-re-usable-RUST-components.md`, `18-Storage-and-Database-Architecture.md`, `19-Identity-and-Access-Management.md`, `20-Application-Architecture.md`, `x003-appendix.md`.

## 1. User need and benchmark

RustCloud requires a familiar local-first file service: browse folders, upload/download, restricted shares, revisions, restore, search, clients and usable office integration. **This capability is mandatory; the implementation choice is open.** Nextcloud and ownCloud/OpenCloud are the *feature reference points*, not an instruction to copy their internal database or deployment design.

First prove one small journey: **user A signs in, uploads a file, grants user B read access, uploads a second version, restores an earlier version, then revokes B's access**. Verify that B can no longer retrieve the file. Repeat across restart and recovery. Later gates cover desktop/mobile sync, previews, office editing and conflicts.

## 2. Architecture and data boundaries

- **Identity:** login through a supported OIDC provider; evaluate Kanidm interoperability without assuming the candidate has a tested Kanidm recipe. OIDC authentication is not file authorization. Verify tenant, object and share permissions on every fetch.
- **Metadata:** redb remains preferred for suitable RustCloud-owned services; PostgreSQL is an accepted tactical choice. OxiCloud may retain its PostgreSQL database; OpenCloud may retain its own supported persistence. **Never share private database tables across bounded contexts**.
- **Bytes:** upload/download through the owning file service's authenticated API or explicitly authorized storage interface. RustFS is a separate RustCloud object-storage candidate, **not an assumed drop-in backend for either product**.
- **NATS:** publish **only an opaque file ID, version ID, scoped identifiers and limited metadata** in a governed integration-event envelope, never bytes, credentials, content excerpts or public download URLs. Consumers reauthorize at the file service before retrieving anything.
- **Reliability:** if vendor storage and RustCloud's outbox cannot share a transaction, use an observable change feed or tested reconciliation. Handle duplicates, missing events and crashes before claiming delivery correctness.

## 3. Reproduce each upstream system without modification

Use separate work directories, domains, ports, test databases and secrets. Pin commits/release tags or immutable container digests and capture exact Compose/config files. **Do not start by forcing either system onto redb or RustFS.**

### Candidate A — OxiCloud

The upstream README documents Docker Compose, PostgreSQL, OIDC configuration and WOPI. Review the current [quick start](https://github.com/AtalayaLabs/OxiCloud/blob/main/README.md), [Compose file](https://github.com/AtalayaLabs/OxiCloud/blob/main/docker-compose.yml), [WOPI instructions](https://github.com/AtalayaLabs/OxiCloud/blob/main/docs/config/wopi.md) and [storage consistency notes](https://github.com/AtalayaLabs/OxiCloud/blob/main/docs/architecture/file-system-safety.md).

```bash
mkdir -p ~/rustcloud-pocs
cd ~/rustcloud-pocs
git clone https://github.com/AtalayaLabs/OxiCloud.git
cd OxiCloud
git rev-parse HEAD
cp example.env .env
# Review and replace all default secrets and exposed bind addresses.
# Read the pinned README and compose configuration before executing:
docker compose config
```

Do **not** expose the default development environment outside the test network. After configuring the documented prerequisites and secrets, start it using the *pinned upstream instructions*. Validate file behavior with its supported API before adding any NATS adapter.

### Candidate B — OpenCloud

Use its [server repository](https://github.com/opencloud-eu/opencloud), [Compose examples](https://github.com/opencloud-eu/opencloud-compose), [OIDC/Keycloak instructions](https://github.com/opencloud-eu/docs/blob/main/docs/admin/configuration/authentication-and-user-management/keycloak.md) and [external-IdP guidance](https://github.com/opencloud-eu/docs/blob/main/docs/admin/configuration/authentication-and-user-management/external-idp.md). Existing internal NATS services do **not** prove that their events satisfy RustCloud's file-reference contract.

```bash
cd ~/rustcloud-pocs
git clone https://github.com/opencloud-eu/opencloud-compose.git
cd opencloud-compose
git rev-parse HEAD
# Inspect the pinned README, example environment, TLS and identity recipes.
# Select the upstream-supported OIDC Compose profile, then review the configuration.
```

OpenCloud may also require external IdP and directory configuration; record which deployment mode is actually tested. Do not treat successful server boot as OIDC/tenant interoperability.

## 4. Functional gates — same test data, both candidates

| Gate | Scenario | Evidence and evaluation |
| --- | --- | --- |
| F01 — Reproducible deployment | Boot unchanged pinned version with supported storage | SHA/digest, config with secrets removed, version, healthy services |
| F02 — OIDC and authorization | Two users, restricted share, revoked share, invalid token, separate tenant | Auth/authz behavior and deny results; distinguish demo login from Kanidm integration |
| F03 — File lifecycle | Upload 1 GiB synthetic file; checksum download; update, version history and restore | Hash equality, timings, version IDs, logs |
| F04 — Clients | Access from browser and at least one desktop or mobile device | Supported client/version, sync and offline-conflict observations |
| F05 — Search and office | Search metadata/text; preview and edit an office document if supported | Feature result; mark unavailable features **FAIL/GAP**, not assumed |
| F06 — NATS contract | Publish a version-reference event via narrow external adapter; worker fetches through authorized API | Sanitized CloudEvents envelope, subject, authorization checks; zero bytes/credentials in NATS |
| F07 — Failure safety | Restart during upload, repeat event, lose publisher ack, remove worker permission | Recovery, reconciliation, idempotency, orphan detection |
| F08 — Disaster recovery | Restore database plus file objects from an independently protected backup | Consistent restored state and measured RPO/RTO, not mere replication |
| F09 — Maintainability | Review license notices, upgrade paths, resource usage and replacement interface | Dependency inventory, change footprint, resource measurements |

A successful **native upstream NATS integration** only counts for F06 after its event schema and authorization model have been explicitly mapped to RustCloud's versioned contract. Never publish a pre-signed download URL or bearer capability in a message.

## 5. Minimal reference-only integration experiment

Use an adapter *outside the candidate's internal storage implementation*:

1. Obtain a committed file-version change from a supported webhook/event feed or a tested incremental reconciliation cursor.
2. Record an immutable local integration event and publish via a separate RustCloud JetStream stream (subject and stream policy must be explicitly configured, not inferred from the vendor's internal NATS).
3. Publish only opaque tenant/file/version identifiers, event ID, producer and schema version in the existing **CloudEvents 1.0** convention; preserve the book's extension names such as `tenantid`, `correlationid`, `causationid` and `schemaversion` where applicable.
4. Consume at least once with a stable event identity. Recheck document and tenant authorization at the owning API and fetch bytes over a separate authenticated channel.
5. Revoke the consumer's permission and verify access is denied even when the consumer retains a previously received reference.
6. Simulate duplicate delivery and a lost acknowledgment; verify no duplicate business effects and successful reconciliation after interruption.

**Important:** This is a specification of tests, not evidence that either project already provides the necessary change feed or adapter. Failure to obtain a reliable event source is a real selection gap.

## 6. Comparison and decision record

| Criterion | OxiCloud | OpenCloud |
| --- | --- | --- |
| Upstream server language | Rust | Go |
| Native persistence | PostgreSQL upstream | Upstream-supported service/storage design |
| OIDC documentation | Documented; Kanidm test pending | Documented; Kanidm test pending |
| NATS presence | External RustCloud adapter to develop/test | Internal NATS documented; boundary adapter to develop/test |
| Nextcloud/ownCloud file journey | NOT RUN | NOT RUN |
| Reference-only NATS + denied fetch | NOT RUN | NOT RUN |
| Mobile/desktop and WOPI | NOT RUN | NOT RUN |
| Independent backup and recovery | NOT RUN | NOT RUN |
| License and upgrade cost | NOT REVIEWED | NOT REVIEWED |
| **Decision** | **Undecided** | **Undecided** |

Select a product only after F01–F03, F06–F08 and security requirements are demonstrated and the remaining feature gaps and technical debt are recorded under Appendix X003. Both candidates may be rejected or assigned different bounded roles. The goal is a sustainable integrated file service, **not mandatory Rust uniformity**.
