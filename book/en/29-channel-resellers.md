# 29 — Channel Resellers: Telecom Providers, Independent Telecom Shops and Equipment Wholesalers

> **Status:** Proposed commercial and architectural model. This chapter defines intended partner roles and workflows, not existing signed partnerships or guaranteed partner economics.
>
> **Canonical reference:** `00-00-Contents.md` already points to `29-channel-resellers.md`. No change to the index is required.

## 29.1 Purpose: a telecom-led route to European customers

RustCloud should reach European small and medium-sized businesses through partners who already understand **connectivity, service continuity, customer trust and recurring subscriptions**. The primary channel is **telecom service providers and independent telecom shop owners**. Selected **equipment wholesalers** may support procurement, stocking, logistics and reseller enablement.

RustCloud is not positioning itself as another computer to be sold through conventional PC retail. Its value is a **customer-controlled business appliance and a growing set of interoperable Business Building Blocks**: local data and AI capabilities, business workflows, identity, security, ongoing updates and optional professional service.

**Channel role boundary:** A **Channel Reseller** is a contractually authorized telecom-oriented distribution, referral, onboarding or service partner—not automatically the hardware owner, seller of record, qualified technician, support operator or Data Processor. Infochain retains ownership of rented official appliances. **Computer shops and traditional PC resellers are not a target channel** in this strategy. Partners are selected for their telecom/customer-service relationship and capacity to activate, support or supply a recurring business service—not for their skill in selling generic computing hardware.

The first commercial focus is the **EU market**, where local operational control, GDPR responsibilities, data protection and predictable support can be meaningful differentiators. Local installation does not by itself establish GDPR compliance; both Infochain and partners must meet their actual legal obligations.

## 29.2 The three partner roles

| Business role | Primary contribution | Customer relationship | Expected responsibility |
| --- | --- | --- | --- |
| **Telecom Service Provider** | Connectivity, business subscriptions, installation and managed service offerings | Direct business account relationship | Qualify demand, bundle eligible services, provision connectivity, coordinate activation and support |
| **Independent Telecom Shop Owner** | Local access, demonstration, trust, rental referrals and first-line assistance | Local consumer and small-business relationships | Demonstrate, qualify, refer or arrange rentals, help onboard customers and route support requests |
| **Equipment Wholesaler** *(optional)* | Stock availability, fulfilment, logistics and channel access | Typically business-to-business, supplying the channel | Source approved devices, manage inventory and shipment, track serial numbers and returns, enable partner supply |

A wholesaler may introduce new resellers, but it does not automatically become the owner of the end-customer relationship. A telecom shop does not automatically become a hardware technician or Data Processor. For customer onboarding, direct marketing, installation and support, determine controller/processor status **per processing activity**, actual purposes and means, and Article 28 instructions where applicable. A reseller receiving an Erasure Request must route it to the responsible controller under its applicable obligations rather than assume that all customer data can be deleted without an Erasure Decision (Appendix X002).

### 29.2.1 Telecom providers

Telecom providers can offer RustCloud alongside business internet, secure networking, managed connectivity, telephony and continuity services. Their recurring-service experience aligns with RustCloud appliance rental rather than one-off device sales.

Possible offer: **Business connection + RustCloud appliance + activation + optional Infochain-certified maintenance**. The exact bundled services, invoices and responsibilities are contractual decisions.

### 29.2.2 Independent telecom shop owners

These partners already help local people and small firms choose service plans and devices. For RustCloud, the shop can act as a **trusted nearby introduction and onboarding point**, without being expected to maintain Linux, Rust, Kubernetes, models or databases.

A shop needs a short demonstration, a small number of clearly described offers, simple eligibility questions, a reliable ordering process and a direct escalation route. Technical complexity stays in the RustCloud platform and the designated service organization.

### 29.2.3 Equipment wholesalers

A qualifying wholesaler may procure or stock approved networking, compute, storage or appliance hardware for Infochain and its telecom-channel partners. This is business-to-business equipment procurement, not a sale of a RustCloud appliance to an end customer. This role is particularly useful when an EU rollout requires local stock, returns handling and predictable delivery.

The wholesaler may supply **approved device configurations**, but may use an **Infochain-Certified Deployment** designation only for a specifically identified, tested configuration and authorized certification scope; alterations require applicable revalidation. This designation is an Infochain commercial assurance, not a governmental accreditation, a GDPR compliance certificate or an exclusive right to run the open-source software. Any import, manufacturer or distributor duties depend on the real supply chain and applicable EU product legislation.

## 29.3 Why the model is different from PC resale

A conventional PC reseller primarily sells a computing product. The RustCloud channel primarily offers a **working business capability** and a trusted support relationship.

The proposition to a business customer is not “buy a server and learn to administer it.” It is: **rent an Infochain-owned appliance to run your business applications, data and local AI under your governed control, with defined installation and support**. Customer-Controlled Infrastructure refers to control over permitted operations, not legal title to rented hardware or unrestricted control over support credentials, approved image changes or third-party processing.

This channel is intentionally narrow. It should not expand into generic computer retail merely to maximize outlet count.

## 29.4 The commercial LEGO assembly

The physical appliance is an entry point, not the whole product. An offer can combine independently described building blocks:

1. **Hardware Block:** approved appliance, network equipment, power and storage configuration.
2. **Connectivity Block:** internet access, secure remote assistance and optional resilient connectivity.
3. **RustCloud Platform Block:** customer-controlled runtime, deployment and operational interfaces.
4. **Business Block:** CRM, Tender Preparation, Marketplace or other applicable business capabilities.
5. **Intelligence Block:** local LLM inference, governed tools and company-specific knowledge.
6. **Support Block:** activation, software updates, health checks, incident response and optional SLA.

Every block needs a clear owner, dependencies, service scope, license classification and support boundary. A channel offer must identify the contracting rental provider, any seller/agent of record, customer data and access controller, certified configuration/version (if claimed), warranty/support owner, and who may activate, update, replace or recover the appliance. A change to one block should not require redefining the entire commercial arrangement.

This inherits Chapter 09's Business Building Blocks approach and the licensing boundaries in `x001-appendix.md`. Different blocks retain their own license obligations; **technical modularity alone does not determine legal separation of software works**.

## 29.5 Customer journey: simple on the outside, governed inside

The partner-facing workflow should be easy to explain to a non-programmer:

| Stage | Business question | Responsible role | Outcome |
| --- | --- | --- | --- |
| Discover | Is this business interested? | Telecom shop / provider | Lead recorded with appropriate consent or other lawful basis |
| Qualify | Is RustCloud suitable? | Channel partner with Infochain support | Requirements and deployment fit identified |
| Propose | Which solution and services? | Partner / Infochain | Offer prepared, pricing and responsibilities clear |
| Order | Has the customer accepted? | Seller of record | Order and service terms confirmed |
| Supply | Is approved equipment available? | Wholesaler / fulfilment partner | Reserved stock and traceable delivery |
| Activate | Is the deployment ready for use? | Authorized deployment partner | Appliance provisioned, ownership and access confirmed |
| Onboard | Can the customer use the chosen blocks? | Partner / Infochain | User training, baseline configuration and handover |
| Support | Who handles questions and incidents? | Contractually assigned support owner | Ticket, resolution and escalation tracked |
| Improve | Which blocks or service levels add value? | Customer with partner | Optional expansion; no forced lock-in |

**The process is adaptive, not an SAP-style collection of mandatory screens.** A one-person business and a multi-site firm can follow different paths while using the same recognizable business language and events.

## 29.6 DDD Ubiquitous Language

Within the **Channel Sales and Delivery** bounded context, the following terms should mean the same thing across the Business, Application and Infrastructure Layers:

| Term | Definition |
| --- | --- |
| **Channel Partner** | An authorized organization participating in RustCloud distribution or services |
| **Partner Role** | Telecom Service Provider or Independent Telecom Shop as primary Channel Reseller roles; Equipment Wholesaler is an optional upstream supply-chain role, not automatically a customer-facing reseller |
| **Customer Lead** | A possible customer relationship, subject to lawful collection and handling |
| **Customer Opportunity** | A qualified potential sale or deployment |
| **Offer** | A proposed combination of blocks, equipment and services |
| **Customer Order** | Accepted commercial order with defined seller and contractual terms |
| **Certified Device** | Specific device and software configuration confirmed against a documented Infochain testing and support scope; not evidence of statutory certification or exclusivity over licensed software |
| **Device Activation** | Controlled initialization and customer handover of a device |
| **Service Agreement** | Contract defining optional support obligations and service levels |
| **Support Case** | Request for help, incident or maintenance action |
| **Partner Commission** | Contractual compensation attributable to an eligible transaction |

Technical adapters may map external telecom or wholesale vocabulary into these terms, but should not quietly change their meanings.

## 29.7 Canonical business-event messages

Commands request an action; **events report a business fact that has occurred**. Events must be emitted by the responsible domain service after validation and state change, not manufactured by an LLM.

| Event | Producer | Typical subscribers |
| --- | --- | --- |
| `ChannelPartnerRegistered` | Partner Management | Identity, onboarding, audit |
| `ChannelPartnerApproved` | Partner Management | Catalog, distribution, provisioning |
| `PartnerRoleAssigned` | Partner Management | Authorization, partner portal |
| `CustomerLeadRegistered` | Channel Sales | CRM, qualification workflow |
| `CustomerOpportunityQualified` | Channel Sales | Solution configuration, proposal workflow |
| `CustomerOfferPrepared` | Sales/Proposal | Approval workflow, partner portal |
| `CustomerOfferAccepted` | Sales/Order | Order, inventory, fulfillment |
| `CustomerOrderConfirmed` | Order Management | Fulfilment, finance, provisioning |
| `EquipmentReserved` | Inventory | Order Management, deployment |
| `EquipmentDispatched` | Fulfilment | Tracking, partner, customer notifications |
| `DeviceDelivered` | Fulfilment | Activation, warranty administration |
| `DeviceActivated` | Device Management | Support, fleet monitoring, onboarding |
| `CustomerOnboardingCompleted` | Onboarding | Support, customer-success analytics |
| `ServiceAgreementActivated` | Service Management | Support routing, billing |
| `SupportCaseOpened` | Service Desk | Assigned service owner, audit |
| `SupportCaseResolved` | Service Desk | Customer, reporting, quality improvement |
| `PartnerCommissionAccrued` | Commercial Settlement | Partner statements, finance |
| `PartnerCommissionSettled` | Finance | Partner statements, reconciliation |

All names are **proposed contracts** to be validated against existing RustCloud domain terminology before implementation. Event publication may use NATS/JetStream, but the business meaning must not depend on transport technology.

### 29.7.1 Illustrative event envelope

```json
{
  "specversion": "1.0",
  "id": "evt-01",
  "source": "rustcloud.channel-sales",
  "type": "rustcloud.channel.customer-opportunity-qualified.v1",
  "subject": "opportunity/opp-203",
  "tenantid": "tenant-41",
  "correlationid": "journey-203",
  "data": {
    "opportunity_id": "opp-203",
    "partner_id": "partner-17",
    "recommended_offer_type": "business-appliance"
  },
  "time": "2026-12-02T12:00:00Z",
  "datacontenttype": "application/json",
  "causationid": "cmd-qualify-opportunity-203"
}
```

The example follows the Chapter 09 CloudEvents 1.0 profile. The JSON `subject` identifies the commercial opportunity, not the NATS routing subject; routing is governed separately by the published Interface Contract. Its `time` is illustrative (CloudEvents makes `time` optional, although RustCloud expects an occurrence timestamp or a protected, resolvable equivalent); `datacontenttype` identifies JSON data, not a validated domain schema. The `correlationid` groups the channel journey and `causationid` references its triggering command. The example uses references rather than names, emails or contact details. Even pseudonymous references may remain personal data; access, provenance, schema-version policy and retention controls still apply.

## 29.8 Trust, authorization, privacy and AI

- **OIDC:** authenticates named users; partner organization membership, service accounts and delegated rights need separate authorization.
- **Policy guardrails:** enforce tenant isolation, commercial authorization, device activation rights, permitted discounting, stock operations and support access.
- **NATS/JetStream:** transports durable published messages; follow the Chapter 09 outbox, stable event identity, consumer deduplication, acknowledgment and bounded-retry requirements. Replayed messages must not duplicate partner commissions, commercial commitments, appliance activations or customer notifications; reconcile uncertain external outcomes explicitly.
- **LLM assistance:** may explain products, draft proposals, summarize customer requirements and support queries from approved sources; it may not approve a partner, invent stock availability, finalize prices or falsely report device activation.
- **Data minimization:** no unnecessary customer identifiers in events, analytics or AI prompts.
- **Right to erasure:** route requests to the legally responsible Data Controller; coordinate provider and partner Data Holdings, holding-specific Erasure Tasks, verified Erasure Receipts, Article 19 recipients and any narrowly justified Retention Exceptions under `x002-appendix.md`.

Customer-controlled processing on a rented on-premises appliance is the selling point, **not an unsupported promise that on-premises hardware automatically satisfies GDPR**.

## 29.9 Partner economics without premature assumptions

The channel model may support rental referral commissions, activation fees, recurring service revenue and equipment procurement discounts; it does not offer end-customer RustCloud appliance resale margins. **No fixed percentage or exclusivity commitment is assumed here.** Each agreement must explicitly identify:

- Who is seller of record and who invoices the customer.
- Who owns the end-customer relationship and handles privacy requests.
- Which partner can advertise which certifications or trademarks.
- Which party installs, activates, maintains and replaces equipment.
- When a commission is earned, reversible or paid.
- Who bears returns, warranty, payment, stock and customer-service obligations.
- What happens if a partner exits the network or a customer changes provider.

Partners should not gain unnecessary access to customer documents or LLM memories solely because they arranged the appliance rental.

## 29.10 Hardware compliance and open-source boundaries

An EU equipment channel brings obligations beyond ordinary software distribution. Roles such as manufacturer, importer and distributor must be determined for the actual product and supply chain. Depending on the device, relevant requirements may concern CE marking, documentation, traceability, radio equipment, electrical safety, cybersecurity, repair, warranty and national-language information.

Infochain may restrict the use of its **official certification and support trademarks**, and can select who receives its official builds. But recipients' rights under applicable open-source licenses, including AGPLv3 where relevant, remain intact. Certification is not a license to prevent lawful software redistribution.

Relevant source: [European Commission — General Product Compliance](https://europa.eu/youreurope/business/product-rules-compliance/general-product-compliance/index_en.htm); [Blue Guide on EU product rules](https://eur-lex.europa.eu/legal-content/EN/ALL/?uri=uriserv:OJ.C_.2022.247.01.0001.01.ENG).

## 29.11 Pilot and success measures

Start with a **small EU pilot** involving willing independent telecom shop owners, a telecom service provider and, if operationally useful, a selected equipment wholesaler. Validate the business process before expanding geographic reach.

Measure the partner funnel and customer outcomes: qualified leads, accepted offers, activation success, onboarding effort, incidents, support responsiveness, optional service uptake and customer retention. Do not equate partner sign-ups or hardware shipments with satisfied, active customers.

Use feedback from partners to improve the offer and onboarding, with human-reviewed changes to business rules. Company-specific AI learning must remain privacy-controlled and should not produce opaque partner rankings or automated exclusion decisions without proper governance.

## 29.12 Mandatory channel architecture rules

1. **Telecom-first:** the primary channel consists of telecom service providers and independent telecom shop owners; computer shops are not the target channel.
2. **Wholesalers are optional:** equipment wholesalers support supply, stock and channel logistics, with distinct responsibilities.
3. **DDD language:** partner terms and business-event meanings remain recognizable across all three layers.
4. **Composable offers:** hardware rental, connectivity, applications, AI and support remain identifiable commercial offer components. They are not automatically RustCloud Business Building Blocks; only separately governable business capabilities meeting Chapter 09’s domain and interface requirements carry that designation.
5. **Human accountability:** authorization, sales commitments, certification and financial settlements are governed by deterministic services and authorized people, not autonomous LLM assertions.
6. **Customer control:** each business customer retains the rights afforded by software licenses and the data governance required by applicable law.
7. **Traceability:** partners, orders, device serials, activations, support actions and settlements have auditable provenance.
8. **Operational simplicity:** local telecom partners can sell and onboard the service without becoming infrastructure specialists.

## 29.13 Relationship to the RustCloud Book

- **Chapter 09 — Architecture Layers:** Business Building Blocks, DDD and Ubiquitous Language.
- **Chapter 13 — Physical AI Appliance:** the tangible device offering.
- **Chapter 23 — Monitoring and Fleet Management:** operation after activation.
- **Chapter 24 — CRM:** customer and partner relationship management.
- **Chapter 25 — Tender Preparation:** reusable proposals and quotations where applicable.
- **Chapter 27 — Marketplace Leverage:** optional partner catalog, matching and commercial coordination.
- **Chapter 28 — Crowdfunding Option:** acquisition of early customers and possible partner discovery.
- **Appendix X001:** license-aware business-block composition and Infochain commercial services.
- **Appendix X002:** GDPR, privacy-by-design and right-to-erasure requirements.

> **Foundational proposition:** RustCloud is delivered through trusted telecom relationships, not conventional computer retail. Independent shop owners introduce and support local customers; telecom providers contribute connectivity and recurring service capability; selected equipment wholesalers keep approved hardware available. Infochain defines the interoperable platform, certified offerings and support framework.
