# Chapter 4 — Rust and the Technology Leaders

## Linus Torvalds, Elon Musk, and what their positions tell us about systems programming

**RustCloud — The Open Business Cloud**  
**Copyright © 2026 Infochain N.V. and respective contributors**  
**License:** [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/)

> The important question is not whether influential technology leaders *like* Rust. It is why some of the most demanding computing environments are taking its engineering trade-offs seriously.

## 4.1. Beyond celebrity endorsements

Programming languages are sometimes presented as movements with famous supporters and opponents. That makes for memorable headlines, but it does not help an engineer decide how to build a maintainable system.

For RustCloud, the significance of prominent industry figures is more concrete. Their public positions reveal how established software organizations confront old assumptions about performance, compatibility, memory safety, and the cost of changing a large codebase.

Linus Torvalds and Elon Musk illustrate different responses. Torvalds has overseen Rust's admission into an exceptionally mature, C-dominated open-source codebase: the Linux kernel. Musk has acknowledged Rust's merits while publicly defending C for certain very low-level, performance-sensitive work. Neither example justifies treating Rust as a universal solution. Together, they illuminate the actual design decisions facing RustCloud.

This chapter separates **documented events**, **reported opinions**, and **RustCloud's architectural conclusions**.

## 4.2. Why the Linux kernel matters

The Linux kernel is one of the most consequential software systems in the world. It runs servers, embedded devices, smartphones, and much of the infrastructure on which modern computing depends. Its codebase has historically been dominated by C, with some architecture-specific assembly and other supporting tools.

Adding a new implementation language to the kernel is not an ordinary technology upgrade. Kernel code operates at privileged levels, interacts directly with hardware, and must support numerous architectures and build configurations. The introduction of a new language affects compiler toolchains, maintainers' expertise, debugging practices, APIs, and long-term maintenance obligations.

This is why Rust's entry into Linux is important: the debate is not simply about syntax or programmer productivity. It concerns whether a language designed to prevent important categories of memory misuse can earn a place in an environment where performance, interoperability, and backward compatibility are essential.

## 4.3. Linus Torvalds: pragmatic acceptance rather than conversion

Linus Torvalds created Linux and remains its principal maintainer. His involvement in the Rust discussion has therefore carried practical weight.

Initial Rust support was merged into mainline Linux **6.1 in 2022**. The kernel's documentation describes that integration as a way to determine whether Rust was suitable for kernel development and whether its advantages justified the technical and organizational trade-offs [1].

The first integration did not mean Linux was being rewritten in Rust. It established infrastructure that would let developers experiment with Rust components alongside the existing C code, develop abstractions, and evaluate whether useful drivers and other kernel functionality could be maintained over time.

Torvalds accepted this gradual path. That is more meaningful than a sweeping claim that he has endorsed Rust as the only correct language. The Linux project evaluates working code, reviewability, maintainer responsibility, and compatibility—not language loyalty.

There have also been real objections within the kernel community: friction at language boundaries, unstable compiler requirements, the cost of unfamiliar abstractions, and additional obligations for long-term maintainers. Those objections are engineering constraints to address, not evidence that memory safety is unimportant.

### From experiment to established direction

A significant milestone came at the **2025 Linux Kernel Maintainers Summit**. The consensus reported afterward was that Rust should no longer be treated merely as an experiment; the Rust project reported that the `experimental` designation would be removed [2]. LWN described the consensus as Rust becoming an enduring part of kernel development [3].

This was not a declaration that all kernel functionality would be rewritten or that every supported platform had complete Rust coverage. The Rust project's own account continued to identify toolchain stabilization and the remaining platform-support gaps as areas requiring work [2].

The important lesson for RustCloud is therefore **adoption through evidence**: choose a well-defined component, measure its behavior, review its integration boundaries, and extend its role when it proves dependable.

## 4.4. What Rust brings to low-level code

C gives experienced programmers extensive control over memory and hardware, but that control comes with responsibility for preventing serious mistakes. Incorrect pointer handling, buffer access, object lifetimes, or concurrent mutations can cause memory corruption and security vulnerabilities.

Rust attempts to prevent many of these defects through ownership, borrowing, lifetimes, and type checking. In safe Rust, many invalid memory-access patterns do not compile. That changes *when* important classes of problems are found: during development rather than only after testing or deployment.

This is a valuable property in infrastructure exposed to untrusted input. It is not a guarantee of correct software. Rust programs can still contain authorization failures, business-logic defects, denial-of-service weaknesses, unsafe-code bugs, and vulnerabilities in external dependencies. Kernel Rust must also interact with lower-level code and hardware interfaces where `unsafe` may be necessary.

The trade-off is not simply **fast C versus slow Rust**. Both can produce efficient native code. Which performs better in a real workload depends on algorithms, memory layout, compiler optimizations, libraries, and engineering skill. Meaningful performance claims require benchmarks under comparable conditions.

## 4.5. Elon Musk: praise for Rust, continued preference for C at the metal

Elon Musk provides an interesting contrast. In a public discussion on **10 November 2026**, he described Rust as a good language, while arguing that C is the choice for optimal performance on bare metal [4]. The original post is linked in the references; accessible public mirrors preserve the wording, but this chapter does not treat the remark as an independently demonstrated benchmark.

That statement is neither a rejection of Rust nor an endorsement of Rust-first infrastructure. It reflects a preference for explicit low-level control in certain kinds of systems work.

The context is relevant. Modern AI systems depend on many layers: training frameworks, model compilers, GPU kernels, communication infrastructure, inference servers, networking, data processing, and user-facing applications. Some layers benefit from specialized, low-level techniques; others benefit from safer interfaces, predictable concurrency, and service maintainability.

A claim about C for a bare-metal performance-critical component does not settle the language choice for an entire product. Nor would a successful Rust service prove that Rust should replace every C kernel, driver, or numerical library.

For RustCloud, this distinction is essential. The appliance uses AMD hardware and Linux, and GPU inference may rely on vendor libraries or kernels implemented outside Rust. Our architectural choice is to make the *software we own* Rust-first while using mature lower-level components when appropriate.

### Performance needs proof, not slogans

When developers cite a high-profile entrepreneur's language preference, they risk replacing measurements with authority. RustCloud should instead demand answers to specific questions:

- Is a component latency-sensitive or throughput-sensitive?
- What is the actual memory and CPU budget?
- Which code paths dominate execution time?
- Can a safer implementation meet the required performance target?
- What does the alternative cost in testing, deployment, incident response, and long-term maintenance?

A small performance advantage in one routine may not justify a large increase in operational risk across thousands of installed appliances. Conversely, an exceptionally constrained hardware path may justify specialized code that would be inappropriate elsewhere.

## 4.6. Two different forms of leadership

The contrast between Torvalds and Musk is instructive.

**Torvalds's example is institutional:** mature projects can introduce Rust incrementally, allowing evidence, integration practices, and maintainers' experience to determine its role.

**Musk's example is performance-oriented:** low-level control remains important in some domains, and Rust must establish its value against real implementation constraints rather than reputation alone.

RustCloud can learn from both. We should be ambitious about memory safety and uncompromising about measurement. A Rust implementation is not automatically better because it is Rust; a C implementation is not automatically faster because it is C.

## 4.7. Why this matters to RustCloud

RustCloud proposes a local-first business appliance running virtualized services, storage, identity, network management, private AI, and an ecosystem of integrated applications. The product is intended to be deployed and updated repeatedly across customer premises. Its primary engineering challenge is not simply delivering features: it is **keeping a growing fleet secure and maintainable over time**.

A coherent Rust-first stack can help reduce accidental complexity in software owned and maintained by Infochain N.V. The intended foundations include:

| RustCloud component | Rust-first approach | Engineering boundary |
| --- | --- | --- |
| VM lifecycle | Rust controller, Cloud Hypervisor | Linux KVM remains part of the host |
| Host networking | Rust management services | Linux nftables, routing, and WireGuard |
| Application backend | Axum and Tokio | External services and dependencies require review |
| User interface | Dioxus | Browser and OS runtimes remain external |
| Object and data services | RustFS, Turso integrations | Compatibility, consistency, and durability must be tested |
| AI application layer | Rust orchestration and validated inference options | GPU runtimes and model dependencies may include non-Rust code |
| Improvement Marketplace | Rust-based workflow and policy services | Human review and independent testing remain essential |

These technologies are architectural candidates or planned components, not a claim that the whole platform has been integrated and production-validated.

The policy is to **prefer Rust for new RustCloud-owned production services**. Existing open-source applications may remain in other languages behind controlled interfaces when a rewrite would be wasteful or riskier. The test is whether the integration can be secured, maintained, licensed, updated, and recovered reliably.

## 4.8. The Improvement Marketplace changes the equation

RustCloud's long-term differentiator is intended to be its Improvement Marketplace: a way for businesses to propose enhancements, developers to implement them with AI assistance, and independent parties to test them before release.

This makes language choice unusually consequential. An ecosystem that generates code faster than it can verify it will eventually accumulate defects, regressions, and unsupported forks.

Rust's compiler can act as a first line of automated feedback for contributors and AI coding tools. It can reject many ownership, type, and concurrency mistakes before a proposed improvement even reaches code review. This strengthens the development process, but does not replace tests or prove that a feature meets customer requirements.

The marketplace should apply a consistent release gate:

1. A clear functional specification and objective acceptance criteria.
2. A documented component boundary and compatible open-source license.
3. AI-assisted implementation where useful, with accountable maintainers.
4. Successful compilation, unit tests, and regression tests.
5. Security, dependency, and license review.
6. Independent user acceptance testing with synthetic or authorized data.
7. A signed release, compatibility record, and tested rollback path.

Rewards for independent testers should compensate documented testing work and useful defect discovery, not favorable endorsements. Improvements should ideally be contributed upstream when the originating open-source project can accept them; long-lived forks should be an explicit maintenance decision.

This approach connects Rust's technical history to RustCloud's economic ambition: **make it easier for a large community to improve software without making the overall product harder to operate**.

## 4.9. The limits of endorsements

Neither Linus Torvalds nor Elon Musk has endorsed RustCloud. Their names are used here to examine public decisions and statements relevant to language selection. Their comments should not be presented as an implied endorsement of this platform, Infochain N.V., or its commercial plans.

More broadly, a language's credibility does not depend on celebrity support. It depends on sustained tooling, contributors, security work, maintainable libraries, documented interfaces, effective governance, and demonstrably successful deployments.

Rust's progress in the Linux kernel is important partly because it has subjected the language to difficult, public, long-term engineering scrutiny. The disagreement and compromises involved are part of the evidence—not an embarrassment to hide.

## 4.10. Conclusion: choose principles over personalities

RustCloud is Rust-first because of the engineering properties it seeks: fewer preventable memory-safety failures, strong type checking, native execution, manageable concurrency, reproducible deployments, and a consistent foundation for community contributions.

Torvalds's experience with Rust in Linux encourages incremental integration and respect for mature systems. Musk's performance-centered position reminds us to benchmark rather than assume that one language wins every workload.

The RustCloud philosophy combines those lessons:

> **Adopt Rust where it improves the safety and maintainability of the product; preserve proven components where replacement brings no measurable value; and judge every architectural decision by evidence.**

The next chapter examines how this philosophy becomes more important when AI systems begin writing substantial amounts of production code.

---

## References and further reading

1. Linux Kernel Documentation, **Rust** (support introduced in Linux 6.1): https://www.kernel.org/doc/html/latest/rust/index.html. For the historical 6.7-era description of experimental support, see https://www.kernel.org/doc/html/v6.7/rust/index.html; do not treat its then-current maturity assessment as a December 2026 status report.
2. Inside Rust Blog, **Program management update — End of 2025** (19 December 2025): https://blog.rust-lang.org/inside-rust/2025/12/19/program-management-update--end-of-2025/
3. LWN.net, **The (successful) end of the kernel Rust experiment** (10 December 2025): https://lwn.net/Articles/1049831/
4. Elon Musk, **X post discussing Rust and C** (10 November 2026): https://x.com/elonmusk/status/2120220004578963572 — publicly mirrored at https://teapaw.org/elonmusk/status/2120220004578963572
5. Linux Kernel Mailing List, **rust: conclude the Rust experiment** (December 2025): https://lkml.iu.edu/hypermail/linux/kernel/2512.1/06411.html
6. Rust for Linux project: https://rust-for-linux.com/

---

*Original RustCloud book material © 2026 Infochain N.V. and respective contributors. Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The RustCloud name and any logos may be subject to separate trademark rights. Third-party quotations and linked source materials retain their respective rights.*

