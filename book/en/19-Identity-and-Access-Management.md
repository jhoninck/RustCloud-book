# 19 — Identity and Access Management: Open Standards, Local Control and Zero Trust

**RustCloud — Architecture and Design Book**  
**Author and copyright:** Infochain N.V.  
**Book licence:** Creative Commons Attribution–ShareAlike 4.0 International (CC BY-SA 4.0)  
**Status:** Architectural direction and evaluation criteria; not a claim that the design has already been implemented or certified.  
**Research reviewed:** 1 December 2026.

> **Architectural rule:** Identity is a customer-controlled trust service, not a feature that forces the customer to keep using a particular cloud provider. RustCloud applications speak open protocols; the customer chooses where their users are authenticated.

## 19.1 Why identity deserves its own chapter

RustCloud aims to deliver a local-first, Rust-first business appliance. An identity failure can lock users out of their files, mail, finance, customer records and local AI, even when the appliance itself is functioning normally. Conversely, an identity compromise can make a perfectly encrypted storage system useless: attackers may simply log in as authorized users.

Identity and Access Management (IAM) therefore belongs across the **business, application and infrastructure layers** defined in Chapter 9. It must connect the networking models of Chapters 16 and 17 and the recoverable storage strategy of Chapter 18.

This chapter separates five concepts that are often confused:

1. **Identity:** Who is the person, service or device?
2. **Authentication:** How is that identity verified?
3. **Authorization:** Which specific operation may the identity perform?
4. **Provisioning:** How are identities, memberships and permissions created, changed and removed?
5. **Accountability:** Can an important access decision be explained and audited?

**A successful login never means permission to everything.**

## 19.2 The three-layer responsibility model

| RustCloud layer | Responsibility | Example |
|---|---|---|
| Business | Define people, organizations, roles, ownership and approval policies | An accountant may approve invoices only for their own company |
| Application | Authenticate sessions; enforce object- and action-level authorization | The document service checks whether a user may download a particular file |
| Infrastructure | Protect IAM services, signing keys, administration and network paths | Isolated identity VM, restricted admin access, encrypted backups |

Each of the three layers exposes a documented service interface, not a separate fourth, fifth, or sixth layer. Infrastructure identity mechanisms authenticate principals; application boundaries enforce access checks; the owning business domain defines and validates business authorization and invariants. Business applications must not depend on the tables or internal implementation of a particular identity server. The infrastructure layer must not grant business rights merely because traffic comes from a trusted VLAN.

## 19.3 Zero Trust: a principle, not a product

The central idea of **Zero Trust** is that being inside a LAN, a VPN or an office is not proof of trust. NIST Special Publication 800-207 explicitly rejects implicit trust based solely on network location or device ownership [1].

A useful RustCloud formulation is:

> **Verify explicitly; authorize narrowly; assume that credentials, devices and network segments can fail.**

For RustCloud this means:

- Every interactive user authenticates against a known identity provider (IdP).
- Every service request is evaluated using identity, intended audience, permission and the resource being accessed.
- Sensitive actions require stronger or fresher authentication when warranted.
- Privileges are minimized; administrative rights are separate from everyday user rights.
- Service identities are distinct from human accounts and have narrowly scoped credentials.
- Hosts and VMs are segmented even when located on the same physical appliance.
- Security-relevant changes and denials are logged without leaking credentials, tokens or personal data unnecessarily.
- Lost devices, compromised accounts and disabled users have defined containment and revocation procedures.

Zero Trust **does not** mean prompting for a password on every HTTP request. A properly validated, bounded session can represent a recent trust decision. It also does not replace firewalls, backups or monitoring.

### Example: an invoice download

1. The user signs in via an OIDC-compliant provider.
2. RustCloud validates the token and creates a protected application session.
3. The application resolves the user to a stable internal subject and tenant.
4. The authorization service checks membership, invoice access rules and any additional conditions.
5. Only then does the application request the object from RustFS.
6. The action is auditable; the underlying RustFS bucket is not made directly public.

A valid token identifies a principal. **It does not automatically authorize access to any file bearing a matching filename.**

## 19.4 OpenID Connect must be the primary integration contract

**OpenID Connect (OIDC)** is RustCloud's preferred standard for interactive user authentication. It provides an identity layer on top of OAuth 2.0 and enables applications to verify who authenticated [2]. This is a strategic choice, not a convenience: OIDC lets RustCloud accept a self-hosted provider today and an enterprise provider tomorrow without rewriting each application.

**OAuth 2.0** provides a framework for delegated access to protected resources; **OIDC** layers user authentication and ID-token claims on top. An **ID token is intended for the OIDC client to verify authentication, not as a bearer token for arbitrary business APIs**. A valid access token establishes an allowed token audience and scope as applicable, but resource, tenant, action, delegation and business-rule checks remain RustCloud responsibilities. Neither protocol substitutes for application authorization.

Required implementation practices include:

- Authorization Code Flow with **PKCE**, including desktop, mobile and browser-based clients where applicable.
- Provider discovery, issuer validation and signing-key retrieval through standard metadata and JWKS.
- Strict checks on issuer (`iss`), audience (`aud`), expiration and other relevant token claims.
- Exact redirect URI matching, anti-CSRF state handling and OIDC nonce protection where required.
- Current OAuth security recommendations, including RFC 9700 and RFC 10017 [3][4].
- Secure token and session storage; no credentials or bearer tokens in logs or source repositories.
- Defined handling of signing-key rotation, refresh-token revocation and expired sessions.
- Avoidance of legacy password-grant and implicit-flow designs for new clients.

**Provider-independent subject keys:** applications should map `(issuer, subject)` to an immutable RustCloud principal ID. Emails, display names and usernames are **not** reliable immutable identifiers. Provider migration requires a controlled, audited mapping process; an account must not silently acquire another user's permissions merely because an email address matches.

### Other important standards

| Standard | RustCloud role | Guidance |
|---|---|---|
| **OIDC / OAuth 2.0** | Primary sign-in and scoped API access | Mandatory interoperability target for new RustCloud applications |
| **SAML 2.0** | Existing enterprise SSO integration | Supported through a compatible broker/IdP where required, not the preferred new-app protocol |
| **SCIM 2.0** | Automated user/group provisioning | Evaluate per provider; provisioning is separate from authentication |
| **LDAP / LDAPS** | Compatibility with older directories and software | Use a restricted adapter; prefer encrypted, authenticated connections |
| **Kerberos / AD domain services** | Windows enterprise and legacy workstation integration | Integrate when needed; do not make a Windows domain a prerequisite |
| **WebAuthn / FIDO2** | Phishing-resistant authentication | Preferred for administrators and sensitive roles, subject to client support |

Marketing labels such as “supports OIDC” are not enough. We must test **actual flows, scopes, group mapping, logout, key rotation and failure behavior** with the candidate version.

## 19.5 Identity providers we have investigated

The RustCloud project has previously examined reusable identity systems with the same philosophy as its other components: adopt mature existing software before writing security-critical primitives ourselves. The following comparison reflects project fit, not a claim of exhaustive benchmarking.

| Candidate | Strengths | Important constraints | RustCloud assessment |
|---|---|---|---|
| **Kanidm** | Rust-first identity platform; OIDC/OAuth support; modern authentication and directory-related features; self-hostable | Has its own internal database/storage model; recovery, interoperability and enterprise directory integration need testing | **First candidate for RustCloud-managed local identity** |
| **ZITADEL** | Extensive IAM features; OIDC, SAML, SCIM, passkeys and organization-oriented scenarios; self-hosted option | Go-based server, PostgreSQL dependency; AGPL-3.0-only repository policy with specified Apache-2.0/MIT exceptions | **Serious alternative for complex multi-organization and federation requirements** |
| **Microsoft Entra ID** | Strong integration with existing Microsoft 365 organizations; OIDC and enterprise identity tooling | Cloud dependency if used as the sole login authority; customer licensing and configuration matter | **Optional external identity provider, not a mandatory RustCloud dependency** |
| **Active Directory Domain Services (AD DS)** | Existing Windows directory, domain policy, Kerberos/LDAP and group administration | Traditional directory architecture; not itself a modern generic OIDC application provider | **Enterprise integration path, not the default appliance identity core** |
| **Keycloak** | Broad federation and standards ecosystem | Java-oriented stack and a more substantial operational footprint | Useful interoperability benchmark; not the Rust-first default |
| **Authentik / Authelia / LLDAP** | Useful self-hosted identity or access-management building blocks | Feature sets differ; some need additional components for full identity lifecycle or OIDC | Alternatives for targeted deployments, to be assessed case by case |

**No provider is selected solely because its implementation language is Rust.** Security maturity, standards conformance, operator experience, recovery and update reliability are overriding acceptance criteria.

### 19.5.1 Kanidm: most aligned with the Rust-first appliance

Kanidm is an open-source identity-management platform written primarily in Rust and includes OIDC integration capabilities [5][6]. For the standard RustCloud appliance it merits the first prototype because it avoids adding a large non-Rust application tier solely to authenticate local users.

Nevertheless, **Kanidm is not redb**. Like other mature identity platforms it controls its own persistence, schemas and recovery tools. Chapter 18's decision to use **redb for RustCloud-owned metadata** does not imply that Kanidm should be modified to store identities in redb. Rewriting an identity system's storage engine without compelling evidence would introduce unnecessary security and maintenance risk.

Kanidm must pass practical tests for:

- OIDC compatibility with Dioxus desktop, mobile and web clients.
- MFA/passkey enrolment, recovery and account lifecycle.
- Groups, service accounts, delegated administration and least privilege.
- Connection with external AD/LDAP environments, where the customer's use case requires it.
- Native backup, restore, upgrades and signing-key preservation.
- Recovery after appliance replacement, and access during WAN failure.
- Security-patch cadence, maintenance status and operational visibility.

### 19.5.2 ZITADEL: powerful but a different trade-off

ZITADEL is a strong open-source IAM product offering standards-based authentication and broader organizational/federation features [7]. It is attractive when RustCloud must serve many organizations with complex external identity relationships.

Its self-hosted deployment currently requires **PostgreSQL**, while the server is primarily written in **Go** [8]. That conflicts with RustCloud's preference for a small Rust-first baseline and adds database administration to the appliance. The repository licensing policy identifies **AGPL-3.0-only** as its default, with specified Apache-2.0 and MIT exceptions for certain directories and optional commercial licensing [9]. The actual files and their licenses require review for any distribution, integration or modification strategy; a generic repository-level license label does not classify every package.

These are **trade-offs, not reasons to dismiss ZITADEL**. It may be the better fit for a particular customer with sophisticated identity federation needs. The OIDC contract protects RustCloud applications from that choice.

### 19.5.3 Why not invent a RustCloud identity provider?

Passwords, passkeys, MFA, account recovery, token signing, session invalidation and federation all contain subtle security failure modes. We should **reuse a maintained identity provider** and build only the Rust adapters, policy enforcement, provisioning workflows and operational tooling necessary for RustCloud.

A homemade login service is not an architectural shortcut.

## 19.6 Active Directory and Microsoft Entra ID: compatibility without dependence

Many SMEs and public bodies already have **Active Directory Domain Services**. Replacing it as a condition of deploying RustCloud would create cost, resistance and migration risk. The right objective is **interoperation**.

Distinguish these systems carefully:

- **AD DS:** the customer's traditional Windows directory and domain infrastructure, commonly using LDAP, Kerberos and Group Policy.
- **Microsoft Entra ID:** Microsoft's cloud identity platform, supporting OIDC/OAuth and enterprise sign-in.
- **Microsoft Entra Domain Services:** a separate managed domain-services offering for legacy LDAP/Kerberos scenarios; it is not the same service as AD DS or general Entra ID [10].

### Integration patterns

**Pattern A — Standalone customer:** Local RustCloud IdP, local users and groups, OIDC to RustCloud applications. No internet connection is required for already provisioned local identities, provided all required services and credentials are available locally.

**Pattern B — Existing AD environment:** Keep AD as the authoritative enterprise directory where appropriate; use a tested directory integration or federation bridge to provide OIDC to RustCloud. Do not equate an LDAP bind with a complete OIDC federation implementation. Group and identity synchronization must define ownership, conflict handling and deletion behavior.

**Pattern C — Existing Microsoft Entra organization:** Federate RustCloud's OIDC login with Entra ID when the customer requests this. The appliance remains physically local, but **new cloud-dependent logins may fail if Entra or the WAN is unavailable**. This must be an explicit, documented business decision.

**Pattern D — Mixed environment:** Separate local break-glass administration from federated daily users, and protect the translation between external groups and RustCloud roles. An external group name alone should never grant unrestricted server administration.

A tenant must not silently mix identities from unrelated issuers. Federation must verify issuer trust, allowed tenants, permitted claims, group mappings and account lifecycle rules.

## 19.7 Microsoft outages and the price of centralized dependencies

In **November 2026**, Microsoft 365 experienced a major incident affecting services including Exchange Online, Outlook and Teams. Reporting on 24 November described severe organizational disruption from the **12–13 November 2026** outage [11]. A UK parliamentary statement on 16 November also addressed the event [12].

This is relevant to RustCloud, but it is important **not to claim the incident proved a universal failure of Microsoft Entra ID authentication**. Some affected organizations reported that authentication remained available while applications or dependent services were disrupted [13]. The broader lesson is that identity, networking, collaboration and cloud services can share failure domains that are invisible to the customer until an outage occurs.

A separate Microsoft-documented **29–30 October 2025 Azure Front Door incident** also affected services including portions of Microsoft Entra ID, demonstrating that infrastructure failures can propagate into identity-related management functions [14].

**RustCloud's response is not “Microsoft bad, local good.”** Any local appliance can fail too. Our response is to make failure domains and recovery paths explicit:

- A customer should be able to operate the standard local RustCloud environment without a permanently available external IdP.
- External federation is supported, but its WAN and provider dependencies must be visible.
- A deliberately restricted local emergency administrator is retained for appliance recovery; it must never be an invisible bypass for ordinary user permissions.
- Offline behavior is tested, including what happens when tokens expire or users are disabled remotely.
- Public-sector and regulated customers may choose stricter identity residency and operating policies.

## 19.8 Identity architecture for the standard appliance

```text
                  CUSTOMER USERS AND DEVICES
               Dioxus desktop / mobile / web
                            |
                      HTTPS / TLS
                            |
              RustCloud application gateway
                            |
              OIDC sign-in / session handling
                            |
               +--------------------------+
               | Local Identity Provider  |
               | Kanidm (first candidate) |
               +--------------------------+
                  |                   |
        local users/groups       optional federation
                  |                   |
       application policy       AD / Entra / ZITADEL
                  |
        RustCloud applications
            |            |
     redb metadata    RustFS objects

     Separate: restricted admin channel, service identities,
     audit logging, consistent backup and DR restoration.
```

This is a **logical design**, not a requirement that every box be a different VM. The implementation must measure resource cost, isolation benefits and recovery complexity before selecting VM boundaries.

### 19.8.1 Division of responsibility

- **Identity provider:** authenticates principals and issues OIDC identity tokens and/or OAuth access tokens according to their respective purposes.
- **RustCloud identity adapter:** validates issuer, intended audience, token lifetime and applicable claims, and maps approved `(issuer, subject)` pairs to internal principals.
- **Application authorization and enforcement:** evaluate the verified principal, tenant membership, resource, action and applicable policy at each protected boundary; the owning domain additionally enforces business invariants and required approvals.
- **redb:** stores RustCloud-owned application metadata and policy references, not a replacement copy of the IdP's credential database.
- **RustFS:** stores protected business objects and encrypted recovery artifacts; object access is mediated by authorization.
- **RustCloud operations:** controls provisioning, audit export, configuration validation, backup schedules and restore drills.

**Multi-tenancy is a security boundary.** A principal from company A must not access company B's records even if both share a physical appliance, identity provider, event stream or AI service. Resolve tenant membership and resource ownership from trusted records, never from a user-controlled request field or a message header alone. Apply the same tenant checks to database queries, object-storage references, search/RAG indexes, cached results, event consumers, backups and delegated agents. Shared infrastructure does not imply shared business authority; legitimate cross-tenant sharing needs an explicit, limited and auditable grant.

## 19.9 Authorization: RBAC first, conditions where necessary

Simple, auditable **role-based access control (RBAC)** is a good starting point for an SME appliance: employee, accountant, manager, auditor and administrator. But role names alone are not sufficient. Authorization often depends on company, project, document owner, workflow state or separation of duties.

RustCloud should therefore support:

- Defined roles and narrowly scoped permissions.
- Resource-level enforcement in every relevant application endpoint.
- Tenant isolation independent of external IdP group naming.
- Separation of duties for approvals, financial transfers and policy changes.
- Just-in-time or time-limited elevated privileges where feasible.
- A deny-by-default rule when mappings or required claims are missing.
- A clear explanation for administrative review: who granted access, under what policy and when.

The IdP tells us who is authenticated; **the RustCloud application enforces access policy, while the owning business domain remains authoritative for business permissions, required approvals and invariants**. A role, group claim or OAuth scope may inform a policy decision but never bypasses resource-level checks. Policy decisions and enforcement should be explainable, auditable and deny by default when essential inputs are unavailable.

## 19.10 Machines, AI agents and marketplace extensions

Not every principal is human. RustCloud includes background jobs, backup controllers, AI assistants, application plugins and eventually a developer Improvement Marketplace.

These actors must **not share a permanent, all-powerful service account**.

- Every service or agent has a named machine identity and intended audience.
- Prefer short-lived credentials, key rotation, TLS and narrowly scoped service-to-service grants.
- Marketplace applications declare requested permissions before installation.
- AI tools act on behalf of an authorized user only through a verifiable, revocable delegation limited by actor, tenant, resource, action, purpose and expiry; the agent's workload identity cannot expand that grant.
- Sensitive or binding actions require risk-appropriate human approval for the specific intended effects and parameters, checked again by the execution service before use. A prior approval cannot silently authorize modified tool arguments, a new target or a later unrelated operation.
- Secrets and signing keys are stored separately from ordinary application objects.
- Revoke compromised credentials and identify all affected dependent services.

A prompt sent to an AI model is **not** an authorization token. An AI system must not be able to expand its rights merely by describing a task as urgent or by reading hostile instructions inside a document.

## 19.11 Network and administrative protection

Chapters 16 and 17 offer managed UniFi networking and router-independent Ubuntu networking respectively. **Both enforce the same IAM security requirements.**

- Identity endpoints use encrypted, authenticated transport.
- Internal identity and management traffic has explicit firewall policies.
- Administrative consoles are unavailable from the public internet by default.
- Privileged remote maintenance uses an approved protected path, such as a tightly controlled WireGuard connection.
- If customer AD/LDAP is integrated, only necessary ports and directions are opened.
- Separate routine user login from restricted infrastructure administration.
- Apply patching, certificate rotation, configuration review and security monitoring.

Network segmentation reduces the blast radius of a compromise, but never substitutes for authorization at the application layer.

## 19.12 Identity backup and disaster recovery: simple, but complete

Chapter 18 selects **RustFS as the foundation of encrypted, offsite recovery**. Identity data is among the most important things to restore: a file archive without usable accounts and signing configuration may be inaccessible.

**Critical distinction:** the IdP's own database is not the RustCloud **redb** metadata store. We must use the chosen IdP's supported backup and restore mechanism and coordinate a consistent recovery checkpoint.

A recovery checkpoint should cover, as appropriate:

1. The supported identity-directory/database backup and its schema/version information.
2. IdP configuration, trusted issuers, OIDC client registrations, redirect URIs and claim mappings.
3. Signing and encryption keys, recovery materials and certificate dependencies, held in appropriately protected encrypted storage.
4. RustCloud principal mappings, authorization policies and application metadata.
5. RustFS business objects and the corresponding application/database checkpoint.
6. The Infrastructure-as-Code configuration necessary to build a replacement appliance.

**Backups must be encrypted, integrity-checked, versioned and tested by actual restoration.** Encryption keys must have an independently recoverable, access-controlled escrow process; storing only the ciphertext while losing its key is not recovery.

Do **not** advertise that a backup instantly reproduces all old sessions. Recovery may intentionally revoke existing sessions or require reauthentication; the decision must be tested. Likewise, an offsite replica is not a substitute for historical, isolated backup copies.

### Recovery sequence

```text
Original appliance fails
          |
Activate replacement appliance using reproducible IaC
          |
Retrieve verified encrypted recovery checkpoint from offsite RustFS/S3
          |
Restore IdP using its supported procedure and protected keys
          |
Restore RustCloud principal mappings, policies, redb and RustFS objects
          |
Validate issuer URLs, certificates, OIDC clients and access boundaries
          |
Run security and business acceptance tests
          |
Release restored services to users
```

No active-active identity cluster, 10-second failover or permanently running disaster-recovery VM is implied. Recovery targets must be based on measured tests, contractually scoped services and realistic replacement logistics.

## 19.13 Governance, privacy and public-sector readiness

Local control can reduce external dependencies and clarify data residency, but **local hosting alone is not GDPR compliance**. Identity records contain personal data, and audit trails can expose sensitive employee activity.

RustCloud must address:

- Document the Data Controller and Data Processor roles **per processing operation**, including support access, subprocessors and contractual instructions (GDPR Articles 4 and 28). A self-hosted deployment or device rental does not itself assign those roles. Route rights requests to the accountable controller, with processors assisting as required; use the Erasure Request, Erasure Decision and holding-specific verification process in Appendix X002.
- Data minimization and appropriate retention for accounts and logs.
- Transparent access and administrative change records.
- Privileged-access review, leaver deprovisioning and access recertification.
- Security incident reporting procedures, including GDPR and NIS2 where applicable.
- Protection of recovery keys, backups and remote support channels.
- Tested deletion, archival and legal-hold behavior.
- No unapproved sharing of identity attributes with external AI services or telemetry.

Government deployments may require additional assurance, procurement, certification and operational evidence. RustCloud should document those obligations rather than declare the appliance automatically compliant.

## 19.14 Implementation path and proof-of-concept tests

We should decide through reproducible tests, not preference alone.

### Phase 1 — OIDC contract

Create a minimal Rust identity adapter and Dioxus login flow using a standards-based client library. Test code flow + PKCE, issuer/audience checks, token expiry, key rotation, logout and negative cases. Test against **at least two different OIDC providers** so a provider-specific assumption cannot become the RustCloud protocol.

### Phase 2 — Local provider prototype

Deploy Kanidm in an isolated test environment. Test local accounts, passkeys/MFA, groups, admin lifecycle, logs, backups and restore. Measure CPU, RAM, support burden and update reliability on the target appliance.

### Phase 3 — External federation

Test an existing Active Directory environment with an appropriate adapter/broker; test Entra OIDC federation; test ZITADEL as an alternative issuer or broker if relevant. Confirm tenant mapping, group changes, account deletion and recovery from stale claims.

### Phase 4 — Disaster recovery and disconnected operation

Disconnect WAN access. Test fresh local logins, existing sessions, expiration and an externally federated user's expected restrictions. Restore an appliance from offsite RustFS backups, including IdP secrets and principal mappings. Verify that nobody gains new permissions after restoration.

### Phase 5 — Security review

Threat-model session fixation, token replay, privilege escalation, tenant crossover, malicious OAuth clients, backup-key loss, untrusted marketplace plugins and AI-agent privilege abuse. Conduct independent penetration/security testing before production release.

### Acceptance criteria

- [ ] A new RustCloud application can authenticate against two conforming OIDC providers without rewriting the application.
- [ ] Local interactive login works during a WAN outage in the standalone deployment.
- [ ] Invalid issuer, audience, signature, nonce/state or expired tokens are rejected.
- [ ] A user cannot read another tenant's object even if they know its RustFS key.
- [ ] MFA/passkey and recovery processes are operationally tested.
- [ ] Removal or disabling of an account is reflected in access according to a documented, measured revocation policy.
- [ ] A compromised ordinary account cannot administer Cloud Hypervisor or the IdP.
- [ ] A backup can restore identity, application mappings, protected objects and usable service operation on replacement hardware.
- [ ] External federation dependencies and their outage behavior are explained to the customer.
- [ ] Security patching, licence obligations and incident procedures are documented for the selected provider.

## 19.15 Architecture decisions and open questions

| ID | Decision | Status |
|---|---|---|
| IAM-01 | **OIDC is the primary application authentication standard** | Architectural decision |
| IAM-02 | **Local-first identity must be possible without cloud dependence** | Architectural decision |
| IAM-03 | **Zero Trust and application-level authorization are mandatory** | Architectural decision |
| IAM-04 | **Kanidm is the first local-IdP implementation candidate** | Candidate; validation required |
| IAM-05 | **ZITADEL and Entra ID remain valid integration/federation choices** | Evaluate per customer |
| IAM-06 | **Existing AD investments should be integrated rather than forcibly replaced** | Architectural decision |
| IAM-07 | **redb remains for RustCloud-owned metadata; the IdP retains its supported internal storage** | Architectural decision |
| IAM-08 | **RustFS-backed encrypted, tested restoration is the DR strategy** | Architectural decision; implementation required |
| IAM-09 | **No automatic 10-second failover promise** | Architectural decision |
| IAM-10 | **Authentication and authorization remain distinct services** | Architectural decision |

Still to decide with evidence: best AD federation mechanism, precise SCIM/provisioning scope, passkey recovery policy, session lifetime and offline behavior, issuer naming during full appliance replacement, tenant delegation model, and the final provider selection after prototype and security review.

## 19.16 Closing principle

The strongest identity strategy is not to select the most fashionable provider, or to construct an in-house authentication stack. It is to preserve **customer choice and operational independence** while relying on thoroughly tested protocols and well-maintained security software.

**RustCloud should own its authorization policy, recovery process and customer relationship—not trap the customer inside one identity vendor.**

---

## References and further reading

Accessed/reviewed 1 December 2026. Project-specific architectural choices are proposals and should not be mistaken for claims made by these sources.

1. NIST, *Zero Trust Architecture*, SP 800-207 (2020): https://www.nist.gov/publications/zero-trust-architecture
2. OpenID Foundation, *How OpenID Connect Works*: https://openid.net/developers/how-connect-works/
3. IETF, *OAuth 2.0 Security Best Current Practice*, RFC 9700: https://www.rfc-editor.org/rfc/rfc9700.html
4. IETF, *OAuth 2.0 for Browser-Based Applications*, RFC 10017: https://www.rfc-editor.org/rfc/rfc10017.html
5. Kanidm, source and project documentation: https://github.com/kanidm/kanidm
6. Kanidm, OIDC/OAuth integration and backup documentation: https://kanidm.github.io/kanidm/stable/integrations/oauth2.html and https://kanidm.github.io/kanidm/stable/backup_and_restore.html
7. ZITADEL, source and features: https://github.com/zitadel/zitadel
8. ZITADEL, self-hosting requirements: https://zitadel.com/docs/self-hosting/manage/requirements
9. ZITADEL, licensing: https://github.com/zitadel/zitadel/blob/main/LICENSING.md
10. Microsoft Learn, *Microsoft Entra Domain Services overview*: https://learn.microsoft.com/en-us/entra/identity/domain-services/overview
11. Reuters (24 November 2026), *Microsoft declares 'Code Red' after historic outage*: https://www.reuters.com/business/microsoft-declares-code-red-after-historic-outage-internal-memos-show-2026-11-24/
12. UK House of Commons, oral statement (16 November 2026), *Microsoft 365 outage*: https://commonsbusiness.parliament.uk/Document/109053/Pdf
13. University of Bath, Microsoft 365 incident status (13 November 2026): https://status.bath.ac.uk/incident/1124080
14. Microsoft Azure status history, post-incident review of Azure Front Door outage (29–30 October 2025): https://azure.status.microsoft/en-gb/status/history/?trackingid=YKYN-BWZ
15. Microsoft Learn, *OIDC on the Microsoft identity platform*: https://learn.microsoft.com/en-us/entra/identity-platform/v2-protocols-oidc
16. OWASP, *Zero Trust Architecture Cheat Sheet*: https://cheatsheetseries.owasp.org/cheatsheets/Zero_Trust_Architecture_Cheat_Sheet.html

---

*Copyright © 2026 Infochain N.V. This chapter is licensed under the Creative Commons Attribution–ShareAlike 4.0 International licence. Licensing of software products mentioned here remains governed by their respective licences.*
