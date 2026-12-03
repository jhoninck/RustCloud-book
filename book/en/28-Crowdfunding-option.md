
---

# 28 — Crowdfunding Option: EU-First Customer Acquisition Through Hardware and Services

> **Status:** Proposed RustCloud/Infochain commercial architecture. The examples below are independent external projects, not RustCloud partners, endorsements, or evidence that RustCloud has launched a campaign. This section describes a possible **reward-based customer-acquisition and rental-pilot campaign**, not a device pre-order, a transfer of hardware ownership, or an offer of securities or investment returns.

## Objective: Acquire Customers, Not Merely Capital

RustCloud can use a crowdfunding campaign to demonstrate an operational business solution before scaling production or commercial delivery. A physical **RustCloud Ready** appliance is a tangible entry point: customers see a device that can run their own workspace, documents, business processes and approved AI assistants. The product behind it is the extensible RustCloud platform, its DDD Business Building Blocks and the services that keep a customer installation useful over time.

The desired outcome is not merely a high pledge total. It is a qualified community of customers who understand the proposition, adopt the system, and may *voluntarily* purchase professional onboarding, configuration, integration, updates, maintenance, and support from Infochain.

## Primary Market: European SMEs and Professional Organizations

The initial campaign is **EU-first**, prioritizing small and medium-sized businesses, professional service firms and organizations that value European data protection, independent operations and local AI. Shipping, language coverage, country-specific consumer obligations and device conformity must be selected according to verified delivery capability; **EU-first does not imply immediate availability in every EU Member State**.

**Positioning:** *RustCloud — Your Business. Your Data. Your AI.* The rented official device is a practical way for a customer to control its local data and workloads while Infochain retains ownership of the appliance hardware and offers agreed onboarding, integration, maintenance and support.

**GDPR accuracy is mandatory:** SaaS is not inherently incompatible with GDPR. Properly designed SaaS and cloud services can comply, including through lawful controller/processor arrangements, security controls and mechanisms for applicable international transfers. Customer-controlled/on-premises deployment can reduce reliance on external data processors and data transfers, but **does not automatically make a company GDPR-compliant**: the customer remains responsible for lawful processing, rights requests, retention, access control, breach handling and other applicable requirements.

The campaign's differentiator is therefore **control, verifiability and choice**, not a blanket legal claim against SaaS.

The campaign should validate four separate assumptions:

1. **Demand:** Do customers want a locally controlled, modular business system?
2. **Packaging:** Is a preconfigured device an easier entry point than self-installation?
3. **Service adoption:** Which companies actually want paid help after receiving the product?
4. **Expansion:** Which Business Building Blocks and industry specializations are requested most often?

A pledge is not proof of sustainable recurring service revenue. Track paid service conversion and subsequent retention separately.

## Relevant Real-World Examples

These projects are **illustrations of product packaging and market validation**, not equivalent business models or guarantees of campaign success.

| Project | Observed approach | Lesson for RustCloud |
| --- | --- | --- |
| **Olares One** | Crowdfunded dedicated hardware for locally operated AI and an open-source-oriented personal cloud platform. Its product site reports more than **US$2.3 million from over 800 backers**; figures are vendor-reported. | A hardware demonstration makes private/local AI understandable; avoid treating campaign demand as proof of B2B service-market fit. |
| **ZimaBoard / IceWhale** | Launched a flexible personal-server hardware product on Kickstarter; the first campaign attracted **1,880 backers**. Later products expanded the hardware/software ecosystem. | A relatively accessible developer-oriented appliance can seed an enthusiast community and inform later products. |
| **Umbrel Home / umbrelOS** | Offers self-hosting software for customer-selected hardware alongside ready-to-use appliances; official devices can have extended warranty and priority-support arrangements. **Umbrel was not cited here as an example of a particular crowdfunding campaign.** | Keep the distinction between freely usable software and paid convenience, validated hardware, warranty and service. Verify software licenses separately rather than assuming they match RustCloud's. |

**Reference links (examples; review commercial availability and current figures before publication):**

- Olares One product/campaign retrospective: <https://shop.olares.com/products/olares-one>
- Olares campaign announcement: <https://www.olares.com/blog/olares-one-hits-1m-redefining-personal-ai/>
- ZimaBoard original campaign record: <https://www.backerkit.com/projects/icewhaletech/zimaboard-single-board-server-for-creators>
- ZimaBoard 2 campaign: <https://www.kickstarter.com/projects/icewhaletech/zimaboard-2-hack-out-new-rules>
- Umbrel self-installation versus official hardware and support: <https://umbrel.com/support/install-umbrelos-on-your-own-hardware/umbrel-home-and-pro-vs-diy>
- Umbrel Home: <https://umbrel.com/umbrel-home>

## EU Data-Sovereignty and AI Operating Model

Offer clear, verifiable deployment choices:

| Deployment | Data location and control | External access | Commercial services |
| --- | --- | --- | --- |
| Infochain-owned rented appliance on customer premises | Customer governs its business data and authorized use; Infochain owns the appliance hardware | Disabled by default unless an integration is explicitly enabled | Contracted rental, installation, security maintenance and recovery support |
| Customer-controlled private infrastructure | Hosted at a location chosen by the customer, subject to contractual arrangements | Governed by customer-configured access and network policies | Optional managed configuration and monitoring |
| EU-hosted managed deployment (future option) | An EU data center with documented processing and subcontracting arrangements | Contractually and technically controlled | Optional managed service, with GDPR controller/processor terms |

**Customer-control boundary:** Customer-Controlled Infrastructure is a governance and access arrangement, not a claim that customers acquire title to Infochain-rented hardware or that their chosen systems automatically meet GDPR. Infochain-Certified Deployment, where offered, is a documented official build/configuration and support assurance, not a public-sector approval or replacement for each component’s open-source license. Telecom Channel Resellers can facilitate onboarding and referrals but cannot assume certification, unrestricted support access or controller/processor status from that commercial role alone.

**Privacy implementation reference:** see [Appendix X002 — Privacy by Design, GDPR and the Right to Erasure](x002-appendix.md) for cross-block erasure, event minimization, AI-memory deletion, backup recovery and verification requirements. Chapter 28 describes the customer offer; Appendix X002 describes the technical privacy contract.

**Technical requirements for an EU-first campaign:**

- Default to **local storage and local AI inference** for customer documents when the hardware profile and selected models support it; clearly disclose when an external LLM, embedding model or research service is used.
- Require affirmative, granular configuration of remote AI tools, telemetry, support access and optional cloud connectors; document data destinations and retention.
- Provide encryption in transit and at rest where appropriate, tenant separation, OIDC-based identity integration, audit logs, backup and recovery controls, user-access management, retention/deletion facilities, and tested software updates.
- Keep sensitive personal data and confidential business records out of broadly subscribed NATS business-event payloads. Publish necessary identifiers and secure references only.
- Establish processing-role documentation per activity: the Data Controller determines purposes and essential means; the Data Processor acts for the controller under documented instructions and applicable Article 28 terms. Infochain, the campaign platform, resellers and support partners may have different roles for different personal-data sets; owning or renting hardware alone does not determine them. Route an Erasure Request to its responsible controller and distinguish the Erasure Decision, processor tasks, verified receipts and item-specific Retention Exceptions (Appendix X002).
- Document data portability, customer exit and restoration from backups so the customer can operate without continued Infochain services.
- For any international data transfer, assess GDPR Chapter V requirements and any necessary safeguards; EU hosting alone is not a guarantee of no transfers if remote access or subprocessors are involved.
- Never claim **“GDPR certified,” “fully compliant,” “no data leaves the EU,” or “zero external access”** unless the claim is independently supportable for the specific deployment and configuration.

These requirements are **proposed design and service acceptance criteria**, not claims that RustCloud already implements them.

## Proposed RustCloud Campaign Offer

Organize reward options around *what is actually delivered*, rather than vague access to future AI services.

| Illustrative reward | Concrete deliverable | Optional relationship afterward |
| --- | --- | --- |
| Community supporter | Development updates, public demos and feedback access | Community participation |
| RustCloud evaluation kit | Documented install and evaluation material, only if actually deliverable | Assisted evaluation |
| RustCloud rental pilot | Time-limited use of an Infochain-owned appliance, tested operating image and clearly stated return conditions | Optional continuation under a rental and support agreement |
| Small-business pilot | Time-limited appliance rental plus scoped initial configuration and workshop | Continued rental, Business Block configuration and integration |
| Design partner | Temporary use of rented pilot hardware, scheduled discovery sessions, feedback and agreed deliverables | Longer-term rental or co-development contract |

The campaign must publish the actual specifications, included software, rental duration and fees, expected delivery window, geographic availability, taxes, shipment and return charges, equipment ownership, damage and replacement rules, and support scope. **Do not promise feature-complete software, guaranteed AI performance, lifetime support, or unlimited integrations unless operationally and contractually justified.**

**Source freedom and commercial services:** Any AGPLv3-covered source and binaries remain subject to AGPLv3, including applicable redistribution and corresponding-source duties. Infochain may control its own official certification, branded services and support contracts, but cannot take away freedoms granted to recipients by covered software licenses. See [Appendix X001](x001-appendix.md) for the licensing boundaries; review the final hardware/distribution terms legally.

## Campaign-to-Customer Workflow

The following is an adaptable workflow, **not an SAP-style collection of compulsory procedures**. A company can omit or specialize stages where doing so does not undermine consumer obligations, financial controls, security, or traceability.

1. **Demonstrate the problem.** Explain document fragmentation, disconnected business workflows and uncertainty around externally hosted AI; show a working RustCloud demonstration.
2. **Capture interest with consent.** Record prospective customer needs, company segment, hardware preferences and contact permissions.
3. **Qualify a business use case.** Identify the first beneficial Business Building Blocks: documents, tender preparation, marketplace participation, CRM or another domain.
4. **Offer a clear reward.** Make the rental period, device configuration, ownership, return obligations, services, exclusions and delivery conditions understandable before accepting a pledge.
5. **Confirm campaign outcome.** Record the platform's verified funding and payment outcome, distinguishing a pledge from an executed rental agreement or fulfilled service commitment.
6. **Provision the device.** Manufacture or source parts, test firmware/software, record software bills of materials, and prepare required source and installation information.
7. **Deliver and onboard.** Ship, confirm receipt, configure tenant identity, explain data ownership and obtain permission for optional services.
8. **Learn through actual usage.** Invite feedback and analyze aggregate product needs; do not silently train on customer documents or business data.
9. **Offer follow-on services.** Provide a transparent, optional quote for migration, onboarding, maintenance, business workflow configuration, or managed operations.
10. **Measure outcomes.** Evaluate whether the campaign produced satisfied customers, qualified business pilots and economically sustainable servicing—not only pledges.

## DDD Bounded Contexts and Ubiquitous Language

These are **proposed** concepts; event types must be versioned and reconciled with the RustCloud-wide Business Block Specification.

| Context | Key entities | Responsibility |
| --- | --- | --- |
| Campaign | `Campaign`, `RewardTier`, `CampaignMilestone` | Campaign promises and published status |
| Backer Relationship | `Backer`, `Consent`, `CustomerInterest` | Opt-in contact, qualification and preferences |
| Commitment | `Pledge`, `RewardSelection`, `PaymentConfirmation` | Distinguish commitments, successful payment and refunds |
| Provisioning | `DeviceBuild`, `BuildCertification`, `SoftwareManifest` | Tested assembly, software provenance and certification |
| Fulfillment | `Shipment`, `DeliveryConfirmation`, `WarrantyRecord` | Delivery, returns and supported hardware lifecycle |
| Business Onboarding | `CustomerTenant`, `OnboardingPlan`, `BusinessBlockActivation` | Optional installation and tenant-specific configuration |
| Professional Services | `ServiceProposal`, `ServiceAgreement`, `SupportEntitlement` | Separately contracted commercial work |
| Feedback and Learning | `ProductFeedback`, `ImprovementProposal`, `LearningApproval` | Auditable, consent-aware improvement process |

**Mandatory Ubiquitous Language rule:** Within each bounded context the same business meaning must remain recognizable in business requirements, application commands, infrastructure/event names, logs and documentation. Cross-context translations must be explicit, not disguised as identical objects.

## Proposed Business Event Messages

An event records a **verified occurrence** and is not itself a request to perform work. `PublishRewardTier`, `ConfirmDelivery`, and `OfferServiceProposal` are example **commands**, not events. Every state-changing command is subject to authentication, authorization, validation and audit.

| Event type (v1) | Meaning / trigger | Primary consumers |
| --- | --- | --- |
| `CampaignPublished` | Authorized EU-targeted campaign description made public | Analytics, notifications |
| `CustomerInterestRegistered` | Consented expression of interest recorded | Qualification, CRM |
| `RewardTierSelected` | Backer selected a proposed reward | Commitment tracking |
| `PledgeRecorded` | Funding platform accepted a pledge record | Campaign projection |
| `PledgePaymentConfirmed` | Reliable payment confirmation received | Fulfillment eligibility |
| `CampaignFundingConfirmed` | Platform confirms applicable funding outcome | Provisioning planning |
| `DeviceBuildPlanned` | Approved device build order created | Supply and production |
| `DeviceBuildCertified` | Tested build satisfies published certification criteria | Fulfillment |
| `ShipmentDispatched` | Carrier accepts shipment | Customer notification |
| `DeviceDeliveryConfirmed` | Delivery confirmation verified | Onboarding, warranty |
| `OnboardingRequested` | Customer opts into onboarding | Professional services |
| `CustomerTenantProvisioned` | Tenant provisioned under authorized request | Identity, audit |
| `BusinessBlockActivated` | Customer-approved capability enabled | Usage projections |
| `ServiceProposalIssued` | Priced optional service proposal issued | Customer relationship |
| `ServiceAgreementAccepted` | Customer accepts separately governed agreement | Billing, support |
| `ProductFeedbackRecorded` | Feedback received with provenance and consent | Product improvement |
| `ImprovementProposalApproved` | Authorized review accepts a proposed change | Roadmap, implementation |
| `RefundConfirmed` | Refund verified with payment provider | Finance, customer relationship |

**Not every integration must use every event.** Each listed name is a *proposed* contract whose authoritative owner and external evidence requirements must be specified before implementation. In particular, pledges, payment confirmations, campaign funding, shipment and delivery may first arrive as third-party assertions; the responsible RustCloud context must validate the applicable receipt or trusted provider response before recording its own fact. The relevant Bounded Context owns its state and authoritative events; an external crowdfunding platform may be authoritative for its own platform transactions but not for unrelated RustCloud domain outcomes. Published cross-context events require versioned mappings and authorized producers.

Suggested **NATS routing subject** convention (proposed transport addresses, not CloudEvents JSON `subject` values or guaranteed deployed event contracts; Chapter 09 governs routing, permissions and schema mapping):

```text
rustcloud.campaign.campaign.published.v1
rustcloud.campaign.pledge.payment-confirmed.v1
rustcloud.provisioning.device-build.certified.v1
rustcloud.fulfillment.device.delivery-confirmed.v1
rustcloud.onboarding.business-block.activated.v1
rustcloud.services.service-agreement.accepted.v1
```

An illustrative CloudEvents 1.0 JSON event using the Chapter 09 envelope profile (identifiers and causation are examples, not evidence of an actual deployment). Here the JSON `subject` is the affected device build, **not** a NATS routing subject:

```json
{
  "specversion": "1.0",
  "id": "evt-example-001",
  "source": "rustcloud.provisioning",
  "type": "rustcloud.provisioning.device-build.certified.v1",
  "subject": "device-build/build-123",
  "time": "2026-12-02T12:00:00Z",
  "datacontenttype": "application/json",
  "tenantid": "infochain",
  "correlationid": "pledge-456",
  "data": {
    "build_id": "build-123",
    "hardware_profile": "rustcloud-ready-v1",
    "software_manifest_id": "sbom-123",
    "certification_profile": "infochain-certified-v1"
  },
  "causationid": "cmd-certify-build-123"
}
```

Here `correlationid` groups the associated acquisition-to-provisioning journey, while `causationid` refers to the immediate certification request; neither establishes the identity of a payer or transfers hardware ownership. The publisher must verify the certification result and retain protected source evidence. No payment details, government identity documents, delivery addresses, customer documents or secrets should appear on broadly subscribed business-event subjects. Share only necessary identifiers and secure references. Use a transactional outbox or equivalent consistency safeguard for committed campaign and rental-related facts, confirmed JetStream publication, and consumer-side deduplication committed alongside local state changes (Chapter 09). Payment, refund, pledge and delivery providers require separate verification and provider-supported idempotency keys or reconciliation; broker redelivery must never create a second financial transaction or falsely claim shipment. Apply schema evolution, retention limits, tenant-scoped permissions and auditable replays.

## Scraping, Research and LLM Roles

**Research and scraping tools** may monitor EU SME requirements, European privacy and cybersecurity guidance, local market demand, public comments, comparable product positioning, user-requested features, official hardware pricing and permitted public references. They must comply with applicable law, site terms, rate limits and data minimization; respect restricted access and do not bypass anti-bot controls. Preserve source URLs, dates and evidence provenance; distinguish verified facts from speculative marketing claims.

**LLM assistants** can produce multilingual EU-market campaign drafts and explain deployment tradeoffs in plain business language; they can draft the campaign page, transform validated product capabilities into customer-readable benefits, summarize feedback themes, prepare FAQ answers, suggest segmentation, and assemble optional service proposals. They must not invent specifications, delivery dates, certifications, customer endorsements or guaranteed business outcomes.

**Deterministic guardrails** must control externally visible promises, pricing, discounts, refunds, customer access, personal-data processing, published product claims and contractual commitments. Humans approve such decisions. The learning system may propose company-specific improvements, but cannot silently rewrite policies or use confidential customer data without a valid purpose and authorization.

## Campaign Acquisition as a Candidate Business Building Block

The crowdfunding acquisition model can be connected to the [Marketplace Business Model](27-Marketplace-leverage.md) for discovery and matching, the [Tender Preparation Model](25-tender-preparation.md) for formal B2B proposals, and the [BOBEX Specialization](26-BOBEX-specialization-of-tender-preparation.md) when marketplace leads become requests for quotations. These are **compositions and specialized uses of capabilities**, not an assertion that the crowdfunding context inherits tender preparation in every situation.

A campaign-originated customer might become a qualified business lead, then request a tailored proposal, then accept installation services. Campaign acquisition qualifies as a Business Building Block only when its business responsibility, owning context, authoritative transitions, interfaces and governance are explicitly specified; a marketing page or campaign tool alone does not qualify. Each context owns its own terminology and authoritative transitions. NATS carries the facts; DDD preserves their meaning; OIDC and guardrails authorize operations; AI helps explain and prepare work.

## Risks and Commercial Validation

Before launching, establish hardware prototype readiness, component sourcing and lead times, relevant CE conformity assessments, security-update and vulnerability processes, country-by-country distribution readiness, EU consumer/warranty requirements, international fulfillment, VAT/taxes, refunds, software-license compliance, support staffing and a credible contingency plan. A crowdfunding pledge can create real fulfillment obligations and is not risk-free working capital.

Use a transparent budget covering **hardware, packaging, certification, shipping, taxes, platform/payment fees, expected returns, warranty reserves, onboarding effort and post-delivery support**. Kickstarter specifically advises budgeting for shipping and packaging, taxes and platform/payment-processing charges; its own creator guidance details fulfillment difficulties.

Proposed measurement framework:

| Question | Measurement |
| --- | --- |
| Did the market understand the offer? | Qualified interest / campaign visits; interview insights |
| Did the campaign create prospective customers? | Opt-in business leads, pilot requests, segment mix |
| Could we deliver economically? | Actual cost per shipped device, warranty reserve, on-time delivery |
| Did users adopt RustCloud? | Successful onboarding, active Business Blocks, customer satisfaction |
| Did services become viable? | Optional paid onboarding uptake, service gross margin, retention |
| Did we learn something reusable? | Approved product improvements tied to verified evidence |

**Decision gates:** Launch only after a working demonstration and credible fulfillment plan; expand only after device delivery and support costs are observed; scale service offerings only after actual customer conversion data exists.

## European Product and Cybersecurity Compliance

When placing a RustCloud-branded device on the EU market, Infochain must assess the applicable legal requirements **for the actual device and intended use**, including applicable CE-related legislation, product safety, electrical and radio equipment rules where relevant, WEEE/battery obligations where relevant, VAT, consumer rights and warranty obligations.

The EU **Cyber Resilience Act (Regulation (EU) 2024/2847)** creates product cybersecurity requirements for many hardware/software products with digital elements. Its vulnerability/incident reporting obligations began applying on **11 September 2026**, while its principal obligations generally apply from **11 December 2027**. The compliance plan must be reviewed against delivery dates and the applicable roles of manufacturer, importer and distributor; conformity claims should not be made prematurely.

Personal data protection and product cybersecurity are related but separate legal workstreams. Crowdfunding or open-source licensing does not remove either set of obligations.

**EU official references:**

- European Commission, GDPR applicability and controller/processor roles: <https://commission.europa.eu/law/law-topic/data-protection/information-business-and-organisations/application-gdpr_en>
- European Data Protection Board, international transfers for SMEs: <https://www.edpb.europa.eu/sme/be-compliant/international-data-transfers_en>
- European Commission, Cyber Resilience Act: <https://digital-strategy.ec.europa.eu/en/policies/cyber-resilience-act>
- EU Regulation 2016/679 (GDPR): <https://eur-lex.europa.eu/eli/reg/2016/679/oj>

## Funding and Legal Classification

This chapter proposes **reward-based crowdfunding for evaluation and rental pilots**, not device pre-orders, equity crowdfunding, transferable securities or investor returns. The EU European Crowdfunding Service Providers Regulation (EU) 2020/1503 primarily addresses investment- and lending-based crowdfunding for business; a reward-based campaign has a different regulatory profile but still needs review of applicable consumer, tax, platform, privacy and product laws. Infochain should obtain jurisdiction-specific advice before launch.

**Further references:**

- Kickstarter, *Setting Your Campaign Goal*: <https://updates.kickstarter.com/kickstarter-lessons/setting-your-campaign-goal/>
- Kickstarter, *From Funded to Delivered*: <https://updates.kickstarter.com/from-funded-to-delivered-a-creators-guide-to-fulfillment/>
- European Commission, *Crowdfunding policy*: <https://finance.ec.europa.eu/financial-markets/financial-markets-policy/securities-markets/crowdfunding_en>
- EU Regulation 2020/1503: <https://eur-lex.europa.eu/eli/reg/2020/1503/oj/eng>

## Mandatory Architecture and Commercial Rule

> **EU-first crowdfunding is a means to demonstrate customer-controlled, privacy-conscious business computing and establish a voluntary customer relationship, not a mechanism to restrict open-source software freedoms or assert automatic GDPR compliance.** The RustCloud appliance is a delivery vehicle; the durable business value comes from independent Business Building Blocks, customer-owned data, transparent licensing, and optional Infochain-certified integration and support. Every campaign promise must be evidence-based, deliverable and traceable to an accountable business owner.


## Chapter Boundaries and Acceptance Criteria

This chapter owns the **crowdfunding customer-acquisition model**: demand validation, campaign promises, hardware fulfillment, customer onboarding and optional services. It does not duplicate the normative rules in [Chapter 09 — Architecture Layers](09-Architecture-layers.md), [Appendix X001 — License-Aware Business Blocks](x001-appendix.md), or [Appendix X002 — Privacy by Design](x002-appendix.md).

Before a campaign is announced, Infochain should demonstrate: (1) a working representative hardware and software configuration; (2) documented deliverables, exclusions and support options; (3) a verified regional compliance and fulfillment plan; (4) privacy/erasure handling for customer and backer data; (5) authorized and evidence-backed campaign claims; and (6) a measurable path from campaign interest to voluntary customer adoption.
