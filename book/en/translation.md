# Translating the RustCloud Book — Governance and Workflow

> **Status:** Translation policy for the RustCloud Book.  
> **Canonical source:** `book/en/` on the `main` branch of the RustCloud Book repository.  
> **Target languages:** Dutch (Belgium, `nl-BE`) and French (Belgium, `fr-BE`).

## 1. Purpose and governing principle

The RustCloud Book explains one architecture and one business model in multiple languages. Its English edition is the **single source of truth**. Dutch and French editions are faithful representations of that content, not independent places to introduce new product behavior, architectural decisions, licensing rules, or business claims.

**Approved workflow:** approved English source in GitHub → ChatGPT-assisted translation → technical and language review → locally reviewed Markdown → Git commit and, preferably, a reviewed pull request.

No third-party localization or translation-management service is required. GitHub provides revision history, comparison, review, issues, and optional automation. Translation may be performed with ChatGPT, but the approved text remains the responsibility of human reviewers.

### Mandatory rule T-001 — Canonical meaning

> The English edition defines RustCloud business meaning, architecture, domain contracts, and normative requirements. Translations must preserve that meaning exactly. When the English source is unclear or inconsistent, propose a correction to English first; do not silently repair it only in Dutch or French.

## 2. Scope and repository layout

Maintain corresponding files and chapter numbers:

```text
RustCloud-book/
├── book/
│   ├── en/                             # Canonical English edition
│   │   ├── 00-00-Contents.md           # Canonical navigation index
│   │   ├── 09-Architecture-layers.md
│   │   ├── translation.md              # Canonical editorial translation policy
│   │   ├── 25-tender-preparation.md
│   │   ├── ...
│   │   └── images/
│   ├── nl/                             # Dutch translation, same chapter filenames
│   └── fr/                             # French translation, same chapter filenames
└── .github/                            # Optional checks and review configuration
```

- Preserve the exact **chapter filenames, chapter identifiers, sequence, and appendix identifiers** across all languages. For example, `26-BOBEX-specialization-of-tender-preparation.md` stays identical under `en`, `nl`, and `fr`.
- `book/en/00-00-Contents.md` is the canonical table of contents. Each translated edition has its own `00-00-Contents.md` with translated titles and correctly resolved links. **Do not create a competing index** or automatically change the English index to add translations.
- Preserve the organizational intent of all sections: architecture, business applications, commercial strategies, appendices, and disclaimers.
- A translated directory must not be presented as complete until its links, tables, images, and contents have been validated.

## 3. Domain-Driven Design and Ubiquitous Language

RustCloud adopts DDD's **Ubiquitous Language** within each explicitly identified **Bounded Context**. Business terms must remain recognizable and semantically consistent through the Business, Application, and Infrastructure Layers **for that context** and across translated explanations. The same English word may refer to different concepts in different contexts; translators must follow the relevant context-specific definitions and mappings rather than inventing a global model.

### Mandatory rule T-002 — Same domain, same contracts

A translation must **not** translate or change machine-readable identifiers, including:

- Rust types, methods, functions, modules, traits, and crate names;
- DDD aggregate identifiers, published command identifiers, and domain-event types (for example `TenderOpportunityDiscovered`, `ApproveInvoice`, `PersonalDataErased`);
- NATS subjects, JetStream stream names, event schema keys and values whose precise spelling is contractual;
- API endpoints, JSON keys, OAuth/OIDC scopes, policy identifiers, environment variables, file paths, and executable commands;
- code blocks, configuration files, test assertions, and CLI examples unless a specific example is clearly marked as translatable output.

Explain these constructs in the target language, but do not rename the constructs themselves. In prose, an equivalent local term may be used, with the original English term on first mention where helpful.

### Mandatory rule T-003 — Bounded-context terminology

A term must remain consistent **within** its bounded context. Different contexts may legitimately use different concepts or meanings; their translations must preserve those distinctions, rather than flattening them into one vague term. Changes to approved terminology require a glossary update and a targeted review of affected chapters.

### Translation equivalents for canonical terminology

`book/en/terminology.yml` is the canonical machine-readable terminology register for RustCloud concepts, definitions and statuses. The following table provides initial Dutch and French editorial translation equivalents; it does not replace the register or establish a single global Ubiquitous Language across Bounded Contexts. Review the equivalents in their relevant contexts before publication.

| English | Dutch (Belgium) | French (Belgium) |
| --- | --- | --- |
| Business Building Block | bedrijfsbouwsteen | bloc fonctionnel métier |
| bounded context | afgebakende context | contexte délimité |
| Ubiquitous Language | alomtegenwoordige taal | langage omniprésent |
| domain event | domeingebeurtenis | événement de domaine |
| business event | bedrijfsgebeurtenis | événement métier |
| command | opdracht (command) | commande métier |
| anti-corruption layer | anticorruptielaag | couche anticorruption |
| tender preparation | offertevoorbereiding | préparation des offres |
| marketplace | marktplaats / marketplace | place de marché |
| appliance rental | verhuur van de appliance | location de l'appliance |
| improvement marketplace | marketplace voor verbeteringen | place de marché des améliorations |
| local-first | local-first / lokaal als uitgangspunt | local-first / priorité au local |
| remote backup | externe back-up | sauvegarde distante |
| standby machine | reservemachine | machine de secours |
| user acceptance testing (UAT) | gebruikersacceptatietests (UAT) | tests d'acceptation utilisateur (UAT) |
| right to erasure | recht op gegevenswissing | droit à l'effacement |
| GDPR | AVG / GDPR (context-dependent) | RGPD |
| self-supporting growth | zelfdragende groei | croissance autofinancée |

These are **editorial starting choices**, not new normative definitions. Review them for each bounded context and document any agreed change. Preserve proper names such as RustCloud, Infochain, Ubuntu, Cloud Hypervisor, RustFS, ThreeFold, NATS, JetStream, OIDC, Macro, ibisOffice, BOBEX, and license identifiers. When a brand's official capitalization differs from old English prose, flag the inconsistency for correction in the English master instead of improvising per language.

## 4. Faithful Markdown translation

### Mandatory rule T-004 — Structural fidelity

Preserve:

1. All headings and their hierarchy, including chapter and section numbers.
2. Every paragraph, list item, checklist, callout, table row, footnote, disclaimer, and citation.
3. The semantics of tables, figures, captions, and illustrative examples.
4. Markdown syntax, code fences and language labels, inline code, formulas, and special characters.
5. External references, citation targets, source attributions, and legal notices.
6. The distinction between confirmed implementation, proposed architecture, assumptions, and future roadmap.

Translate natural-language text, including headings, table labels, captions, and image alt text. Leave code and contractual identifiers unchanged. If a link contains a human-facing descriptive label, translate the label but preserve the appropriate destination.

### Links and images

**Links must work, not merely look unchanged.** Relative links often require adjusting the destination to the equivalent translated location. Never change a valid working link merely for stylistic consistency.

- Links to other translated chapters should point to the matching chapter in the same language when that translation exists.
- When the target chapter is not yet available, link clearly to the English source or mark the translation as incomplete; do not invent a file.
- Existing image assets may be reused when the reuse rights permit it. An image path such as `images/31/...png` resolves relative to the language directory, so either provide the image in that directory or deliberately use a valid relative path to the common English asset, e.g. `../en/images/31/...png`.
- Do not silently duplicate, rename, regenerate, or modify diagrams. Diagrams containing English text may need a separately reviewed localized image; until then identify them as English-language diagrams.
- Include meaningful translated alt text and verify GitHub's rendered output, including image size and text wrapping.

### Mandatory rule T-005 — No invented facts

Do not add figures, dates, prices, guarantees, legal interpretations, certifications, features, compatibility claims, partnerships, or references absent from the source. When source content seems outdated, open an issue or propose an English correction first. Keep examples explicitly distinguishable from deployed capabilities.

## 5. GDPR, licensing, and sensitive claims

Legal and commercial chapters require particular attention:

- Preserve GDPR / AVG / RGPD terminology appropriately without implying that running locally guarantees legal compliance.
- Preserve the difference between **data control**, **security**, **compliance objectives**, and **certification**.
- Preserve AGPLv3, CC BY-SA 4.0, copyright, trademark, attribution, and third-party-license terms precisely; do not imply that architectural modularity automatically prevents copyleft obligations.
- Do not soften mandatory rules or turn qualified proposals into contractual assurances.
- Historical or sensitive examples, including marketplace examples, must retain their disclaimers and non-endorsement language.
- Flag ambiguous legal claims for subject-matter review; translation is not legal advice.

### Mandatory rule T-006 — Reviewed normative text

Any translated passage containing **must**, **shall**, **may**, **prohibited**, **required**, mandatory architecture invariants, privacy rights, or licensing obligations must be reviewed for the same level of obligation as in the English original.

## 6. Translation procedure, chapter by chapter

1. **Approve English.** Verify the current English file and record the precise Git commit SHA of the approved source.
2. **Inspect changes.** If re-translating, compare the current English text with the English revision used previously. Translate changed material while checking its surrounding context.
3. **Translate.** Provide the complete approved source to ChatGPT and request `nl-BE` or `fr-BE`; use the glossary and all rules in this policy.
4. **Flag uncertainties.** Record questions, conflicting terms, and possible errors separately from the translated manuscript.
5. **Review locally.** Review business meaning, DDD terminology, normative clauses, natural language, Markdown, code, diagrams, citations, and links.
6. **Save to the matching path.** For example, `book/en/25-tender-preparation.md` becomes `book/nl/25-tender-preparation.md` and `book/fr/25-tender-preparation.md`.
7. **Record provenance.** In the translation PR description or a translation manifest, record English source path, source commit SHA, language, reviewer, review date, and status. Avoid adding visible technical metadata that disrupts chapter readability.
8. **Validate.** Check completeness and rendering before accepting the translation.
9. **Commit deliberately.** Inspect the Git diff, stage only intended files, commit locally, and open a PR or push through the agreed repository workflow.
10. **Reconcile later English changes.** Mark affected translations as needing review until they are aligned to the new source revision.

**Never overwrite a reviewed translation with a fresh AI translation without comparing the existing editorial decisions.** Never use force-push or destructive reset as part of the ordinary translation procedure.

## 7. Copyable ChatGPT translation prompt

> Translate the following **approved RustCloud Book chapter** from English to **[Dutch (Belgium) / French (Belgium)]**. English is the canonical source. Preserve all business meanings, DDD bounded-context distinctions, normative obligations, chapter numbers, Markdown structure, tables, citations, disclaimers, image references, and license language. Keep code, Rust identifiers, domain-event names, NATS subjects, JSON keys, paths, URLs, product names, and technical contracts unchanged. Translate natural-language prose and captions accurately for Belgian SMEs and technical readers. Use the approved RustCloud terminology in `book/en/terminology.yml` and the translation guidance in `book/en/translation.md`. Do not invent, delete, soften, strengthen, or silently correct facts or promises. Return the **complete translated Markdown** first; put any ambiguities or possible source errors in a separate review note outside the manuscript. English source path: **[path]**. Source commit SHA: **[SHA]**. Approved English chapter follows: **[paste complete chapter]**.

## 8. Required editorial checklist

- [ ] Source English path and commit SHA are recorded.
- [ ] Every heading, paragraph, list, table, note, citation, and disclaimer is included.
- [ ] DDD terminology matches approved vocabulary in the correct bounded context.
- [ ] Code, commands, schemas, API names, NATS subjects, and event identifiers are unchanged.
- [ ] Links point to actual files or intentionally to the English source.
- [ ] Image references resolve and GitHub renders the diagrams correctly.
- [ ] Figures, performance statements, prices, and dates remain unchanged.
- [ ] Implemented features are distinguished from planned capabilities.
- [ ] GDPR, licensing, trademarks, and legal claims retain their qualifications.
- [ ] Dutch or French reads naturally to a Belgian professional audience.
- [ ] No unintended changes occurred in `book/en/` or `book/en/00-00-Contents.md`.
- [ ] Reviewer and review date are recorded in the PR or tracking record.

## 9. GitHub governance and automation

GitHub is the **change-tracking and review mechanism**, not a second author of the book.

### Immediate, simple practice

- Use ordinary commits and pull requests with readable diffs.
- Restrict each translation change to the files it is meant to update.
- In a PR, identify the English source commit, target languages, chapters updated, and reviewer.
- Use issues or labels such as `translation:nl`, `translation:fr`, and `translation:stale` where helpful.
- Do not merge a translation advertised as current while known source changes remain unreviewed.

### Optional future automation — not yet assumed to exist

The following are proposed supporting files, **not prerequisites for using this policy**:

| File | Proposed purpose |
| --- | --- |
| `terminology.yml` | Machine-readable approved EN/NL/FR terminology |
| `translations.yml` | Chapter-by-chapter source SHA, target-language status, and review metadata |
| `.github/workflows/translation-check.yml` | Detect changed English chapters, flag missing/stale translations, and validate paths |
| `.github/CODEOWNERS` | Route NL/FR reviews to appropriate reviewers, where configured |

A translation checker should **report** outdated chapters rather than automatically replacing translations. A draft translation pull request may be generated as an optional future feature, but approval remains human. Set up branch protection and required checks only after the workflow has been validated against the repository and collaborators' permissions.

### Suggested translation states

`missing` → `draft` → `review_required` → `approved` → `stale` (after a relevant English change) → `approved` (after reconciliation).

A change to English should not blindly invalidate an unrelated translation. A checker should identify exactly which source files changed and which translations are affected.

## 10. Versioning and conflict resolution

- **English changed:** compare against the translation's recorded source SHA, update NL/FR, and note the new SHA.
- **Translation-only wording correction:** change NL/FR without changing English, provided business meaning stays identical; document the editorial rationale where useful.
- **Discovered English error:** propose a correction to `book/en/` first, then update translations from the approved correction.
- **Conflicting terminology:** resolve against DDD context and the approved glossary; record the decision so later chapters stay consistent.
- **Missing diagram/source:** do not insert an invented replacement. Mark the outstanding work and keep the chapter's review status accurate.

## 11. Rights and attribution

Translations of the RustCloud Book are adaptations covered by **CC BY-SA 4.0**, as established by the current book policy. Preserve applicable author and contributor credits, license links, and notices identifying translations and changes. Verify any exceptions and do not assume third-party illustrations, logos, diagrams, or quoted passages share that license.

This policy does not alter licenses for software components described in the book, and does not authorize redistribution of third-party assets beyond their applicable permissions.

## 12. Publication acceptance criteria

A chapter can be described as a **reviewed translation of English commit `[SHA]`** when its editorial checklist is complete, the Markdown renders correctly, and the source revision is recorded. An edition can be described as **complete and current** only when all intended chapters and appendices are present and reviewed against their corresponding English versions.

**Final principle:** One RustCloud business architecture, one authoritative English source, and faithfully maintained Dutch and French editions. Translation changes the language of explanation—not the contracts, obligations, or meaning of the underlying system.
