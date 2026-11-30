# RustCloud — The Open Business Cloud

A living, multilingual book about the RustCloud vision: a local-first business cloud, private AI, an open-source improvement marketplace, and a community-driven software quality process.

**Languages:** English (master), Nederlands, Français.  
**Status:** Working outline and introduction; most chapters are placeholders.  
**Book license:** [Creative Commons Attribution-ShareAlike 4.0 International](LICENSE.md) (CC BY-SA 4.0).

## How this repository works

GitHub holds the editable Markdown manuscripts, editorial changes, and version history. **English is the canonical manuscript. ChatGPT translates chapters into Dutch and French.** Every translation is reviewed before it is approved for publication.

```text
book/
  en/                 English master chapters
  nl/                 Dutch translations
  fr/                 French translations
config/book.yaml      Book metadata and publishing formats
TRANSLATION.md        ChatGPT translation procedure and review checklist
LICENSE.md            CC BY-SA 4.0 attribution and licensing notice
```

The file names and chapter order should remain aligned across languages. Do not translate code, file paths, commands, URLs, technical identifiers, or citations unless explicitly required.

## Writing and translation workflow

1. Write or revise a chapter in `book/en/` and commit it to a Git branch.
2. Check factual claims, links, software licensing, GDPR statements, and technical status (implemented versus proposed).
3. Use **ChatGPT** to translate the approved English chapter into **Dutch** and **French**, keeping headings, Markdown formatting, links, code examples, and terminology consistent.
4. Review both versions for meaning, idiomatic language, and technical accuracy. Fix any issues before merging.
5. Commit the three aligned chapters to GitHub through a pull request.
6. Generate the website, reader PDFs, and publication files from the reviewed Markdown.

For a repeatable ChatGPT prompt, terminology rules, and acceptance criteria, see [TRANSLATION.md](TRANSLATION.md). **No external translation management platform is part of this workflow.**

## Publishing and downloads

| Publication | Source | Distribution |
| --- | --- | --- |
| Multilingual web book | Approved Markdown | Public web pages |
| Free reader PDF (EN/NL/FR) | Generated from approved Markdown | Separate download website after email registration |
| Kindle edition | Generated EPUB | Amazon KDP, subject to review |
| Printed book | Print-ready interior PDF and separate cover | Amazon KDP, subject to review |

**Do not upload generated PDFs or EPUBs to GitHub.** The repository `.gitignore` excludes them. GitHub source is public if the repository is public, so readers can still create their own PDF under the book's CC BY-SA 4.0 license; email registration cannot restrict rights granted by that license.

### Email registration and GDPR

Request only the information needed to deliver or administer the download. Publish a privacy notice identifying the controller, purposes, legal bases, retention periods, recipients/processors, and data-subject rights. Keep optional newsletter or promotional consent **separate, specific, and unticked by default**; downloading the book must not silently subscribe a reader to marketing. Use short-lived download links, and keep registration records, email lists, and secrets outside the public repository. Obtain jurisdiction-specific legal review before launch.

## License and attribution

Original RustCloud book text in `book/en/`, `book/nl/`, and `book/fr/` is licensed under **CC BY-SA 4.0**, except where otherwise stated. The license allows sharing, translation, adaptation, and commercial redistribution subject to its attribution, change-identification, and ShareAlike requirements.

Readers and reusers must provide appropriate credit, identify modifications, link to the license, and link to the original source where reasonably practicable. **Replace the placeholder rights-holder name and add the public GitHub URL before launch.** See [LICENSE.md](LICENSE.md).

The book license **does not license RustCloud software, third-party contributions, logos, or trademarks**. Software repositories and imported content require independent license checks. A publicly accessible Markdown chapter is not automatically free of third-party copyrights.

## Optional build commands

With Pandoc and an appropriate PDF engine installed, these commands illustrate the output process:

```bash
mkdir -p build
pandoc book/en/[0-9]*.md -o build/rustcloud-en-reader.pdf --pdf-engine=xelatex --toc
pandoc book/nl/[0-9]*.md -o build/rustcloud-nl-reader.pdf --pdf-engine=xelatex --toc
pandoc book/fr/[0-9]*.md -o build/rustcloud-fr-reader.pdf --pdf-engine=xelatex --toc
pandoc book/en/[0-9]*.md -o build/rustcloud-en.epub --toc
```

These are **illustrative**, not a tested production publishing pipeline. Paperback interiors need proper trim size, margins, fonts, pagination, and printer validation; EPUBs need e-reader validation. Build each language separately.

## Editorial principles

- Distinguish working software, prototypes, plans, dependencies, and unverified assumptions.
- Describe **appliance rental**, not leasing.
- Disaster recovery is currently an **optional remote backup and standby-restoration concept**, not a guaranteed ten-second failover service.
- Do not claim that ThreeFold is automatically GDPR-compliant or that Ubuntu/Cloud Hypervisor nodes qualify for farming rewards.
- Keep the viral improvement marketplace, community incentives, unit/regression testing, independent user acceptance testing, and upstream licensing responsibilities central to the book.
- Attribute external projects accurately; respect their licenses. Security and GDPR claims require evidence and appropriate legal review.
