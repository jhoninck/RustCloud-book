# RustCloud — Proof-of-Concept Chapters

**Status:** test specifications; not executed on the Ryzen AI Max+ 395.  
**Architecture baseline:** accepted RustCloud book through commit `2d90623`; later changes must preserve Chapters 09, 11, 20, 21, 25 and 26 and Appendix X003.  
**POC documentation:** POCs 01 and 02 were added in commit `7678f7e`; POC 03 is a proposed new test specification. None has been executed.  
**Build documentation index:** [RustCloud build guide](../README.md).  
**Host prerequisite:** [Stage 001 — Ubuntu 26.04.1 LTS on Strix Halo](../001-ubuntu-26.04.1-strix-halo.md).

Read in this order:

1. **[POC 01 — Video, audio and native mobile](01-video-and-mobile.md)** — test `videocall-rs`, its NATS media path and real client behavior.
2. **[POC 02 — Integrated file service](02-file-service.md)** — evaluate OxiCloud and OpenCloud against Nextcloud/ownCloud file workflows, OIDC and reference-only NATS events.
3. **[POC 03 — Adaptive case management and tender workflows](03-case-workflow-tenders.md)** — compare CMMN, BPMN and DMN components through a mobile tender-participation scenario; do not treat a recorded submission as verified `TenderSubmitted`.

## Shared rules

- These are *POC chapters*, not new chapters of the architectural book. Canonical decisions remain in `book/en/09-Architecture-layers.md`, `11-re-usable-RUST-components.md`, `18-Storage-and-Database-Architecture.md`, `19-Identity-and-Access-Management.md`, `20-Application-Architecture.md`, and `x003-appendix.md`.
- Record a **specific upstream commit or immutable image digest** before running each candidate. Do not equate its current `main` branch with a tested release.
- Start with a dedicated test tenant, test users and synthetic files. Never expose a development service or NATS endpoint to the public Internet.
- Stage 001 must pass; NATS, OIDC, TLS, durable storage and mobile devices are prerequisites *to relevant gates*, not assumed preinstalled.
- Record failures as failures. Do not patch upstream internals or silently replace its supported database before completing the unmodified baseline.
- A viable component can use PostgreSQL or an embedded database; Rust-first is a preference, not permission to override an application's supported persistence model.
- No production rollout, vendor selection, certification, or automatic business authority is implied.

## Acceptance recording

For each gate mark **PASS**, **FAIL**, **BLOCKED** or **NOT RUN** and attach command output, screenshots where useful, logs with secrets removed, source revision, operating-system and hardware details, and any deviation from the upstream procedure. A blocked gate is not a pass.
