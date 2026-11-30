# Chapter 2 — Why RustCloud Is Rust-First: No C#, No Java, No Go, No Python as Core Languages

*RustCloud — The Open Business Cloud*

**Copyright © 2026 Infochain N.V. and respective contributors.**  
**License:** [Creative Commons Attribution–ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).  
**Status:** Architectural policy and project vision. Technologies and product capabilities described as planned are not claims of completed implementation.

## 2.1 A technology decision is a maintenance decision

RustCloud is intended to run for years on customer-premises appliances. Its responsibilities range from file storage, identity and private AI to VM management, secure networking, software updates, and optional remote backup. It is also intended to be improved continuously by an open-source community, with AI-assisted contributions and independently verified releases.

The difficult part is not writing the first version. It is preserving security, predictable behavior, and the ability to improve the system after hundreds of contributions and thousands of installations.

For this reason, RustCloud makes a deliberate architectural choice: **new core services and integration layers should be written in Rust wherever practical**. C#, Java, Go, and Python are not rejected because they are inherently defective languages. They are excluded from the *preferred core implementation stack* because RustCloud is optimizing for a coherent, native, long-lived appliance platform rather than for the fastest route to an individual feature.

This policy has exceptions. Useful, well-maintained open-source applications may be integrated regardless of their implementation language, provided their licenses, security, runtime footprint, upgrade path, and isolation can be managed.

## 2.2 The three promises: safe, small, and maintainable

The choice of Rust serves three goals.

**Safety.** Rust's ownership and borrowing rules prevent many memory-safety defects in safe Rust code. Its type system also rules out data races in safe concurrent code. This is especially important where untrusted files, network traffic, user permissions, and privileged VM operations meet.

**Resource discipline.** Rust produces native binaries and does not require a tracing garbage collector for ordinary memory management. This gives architects fine-grained control over allocation and latency. It does *not* guarantee that every Rust program is faster or smaller than every application written in another language: implementation, algorithms, dependencies, and workloads still determine results.

**Maintenance.** Strong interfaces, explicit error handling, and compile-time checks help contributors detect certain mistakes before deployment. RustCloud will reinforce these benefits with mandatory unit tests, integration tests, regression tests, security reviews, and independent user acceptance testing.

> Our engineering objective is not maximum code output. It is to resolve defects and reduce risk faster than we introduce new defects and complexity.

## 2.3 Why not C# as the primary language?

C# and .NET are mature, productive technologies with excellent tooling, substantial enterprise adoption, and a capable managed runtime. For conventional line-of-business software they can be very strong choices. They are not intrinsically insecure.

Their normal execution model, however, depends on the .NET runtime and managed memory services, including garbage collection. Modern .NET also supports ahead-of-time compilation and other deployment options, so it would be inaccurate to describe every C# deployment as requiring a large just-in-time environment.

RustCloud nevertheless prefers Rust for privileged host agents, network control, VM lifecycle orchestration, secure storage adapters, and other infrastructure-critical code. A single native toolchain and a consistent ownership model are particularly attractive for locked-down Linux appliances with carefully controlled update and dependency surfaces.

This is a **platform standardization choice**, not a claim that C# cannot run securely or efficiently on Linux.

## 2.4 Why not Java as the primary language?

Java offers decades of engineering investment, broad library support, powerful observability, and a mature JVM. Its runtime and garbage collectors have become highly sophisticated. Java remains an excellent choice for many large enterprise services.

RustCloud's priority, however, is to minimize heterogeneous operational environments on a customer-owned edge appliance. The JVM introduces a distinct deployment, tuning, monitoring, and update model. This may be acceptable for an isolated application, but it is less attractive as another mandatory runtime across the host control plane, AI integration layer, and distributed management agents.

Rust also offers a closer match to low-level Linux and virtualization interfaces when writing native system components. These are engineering preferences, not evidence that Java applications necessarily consume excessive resources or perform poorly.

## 2.5 Why not Go as the primary language?

Go deserves special attention because it is already successful in infrastructure software. Its toolchain, simple concurrency model, fast builds, and operational ergonomics have made it a natural fit for many cloud-native services. Choosing Rust instead of Go is therefore a real trade-off.

Go generally uses a garbage-collected runtime. Its garbage collector is carefully engineered, and Go services can be extremely efficient; nevertheless, Rust offers explicit ownership and memory lifetimes without a mandatory tracing collector. Rust's compile-time checking of safe concurrent access can also be valuable in code that manipulates shared mutable state.

For RustCloud, the argument for Rust is strongest at the **boundary between systems programming and application programming**: the same language can implement a privileged host daemon, a Web API, a storage adapter, a WASM component, and local AI orchestration.

The cost is real: Rust has a steeper learning curve, compile times can be longer, and not every library ecosystem is equally mature. We accept those costs only where the resulting consistency, safety properties, or operational control justify them.

## 2.6 Why not Python as the primary language?

Python is central to modern data science, scripting, machine learning, and rapid experimentation. Its mature libraries make it exceptionally useful for prototyping AI applications. Rejecting Python for RustCloud's production core is therefore a deliberate trade-off, particularly because many tutorials and pretrained-model workflows assume Python.

**Our concern is the accumulated operational cost of running an unmanaged Python ecosystem across customer-premises appliances:**

- **Dynamic behavior.** Many type and interface errors are detected only when code paths execute. Python supports type annotations and static type checkers, but enforcement varies by project and dependency. RustCloud prefers stronger compile-time guarantees for new, long-lived core services.
- **Packaging and dependency management.** Python applications may involve interpreters, virtual environments, native extensions, binary wheels, and framework-specific version constraints. These can be managed well, but add another update and security-maintenance surface across a large appliance fleet.
- **Memory and CPU overhead.** CPython uses reference counting and a garbage collector, and Python-level loops often run slower than optimized native code. These are workload-dependent limitations, not universal performance claims: Python libraries can execute high-performance C, C++, Rust, or GPU kernels internally.
- **AI dependency chains.** A Python inference stack can bring large native frameworks, device drivers, custom extensions, and rapidly changing package requirements. RustCloud wants model inference to be an explicitly managed service rather than an implicit collection of notebook dependencies.
- **Maintenance discipline.** AI-generated Python scripts are easy to produce but can become difficult to audit and reproduce unless dependencies, types, permissions, tests, and data flows are controlled. This is a risk-management argument, not a suggestion that good Python engineering is impossible.

For the **production RustCloud core**, our policy is therefore: **no Python runtime or Python-based service is required to provision the host, operate VMs, enforce security policy, serve core APIs, or execute the standard private-AI workflows**. The intended implementation uses Rust services and a validated native inference backend; Candle is one candidate, to be assessed against model support and AMD ROCm compatibility on the actual hardware.

Python can still be useful in **non-production research**, model conversion, migration utilities, or a separately isolated third-party application. If a desired model or business application cannot currently run without Python, we must choose deliberately: select a compatible native alternative, put the Python component behind a secured and version-pinned boundary, or defer the feature. We should not promise unsupported model compatibility to satisfy a language policy.

The RustCloud Improvement Marketplace should not accept a Python dependency into the production core merely because it makes an AI-generated contribution easier to implement. Exceptions require a documented business case, dependency audit, reproducible tests, explicit maintenance ownership, and an exit or upgrade strategy.

## 2.7 The comparison is about fit, not a league table

| Consideration | Rust | C# / .NET | Java / JVM | Go | Python (CPython) |
|---|---|---|---|---|
| Typical application model | Native compiled executable | Managed runtime; native AOT also possible | JVM; native compilation options exist | Native compiled executable with runtime | Interpreted/bytecode runtime; often native extension libraries |
| Normal memory strategy | Ownership and borrowing, no required tracing GC | Garbage collection | Garbage collection | Garbage collection | Reference counting plus cyclic garbage collector (CPython) |
| Strong area for RustCloud | Host agents, VM control, secure integrations, native services | Business applications and enterprise integration | Enterprise services and mature application ecosystems | Cloud services and operational tooling | AI prototyping, scripts, existing data science libraries |
| Key trade-off | Steeper learning curve and compile complexity | Additional runtime/tooling model | Additional runtime/tooling model | Less compile-time ownership enforcement | Dynamic execution, environment management, interpreter overhead on Python-heavy paths |

**None of these categories determines security, speed, or total cost on its own.** We will benchmark actual candidate components and account for maintainability, dependencies, staffing, and support obligations.

## 2.8 One preferred language does not mean one monolithic program

RustCloud will be modular. The first implementation milestone is **VM infrastructure as code**, not an office suite. A local Rust management daemon will control a Cloud Hypervisor guest from versioned manifests and expose a restricted management interface. The host remains Ubuntu Server with Linux KVM and kernel networking.

The planned layers are:

1. **Appliance host:** Ubuntu Server, KVM, drivers, host firewall, and WireGuard.
2. **Rust infrastructure control plane:** VM provisioning, lifecycle, policy, health checks, and recovery tooling.
3. **RustCloud service platform:** authentication adapters, APIs, file metadata, object storage, and application integration.
4. **Business applications:** selected open-source products integrated through maintained interfaces; not necessarily rewritten.
5. **Local AI workflows:** quotation preparation, sales follow-up, and business knowledge access.
6. **Improvement Marketplace:** proposals, sponsorship, AI-assisted development, verification, release, and adoption.

A component's language is only one part of its acceptance decision. RustCloud will also require architectural compatibility, maintainability, test coverage, security review, data protection, and license compliance.

## 2.9 Where Rust ends and the operating system begins

RustCloud is **Rust-first, not Rust-only**. The Linux kernel, KVM, GPU drivers, networking stack, and various system utilities are not rewritten in Rust merely to achieve a language slogan.

Cloud Hypervisor itself is a Rust-based virtual machine monitor, but VM execution relies on host capabilities including KVM. Likewise, a Rust firewall controller can configure nftables while the Linux kernel processes packets. The preferred WireGuard setup can use the kernel implementation managed through Rust code.

This distinction is important for credibility: the measure of success is a secure and reproducible system, not an arbitrary percentage of Rust source lines.

## 2.10 Absorbing open source without inheriting unnecessary risk

RustCloud's business strategy relies on discovering free and open-source applications, integrating them, and improving them through its marketplace. **Free to obtain is not free to maintain.** Every adopted application brings a license, dependency tree, release cycle, security advisories, data model, and potential migration cost.

Our adoption preference is therefore:

1. **Integrate through a stable API** when possible.
2. **Contribute fixes upstream** so maintenance can remain shared.
3. **Build an adapter or plugin** when a required workflow is missing.
4. **Fork only with a documented reason**, an identified maintainer, and a sustainable update strategy.
5. **Rewrite in Rust only when the expected benefit outweighs compatibility and maintenance costs.**

GPL-licensed software can be integrated, but its obligations must be respected. The RustCloud book's CC BY-SA 4.0 license does not govern executable software. Neither open-source licensing nor an API boundary should be treated as an automatic permission to make derivative code proprietary; such questions require component-specific review.

## 2.11 AI increases the need for disciplined engineering

AI can shorten the time between identifying a missing feature and producing a plausible implementation. It cannot prove that the implementation is correct, secure, legally distributable, or usable by customers. If AI accelerates code creation while the verification process stays unchanged, defects may accumulate faster.

RustCloud's Improvement Marketplace therefore requires a **prescribed definition of done** for every accepted contribution:

- An issue, user story, and explicit acceptance criteria.
- Reproducible development environment and versioned dependencies.
- Unit tests for local behavior and edge cases.
- Integration tests against the intended platform interfaces.
- Regression tests for previously supported workflows.
- Security scanning, dependency checks, and human code review.
- Review of licensing, data flows, and GDPR-relevant processing changes.
- Independent user acceptance testing, using synthetic or properly authorized data.
- Signed release artifacts, compatibility metadata, staged rollout, and rollback procedures.

Independent testers may receive incentives for substantive, reproducible findings. Payment must never depend on giving a favorable verdict.

## 2.12 Maintainability must be measured

For RustCloud, maintainability is not a vague aspiration. The marketplace should make maintenance visible through a small number of indicators:

- Open defects by severity and age.
- New defects introduced versus verified defects resolved.
- Regression-test failures and time to repair them.
- Security vulnerabilities and remediation time.
- Time needed to adopt a new upstream version.
- Customer acceptance, rollback frequency, and production incident rates.
- Number of maintainers capable of reviewing each critical component.

A period in which resolved defects outnumber newly introduced defects is encouraging, but a healthy project must also reduce their **severity**, prevent recurrence, and avoid hiding issues by weakening testing or underreporting. Counting tickets alone is not enough.

## 2.13 A controlled exception policy

An absolute prohibition on C#, Java, Go, or Python would conflict with RustCloud's mission of making existing open-source software more useful. A useful application should not be rejected solely because its authors chose another language.

We therefore distinguish between **new RustCloud-owned core infrastructure** and **integrated third-party applications**.

A non-Rust component may be accepted if:

- It provides clear business value or avoids disproportionate redevelopment work.
- Its license permits our distribution and commercial model.
- It can run with appropriately limited privileges and isolated data access.
- It exposes maintainable integration interfaces.
- Its runtime, updates, vulnerabilities, and backups can be managed reliably.
- The security and operational review documents why its inclusion is justified.

Exceptions must be reviewed, not silently accumulated. An application is not automatically safer because it is written in Rust, and it is not automatically unsafe because it is written in another language.

## 2.14 Why this matters commercially

RustCloud is not planning to sell a programming language. It plans to rent customer-premises appliances, provide server and user-account support, and offer business AI modules. Optional remote backups and standby recovery should be inexpensive and should not require a fully running duplicate system for every customer.

A consistent, testable infrastructure stack can lower the cost of operating many appliances remotely. That operating discipline matters more to the business model than benchmark victories in isolated code samples.

The Improvement Marketplace then extends the principle to the product ecosystem: one well-tested improvement can be reused by many customers, reducing repeated bespoke work. RustCloud's company remains responsible for product curation, compatibility, releases, and supported deployments, while respecting the licenses and rights of upstream authors and contributors.

## 2.15 The RustCloud rule

**Rust is our preferred language for new core infrastructure, controllers, integration services, and AI orchestration. C#, Java, Go, and Python are excluded from the standard RustCloud-owned production core, with documented exceptions for isolated third-party applications and specialized tools.**

**Open source is our preferred source of reusable business functionality, regardless of original language, provided it passes technical, legal, privacy, and maintenance review.**

**AI may accelerate contributions, but only independently tested and approved improvements reach customers.**

The purpose of this policy is not to win an argument about languages. It is to build a platform that can keep improving without becoming more fragile with every release.

> **RustCloud is successful when adding a useful feature becomes easier over time, while the security, maintainability, and reliability of the entire system continue to improve.**

---

## References and further reading

- The Rust Programming Language, *Ownership*: https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html
- The Rust Programming Language, *Fearless Concurrency*: https://doc.rust-lang.org/book/ch16-00-concurrency.html
- Microsoft Learn, *.NET garbage collection*: https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/
- Oracle, *Java Virtual Machine Guide*: https://docs.oracle.com/en/java/javase/26/vm/index.html
- Go documentation, *A Guide to the Go Garbage Collector*: https://go.dev/doc/gc-guide
- Python documentation, *Typing*: https://docs.python.org/3/library/typing.html
- Python documentation, *Garbage Collector interface*: https://docs.python.org/3/library/gc.html
- Python Packaging User Guide: https://packaging.python.org/
- Cloud Hypervisor: https://github.com/cloud-hypervisor/cloud-hypervisor
- GNU GPLv3: https://www.gnu.org/licenses/gpl-3.0.html
- CC BY-SA 4.0: https://creativecommons.org/licenses/by-sa/4.0/

*This chapter describes the design intent of RustCloud. Production properties must be demonstrated through implementation, independent assessment, and repeatable testing.*
