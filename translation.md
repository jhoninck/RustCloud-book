# Translating the RustCloud book with ChatGPT

**Approved workflow:** English master in GitHub → ChatGPT translation to Dutch and French → editorial review → commit reviewed Markdown to GitHub.

No third-party localization or translation-management service is required.

## Chapter procedure

1. Finalize the English chapter. Note its Git commit SHA in the pull request.
2. Paste the complete chapter into ChatGPT and request **Dutch (Belgium)** and **French (Belgium)** translations, separately or in one request.
3. Ask ChatGPT to retain Markdown syntax, chapter structure, tables, citations, links, formulas, code fences, image references, and placeholders unchanged except for translatable prose.
4. Ask ChatGPT to flag unclear source passages, potential legal claims, and ambiguous technical terminology rather than inventing facts.
5. Review technical terminology and accuracy in the context of Belgian SMEs; edit for natural Dutch/French.
6. Save the approved translations under the matching `book/nl/` and `book/fr/` chapter filenames; commit them with the English source version they translate.
7. When the English chapter changes, review the diff and update both translations before publication.

## Copyable ChatGPT prompt

> Translate this RustCloud book chapter from English into **[Belgian Dutch / Belgian French]**. Preserve the original meaning, technical accuracy, Markdown formatting, links, source citations, code blocks, file paths, product names, and chapter hierarchy. Use a professional but accessible writing style for SME owners and technical readers. Prefer established Belgian terminology. Do not add facts, guarantees, or legal claims. Keep RustCloud, Cloud Hypervisor, Ubuntu, RustFS, ThreeFold, Bobex, GDPR, and license identifiers unchanged. If a passage is ambiguous, list the concern *after* the complete translated Markdown, not inside the manuscript. Here is the approved English chapter: **[paste chapter]**.

## Required review

- [ ] No paragraphs, tables, links, or notes are missing.
- [ ] No technical claim, promise, or price has been altered.
- [ ] Terminology is consistent with prior chapters.
- [ ] Code, commands, file names, URLs, citations, and license names are intact.
- [ ] GDPR language remains accurate and does not imply certification.
- [ ] Clear distinction between implemented features and roadmap plans.
- [ ] Natural grammar and spelling for Belgian Dutch or Belgian French.
- [ ] Markdown renders correctly, including tables and footnotes.
- [ ] English source commit and translation reviewer are recorded in the pull request.

## Terminology notes

| English | Dutch (Belgium) | French (Belgium) |
| --- | --- | --- |
| appliance rental | verhuur van de appliance | location de l'appliance |
| improvement marketplace | marketplace voor verbeteringen | place de marché des améliorations |
| local-first | local-first / lokaal als uitgangspunt | local-first / priorité au local |
| remote backup | externe back-up | sauvegarde distante |
| standby machine | reservemachine | machine de secours |
| user acceptance testing (UAT) | gebruikersacceptatietests (UAT) | tests d'acceptation utilisateur (UAT) |
| GDPR | AVG / GDPR (context-dependent) | RGPD |

Use the English technical term alongside its translation on first occurrence when that improves clarity; apply the final editorial choice consistently.

## Rights

Translations of the book are adaptations covered by **CC BY-SA 4.0**. Preserve author/contributor credits, license links, and change/translation notices. Do not assume third-party illustrations or excerpts have the same license.
