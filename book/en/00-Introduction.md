# Introduction — Why RustCloud?

Modern businesses need secure files, communication, business software, and increasingly AI. Yet their options often force a choice between expensive subscriptions, fragmented open-source tools, and infrastructure that only specialists can operate.

RustCloud is a proposed local-first alternative built around a **Managed AI Appliance**: a customer-controlled deployment of business applications and local AI, delivered with defined installation, update, security, support and recovery responsibilities. RustCloud appliances are supplied under a rental arrangement; sale of RustCloud appliances is not part of the commercial model. Infochain retains ownership of rented units, while the customer controls the permitted local data processing and use of the installation under clear contractual boundaries. The appliance is designed around Ubuntu Server, Cloud Hypervisor, and a Rust-first software stack. Local AI processing and customer control of business data are defaults, not optional afterthoughts.

Here, **local-first** means that essential business services, data storage, identity and routine AI processing are designed to operate on infrastructure controlled by the customer, without an unavoidable dependency on an external SaaS or AI provider. It does **not** mean every client works offline, all integrations stay within the premises, or GDPR compliance follows automatically. Customers may explicitly choose remote support, external services and offsite backups under appropriate access, transfer and security controls. Chapter 08 discusses this principle in the context of public-sector sovereignty, and Chapter 12 explains the resulting architectural trade-offs.

But the appliance is not the main ambition. **The long-term value lies in a continuously improving open-source ecosystem.** RustCloud aims to discover useful existing software, integrate it, let businesses sponsor improvements, help developers implement them with AI, and require unit tests, regression tests, security review, and independently rewarded user acceptance testing before distribution.

Three initial business workflows illustrate the idea: an AI quotation assistant for leads such as Bobex inquiries, a sales/CRM follow-up assistant, and a business knowledge assistant. Quotation prices and conditions must come from verified sources and business rules, with human approval.

The business model combines appliance rental, per-server and per-account support, and optional AI modules. RustCloud does not offer appliance sales; customers may retain the applicable rights to independently build and deploy open-source software without acquiring Infochain-owned hardware. Offsite encrypted backup and recovery on standby machines are optional services, not expensive automatic disaster recovery imposed on every customer.

GDPR is a design requirement, not a badge that any one infrastructure vendor can confer. Local processing, data minimization, access controls, encryption, processor contracts, and verifiable recovery arrangements must be engineered and checked.

This book documents the vision, decisions, open questions, reference architecture, development roadmap, and proposed marketplace. It deliberately distinguishes implemented functionality from plans and hypotheses.
