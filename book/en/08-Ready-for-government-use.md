# Chapter 8 — Ready for Government Use: Sovereignty, GDPR, NIS2 and Public Trust

**RustCloud — The Open Business Cloud**  
**Copyright © 2026 Infochain N.V. and respective contributors**  
**License:** [Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0)

> **Status:** This chapter defines a *public-sector readiness objective*, not a claim that RustCloud is already certified, compliant, accredited or approved for government procurement. Legal obligations depend on the buyer, service, jurisdiction, deployment and processing activities.

## 8.1 A digital public sector needs genuine choice

Public administrations increasingly depend on sophisticated productivity suites, collaboration services, identity systems and hosted infrastructure. Microsoft and Google are important suppliers, but their scale creates a legitimate policy question: can a public institution retain meaningful control of its information and operations if its essential workflows depend on a small number of external platforms?

The answer is not to reject established suppliers automatically. They offer capabilities, security investments, accessibility features and service maturity that alternatives must take seriously. Nor does an open-source label, by itself, make a system trustworthy. The public-sector case for RustCloud is more demanding: **choice, portability, verifiable security, inspectability, predictable operation and the ability to maintain or replace components without losing institutional knowledge.**

RustCloud proposes a local-first, Rust-first platform that combines reproducible virtual-machine infrastructure, managed business applications, private AI, and an improvement marketplace. Its ambition is to make open-source software suitable for organizations that cannot afford ungoverned experimentation. Government suitability must be earned through documented evidence, not asserted through marketing.

## 8.2 Digital sovereignty is a set of controls, not a geographical slogan

A server located in the European Union is not automatically sovereign. Authorities also need answers to operational and legal questions:

- **Data control:** Who can access, export, correct, retain and erase information?
- **Key control:** Who holds encryption keys and can authorize decryption?
- **Operational control:** Can an administration continue working if a supplier is unavailable?
- **Jurisdiction and transfers:** Where are data processed, who are the processors and subprocessors, and what international transfers can occur?
- **Technological control:** Are interfaces documented and data available through usable, interoperable formats?
- **Economic control:** Can the institution switch suppliers without prohibitive migration costs?

For RustCloud, local-first means that business applications and AI inference should operate on an institution-controlled appliance wherever practicable. This can reduce routine exposure to external infrastructure. It does **not** eliminate the GDPR, cybersecurity obligations, supply-chain risks or the need for skilled administration. Remote management, patches, emails, optional backups and third-party integrations still create dependencies that must be disclosed.

## 8.3 Public-sector readiness starts with an explicit threat model

A government deployment may process citizen records, procurement documentation, internal correspondence, personnel information and legally privileged material. Risks include stolen appliances, compromised administrators, malicious marketplace extensions, insider misuse, ransomware, insecure updates, supply-chain attacks and lost encryption keys.

RustCloud should maintain a documented threat model identifying assets, trusted boundaries, likely attackers, misuse scenarios and mitigations. The design should assume that a customer-facing application or optional third-party module can be compromised without automatically granting control of the host operating system.

The proposed layers are:

1. **Hardware and host:** verified boot where supported, encrypted storage, hardened Ubuntu, restricted administrative privileges and secure update recovery.
2. **Virtualization:** Cloud Hypervisor guest separation, constrained devices, controlled images and narrowly exposed management interfaces.
3. **Networking:** nftables-based host firewall, outbound authenticated WireGuard tunnels, private management services, and optional VLAN isolation.
4. **Application identity:** least privilege, strong authentication, role separation, logging and account lifecycle management.
5. **Data protection:** encryption at rest and in transit, retention policies, verified backups and recovery drills.
6. **Marketplace:** signed artifacts, dependency review, automated tests, independent acceptance and staged deployment.

Rust reduces important classes of memory-safety failures in Rust code. It does not prevent incorrect authorization rules, insecure configurations, vulnerable dependencies, application-logic defects or unsafe code. An authority should receive the actual security evidence, not a blanket claim that Rust makes the system secure.

## 8.4 GDPR: privacy by design, with accountable roles

The General Data Protection Regulation is central to government procurement. Whether an administration is a controller, joint controller or processor depends on the specific processing operation. Infochain N.V. could act as a processor for certain managed services, while having a separate role for its own commercial and operational data. Those roles require a documented assessment, not an assumption.

A public-sector-ready RustCloud deployment should provide:

- **A data inventory and processing map:** personal data categories, purposes, recipients, retention schedules and data locations.
- **Role and contract clarity:** appropriate Article 28 processor terms when RustCloud processes personal data on the controller's behalf, including subprocessor provisions.
- **Data minimization:** no routine collection of file contents or AI prompts for central monitoring.
- **Data subject support:** practical export, correction, erasure, restriction and audit mechanisms where legally applicable.
- **Privacy by default:** local inference, limited telemetry, least-privilege access and explicit approval for external integrations.
- **Security and incident procedures:** access logs, breach assessment, cooperation with the controller and documented retention/deletion.
- **Transfer assessment:** evidence for any processing outside the EEA or access from third countries, including safeguards where required.
- **DPIA support:** technical documentation that lets an authority assess high-risk processing under Article 35 when applicable.

A **GDPR-ready design** is an engineering objective. A claim of comprehensive GDPR compliance requires assessment of the actual organization, deployment and workflows. Public-sector data may also be subject to archival, transparency and sector-specific rules that affect deletion and retention.

### GDPR and optional remote backups

Encrypted backup data may still be personal data. Encryption reduces risk but does not automatically remove GDPR obligations or settle the legal roles of infrastructure participants. If RustCloud uses ThreeFold or another provider, the procurement documentation must identify actual storage locations, data-processing roles, key custody, incident responsibilities, deletion guarantees, subcontractors and transfer controls.

RustCloud's base product does **not** have to include expensive automatic failover. A cost-sensitive authority could choose local operation with separately purchased remote backup and recovery to a standby machine. Recovery objectives and backup frequency must be contractual, tested and appropriate to the public service. A backup copy is not proven usable until it has been restored successfully.

## 8.5 NIS2: public administration and supply-chain resilience

The EU's **NIS2 Directive (EU) 2022/2555** establishes cybersecurity obligations for covered entities in designated sectors, including specified public administration entities. The applicable scope depends on the organization and national implementing law; **not every government body, municipality, contractor or software vendor is automatically subject to the same obligations.**

Belgium transposed NIS2 through the **Law of 26 April 2024**, which entered into force on **18 October 2024**. The **Centre for Cybersecurity Belgium (CCB)** is a key authority and publishes the **CyberFundamentals (CyFun®)** framework and implementation guidance. Belgian public administrations and their suppliers should check the precise classification and requirements applicable to them. [1][2]

### 8.5.1 What NIS2 changes for a product supplier

Even when Infochain N.V. is not itself a directly regulated NIS2 entity in a particular arrangement, customers that are regulated must manage supplier and supply-chain cybersecurity. They may demand evidence about RustCloud's controls, subcontractors, vulnerability management, incident handling, recovery capability and maintenance commitments.

NIS2 Article 21 addresses risk-management measures that include incident handling, business continuity, backup management, disaster recovery, supply-chain security, vulnerability handling, cryptography and relevant access-control policies. It also emphasizes management accountability and training. [3]

Therefore, RustCloud should be designed to **help NIS2-covered customers demonstrate their controls**, not marketed as “NIS2-certified software.” NIS2 obligations are not discharged simply by purchasing a product or receiving a vendor badge.

### 8.5.2 Reporting is an operational process

For covered significant incidents, the NIS2 reporting framework generally provides for:

| Reporting stage | General NIS2 deadline |
|---|---|
| Early warning | Within **24 hours** of becoming aware |
| Incident notification | Within **72 hours** of becoming aware |
| Final report | Generally within **one month** after the incident notification |

These are obligations of the covered reporting entity under applicable law, subject to specific rules and exceptions. They should **not** be presented as a universal deadline for every RustCloud customer or every routine software bug. A vendor may have separate, faster contractual duties to notify an affected customer so the customer can satisfy its own reporting obligations. [1][3]

RustCloud should support incident records with timestamps, scope, affected services, response actions, known impacts, remediation status and evidence preservation. The support organization should establish an escalation matrix so that critical alerts reach the right people outside ordinary office hours.

### 8.5.3 Belgium's CyberFundamentals framework

Belgium's CCB provides CyFun® as a practical framework for assessing cybersecurity measures. Applicable verification or certification requirements, assurance levels, scope and deadlines vary with the entity's classification and relevant rules. An actual CyFun assessment or ISO/IEC 27001 certification must be carried out through the appropriate recognized assessment process; it cannot be claimed because a checklist has been completed. [2][4]

RustCloud should map its documented capabilities to relevant CyFun controls. Evidence might include secure configuration baselines, vulnerability scans, access reviews, patch records, backup-restore reports, penetration-testing results and incident exercises.

### 8.5.4 NIS2 design requirements from day one

The RustCloud engineering backlog should treat the following as mandatory release requirements for deployments intended for regulated customers:

1. **Asset inventory:** host, virtual machines, software versions, dependencies and external services.
2. **Identity and access:** MFA for privileged access, least privilege, role separation and account revocation.
3. **Secure updates:** signed builds, tracked vulnerabilities, tested updates, rollback and supported maintenance periods.
4. **Business continuity:** defined RPO/RTO, backup integrity, restoration drills and documented manual recovery procedures.
5. **Supply-chain governance:** component provenance, license inventory, software bill of materials (SBOM) and supplier review.
6. **Incident operations:** event logging, alerting, escalation, notification assistance and retention of evidence.
7. **Cryptography:** documented key management, encryption in transit and at rest, and recovery of protected keys.
8. **Training and governance:** administrators and maintainers understand responsibilities and can demonstrate routine reviews.
9. **External assurance:** independent security assessment appropriate to the threat model and procurement category.

These measures are not a substitute for a complete legal or assurance assessment. They are the beginning of an auditable implementation.

## 8.6 Open source as a procurement advantage—not an exemption

A government can benefit from inspectable source, competition among support providers, open interfaces and the possibility of maintaining software after a vendor exits. However, source visibility is only useful when accompanied by build instructions, security processes and a maintainable codebase.

RustCloud's Improvement Marketplace offers a distinct mechanism: an authority or supplier can propose a missing function; multiple beneficiaries can sponsor its development; contributors can implement it; independent reviewers can test it; and a signed, supported release can become available to other users.

That creates the possibility of **reusing publicly financed improvements** across institutions rather than paying to rebuild the same feature repeatedly. Whether particular funded deliverables must be made open source depends on contracts, licensing, confidentiality and procurement terms.

The marketplace must respect the license of every integrated application. GPL and AGPL obligations require particular attention when software is modified or distributed or, for AGPL, when modified network software is used in circumstances that trigger source-sharing obligations. Original proprietary RustCloud code remains separately owned by its rights holder only to the extent compatible with dependencies and contribution agreements.

## 8.7 Accessible public services are a requirement

Public-sector digital services must be usable by people with disabilities. **Directive (EU) 2016/2102** sets accessibility requirements for covered public-sector websites and mobile applications; the harmonized standards framework includes **EN 301 549**. Exact procurement and accessibility requirements depend on the service and applicable national provisions. [5]

A public-sector RustCloud deployment should be tested for keyboard navigation, screen-reader support, contrast, semantic labels, focus order, error feedback, readable document exports and mobile usability. Accessibility cannot be measured solely through automated scanners: it requires manual testing and, where possible, testing with people who use assistive technologies.

The Improvement Marketplace should include accessibility acceptance criteria for user-facing contributions. It should not be possible to earn a feature bounty for a new interface that cannot be used with a keyboard.

## 8.8 Open standards, portability and an exit strategy

An authority should not have to surrender its records to obtain modern AI assistance. RustCloud should offer documented export and import for files, metadata, accounts and application data, while making clear which elements cannot be preserved losslessly when moving between applications.

Procurement-ready features include:

- Documented APIs and stable versioning.
- Open, well-described data formats where available and suitable.
- Identity federation and standards-based authentication.
- Data export and restoration without requiring a proprietary management portal.
- Reproducible VM manifests and infrastructure-as-code.
- A tested termination and migration procedure, including key handover and deletion confirmations.

An exit strategy is not a paragraph in a contract; it is a procedure that can be demonstrated during acceptance testing.

## 8.9 AI in government: human accountability remains essential

Public agencies may use AI for drafting correspondence, searching internal knowledge, preparing procurement documents or classifying administrative requests. These can be useful productivity aids. But public decisions can affect rights, benefits, employment and access to services, and those uses require stronger controls.

RustCloud should start with **assistive AI**, not autonomous decision-making over citizens. A public servant remains responsible for approving material outputs. AI-generated answers should identify supporting sources, distinguish source evidence from generated inference and warn where the evidence is insufficient.

The **EU AI Act** may impose additional obligations depending on a system's intended purpose and risk classification. Certain high-risk public-sector deployments can trigger registration and fundamental-rights impact-assessment obligations; a local model or an open-source component is not automatically exempt. [6]

A public-sector AI module therefore needs:

- An inventory of models, versions, sources and deployment purposes.
- Explicit restrictions on sending protected information to third-party model APIs.
- Role-based access to source documents and retrieval results.
- Evaluation against documented tasks, adversarial inputs and hallucination risks.
- Human review and meaningful correction procedures.
- Retention, logging and transparency decisions consistent with legal requirements.
- A formal use-case review before any high-risk workflow is activated.

## 8.10 Secure supply chain: the marketplace becomes a security boundary

The more successful RustCloud's marketplace becomes, the more contributors, open-source dependencies and externally developed modules will touch the platform. This growth is valuable—but it creates a larger software supply chain that governments will scrutinize.

Every release candidate should have a traceable path:

**Request → specification → licensing check → code review → unit tests → regression tests → vulnerability and dependency checks → independent acceptance → signed release → staged rollout → monitored operation.**

For Rust components, the baseline pipeline should include formatting and linting, compilation against pinned dependencies, unit and integration testing, coverage reporting, regression suites and targeted fuzz or property-based testing. High coverage does not imply correctness. For sensitive permissions, financial calculations and backup recovery, tests must exercise failure cases, not only the normal path.

Independent user-acceptance testers may be compensated for completing legitimate, evidence-backed testing. Compensation must not depend on issuing a favorable verdict. Testers should use synthetic or explicitly authorized data and isolated environments rather than gaining general access to citizens' records.

The **Cyber Resilience Act (Regulation (EU) 2024/2847)** also warrants product-level planning. Its main obligations apply from **11 December 2027**, while specified reporting obligations began applying on **11 September 2026**. Whether and how it covers a particular RustCloud hardware/software offering must be assessed, particularly where Infochain markets the appliance under its own name. [7]

## 8.11 The boundary of the MVP

It would be misleading to describe an early RustCloud prototype as ready for sensitive government production merely because it uses Rust, encrypts data or runs locally. The first public-sector-oriented MVP should prove a modest set of capabilities:

| MVP capability | Demonstrable acceptance evidence |
|---|---|
| Reproducible infrastructure | Create a fresh VM from versioned manifests without manual setup |
| Secured local deployment | Host firewall, restricted management API and documented network flows |
| Identity and permission controls | Tests for role isolation, revocation and access denial |
| File and document handling | Reliable import/export and integrity checks |
| Private AI pilot | No unauthorized external transmission; documented evaluation and human approval |
| Marketplace pilot | One contributed improvement independently tested and safely deployed |
| Auditability | Tamper-resistant or integrity-protected logs with appropriate access limits |
| Optional backup | Successful encrypted backup and independently verified standby restoration |
| Accessibility baseline | Keyboard and screen-reader testing on core workflows |
| Supplier documentation | Component inventory, licensing list, threat model and incident contacts |

**Not included as proven MVP guarantees:** NIS2 conformity, ISO 27001 certification, comprehensive GDPR compliance, accredited public-sector authorization, universal accessibility, zero data loss or 10-second failover. Those require actual organizational processes, external evidence, procurement-specific checks and independent assessments.

## 8.12 Procurement and governance must be designed into the product

A successful government procurement needs more than compelling technical architecture. RustCloud should provide a transparent service description, deployment boundaries, cost model, uptime assumptions, maintenance terms, support channels, incident communication, data-processing terms and a workable exit plan.

For Belgium, that also means the platform and support documentation must take account of applicable language requirements. Dutch and French documentation are valuable, but the institution's procurement rules determine what is legally required in a specific procedure.

Infochain N.V. should maintain a supplier-assurance package containing at least:

1. Architecture diagrams and a current data-flow map.
2. Software versions, bill of materials and third-party licenses.
3. Security policy, threat model and vulnerability disclosure contact.
4. Data-processing and subprocessor documentation.
5. Update support periods and incident-escalation commitments.
6. Accessibility evidence and unresolved issues.
7. Recovery runbooks and results of recent restore tests.
8. Independent assessment results and remediation progress.
9. A contractually defined migration and exit process.

This information should be versioned alongside the software where appropriate, with sensitive evidence available only under suitable access controls.

## 8.13 From municipal pilot to broader adoption

RustCloud should not begin by claiming it can replace every enterprise and government application. A credible public-sector pilot would focus on a noncritical workflow, with realistic volumes, documented data classification and an explicit fallback to existing systems.

A first pilot might demonstrate an internal knowledge assistant over approved documents, a document-sharing workspace or an AI-assisted drafting workflow. The institution and Infochain would jointly agree on metrics: accessibility, time saved, response quality, administrative overhead, security incidents and recoverability.

Once tested, the same capability could be offered to other authorities through the marketplace, subject to procurement and legal constraints. A security improvement or accessibility fix financed by one institution could benefit many others. That is the public value of a self-improving ecosystem.

The network effect should never override controlled deployment. Some public-sector users will need a conservative release channel, long-term support and documented change windows. The marketplace can spread improvements rapidly while the managed platform deliberately adopts them only after verification.

## 8.14 Conclusion: trust is the product

The opportunity for RustCloud is not to win an ideological contest against Microsoft or Google. It is to give institutions a **credible additional choice**: locally controlled applications, auditable open-source building blocks, private AI, interoperable data and a transparent process for continuously improving the software.

The Rust language is one of the means. Cloud Hypervisor supplies reproducible virtualization. The Improvement Marketplace supplies collaborative innovation. Testing and independent review supply evidence. GDPR, NIS2, accessibility standards, the AI Act and product-security legislation define constraints the platform must respect.

The decisive claim cannot be *“RustCloud is government-ready because it is open source.”* It must become:

> **RustCloud is government-ready when its technical controls, legal arrangements, operations and independent evidence satisfy the requirements of a specific public institution and use case.**

This is the standard the project should aim for from its first line of code.

---

## References and further reading

1. Centre for Cybersecurity Belgium, *The NIS2 Law*: https://atwork.safeonweb.be/nis2
2. CCB, *NIS2 Quickstart Guide*: https://atwork.safeonweb.be/tools-resources/nis-2-quickstart-guide
3. European Commission, *NIS2 Directive — FAQs*: https://digital-strategy.ec.europa.eu/en/faqs/directive-measures-high-common-level-cybersecurity-across-union-nis2-directive-faqs
4. CCB, *NIS2 and CyberFundamentals FAQs*: https://atwork.safeonweb.be/frequently-asked-questions-faq-nis2-and-cyberfundamentals
5. European Commission, *Web Accessibility Directive*: https://digital-strategy.ec.europa.eu/en/policies/web-accessibility-directive-standards-and-harmonisation
6. EU AI Act, *Article 27 — Fundamental-rights impact assessment*: https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-27
7. European Commission, *Cyber Resilience Act*: https://digital-strategy.ec.europa.eu/en/policies/cyber-resilience-act
8. General Data Protection Regulation, *Regulation (EU) 2016/679*: https://eur-lex.europa.eu/eli/reg/2016/679
9. European Commission, *The EU Open Source Strategy*: https://digital-strategy.ec.europa.eu/en/policies/open-source-strategy

---

*Copyright © 2026 Infochain N.V. and respective contributors. Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). This chapter describes proposed architecture and engineering objectives, not a legal opinion, procurement authorization or certification.*
