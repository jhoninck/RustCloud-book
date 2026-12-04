# Chapter 20a — Real-Time Communications: Video, Voice and Rust-Native Clients

> **Status:** proposed RustCloud architecture and integration requirements, not an assertion that RustCloud already operates a communications service.  
> **Dependency:** read [Chapter 20 — Application Architecture](20-Application-Architecture.md), including the NATS/JetStream infrastructure contracts, first.  
> **Primary upstream:** [security-union/videocall-rs](https://github.com/security-union/videocall-rs), as examined on **4 December 2026**. Pin and reassess an actual upstream commit before incorporating source code.

## 1. Why communications belongs here

RustCloud needs more than messaging between business services. Companies also need **person-to-person and person-to-application communications**: secure voice and video calls, screen sharing, meetings, notifications, and ultimately telephone-system integration. These functions must work across desktops, browsers, and mobile devices without making an external cloud service the mandatory authority over company communications.

The preceding architecture chapter establishes **NATS** as a selectable infrastructure transport. This chapter comes **after** that foundation because the upstream `videocall-rs` project already uses NATS to distribute media packets between its Rust relay servers. Its NATS use is a technical transport decision, **not** a new source of business authority or a reason to put all business events on a media data path.

**Preferred implementation strategy:** evaluate, integrate, and contribute to `videocall-rs` rather than rebuilding an existing Rust communications stack. A new RustCloud adapter or component is justified only by a documented gap, compatibility requirement, or security boundary.

## 2. What the upstream project already provides

At the referenced documentation revision, the [upstream README](https://github.com/security-union/videocall-rs) describes a **beta** project, used for non-critical production workloads. Its published components and capabilities are **starting points for verification**, not pre-certified RustCloud features.

| Capability | Upstream project/component | RustCloud position |
| --- | --- | --- |
| Browser meetings | `dioxus-ui`, Rust/Dioxus compiled to WebAssembly | Reuse the UI and client contracts where compatible with RustCloud identity and accessibility requirements |
| Native Rust client library | `videocall-client` | Prefer the shared Rust client core over separately reimplementing business logic for each device |
| **Native iOS and Android integration** | **`videocall-sdk` with UniFFI bindings** | **First-class requirement:** share Rust media/session code; provide thin OS-specific shells for camera, microphone, permissions, background execution, notifications, and distribution |
| Headless/native device streaming | `videocall-cli` | Consider for appliance camera feeds and diagnostic endpoints, subject to privacy, device authorization, and resource limits |
| Transport ingress | `actix-api` WebTransport and WebSocket servers | Reuse behind authenticated RustCloud tenant-aware gateways; do not make relays public without hardening |
| Meeting control plane | `meeting-api` (Axum, database-backed) | Adapt meeting creation, membership, invitations, and host actions to RustCloud identity and approval policies |
| Relay backbone | **NATS pub/sub** | Reuse as a separately isolated media plane; establish distinct credentials, subjects, quotas, and observability |
| Wire data | `videocall-types` / Protocol Buffers | Pin, version, and test wire compatibility; do not relabel media packets as CloudEvents |
| Audio/video | `videocall-codecs`, Opus, VP9, `neteq` | Validate platform codecs, hardware acceleration, jitter, latency, quality, and accessibility on actual devices |
| Operations | Nix, native development stack, monitoring, optional Helm charts | Adapt to RustCloud's Ubuntu appliance packaging; Kubernetes must not become a prerequisite |

**Important distinction:** a Rust SDK with iOS/Android bindings is **not the same thing as two finished, supported store-ready mobile applications**. RustCloud must validate camera and audio APIs, call UI, app lifecycle, permission prompts, push notifications, build/signing pipelines, and release processes on both platforms. `videocall-rs` already eliminates much low-level reinvention, but these product responsibilities remain.

## 3. Reference architecture and bounded contexts

```text
                   RustCloud business applications
             CRM  |  Meetings  |  Tender  |  Support
                         |
          versioned Communications application interface
       meeting requests | participation | permissions | logs
                         |
          Communications business bounded context
         meeting ownership | membership | consent rules
                         |
             approved application operations
                         |
     +-------------------+---------------------+
     |                                         |
OIDC/policy adapter                         RTC adapters
(identity/tenant)                   (videocall-rs meeting-api)
                                               |
                  +----------------------------+------------------+
                  |                                               |
       Rust/Dioxus browser                   Rust-native mobile SDKs
       Rust/native CLI                       iOS + Android (UniFFI)
                  |                                               |
                  +--------------+--------------------------------+
                                 |
                    WebTransport / WebSocket
                                 |
                          Rust relay servers
                                 |
                   isolated NATS media subjects
                                 |
                          receiving relays
                                 |
                    remote meeting participants
```

The diagram denotes **logical interfaces**, not a requirement for each box to be an independently deployed microservice. `videocall-rs` meeting and relay processes may run on the same appliance as their NATS instance during development. Production topology depends on performance, failure isolation, customer requirements and explicitly tested capacity.

### 3.1 Business, application, and infrastructure responsibilities

- **Business Layer / Business Service interface:** defines the meaning and invariants of `Meeting`, `Participant`, `Invitation`, `Host`, `RecordingConsent`, and, if introduced, `CallSession`. Meeting ownership and admissible participation must be decided by the owning Communications domain, not by NATS, a relay or an AI agent.
- **Application Layer / Application Service interface:** coordinates admission, invitation, client session setup, business-event publication, consent checks, audit entries, and any authorized recording or transcription workflows. These are replaceable integrations behind versioned interfaces.
- **Infrastructure Layer / Infrastructure Service interface:** delivers NATS connectivity, streaming ingress, encryption, codec execution, identity mechanisms, persistence, observability and operational recovery. Infrastructure reports transport facts, not domain approval.

**Context boundaries:** a CRM call, Tender clarification meeting, or Support session belongs to its originating business workflow. Communications owns meeting participation and communications-specific rules. Other bounded contexts reference meetings through published interfaces and map external terms explicitly; they do not inherit the Communications domain model. AI speech transcription or meeting summarization may **propose** CRM actions but cannot approve or execute protected business transitions without the required authorization.

## 4. NATS: two different kinds of traffic

RustCloud already distinguishes **business commands**, **authoritative domain events**, **integration events**, and infrastructure transport. Communications adds a high-rate **ephemeral media packet stream**. It is essential not to confuse them.

| Traffic | Examples | Delivery and authority |
| --- | --- | --- |
| Media plane | Encoded audio/video frames, packet diagnostics | Low-latency forwarding via isolated NATS Core subjects or upstream-compatible transport; bounded backpressure, stale-packet discard and meeting-scoped access; **not authoritative business events** |
| Control plane | Join request, leave, mute, device state, reconnect, diagnostics | Authenticated operations with documented idempotency and room/session scoping; transient state must not be mistaken for verified user identity |
| Domain / integration events | `MeetingCreated`, `ParticipantAdmitted`, `MeetingEnded`, `RecordingConsentChanged` (illustrative names) | Published only from authoritative domain transitions through versioned RustCloud contracts; use transactional outbox / JetStream when durable delivery is required |
| Audit, retention and compliance | Access decisions, recording consent, deletion, incident traces | Durable separately governed storage, tenant-scoped permissions and documented retention policy |

The above event names are **proposals**, not claims about existing `videocall-rs` events. NATS subjects and Protocol Buffer message types must be mapped from a pinned upstream revision. CloudEvents 1.0 envelopes are appropriate **for RustCloud integration events**, not automatically for video frames or upstream wire packets.

Media subjects should be isolated from ordinary business-message subjects in permissions, credentials, rate limits and, where needed, separate accounts or clusters. **Subject naming alone is not tenant isolation**: a relay must authenticate callers and enforce room membership before subscribing or publishing. Disconnections, duplicate packets and reconnections cannot grant new rights.

## 5. Video, voice, and mobile specifications

### 5.1 Video and collaboration

Required evaluation cases are one-to-one calls, multi-person meetings, camera switching, screen sharing, mute controls, join/rejoin flows, degraded-network recovery, and participant admission/removal. Test adaptive resolution and frame rate on the target Ubuntu/Strix Halo host, ordinary laptops and real phones. A successful demonstration video does not prove a guaranteed participant capacity or latency service-level objective.

### 5.2 Voice over IP (VoIP) and telephony

**IP voice inside a `videocall-rs` meeting is not automatically SIP telephony.** The upstream platform transports audio between its own clients but is not documented as a complete PBX, SIP registrar, PSTN gateway, emergency-calling system, call-center product, or telecom billing platform.

RustCloud should specify a **separate, replaceable SIP/PSTN interoperability adapter** for any later requirement involving external phone numbers, SIP trunks, DTMF, codecs/transcoding, voicemail, call routing, emergency services, number portability or regulated recording. Any bridge must translate identities and media under explicit contracts, not assume NATS subjects are SIP call legs. Do **not** promise ordinary phone-number calling in the first communications milestone.

### 5.3 Rust-native Android and iOS

The `videocall-sdk` **UniFFI bindings for iOS and Android are a core design advantage**. Preserve shared Rust types, session handling, networking, codec decisions and security-critical logic as far as the upstream libraries permit; isolate device-native UI and operating-system facilities behind thin bindings. Validate at least:

- iOS microphone/camera entitlements, permission dialogs, audio session handling, CallKit integration requirements, APNs notifications, foreground/background limitations and signed device builds.
- Android runtime camera/microphone permissions, audio focus, camera lifecycle, foreground-service constraints, telecom/notification integrations where appropriate, architecture-specific binaries and signed release builds.
- Network transitions between Wi-Fi and mobile data, sleep/wake, reconnect after app suspension, Bluetooth/headset switching, mute behavior and battery usage.
- Accessibility, captions, screen-reader support, enterprise deployment/MDM compatibility and an offline/poor-network user experience.

These are **RustCloud acceptance criteria**, not claims that the current SDK implements all OS integrations. Prefer making changes upstream when they can be contributed safely and maintained long term.

### 5.4 Browser compatibility and transport fallback

Upstream documents WebTransport over QUIC/HTTP3 with WebSocket fallback and support for Chrome/Edge/Brave and Safari; it explicitly lists **Firefox as unsupported** in the reference README. Verify exact browser/mobile versions before publishing a support matrix. QUIC/UDP routing, proxy behavior, enterprise firewalls, TLS configuration, and fallback latency are deployment tests; WebSocket fallback must not bypass authentication or policy decisions.

## 6. Identity, encryption, recording, and privacy

1. **Identity:** integrate RustCloud's OIDC provider and delegated authorization through a verified server-side adapter. A JWT from one application is not automatically a valid meeting token. Enforce tenant, user, meeting and role scope on every join or privileged action; deny cross-tenant access by default.
2. **Transport confidentiality:** upstream describes TLS 1.3 protection between client and relay for WebSocket/WebTransport. The relay can access decrypted media. **Do not describe this as independently verified end-to-end encryption (E2EE).** E2EE would need an additional design, key lifecycle and security review.
3. **Consent:** recording, transcription, translation, AI note-taking and analytics must each have defined legal basis, notice, access policies, retention and deletion behavior. A meeting-join action is not blanket approval of all processing.
4. **Local-first:** prefer customer-controlled media/control infrastructure and document any off-appliance or third-party dependency. Customer control does not imply customer ownership of the rented hardware. No silent media export to outside AI systems.
5. **Security:** apply the Chapter 19 identity rules and Appendix X002 privacy requirements. Validate relay authentication, log redaction, token rotation, session expiry, replay controls, NATS authorization, availability and vulnerability handling before production use.

## 7. Deployment on the RustCloud AI appliance

The initial target is **Ubuntu 26.04.1 LTS on the Ryzen AI Max+ 395 with 128 GB unified memory and 4 TB NVMe**. This chapter does not prescribe that all media be GPU accelerated or that the GPU/ROCm stack is required for basic audio/video calls. Begin with a CPU-compatible upstream build; benchmark hardware codec paths separately and keep enough RAM/CPU budget for KVM and local AI.

Use a **pinned upstream revision**, a reproducible build recipe and recorded license files. The repository documents Nix-based local development (including NATS and a meeting API) and optional Helm/container deployment. RustCloud must qualify an appliance-native service topology and secure boot/restart workflow; installing Kubernetes is not a prerequisite for evaluation.

```bash
# Source checkout for an isolated, non-production evaluation.
git clone https://github.com/security-union/videocall-rs.git
cd videocall-rs
git rev-parse HEAD    # record the exact revision in the build log

# Consult the upstream README and project prerequisites before running:
# make dev
# Upstream's developer stack may bypass authentication without OAuth credentials.
# NEVER expose that development configuration to a public or untrusted network.
```

The first RustCloud integration should run **in an isolated development network**, not with open relay ports on an Internet-facing production appliance. Document CPU/RAM load, simultaneous streams, packet loss, jitter, reconnect times, media quality, permissions and logs under reproducible load. Do not equate upstream demo scaling with measured RustCloud appliance capacity.

## 8. Implementation sequence and acceptance gates

| Gate | Implementation milestone | Evidence required |
| --- | --- | --- |
| C01 | Reproduce pinned upstream stack on Ubuntu; isolate NATS development credentials | Build log, exact commit, licenses, configuration, working two-browser call |
| C02 | Connect RustCloud OIDC and meeting-scoped admission | Invalid-token, wrong-tenant, expired-membership and unauthorized-host tests all fail closed |
| C03 | Integrate Rust-native iOS/Android SDKs | Real-device video/audio calls, reconnection, background handling and permission tests; signed builds |
| C04 | Establish controlled media/control-plane separation | Versioned contract mapping, NATS permission tests, packet-loss/overload tests, no business-event confusion |
| C05 | Measure appliance throughput and resilience | Repeatable concurrent-session results, CPU/RAM/network traces, restart and failover behavior |
| C06 | Add privacy-sensitive functions only after governance approval | Recording/transcription consent, retention/erasure and audit test evidence |
| C07 | Evaluate external SIP/PSTN interconnection, if commercially necessary | Separate adapter and regulatory/interoperability acceptance; not part of C01–C03 |

**Initial functional slice:** one Ubuntu-hosted, self-managed meeting service; two browser participants; then one Android and one iOS device through the shared Rust SDK; authenticated tenancy and no recording by default. Success is based on tests, not on treating upstream roadmap claims as implemented RustCloud features.

## 9. Upstream maintenance and licensing

The upstream repository presents the code as **dual-licensed MIT OR Apache-2.0**. Verify the licenses of the **actual pinned revision, bundled media assets, dependencies, contributed changes and redistributed binaries** under [Appendix X001](x001-appendix.md). A permissive repository license does not certify third-party codecs, operating-system SDKs or telecom compliance. Track upstream security advisories and favor upstream contributions over long-running divergent forks.

Key upstream sources:

1. [videocall-rs repository and README](https://github.com/security-union/videocall-rs) — architecture, media transport, mobile SDKs, browser support, license and stated beta status.
2. [videocall-sdk source directory](https://github.com/security-union/videocall-rs/tree/main/videocall-sdk) — shared Rust mobile bindings and platform implementation details to verify at a pinned commit.
3. [videocall-rs architecture documentation](https://github.com/security-union/videocall-rs/tree/main/docs) — implementation and operational design, subject to upstream changes.
4. [Chapter 20 — Application Architecture](20-Application-Architecture.md) — RustCloud NATS, DDD, interfaces, identity and messaging conventions.
5. [Chapter 19 — Identity and Access Management](19-Identity-and-Access-Management.md); [Appendix X002 — Privacy by Design](x002-appendix.md); [Appendix X001 — License Boundaries](x001-appendix.md).

**Decision:** adopt `videocall-rs` as the **preferred candidate for the communications building block**. Do not claim completed implementation, production readiness, native mobile application delivery, universal browser support, E2EE or PSTN calling until the corresponding gates pass.
