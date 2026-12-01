# Chapter 15 — Infrastructure as Code: The Engine of the RustCloud Ecosystem

*From reproducible appliances to a community that can safely develop, test, share, and deploy improvements*

**Copyright © 2026 Infochain N.V. and respective contributors.**  
**License:** [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).  
This chapter describes the proposed RustCloud architecture and engineering requirements, not capabilities already demonstrated in production.

---

## 15.1 The fundamental idea

Software is often distributed as code while infrastructure is assembled by hand. A technician installs an operating system, changes a configuration, creates a virtual machine, adjusts firewall rules, and records the result—if the team has time. Months later, nobody can reproduce precisely what was done.

For RustCloud, this is unacceptable. Its business model depends on deploying and supporting many small appliances at customer premises. Each appliance must be secure, consistent, recoverable, and economical to maintain. A manual installation process creates a growing support burden and undermines the very maintainability principles established earlier in this book.

**Infrastructure as Code (IaC) means describing infrastructure in version-controlled, machine-readable definitions that can be validated and applied repeatedly.** These definitions describe the intended configuration of computing, storage, networking, virtual machines, security policies, and eventually application services.

IaC is not merely a technique for saving installation time. In RustCloud it can become the foundation of an ecosystem:

> A reproducible platform makes an improvement testable. A testable improvement makes it trustworthy. A trustworthy improvement can be distributed. A distributed improvement creates value for the entire community.

The central RustCloud proposition is therefore not simply *“deploy servers automatically.”* It is *“make the complete lifecycle of a business application reproducible, inspectable, and shareable.”*

![Infrastructure as Code — from manual setup to reproducible, automated environments](images/15/infrastructure-as-code.png)

*Figure 15.1 — Infrastructure as Code replaces repeated manual configuration with versioned definitions, automated provisioning, and consistent development, testing, and production environments. Illustration generated with AI.*

## 15.2 Why conventional installations do not scale

Imagine the first ten RustCloud appliances. A skilled engineer can install each personally, correct problems on site, and remember small differences between customers. The method appears to work.

Now imagine one thousand appliances. Manual deviations become expensive: one box has a different firewall rule, another runs an older virtual-machine image, a third has an undocumented storage mount, and a fourth cannot restore its applications on replacement hardware.

These problems are not necessarily caused by poor engineers. They arise because the installation process depends on human memory and hidden system state.

IaC offers a different model:

- **Repeatability:** the same versioned definition can produce equivalent environments.
- **Traceability:** a proposed change can be reviewed like application code.
- **Comparability:** installed state can be checked against intended state.
- **Recoverability:** a replacement appliance can be provisioned from the same definitions.
- **Auditability:** changes have an attributable history and associated evidence.
- **Scalability:** onboarding the next appliance should not require inventing the installation process again.

Repeatability does not mean that two machines will always be bit-for-bit identical: hardware revisions, firmware, network conditions, secrets, and external services differ. IaC makes those differences explicit rather than accidental.

## 15.3 Desired state, actual state, and reconciliation

The most useful IaC concept is the distinction between **desired state** and **actual state**.

The desired state could say that a customer appliance must have one business VM, four virtual CPUs, a specified amount of RAM, two encrypted storage volumes, an isolated virtual network, and a defined software release. The actual state is what is running now.

A controller compares the two and proposes or applies controlled changes. This process is often called **reconciliation**.

```text
Versioned RustCloud manifest
           |
           v
   Validate and plan
           |
           v
Compare desired vs actual state
           |
           v
 Review / approve changes
           |
           v
  Apply through adapters
           |
           v
 Verify and record evidence
```

A well-designed reconciler should be **idempotent**: applying a configuration twice should normally converge on the same intended result, rather than creating duplicate VMs or repeating destructive operations.

However, infrastructure changes are not automatically safe or idempotent simply because they are expressed as code. A storage resize, network-policy change, or VM replacement can still cause outages or data loss. For destructive operations, RustCloud must require explicit authorization, suitable backups, and post-change validation.

## 15.4 Infrastructure as a product contract

RustCloud should define a small, documented *appliance contract* instead of exposing every host-specific implementation detail to application developers.

A conceptual example:

```toml
# Illustration only — not a finalized RustCloud schema.
manifest_version = "1"
appliance_profile = "sme-standard"
release_channel = "stable"

[vm.business]
image = "rustcloud-business@sha256:<verified-digest>"
vcpus = 4
memory_mib = 8192
network = "business-isolated"

[services.files]
enabled = true

[services.private_ai]
enabled = true

[backup]
remote_enabled = false  # Opt-in add-on
```

The manifest is deliberately concise. It describes **what** the customer environment should provide, while the infrastructure implementation determines **how** to create it.

A production schema would additionally specify supported version ranges, storage classes, resource limits, required capabilities, health checks, upgrade rules, migration rules, and the ownership of persistent data.

Crucially, this manifest must not contain passwords, private keys, API tokens, customer documents, or other sensitive values. Secret references may appear in configuration; the secrets themselves belong in a protected store.

## 15.5 Where IaC fits into the architecture layers

Chapter 9 separated business, application, and infrastructure concerns, each with a service boundary. IaC should respect those distinctions.

| Architecture area | What its definition expresses | What it must not own |
|---|---|---|
| Business services | Entitlements, enabled workflows, service-level expectations | Hypervisor-specific commands |
| Application services | Required APIs, data dependencies, permissions, versions, health checks | Direct host firewall administration |
| Infrastructure services | VM lifecycle, disks, networks, host configuration, deployment state | Customer sales rules or quotation logic |

A marketplace application might request persistent storage, outbound access to an approved wholesaler endpoint, and an event subscription for incoming offers. It should not gain unrestricted permission to create host network interfaces or edit firewall rules.

This separation keeps the marketplace flexible while preserving a security boundary: **applications declare requirements; the trusted platform decides whether and how to satisfy them.**

## 15.6 The proposed Rust-first implementation

RustCloud has already selected Rust as the preferred language for its own production services. That principle applies to infrastructure automation as well.

The initial appliance architecture uses **Ubuntu Server 26.04 LTS**, **Linux KVM**, and **Cloud Hypervisor**. Cloud Hypervisor is a Rust-based virtual machine monitor with an API for creating, booting, inspecting, stopping, and snapshotting VMs. It is not a complete fleet-management product.

A small **RustCloud Infrastructure Controller**, developed in Rust, can provide the missing higher-level functions:

1. Read and validate signed or otherwise authenticated versioned manifests.
2. Discover host capabilities, available disks, RAM, CPU, and networking.
3. Build a plan of required changes and detect unsafe operations.
4. Provision VM images and create the VM through Cloud Hypervisor's API.
5. Configure networking using restricted, reviewed operating-system interfaces.
6. Track applied versions, health status, errors, and recovery information.
7. Detect configuration drift and report it before taking corrective action.
8. Reapply approved desired state after reboot or hardware replacement.

Linux remains responsible for KVM and low-level networking. The infrastructure controller orchestrates those facilities; it does not attempt to rewrite a hypervisor, firewall, or kernel.

**OpenTofu** can be evaluated for external cloud resources and repeatable provider-side infrastructure. **Ansible** is a useful reference for host bootstrap and declarative configuration, although many Ansible workflows depend on Python. To honor RustCloud's no-Python core-runtime policy, Ansible should not be assumed to run on customer appliances. It may be used as an external build/provisioning tool under a documented exception, or its function may be replaced by Rust-native host provisioning.

The strategic distinction is important: **IaC is an architectural discipline, not a requirement to adopt a particular automation product.**

## 15.7 From infrastructure definitions to reusable building blocks

A healthy marketplace needs more than downloadable programs. It needs reusable, tested descriptions of the environment in which those programs operate.

A RustCloud marketplace package might contain:

```text
example-wholesaler-connector/
├── module.toml             # Identity, version, capabilities
├── infrastructure.toml     # Required services and resource limits
├── permissions.toml        # Requested network/data permissions
├── src/                    # Rust source code
├── tests/
│   ├── unit/
│   ├── integration/
│   └── regression/
├── migrations/             # Versioned data schema changes
├── acceptance.md           # Business acceptance criteria
├── LICENSE                 # Applicable source-code license
└── README.md
```

These are **proposed conventions**, not an existing RustCloud package format.

The infrastructure requirements are small and declarative: no hidden installer scripts with arbitrary administrator access. The marketplace can then answer important questions before installation: What data does this module need? Which network destinations can it contact? Does it require a database migration? How much memory does it need? Which existing services must be available?

This turns installation knowledge into a reusable, reviewable product rather than a collection of ad hoc instructions.

## 15.8 IaC as the driving force of the Improvement Marketplace

Consider the Bobex quotation workflow discussed earlier in the book.

A customer requests integration with a wholesaler's product feed. A contributor writes a Rust connector with AI assistance. The code looks promising, but the marketplace must establish that it actually works and is safe to deploy.

With IaC, the complete development and review environment can be provisioned from a published, versioned test profile:

1. **Request:** customer proposes the connector and publishes measurable acceptance criteria.
2. **Specification:** maintainers describe data access, pricing rules, authentication requirements, and limits.
3. **Environment generation:** the platform creates an isolated test VM with synthetic quotations, a mock supplier service, and a test database.
4. **Development:** contributor builds the connector in Rust; AI may help, but all source changes are reviewable.
5. **Automated verification:** compilation, formatting, static checks, unit tests, integration tests, regression tests, and permission checks run against the same environment.
6. **Independent acceptance:** a separate tester reproduces the environment and evaluates the business workflow, including failures and edge cases.
7. **Approval and publication:** authorized maintainers approve a signed, versioned release.
8. **Deployment:** customer appliances receive only compatible, explicitly enabled updates.
9. **Feedback:** real-world defects produce new reproducible test cases for the next release.

A key insight follows: **the marketplace distributes tested environments and evidence alongside software, not merely source-code archives.**

This makes independent verification realistic. It also makes reward decisions more defensible, since payment can depend on acceptance criteria supported by reproducible evidence.

## 15.9 Why this can create a network effect

Traditional software marketplaces often reward quantity: more extensions, more downloads, more listings. RustCloud should instead prioritize **reusable quality**.

Every verified module can contribute assets to the wider community: a testing environment, a set of regression cases, integration contracts, deployment templates, troubleshooting procedures, and documentation. These assets reduce the cost of the next improvement.

The potential reinforcing cycle is:

```text
More customers and applications
             |
             v
More useful improvement requests
             |
             v
More reusable IaC test environments
             |
             v
Lower cost of safe contributions
             |
             v
More independently verified improvements
             |
             v
Greater value for customers
             |
             +----> Repeat
```

This network effect is a **strategic hypothesis**, not an automatic consequence of adopting IaC. It depends on active contributors, useful marketplace incentives, reliable tests, good documentation, fair governance, and demonstrable customer value.

The most valuable shared artifact may eventually be neither a finished application nor a library: it may be a standardized environment that makes many applications easy to evaluate and integrate.

## 15.10 Testing infrastructure as rigorously as application code

Chapter 6 established that software quality practices existed long before AI-assisted coding. The same discipline must govern infrastructure.

| Test category | Required evidence |
|---|---|
| Manifest validation | Invalid or unsupported configurations are rejected |
| Unit tests | Resource planning and policy logic behave correctly |
| Integration tests | Controller and hypervisor exchange valid lifecycle operations |
| Idempotency tests | Reapplying desired state does not create duplicates or unexpected mutations |
| Regression tests | Previously fixed installation and upgrade defects do not return |
| Security tests | Unprivileged modules cannot access host management or unrelated customer data |
| Failure injection | Power loss, network interruption, disk shortage and failed upgrades are handled safely |
| Restore tests | A replacement environment can be rebuilt and relevant customer data restored |
| Independent UAT | A different party verifies documented workflows and acceptance criteria |

RustCloud should maintain a **versioned baseline environment** so that test failures can be reproduced. Test results should record the source revision, compiler and toolchain versions, VM image digest, manifest version, relevant hardware profile, and the exact checks performed.

Test coverage thresholds should apply to the Rust infrastructure controller's critical logic, but high coverage is not equivalent to correct behavior. Tests must also address boundaries, invariants, destructive actions, and recovery procedures.

## 15.11 Security: infrastructure definitions are powerful

IaC can create VMs and change networks. A compromised deployment manifest or marketplace package could therefore cause substantial harm.

The architecture should apply the following controls:

- Separate **read-only planning** from privileged application of changes.
- Require reviewed and authenticated artifacts, with signed releases where appropriate.
- Use least-privilege service identities and a tightly controlled execution boundary.
- Keep secrets out of Git repositories, build logs, test fixtures, and generated artifacts.
- Reject unapproved inbound ports, privileged devices, mounts, and network destinations.
- Isolate contributor code and CI workloads from real customer environments.
- Record approvals, changes, deployment outcomes, and rollback actions.
- Restrict or prohibit arbitrary shell hooks in third-party marketplace packages.
- Preserve independent recovery capability even when the central management service is unavailable.

Publishing a manifest does not grant authorization to run it. Marketplace developers may propose infrastructure needs, but **only the RustCloud infrastructure service may enforce the approved configuration**.

## 15.12 GDPR, data sovereignty, and reproducible compliance evidence

For European business and potential government customers, IaC can help turn privacy requirements into concrete technical controls.

For example, an approved deployment profile can restrict backup regions, specify retention configurations, prohibit unreviewed external AI endpoints, and require isolated test environments. Versioned policies can be checked automatically before deployment.

But configuration files alone do not establish GDPR compliance. Legal roles, processor contracts, actual data flows, access control, international transfers, breach processes, and operational practice still require assessment and evidence.

The Improvement Marketplace must use **synthetic or explicitly authorized test data** by default. Contributors and paid acceptance testers should never obtain unrestricted access to real customer records simply because they are participating in development.

IaC can make controls **repeatable and auditable**; it does not replace governance or legal accountability.

## 15.13 Infrastructure as Code and economical recovery

RustCloud has deliberately moved away from promising automatic ten-second disaster recovery to every customer. The more economical initial model is local operation, optional encrypted remote backups, and restoration onto standby hardware or a temporary remote VM.

IaC strengthens this model in an important way. If the machine fails, the company should not need to reconstruct its configuration from memory. It should be possible to:

1. Identify the last approved appliance and application manifests.
2. Prepare compatible replacement hardware or a recovery VM.
3. Apply the versioned infrastructure definitions.
4. Restore the selected consistent backup set.
5. Verify accounts, file integrity, application health, and permissions.
6. Ensure the old environment cannot resume writing conflicting data.
7. Authorize the customer to resume operations.

**Infrastructure configuration is not customer data.** IaC cannot recreate documents, mailboxes, database transactions, or encryption keys unless those were independently protected and restored. A VM snapshot is likewise not automatically a consistent, complete offsite backup.

The desired result is a **reproducible recovery process**, not a promise of zero data loss or instant failover.

## 15.14 Fleet management and software distribution

The business model adds another reason for IaC: Infochain N.V. will rent the appliances and manage customer support per server and account. A fleet of rented systems cannot be operated efficiently if each is unique.

A central fleet service can maintain a non-sensitive inventory of approved manifest versions, appliance capabilities, supported applications, health information, patch status, and backup readiness. The appliances can periodically report drift or request signed updates over secure, authenticated connections.

Changes should roll out progressively: laboratory machines first, then pilot appliances, then carefully controlled production cohorts. Updates with database changes need compatibility checks and documented rollback or forward-recovery procedures.

Customers should not have their environments modified without an appropriate authorization and support framework. Central manageability must coexist with local autonomy and transparent customer control.

## 15.15 The economic value of reusable infrastructure

Every repetitive installation task has a cost. That cost becomes substantial when repeated across hundreds of customers or developers.

IaC can reduce engineering and support expenses through faster provisioning, fewer configuration mistakes, more consistent troubleshooting, and repeatable recovery. It also reduces marketplace onboarding costs: developers no longer need to build a custom environment for every integration.

Yet IaC has an initial engineering cost. Schemas require careful design; state must be stored safely; old manifests require migrations; updates must work across heterogeneous hardware; and debugging a faulty controller can be more demanding than debugging a manual script.

The correct financial measure is not the number of automation scripts written. It is whether the **total lifetime cost per installed and supported appliance declines** as the network grows.

Useful measurements include:

| Metric | Why it matters |
|---|---|
| Median appliance provisioning time | Installation efficiency |
| Percentage of reproducible deployments | Standardization |
| Configuration drift rate | Operational consistency |
| Failed update and rollback rate | Deployment reliability |
| Time to reproduce marketplace defects | Developer productivity |
| Verified improvement lead time | Marketplace responsiveness |
| Standby restoration success rate | Business continuity |
| Support effort per appliance | Commercial scalability |

These are metrics to establish and measure, not claimed performance figures.

## 15.16 The minimum viable IaC platform

The first release should **not** attempt to implement a universal infrastructure language, a complete competitor to Proxmox, or a full-featured enterprise marketplace.

The initial milestone is intentionally narrow:

**MVP A — Reproducible VM infrastructure**

- One documented Ubuntu/KVM host profile.
- One validated, versioned RustCloud VM manifest.
- A Rust tool that generates and applies Cloud Hypervisor configuration.
- A repeatable guest-image and cloud-init preparation workflow.
- VM lifecycle operations and safe error reporting.
- Automated tests for parsing, validation, creation, and teardown.
- Evidence that a clean host can reproduce the intended VM configuration.

**MVP B — Reproducible extension testing**

- One application manifest format with controlled permissions.
- One isolated test environment generated from that manifest.
- One real integration improvement, such as a mock wholesaler connector.
- Mandatory compilation, unit tests, regression checks, and independent acceptance criteria.
- A versioned, reviewed release with rollback instructions.

**MVP C — Basic fleet reproducibility**

- Versioned releases and a manifest inventory.
- A clear update approval procedure.
- Basic host-health and configuration-drift reporting.
- A successful rebuild on a second compatible host.

Remote backup, standby-machine automation, AI applications, and broader marketplace features can follow as separate milestones. Each should extend the same versioned model rather than create a new, unrelated deployment system.

## 15.17 What RustCloud should deliberately avoid

Infrastructure automation is most valuable when it decreases complexity rather than disguising it.

RustCloud should avoid treating YAML, TOML, or HCL as a substitute for software design; allowing arbitrary contributor code to run with host privileges; placing secrets or customer data into public Git repositories; equating unit-test success with deployment safety; assuming an exported VM definition guarantees data recovery; and creating more platform abstractions than the first product actually needs.

It should also avoid a subtle form of lock-in: **the RustCloud marketplace must not become so dependent on proprietary deployment conventions that applications cannot be exported or independently maintained**. Open interfaces, versioned package specifications, and documented data portability are part of the promised ecosystem value.

## 15.18 Conclusion: the platform improves itself

Infrastructure as Code starts by replacing manual setup instructions with reproducible definitions. For RustCloud, its long-term impact can be much larger.

It can give every customer a consistent baseline, every developer a reproducible work environment, every tester a trustworthy acceptance target, every maintainer an auditable release process, and every technician a recoverable system.

Together with Rust, AI-assisted development, mandatory tests, and independent community acceptance, IaC can support the central ambition of RustCloud: **an open-source ecosystem that becomes easier to improve as it grows**.

> **The application is the contribution. The reproducible environment is what allows the contribution to become a trusted product.**

The next chapters can examine the concrete VM generator, service interfaces, and deployment controls. This chapter establishes *why* we need those mechanisms before selecting every implementation detail.

---

## References and further reading

- [OpenTofu — Introduction and declarative infrastructure](https://opentofu.org/docs/intro/)
- [OpenTofu — Resource behavior and lifecycle protections](https://opentofu.org/docs/language/resources/behavior/)
- [Cloud Hypervisor — Project overview](https://www.cloudhypervisor.org/)
- [Cloud Hypervisor — REST API documentation](https://github.com/cloud-hypervisor/cloud-hypervisor/blob/main/docs/api.md)
- [Ansible — Playbooks and reusable automation](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks.html)
- [Rust — Official documentation](https://www.rust-lang.org/learn)
- [OWASP — Software supply-chain security guidance](https://owasp.org/www-project-software-component-verification-standard/)
- [European Commission — Data protection in the EU](https://commission.europa.eu/law/law-topic/data-protection_en)

*Editorial note: descriptions of RustCloud package conventions, controllers, quality gates, and marketplace processes in this chapter are design proposals. They require implementation, testing, operational review, and validation before production claims can be made.*
