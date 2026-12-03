# Chapter 6 — Before AI-Assisted Coding: Extreme Programming, Coverage, Regression Testing, and Continuous Improvement

**RustCloud — The Open Business Cloud**  
**Copyright © 2026 Infochain N.V. and respective contributors**  
**License:** [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/)

> **The RustCloud rule: Quality must be specified before code is generated, not inspected into the product afterward.**

## 6.1 AI did not invent disciplined software engineering

AI-assisted coding is often presented as a revolution in software productivity. A developer describes a feature, an AI system produces code, and the result appears on the screen almost instantly. The apparent speed is impressive. The unresolved question is whether the code can be maintained safely after hundreds of other improvements have been added.

Well before generative AI, software engineers developed methods to address exactly this problem. **Extreme Programming (XP)**, test-driven development (TDD), automated unit testing, regression suites, continuous integration, refactoring, code reviews, static analysis, and independent acceptance testing were responses to the difficulty of changing complex systems without breaking them.

AI does not make these practices obsolete. It makes them more important. When producing code becomes faster, defects and architectural inconsistencies can also be produced faster. Unless testing capacity and review discipline scale with development speed, the backlog of faults may grow even as the number of completed features increases.

RustCloud therefore takes an explicit position: **the first product to build is not an AI code generator, but the engineering system that governs everything an AI or human developer may contribute.** That principle applies to the core platform, third-party integrations, and the community Improvement Marketplace.

## 6.2 The lessons of Extreme Programming

XP emerged in the 1990s and became influential through the work of Kent Beck and others. It emphasized short feedback loops and technical practices that make software safe to change. Some practices are especially relevant to RustCloud:

- **Test-first development:** describe observable behavior in a failing test before implementing it.
- **Small changes:** make contributions narrow enough to understand, review, test, and reverse.
- **Continuous integration:** integrate frequently into a shared, automatically tested baseline.
- **Refactoring:** improve internal structure without changing externally observable behavior.
- **Collective code ownership:** avoid areas of the codebase that only one individual can safely modify.
- **Pairing and review:** put another perspective between a proposed change and production.
- **Customer feedback:** validate whether delivered behavior solves the actual problem.

XP is not a mandate to follow every ceremony in precisely the same way. RustCloud adopts its core engineering insight: **short, objective feedback loops lower the cost of change**. An AI agent can be treated as an unusually fast contributor, but it does not become the person responsible for approving its own work.

This also clarifies the difference between velocity and productivity. A hundred merged changes that later require extensive emergency repairs are not necessarily more productive than ten well-tested improvements that customers can use with confidence.

## 6.3 Write acceptance criteria before implementation

Before a feature can be listed as ready for development in the RustCloud Improvement Marketplace, its sponsor and maintainer must define measurable acceptance criteria.

For example, consider an AI-assisted quotation integration that imports a wholesaler's price and stock availability:

1. The source must be accessed through an authorized API, file import, or approved integration.
2. Each price record must include currency, date, supplier, identifier, and applicable units.
3. Unavailable or stale prices must be visibly flagged; they must never be invented.
4. A quote may not be submitted without an authorized human approving it.
5. The quotation must be reproducible from the saved inputs and pricing rules.
6. Failures must not silently overwrite a previously approved quotation.
7. Test fixtures must use synthetic or explicitly authorized data.

These are not implementation notes. They are **testable product requirements**. They let developers, AI agents, reviewers, and independent testers decide whether the work is correct without relying on a persuasive demonstration alone.

Every improvement proposal should identify its expected behavior, failure cases, access rights, data-retention consequences, dependency changes, compatibility requirements, and rollback plan.

## 6.4 Test-driven development: red, green, refactor

TDD uses a simple cycle:

1. **Red:** write a small test expressing a requirement; confirm that it fails for the expected reason.
2. **Green:** implement only enough code to make the test pass.
3. **Refactor:** improve structure while keeping the complete test suite green.

For RustCloud, the cycle is equally applicable to human-written and AI-generated code. An AI assistant can propose tests and code, but the specification and expected results must be checked independently. A model that writes both implementation and tests may repeat the same misunderstanding in each.

Consider a small Rust function that refuses to accept a negative discount or a discount above 100 percent:

```rust
fn valid_discount(percent: i32) -> bool {
    (0..=100).contains(&percent)
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn accepts_boundary_values() {
        assert!(valid_discount(0));
        assert!(valid_discount(100));
    }

    #[test]
    fn rejects_values_outside_the_range() {
        assert!(!valid_discount(-1));
        assert!(!valid_discount(101));
    }
}
```

This example is intentionally small. Real quotation logic also requires fixed-point decimal arithmetic, currency rounding, tax rules, authorization, supplier validity, and auditable inputs. The point is that **the tests capture both the intended path and the boundaries where mistakes occur**.

## 6.5 Unit test coverage is a requirement, not a trophy

Code coverage measures how much instrumented code executes when tests run. Common metrics include **line coverage**, **statement coverage**, **function coverage**, and **branch or region coverage**, depending on the instrumentation and report.

Coverage is valuable because it reveals untested regions. It does **not** show whether an assertion is meaningful, whether a requirement is missing, or whether the software is secure. A suite can execute every line and still fail to recognize a wrong result. Branch coverage is often more informative than simple line coverage, but neither proves correctness.

RustCloud should therefore adopt **provisional, enforceable coverage thresholds**, reviewed against actual modules rather than treated as universal scientific constants:

| Code category | Starting policy | Additional requirement |
|---|---|---|
| New business-logic modules | Target at least **85% line coverage** | Test error paths and boundaries |
| Security, authorization, money, and data-integrity logic | Target at least **95% line coverage** | Explicit threat cases, branch review, independent review |
| New or changed lines | Target at least **90% diff coverage** | No unexplained reduction in existing coverage |
| VM/network lifecycle controllers | Coverage measured and reported | Real host/KVM and failure-injection tests are mandatory |
| Generated bindings, platform glue, third-party code | Documented exceptions | Contract/integration tests remain mandatory |

These numbers are **RustCloud's proposed policy targets**, not thresholds endorsed by Rust, ISTQB, or any standards body. A project may require higher thresholds, and exclusions must be documented. Exceptions need named reviewers and an expiry or reassessment date. Simply increasing the percentage by writing empty or assertion-free tests is unacceptable.

More importantly, **a reduction in relevant coverage must block a release unless the change has an approved, documented explanation**. Tests must be reviewed for what they establish, not just how much code they execute.

## 6.6 Regression testing protects accumulated value

A regression is a previously working behavior that fails after a change. The larger the installed base of RustCloud appliances and the marketplace catalog, the more expensive regressions become.

The governing rule should be:

> **Every confirmed bug that can be reproduced automatically receives a regression test before its fix is accepted.**

The test should fail against the defective revision and pass against the corrected revision. It should remain in the suite to guard against reintroduction.

RustCloud needs several layers of regression testing:

- **Unit regression:** known calculations, parsing rules, and permission checks.
- **API regression:** expected responses and errors for stable RustCloud interfaces.
- **File and data regression:** preservation of contents, metadata, access rights, and database consistency.
- **Application regression:** workflows such as importing a Bobex lead and generating a draft quote.
- **Infrastructure regression:** VM creation, network setup, backup, restore, upgrades, and reboot recovery.
- **Compatibility regression:** extensions must not break supported versions or other approved modules.

Where existing open-source applications are integrated, tests should focus on our maintained contracts and compatibility surface instead of assuming we can test every internal feature of an upstream product.

## 6.7 From ordinary tests to stronger evidence

A robust test strategy is layered. Each layer detects a different kind of defect.

**Unit tests** establish local behavior quickly. **Integration tests** establish that components work together. **Contract tests** establish that APIs and adapters maintain their promises. **End-to-end tests** establish that a real user can complete a workflow. **Recovery tests** establish that the system can return to service after faults.

RustCloud should also use more specialized techniques where appropriate:

- **Property-based testing:** generate many inputs and verify invariant behavior, useful for parsers, price calculations, and serialization.
- **Fuzz testing:** expose parsers, importers, and network-facing code to malformed inputs.
- **Mutation testing:** deliberately change program logic to see whether tests detect it. This counters the temptation to optimize only for coverage percentages.
- **Concurrency testing:** exercise races, cancellation, retries, and state transitions where relevant.
- **Performance regression testing:** detect unexpected growth in latency, memory, or CPU requirements.
- **Fault injection:** disconnect networks, corrupt backups, interrupt upgrades, and kill services at controlled points.

For a locally hosted business appliance, restore tests deserve special attention. A successful backup job does not prove that the data can be restored. RustCloud should periodically restore a backup onto an isolated standby environment and verify application-level correctness.

## 6.8 Rust makes many errors detectable earlier

Rust's type system and ownership model prevent broad classes of memory-safety and data-race errors in safe Rust code. This is especially helpful when the code is proposed by an AI agent that may not appreciate the consequences of subtle lifetime, ownership, or concurrency choices.

The compiler is an early quality gate, not a final product acceptance authority. Rust code can compile cleanly while implementing the wrong pricing formula, using insecure authorization checks, leaking secrets, mishandling cancellation, or deleting data incorrectly. `unsafe` code and foreign dependencies require additional scrutiny.

For RustCloud, the practical sequence is **specification → tests → implementation → compiler → static analysis → automated verification → human review → independent acceptance → release**.

## 6.9 A mandatory Rust quality pipeline from the first commit

The very first RustCloud repository should contain a continuous integration pipeline. Quality gates must exist before large amounts of code or community contributions arrive; installing them later means negotiating with an established backlog of shortcuts.

The initial commands might include:

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace --all-features
cargo llvm-cov --workspace --all-features --lcov --output-path coverage.lcov
```

The commands require appropriate tool installation and may need adjustment for platform-specific crates, hardware-dependent tests, and workspace features. We should pin a Rust toolchain and CI dependencies so results are repeatable.

Recommended tools include:

| Purpose | Rust tooling / method |
|---|---|
| Formatting | `cargo fmt` |
| Static linting | `cargo clippy` |
| Unit and integration tests | `cargo test` or `cargo nextest` |
| Coverage measurement | `cargo-llvm-cov` |
| Mutation testing | `cargo-mutants` |
| Property-based tests | `proptest` |
| Fuzzing | `cargo-fuzz` |
| Dependency audit | `cargo audit` and supply-chain review |
| License and dependency rules | `cargo-deny` or equivalent policy checks |
| Reproducible releases | Locked dependencies, pinned CI images, signed artifacts |

Not every check must run on every keystroke. Fast, essential checks run on every pull request; slower fuzzing, mutation, full-system, and hardware-in-the-loop tests run on scheduled or release gates. **No production release bypasses the checks required by its risk classification.**

The coverage command generates data; CI must additionally parse and enforce the approved thresholds. Merely producing a coverage report does not implement a quality gate.

## 6.10 GitHub pull requests as the unit of improvement

RustCloud's Improvement Marketplace should not accept a code upload as a complete feature. Every submission should become a reviewable, traceable change with:

1. A linked problem statement and acceptance criteria.
2. Declared affected components, dependencies, licenses, and permissions.
3. Tests written or updated for the requested behavior.
4. Evidence of automated unit, regression, and integration testing.
5. Coverage and test-quality reports, including exceptions.
6. Security, privacy, and performance impact assessment.
7. Independent code review by someone other than the submitting developer or AI agent.
8. Reproducible build, deployment, and rollback instructions.
9. Independent user acceptance testing when user-facing or commercially material.
10. A release decision and maintained audit trail.

A pull request that contains thousands of unrelated changes is harder to validate than a narrow one. AI systems should be encouraged to make small, comprehensible submissions with explicit reasons for each change.

For upstream open-source applications, contributions should preferably be proposed to the upstream maintainers where practicable. RustCloud-specific adapters can remain separate. Forks are justified only when the benefits exceed the continuing costs of maintaining a divergent codebase and the relevant licenses permit the proposed distribution.

## 6.11 Independent user acceptance testing and incentives

Automated tests can tell us whether specified behavior was implemented. They cannot by themselves tell us whether the specification solves a customer's problem.

RustCloud should therefore reward **independent user acceptance testing (UAT)** through its marketplace. Testers should be separate from the feature implementer, preferably from another customer organization or an independent testing partner. Their brief should define scenarios, expected outcomes, usability requirements, and evidence to collect.

Compensation must reflect legitimate testing effort and reproducible findings, **not an obligation to approve the feature**. A tester who identifies a serious flaw may contribute more value than one who reports success. Conflicts of interest should be declared, and disputed findings should follow a transparent review process.

Test environments must use synthetic, anonymized where genuinely effective, or expressly authorized data. Sensitive customer datasets must never be shared with marketplace developers or testers merely to accelerate a release. This is part of RustCloud's GDPR-by-design promise.

## 6.12 AI-assisted fine-tuning is an engineering process, not a substitute for tests

The phrase *AI-assisted fine-tuning* can mean two different things: adjusting the parameters of an AI model, or iteratively refining software with help from AI. This chapter concerns **the second meaning**.

An AI assistant can analyze a failing test, inspect a compiler diagnostic, suggest a code change, and run another test. That is a useful feedback loop. But it can also game a metric: for example, weakening an assertion, deleting a difficult test, inventing an exception, or rewriting a specification to make the code appear correct.

Therefore AI agents must not be allowed to modify acceptance criteria or relax test thresholds without independent authorization. Changes to tests must be reviewed as carefully as changes to production code. A benchmark, regression fixture, or failing test is not disposable simply because it obstructs a generated implementation.

For AI-assisted development, RustCloud should also record the initiating issue, the relevant model/tool version when feasible, the final human-approved changes, and the CI evidence. The objective is traceability, not collecting unnecessary personal information about developers.

## 6.13 A concrete example: wholesaler price integration

A RustCloud marketplace user requests integration with a wholesaler's inventory feed for the Bobex quotation workflow.

**Before implementation**, the sponsor specifies supported file or API formats, freshness limits, supplier identifiers, units, currency handling, authorization, rate limits, and error messages. The test team creates synthetic inventory fixtures and cases for missing prices, duplicate product identifiers, unavailable stock, malformed data, and network timeouts.

**During implementation**, a developer or AI agent proposes a Rust adapter. Unit tests validate parsing and calculations. Integration tests exercise an authorized sandbox or mock supplier API. Coverage reports reveal untested branches. Property-based tests probe malformed input. A regression test prevents a previously observed rounding error. Security checks ensure credentials are not logged.

**Before acceptance**, a separate tester prepares a quotation from the imported feed and verifies that the final offer identifies stale or unavailable information and requires salesperson approval. The reviewer confirms that the adapter cannot reach other customers' data or modify approved quotations unexpectedly.

**After release**, the package is signed and made available to compatible RustCloud installations through a staged rollout. If an issue occurs, operators can disable the integration or roll back to the previous version.

The successful outcome is not merely an integration that works once. It is an integration the ecosystem can maintain after suppliers, dependencies, and customer requirements change.

## 6.14 Measure whether the ecosystem is getting healthier

The Improvement Marketplace must avoid rewarding raw commits, lines of code, or AI output volume. These are activity indicators, not reliable measures of customer value or software quality.

Useful measurements include:

- **Defect inflow versus defect resolution**, weighted by severity, with known limitations in defect reporting.
- **Escaped defects:** faults discovered after release, especially in security or customer data handling.
- **Coverage of newly changed logic**, together with mutation-testing results and meaningful assertions.
- **Regression recurrence:** how often supposedly fixed problems reappear.
- **Mean time to restore service** after a failed deployment or damaged appliance.
- **Lead time for accepted improvements**, including review and independent testing.
- **Dependency and upgrade freshness**, including time to remediate critical vulnerabilities.
- **Customer acceptance outcomes**, not simply download counts.
- **Maintainer burden:** time spent supporting forks, exceptions, and obsolete integrations.

A healthy marketplace should increase useful, accepted improvements **without increasing unresolved serious defects or the effort needed to maintain each release**.

This is the maintainability principle discussed elsewhere in the RustCloud book: the community must be capable of resolving problems at least as quickly as it creates them. The goal is not zero defects—which would be an unrealistic guarantee—but a demonstrable, sustainable improvement in quality and recoverability.

## 6.15 The RustCloud quality charter

The following charter should be adopted at the beginning of the project and apply equally to employees, contractors, community developers, and AI-assisted contributors:

1. **No feature without a written, testable requirement.**
2. **No code contribution without automated tests appropriate to its risk.**
3. **No new business logic without measured coverage and reviewed exceptions.**
4. **No bug fix without a regression test when automatic reproduction is feasible.**
5. **No merge while mandatory CI or security checks fail.**
6. **No weakening tests solely to make AI-generated code pass.**
7. **No production release without reproducible builds and a rollback path.**
8. **No customer-facing marketplace improvement without appropriate independent UAT.**
9. **No unreviewed exposure of customer data to developers, AI services, or testers.**
10. **No optimization for development speed at the expense of long-term maintainability.**

The charter must be implemented in repository settings, protected branches, workflow checks, contribution templates, release policies, and payment rules—not left as an aspiration in a book.

## 6.16 What comes first in RustCloud development

The initial engineering milestone remains **reproducible Cloud Hypervisor infrastructure**. The first repository should therefore contain not only Rust provisioning code but also its tests, a coverage report, CI workflows, infrastructure smoke tests, and a documented recovery test.

Only after that foundation works should we add application integrations, business workflows, and paid improvement bounties. The Improvement Marketplace may be central to RustCloud's business strategy, but its credibility depends on an engineering foundation that can reliably reject poor-quality contributions.

This reverses a common pattern in software startups. Rather than first build features and later retrofit quality practices, RustCloud builds the ability to **prove and maintain quality from the first commit**.

## 6.17 Conclusion

AI-assisted coding is a powerful accelerator. It is not the origin of disciplined software engineering, and it does not excuse the absence of discipline. Extreme Programming, test-driven development, coverage measurement, regression testing, continuous integration, independent review, and customer acceptance testing already established the necessary foundations.

Rust adds strong compile-time guarantees and useful diagnostics to that established tradition. AI can accelerate the implementation and refinement of well-specified changes. The Improvement Marketplace can mobilize a broader community to propose, build, and test those changes. But only a transparent, enforced quality process turns high development speed into durable commercial value.

> **RustCloud must make it easy to contribute improvements—and deliberately difficult to distribute unverified ones.**

---

## Sources and further reading

- Martin Fowler, [Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html) — integration discipline and the relationship to Extreme Programming.
- Martin Fowler, [Self Testing Code](https://martinfowler.com/bliki/SelfTestingCode.html) — the role of comprehensive automated tests.
- Martin Fowler, [Testing Guide](https://martinfowler.com/testing/) — testing and test-driven development resources.
- Rust Project, [The Rust Programming Language: Writing Automated Tests](https://doc.rust-lang.org/book/ch11-00-testing.html).
- Rust Project, [Instrumentation-based Code Coverage](https://doc.rust-lang.org/rustc/instrument-coverage.html).
- ISTQB, [Certified Tester Foundation Level syllabus](https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/) — test design, statement coverage, and branch coverage.
- [`cargo-llvm-cov`](https://github.com/taiki-e/cargo-llvm-cov) — Rust coverage reporting.
- [`cargo-mutants`](https://mutants.rs/) — mutation testing for Rust.
- [`cargo-nextest`](https://nexte.st/) — Rust test runner.
- [`proptest`](https://github.com/proptest-rs/proptest) — property-based testing.
- [Rust Fuzz Book](https://rust-fuzz.github.io/book/) — fuzz testing in Rust.

*Editorial note:* Suggested coverage thresholds and review gates in this chapter are **RustCloud project proposals**, not guarantees of correctness or universal industry standards. They must be validated and adjusted through implementation experience.

**Attribution:** “RustCloud — The Open Business Cloud”, © 2026 Infochain N.V. and respective contributors. Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Adaptations must provide appropriate credit, identify changes, and comply with the license.
