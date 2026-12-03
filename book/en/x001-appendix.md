# Appendix X001 — License Boundaries for RustCloud Business Building Blocks

> **Status:** Proposed architecture and distribution policy — for discussion and legal review  
> **Scope:** RustCloud Business Building Blocks (the LEGO architecture), third-party integrations, and Infochain's official distribution and support services  
> **Principle:** *Compose functionality through explicit interfaces; preserve each component's license obligations without assuming that modularity changes copyright law.*

## X001.1 Purpose

RustCloud aims to assemble many independently developed **Business Building Blocks (BBBs)** into one coherent business environment. Some blocks may be permissively licensed, some copyleft licensed (including AGPLv3), some dual-licensed, and some proprietary. RustCloud should maximize interoperability without unnecessarily imposing a third-party block's license on independently developed parts of the platform.

This appendix defines **License-Aware Composition**: assess the actual component sources, copyright holders, SPDX license expressions, dependencies, modifications, linking, distribution, remote network use and recipient rights before composing or shipping blocks; retain evidence in each Business Block Manifest. It is not a promise that an AGPLv3 component can always be isolated from the remainder of an assembly. Whether several components legally constitute separate programs, an aggregate, or a combined/derivative work depends on the specific code, interfaces, integration, and applicable law. Record unresolved classifications and obtain qualified legal review where material rather than claiming that a technical boundary settles them.

**Mandatory rule X001-01 — No license laundering:** Renaming symbols, globally replacing domain events, wrapping code in DDD contexts, running it in another container, or moving it to another repository **does not by itself remove** copyright or AGPL obligations.

## X001.2 Keep the LEGO metaphor precise

| LEGO concept | RustCloud architecture | Licensing consequence |
| --- | --- | --- |
| Brick | Independently developed business capability | Inventory its actual source, dependencies, and licenses |
| Studs / connectors | Versioned commands, events, APIs, schemas | Standard interfaces assist replaceability; they do not automatically establish legal separation |
| Baseplate | RustCloud domain contracts and runtime services | Keep independently developed core components clearly attributable |
| Assembly instructions | DDD workflows and policy rules | Distinguish original workflow design from copied implementation |
| Safety rules | OIDC identity, authorization, guardrails, audit | Compliance checks apply before build, integration, and distribution |
| Builder | Human developer or policy-governed AI agent | Generated or transformed code also requires provenance review |
| Packaged model | Infochain-certified system or device | Packaging, distribution and device rules must be reviewed separately |

**Ubiquitous Language remains mandatory:** A business concept must remain recognizable across the Business, Application, and Infrastructure Layers within its bounded context. Event mappings may translate names between bounded contexts, but do not alter the license of the originating implementation.

## X001.3 Integration boundary classes

Classify every external block before adoption:

| Class | Example integration | Default treatment |
| --- | --- | --- |
| **A — Independent implementation** | Original RustCloud service implementing documented business requirements | License chosen by its legitimate copyright holders; verify no protected code was copied |
| **B — Separate interoperating program** | Independently deployed office service reached over a documented network API | May remain separately licensed; review actual interaction and distribution facts |
| **C — In-process or tightly coupled combination** | Linking to a copyleft library, copying source, exchanging intimate internal structures | High copyleft compatibility risk; obtain legal review and/or appropriate license |
| **D — Direct fork or modified upstream** | Modified AGPL application or engine | Retain applicable AGPL obligations, including relevant source offers |
| **E — Commercially licensed integration** | Editor licensed from copyright holders under negotiated terms | Follow signed license; verify all needed rights and third-party dependencies |

**Integration Boundary** means the documented technical separation through which blocks exchange governed commands, events, queries or API calls. It supports replaceability and domain isolation but is **not itself a copyright boundary or copyleft exception**. An Anti-Corruption Layer maps models across Bounded Contexts and may sit at such a boundary; neither pattern changes the license of copied or combined code.

**Mandatory rule X001-02 — Boundaries are evidence, not immunity:** A NATS subject, HTTP API, plugin interface, process boundary, container, executable, or microservice can improve modularity. None is a legal safe harbor on its own. Review the degree of code sharing, coupling, purpose and actual manner of interaction.

**Independent Implementation** means an originally authored realization of permitted, documented requirements and behavior, without copying protected expression from upstream implementations. Provenance review should cover contributed and AI-generated code, included dependencies, compatible licenses and permissions; clean-room style precautions may help where legally appropriate but do not by themselves guarantee non-infringement, patent rights or unrestricted redistribution.

**Mandatory rule X001-03 — Do not copy upstream implementations into adapters:** Anti-Corruption Layers may translate publicly documented data and behavior, but any borrowed code must have a documented license basis. Prefer original adapters and ordinary interoperable protocols.

## X001.4 The RustCloud Business Block manifest

Each block **MUST** ship an auditable **Business Block Manifest** recording the following fields and the applicable Interface Contract and licensing evidence. The manifest must match the actual shipped component and be reviewed again after material source, dependency, integration or distribution changes; a `reviewStatus` field is not legal clearance or Infochain certification. The example is illustrative, **not a standardized parser schema**:

```yaml
apiVersion: rustcloud.io/v1alpha1
kind: BusinessBlock
metadata:
  name: document-editor-adapter
  owner: infochain
spec:
  boundedContext: Documents
  capabilities:
    - document.open
    - document.edit
  commands:
    - OpenDocument.v1
  events:
    - DocumentEdited.v1
  interfaces:
    - protocol: https
      contract: contracts/documents/v1/openapi.yaml
  identity:
    mechanism: oidc
    authorization: policy-enforced
  provenance:
    sourceRepository: https://example.invalid/replace-me # deliberately invalid example URL; replace with actual upstream source
    revision: REPLACE_WITH_COMMIT
    copyrightHolders: [REVIEW_REQUIRED]
    spdxLicenseExpression: REVIEW_REQUIRED
    modifications: [REVIEW_REQUIRED]
  distribution:
    sourceAvailable: REVIEW_REQUIRED
    binariesDistributed: REVIEW_REQUIRED
    deviceInstallationInformation: REVIEW_REQUIRED
  compliance:
    integrationClass: REVIEW_REQUIRED
    reviewStatus: pending
    approvedBy: null
```

A block lacking provenance or an approved license classification **MUST NOT** be included in an official Infochain distribution.

## X001.5 Commands, events and governance are stable contracts

The RustCloud core should own its **independently authored** domain contracts rather than inheriting an upstream application's internal model. For example:

```text
Business intent:        ApproveContract
Domain result:          ContractApproved.v1
Transport:              NATS / JetStream
Identity:               OIDC-authenticated actor or service identity
Authorization:          policy evaluation before command execution
AI agent:               may propose or request ApproveContract, not forge ContractApproved
External office block:  maps external document operations to documented contracts
```

The business service validates invariants, commits state and emits the event. The transport does not define business meaning; the LLM does not become an authorization authority. These architecture decisions improve interoperability and maintainability, **not** by themselves license compatibility.

## X001.6 AGPLv3 obligations and limitations

When AGPLv3 applies, review at least the following:

1. **Copying, modifying and conveying:** Preserve required copyright/license notices, provide applicable corresponding source, and comply with the applicable license terms.
2. **Network use:** AGPLv3 section 13 requires operators of *modified versions* supporting remote network interaction to prominently offer interacting users the Corresponding Source of that version, as specified by the license.
3. **Combined works:** Packaging or interfaces alone do not decide whether copyleft conditions reach another component. Get a specific legal assessment for deeply coupled integrations.
4. **Redistribution:** Infochain can choose whom to supply official binaries to, but generally cannot remove the AGPL redistribution rights of people who receive those covered binaries.
5. **Devices:** For covered software conveyed with a qualifying **User Product**, GPLv3 section 6 (incorporated into AGPLv3) may require Installation Information sufficient to install and execute modified versions, subject to the license's conditions.
6. **Additional restrictions:** Do not write an Infochain addendum that contradicts AGPLv3 recipient freedoms. Keep commercial-service terms separate from the software license.

**Mandatory rule X001-04 — Commercial services are separate from software rights:** No official-build, warranty, support, or trademark agreement may purport to cancel rights a recipient already has under the applicable open-source license.

## X001.7 Infochain commercial distribution model

Infochain may offer **officially built and tested packages, certified devices, managed installations, monitoring, updates, maintenance, warranties, training, and service-level agreements** for a fee or only to selected customers. The company is not ordinarily required to make every official binary build publicly available merely because it publishes source code.

Recipients of AGPL-covered binaries must retain the rights granted by AGPLv3. Other businesses can offer independent installation and support under their own branding, subject to applicable law and trademark rules. An official **Infochain-Certified Deployment** designation can identify a defined, verified build/configuration, supported release and applicable testing/support obligations, but does not confer governmental accreditation, GDPR certification, or exclusive rights to install, compile, or redistribute open-source software. Define the certificate owner, covered hardware and software versions, test evidence, validity and revalidation triggers; a partner may make the claim only under the documented mark and contract permissions.

Suggested repository separation:

```text
LICENSES/                     # Original applicable license texts
THIRD_PARTY_NOTICES.md        # Source, copyright, dependencies and notices
book/en/x001-appendix.md      # This architectural licensing policy
contracts/                    # Independently authored business APIs and events
blocks/                       # Individually identified capabilities/adapters
build/                        # Reproducible build definitions as applicable
commercial/                   # Separate service and certification terms
```

These are proposed documentation boundaries, not proof of legal independence.

## X001.8 External application candidates: Macro and ibisOffice

Treat Macro and ibisOffice as **candidate external capabilities** rather than code that RustCloud automatically acquires the right to fork or relicense. Before integration, verify the specific repository, commit, file-level licenses, authorship, API terms, trademark terms, and whether a separate commercial license is offered or required.

Preferred evaluation order:

1. Use a documented and appropriately licensed interface to a separately deployed application, with a RustCloud-owned adapter.
2. If appropriate, obtain a commercial license that expressly covers the intended deployment and distribution model.
3. Consider a direct AGPL integration only after determining and accepting the corresponding obligations.
4. If necessary, implement equivalent requirements independently, with clear code provenance and without copying protected implementation expression.

**Mandatory rule X001-05 — No assumed upstream rights:** Architecture diagrams, code-generation tools, DDD mappings, and business-event normalization do not grant rights not provided by upstream licenses or other legal permissions.

## X001.9 Release and architecture review checklist

Before a block reaches an Infochain-certified build, record answers to all of the following:

- [ ] What is the block's bounded context and Ubiquitous Language?
- [ ] Which repository, commit and copyright holders supplied the code?
- [ ] What are the exact SPDX license identifiers and third-party dependencies?
- [ ] Was any source, generated code, UI asset or implementation detail copied?
- [ ] Is the connection a genuinely separate program interaction or a likely combined work?
- [ ] Are commands and events versioned, independently documented and policy-governed?
- [ ] Are the necessary OIDC, tenant and authorization checks enforced?
- [ ] Is corresponding source made available as required, including network-use obligations?
- [ ] For device distribution, have installation-information duties been assessed?
- [ ] Are third-party attribution, trademark, patent and commercial-license terms addressed?
- [ ] Can RustCloud replace the block without changing its canonical domain contracts?
- [ ] Has a responsible reviewer approved integration and release?

**Mandatory rule X001-06 — No release without provenance:** Every distributed block requires a recorded license review, a traceable bill of materials, and an identified owner for compliance and security updates.

## X001.10 Architectural decision and open questions

**Proposed decision:** RustCloud adopts a license-aware LEGO architecture: **independent domain contracts, replaceable blocks, explicit integration boundaries, and per-block licensing evidence**. Infochain may commercialize certified delivery and support while preserving all recipient rights attached to the underlying software.

**Open questions for counsel and maintainers:**

- Which RustCloud components will be AGPLv3, permissively licensed, dual-licensed, or proprietary?
- Which external editor integrations are actually separate programs under the contemplated deployment?
- Which customer hardware configurations qualify as User Products?
- Who owns the RustCloud and Infochain marks, and what certification policy is appropriate?
- How will upstream license and dependency changes be detected before each release?

This appendix is **a proposed engineering policy, not legal advice**. Specific distribution and integration decisions need legal review.

## X001.11 Authoritative references

- GNU AGPLv3 license: https://www.gnu.org/licenses/agpl-3.0.html
- GNU GPLv3 license (including section 6): https://www.gnu.org/licenses/gpl-3.0.html
- GNU GPL/AGPL FAQ, including combined-program questions: https://www.gnu.org/licenses/gpl-faq.html
- SPDX license identifiers: https://spdx.org/licenses/
