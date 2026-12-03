# Chapter 12 — The Risks of AI as Software as a Service

## Energy Availability, Compute Scarcity, and the Centralization of Artificial Intelligence

**RustCloud — The Open Business Cloud**  
**Copyright © 2026 Infochain N.V. and respective credited contributors**  
**License:** [Creative Commons Attribution–ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/)

> **The strategic question is not whether cloud AI is useful. It is whether businesses should become entirely dependent on distant providers for the electricity, computing capacity, data access, and commercial terms required to operate their intelligence systems.**

## 12.1 Introduction: AI Has a Physical Foundation

AI is often presented as a service that appears instantly in a browser, a mobile application, or a software API. The user enters a request; the service produces an answer. The experience can make computing appear limitless and location-independent.

But the underlying system is physical. Models are trained and operated on processors built from specialized semiconductors. Servers require electricity, networking, cooling, spare parts, buildings, and people. Providers depend on access to manufacturing capacity, utility connections, financial capital, and legal permission to operate.

The **AI Software-as-a-Service (AI SaaS)** model hides much of this complexity from customers. That convenience is valuable. It also concentrates operational decisions in organizations that the business does not control.

This chapter examines three related risks:

1. **Energy availability risk:** will sufficient, affordable electricity be available where AI infrastructure is concentrated?
2. **Compute availability risk:** will suitable AI capacity remain accessible at predictable prices and performance?
3. **Centralization risk:** what happens when relatively few suppliers control the infrastructure, models, interfaces, and commercial relationships on which businesses depend?

We also consider privacy, resilience, economic risk, and the trade-offs of local AI. These risks are not proof that SaaS is a bad model. They are reasons to preserve architectural choice.

## 12.2 What AI SaaS Centralizes

Conventional SaaS already centralizes software operation, updates, identity integrations, and data hosting to some degree. AI SaaS adds further dependencies because the model itself may be accessible only through a provider's API.

A business may depend on several external layers at once:

| Layer | Possible dependency | Consequence of disruption |
|---|---|---|
| Electricity | Data-centre power supply and grid connections | Capacity reduction or higher operating costs |
| Semiconductors | Specialized accelerators and memory | Scarce compute or restricted model choices |
| Cloud infrastructure | Regional GPU clusters, storage, and networking | Outages, quotas, latency, or regional unavailability |
| Foundation model | A particular model family or hosted API | Changed performance, terms, features, or pricing |
| Application platform | Proprietary workflow and integration interfaces | Difficult switching and workflow interruption |
| Business data | Provider-controlled storage or processing | Increased governance and portability obligations |
| Commercial terms | Subscription, token, or API pricing | Budget uncertainty and negotiating asymmetry |

When several layers are supplied by the same corporate group, an outage, policy change, or pricing decision can affect many customers simultaneously. This is a **common-mode dependency**: apparently separate applications may actually share the same underlying point of failure.

## 12.3 Energy Availability Risk: AI Depends on the Electricity System

The International Energy Agency (IEA) reported that data centres consumed approximately **485 terawatt-hours (TWh) in 2025**. Its 2026 projections anticipate roughly **950 TWh by 2030**, close to a doubling. These figures concern **data centres as a whole**, not AI alone; AI is a major driver of the projected growth, but conventional cloud services and other computing also consume electricity.[^iea-2026]

These are global projections, not a prediction that every region will run short of electricity. Electricity constraints are geographically uneven. A country may produce sufficient energy in aggregate yet lack transmission, substations, transformers, or local grid capacity at the site where a data centre wants to expand.

### Why power availability becomes a business risk

Large AI facilities require high and relatively continuous power capacity. Building computing facilities can be faster than securing some of the grid connections and equipment needed to energize them. The IEA identifies grid connection queues and delayed access to electrical equipment as material constraints on infrastructure expansion.[^iea-power]

The consequences can include:

- **Longer deployment timelines:** new AI capacity may not arrive when forecast.
- **Higher costs:** expensive grid access, electricity contracts, and backup power can flow into service prices.
- **Geographic concentration:** expansion may gravitate toward regions with available power rather than regions closest to the users or data.
- **Reduced resilience:** concentration in a few energy-constrained locations can increase correlated failure exposure.
- **Environmental trade-offs:** faster expansion may increase electricity demand and local water or cooling pressures, depending on facility design and location.

It is important to separate **energy consumed**, measured in kWh or TWh, from **power capacity**, measured in kW, MW, or GW. A facility can be energy-efficient per request and still have a large total electricity footprint if its workload grows quickly.

### Efficiency is not the same as availability

Hardware and model efficiency can improve dramatically. Quantization, smaller specialized models, caching, batching, and better accelerators can lower computation per request. Nevertheless, greater demand may offset efficiency gains. Falling cost per inference can also increase total usage.

**RustCloud design implication:** choose models and workloads based on actual business needs. Avoid making essential workflows depend exclusively on a remote inference service whose power-related capacity and prices are outside the customer's control.

## 12.4 Compute Availability Risk: Owning a Subscription Does Not Guarantee Capacity

An AI SaaS subscription is not the same thing as owning dedicated processors.

Even when an API is commercially available, customers may encounter:

- requests-per-minute or token-per-minute limits;
- unavailable or restricted high-performance model tiers;
- queues and latency variations during peak demand;
- service-level exclusions and regional limitations;
- changes in model availability, supported context size, or API behavior;
- sudden increases in demand for specialist hardware;
- business continuity problems if the customer cannot run the workload elsewhere.

These risks are particularly important when AI moves from occasional experimentation to a **production dependency**. An employee waiting for an occasional answer is inconvenient; a quotation system that cannot prepare bids before a deadline can directly affect revenue.

### The supply chain behind AI capacity

The supply chain extends beyond purchasing a GPU. Advanced semiconductor manufacturing, packaging, high-bandwidth memory, high-speed interconnects, cooling, and systems integration can each become constraints. A shortage at one point can limit usable end-to-end capacity.

The OECD's 2026 study of AI markets identifies concentration and high barriers to entry at the hardware, cloud infrastructure, and foundation-model layers.[^oecd-markets]

This does **not** mean all AI compute is scarce everywhere, or that each business needs a frontier-scale training cluster. Many small and medium-sized companies primarily need reliable *inference* for document search, summarization, extraction, classification, customer support, and quotation preparation. These are often candidates for smaller, local, or task-specific models.

### Distinguish training, fine-tuning, and inference

| Workload | Typical characteristics | Possible RustCloud approach |
|---|---|---|
| Frontier model training | Enormous datasets and compute requirements | Not part of the appliance MVP |
| Specialist fine-tuning | Model-specific compute, data preparation, evaluation | Optional and tightly controlled |
| Retrieval-augmented generation | Local document indexing plus inference | Strong candidate for local execution |
| Routine inference | Repeated business tasks and predictable latency needs | Primary local-AI target |
| Very large or exceptional tasks | May exceed local memory or performance | Optional external compute with approval |

**RustCloud design implication:** reserve predictable local capacity for the tasks on which daily operations depend, and treat external compute as a deliberate extension rather than the only execution environment. Local AI is local *inference and governed processing*, not a claim that the appliance trains foundation models. RAG retrieves authorized evidence at request time; fine-tuning changes model parameters and requires a separately approved data and licensing assessment. Optional external inference must be visible to the customer and subject to applicable transfer, processor, confidentiality and authorization controls (Chapters 21 and X002).

## 12.5 Centralization Risk: More Than a Question of Market Share

AI markets have several reinforcing forms of concentration.

**Infrastructure concentration.** Building large data centres and advanced computing networks requires substantial capital and long lead times. Established providers can spread their investment across many services.

**Model concentration.** Training frontier systems is expensive, while access to proprietary models may be governed by provider-specific APIs and terms. Smaller firms can build valuable applications without owning a frontier model, but may inherit its owner's business decisions.

**Distribution concentration.** Productivity suites, mobile platforms, cloud marketplaces, and developer tools provide established routes to customers. AI functions bundled into those products may be easier to adopt than independent alternatives.

**Data and feedback concentration.** Access to proprietary data, usage patterns, and customer distribution can reinforce advantages, although privacy rules and contractual limitations constrain how data may be used.

**Financial concentration.** A small number of firms can sustain very large infrastructure investments and strategic partnerships that smaller competitors cannot easily match.

The OECD warns that these characteristics can create durable market power and switching barriers. The European Commission has also investigated competitive conditions in cloud computing, including portability and interoperability.[^oecd-markets][^eu-cloud]

### Why this matters to smaller European companies

The centralization risk is not only the price of an AI call. It is the possibility that a company progressively places its business processes inside a technology ecosystem it cannot realistically replace.

Examples include:

- A quotation process written around one vendor's proprietary agent interface.
- A document archive with no reliable export of structure, permissions, and metadata.
- An accounting integration that cannot be reproduced without the original provider.
- Business knowledge held in a closed retrieval or vector-search system.
- A workflow that fails if a model API is withdrawn or significantly changed.

A subscription can remain inexpensive while the *cost of leaving* becomes very high. In that case, the provider has leverage over future prices and operating conditions.

**RustCloud design implication:** use portable business data, explicit service contracts, versioned interfaces, open formats, and replaceable inference backends wherever practical.

## 12.6 Data Sovereignty and GDPR: Location Alone Is Not Enough

Data sovereignty is often reduced to the question, *Where is the server?* That question matters, but it is insufficient.

For personal data, a GDPR assessment must also address the roles of controllers and processors, purposes of processing, access rights, subprocessors, international transfers, retention, deletion, incident response, and security measures. Hosting in the EU is valuable but does not by itself establish GDPR compliance.

AI introduces additional concerns: prompts may contain personal or confidential information; retrieval systems may expose documents beyond a user's authorization; logs may reproduce sensitive material; and model-provider terms may affect data handling.

A well-designed local-first solution can reduce unnecessary external disclosure. Yet local processing still requires access control, patching, backups, auditability, breach procedures, and GDPR governance. **Local is not automatically secure, legal, or sovereign.**

For RustCloud, sensitive business documents should remain local by default. Any external AI call should be governed by clear permissions, minimization rules, contracts where applicable, and a visible audit trail.

## 12.7 Availability and Business Continuity: Cloud Outages Versus Local Failures

Cloud and local infrastructure have different failure profiles.

A large cloud provider can offer sophisticated redundancy across facilities and regions. A single local appliance can fail because of a power outage, disk defect, theft, fire, damaged network connection, or administrative mistake.

Conversely, an appliance may continue serving local users during an internet disruption that makes remote SaaS unavailable. But remote users may still lose access, and any process depending on external services may stop.

**Neither architecture is inherently disaster-proof.** Recovery depends on engineering, monitoring, backup integrity, spare capacity, and operational procedures.

RustCloud's intended baseline is therefore not expensive, always-on disaster recovery for every customer. The more economical option is local operation with **optional encrypted remote backup and restoration to a standby machine**, using honest recovery-time and recovery-point expectations.

## 12.8 The Economics of Usage-Based AI SaaS

Cloud AI can be inexpensive for an occasional user. The financial picture changes when inference becomes embedded in frequent automated workflows.

A rough annual cost model is:

```text
Annual SaaS AI cost =
    subscription fees
  + API requests or token charges
  + data transfer and storage charges
  + integration and operational costs
  + expected cost of disruption and switching
```

A corresponding local-AI model is:

```text
Annual local AI cost =
    appliance rental and support
  + incremental electricity
  + maintenance, updates and model management
  + optional backup and external compute
  + expected cost of local failures
```

These are **cost categories**, not proof that the local solution is cheaper. Workload frequency, model quality, latency, power use, capital utilization, and staffing change the result.

For illustration, a workload using an additional **40 watts** for **2,000 hours per year** consumes **80 kWh** of incremental electricity. This is only an arithmetic example, not a measurement of the Ryzen appliance. Real consumption includes idle draw, storage, networking, cooling, and varying inference load. The correct comparison must be measured per completed business task, not per theoretical token alone.

An appliance already required for files, identity, and other services may be able to run small AI workloads on spare capacity. That is a potential economic advantage, but only when the hardware genuinely has capacity available and the incremental energy and operating costs are counted.

## 12.9 A Risk Matrix for AI-Dependent Business Workflows

| Risk | SaaS-only exposure | Local-first exposure | Mitigation |
|---|---|---|---|
| Grid or data-centre energy bottleneck | Shared regional capacity constraint | Local electricity and appliance power constraint | Efficient models, measured power budget, optional fallback |
| Specialized compute shortage | Quotas, price and capacity changes | Limited local performance and memory | Fit workload to model; make execution backend replaceable |
| Provider concentration | Vendor dependency and lock-in | Smaller ecosystem and integration burden | Open interfaces, export, upstream contributions |
| Internet outage | Remote AI unavailable | Local users may continue, remote users affected | Local inference, offline-capable clients, network resilience |
| Local appliance failure | Cloud may remain online | Customer site unavailable | Verified backups and standby restoration |
| Sensitive-data exposure | External processing and transfer questions | Local security and governance obligations | Least privilege, encryption, contracts, audits |
| Price volatility | API and subscription changes | Electricity, hardware, support changes | Cost monitoring and scenario planning |
| Model obsolescence | Provider may replace or retire models | Local model requires maintenance and updates | Model registry, evaluation, migration tests |

The goal is not to eliminate every risk. It is to avoid the **unnecessary concentration of all risks in a single dependency**.

## 12.10 Why RustCloud Chooses a Local-First Option

RustCloud's local-first strategy is a response to these risk categories, not an assertion that centralized cloud infrastructure has no value.

A business can keep its everyday applications, files, identity, document retrieval, and routine AI inference on its own premises, using a managed appliance. It can select external services when they provide a clear benefit, such as a larger model, specialized computation, remote access, or backup storage.

This creates several architectural requirements:

1. **Local operation by default.** Essential workflows should not require constant contact with an AI SaaS provider.
2. **Portable data.** Files, metadata, configuration, and business records need documented export and restore paths.
3. **Replaceable models.** Applications should not embed business logic in a single proprietary model API.
4. **Transparent resource allocation.** AI inference must not starve file services, identity, backups, or essential user workflows.
5. **Customer-controlled permissions.** AI agents use explicit authorization and must not silently expand access to private data.
6. **Optional cloud services.** Backups and specialist compute are services chosen on business and financial grounds.
7. **Measured outcomes.** Evaluate latency, energy per task, model accuracy, total cost, and operational reliability.

These are requirements for further design and testing. They are not claims that the MVP already implements them.

## 12.11 Where the Improvement Marketplace Fits

RustCloud's Improvement Marketplace can reduce a different form of centralization: the concentration of software change inside a single vendor's development organization.

A customer who needs a better document extractor, a wholesaler pricing connector, or a sales workflow should be able to propose and sponsor an improvement. Developers can implement it using Rust and AI-assisted tools, while independent reviewers verify the results.

Approved improvements can then be distributed across compatible RustCloud installations rather than being developed repeatedly by each customer.

This mechanism must have firm boundaries. Shared code is not permission to share customer data. Every contribution needs licensing review, unit tests, regression tests, security checks, appropriate independent acceptance testing, and controlled rollout.

The marketplace provides a possible answer to vendor concentration through **open participation and verified interoperability**, not through uncontrolled software installation.

## 12.12 Case Study: A Bobex Quotation Workflow

Consider a small company that receives quotation requests through Bobex. Its workflow may involve interpreting a lead, checking authorized wholesalers' availability and prices, consulting historical purchases, generating a draft proposal, and obtaining salesperson approval.

A SaaS-only implementation could require several external APIs and expose commercial information to multiple providers. It may also become unavailable if a key AI provider or integration fails.

A local-first implementation could keep price history, documents, customer records, and draft generation on the appliance. It would still contact wholesalers to obtain current information and use Bobex only through authorized channels. Such network dependencies cannot be eliminated by local AI.

The quotation calculation itself should follow deterministic pricing, VAT, discount, and margin rules. The model helps interpret requirements and draft explanations; it does not invent price data or submit binding offers without approval.

The business value of this design is not simply privacy. It is **continuity, accountability, and control over a revenue-generating process**.

## 12.13 Energy Responsibility Applies to RustCloud Too

A decentralized or local-first deployment must not claim environmental superiority without measurement.

Many small appliances, each drawing idle power, can sometimes consume more energy per completed task than a highly utilized shared data centre. The opposite may be true for selected workloads when the appliance is already operating and the model is appropriately sized.

RustCloud should therefore report and optimize:

- idle versus active power consumption;
- incremental energy per representative inference task;
- utilization and memory pressure;
- impact on customer premises cooling and noise;
- hardware lifetime, repairability, and replacement;
- software behavior under a defined power budget;
- the additional consumption and security exposure of any optional compute-sharing activity.

If spare appliance capacity is ever offered to an external compute network, that workload must remain subordinate to customer services and require contractual authorization. Revenue from compute sharing should not be assumed in the business case before technical eligibility and net economics are validated.

## 12.14 The Case for Hybrid AI, Not an Anti-Cloud Ideology

The strongest architecture may combine:

- **Local AI** for confidential, frequent, latency-sensitive or revenue-critical work;
- **European cloud services** for selected backup, recovery, and specialized workloads;
- **External models** when independently justified by quality or scale;
- **Open standards and portable interfaces** to retain the ability to change providers.

Cloud infrastructure has advantages in elasticity, geographic redundancy, large-model access, and operational specialization. Local infrastructure has advantages in data control, offline capability, predictable ownership boundaries, and autonomy for appropriately sized workloads.

RustCloud should help customers make that choice explicitly instead of burying it inside an opaque subscription.

## 12.15 Conclusion: Resilience Through Architectural Choice

Energy availability, compute availability, and market concentration are not hypothetical features of AI. They follow from its physical infrastructure and economic organization. Their magnitude will change as technology and markets evolve, but the dependencies remain relevant to procurement and architecture.

The lesson for RustCloud is straightforward:

> **A business should be able to use artificial intelligence without surrendering control of its data, operations, software choices, and future costs to a single remote provider.**

The answer is not to reject SaaS, nor to claim that one appliance can replace the global AI infrastructure. It is to build a **local-first, modular, measurable, and provider-independent platform** in which cloud services are optional extensions rather than unavoidable foundations.

That strategic principle connects the risks of AI SaaS to the architectural choices that the following chapters will examine.

---

## References and Further Reading

[^iea-2026]: International Energy Agency, *Key Questions on Energy and AI* (2026), executive summary. https://www.iea.org/reports/key-questions-on-energy-and-ai/executive-summary

[^iea-power]: International Energy Agency, *Powering Artificial Intelligence* (2026), executive summary; and *Energy and AI* (2025), executive summary. https://www.iea.org/reports/powering-artificial-intelligence/executive-summary ; https://www.iea.org/reports/energy-and-ai/executive-summary

[^oecd-markets]: OECD, *Artificial intelligence markets: Recent developments and competition issues* (2026). https://www.oecd.org/en/publications/artificial-intelligence-markets_d531d73f-en.html

[^eu-cloud]: European Commission, *DMA Review Q&A* (cloud computing market investigations). https://digital-markets-act.ec.europa.eu/about-dma/dma-review-qa_en

**Additional sources:**

- OECD, *AI compute* — https://www.oecd.org/en/topics/ai-compute.html
- European Commission, *Data Act explained* — https://digital-strategy.ec.europa.eu/en/factpages/data-act-explained
- International Energy Agency, *Electricity 2026* — https://www.iea.org/reports/electricity-2026/executive-summary

---

*This chapter describes strategic risks and architectural design objectives. It is not a forecast of inevitable energy shortages, a guarantee of RustCloud performance, or a legal conclusion about any particular provider's GDPR compliance.*

*The CC BY-SA 4.0 license applies to this original book text, subject to the repository license notice. Third-party products, names, quotations and trademarks retain their respective rights.*
