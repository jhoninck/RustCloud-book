# 23 — Monitoring and Fleet Management

*RustCloud: local autonomy, informed support, and safe operation at scale*

**Infochain N.V.**  
**Status:** Architectural proposal — components and operational targets require validation  
**Book licence:** Creative Commons Attribution–ShareAlike 4.0 International (CC BY-SA 4.0)

## 23.1 Why a fleet-management chapter?

A single RustCloud appliance can be operated manually. A fleet of hundreds of appliances, installed at different small and medium-sized businesses, cannot. Infochain needs to know when an SSD is failing, a backup is stale, a service is unavailable, or a security update is overdue. At the same time, a customer buying a **local-first, private business cloud** must not discover that its server is silently controlled by a distant vendor.

The challenge is therefore not to build a traditional cloud control plane. It is to provide professional support **without making the cloud indispensable**.

> **The customer owns day-to-day operations and data. Infochain may observe a minimal, authorized service-health view and offer carefully controlled assistance.**

RustCloud must keep working when Infochain's fleet service, the Internet connection, or an external monitoring provider is unavailable. The application and security decisions made locally must not require a heartbeat acknowledgement from Infochain.

This chapter continues the architecture developed in Chapters 14–22: Ubuntu Server, Linux KVM and Rust Cloud Hypervisor; infrastructure as code; RustFS object storage; redb metadata; open-standard identity; the integrated application platform and local AI; and encrypted, independently recoverable offsite backups.

## 23.2 Two control planes, not one

The **local management plane** is authoritative. The **optional fleet support plane** is deliberately subordinate.

| Responsibility | Local RustCloud management plane | Optional Infochain fleet plane |
|---|---|---|
| Start, stop and inspect local services | Authoritative | Status summary; exceptional approved action |
| User accounts and permissions | Authoritative | No routine access to customer identities or roles |
| Files, email, business databases and AI content | Stored and processed locally | Not collected by default |
| Host, VM and application health | Detailed metrics and diagnostic logs | Limited aggregated health indicators |
| Backup configuration and keys | Controlled under customer-approved policy | Backup freshness and verification status; not plaintext keys |
| Software update policy | Locally enforced | Signed release availability and rollout orchestration |
| Remote support | Explicitly authorized and audited | Time-limited assistance only |
| Internet or fleet-service outage | Applications keep functioning | Status becomes *unknown*, not *failed* |

A device being offline does not by itself prove it is unhealthy. Equally, a device reporting *healthy* does not mean that its backups are restorable. The fleet dashboard must use honest terminology.

## 23.3 High-level topology

```text
                  CUSTOMER SITE — AUTONOMOUS
  ┌─────────────────────────────────────────────────────────┐
  │ RustCloud appliance                                     │
  │                                                         │
  │  Apps ──┐                                               │
  │  AI ────┼──> Rust telemetry + management agent           │
  │  RustFS ┤      │                                        │
  │  redb ──┤      ├──> Local monitoring / alerts / audit   │
  │  VMs ───┤      │                                        │
  │  Host ──┘      └──> Customer-approved support channel   │
  │                       (outbound, encrypted, minimal)    │
  └──────────────────────────┬──────────────────────────────┘
                             │
                  Optional Internet connection
                             │
  ┌──────────────────────────▼──────────────────────────────┐
  │ INFOCHAIN FLEET SUPPORT                                 │
  │ Inventory • Health summaries • Backup status • Alerts   │
  │ Signed releases • Support tickets • Audit evidence      │
  │ No default content collection or persistent root shell  │
  └─────────────────────────────────────────────────────────┘
```

The transport is initiated outbound by the customer appliance over an authenticated encrypted channel. This reduces the need for exposed inbound management ports. A tunnel, however, must never be treated as an authorization decision: device authentication, operator authorization, customer approval and audit remain separate controls.

## 23.4 The RustCloud management agent

A small, long-running **Rust management agent** is the proposed entry point for monitoring and fleet integration. It is installed and managed through the same reproducible deployment mechanism described in Chapter 15.

Its tasks include:

1. Collect operating-system and hardware health indicators.
2. Collect application and VM status from approved local interfaces.
3. Read backup *verification outcomes* from the backup controller.
4. Provide a locally available customer dashboard and alert events.
5. Export only the categories of data enabled in the customer's support agreement.
6. Verify signed update manifests and request authorized local deployment.
7. Record administrative actions in a tamper-evident audit trail.
8. Continue normal local work when disconnected.

The agent is **not** to run as unrestricted root when that can be avoided. Privileged actions should be delegated to small, narrowly permissioned local services with allow-listed operations. The Cloud Hypervisor management API must remain on a protected local socket or private management interface; it is not a public fleet API.

The first release should favor basic, inspectable mechanisms over a large agent framework. Each additional dependency has an update, attack-surface and recovery cost.

## 23.5 What to monitor — and what not to collect

### Appliance and hardware

- CPU load and temperature where sensors are supported.
- Available RAM, swap pressure, disk capacity and disk I/O latency.
- Storage health and remaining endurance where the drive exposes useful measurements.
- Host restarts, kernel errors, filesystem errors and time synchronization.
- GPU load, temperature and memory pressure for local AI when supported.
- Network availability and health of required local interfaces.

A sensor being unsupported must be displayed as *not available*, not as a fabricated zero or a green tick.

### Virtualization and core infrastructure

- Cloud Hypervisor process and VM lifecycle health.
- Guest responsiveness using explicitly configured guest health probes.
- RustFS service availability, free capacity, object-integrity test results and replication/backup status.
- redb application-level checks, integrity checks where available, and success of application-consistent recovery checkpoints.
- Identity-provider availability and authentication-service errors, without exporting credentials or identity event details by default.
- Local firewall and VPN service health, plus expiration of certificates and relevant cryptographic keys.

### Business applications and local AI

- Service health for files, office applications, email, calendar, chat and video meetings.
- Queue backlogs and failed background jobs.
- API latency and error rates, aggregated without exposing payloads.
- AI service availability, inference errors, model version, resource saturation and queue length.
- AI-permission-gate failures as local security signals, without exporting prompts or document excerpts.

### Explicitly excluded from default fleet collection

No file contents, document titles, emails, chat messages, meeting transcripts, AI prompts, embeddings, customer names, employee browsing activity, passwords, private keys or unrestricted log streams. Support diagnostics may sometimes require a narrowly scoped exception, but that must involve customer consent, purpose limitation, redaction and a documented retention period.

Even metrics can disclose commercially sensitive patterns. For example, application usage and office opening hours can be inferred from high-resolution activity data. The fleet service should receive coarse, purpose-limited indicators rather than unnecessarily detailed telemetry.

## 23.6 Standards and reuse: build less software

RustCloud is Rust-first, not committed to rewriting every mature observability component. **OpenTelemetry** provides a vendor-neutral model for metrics, traces and logs; the Rust implementation supports application instrumentation and export. The familiar Rust `tracing` ecosystem can be used to structure events and correlate them with requests.

For host monitoring, **Prometheus-style metrics** and exporters are mature integration points. **Alertmanager** illustrates grouping, inhibition, routing and deduplication of alerts. **Grafana Alloy** and the upstream OpenTelemetry Collector are possible collection layers, though their operational complexity and implementation languages may make them more appropriate as optional adapters rather than mandatory components of every customer appliance.

| Capability | Candidate | Decision |
|---|---|---|
| Rust instrumentation | `tracing` + OpenTelemetry Rust | Preferred interface; version and stability testing required |
| Host metrics | Rust collection or compatible exporter | Evaluate footprint and maintenance |
| Metric interchange | OpenTelemetry / Prometheus formats | Favor open standards |
| Local visualization | Small RustCloud dashboard | MVP candidate |
| Central visualization | Open-source backend if justified | Optional; avoid mandatory SaaS |
| Alert routing | Rust implementation or proven integration | Prefer smallest reliable solution |
| Distributed tracing | OpenTelemetry | Enable selectively, with cost and privacy controls |

This is not a decision to install Prometheus, Grafana, Loki, Tempo and multiple collectors at every small business. A few useful measurements and reliable alerts may be all that a small appliance needs.

## 23.7 Alerts that lead to action

A monitoring system is useful only when an alert has an owner and a response procedure. RustCloud should distinguish:

| Severity | Example | Appropriate behavior |
|---|---|---|
| Informational | New release available | Display in local dashboard and optional fleet portal |
| Warning | Backup running late; disk nearing threshold | Notify customer and support according to contract |
| Critical | Backup verification failed; storage about to fill | Escalate promptly; offer remediation |
| Security | Repeated prohibited access; certificate near expiration | Log, alert authorized staff; follow incident process |
| Unknown | Appliance not reporting | Indicate loss of visibility, not confirmed outage |

The system must minimize alert fatigue through suppression windows, deduplication, maintenance modes and dependency-aware checks. Alerts should carry an explanation, likely cause, impact and documented recovery playbook. Avoid arbitrary service-level promises: thresholds and notification windows must be negotiated, tested and reflected in the service agreement.

## 23.8 Backup monitoring is a first-class feature

Chapter 22 established **RustFS-backed encrypted backups and pooled standby recovery**, instead of active-active servers and ten-second failover promises. Consequently, the most important fleet indicators are not merely “backup job completed” but:

- Time of the last application-consistent recovery checkpoint.
- Whether the redb checkpoint and relevant RustFS object versions form one recoverable generation.
- Whether the recovery manifest, checksums and required encryption-key metadata are valid.
- Whether the offsite recovery destination is reachable and has sufficient capacity.
- Whether retention and immutability protections are working as designed.
- Date and outcome of the last **actual restore test**.
- Estimated recovery data volume and the availability of a compatible replacement appliance.

A green *job success* icon must not be presented as proof of disaster recovery. Replication copies changes, including bad changes; recovery requires retained, independently usable restore points. The encryption keys and administrative credentials required for restoration must themselves be recoverable through a separately protected procedure.

## 23.9 Secure remote support and Zero Trust

Local-first does not mean technicians must always travel to the customer. It means **remote administration is a permissioned exception**, not an invisible standing privilege.

A support session should follow this sequence:

1. The customer requests or explicitly approves a support operation.
2. The support engineer authenticates with strong MFA and a role appropriate to the task.
3. The appliance checks policy and establishes a short-lived, authenticated, encrypted path.
4. Access is limited to the approved scope, machine and period.
5. Commands, approvals, configuration changes and outcomes are logged locally.
6. Access is automatically revoked at expiry or customer cancellation.

Break-glass access for severe emergencies needs a separately documented, highly restricted policy; it must not quietly bypass the customer’s authorization. A support agreement may enable proactive intervention for predefined safety operations, but the customer must understand and control that delegation. This **Delegated Authority** is scoped by customer, named support actor or service, device, permitted operation and expiry, with auditable revocation and no implied access to business files. The deterministic Rust management agent is not, merely by its name, an AI Agent; a model-driven proposal must still pass the same trusted execution and customer-approval rules (Chapter 09).

**Never expose unrestricted SSH, the Cloud Hypervisor API, a database port or a general-purpose remote desktop to the public Internet as the ordinary fleet-management design.** A WireGuard-based path is an option, but tunnel admission alone does not grant administrator permissions.

## 23.10 Updates and fleet-wide release management

Infochain needs to deliver improvements and security patches across installations, including optional modules from the RustCloud Improvement Marketplace. Fleet scale makes uncontrolled manual patching impossible, but centrally forcing updates also threatens local autonomy.

A proposed release workflow is:

```text
Source and review
   → automated tests and security checks
   → independent acceptance tests where required
   → signed, versioned release artifact
   → pilot/canary group
   → staged rollout according to local policy
   → health validation
   → rollback or recovery if a regression is detected
```

A release should declare compatibility requirements, database migration behavior, estimated downtime, security implications and a tested recovery path. Not every migration is reversible; when rollback is not safe, restoring a verified checkpoint may be the only supported recovery operation. This must be explicit **before** installation.

The appliance verifies signatures and compatibility locally, independently of any fleet dashboard. High-risk updates should require local policy approval. Offline appliances must be supported by a documented, authenticated update path. No unsigned arbitrary commands or unreviewed marketplace packages should be accepted as “fleet automation.”

## 23.11 Configuration drift and Infrastructure as Code

Fleet management should detect when an appliance no longer matches its approved configuration without silently rewriting customer decisions.

Examples include a firewall rule added outside the prescribed procedure, an unsupported package version, a disabled backup job or an unexpected network interface. The management agent should compare actual state to a signed or otherwise authenticated desired-state manifest, then report drift.

The customer can authorize remediation; security-critical deviations may trigger an alert and, where explicitly contracted, a limited predefined correction. The goal is reproducibility and a clear audit trail, not remote ownership of every configuration switch.

## 23.12 Identity and tenant boundaries

Chapter 19 described identity federation, OIDC, Zero Trust, the Kanidm candidate and optional AD/Entra ID integration. Fleet management adds a **second** set of permissions: Infochain support staff, partner technicians, customer administrators and automated maintenance actors.

These roles must be separate. A person authorized to see a fleet overview is not thereby authorized to read a customer's files. A partner supporting Customer A must never be able to query Customer B’s management plane. Identity is verified at each boundary; authorization is evaluated for the concrete action and target.

Operational principles:

- Separate customer and operator identity domains, even if they federate through OIDC.
- Apply per-tenant authorization throughout the fleet portal, API and storage.
- Use short-lived credentials and service identity rotation.
- Audit operator actions, including denied actions.
- Require fresh authorization for sensitive operations such as restore, key rotation or support tunnel creation.
- Test cross-tenant access failures automatically.

## 23.13 Privacy, contracts and government customers

Infochain must distinguish acting as a hardware/support supplier from acting as a processor of personal data. When fleet telemetry or remote diagnostics involves personal data, contractual roles, data minimization, purpose limitation, retention and security controls must be documented. GDPR or NIS2 suitability cannot be declared solely because the software is local or written in Rust.

Provide a **telemetry inventory** that customers can inspect: field name, purpose, source, destination, retention, lawful basis or contractual handling, and whether collection is optional. Include the ability to disable optional outbound telemetry without losing ordinary local application functionality. Sensitive government environments may require self-hosted fleet management, strict network separation or entirely offline operation.

Telemetry transport destinations and any subprocessors must be clear. Avoid sending customer-site diagnostics to external SaaS services as an invisible implementation detail.

## 23.14 Fleet inventory and lifecycle

The minimum useful inventory includes an appliance ID, customer-assigned label, supported hardware profile, software release, enabled modules, support entitlement, warranty/rental status, last reported time, recent backup health and certificate or update expiry notices.

Keep this record separate from the customer's operational data. A hardware rental managed by Infochain N.V. is **not** described as a financial lease. Commercial records and recurring charges belong in the billing/customer-management system, not automatically in the monitoring agent.

Possible lifecycle states:

```text
Provisioned → Installed → Active → Maintenance → Replaced → Retired
                          ↘ Offline / Unknown ↗
```

A failed appliance may be replaced from a **pooled standby inventory**, then restored using the checkpoint procedures in Chapter 22. Its replacement must receive a new device identity; certificates and remote-access credentials belonging to the failed machine should be revoked or retired. Losing the fleet portal must not prevent a locally authorized recovery.

## 23.15 A small MVP: start with six answers

Before building a sophisticated operations center, RustCloud needs to answer six questions reliably for every consenting customer:

1. Is the appliance reachable, and when was it last observed?
2. Are its critical applications and local AI service operating?
3. Are storage, memory and temperatures within useful limits?
4. When was the last valid, restorable offsite checkpoint?
5. What version is installed, and are important updates pending?
6. If something fails, who is notified and what is the documented next action?

A compact local web dashboard plus a restrained optional Infochain support dashboard may suffice. The initial Rust agent can persist local health and alert history using appropriate bounded storage; using **redb** for a small local configuration/state store is plausible, but a separate metrics database should not be introduced without demonstrated need. Long-term high-volume time series should not be forced into an unsuitable key-value design.

## 23.16 Acceptance tests and failure exercises

A design decision only becomes a product capability after testing. Minimum acceptance tests include:

| Scenario | Expected result |
|---|---|
| Disconnect Internet for 24 hours | Business applications work locally; health history and important alerts remain available |
| Disconnect fleet service | Device runs normally; fleet portal shows *unknown/stale*, not fabricated health |
| Disable a service | Local monitor detects it and issues an actionable alert |
| Fill a test disk | Warning and critical thresholds trigger before corruption or avoidable outage |
| Make a backup destination unavailable | Backup freshness alerts; previous immutable restore points remain protected |
| Corrupt a test backup or manifest | Verification fails, and it is not marked restorable |
| Restore onto a replacement appliance | Independently verified data, permissions and services are recovered |
| Attempt cross-customer fleet access | Request denied and logged |
| Expire or revoke a support session | Operator loses access promptly |
| Deliver an unsigned or incompatible update | Appliance rejects it |
| Interrupt an update | Safe recovery or documented remediation; no unsupported success claim |
| Disable optional telemetry | Local functionality and monitoring remain available |
| Retire a device | Its fleet identity and support access are revoked; records retained under policy |

Measure operational results: detection latency, false positives, restore success rate, time to deploy a patch, number of support interventions needing customer approval and monitoring overhead on a small appliance. Do not promise specific SLAs before gathering real-world evidence.

## 23.17 Risks and trade-offs

**Centralization risk:** A central dashboard can become a tempting single point of failure or compromise. Mitigation: local authority, outbound-only optional connections, segmented tenant scopes, independent customer operation and tested fleet-service outage scenarios.

**Privacy risk:** Monitoring can become surveillance. Mitigation: minimum necessary telemetry, visible settings, explicit consent/contract controls, short retention and redaction.

**Update risk:** A bad release can affect many customer sites. Mitigation: signed releases, canary deployments, compatibility checks, per-site policies and tested rollback/recovery.

**Complexity risk:** A giant observability stack can cost more to maintain than the applications it observes. Mitigation: small Rust agent, open-standard interfaces and incremental adoption of proven tools.

**False confidence risk:** A green indicator can mask a failed restore or unreachable customer site. Mitigation: precise definitions of freshness, test status, unknown state and verified recovery.

**Remote-access risk:** A support tunnel can turn into an attack path. Mitigation: approval, MFA, short lifetimes, scoped privileges, local audit, operator accountability and regular penetration testing.

## 23.18 Decisions and open questions

| Item | Current direction |
|---|---|
| Management authority | **Local appliance is authoritative** |
| Fleet connection | **Optional, outbound and authenticated** |
| Default telemetry | **Minimal health and recovery status** |
| Device agent | **Small Rust service** |
| Observability interfaces | **OpenTelemetry and compatible metrics** |
| Fleet support access | **Time-limited, customer-authorized, audited** |
| Update delivery | **Signed artifacts with staged rollout and local checks** |
| Recovery | **Encrypted RustFS-backed checkpoints and pooled standby appliances** |
| Central monitoring stack | **Not selected; benchmark operational overhead first** |
| Alerts, billing and SLA values | **To be defined by service tier and verified operational experience** |

Open implementation questions include the device-enrollment and certificate-rotation protocol, secure support-channel transport, local dashboard interface, metrics retention strategy, hardware sensor availability on the selected AMD appliance, and whether larger customers need an entirely private fleet portal. These choices must be settled by prototypes and threat modelling, not by assumptions.

## 23.19 Conclusion

RustCloud's competitive strength is not that every appliance continuously reports to a centralized cloud. It is that each appliance remains useful and secure **even when nobody at Infochain can reach it**.

Monitoring helps customers and support engineers detect issues early. Fleet management distributes safe improvements. Backup monitoring establishes whether the customer can actually recover. None of these requires collecting business content, permanently opening a remote administrator session or moving core applications off-site.

> **Monitor the health, not the business. Support the customer, don't take control. Test recovery, don't just count backups.**

---

## References and further reading

1. OpenTelemetry — Rust documentation: <https://opentelemetry.io/docs/languages/rust/>
2. OpenTelemetry Rust implementation: <https://github.com/open-telemetry/opentelemetry-rust>
3. Prometheus — monitoring Linux hosts with Node Exporter: <https://prometheus.io/docs/guides/node-exporter/>
4. Prometheus Alertmanager: <https://prometheus.io/docs/alerting/latest/alertmanager/>
5. Grafana Alloy — open-source collection and export: <https://grafana.com/docs/alloy/latest/introduction/>
6. Cloud Hypervisor — management API: <https://github.com/cloud-hypervisor/cloud-hypervisor/blob/main/docs/api.md>
7. Cloud Hypervisor — threat model: <https://github.com/cloud-hypervisor/cloud-hypervisor/blob/main/docs/threat-model.md>
8. NIST SP 800-207, *Zero Trust Architecture*: <https://csrc.nist.gov/pubs/sp/800/207/final>
9. RustCloud book — Chapter 15, *Infrastructure as Code*; Chapter 18, *Storage and Database Architecture*; Chapter 19, *Identity and Access Management*; Chapter 22, *Backup and Standby Recovery*.

---

*© Infochain N.V. This chapter is shared under the Creative Commons Attribution–ShareAlike 4.0 International licence (CC BY-SA 4.0). Software components have their own separate licences.*
