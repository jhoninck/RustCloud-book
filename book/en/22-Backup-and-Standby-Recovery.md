# 22 — Backup and Standby Recovery

*RustCloud: a practical disaster-recovery architecture built around RustFS*

**Infochain N.V. — RustCloud Book**  
**Status:** Architectural proposal; capabilities and recovery objectives must be validated in real deployments  
**Book license:** Creative Commons Attribution–ShareAlike 4.0 International (CC BY-SA 4.0). Software components retain their respective licenses.

> **The principle is simple: keep the business running locally, protect its data elsewhere, and rebuild a replacement system when needed.**
>
> We do not need an expensive permanently running second production environment to deliver useful disaster recovery to small and medium-sized businesses.

## 22.1 Why a Separate Disaster-Recovery Chapter?

Chapter 18 defined the storage boundary: **RustFS** holds business objects; **redb** stores RustCloud-owned transactional metadata where a key–value model is appropriate. Chapter 14 selected Ubuntu Server, Linux KVM and Rust Cloud Hypervisor. Chapter 15 established repeatable infrastructure deployment; Chapter 19 described identity and access management; Chapter 21 added permission-aware local AI.

Disaster recovery connects all of them. A collection of backups is not yet a recovery service. The real deliverable is an **operable RustCloud environment**, restored with consistent identities, files, metadata, keys, configuration and working applications.

A small company might tolerate a few hours of downtime in a major incident. It cannot tolerate discovering that its sole backup was unusable or that the encryption key was stored only on the failed server.

This chapter therefore adopts a **low-complexity, testable design** instead of promising instant failover.

## 22.2 The Architectural Decision: Simple and Stupid

RustCloud deliberately avoids a default design requiring:

- A second, continuously running copy of every customer VM.
- Active–active database clusters or synchronous cross-site database commits.
- A distributed consensus cluster solely to make backup possible.
- A guaranteed ten-second recovery time after site loss.
- A permanent, dedicated hot standby appliance for every SME.
- A dependency on a single public cloud or a particular network equipment vendor.

Those approaches have legitimate applications, but they add hardware, networking, operational staffing, split-brain risks and substantial recurring cost. They must be priced and engineered separately if a customer requires them.

**Default RustCloud offering:** local production, encrypted offsite recovery copies, automated verification and access to a **pooled spare appliance** or compatible replacement hardware.

The phrase *standby recovery* means **capacity and procedures reserved for restoration**, not a second production instance continuously executing customer workloads.

## 22.3 The Simple Picture

```text
                  CUSTOMER PREMISES
  +-----------------------------------------------------+
  | RustCloud Appliance                                 |
  |                                                     |
  |  Apps and clients        Identity / access         |
  |         |                       |                   |
  |    +----v-----------------------v------+            |
  |    | RustCloud services + backup agent |            |
  |    +----------+----------------+-------+            |
  |               |                |                    |
  |         RustFS objects    redb metadata            |
  |               |                |                    |
  |    VM definitions, system configuration, key refs   |
  +---------------+-------------------------------------+
                  |
        Consistent recovery checkpoint
        -> encrypt -> upload -> verify
                  |
           Private authenticated link
                  |
                  v
  +-----------------------------------------------------+
  | INDEPENDENT OFFSITE STORAGE                         |
  |                                                     |
  | Versioned encrypted backup objects                 |
  | Signed checkpoint manifests / integrity records   |
  | Retention and deletion protection                   |
  | Historical restore points                           |
  +----------------------+------------------------------+
                         |
                 Only if recovery is needed
                         v
  +-----------------------------------------------------+
  | POOLED SPARE OR REPLACEMENT APPLIANCE               |
  |                                                     |
  | Provision Ubuntu + KVM + Cloud Hypervisor           |
  | Recover keys and configuration                      |
  | Restore RustFS objects and redb snapshot            |
  | Restore identity and application-specific state     |
  | Validate applications -> authorize cutover          |
  +-----------------------------------------------------+
```

This drawing is intentionally a **logical** design. The offsite target may be a separate RustFS deployment, another tested S3-compatible storage service or a physically independent backup appliance. The network layout and legal data location must be selected per customer.

## 22.4 Why RustFS Is the Key Component

RustFS gives RustCloud a reusable **S3-compatible object-storage interface** for customer files, backed-up objects and recovery archives. The RustFS project documents object versioning, Object Lock, replication, checksums and other S3 capabilities. Actual behavior is **version- and configuration-dependent** and must be tested before a customer relies on it.

The S3 interface also reduces dependency on one storage provider: a recovery format that uses ordinary objects and explicit manifests can be transferred to a compatible service without rewriting the entire application.

We use RustFS in two distinct roles:

1. **Production file storage:** the live objects used by RustCloud applications.
2. **Recovery storage:** protected copies and historical recovery checkpoints, preferably outside the failure domain of the production appliance.

These roles may use the same technology, but they must **not** rely on the same single physical disk, administrative credentials or power supply.

### Replication is not backup

Replication copies changes between stores, but RustFS **site replication is asynchronous** and does not itself configure DNS failover, application recovery or cutover. A source-site write acknowledgment is not evidence that a remote object version arrived, so any recovery-point target must be measured and monitored. Replication can also propagate a mistaken overwrite, compromised object, deletion or supported identity/policy changes between linked sites. Versioning and retention can help recover earlier object states; neither substitutes for an independently controlled backup policy. See the [RustFS site-replication guidance](https://github.com/rustfs/docs.rustfs.com/blob/main/content/en/operations/high-availability/site-replication.md).

A real backup preserves **historical, recoverable, protected checkpoints** and is checked by performing restores. We may use RustFS replication as a transport or additional redundancy layer, but the **backup controller** decides what becomes a trusted restore point and how long it is retained.

For this reason, **RustCloud recovery does not depend on continuous bidirectional site replication**.

## 22.5 What Must Be Backed Up?

Backing up only the file server would leave a damaged business environment. A restorable system requires an explicit inventory:

| Category | Examples | Recovery method |
|---|---|---|
| Business files | Documents, uploads, attachments, versioned objects | RustFS recovery objects and manifests |
| RustCloud metadata | Object references, permissions, workflow state, configuration | Consistent redb backup/export |
| Identity | Local identity directory, policies, recovery accounts, federation configuration | Provider-supported backup/export and documented restore |
| Applications | CRM, calendars, mail, projects, office integrations | Each application's supported consistent backup/export |
| Machine configuration | VM definitions, network policy, service parameters | Versioned Infrastructure as Code and protected configuration |
| Secrets and keys | Backup decryption, app secrets, signing material, certificates | Separate protected key escrow and rotation procedures |
| AI configuration | Model identifiers, prompts, permitted tools, embeddings/index metadata | Config export and reproducible indexes, where possible |
| Audit evidence | Backup results, security-relevant events, restore test reports | Independent retention per policy |

**Critical caveat:** Not every application uses redb. Kanidm, email services and third-party business applications may have their own persistence format and native backup tool. We must not pretend that copying a RustCloud redb file automatically protects every application.

Likewise, an AI search index may be rebuildable from source content, while a fine-tuned model or customer-specific configuration may not be. Each item must be classified before deployment.

## 22.6 Constructing a Consistent Checkpoint

RustFS and redb do **not** participate in one shared ACID transaction. A file upload could finish while its metadata update is still pending; an email service could have its own queue; a VM could still be writing to a disk image. The backup controller has to create a recovery point that represents a coherent application state.

A proposed checkpoint procedure:

1. **Start a checkpoint:** record a unique identifier, start time, application set, schema versions and policy.
2. **Establish consistency:** briefly quiesce affected writers or use application-supported consistent snapshot/export interfaces. Bound the pause and fail rather than blocking indefinitely.
3. **Capture metadata:** create a consistent redb backup using a verified, version-appropriate method; do not casually copy a live database file. Obtain native exports from other stateful services.
4. **Capture referenced objects:** create an immutable list of the relevant RustFS object keys and **version IDs**, hashes/checksums and required dependencies. Make sure a referenced version cannot disappear before the checkpoint is protected.
5. **Protect configuration and identity:** export required deployment inputs, identity-provider state and secret references. Store actual recovery keys separately.
6. **Write a manifest:** include checkpoint ID, timestamps, software/schema versions, all object and database references, hashes, encryption metadata, and backup policy.
7. **Upload and verify:** encrypt recovery material before it leaves the trusted customer environment where required, upload it to independent storage, then validate object existence, lengths and integrity.
8. **Commit the checkpoint:** mark it *recoverable* only after every mandatory component is verified. Record incomplete runs as failures, not successful backups.
9. **Resume normal operations:** remove quiescence promptly and publish the next backup status.

An interrupted run must leave the preceding good checkpoint intact. A manifest is a **commit record**, not merely a list of files we hope have arrived.

Application-level journals or a backup-specific change log may be required to support useful recovery point objectives without long application pauses. That is a planned engineering task, not a feature redb or RustFS provides automatically.

## 22.7 Security: Assume the Production Appliance Can Be Compromised

An attacker who gains control of a production server may try to delete or encrypt both its active files and its backups. The recovery system therefore needs a separate trust boundary.

Minimum safeguards:

- **Encrypt backups** in transit and at rest; use customer-appropriate key control and supported cryptography.
- Keep recovery credentials separate from routine application credentials; use least-privilege write identities.
- Prevent ordinary production credentials from deleting historical protected recovery points.
- Enable and test retention/versioning or immutable storage mechanisms where supported.
- Use distinct administrative roles and multifactor authentication for backup management.
- Store decryption recovery material in a separately protected location; rehearse recovery when the original appliance is gone.
- Sign or otherwise authenticate recovery manifests and verify hashes before restore.
- Protect backup endpoints with authenticated private connectivity, network policy and audit logging.
- Maintain a documented response when an identity provider, administrator account or signing key is compromised.

**Object Lock is not magic:** its effectiveness depends on mode, retention period, permissions, time synchronization and correct configuration. RustCloud must demonstrate that an attacker holding the normal production backup credential cannot erase the relevant protected restore points.

## 22.8 Recovery Point and Recovery Time: Promises We Can Keep

Two measures must be distinguished:

- **RPO — Recovery Point Objective:** the maximum acceptable age of data after a failure.
- **RTO — Recovery Time Objective:** the target time to restore a useful service following the declared incident.

For example, an RPO of four hours means a customer accepts the potential loss of up to four hours of changes. It says nothing about how quickly the replacement appliance boots. An RTO of one working day means recovery is expected within that defined interval **under the agreed assumptions**, including hardware availability and data-transfer capacity.

RustCloud must not claim universal values before measuring customer datasets, backup intervals, bandwidth, VM provisioning, identity recovery and application verification.

The contract should distinguish **target**, **measured performance** and **guaranteed service level**, and specify whether the clock starts at detection, acknowledgement or formal declaration of a disaster. Small incidents may recover locally far more quickly than a destroyed-site incident.

## 22.9 A Pooled Standby Appliance, Not a Hot Replica

Infochain N.V. can operate a pool of compatible RustCloud replacement appliances. They are **not assigned to continuously execute a copy of every customer's production workload**.

A practical workflow is:

1. Customer or monitoring declares a significant incident.
2. Support confirms scope, last good checkpoint and viable destination.
3. A compatible spare is reserved or a new appliance is prepared.
4. Infrastructure as Code provisions the operating system, networking, hypervisor and approved application images.
5. Authorized personnel restore keys, identity, metadata and RustFS objects.
6. Applications are validated against a recovery checklist.
7. The customer approves service cutover and the network endpoints are updated.

A **remote temporary VM restore** can be an optional service when a vetted host, adequate capacity, safe network connectivity and customer data-processing arrangements exist. It should not be marketed as always available by default.

The replacement must be compatible with model requirements, encryption methods, VM images, CPU/GPU features and application licenses. Especially for local AI, a smaller replacement machine may restore basic productivity services before full GPU inference capacity is available.

## 22.10 Recovery Steps After a Complete Appliance Failure

The operator should be able to follow a printed or independently hosted runbook without the original appliance, its password manager or its local documentation.

### Phase A — Contain and select

- Isolate compromised systems; preserve evidence where necessary.
- Determine whether the incident is hardware loss, ransomware, accidental deletion or a network outage.
- Select the most recent **known-good, verified** checkpoint, not automatically the newest copy.
- Confirm recovery authorization, customer identity and incident record.

### Phase B — Build the replacement

- Provision known-good Ubuntu, KVM and Cloud Hypervisor versions through reviewed Infrastructure as Code.
- Apply base host firewall and management network rules before reconnecting customer workloads.
- Establish the protected connection to the independent backup location.
- Recover the required decryption material through the separate key recovery process.

### Phase C — Recover state

- Verify the signed checkpoint manifest and all required object hashes.
- Restore RustFS content and the matching redb metadata state.
- Restore identity-provider state and other application databases using supported procedures.
- Restore application secrets, certificates and configuration with appropriate rotation when compromise is suspected.
- Rebuild disposable caches and AI indexes if this is safer or faster than restoring them.

### Phase D — Verify before cutover

- Authenticate a test user through the chosen identity provider.
- Verify permissions: an unauthorized account must **not** gain access to restored files.
- Read representative files and earlier file versions; test uploads and edits.
- Test mail/calendar, application state, document collaboration and critical integrations as applicable.
- Run an agreed sample of AI requests and verify they remain permission-aware.
- Validate logs, monitoring, scheduled backups and the ability to create a **new** post-restore checkpoint.
- Obtain customer sign-off before public endpoint/DNS/VPN cutover.

### Phase E — Resume protection

Once the recovered environment is productive, establish a new backup baseline. Do not silently resume replication from a compromised former production site. Record actual RPO, RTO, data loss, issues and follow-up improvements.

## 22.11 Network Independence: With or Without UniFi

Chapters 16 and 17 document two network approaches. Disaster recovery should work with **either**:

- A managed UniFi installation can simplify coordinated policies and remote access.
- A customer-owned ISP/business router can remain in place while RustCloud manages its own Ubuntu host firewall and secure tunnel.

A replacement appliance should not assume the same internal IP, public IP, NAT policy or VLAN arrangement. Connection details must be validated as part of the restore, and management interfaces must never be directly exposed to the internet.

Remote access, dynamic DNS and certificate re-issuance are operational tasks with real dependencies; they must appear in the runbook rather than being hidden behind the phrase “automatic failover.”

## 22.12 Offsite Location, GDPR and the Business Contract

An independent backup location is useful only if it is legally and operationally appropriate.

RustCloud should document:

- Where customer and backup data physically reside, including copies and sub-processors.
- Who acts as controller and processor, and what contracts and access controls apply.
- How long backups are retained and how deletion requests interact with legitimate retention duties.
- Which people can initiate recovery and which can access recovered material.
- Encryption/key ownership, incident notification and evidence collection arrangements.
- Whether temporary remote restoration moves personal data to a new processing location.

GDPR does not mean “nothing may ever leave the customer building.” It requires lawful, transparent and appropriately protected processing. RustCloud's **local-first** position minimizes unnecessary cloud dependencies while leaving customers informed choices.

For government and regulated customers, apply applicable procurement, NIS2 and sector-specific controls; do not advertise blanket “GDPR-proof” or “NIS2-certified” status without evidence.

## 22.13 Backup Policies and Retention

Retention must be a **policy**, not a hard-coded universal schedule. A candidate small-business policy might combine:

- Frequent recoverable checkpoints for operational accidents.
- Daily retained restore points over a practical short window.
- Weekly/monthly historical copies subject to customer policy, storage cost and legal obligations.
- Protected, delayed deletion and independent alerts for sudden backup size or change-rate anomalies.

The figures are **examples for planning**, not current RustCloud product guarantees. Retention and costs must be calculated from actual data size, change rate, compression effectiveness, storage pricing and restore bandwidth.

Backup success metrics should include last verified checkpoint age, offsite completion lag, failed attempts, immutable-copy status, integrity warnings, key-recovery readiness and most recent successful test restoration.

## 22.14 Monitoring Must Lead to Action

RustCloud's management view should distinguish:

| Signal | Meaning | Required action |
|---|---|---|
| Backup uploaded | Bytes reached target | Continue validation; do not mark recovered yet |
| Checkpoint verified | All required components and hashes passed | Publish recoverable checkpoint |
| Backup overdue | Latest trusted checkpoint exceeds policy | Alert customer/support and investigate |
| Storage capacity low | Future checkpoints at risk | Increase capacity or adjust agreed policy |
| Key recovery untested | Data may be unreadable after appliance loss | Schedule independent key-recovery drill |
| Restore test failed | Recovery promise is not demonstrated | Escalate as a service defect |

Alerts should never expose customer document content, credentials, decryption keys or unredacted personal data.

## 22.15 Practical Failure Tests — Mandatory Before Selling the Service

The following scenarios form the minimum acceptance suite for the first implementation:

1. **Dead production disk:** rebuild on clean hardware from offsite material.
2. **Power failure during redb commit:** demonstrate a coherent previously committed checkpoint and successful application restore.
3. **Interrupted backup upload:** ensure the incomplete checkpoint is never marked recoverable; preserve the prior one.
4. **Accidental deletion:** recover a file and its metadata from an earlier checkpoint.
5. **Ransomware simulation:** prove the production backup credential cannot destroy protected historical copies.
6. **RustFS replication of a bad delete:** recover a pre-deletion version from independent backup retention.
7. **Lost appliance and local credentials:** recover using separately held authorization, keys and runbook.
8. **Wrong user permissions:** ensure restored authorization boundaries prevent cross-user and cross-tenant access.
9. **Unavailable identity service:** restore administrator break-glass access safely and recover the identity system.
10. **Offsite link outage:** detect overdue protection and catch up without corrupting history.
11. **Replacement hardware differs:** prove the minimum set of business services can recover or document compatibility limits.
12. **Full exercise:** measure time and data loss, prove normal backup resumes, and obtain written acceptance.

A customer's **first restore must never be during its first real disaster**.

## 22.16 Recovery Economics

The economically important distinction is between the cost of **data protection** and the cost of **always-available duplicate compute**.

A simple default service has identifiable components: offsite encrypted object capacity, transfer and retrieval charges, backup operations, monitoring, periodic recovery tests, staff availability and the amortized cost of a **shared spare inventory**.

The price of an optional fully dedicated hot site should not be quietly loaded into every SME subscription. Customers needing stringent uptime can purchase a separate architecture after realistic cost, network and operational analysis.

Do not assume that optional ThreeFold capacity can supply native RustFS/Cloud Hypervisor recovery hosting or farming rewards without verifying its current technical and contractual compatibility. It is an **option to investigate**, not a dependency of the reference design.

## 22.17 Implementation Stages

**Stage 1 — Prove restore, not replication.** Back up a small RustFS/redb workload to separate storage. Destroy the test appliance state, then recover files, metadata and permissions on a fresh machine.

**Stage 2 — Add application consistency.** Integrate identity-provider exports, mail and other stateful modules. Add complete manifests, version pinning, key escrow and a reliable consistency boundary.

**Stage 3 — Protect against malicious deletion.** Introduce retention, isolated credentials, auditing and tested immutability.

**Stage 4 — Reproducible standby restoration.** Use Chapter 15 Infrastructure as Code to prepare pooled spares with predictable software versions and networking.

**Stage 5 — Productize the evidence.** Automate drills, publish meaningful backup status, define measured service targets and review support economics.

The implementation is intentionally incremental: every stage must produce a **demonstrably recoverable** system before more complexity is introduced.

## 22.18 Architectural Decision Record

| Decision | RustCloud position |
|---|---|
| Main recovery foundation | RustFS / S3-compatible versioned objects |
| Core RustCloud metadata | redb, captured at an application-consistent recovery point |
| Application-specific state | Native supported backup and restore, not assumed to be redb |
| Offsite protection | Encrypted, verified and independently controlled checkpoints |
| Replica versus backup | Replication optional; historical backup mandatory |
| Replacement compute | Pooled standby appliance or compatible new hardware |
| Continuous second production VM | Not part of default SME offering |
| Instant failover | Not promised; separate engineered premium service if required |
| Restoration procedure | Reproducible IaC + documented, tested runbook |
| Security | Zero Trust, least privilege, retention, recovery-key separation |
| Success criterion | Verified, customer-usable restore within a measured agreement |

## 22.19 Conclusion

RustCloud's strength is not an elaborate failover diagram. It is the ability to say:

> **Your business runs on your appliance. Your recoverable data is protected elsewhere. If the appliance disappears, we can rebuild your workplace from a known-good checkpoint.**

RustFS provides the object-storage foundation. redb provides suitable transactional metadata. The backup controller makes the pieces consistent; Infrastructure as Code rebuilds the machine; and a pooled standby strategy avoids the cost of permanently duplicating every customer's computing hardware.

**Keep production local. Keep recovery independent. Test the restore. Keep it simple.**

---

## References and Further Reading

The sources below document technologies and standards. Their availability does **not** mean the complete RustCloud workflow has already been implemented or certified.

1. RustFS project and documented feature list — https://github.com/rustfs/rustfs
2. RustFS S3 administration and supported operations — https://docs.rustfs.com/en/administration/protocols/s3
3. RustFS replication overview — https://rustfs.com/product/replication/
4. RustFS versioning documentation — https://github.com/rustfs/docs.rustfs.com/blob/main/content/en/administration/data/object/versioning.md
5. redb documentation — https://docs.rs/redb/latest/redb/
6. redb transaction durability documentation — https://docs.rs/redb/latest/redb/enum.Durability.html
7. Cloud Hypervisor snapshot/restore — https://github.com/cloud-hypervisor/cloud-hypervisor/blob/main/docs/snapshot_restore.md
8. Cloud Hypervisor main repository — https://github.com/cloud-hypervisor/cloud-hypervisor
9. European Data Protection Board — https://www.edpb.europa.eu/
10. European Union NIS2 Directive, Directive (EU) 2022/2555 — https://eur-lex.europa.eu/eli/dir/2022/2555/oj

**Related chapters:** [14 — Ubuntu, KVM and Cloud Hypervisor](14-Ubuntu-KVM-and-Cloud-Hypervisor.md) · [15 — Infrastructure as Code](15-Infrastructure-as-Code.md) · [16 — Networking with UniFi](16-Integrated-Security-and-Networking-with-UniFi.md) · [17 — Networking without UniFi](17-Integrated-Security-and-Networking-without-UniFi.md) · [18 — Storage and Database Architecture](18-Storage-and-Database-Architecture.md) · [19 — Identity and Access Management](19-Identity-and-Access-Management.md) · [21 — Local AI Architecture](21-Local-AI-Architecture.md)

---

© 2026 **Infochain N.V.**  
This book chapter is licensed under **Creative Commons Attribution–ShareAlike 4.0 International (CC BY-SA 4.0)**. Component trademarks and software licenses remain the property of their respective owners.
