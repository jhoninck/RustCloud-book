# Chapter 9 — Architecture Layers

*RustCloud — The Open Business Cloud*

**Copyright © 2026 Infochain N.V. and respective contributors.**  
**License:** [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/)

---

## 9.1 Before Choosing Products, Define the Architecture

RustCloud is intended to grow into a broad, continuously improving ecosystem of business software. That ambition creates a risk: a growing collection of useful applications can become an unmanageable collection of unrelated technologies.

The way to avoid this is **not** to select products first and invent an architecture around them afterward. We begin by separating the responsibilities of the system, deciding which kinds of services each part must provide, and identifying the boundaries that must remain stable when individual products change.

At this stage, we are defining a *logical architecture*. We are not choosing a hypervisor, a database, a file server, a user-interface framework, or a particular application.

The architecture should answer three questions:

1. **What does the organization need to accomplish?**
2. **What software capabilities support that work?**
3. **What technical resources allow that software to operate?**

These questions lead to three layers: **Business**, **Application**, and **Infrastructure**. Each layer has a corresponding **service layer** that exposes its capabilities in a controlled way.

## 9.2 The Three-Layer Model

```text
                  People, organizations and partners
                                |
                    BUSINESS SERVICE LAYER
              Capabilities, contracts and workflows
                                |
                         BUSINESS LAYER
             Business processes, rules and outcomes
                                |
                   APPLICATION SERVICE LAYER
              Stable interfaces to software functions
                                |
                       APPLICATION LAYER
             Applications, integrations and AI tools
                                |
                 INFRASTRUCTURE SERVICE LAYER
             Standardized access to technical resources
                                |
                     INFRASTRUCTURE LAYER
              Compute, storage, network and devices
```

The diagram describes **responsibilities and interfaces**, not a requirement for six physical servers, six processes, or six separate products.

A *layer* contains responsibilities. A *service layer* describes how those responsibilities are made available to consumers without requiring those consumers to understand internal implementation details.

The direction of dependency matters. A business workflow should be able to request a capability without having to know which application implements it. An application should be able to request storage without having to know how the storage hardware is installed.

## 9.3 The Business Layer: What the Organization Does

The **Business Layer** describes the work of an organization independently of the software currently used to perform it.

It includes:

- Business processes and their desired outcomes.
- People, teams, customers and external participants.
- Roles, responsibilities and approval authority.
- Business rules, policies and contractual obligations.
- Information that the organization needs to create, use and retain.
- Measures of success, such as turnaround time, quality and customer satisfaction.

Consider a supplier responding to a customer's request for a quotation. The business activity is not *opening a particular program*. It is evaluating a request, establishing requirements, calculating a defensible price, preparing an offer, obtaining the necessary approval and responding to the customer.

That business process exists whether the company uses a spreadsheet, a specialized quoting system or an AI-assisted tool.

**Boundary rule:** The Business Layer defines what must be achieved and who is accountable. It does not specify which software product, programming language or infrastructure technology must implement the work.

## 9.4 The Business Service Layer: What the Organization Offers or Requests

The **Business Service Layer** expresses business capabilities through clear, reusable service contracts.

Examples of business services might include:

- Register a customer inquiry.
- Prepare a quotation.
- Approve a commercial offer.
- Retrieve an authorized customer document.
- Record a support request.
- Request a report on outstanding opportunities.

Each service needs a description that business participants can understand:

| Contract element | Question to answer |
|---|---|
| Purpose | What business outcome does the service provide? |
| Input | What information must be supplied? |
| Output | What result will be returned or produced? |
| Authority | Who may request, review or approve it? |
| Rules | Which business policies must be respected? |
| Evidence | What must be recorded for accountability? |
| Failure | What happens when the service cannot be completed? |

A business service does not automatically imply a remotely accessible web API. It may be initiated through a user interface, an approved automated workflow, or an external integration. The essential point is that its **meaning and obligations remain stable** as underlying applications evolve.

**Boundary rule:** The Business Service Layer describes the promise made to a business user. It should not expose internal database tables, vendor-specific functions or infrastructure configuration.

## 9.5 The Application Layer: How Software Supports the Work

The **Application Layer** contains software that performs or assists with business activities.

It may include:

- Document and file applications.
- Communication and collaboration tools.
- Customer and sales applications.
- Accounting and business-system integrations.
- Search and knowledge-management tools.
- AI-assisted analysis and automation.
- Utilities and supporting software components.

Applications can be developed within RustCloud, integrated from an existing open-source project, or provided by a third party. Their ownership, license and technology choices may differ.

This is especially important for an open-source ecosystem. We should not assume that one organization can or should reimplement every useful application. Nor should a useful application be rejected simply because its internal design differs from the rest of the platform.

The architecture instead asks whether the application can fulfill a defined service contract safely, reliably and maintainably.

**Boundary rule:** The Application Layer implements software behavior. It should not unilaterally redefine business authority, and it should not require business workflows to depend on its internal data structures.

## 9.6 The Application Service Layer: Protecting the Business from Product Changes

The **Application Service Layer** exposes software capabilities through documented interfaces.

For example, the business service *Prepare a quotation* may need application capabilities to:

1. Obtain the customer's request.
2. Retrieve relevant product information.
3. Calculate pricing according to approved rules.
4. Produce a draft document.
5. Request human approval.
6. Record the result.

Different applications may implement those capabilities over time. The service interface provides a stable boundary so that one application can be improved, replaced or supplemented without forcing every related business workflow to be rewritten.

An application-service contract should specify such matters as:

- Inputs and outputs, including data formats and validation.
- Identity, authorization and tenant context.
- Error behavior and timeouts.
- Compatibility and versioning.
- Event definitions and audit requirements.
- Privacy obligations and permitted data transfers.

An interface is not necessarily a network endpoint. It may be an internal Rust trait, a local protocol, a message contract or a documented web API. We will choose mechanisms later, when the product and implementation requirements are better understood.

**Boundary rule:** Software capabilities may be exposed to other applications, but application internals should not become permanent dependencies of the whole ecosystem.

## 9.7 The Infrastructure Layer: What Software Needs to Run

The **Infrastructure Layer** provides technical resources without determining business behavior.

Its responsibilities include:

- Computing resources.
- Persistent storage and backup media.
- Networking and connectivity.
- Execution environments and isolation.
- Time, identity-related platform primitives and cryptographic facilities.
- Hardware monitoring and resource availability.
- Operational facilities needed to maintain reliable execution.

Infrastructure can be local, remote or distributed. The business architecture should not depend on these distinctions unless a requirement specifically calls for them—for example, a restriction on where personal data may be processed.

**Boundary rule:** Infrastructure provides reliable technical capabilities. It must not be the place where sales approvals, customer permissions or quotation rules are hidden.

## 9.8 The Infrastructure Service Layer: Stable Technical Capabilities

The **Infrastructure Service Layer** offers controlled access to infrastructure capabilities.

Examples include requests to:

- Allocate a defined amount of computing capacity.
- Read or store an authorized object.
- Create a recoverable checkpoint.
- Establish a protected connection.
- Obtain service-health information.
- Execute a defined workload under specified resource limits.

These services need operational contracts, such as availability expectations, access controls, retention limits, resource quotas, monitoring, error handling and recovery behavior.

A higher layer should not need to know the device model, location or internal configuration of the infrastructure providing the service, unless those characteristics are themselves part of the service contract.

**Boundary rule:** Applications consume infrastructure through explicit interfaces and policies rather than relying on undocumented host access or hardcoded environmental assumptions.

## 9.9 Cross-Cutting Requirements Are Not a Fourth Business Layer

Some obligations apply across all three layers. They should be designed consistently, but we should not disguise them as a fourth layer with unclear ownership.

These include:

**Security.** Authentication, authorization, isolation, protection against abuse and secure operation must be enforced at the relevant boundaries.

**Privacy and GDPR.** Data purposes, minimization, access, retention, lawful processing and the location of relevant processing activities must be understood from the business process down to the technical execution environment.

**Accountability and auditability.** Important decisions and actions must be traceable to authorized actors and verifiable events.

**Quality and maintainability.** Interfaces must be testable; failures must be observable; changes must undergo unit, integration, regression and acceptance testing appropriate to their risks.

**Portability and interoperability.** The ability to exchange information or replace an implementation should be designed into the service contracts where feasible.

**Operational continuity.** Each service needs an explicit understanding of what happens when an underlying component becomes unavailable.

These are architectural requirements. We will later translate them into controls and acceptance tests, rather than merely attaching labels such as “secure” or “GDPR-compliant” to the platform.

## 9.10 A Business Example Without Selecting a Product

Return to the quotation process. At this stage, we can describe it without choosing an application:

| Layer or interface | Responsibility in the quotation example |
|---|---|
| Business Layer | Decide whether and how to respond to a customer inquiry |
| Business Service Layer | Offer a governed *Prepare and Approve Quotation* capability |
| Application Layer | Provide document, information-retrieval, calculation and drafting functions |
| Application Service Layer | Define stable interfaces for those software functions |
| Infrastructure Layer | Provide execution, storage, connectivity and protection |
| Infrastructure Service Layer | Expose those resources through controlled technical contracts |

This decomposition helps locate change. If the quotation template changes, we should not need to alter infrastructure. If a document editor changes, we should not need to redefine who is authorized to approve a price. If storage is replaced, the quotation workflow should remain understandable and testable.

The same reasoning applies to file management, customer support, internal knowledge and other business capabilities.

## 9.11 What Good Layering Does—and Does Not—Guarantee

Clear boundaries can support:

- Replacing one implementation without redesigning the whole system.
- Integrating open-source applications under common contracts.
- Reusing capabilities across several business processes.
- Isolating security-sensitive functions.
- Testing components independently and together.
- Making responsibilities visible to developers, maintainers and reviewers.

But layering by itself does **not** guarantee good performance, low cost, security, legal compliance or effortless interoperability.

Poorly designed interfaces can simply move complexity from one place to another. Excessive abstraction may make simple operations difficult to understand. Some features legitimately cross layer boundaries and require coordinated changes.

The goal is therefore **useful separation of responsibilities**, not the maximum possible number of layers or interfaces.

## 9.12 Questions We Must Answer Before Choosing Products

A sound architecture should survive contact with real software. Before choosing technologies, we need to study the behavior and constraints of existing products.

The next investigation should ask:

1. Which business services are already implemented well by established open-source applications?
2. Which application capabilities are reusable without major modification?
3. Where do existing products expose useful, stable interfaces?
4. Which internal assumptions make integration or replacement difficult?
5. Which requirements are missing, and can those gaps be closed through extensions rather than rewrites?
6. What do the products' licenses, release practices and contributor communities allow?
7. Can a product fit within our security, privacy, testing and maintainability requirements?

We should answer these questions with product evidence, not architectural enthusiasm.

## 9.13 Stop Here: Learn from Existing Software

This chapter has intentionally avoided choosing the technical stack. That is not an omission; it is the method.

We now have a vocabulary for discussing business responsibilities, application capabilities and infrastructure services without confusing them.

**The next step is to examine an existing, mature open-source platform—starting with Nextcloud.** We will study what it does, how its applications and interfaces are organized, which choices have helped its ecosystem grow, and which constraints a future RustCloud platform should understand before considering integration or replacement.

Only after that study should RustCloud decide which products to adopt, which interfaces to standardize and which components genuinely need to be developed.

> **Define the responsibilities first. Study existing products second. Select technologies third. Implement only after the reasons are clear.**

---

*This chapter describes the intended architectural principles of RustCloud, not a claim that the system or its interfaces have already been implemented.*

*Original text © 2026 Infochain N.V. and respective contributors. Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).*
