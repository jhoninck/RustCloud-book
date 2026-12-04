# RustCloud POC 01 — Video, Audio and Rust-Native Mobile

**Status:** specified, not yet executed.  
**Target:** Ubuntu 26.04.1 LTS on AMD Ryzen AI Max+ 395, 128 GB unified RAM, 4 TB NVMe.  
**Primary candidate:** [security-union/videocall-rs](https://github.com/security-union/videocall-rs).  
**Architectural references:** `book/en/09-Architecture-layers.md`, `11-re-usable-RUST-components.md`, `19-Identity-and-Access-Management.md`, `20-Application-Architecture.md`, `x003-appendix.md`.

## 1. User need and first scope

A RustCloud user must be able to launch or join a reliable voice/video meeting from the workplace and eventually from a Rust-native mobile client. The first demonstration is **two test participants in one local meeting**: microphone and camera, joining/leaving, reconnecting and comprehensible audio. This is intentionally narrower than a completed office communications suite.

`videocall-rs` is an *upstream reuse candidate*, not a preselected production component. Its repository describes a Rust media stack, web application, native CLI, iOS/Android SDK bindings, and NATS-backed media transport. An SDK is **not** a finished enterprise mobile application. SIP trunks, PSTN dialing, emergency calling and recording are **outside this first POC**.

## 2. Prerequisites and risk boundaries

1. Pass [Stage 001](../001-ubuntu-26.04.1-strix-halo.md); retain a system snapshot or recovery point.
2. Have two test devices, microphone/headset, cameras and an isolated LAN. Record network topology and whether a second participant uses a separate host.
3. Review upstream [README](https://github.com/security-union/videocall-rs), the [Rust workspace](https://github.com/security-union/videocall-rs/blob/main/Cargo.toml) and the [Dioxus UI instructions](https://github.com/security-union/videocall-rs/tree/main/dioxus-ui). Confirm current build prerequisites **at the pinned revision**. The project currently documents Nix and `process-compose` for a native development stack; do not assume old Docker Compose tutorials are still valid.
4. Check repository and dependency licenses at the pinned revision, including media codecs, client SDKs and any optional services.
5. Keep the upstream test stack isolated; never connect its development NATS instance to RustCloud production subjects. Use TLS and trusted test certificates before exposing microphone/camera flows beyond loopback.
6. Require verified user identity and meeting-scoped authorization before considering RustCloud integration. Upstream demo login is not automatically equivalent to Kanidm OIDC or tenant isolation.

## 3. Capture the exact source and environment

Use these *inspection* commands first; do not run the stack until the current upstream runbook has been checked.

```bash
mkdir -p ~/rustcloud-pocs
cd ~/rustcloud-pocs
git clone https://github.com/security-union/videocall-rs.git
cd videocall-rs
git rev-parse HEAD
git status --short
sed -n '1,200p' README.md
sed -n '1,160p' dioxus-ui/README.md
uname -a
```

Record the commit SHA. Inspect the versioned development instructions, supply a dedicated test NATS configuration, and follow their exact documented start procedure. **There is deliberately no invented one-command startup sequence in this chapter.** Save the service configuration and the actual start command as test evidence.

## 4. Gate-by-gate demonstration

| Gate | Action | Evidence required |
| --- | --- | --- |
| V01 — Reproduce upstream | Build/start the **unmodified** pinned development stack on the Ubuntu host | SHA, commands, build logs, exposed ports, service health |
| V02 — Browser meeting | Connect two independent browser participants; use both camera and microphone | Join/rejoin logs, codecs negotiated, screenshots, audio/video observations |
| V03 — NATS separation | Inspect the actual NATS topology/subjects and confirm media uses a transient path; show that no recording/file payload is written to JetStream by accident | Sanitized subject inventory and traffic observations; whether any JetStream services are separate |
| V04 — Network resilience | Disconnect a client briefly, reconnect; repeat with limited bandwidth and packet loss | Reconnect time, packet loss, audio disruption and recovery measurements |
| V05 — Identity and tenants | Test unauthorized meeting joins, expired sessions, and a participant from a distinct test tenant | Denials and policy traces; **BLOCKED** until an adapter is implemented if upstream does not provide equivalent controls |
| V06 — Mobile SDK | Build the documented Rust SDK/bindings and make a real call on at least one Android or iOS device | Device/OS, SDK revision, permission behavior, logs; distinguish SDK from complete app |
| V07 — Resources and licensing | Record CPU, memory, process load, network usage, dependencies and applicable license notices | Measurements on the Ryzen host and a pinned dependency/license inventory |

**Identity caution:** A participant's possession of a meeting URL is not sufficient access control. A media transport's TLS protection also does not prove end-to-end encryption; document the actual trust and key-management model.

## 5. RustCloud integration boundary

- **Business responsibility:** users, meetings, invitations and recording permissions must belong to accountable bounded contexts. AI may suggest actions but may not grant meeting authority.
- **Application responsibility:** translate verified OIDC identity into meeting-scoped authorization and adapt public upstream APIs; never let a media relay approve business decisions.
- **Infrastructure responsibility:** NATS Core can relay transient media. RustCloud's durable JetStream business events remain separate, versioned and small. Do not assume upstream media packets are RustCloud CloudEvents.
- **Mobile:** evaluate the reusable Rust core and native iOS/Android bindings independently of the final workplace UI, permissions model and app distribution.

## 6. Decision record

| Field | Observation |
| --- | --- |
| Host model / firmware / Ubuntu / kernel | NOT RUN |
| Upstream SHA / dependencies / licenses | NOT RUN |
| V01–V07 gate results | NOT RUN |
| Major gaps and adaptations | NOT RUN |
| Security and privacy assessment | NOT RUN |
| Resource and network measurements | NOT RUN |
| Decision: adopt / adapt / reject / investigate | **Undecided** |

**Exit condition:** No production selection until V01–V04 and V07 pass, mobile and OIDC/tenant gaps are explicitly categorized, and the replacement/upgrade risk is recorded under Appendix X003.
