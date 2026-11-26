# Deterministic_AI_Memory

A small static site: plain HTML with inline CSS, published to GitHub as a **private** repository. No build step, no
external dependencies — every page opens from disk, offline.

**Full Windows path:** `C:\Users\Ahmed\Downloads\Hermes\Deterministic_AI_Memory\`
**Repository:** `github.com/AptitudeCo/AI_memory` — **private**. Renamed and made private on 2026-11-25, *before* the
push that carried the source decks; the old name `AptitudeCo/AI_pedagogy` still redirects there.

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
| [index.html](index.html) | **The index** — lists the pages. | — |
| [encounter.html](encounter.html) | *The Human–AI Encounter* — the cast, and the functional split between a deterministic harness and a stochastic model. | 9 inline `<svg>` diagrams; the source SVGs sit in `assets/` (not linked) |
| [MIKA.html](MIKA.html) | MIKA → Writer mapping — the two architecture diagrams read against each other, with unestablished steps marked rather than filled in. | `assets/mika-architecture.svg`, `assets/acadia-retrieval-architecture.svg` |
| [VSCode-and-Git.html](VSCode-and-Git.html) | VS Code and Git System — the editor, and the version control as this repository actually uses it. | `assets/VS studio code.txt` (source note) |

## Open the pages

The repository is **private**, so there is no hosted copy of the site: GitHub Pages does not serve a private repository
on this plan (GitHub answers *"Your current plan does not support GitHub Pages for this repository."*). Every page is
therefore a **file**, and the links below open the file — which the browser renders as the page it is.

**Rendered.** These open the page as a webpage, not as code:

| Page | Served locally | Opened straight from disk |
|---|---|---|
| The index | [index.html](http://localhost:8080/index.html) | [index.html](file:///C:/Users/Ahmed/Downloads/Hermes/Deterministic_AI_Memory/index.html) |
| The Human–AI Encounter | [encounter.html](http://localhost:8080/encounter.html) | [encounter.html](file:///C:/Users/Ahmed/Downloads/Hermes/Deterministic_AI_Memory/encounter.html) |
| MIKA → Writer Mapping | [MIKA.html](http://localhost:8080/MIKA.html) | [MIKA.html](file:///C:/Users/Ahmed/Downloads/Hermes/Deterministic_AI_Memory/MIKA.html) |
| VS Code and Git System | [VSCode-and-Git.html](http://localhost:8080/VSCode-and-Git.html) | [VSCode-and-Git.html](file:///C:/Users/Ahmed/Downloads/Hermes/Deterministic_AI_Memory/VSCode-and-Git.html) |

**Source.** The same files in the repository, shown as code:

| Page | In the repository |
|---|---|
| The index | [index.html](https://github.com/AptitudeCo/AI_memory/blob/main/index.html) |
| The Human–AI Encounter | [encounter.html](https://github.com/AptitudeCo/AI_memory/blob/main/encounter.html) |
| MIKA → Writer Mapping | [MIKA.html](https://github.com/AptitudeCo/AI_memory/blob/main/MIKA.html) |
| VS Code and Git System | [VSCode-and-Git.html](https://github.com/AptitudeCo/AI_memory/blob/main/VSCode-and-Git.html) |

### Serve it locally

The served links need the server running. From this folder:

```bash
python -m http.server 8080
```

Then open <http://localhost:8080/index.html>. Stop the server with `Ctrl+C`. The *straight from disk* links need no
server — they open the page straight from the file.

## Adding a page

1. Create `<name>.html` in this folder. Copy the `<head>` of an existing page — same doctype, same meta tags, same
   inline `<style>` block — so the styling stays consistent and the page keeps working offline.
2. Write it as an annotated index: the prose explains the assets, and the assets are cited from `assets/`.
3. Add a slot to the `<ul>` in `index.html`.
4. Put any new non-HTML file in `assets/`.

## Confidentiality

Both slides of the Acadia source deck carry **WRITER | Confidential**. The repository is **private**, so the source
decks are tracked in its history and readable only by its owner.

**Why this is safe, and what would break it.** A confidentiality label inside a file describes the artefact; it does
not control who can read it. The control is the visibility of the store, and the moment of exposure is the copy. A
private repository is a copy nobody else can reach. The order is the whole rule: **private first, then push** — once
the store is public, the copies already in its history are public too.

## Housekeeping

- `.gitignore` excludes secrets (`.env`, `*.pem`, `token.txt`) and PowerPoint's lock files (`~$*.pptx`). The source
  decks themselves (`assets/*.pptx`) are **tracked** — the repository is private, so they need no exclusion.
- Every page carries its own CSS inline. Do not introduce web fonts, CDNs or other external references.
- **New pages LINK their assets; one legacy page inlines them.** `MIKA.html` and `VSCode-and-Git.html` reference `assets/` by `<img src>` — 0 inline `<svg>` blocks — while `encounter.html` still carries 9 inline copies. Inline copies cannot drift from their file; linked ones can. `encounter.html` is the outlier and is the candidate for conversion.
- `index.html` links out to GitHub; that is the site's only external reference, by design.

---

*Convention recorded 2026-11-25 (Saeed). The site's rules also live in the AI-pedagogy project's `AGENTS.md`.*
