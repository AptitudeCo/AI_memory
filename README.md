# Deterministic_AI_Memory

A small static site: plain HTML with inline CSS, published to GitHub. No build step, no package manager, no
external dependencies — every page opens from disk, offline.

**Full Windows path:** `C:\Users\Ahmed\Downloads\Hermes\Deterministic_AI_Memory\`
**Repository:** `github.com/AptitudeCo/AI_pedagogy` — to be made **non-public** (see *Confidentiality*).

## The rule

One rule, four parts:

- **`assets/` holds every non-HTML file.** Diagrams, source decks, notes — anything that is not a page.
- **The root holds HTML pages only** (plus this README and the dotfiles).
- **`index.html` is the index** — it lists the pages.
- **Each page is an annotated index** over the assets it cites: the prose explains what each diagram shows, and the
  diagram files live in `assets/`.

This rule was observed before it was written. The nine SVGs, the index page and the encounter page were all committed
on 2026-11-23, and every file added since has gone to `assets/` without being asked.

## Pages

| Page | What it is | Assets it cites |
|---|---|---|
| `index.html` | **The index** — lists the pages. | — |
| `encounter.html` | *The Human–AI Encounter* — the cast, and the functional split between a deterministic harness and a stochastic model. | 9 inline `<svg>` diagrams; the source SVGs sit in `assets/` (not linked) |
| `MIKA.html` | MIKA → Writer mapping — the two architecture diagrams read against each other, with unestablished steps marked rather than filled in. | `assets/mika-architecture.svg`, `assets/acadia-retrieval-architecture.svg` |
| `VSCode-and-Git.html` | VS Code and Git System — the editor, and the version control as this repository actually uses it. | `assets/VS studio code.txt` (source note) |

## Adding a page

1. Create `<name>.html` in this folder. Copy the `<head>` of an existing page — same doctype, same meta tags, same
   inline `<style>` block — so the styling stays consistent and the page keeps working offline.
2. Write it as an annotated index: the prose explains the assets, and the assets are cited from `assets/`.
3. Add a slot to the `<ul>` in `index.html`.
4. Put any new non-HTML file in `assets/`.

## Confidentiality

Both slides of the Acadia source deck carry **WRITER | Confidential**. The decision is that this repository becomes
**non-public**.

**Ordering matters:** make the repository private *before* committing confidential source files. A confidentiality
label inside a file describes the artefact; it does not control who can read it. The control is the visibility of
the store, and the moment of exposure is the copy.

## Housekeeping

- `.gitignore` already excludes secrets (`.env`, `*.pem`, `token.txt`). Add `~$*.pptx` — PowerPoint's lock files are
  not worth committing, and the current one is stale.
- Every page carries its own CSS inline. Do not introduce web fonts, CDNs or other external references.
- **New pages LINK their assets; one legacy page inlines them.** `MIKA.html` and `VSCode-and-Git.html` reference `assets/` by `<img src>` — 0 inline `<svg>` blocks — while `encounter.html` still carries 9 inline copies. Inline copies cannot drift from their file; linked ones can. `encounter.html` is the outlier and is the candidate for conversion.
- `index.html` links out to GitHub; that is the site's only external reference, by design.

---

*Convention recorded 2026-11-25 (Saeed). The site's rules also live in the AI-pedagogy project's `AGENTS.md`.*
