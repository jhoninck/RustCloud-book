# Chapter 13 — The Physical AI Appliance: Why Not NVIDIA/Olares? Why Not Apple M3? Why Strix Halo?

**RustCloud — The Open Business Cloud**  
**Copyright © 2026 Infochain N.V. and respective contributors**  
**License:** [Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0)

> **Status:** Architecture evaluation, not a completed hardware qualification. Figures and software compatibility reflect published information available in December 2026; procurement decisions require measurements on actual units.

## 13.1 The question is not “Which chip is fastest?”

RustCloud provides a **rented, locally installed Managed AI Appliance**, with Infochain retaining ownership of the rented hardware. Device sales are outside this business model; independently built deployments permitted by applicable software licenses are a separate matter, not an Infochain appliance sale. It must keep files, business applications and private AI working at an SME's premises, and it must be reproducible, centrally maintained and replaceable when hardware fails. The appliance is part of a business service, not a personal AI workstation or a benchmark demonstration.

Consequently, a winning processor does not necessarily make a winning appliance. The right comparison considers the *entire operational system*:

- Can we install and control the host operating system, hypervisor, firewall and update process?
- Can the same physical machine run ordinary business workloads and private AI without making either unreliable?
- Can a preconfigured replacement restore the customer from an encrypted backup?
- Can we buy, deploy and support a fleet at an acceptable monthly rental cost?
- Can customers use RustCloud from Windows, macOS, Linux, Android, iOS and the browser regardless of the appliance hardware?
- Can we verify memory, storage, network security, power, model inference and backup restoration in repeatable tests?
- Can we avoid unnecessarily restricting the software and the customers to a single hardware vendor?

The hypothesis of this chapter is that **AMD Strix Halo—specifically Ryzen AI MAX+ 395—is a promising first reference platform**, not that NVIDIA or Apple products are inherently inferior.

## 13.2 Start by separating operating systems, platforms and processors

The proposed alternatives are not identical categories:

1. **Olares** is an open-source personal cloud software platform. **Olares One** is a particular hardware appliance using an Intel processor and an NVIDIA RTX 5090 Laptop GPU. Olares OS can also be installed on supported other hardware; it is not itself a GPU architecture.
2. **NVIDIA** is a supplier of GPU accelerators and AI software. NVIDIA-equipped devices range from machines with discrete GPUs to the Grace Blackwell-based **DGX Spark**, which has its own coherent unified-memory architecture.
3. **Apple M3** is a *family* of Apple Silicon processors. A basic M3 system, an M3 Max and an M3 Ultra Mac Studio have materially different memory ceilings, performance and costs. The M3 family is also not the latest Apple platform as of December 2026.
4. **AMD Strix Halo** is a family of x86-64 accelerated processing units (APUs). The Ryzen AI MAX+ 395 combines a 16-core/32-thread CPU and Radeon 8060S integrated GPU with a shared system memory architecture.

Comparing a 24 GB NVIDIA discrete GPU directly with an Apple M3 Ultra configuration or a 128 GB AMD unified-memory system without specifying workloads would be misleading.

## 13.3 A reference specification, not a marketing slogan

The initial hardware profile to evaluate is:

| Requirement | Proposed reference configuration | Why it matters |
|---|---|---|
| Processor | AMD Ryzen AI MAX+ 395 | General x86-64 workloads and local AI on one platform |
| CPU | Up to 16 cores / 32 threads | Business applications, databases, background services and VMs |
| GPU | Integrated AMD Radeon 8060S | Local model inference without a separate GPU card |
| System memory | Prefer a 128 GB configuration | Shared budget for OS, business services, VMs and AI models |
| Memory bandwidth | Up to 256 GB/s, according to AMD platform specifications | Important for memory-bandwidth-sensitive inference |
| Storage | Enterprise-appropriate NVMe capacity; redundancy where hardware permits | Customer data, VM images, local snapshots and model files |
| Networking | Reliable wired Ethernet, ideally with a managed-service interface | Customer LAN, encrypted backups and monitoring |
| Host | Ubuntu Server 26.04 LTS, subject to complete validation | Linux KVM, software firewall and AMD GPU stack |
| Virtualization | Cloud Hypervisor on Linux KVM | Declarative VM provisioning and lifecycle management |
| Form factor | Quiet, serviceable compact appliance | Usable in a small office with limited space and cooling |

**Important:** 128 GB unified system memory is **not** 128 GB of dedicated VRAM, and does not mean all 128 GB can be allocated to the GPU while the CPU, host and VMs continue to operate. Usable GPU allocation, firmware settings and model capacity must be measured on the chosen appliance.

AMD describes Ryzen AI MAX+ 395 systems with up to 128 GB of unified memory, a Radeon 8060S GPU and up to 256 GB/s memory bandwidth. These figures characterize the platform; they are not RustCloud application benchmarks.

Sources: [AMD product specifications](https://www.amd.com/en/products/processors/laptop/ryzen/ai-300-series/amd-ryzen-ai-max-plus-395.html), [AMD product announcement](https://newsroom.amd.com/news/amd-announces-expanded-consumer-and-commercial-ai/), [AMD guidance on variable graphics memory](https://www.amd.com/en/blogs/2025/faqs-amd-variable-graphics-memory-vram-ai-model-sizes-quantization-mcp-more.html).

## 13.4 Why not NVIDIA-powered Olares One as the default?

![Illustration of Olares One (NVIDIA-based appliance)](images/13/olares-one.png)

*AI-generated product illustration; not an official manufacturer photograph.*

### 13.4.1 What Olares does well

Olares deserves serious attention. It combines an open-source personal cloud OS, application deployment and AI workload management. Olares One pairs the platform with NVIDIA CUDA acceleration; its published specifications list an **RTX 5090 Laptop GPU with 24 GB dedicated VRAM**, an Intel Core Ultra 9-class CPU, and substantial conventional system RAM.

For workloads that fit in its dedicated GPU memory, an NVIDIA platform can provide excellent performance and access to a mature CUDA software ecosystem. This is a genuine advantage, not something to dismiss merely because RustCloud is Rust-first.

Olares also demonstrates that customers value **a finished personal-cloud product**, a coherent app experience and convenient local AI—not merely an operating system and a collection of packages. RustCloud should study that product experience carefully.

Sources: [Olares One specifications](https://www.olares.com/docs/one/spec), [Olares architecture](https://www.olares.com/docs/developer/concepts/system-architecture), [Olares OS](https://www.olares.com/os).

### 13.4.2 Why RustCloud does not adopt it as its default host

**Different architectural starting point.** Olares has its own application platform and a Kubernetes-centered architecture. RustCloud has already established a different evaluation path: an Ubuntu host, Linux KVM, a Rust VM controller, Cloud Hypervisor, and application interfaces selected after examining existing products. Adopting Olares as the appliance's primary OS would change those boundaries and increase integration work.

**Dedicated GPU memory is an important constraint.** A 24 GB GPU may run many highly useful models very fast, but models exceeding that VRAM allocation typically require techniques such as quantization, offloading or multiple devices, depending on the runtime. Olares One's additional system RAM is not interchangeable with dedicated GPU VRAM at the same performance level.

**Cost and product overlap.** RustCloud would be paying for a hardware/software proposition whose product-management responsibilities overlap with its own. This is not a criticism of Olares; it is a question of whether an independent commercial platform should build its own core on a competing integrated stack.

**GPU driver and AI stack dependency.** NVIDIA's CUDA ecosystem is a strength, but also establishes a defined software compatibility and maintenance path. RustCloud aims to preserve optionality across inference engines wherever practical.

**Fleet economics and servicing.** RustCloud must evaluate spare-unit availability, warranty, component replacement, price volatility, installation time and rental margins. A desktop-AI performance winner might not be the best device to deploy and service by the hundreds.

This is **not** a rejection of NVIDIA hardware. Discrete NVIDIA GPUs may be appropriate for specialized high-throughput inference, AI model development or a premium RustCloud offering. The default SME appliance simply needs a different optimization target.

### 13.4.3 What about NVIDIA DGX Spark?

DGX Spark should be treated as a *separate* NVIDIA alternative, not conflated with Olares One. NVIDIA describes DGX Spark as a Grace Blackwell system with **128 GB coherent unified memory**, so the statement that “NVIDIA is limited to 24 GB VRAM” would be false as a general claim.

DGX Spark may be attractive for AI development and inference, but introduces a different ARM-based platform, NVIDIA-specific software considerations and its own cost/support profile. The RustCloud reference architecture is x86-64 with Linux KVM and commodity-like VM portability. DGX Spark would therefore require a separate qualification program rather than a drop-in replacement.

Sources: [NVIDIA DGX Spark](https://www.nvidia.com/en-us/products/workstations/dgx-spark/), [DGX Spark hardware guide](https://docs.nvidia.com/dgx/dgx-spark/hardware.html).

## 13.5 Why not Apple M3 as the default?

![Illustration of Apple Mac Studio (M3 Ultra)](images/13/apple-mac-studio.png)

*AI-generated product illustration; not an official manufacturer photograph.*

### 13.5.1 Apple's real strengths

Apple Silicon offers an impressive combination of energy efficiency, integrated CPU/GPU operation, unified memory, quiet packaging and mature tools for on-device machine learning. Apple M3 Max configurations support up to **128 GB unified memory**; the later M3 Ultra Mac Studio supports substantially more, with published configurations reaching **512 GB**.

For a dedicated local AI workstation, a Mac may be excellent. Apple's platform should be evaluated fairly rather than dismissed on performance or memory capacity.

Sources: [Apple M3 family announcement](https://www.apple.com/newsroom/2023/10/apple-unveils-m3-m3-pro-and-m3-max-the-most-advanced-chips-for-a-personal-computer/), [Apple Mac Studio M3 Ultra announcement](https://www.apple.com/newsroom/2025/03/apple-unveils-new-mac-studio-the-most-powerful-mac-ever/).

### 13.5.2 The problem is platform control, not compute quality

**The RustCloud appliance is a Linux server first.** Our intended software controls include KVM-based virtualization, host-managed Linux firewalling, reproducible operating-system installation and a tightly controlled update pipeline. A Mac running macOS is not a native Ubuntu/KVM appliance.

**Linux on Apple Silicon is improving but is not interchangeable with supported Linux on x86.** Asahi Linux announced support for selected M3-series Macs in September 2026, but specifically reported that M3 GPU acceleration and full display-controller support were not yet available; the M3 Ultra Mac Studio was also not supported in that announcement. These are source-dated limitations, not a claim about all future Apple Silicon releases. Making a fleet depend on that port would create avoidable platform qualification work.

**macOS virtualization is not Linux KVM.** Apple's virtualization mechanisms may be useful for other applications, but our Cloud Hypervisor controller and host policies would need adaptation rather than simple reuse.

**Hardware procurement and lifecycle.** A commercial rental service must manage replacement inventory, storage failure, repair arrangements, remote provisioning and predictable unit cost. Apple's integrated product design and repair model must be examined against those requirements rather than presumed suitable for an unattended business appliance.

**Integration portability.** We want one standardized Linux host image across customer appliances. Bringing in a second host OS and architecture before the MVP succeeds would multiply testing, support and recovery combinations.

Sources: [Asahi Linux M3 update](https://asahilinux.org/2026/09/m2-episode-1/), [Asahi M3 feature matrix](https://asahilinux.org/docs/platform/feature-support/m3/).

### 13.5.3 “Why not Apple M3?” is not “Why not Apple forever?”

Apple's M3 family is one snapshot in a moving product line. By late 2026, Apple has announced newer Mac Studio systems. A fair architecture decision compares the specific products available when RustCloud actually purchases hardware, rather than assuming M3 remains Apple's strongest option.

More importantly, **Macs should remain first-class RustCloud clients**. Rejecting Apple as the default server host does not mean rejecting macOS, iOS or iPadOS desktop and mobile applications.

## 13.6 Why Strix Halo is the most coherent *first* candidate

![Illustration of an AMD Ryzen AI MAX+ 395 Strix Halo mini PC](images/13/amd-strix-halo.png)

*AI-generated product illustration of a representative appliance; not an official manufacturer photograph.*

The proposed AMD platform combines properties that matter together for RustCloud:

### 13.6.1 x86-64 compatibility

The Ryzen AI MAX+ 395 uses the x86-64 architecture and supports AMD virtualization features. This aligns with an Ubuntu Linux KVM host and conventional Linux server applications. It simplifies the initial build, test and standby-replacement process compared with simultaneously supporting x86 and ARM host variants.

### 13.6.2 A meaningful shared memory pool for local AI

A 128 GB memory configuration offers the possibility of holding comparatively large quantized models alongside ordinary software, within the actual GPU-allocatable and system-reserved limits. This suits an SME appliance expected to run documents, databases and AI workloads, not just one high-speed model benchmark.

The trade-off is that shared memory may offer less bandwidth than high-end discrete GPU VRAM. A model that fits is not necessarily a model that responds fast enough under multiple concurrent users. We must measure **tokens per second, time to first token, memory pressure and behavior while VMs remain active**.

### 13.6.3 CPU and GPU in one compact system

An integrated GPU reduces the need for a separate, power-hungry desktop GPU card. For small offices, compactness and manageable acoustics matter. However, the system's actual **wall-plug idle power, sustained-load power, fan noise and thermal stability** depend on the complete appliance design, not just the APU's configurable TDP.

### 13.6.4 Linux and an evolving ROCm path

AMD documents Linux GPU compute support for the Radeon 8060S/gfx1151 family. This makes Strix Halo a credible candidate for a Linux-first AI appliance. However, supported versions and kernel fixes matter: a statement that “ROCm supports Strix Halo” does not guarantee that our selected Candle model, allocator, kernel, firmware and Cloud Hypervisor setup work together flawlessly.

The project has chosen **Ubuntu Server 26.04 LTS as its target baseline**, but a pinned, supported combination of ROCm, kernel, firmware and inference runtime must be validated and documented before deployment. An earlier supported image may be required temporarily for development or compatibility troubleshooting.

Sources: [ROCm compatibility for Ryzen](https://rocm.docs.amd.com/projects/radeon-ryzen/en/latest/docs/compatibility/compatibilityryz/native_linux/native_linux_compatibility.html), [ROCm system requirements](https://rocm.docs.amd.com/projects/install-on-linux/en/latest/reference/system-requirements.html), [RDNA3.5 optimization notes](https://rocm.docs.amd.com/en/latest/reference/system-optimization/rdna3-5.html).

### 13.6.5 An operating model that fits rental

The customer pays for an ongoing service rather than buying experimental AI hardware. Infochain N.V. retains ownership of its rented appliances under the applicable contract and can standardize OS images, hardware inventory, backups and replacements. A customer controls authorized business-data processing and day-to-day use under the agreed access boundaries, but neither a rental nor a vendor-certified image by itself transfers title, grants Infochain unrestricted access, or establishes a general legal or cybersecurity certification. A compact, common x86-64 platform is a sensible starting hypothesis for this model.

The business case must include **hardware financing, failure rates, replacement stock, electricity, transport, on-site labor, warranties and end-of-life recycling**. Performance per euro at purchase is only one part of total cost of ownership.

## 13.7 An explicit product comparison

| Evaluation criterion | Olares One (NVIDIA) | Apple M3 family | AMD Strix Halo reference |
|---|---|---|---|
| Primary product identity | Finished AI/personal-cloud appliance | Mac computers/workstations | APU available in third-party mini-PC designs |
| CPU architecture | x86-64 Intel | ARM-based Apple Silicon | x86-64 AMD |
| Linux KVM/Cloud Hypervisor baseline | Possible on suitable Linux host, not Olares's defining model | Not a native macOS capability; Linux support model-specific | Matches intended Linux KVM baseline |
| AI accelerator path | CUDA, discrete NVIDIA GPU | Metal / Apple ML frameworks | AMD GPU / ROCm-compatible path to validate |
| Representative memory | 24 GB dedicated RTX 5090 Laptop GPU VRAM plus system RAM | Varies: up to 128 GB M3 Max; up to 512 GB M3 Ultra | Up to 128 GB unified system memory |
| Main strength | Mature CUDA acceleration and integrated software experience | Power-efficient, polished system with high-end unified memory options | One Linux/x86 machine combining general compute and large shared AI memory |
| Main integration risk | Product/stack overlap; dedicated VRAM constraint for Olares One | Host OS and architecture mismatch | ROCm/inference maturity and shared-resource contention |
| RustCloud status | Study as product and possible specialist hardware | Support as client; not preferred host | **Reference candidate for prototype** |

**Do not read this table as a performance ranking.** Different memory systems, thermal envelopes and model implementations make direct FLOPS, bandwidth and marketing benchmark comparisons unreliable. We need the same models, quantization, context length, concurrency and power measurement procedure on each candidate.

## 13.8 The virtualization question: where does AI run?

RustCloud's first priority remains **reproducible virtual-machine infrastructure**. The Ryzen's GPU is integrated with the APU, and robust multi-tenant GPU passthrough or mediated sharing cannot be assumed.

The first prototype should therefore separate the two concerns:

- **Ubuntu host:** owns the GPU driver, firewall, WireGuard tunnels, hardware monitoring and VM lifecycle controller.
- **Cloud Hypervisor guest:** runs an ordinary Linux business workload without requiring GPU passthrough.
- **Local AI service:** initially runs on the host or in a carefully isolated supported environment with controlled access to GPU resources.
- **RustCloud service API:** allows authorized business applications and VMs to request AI inference without direct access to the GPU device or host control plane.

This architecture is a **prototype hypothesis**, not permission to expose the host to untrusted workloads. The AI API must authenticate clients, enforce quotas, sanitize permissions and maintain logging. Host-side inference expands the trusted computing base and needs hardening.

Later, we can evaluate device passthrough, suitable GPU virtualization capabilities and stronger workload isolation. The first release should not promise features we have not demonstrated on the hardware.

## 13.9 Memory budgeting is more important than a maximum-model screenshot

Consider a **hypothetical** 128 GB appliance budget:

| Consumer | Illustrative reserved memory |
|---|---:|
| Ubuntu host, monitoring, filesystem cache | 8–12 GB |
| Business VMs and application services | 24–40 GB |
| File caching, databases and background tasks | 8–16 GB |
| AI model weights, context/KV cache and runtime | Remaining available budget |
| Safety margin | Explicit headroom required |

These are planning ranges, **not hardware measurements** and not necessarily additive without checking overlaps in VM allocation and host caches. The actual share allocatable to the GPU is constrained by firmware, driver, runtime and operating-system requirements.

An AI model that consumes all available memory is a poor basis for a business service if a spreadsheet edit, backup or file upload then causes the machine to thrash or crash. **Business service availability has priority over model size.**

Our inference acceptance tests should therefore record worst-case behavior under realistic concurrent customer load, not only isolated peak tokens per second.

## 13.10 Network, storage and physical security matter as much as the APU

The appliance will store potentially sensitive business data and operate unattended. The specification must cover:

- **Storage durability:** NVMe health, filesystem recovery, snapshots, integrity checks and tested backups. Local RAID is not a backup.
- **Boot protection:** firmware controls, verified boot where supported, encrypted storage and securely managed recovery keys.
- **Network isolation:** existing customer router by default; host nftables, outbound WireGuard, no exposed SSH or Cloud Hypervisor management API.
- **Serviceability:** serialized hardware inventory, spare units, documented replacement process and secure wipe before reuse.
- **Power continuity:** appropriate UPS and graceful shutdown policy where required; offsite backup is an optional paid service, not an implied entitlement.
- **Supply-chain controls:** supplier firmware update process, device provenance, vulnerability tracking and tested update rollback.

GDPR-by-design begins with data minimization, access control, encryption and retention. Choosing a chip or keeping AI local does **not** automatically demonstrate compliance with GDPR or NIS2 obligations.

## 13.11 The replacement-machine test

For a rental platform, a failed appliance should not become an artisanal repair project. The most useful evaluation may be this:

> **Can a technician take a blank replacement unit, deploy the approved configuration, restore a verified customer backup and resume service with a documented procedure?**

That requires reproducible VM definitions, versioned host configuration, protected keys, application-consistent backup data, compatible hardware and a restoration runbook. Local VM snapshots alone will not survive the loss of the machine that stores them.

The recovery objective should be measured in the laboratory first. We are deliberately *not* promising sub-ten-second automatic failover. Affordable remote backup and a shared pool of standby machines are the currently preferred model, available as customer-selected services.

## 13.12 An honest power and cost comparison

Marketing specifications frequently cite processor TDP, GPU theoretical throughput or model benchmark scores. None is enough to calculate monthly rental economics.

We should measure:

1. **Idle electricity:** plugged in, network connected, applications idle.
2. **Normal business workload:** active users, file sync, database operations and modest AI usage.
3. **AI peak:** sustained model inference with defined token/context/concurrency settings.
4. **Combined peak:** AI plus VM, backup, file transfer and database activity.
5. **Thermal stability:** 24–72-hour load and recovery cycles in a realistic office environment.
6. **Recovery:** time and labor required to rebuild a standby unit.

A useful financial model is:

`Monthly cost = hardware amortization + electricity + storage + maintenance + replacement reserve + support + optional offsite services`

A claim such as “Strix Halo is cheaper and greener” requires data from the actual candidate boxes under equivalent workloads. The architecture should remain open to a different chip if the measurements favor it.

## 13.13 The decision matrix and disqualifying conditions

Suggested **initial** weights for a RustCloud fleet evaluation:

| Criterion | Weight |
|---|---:|
| Host compatibility and reproducibility | 25% |
| Business workload stability and security | 20% |
| AI quality, throughput and usable memory | 20% |
| Total ownership/rental cost | 20% |
| Power, heat, noise and support logistics | 10% |
| Hardware supply and replacement availability | 5% |
| **Total** | **100%** |

Disqualify any unit that cannot demonstrate secure host management, recoverable local data, reproducible deployment or stable operation under the agreed business workload, no matter how strong its AI benchmarks.

The numbers above are **a proposed decision framework**, not scored results. We should run identical tests on at least one Strix Halo reference unit and a realistic alternative before standardizing procurement.

## 13.14 What the MVP must prove

The minimum hardware demonstration should meet these acceptance criteria:

- [ ] Ubuntu Server is installed reproducibly on the selected appliance.
- [ ] KVM and Cloud Hypervisor boot and manage a Linux guest from versioned configuration.
- [ ] A guest can be stopped, recreated and restored without undocumented manual intervention.
- [ ] The host firewall denies unauthorized inbound access; remote management uses protected connections.
- [ ] The selected ROCm and Rust inference runtime work on the integrated GPU under the pinned OS/kernel/firmware combination.
- [ ] Business workloads remain responsive during local AI inference, with enforced memory and CPU budgets.
- [ ] Idle, normal and peak wall-plug power and thermal behavior are measured.
- [ ] File/database backup consistency and standby restoration are demonstrated.
- [ ] Windows, macOS, Linux, iOS and Android access is designed at the service-interface level; native clients are validated separately.
- [ ] Component supply, replacement plan, warranty and monthly rental cost are documented.

**Only after these tests** can the reference configuration become an approved RustCloud production appliance.

## 13.15 Conclusion: Why Strix Halo, for now

NVIDIA/Olares One is a credible alternative for CUDA-centered AI and an important example of an integrated personal cloud. Apple's M3 family shows what efficient, tightly integrated local AI hardware can achieve, and Apple's higher-end M3 Ultra configurations demonstrate that large unified memory is not uniquely an AMD advantage.

Nevertheless, **the Ryzen AI MAX+ 395 is the most coherent first candidate for the specific RustCloud architecture currently under evaluation**: x86-64 Linux, Cloud Hypervisor, business VMs, local GPU inference, compact packaging and a shared memory configuration with room for both AI and business software.

This is a *working engineering decision*, not a declaration of hardware superiority. It can be reversed if power, performance, compatibility, security, serviceability or rental economics do not pass testing.

The next chapter should examine the host software and virtualization model systematically, without assuming that choosing the hardware has already solved storage, identity, synchronization or application integration.

---

## References and further reading

1. AMD, [Ryzen AI MAX+ 395 specifications](https://www.amd.com/en/products/processors/laptop/ryzen/ai-300-series/amd-ryzen-ai-max-plus-395.html).
2. AMD, [Ryzen AI MAX platform announcement](https://newsroom.amd.com/news/amd-announces-expanded-consumer-and-commercial-ai/).
3. AMD, [Variable graphics memory and local AI](https://www.amd.com/en/blogs/2025/faqs-amd-variable-graphics-memory-vram-ai-model-sizes-quantization-mcp-more.html).
4. AMD, [ROCm Linux compatibility](https://rocm.docs.amd.com/projects/radeon-ryzen/en/latest/docs/compatibility/compatibilityryz/native_linux/native_linux_compatibility.html).
5. AMD, [RDNA3.5 optimization and kernel notes](https://rocm.docs.amd.com/en/latest/reference/system-optimization/rdna3-5.html).
6. Olares, [Olares One specifications](https://www.olares.com/docs/one/spec).
7. Olares, [Architecture documentation](https://www.olares.com/docs/developer/concepts/system-architecture).
8. NVIDIA, [DGX Spark](https://www.nvidia.com/en-us/products/workstations/dgx-spark/).
9. Apple, [M3 family announcement](https://www.apple.com/newsroom/2023/10/apple-unveils-m3-m3-pro-and-m3-max-the-most-advanced-chips-for-a-personal-computer/).
10. Apple, [M3 Ultra Mac Studio](https://www.apple.com/newsroom/2025/03/apple-unveils-new-mac-studio-the-most-powerful-mac-ever/).
11. Asahi Linux, [M3 series support update](https://asahilinux.org/2026/09/m2-episode-1/).
12. Asahi Linux, [M3 hardware support status](https://asahilinux.org/docs/platform/feature-support/m3/).

*Editorial note:* Product specifications, operating-system compatibility and software support change. Verify the referenced source versions again at the time of hardware qualification. Third-party trademarks remain the property of their respective owners; inclusion does not imply endorsement.
