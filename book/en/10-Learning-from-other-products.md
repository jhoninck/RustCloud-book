# Chapter 10 — Learning from Other Products

*Know the other. Know ourselves. Understand the problem before building the solution.*

**Copyright © 2026 Infochain N.V. and respective contributors.**  
**License:** [Creative Commons Attribution–ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).  
**Status:** Architectural research framework — not a product-selection decision.

## 10.1 — A lesson older than software

More than four thousand years ago, the Chinese strategist **Sun Tzu** wrote *The Art of War*, traditionally dated to approximately the fifth century BCE. In Chapter III, *Attack by Stratagem*, the familiar 1910 English translation by Lionel Giles reads:

> If you know the enemy and know yourself, you need not fear the result of a hundred battles.

The full passage is more subtle than the popular slogan “know your enemy and you will always win.” Its lesson is about **understanding capabilities, limitations, and circumstances before acting**, not guaranteeing victory. [1]

This is a useful starting point for RustCloud. We are entering a market with mature products, established communities, extensive documentation, and users who already have expectations about how files, mail, collaboration, and business applications should behave. We cannot responsibly begin by assuming that a different programming language, a new appliance, or a more modern architecture will automatically produce a better product.

Nor do we need to think of other open-source projects as *enemies*. They may be competitors, teachers, compatibility targets, upstream collaborators, or components we can integrate legally. Sun Tzu's phrase is a **metaphor for disciplined comparative study**, not a call for hostility toward the communities whose work we respect.

**The RustCloud rule: study before selecting; measure before replacing; integrate before rewriting when integration is sufficient.**

## 10.2 — Why this study comes before implementation

Chapter 9 defined three conceptual layers and their service interfaces:

1. **Business layer and business service interface:** what people and organizations are trying to accomplish.
2. **Application layer and application service interface:** what software makes those activities possible.
3. **Infrastructure layer and infrastructure service interface:** what allows the software to execute, store data, communicate, and recover.

Those definitions are intentionally independent of products. Now we ask how existing suppliers and open-source communities have solved the same problems in practice.

A product can appear simple from the outside while embodying years of difficult decisions about permissions, synchronization, deleted files, sharing links, conflict handling, upgrades, accessibility, and support. Reimplementing the visible screen without understanding the invisible contracts would be a costly mistake.

We must learn two things at the same time:

- **Know the other:** what existing platforms do well, how they organize capabilities, and where their trade-offs are visible.
- **Know ourselves:** what RustCloud can realistically build, operate, test, support, and distinguish in the market.

The outcome of this chapter is **a method of investigation**, not a prematurely chosen technology stack.

### File-platform feature benchmark: Nextcloud and ownCloud Infinite Scale

For the **file-server** decision, the primary user-experience benchmarks are [Nextcloud Files](https://docs.nextcloud.com/server/stable/user_manual/en/files/index.html) and [ownCloud Infinite Scale](https://doc.owncloud.com/ocis/8.2/admin/architecture/architecture.html). This narrows the file-server comparison without replacing this chapter's broader workplace-product research. Nextcloud provides particularly useful references for [sharing](https://docs.nextcloud.com/server/stable/user_manual/en/files/sharing.html), [version history](https://docs.nextcloud.com/server/stable/user_manual/en/files/version_control.html), and [desktop/mobile sync](https://docs.nextcloud.com/server/stable/user_manual/en/files/desktop_mobile_sync.html). ownCloud Infinite Scale contributes a decomposed service model with [OIDC and a NATS event broker](https://doc.owncloud.com/ocis/8.2/admin/deployment/services/services.html).

A RustCloud file-server candidate must be tested against a **specific, observable user journey**: sign in, upload a large file, organize it in a folder, share it with a restricted colleague, update it from a second device, restore an earlier version, revoke access, and recover the same metadata and bytes after a restart. Search, previews, WebDAV compatibility, office editing, offline conflicts and desktop/mobile behavior are additional acceptance tests. Treat missing functions as gaps, not promises of future parity.

Two technical gates make this benchmark specific to RustCloud. **OIDC** must authenticate users while the file service enforces resource and tenant permissions. **NATS/JetStream** must carry *small, authorized file/version references and event metadata only*; the file bytes move through authenticated file APIs or storage paths, not through the event bus. Chapter 09 explains the contracts, Chapter 11 evaluates software candidates, Chapter 18 explains persistence, and Chapter 20 specifies the customer workflow. No product is selected by this benchmark alone.


## 10.3 — What exactly are we comparing?

We should not compare unlike products as though they compete feature for feature. A complete productivity suite, a file synchronization engine, and a personal-cloud platform have different purposes.

The initial comparison set is:

| Product | Primary perspective to study | Key question |
|---|---|---|
| **Microsoft 365** | Integrated commercial productivity ecosystem | How are users, identity, documents, collaboration, administration, and subscriptions presented as one product? |
| **Google Workspace** | Browser-first collaborative workspace | How does real-time collaboration feel seamless to users across multiple applications? |
| **Nextcloud** | Self-hosted collaboration platform with app ecosystem | How are files, sharing, identities, office integrations, and third-party apps brought together? |
| **ownCloud / Infinite Scale** | File collaboration and modernized service architecture | How are services separated, and what is the cost of that separation? |
| **Seafile** | File synchronization and sharing specialist | What design choices favor reliable, efficient synchronization? |
| **Pydio Cells** | Content collaboration with service-oriented architecture | How are policies, metadata, services, and administration structured? |
| **Syncthing** | Device-to-device synchronization | What can we learn about synchronization and conflict handling without assuming there is a central cloud? |
| **Cozy Cloud** | Personal data and application aggregation | How does a user-centric data model influence applications and privacy? |

This is **a starting list**, not a ranking. Versions and product editions matter; we will record the edition, documentation date, and test environment for every later assessment. [2–7]

### Why Microsoft 365 and Google Workspace are included

RustCloud intends to serve business users, not only developers. Commercial platforms provide useful benchmarks for onboarding, usability, cross-application workflows, mobile support, administration, and perceived reliability. Studying publicly documented behavior and independently testing permitted functionality is legitimate. It does **not** justify copying proprietary code, assets, interface designs, confidential documentation, or trademarks.

### Why Nextcloud deserves an individual study

Nextcloud is particularly relevant because it combines self-hosted file services with Office, Talk, Groupware, and an application ecosystem. Its value lies not only in features but also in the interfaces and conventions that let those features coexist. We should examine both the successful integration patterns and their operational costs. [2]

### Why specialists must not be dismissed

Seafile and Syncthing may not match the full scope of a productivity suite, but they offer narrower lessons about synchronization. ownCloud Infinite Scale and Pydio Cells offer lessons about decomposed services and interfaces. A narrower product may solve its chosen problem better than a comprehensive suite solves that same problem. [3–6]

## 10.4 — The first question: what does the customer actually do?

Before listing technologies, observe a business task end to end. Consider a salesperson preparing an offer:

1. A request arrives by email or another authorized channel.
2. The salesperson identifies the customer's requirements.
3. Prices, stock, previous transactions, and supplier information are consulted.
4. A quotation is prepared and reviewed.
5. The quotation is shared, revised, approved, and archived.
6. The organization later needs to find the decision, document, and supporting evidence.

The task crosses several application boundaries. The customer should not need to understand those boundaries.

For each candidate product, record which parts of this journey it supports directly, which require an extension, which require an external system, and where the user must manually transfer information. **Do not mistake a demo of one feature for evidence that the whole workflow works.**

We should observe the same journey for file sharing, employee onboarding, document collaboration, mobile access, recovering a deleted file, and transferring ownership when an employee leaves.

## 10.5 — Compare by architectural responsibility, not by logos

The three-layer model from Chapter 9 becomes our analysis instrument.

### Business responsibilities

- Can business rules and approvals be expressed clearly?
- Are user roles mapped to actual organizational responsibilities?
- Can a business process be changed without replacing the underlying file system or identity service?
- Is there an auditable history of decisions and actions?

### Application responsibilities

- Are features independent, coupled, or embedded in one application?
- What extension mechanisms are supported and documented?
- Can applications exchange files, events, identities, and permissions through stable interfaces?
- How are updates and compatibility handled across the ecosystem?

### Infrastructure responsibilities

- Where do files, metadata, credentials, and logs reside?
- Which services need to be continuously available?
- How are data integrity, backups, restore, monitoring, and upgrades handled?
- Can the product operate predictably on modest customer-premises hardware?

The **service interfaces** between layers deserve as much scrutiny as the layers themselves. A platform with excellent individual components can still be difficult to extend if their interfaces are brittle or undocumented.

## 10.6 — Eight dimensions of a disciplined product study

Every product assessment should use the same dimensions, with evidence for each finding.

| Dimension | Evidence to collect |
|---|---|
| **User experience** | Walkthroughs of standard business tasks; onboarding; mobile and accessibility behavior |
| **Capabilities** | Files, sharing, office editing, mail integration, search, automation, administration |
| **Architecture** | Public architecture diagrams, service boundaries, persistence models, documented dependencies |
| **Interfaces** | APIs, protocols, authentication, webhooks, event models, compatibility promises |
| **Extensibility** | Plugin model, permission boundaries, development process, release compatibility |
| **Operations** | Installation, upgrades, backup/restore, monitoring, resource usage, failure scenarios |
| **Trust and compliance** | Access control, auditability, data export, privacy documentation, security disclosures |
| **Economics and governance** | Licenses, support arrangements, edition limitations, maintenance activity, contribution rules |

A capability should be marked **verified**, **documented but untested**, **unclear**, or **not supported in the examined version**. This prevents a marketing page from being silently treated as a successful integration test.

## 10.7 — Learn from mature workflows before attempting replacements

A file service is not merely upload and download. A meaningful comparison must examine:

- how folders and shared spaces are represented;
- permissions and inherited access rights;
- version history, accidental deletion, and recovery;
- simultaneous edits and synchronization conflicts;
- external sharing and expiry controls;
- file names, case sensitivity, large files, and interrupted uploads;
- desktop, mobile, and browser behavior;
- audit events and administrative controls.

These are not implementation requirements decided by this chapter. They are **questions we must be able to answer before declaring an MVP adequate**.

An application that looks elegant in a prototype can become unreliable when it meets old folders, mixed operating systems, thousands of files, and real customer behavior. The study must make these edge cases visible early.

## 10.8 — What open-source projects can teach the Improvement Marketplace

RustCloud's long-term differentiator is intended to be a community that discovers, integrates, improves, tests, and redistributes useful software. Existing open-source ecosystems offer crucial lessons:

**Contribution friction:** How hard is it for a newcomer to understand the code, reproduce a bug, and submit a useful change?

**Quality control:** Are tests, reviews, and compatibility checks built into the contribution process?

**Release discipline:** Can improvements reach users safely, and can faulty releases be rolled back?

**Community health:** Are maintainers supported, issues answered, and decisions explained?

**License clarity:** Are upstream obligations preserved when a project is integrated, modified, forked, or redistributed?

**Governance:** Who accepts contributions, settles disagreements, and takes responsibility when a release damages a customer's workflow?

The lesson is not that “free software costs nothing.” It is that **source-code availability creates possibilities; sustained integration, verification, maintenance, and trust create customer value**.

RustCloud should generally prefer upstream contributions and documented integrations over permanent forks. Where a fork is necessary, the maintenance responsibility and license obligations must be explicit.

## 10.9 — Know ourselves: RustCloud's real constraints

Sun Tzu's advice is incomplete if we study other products but refuse to examine our own limitations.

RustCloud begins with ambitious goals: a local-first appliance, private AI, a Rust-first implementation policy, an application marketplace, predictable per-account and per-server support, and optional low-cost remote backup. We must also acknowledge constraints:

- a small initial engineering and support team;
- the complexity of maintaining a distributed open-source ecosystem;
- hardware limits on a single customer appliance;
- cost sensitivity among SMEs;
- demanding privacy and security expectations;
- uncertain availability, licensing, or suitability of third-party integrations;
- the need to earn customer confidence through working software, not architectural claims.

A language choice is one constraint among many. Rust can help prevent several kinds of defects, but **Rust alone does not provide polished office editing, mature synchronization, correct business rules, or economical support**.

Every proposal to replace existing software must pass a practical test: *Will owning this replacement improve the customer's experience enough to justify development, maintenance, testing, security review, and future upgrades?*

## 10.10 — Respect copyright, licenses, and the work of others

Learning from competitors and open-source communities does not require violating intellectual-property rights.

Our permitted approach is to examine publicly available documentation, product behavior, published APIs, lawful source code, and results from our own authorized tests. We should record relevant license and edition information before reusing a component. Some open-source licenses impose redistribution, source-availability, or network-service obligations. Proprietary licenses impose different restrictions.

We should not copy proprietary source code, artwork, branding, or restricted materials; nor should we assume that all code visible online is licensed for reuse.

The book's CC BY-SA 4.0 license applies to **our original manuscript**, not automatically to screenshots, third-party illustrations, trademarks, quotations, or software examined in these studies.

This is especially important because the Improvement Marketplace may amplify contributions quickly. Attribution, license checking, provenance, and rights clearance must become routine—not emergency work after publication.

## 10.11 — Separate research from product selection

At this stage, it would be tempting to conclude that RustCloud should copy Nextcloud's visible features, adopt ownCloud's service decomposition, or reproduce Syncthing's synchronization methods. That would be premature.

A responsible process has four distinct outputs:

1. **Observations:** what we actually saw or measured.
2. **Interpretations:** what we believe those observations mean, with uncertainties stated.
3. **Requirements:** what RustCloud must provide, independent of how it is implemented.
4. **Decisions:** what to integrate, build, adapt, or explicitly leave out, with reasons and tests.

This chapter addresses the first two. Later chapters may turn them into requirements and architectural decisions. Keeping those steps separate makes decisions easier to challenge, revise, and explain to contributors.

## 10.12 — A repeatable product-study record

For each examined product, the research team should create a short, versioned dossier:

```text
Product:
Edition / version:
Date of review:
Deployment tested:
Sources and licenses:

Business workflows observed:
Application capabilities verified:
Documented service interfaces:
Infrastructure dependencies:
Extension and contribution model:
Backup, portability, and restore observations:
Security and privacy evidence:
Operational costs and limitations:

What we can learn:
What remains unknown:
Tests to reproduce:
Open questions for the vendor/community:
```

Comparisons should be **reproducible**. If a capability is rated poorly, another reviewer must be able to discover which test failed and under what conditions. A vendor's statement and a laboratory measurement should never be mixed without labeling them.

A small number of careful product studies is more valuable than a long matrix of unsupported checkmarks.

## 10.13 — Where we start: Nextcloud

Our first deep study will be **Nextcloud**, because its combination of file management, self-hosted collaboration, application extensions, and business-oriented workflows overlaps significantly with RustCloud's initial ambitions. [2]

The Nextcloud study should begin with the **user's perspective**, not with PHP, databases, or an argument for rewriting its code:

- What can a new business customer do on the first day?
- How do files, users, permissions, shares, and apps fit together?
- How do third-party extensions join the user experience?
- Which capabilities are part of the platform, and which depend on external services?
- How does a customer export data, recover from mistakes, and change providers?

Only after documenting those answers should we investigate Nextcloud's service boundaries, protocols, persistence choices, and operational complexity.

Other products will then help test whether Nextcloud's solutions are universal requirements, context-specific compromises, or simply one of several reasonable approaches.

## 10.14 — Conclusion: strategy before code

The purpose of looking outward is not to imitate every established product. Nor is it to dismiss years of accumulated experience because RustCloud is being designed in Rust.

Our ambition is more demanding: **understand why existing products work, where they struggle, and which responsibilities RustCloud must take on itself**.

Sun Tzu's old lesson is a useful reminder that confidence without knowledge is not strategy. In software engineering, ignorance becomes rework; unchecked assumptions become defects; and premature architecture becomes expensive maintenance.

For RustCloud, the path forward is deliberately sequential:

**Define the layers. Study the products. Record the evidence. Derive the requirements. Only then make architecture and implementation decisions.**

The next chapter begins with Nextcloud as our first structured product study.

---

## References and further reading

1. Sun Tzu, *The Art of War*, Chapter III, Lionel Giles translation (1910), freely available via [Project Gutenberg](https://www.gutenberg.org/ebooks/66706). The traditional dating is approximate; English translations vary.
2. [Nextcloud — Platform](https://nextcloud.com/platform/) and [Nextcloud — Features](https://nextcloud.com/features/).
3. [ownCloud Infinite Scale — Architecture](https://doc.owncloud.com/ocis/8.2/admin/architecture/architecture.html).
4. [Seafile — Features](https://www.seafile.com/en/features/).
5. [Pydio Cells — Source repository and architecture](https://github.com/pydio/cells).
6. [Syncthing — Frequently Asked Questions](https://docs.syncthing.net/users/faq.html).
7. [Cozy Cloud](https://cozy.io/) — project and platform information; specific features should be validated during the product study.

*Editorial note: The references support the historical quotation and introductory descriptions. This chapter is a research framework; it does not claim that the listed products have already been benchmarked under identical conditions.*
