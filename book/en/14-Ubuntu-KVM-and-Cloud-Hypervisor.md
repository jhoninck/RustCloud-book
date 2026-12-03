![RustCloud virtualization architecture — Cloud Hypervisor versus Proxmox and VMware](images/14/virtualization.png)

*Figure 14.1 — RustCloud uses Ubuntu, Linux KVM and Cloud Hypervisor with a Rust-based management layer. Proxmox, VMware and QEMU/libvirt remain alternatives.*

# Chapter 14 — Ubuntu, KVM and Cloud Hypervisor: Why Not Proxmox or VMware?

**RustCloud — The Open Business Cloud**  
**Part II: Architecture and Technology Evaluation**  
**Copyright © 2026 Infochain N.V. and respective contributors**  
**License: [Creative Commons Attribution–ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0)**

> **Architecture decision under evaluation:** Use Ubuntu Server 26.04 LTS as the appliance host, Linux KVM as the hardware virtualization interface, and the Rust-based Cloud Hypervisor as the virtual machine monitor. Build a deliberately small RustCloud control plane around it. This is a proposed baseline, not a claim that the combination has already passed production qualification.

## 14.1 Why a business appliance needs virtualization

RustCloud is intended to arrive at a customer's premises as an appliance, not as a general-purpose data-center project. The customer should receive a working service with predictable support, updates and recovery procedures. Virtualization can make that service easier to operate: it separates guest applications from the host, allows reproducible operating-system images and gives us defined start, stop and restore operations.

Yet virtualization is not free. A virtual machine consumes memory, disk space and operational effort. It may also complicate use of the appliance's integrated GPU. We should run **only as many VMs as we can justify** rather than imitate a large enterprise cluster on a single compact computer.

The decision in this chapter is not *whether Proxmox or VMware is good software*. They are. The question is **which virtualization layer best suits an appliance company that intends to own its product, standardize its deployment and build its management code primarily in Rust**.

## 14.2 Separate the operating system, hypervisor and management platform

Three concepts are frequently conflated:

1. **Host operating system:** controls hardware drivers, memory, process execution, security policies and system updates.
2. **Hardware virtualization facility:** allows guest operating systems to execute safely on a physical CPU. On Linux, KVM exposes the kernel interface used by VM monitors.
3. **Virtual machine monitor and management plane:** a VMM such as Cloud Hypervisor or QEMU creates and runs guests; a higher-level platform provisions them, authenticates administrators, coordinates backups and displays their health.

RustCloud's proposed arrangement is:

```text
Customer users and RustCloud business services
                 |
          RustCloud control plane
         (Rust provisioning/API)
                 |
         Cloud Hypervisor (VMM)
                 |
         Linux KVM + host services
                 |
          Ubuntu Server 26.04 LTS
                 |
          AMD Strix Halo appliance
```

This is a conceptual view, not a literal stack of isolated processes. In practice, KVM is part of the Linux kernel, and some management and network-security services run directly on the host. **Cloud Hypervisor is not a replacement for Ubuntu or KVM.**

## 14.3 Our requirements come before the product choice

For the first RustCloud appliance, the virtualization layer should:

- Run on the selected AMD x86-64 hardware under our chosen Ubuntu LTS release.
- Support unattended provisioning from version-controlled configuration.
- Offer a documented interface that Rust code can call without screen-scraping or depending on a large administrator UI.
- Support isolated Linux guests, virtual disks and networking.
- Permit deterministic shutdown, restart, image rebuild and restoration.
- Support security hardening of the management interface and separation of privileges.
- Avoid unavoidable per-appliance hypervisor licensing expenditure.
- Remain maintainable across security updates and future hardware revisions.
- Leave sufficient CPU, memory and GPU access for the customer's main workload.
- Make it possible to measure VM operation and integrate it with central fleet management.

We should *not* prematurely demand clustering, automatic multi-site failover or enterprise-scale live migration. The current RustCloud recovery strategy is **optional encrypted remote backup plus shared standby appliances or temporary remote VMs**, not guaranteed ten-second failover. That makes a smaller virtualization platform viable.

## 14.4 Why Ubuntu Server 26.04 LTS?

Ubuntu Server provides a mature Linux environment for KVM, storage, network security and AMD graphics drivers. It has a published release and security-maintenance lifecycle, packaging, diagnostics and a broad administrator ecosystem.

We choose **Ubuntu Server 26.04 LTS** as our intended host baseline for consistency with the wider RustCloud architecture. Ubuntu announced its release on **23 April 2026**. Standard maintenance is scheduled through **May 2031**, with optional extended support subject to Canonical's applicable offerings.

This does **not** by itself certify the AMD Ryzen AI MAX+ 395 for every required workload. We must test firmware, IOMMU configuration, suspend/resume behavior, storage and networking, and especially the specific ROCm/kernel/driver combination on our exact appliance model.

Host security should include an explicit update policy, full-disk encryption where operationally feasible, minimized services, restricted management access, logging and a tested recovery mechanism. Choosing Ubuntu is a maintenance commitment, not a substitute for one.

## 14.5 KVM: the underlying virtualization engine

Linux **Kernel-based Virtual Machine (KVM)** is a kernel facility for hardware-assisted virtualization. Userspace VMMs interact with KVM to create guest memory regions, configure virtual CPUs and run guests. Modern Intel and AMD processors provide virtualization extensions that KVM can use.

For RustCloud, KVM has three advantages:

- It is already part of our Linux-based host architecture.
- It avoids tying the guest execution mechanism to one commercial management suite.
- Multiple VMMs can use it, leaving a possible migration path if Cloud Hypervisor later proves unsuitable.

KVM is **not written in Rust**, and our Linux kernel will still include C and other implementation languages. Rust-first describes our **new product code and selected userspace components**, not a claim that the entire execution stack is Rust.

## 14.6 What Cloud Hypervisor actually provides

[Cloud Hypervisor](https://github.com/cloud-hypervisor/cloud-hypervisor) is an open-source virtual machine monitor implemented in Rust. It emphasizes modern server and cloud guests with minimal legacy device emulation. Its architecture makes it a plausible fit for an appliance running a known set of Linux guest images rather than arbitrary desktop operating systems and legacy peripherals.

Its documented capabilities include:

- VM creation, boot, pause, resume, shutdown and deletion.
- Virtual CPU, memory, block device and network configuration.
- A local HTTP-style API exposed through a Unix-domain socket.
- Snapshot/restore and live migration subject to documented prerequisites and compatibility limits.
- VirtIO-oriented devices and support for selected PCI passthrough configurations.

**Version-specific qualification (Cloud Hypervisor v55.0, released 19 November 2026):** the upstream release requires a host Linux kernel of **at least 6.8**; live migration has an explicit supported version-compatibility policy (migration *from* the previous two releases, not unrestricted backwards migration); and Intel TDX support was removed pending reimplementation. These details belong to the cited v55.0 release, not to an unpinned RustCloud deployment. The RustCloud acceptance matrix must lock the Cloud Hypervisor release, Ubuntu kernel, CPU architecture, guest images, device configuration and snapshot/migration path before promising portability or recovery. See the [v55.0 release notes](https://www.cloudhypervisor.org/blog/cloud-hypervisor-v55.0-released/) and [upstream release documentation](https://github.com/cloud-hypervisor/cloud-hypervisor/releases).

The critical attraction for RustCloud is not that Cloud Hypervisor magically handles everything. It is that **a focused Rust VMM can be driven by our own small, testable Rust orchestration layer**.

For example, the control plane can translate a versioned VM manifest into Cloud Hypervisor configuration, create the disk image, configure networking and call API actions such as `/vm.create` and `/vm.boot`. We can build fleet-specific policies without taking ownership of a large existing virtualization management product.

Cloud Hypervisor also publishes a [threat model](https://github.com/cloud-hypervisor/cloud-hypervisor/blob/main/docs/threat-model.md). It explicitly treats some API inputs and restored snapshot artifacts as trusted. Accordingly, **we must not expose the VM management socket to applications, tenants or the public network**. A small privileged controller with narrow authorization is safer than broadly granting root or hypervisor API access.

## 14.7 Why not Proxmox VE as the default appliance host?

[Proxmox Virtual Environment](https://www.proxmox.com/en/products/proxmox-virtual-environment/overview) is a serious, mature and open-source virtualization platform. It combines KVM/QEMU VMs, LXC containers, storage, networking, backup integration, clustering and a web management interface. For a conventional IT department managing many heterogeneous VMs, these are real strengths.

**Proxmox is not rejected because it is insecure, obsolete or proprietary.** It is a different product category.

### Reasons not to use it as RustCloud's default

**A management platform we do not need in full.** A compact customer appliance has a small and standardized set of VMs. It does not need to expose the full surface area of a general-purpose virtualization administration environment.

**A host operating-system choice.** Proxmox VE is built around Debian and its own integrated host stack. RustCloud has selected Ubuntu Server for a unified driver, tooling and AI-validation baseline. Running Proxmox would mean maintaining another host distribution and installation model, not simply adding a Rust library to Ubuntu.

**Two control planes.** RustCloud already needs its own device enrollment, tenant-aware authorization, application provisioning, updates, backup checks and customer support interface. Installing Proxmox adds another substantial administration plane whose policies and lifecycle would have to be reconciled with ours.

**Less direct ownership of the appliance experience.** Proxmox is designed to be managed as Proxmox. RustCloud is designed to hide infrastructure details from the customer. An application-specific VM controller can expose only the actions our support process actually permits.

**Rust-first consistency.** While Proxmox uses and contributes to Rust in parts of its ecosystem, its overall management stack is not a Rust-native replacement for our intended control plane. This is a consistency consideration, not a criticism of Proxmox's engineering quality.

### Reasons we might still use Proxmox

Proxmox could be a useful **development laboratory, integration-test host or fallback deployment platform**. If testing reveals that Cloud Hypervisor lacks essential device support, mature host tooling or practical recovery features, Proxmox deserves renewed consideration. Its integrated administration and backup capabilities may outweigh the advantages of building our own orchestration.

**Conclusion:** Proxmox would reduce some engineering work at the cost of a larger platform and a second management architecture. For a standardized appliance, we prefer to test a smaller component first.

## 14.8 Why not VMware ESXi and vSphere?

[VMware vSphere](https://www.vmware.com/products/cloud-infrastructure/vsphere) is a long-established commercial virtualization platform with mature enterprise administration, workload mobility, monitoring and operational practices. It is designed to serve organizations with significant virtualization estates.

Our objections are chiefly **commercial and architectural**:

1. **License and subscription exposure.** Following the Broadcom licensing changes, commercial VMware offerings increasingly use subscription-based entitlements and product bundles. License policy and support access can materially affect long-term appliance margins.
2. **Dependence on a commercial platform vendor.** RustCloud is intended to operate rented appliances for years. We want core functionality, upgrade schedules and support economics to remain under Infochain N.V.'s control wherever reasonably possible.
3. **Product scale mismatch.** Enterprise features have value in enterprise data centers, but may be unnecessary on a single-purpose SME appliance.
4. **Host and driver fit.** Our intended environment is Ubuntu/KVM with AMD AI tooling. Substituting ESXi would require a separate hardware compatibility, driver and GPU-compute strategy.
5. **Customer simplicity.** A RustCloud tenant should see a managed business service, not an enterprise VMware management console.

VMware could still be appropriate for a customer that **already runs a compatible vSphere estate** and wants RustCloud workloads integrated into that estate. Interoperability is useful even when VMware is not our standard appliance platform.

**Conclusion:** VMware is not inherently technically inferior. It is a poor economic and operational default for the low-cost, open, centrally managed appliance we want to deliver.

## 14.9 What about QEMU with libvirt?

[QEMU](https://www.qemu.org/) with [libvirt](https://libvirt.org/) is the most credible open-source alternative to Cloud Hypervisor for RustCloud. It supports a broader range of guest configurations, emulated hardware, management tooling and established workflows. It runs with KVM acceleration on Linux.

This is **not the same choice as Proxmox**: QEMU/libvirt can be deployed directly on Ubuntu without adopting Proxmox's Debian-based platform.

Why test Cloud Hypervisor first? Rust implementation, a relatively focused API, a modern-device philosophy and a potentially smaller guest-emulation surface. Why keep QEMU/libvirt on our shortlist? It is mature, more flexible and may solve real hardware or compatibility problems that would otherwise force RustCloud to invent complicated workarounds.

We should decide through a **side-by-side proof of concept**, not through language preference alone.

## 14.10 Comparison matrix

The table below evaluates **fit for the proposed RustCloud appliance**, not overall technical merit. “More” and “less” describe relative engineering scope, not independently benchmarked performance.

| Criterion | Cloud Hypervisor + Ubuntu | QEMU/libvirt + Ubuntu | Proxmox VE | VMware vSphere/ESXi |
|---|---|---|---|---|
| Default host OS fit | Native to selected Ubuntu design | Native to selected Ubuntu design | Separate Debian-based host stack | Separate hypervisor platform |
| Rust-based VMM | **Yes** | No | QEMU-based | No |
| Automated VM API | Documented Unix-socket API | Mature libvirt API | REST API | Enterprise APIs |
| General guest/device flexibility | Focused modern guests | Broad | Broad | Broad within supported hardware |
| Integrated administration UI | RustCloud must build one | Optional third-party tooling | Included | Included |
| Built-in appliance-specific policies | RustCloud develops them | RustCloud develops them | Custom integration needed | Custom integration needed |
| Snapshot/restore | Available; test prerequisites | Available; test prerequisites | Integrated workflows | Integrated workflows |
| Licensing model | Open source | Open source | Open source; optional support subscriptions | Commercial entitlements to evaluate |
| Main trade-off | More orchestration to build | Broader management/compatibility surface | Additional full management platform | Cost, vendor and platform dependence |

No row establishes GPU passthrough or AI-inference compatibility. That requires an independent test on the selected Strix Halo device and driver stack.

## 14.11 The GPU question: why the host may need to run AI directly

The Ryzen AI MAX+ 395 is attractive partly because CPU and GPU workloads can share a large memory pool. But **unified memory does not imply that multiple VMs can simultaneously access the integrated GPU in a supported manner**.

A device passed through to a VM may no longer be available to the Ubuntu host. Mediated sharing, SR-IOV and virtual GPU support vary by chipset, firmware, drivers and virtualization stack. We must not assume these capabilities exist for our particular AMD integrated GPU.

For the first prototype, the least speculative arrangement is:

- Run the AI inference runtime directly on the Ubuntu host, with tightly controlled access to GPU resources.
- Run a small Linux business-service VM under Cloud Hypervisor.
- Expose host AI functionality to the guest through an authenticated, locally restricted application interface.
- Measure the resulting security boundaries, throughput and resource interference.

The host-based inference process still requires strict isolation, quotas, patching and threat analysis. If later testing establishes reliable and supportable GPU passthrough or sharing, we can revisit VM placement.

## 14.12 What Cloud Hypervisor does *not* give RustCloud

This is the most important caveat. Choosing a VMM does not deliver a complete appliance product.

We still must implement or integrate:

- Declarative VM definitions, version pinning, disk/image creation and cloud-init provisioning.
- Privilege separation, API authorization and secure local transport.
- Guest image updates, compatibility testing and predictable rollback.
- Host nftables policies, WireGuard networking, bridge/TAP configuration and tenant isolation.
- Resource reservations so that a guest or AI job cannot starve the appliance.
- Observability, alerts, health checks and controlled service restarts.
- Consistent application backups, encrypted offsite copies, retention and restore verification.
- Standby appliance activation, recovery instructions and protections against accidentally reviving stale copies.
- Signed releases, vulnerability response and centrally managed fleet updates.

We should see this as **deliberate product development scope**. The smaller VMM reduces inherited management software, but increases the amount of responsibility Infochain N.V. accepts.

## 14.13 Snapshot is not backup; backup is not disaster recovery

Cloud Hypervisor supports VM snapshots and restores, but its API documentation makes clear that snapshots are initiated when the VM is paused. Snapshots can include memory and device state; application disks and database consistency require separate engineering. Storage destinations, retention, offsite encryption and restoration on replacement hardware are not solved merely by calling `/vm.snapshot`.

For the currently selected RustCloud model:

1. Protect local business data with application-consistent recovery points.
2. Create and verify encrypted offsite backups only for customers subscribed to that service.
3. Maintain a small **shared pool of standby hardware**, rather than a powered-on duplicate for every customer.
4. Restore to a new appliance, or a temporary remote VM if the use case permits.
5. Document achievable **recovery time (RTO)** and **recovery point (RPO)** based on actual tests, with no unsupported ten-second claim.

GPU-based AI tasks may be unavailable or slower on an ordinary cloud recovery VM. Core files and business applications must have a defined recovery profile separate from GPU acceleration.

## 14.14 Proposed proof of concept: compare before committing

We should qualify Cloud Hypervisor against QEMU/libvirt on exactly the same appliance and representative guest workload.

### Required test sequence

1. **Host qualification:** boot Ubuntu 26.04 LTS; verify CPU virtualization, IOMMU, network devices, NVMe and AMD AI driver support.
2. **VM creation:** create one VM from a version-controlled manifest, without interactive administration.
3. **Lifecycle:** start, stop, restart and rebuild it; verify behavior after host reboot and power interruption.
4. **Isolation:** prove management API access is restricted; verify no unintended inbound exposure and test guest-to-host boundaries.
5. **Storage:** write and recover business data; validate a consistent restore and verify file checksums.
6. **Networking:** test LAN clients, disconnected internet, reconnection, WireGuard tunnels and firewall rule rollback.
7. **AI co-existence:** run local model inference while the guest is active; measure CPU, memory, GPU usage, latency and power draw.
8. **Operational maintenance:** update a guest image, update the VMM and host, roll back where supported and document failure recovery.
9. **Comparison:** repeat the core tests on QEMU/libvirt and score development effort, reliability, performance and maintainability.

### Acceptance criteria

The proof of concept passes only when the VM can be **recreated from source-controlled configuration**, operated through restricted management interfaces, restored from verified backup and monitored without a technician manually fixing hidden state. Performance and reliability must be measured, not inferred from the implementation language.

A failure of critical GPU, security or restoration requirements should reopen the choice of VMM. We must not make Cloud Hypervisor an ideological requirement.

## 14.15 Decision record

| Decision field | RustCloud position |
|---|---|
| **Decision** | Evaluate Ubuntu Server 26.04 LTS + KVM + Cloud Hypervisor as default appliance virtualization stack |
| **Primary rationale** | Rust-first controllable component, simple API, modern Linux guest fit and no required commercial hypervisor license |
| **Main alternatives** | QEMU/libvirt on Ubuntu; Proxmox VE; VMware vSphere/ESXi |
| **Key advantage over Proxmox** | Avoid adding a separate all-purpose appliance management platform and Debian host stack |
| **Key advantage over VMware** | Reduce commercial licensing dependence and preserve control of the host design |
| **Biggest accepted cost** | RustCloud must own provisioning, security, lifecycle, backups, monitoring and upgrade orchestration |
| **Critical unknowns** | Real Strix Halo GPU compatibility, operational tooling, recovery consistency, performance and device support |
| **Exit criterion** | Change VMM if the proof of concept fails on critical security, compatibility or supportability requirements |
| **Current status** | **Proposed architecture; production qualification pending** |

## 14.16 Closing perspective

The simplest solution is not necessarily the one with the fewest lines of software. Proxmox and VMware provide sophisticated systems that took years to build. Rejecting them means accepting that some of those responsibilities become ours.

Nevertheless, RustCloud is not trying to sell a generic hypervisor. It is trying to deliver **a small, repeatable, rented business appliance**, centrally supported by Infochain N.V., capable of running secure business software and private AI at the customer's premises.

For that purpose, a Linux KVM host plus a focused Rust virtual machine monitor is a credible starting point. We choose it because it gives us a practical chance to keep the deployed system understandable and the RustCloud interface under our control—not because every other virtualization platform is inferior.

> **Engineering principle:** Select the smallest infrastructure component that meets the verified requirements, and account honestly for everything the component does not provide.

The next chapter can examine *how the selected VM infrastructure will be generated from code*, but that implementation should begin only after the hardware and virtualization proof of concept establishes a reliable baseline.

---

## References and further reading

1. [Ubuntu 26.04 LTS release and lifecycle](https://ubuntu.com/about/release-cycle).
2. [Linux kernel: KVM documentation](https://www.kernel.org/doc/html/latest/virt/kvm/).
3. [Cloud Hypervisor project and documentation](https://github.com/cloud-hypervisor/cloud-hypervisor).
4. [Cloud Hypervisor API reference](https://github.com/cloud-hypervisor/cloud-hypervisor/blob/main/docs/api.md).
5. [Cloud Hypervisor snapshot and restore](https://github.com/cloud-hypervisor/cloud-hypervisor/blob/main/docs/snapshot_restore.md).
6. [Cloud Hypervisor threat model](https://github.com/cloud-hypervisor/cloud-hypervisor/blob/main/docs/threat-model.md).
7. [Proxmox VE product overview](https://www.proxmox.com/en/products/proxmox-virtual-environment/overview).
8. [Proxmox VE architecture and virtualization technologies](https://github.com/proxmox/pve-docs/blob/master/pve-intro.adoc).
9. [VMware vSphere](https://www.vmware.com/products/cloud-infrastructure/vsphere).
10. [Broadcom: VMware licensing changes](https://knowledge.broadcom.com/external/article/313548/vmware-end-of-availability-of-perpetual-licensing-and-saas-services.html).
11. [libvirt: QEMU/KVM driver](https://www.libvirt.org/drvqemu.html).

*The descriptions above reflect publicly documented capabilities and the proposed RustCloud requirements as of December 2026. Features, licensing and support conditions may change. The analysis is not a vendor certification or independent performance benchmark.*
