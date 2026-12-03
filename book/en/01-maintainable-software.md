# Maintainable Software: Improving Faster Than We Break

*RustCloud — The Open Business Cloud*

> **The fundamental rule of maintainable software is simple: we must introduce fewer defects than we can resolve, while making future changes safer and less expensive.**

This is a guiding principle for RustCloud, not a verified verbatim quotation from Ivar Jacobson. Jacobson's contributions to use cases, iterative development, and disciplined software engineering are relevant influences, but the formulation here is our own.

## 1. Software is never finished

Business software is not a building that is completed and then left untouched. Regulations change, security vulnerabilities are discovered, suppliers revise their interfaces, users request new workflows, and the technology underneath the product continues to evolve.

A successful software platform therefore has two jobs at the same time:

1. Deliver useful new capabilities.
2. Preserve and improve the reliability of everything it already does.

The second job is frequently underestimated. Adding features creates visible progress; preventing regressions is less visible, even though it is essential to customer trust.

RustCloud is intended to absorb and extend existing open-source applications. That makes maintainability particularly important. Integrating a new application can introduce failures not only in the application itself but also in authentication, permissions, files, backups, networking, data migrations, and other integrated services.

**An improvement that makes the overall platform less dependable is not necessarily an improvement.**

## 2. The defect balance

Imagine a development team resolving ten defects each week while newly released changes introduce fifteen. Even if the team appears productive, the unresolved defect backlog will grow.

The simplified relationship is:

\[
B_{t+1} = B_t + I_t - R_t
\]

Where:

- **B** is the known unresolved defect backlog.
- **I** is the number of newly introduced defects that are discovered during the period.
- **R** is the number of defects resolved during the period.

If **I > R** over time, the known backlog grows. If **I < R**, the known backlog can shrink.

This model is deliberately simple. It is not a complete measure of software quality: serious defects matter more than cosmetic ones, many newly introduced defects remain undiscovered, and changes in testing intensity can increase the number of reported defects even when quality is improving.

For this reason, RustCloud should measure the defect balance alongside severity, escaped defects, time to resolution, and the amount of risky change being delivered.

### Example

| Weekly activity | Team A | Team B |
|---|---:|---:|
| New defects discovered in recently changed code | 15 | 5 |
| Defects resolved | 10 | 10 |
| Net change in known backlog | +5 | -5 |
| Long-term tendency | Backlog grows | Backlog shrinks |

Team B is building a more sustainable system *if the severity, detection practices, and scope of work are comparable*. Simply reporting fewer bugs is not evidence that fewer bugs exist.

## 3. Maintenance is a design property

Maintainability cannot be added at the end of a project through more documentation or by hiring more people. It comes from architectural choices and engineering habits.

For RustCloud, maintainable software should have:

- **Clear module boundaries:** a change in one application should not unexpectedly alter another.
- **Explicit contracts:** APIs, schemas, permissions, and compatibility requirements should be versioned. A RustCloud **Interface Contract** (Chapter 09) records the meaning, owner, authorization requirements, failure behavior and evolution policy of a service boundary. For Business Building Blocks, compatibility must preserve business meaning and authorization—not merely matching API shapes; ordinary libraries and adapters do not automatically qualify as business blocks.
- **Reproducible environments:** the same application can be built and tested from source in an isolated environment.
- **Automated tests:** expected behavior is expressed as executable evidence.
- **Controlled dependencies:** third-party projects are tracked for vulnerabilities, license obligations, and breaking releases.
- **Observable behavior:** logs, metrics, and audit records help diagnose failures without exposing customer data.
- **Safe rollback:** a problematic release can be stopped or reverted, including careful handling of data migrations.

The goal is not to eliminate all change-related risk. The goal is to **reduce the cost and uncertainty of every future change**.

## 4. Why Rust matters—but is not enough

Rust is a sensible foundation for RustCloud because its ownership model and type system prevent many memory-safety and concurrency errors before software reaches production. It also enables native, efficient services without requiring a garbage collector.

This helps us reduce one significant category of risk. It does **not** prevent errors such as:

- Incorrect authorization and business rules.
- Miscalculated prices, VAT, or discounts.
- Data loss caused by incorrect backup or migration logic.
- Broken integration contracts and third-party API changes.
- Security mistakes in configuration, dependencies, or `unsafe` code.
- AI-generated behavior that appears plausible but is wrong.

Rust makes certain defects harder to introduce. The rest still require rigorous engineering and testing.

## 5. The RustCloud Improvement Marketplace

RustCloud's marketplace is designed to let users identify missing functionality, developers improve existing open-source software, and independent testers verify the result.

This creates a powerful opportunity—and a risk.

If the marketplace rewards the number of new features without rewarding their quality, it will rapidly accumulate incompatible plugins, unfinished forks, and unmaintained code. AI-assisted development can accelerate that failure mode.

The marketplace must therefore make **maintainability a condition of acceptance**, not an optional aspiration.

Every improvement should travel through a defined lifecycle:

1. **Proposal:** describe the user problem and its expected business value.
2. **Specification:** define functional requirements, security constraints, interfaces, and acceptance criteria.
3. **Implementation:** create the change in a reviewed branch or pull request, using Rust where appropriate.
4. **Automated verification:** run required unit, integration, and regression tests, as well as static and dependency checks.
5. **Independent acceptance testing:** have a party other than the implementer evaluate the behavior in an isolated environment.
6. **Release approval:** verify licensing, provenance, compatibility, security, and release notes.
7. **Controlled rollout:** deploy a signed artifact to selected installations, monitor it, and stop or roll back if necessary.
8. **Upstream maintenance:** contribute improvements upstream when feasible and keep any necessary fork synchronized.

The marketplace should record the evidence for each step, so that another customer can understand why a particular release deserves trust.

## 6. Prescribed testing, not voluntary testing

A community improvement cannot be accepted simply because it compiles or its developer says that it works.

### Unit tests

Unit tests verify small, isolated rules. A quotation engine, for example, must correctly calculate discounts, stock availability, rounding, and tax treatment from approved inputs. Language models may help draft tests, but developers must validate that the expected results are correct.

### Integration tests

Integration tests verify boundaries: email ingestion, identity and permissions, wholesaler APIs, accounting connectors, databases, and file storage. Test environments should use mocks, fixtures, or approved sandbox accounts rather than live customer credentials.

### Regression tests

When a bug is fixed, its failing scenario should become a permanent test. This converts past mistakes into protection against future mistakes.

### Security and compatibility tests

Changes should be checked for dependency vulnerabilities, unauthorized access, secret leakage, migration safety, and compatibility with supported RustCloud versions.

### Recovery tests

For infrastructure changes, success includes proving that data can actually be restored. A backup that uploads successfully but cannot be restored is not a functioning backup.

The prescribed test suite should scale with risk. A spelling correction does not require the same review process as a change to identity, accounting, or virtual-machine management.

## 7. AI should increase verification capacity

AI can help developers write code, generate candidate tests, explain legacy modules, identify integration points, and propose documentation. It can also help reviewers examine code changes and detect missing edge cases.

But AI-generated code should be treated as **untrusted until validated**.

The important productivity question is not simply, *“How much faster can AI generate a feature?”* It is:

> **Can AI help us deliver a verified improvement while reducing the long-term burden on maintainers?**

AI-assisted submissions should include a clear statement of what changed, the tests that were run, and the known limitations. Test-generation models should not be allowed to invent convenient expected results that make incorrect code pass.

RustCloud should reward working, maintainable results—not raw lines of code, number of commits, or number of AI prompts.

## 8. Independent user acceptance testing

Testing by the original developer is necessary but insufficient. Developers know how they intended the system to work; independent testers are more likely to discover how actual users experience it.

RustCloud should offer incentives for **independent user acceptance testing (UAT)**, including useful bug reports and clear reproduction steps. Where practical, testers should be assigned without financial dependence on the developer whose work they assess.

Testers should receive:

- A written acceptance scenario and evaluation criteria.
- An isolated, reproducible test environment.
- Synthetic or properly authorized test data.
- A simple way to report defects and attach evidence.
- A fair reward for legitimate testing effort, including negative findings.

Rewards must not depend on giving a positive verdict. Otherwise, paid testing becomes paid endorsement.

## 9. A marketplace that improves with every release

A useful marketplace needs feedback loops:

**Users** report pain points and sponsor improvements. **Developers** deliver changes and maintain them. **Testers** establish confidence. **Maintainers** approve secure releases. **Other customers** install proven improvements and contribute new feedback.

Each cycle should strengthen the next one through reusable components, standardized APIs, improved test coverage, better documentation, and more accurate compatibility data.

This is the kind of viral growth RustCloud should pursue: **a growing network of participants that increases the usefulness and reliability of shared software**.

More code alone is not network value. More **trusted, reusable improvements** are.

## 10. Measuring maintainability honestly

The marketplace dashboard should show more than downloads and feature counts.

| Measure | What it tells us | Important caution |
|---|---|---|
| New defects versus resolved defects | Whether known backlog is growing | Depends on detection intensity |
| Escaped defects | Problems first found after release | Must include severity |
| Mean time to resolution | How rapidly defects are addressed | Averages can hide severe outliers |
| Regression rate | How often old behavior breaks again | Requires stable regression tests |
| Test coverage of critical workflows | Whether important behavior is exercised | Percentage alone does not prove quality |
| Restore-test success | Whether backup and recovery actually work | Must test realistic conditions |
| Maintained dependencies | Exposure to unsupported components | Version freshness alone is not safety |
| Adoption and retention | Whether improvements are useful | Popularity is not correctness |
| Independently accepted releases | Whether third parties validated changes | Acceptance criteria must be meaningful |

A useful internal objective is to reduce **severe escaped defects per release** while maintaining a **non-growing weighted defect backlog**. That is more defensible than promising zero defects.

## 11. Integrate first, fork carefully

RustCloud can create value by combining freely available open-source components. But every fork creates an ongoing obligation to track upstream changes, security patches, and licensing rules.

We should prefer, in order:

1. Configuration or supported extension points.
2. Public APIs and separate integration services.
3. Contributions accepted by the upstream project.
4. Maintained forks where necessary.

The word *free* in open source normally refers to freedoms granted by the license; it does not mean that integration, hosting, support, or maintenance costs nothing. Licenses—including reciprocal licenses—must be reviewed before combining and distributing components.

**RustCloud's commercial value comes from orchestration, quality assurance, useful integrations, trusted updates, and sustained maintenance**, not from claiming ownership of community software.

## 12. Privacy and GDPR are part of maintainability

A system that can only be debugged by copying customer data into a developer's laptop is not well engineered for a European business environment.

RustCloud's testing and marketplace processes should provide privacy-preserving diagnostics, synthetic datasets, scoped permissions, audit trails, and explicit retention policies. Independent testers must not receive production personal data by default.

Local-first processing and encryption help protect customer information, but they do not automatically establish GDPR compliance. Legal roles, processing agreements where required, access controls, retention, incident procedures, and international transfers must be assessed for each integration.

Privacy by design should be an acceptance criterion for improvements, especially AI workflows involving customer records, accounting history, and commercial offers.

## 13. A practical release policy

For the first RustCloud MVP, each marketplace release should have a small, mandatory evidence package:

```text
improvement/
├── proposal.md           # Business problem and intended value
├── specification.md      # Behavior, security and acceptance criteria
├── LICENSES.md           # Source and license obligations
├── tests/                # Unit, integration and regression tests
├── uat-report.md         # Independent acceptance findings
├── security-review.md    # Security and privacy decisions
├── CHANGELOG.md          # What changed and why
└── release-manifest.json # Version, compatibility, artifact hashes
```

The exact file layout may evolve, but the principle should not: every accepted improvement must be understandable, testable, reproducible, and accountable.

A failed acceptance test sends the change back for correction. Passing tests permits review; it does not automatically authorize deployment.

## 14. The RustCloud quality promise

RustCloud will never be free of mistakes. No serious software organization can honestly promise that.

What we can promise is a disciplined process in which:

- Important defects are made visible rather than hidden.
- Each correction strengthens future regression protection.
- AI accelerates development **and** verification.
- Independent testers can challenge developers' assumptions.
- Every accepted integration has a responsible maintainer and a clear license.
- Security, privacy, and recovery are part of the definition of done.
- Releases remain replaceable and recoverable when something goes wrong.

This leads to our central operating principle:

> **A healthy software ecosystem does not merely develop faster. It learns faster than it accumulates defects.**

If RustCloud succeeds in applying that principle consistently, its Improvement Marketplace can become an engine of trustworthy growth rather than a source of endless technical debt.

---

*Book licensing note: This chapter is intended for inclusion in the RustCloud book, under CC BY-SA 4.0, with Infochain N.V. and credited contributors identified in the repository's license and attribution notices. The software discussed in the chapter may carry separate licenses.*
