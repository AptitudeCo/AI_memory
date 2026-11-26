# Deterministic_AI_Memory

A small static site: plain HTML with inline CSS, kept local in Git. No build step, no package manager, no
external dependencies — every page opens from disk, offline.

**Full Windows path:** `C:\Users\Ahmed\Downloads\Hermes\Deterministic_AI_Memory\`
**Repository:** **local only** — there is no Git remote (the old one was `github.com/AptitudeCo/AI_pedagogy`; restore
with `git remote add origin https://github.com/AptitudeCo/AI_pedagogy.git`). Publishing is deferred.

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

Both slides of the Acadia source deck carry **WRITER | Confidential**. The decision now is that this repository stays
**local**: no Git remote, nothing is pushed, and the source decks are tracked in the local history.

**Why this is safe, and what would break it.** A confidentiality label inside a file describes the artefact; it does
not control who can read it. The control is the visibility of the store, and the moment of exposure is the copy. A
local commit is a copy nobody else can reach. If the repository is ever published, the old rule returns: make it
private *before* pushing, not after.

## Housekeeping

- `.gitignore` excludes secrets (`.env`, `*.pem`, `token.txt`) and PowerPoint's lock files (`~$*.pptx`). The source
  decks themselves (`assets/*.pptx`) are **tracked** — the repository is local, so they need no exclusion.
- Every page carries its own CSS inline. Do not introduce web fonts, CDNs or other external references.
- **New pages LINK their assets; one legacy page inlines them.** `MIKA.html` and `VSCode-and-Git.html` reference `assets/` by `<img src>` — 0 inline `<svg>` blocks — while `encounter.html` still carries 9 inline copies. Inline copies cannot drift from their file; linked ones can. `encounter.html` is the outlier and is the candidate for conversion.
- `index.html` used to link out to GitHub; that link is gone while the repository is local-only, so the site no
  longer points at a stale public copy.

---

*Convention recorded 2026-11-25 (Saeed). The site's rules also live in the AI-pedagogy project's `AGENTS.md`.*
