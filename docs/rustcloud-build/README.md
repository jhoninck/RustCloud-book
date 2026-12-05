# RustCloud — Build and Proof-of-Concept Documentation

**Status:** procedures and acceptance plans; no hardware or integration POC is claimed to have passed.  
**Repository baseline:** commit `7678f7e` (`main`), the accepted commit adding the two POC specifications.  
**Target host:** Ubuntu 26.04.1 LTS on AMD Ryzen AI Max+ 395 (Strix Halo), 128 GB unified memory, 4 TB NVMe.

This directory contains **operational build instructions and test evidence requirements**. It does not redefine the architecture in `book/en/`. The architectural book remains authoritative for layers, bounded contexts, OIDC, NATS/JetStream, database policy and Appendix X003 technical-debt governance.

## Start here

| Order | Document | Purpose | Current status |
| --- | --- | --- | --- |
| 1 | [Stage 001 — Ubuntu 26.04.1 LTS on Strix Halo](001-ubuntu-26.04.1-strix-halo.md) | Verify the installation media; install and inventory a stable, recoverable host | Procedure drafted; hardware acceptance **NOT RUN** |
| 2 | [POC index and shared rules](poc/README.md) | Confirm prerequisites, source pinning, safety boundaries and evidence format | Specification only |
| 3 | [POC 01 — Video, audio and Rust-native mobile](poc/01-video-and-mobile.md) | Evaluate `videocall-rs`, local meetings, NATS media, authorization and mobile SDK behavior | **NOT RUN** |
| 4 | [POC 02 — Integrated file service](poc/02-file-service.md) | Compare OxiCloud and OpenCloud against Nextcloud/ownCloud; test OIDC and reference-only NATS events | **NOT RUN** |
| 5 | [POC 03 — Adaptive case management and tender workflows](poc/03-case-workflow-tenders.md) | Evaluate a limited mobile CMMN/BPMN case with optional DMN decision evaluation and guarded submission recording | **NOT RUN** |

**Dependency sequence:** first validate the Ubuntu host. Provision NATS, OIDC, TLS, databases and storage *when an individual POC gate requires them*, following the applicable upstream runbooks and the RustCloud contracts. These services are **not** preinstalled merely because they appear in the architecture or POC plans. The two POCs can be evaluated independently after their prerequisites are satisfied; numbering does not imply one must pass before the other.

## Authority and change boundaries

- **Architectural decisions:** `book/en/` in the repository. In particular Chapters 09, 11, 18, 19, 20 and Appendix X003. Read these before introducing another implementation or dependency.
- **Installation and tests:** `docs/rustcloud-build/`. Commands and recorded measurements belong here; do not present proposals as passing tests.
- **Implementation:** separately maintained Rust modules or upstream checkouts. POC documentation is not an implementation or license approval.
- **Databases:** PostgreSQL is an accepted tactical choice; redb remains preferred where suitable for RustCloud-owned embedded metadata. Kanidm retains its upstream-supported storage and exposes OIDC contracts.
- **NATS:** live media can use its transient path where appropriate; file integration events carry references and limited metadata, **never file payloads or access credentials**.

## How to record a result

For each test, record the host model, Ubuntu/kernel versions, source commit or immutable image digest, exact startup commands/configuration, test evidence, expected and actual results, and **PASS / FAIL / BLOCKED / NOT RUN**. Keep passwords, tokens and sensitive file contents out of logs committed to Git. POCs remain unaccepted until run on actual hardware and evaluated against their gates.

## Planned later host stages — not documents yet

The Stage 001 guide sketches potential Stage 002 (host baseline), Stage 003 (GPU/ROCm), Stage 004 (KVM) and Stage 005 (control-plane bootstrap). **No stage files or completed validations for those stages are claimed here.** Add each only when there is a reviewed procedure with a clear position in the build sequence.
