---
name: quarto
description: "Author, configure, and render Quarto documents (.qmd and .ipynb) to HTML, Typst PDF, LaTeX PDF, Word, Reveal.js presentations, websites, and manuscripts. Use when controlling code execution (freeze, cache, cell options), configuring YAML front matter, cross-references, citations, figures/tables, Typst/LaTeX PDFs, or _quarto.yml projects."
---

# Quarto Document Skill

Comprehensive reference for creating, configuring, and rendering Quarto documents, reports, manuscripts, presentations, and projects following Posit conventions.

## 1) Document Types and Execution Defaults

| Source Format | Best For | Default on `quarto render` |
|---------------|----------|----------------------------|
| `.qmd` | Analysis reports, articles, websites, books, manuscripts | **Executes code** |
| `.ipynb` | Interactive notebooks, Jupyter-first workflows | **Does NOT execute** (preserves saved outputs) |

- Force re-execution on `.ipynb`: `quarto render notebook.ipynb --execute` (or set `execute: { enabled: true }` in the raw YAML cell).
- Skip execution on standalone `.qmd`: set `execute: { enabled: false }` in YAML front matter.

## 2) Execution Control (Freeze, Cache, Cell Options)

### Project-Level Freeze (`_quarto.yml`, recommended for multi-doc projects)

```yaml
execute:
  freeze: auto    # re-execute during project render only when source changes
  # freeze: true  # never re-execute during project render
```

- First render writes results to `_freeze/`; commit `_freeze/` so collaborators can render without re-running heavy compute.
- `freeze` applies to project-level `quarto render`; rendering a single file (`quarto render file.qmd`) always executes it.

### Cell-Level Caching

```yaml
execute:
  cache: true
```

- Knitr (R) caches per cell; Jupyter caches at the whole-notebook level (requires `jupyter-cache`). Markdown edits do not invalidate cache.
- CLI overrides: `--cache`, `--no-cache`, `--cache-refresh`.

### Per-Cell `#|` Options (R / Python)

```r
#| label: fig-summary
#| eval: true          # run code (false skips execution)
#| echo: false         # hide source code
#| output: true        # false hides results; asis emits raw markdown
#| warning: false      # suppress warnings
#| message: false      # suppress messages (knitr)
#| error: false        # true shows errors without halting render
#| include: false      # run cell, suppress all code and output
#| code-fold: true     # collapsible code (HTML only)
#| code-summary: "Show code"
```

### Document-Level Execution Defaults & Debugging

```yaml
execute:
  echo: false
  warning: false
  message: false
  keep-md: true       # retain intermediate markdown for debugging
  keep-ipynb: true    # retain intermediate notebook
```

### Execution Decision Tree

- **`.ipynb` without re-running**: `quarto render notebook.ipynb`
- **`.qmd` in a project**: `execute: freeze: auto` in `_quarto.yml`, commit `_freeze/`
- **Standalone `.qmd` without re-running**: `execute: enabled: false` (never run), `execute: cache: true` (re-run on code changes), or `#| eval: false` per cell
- **Force execution on `.ipynb`**: `quarto render notebook.ipynb --execute`

## 3) Common Document Templates

### Self-Contained HTML Analysis Report (Shareable Single File)

```yaml
---
title: "Analysis Report"
author: "Your Name"
date: today
format:
  html:
    toc: true
    toc-depth: 3
    number-sections: true
    code-fold: true
    code-tools: true
    embed-resources: true
    theme: cosmo
execute:
  echo: true
  warning: false
  message: false
df-print: kable
---
```

### Multi-Format Document

```yaml
---
title: "My Report"
toc: true
format:
  html:
    code-fold: true
    embed-resources: true
  typst:
    papersize: us-letter
    margin: { x: 1in, y: 1in }
  docx: default
---
```

Render all formats (`quarto render doc.qmd`) or one format (`quarto render doc.qmd --to typst`).

### Reveal.js Presentation

```yaml
---
title: "Presentation Title"
format:
  revealjs:
    theme: simple
    slide-number: true
    transition: slide
    incremental: false
---
```

## 4) Cross-References

Labels must be **lowercase** and use **hyphens, not underscores** (underscores break LaTeX/PDF).

| Element | Prefix | Reference | Rendered |
|---------|--------|-----------|----------|
| Figure | `#fig-` | `@fig-name` | Figure 1 |
| Table | `#tbl-` | `@tbl-name` | Table 1 |
| Equation | `#eq-` | `@eq-name` | Equation 1 |
| Section | `#sec-` | `@sec-name` | Section 1 (requires `number-sections: true`) |
| Listing | `#lst-` | `@lst-name` | Listing 1 |

### Computed Figures & Subfigures (R)

```r
#| label: fig-trends
#| fig-cap: "Outcome trends over time"
#| fig-alt: "Line plot showing monthly outcome rates by group"
#| fig-width: 8
#| fig-height: 5
#| fig-dpi: 300
```

Subfigures:

```r
#| label: fig-panels
#| fig-cap: "Distribution and Trend"
#| fig-subcap:
#|   - "Distribution"
#|   - "Trend"
#| layout-ncol: 2
```

Static multi-panel layout:

```markdown
::: {#fig-panels layout-ncol=2}
![Panel A](panelA.png){#fig-panel-a}
![Panel B](panelB.png){#fig-panel-b}

Combined figure caption.
:::
```

Custom relative widths (negative values add whitespace): `::: {layout="[[40,-20,40], [100]]"}`.

### Computed Tables (R)

```r
#| label: tbl-summary
#| tbl-cap: "Summary statistics by cohort"
#| tbl-cap-location: top
```

In R, use `gt::gt()`, `tinytable::tt()`, or `knitr::kable()` so Quarto captures native table formatting across HTML, Typst, LaTeX, and Word.

### Equations & Sections

```markdown
$$
y = \beta_0 + \beta_1 x + \epsilon
$$ {#eq-model}

## Methods {#sec-methods}
See @sec-methods and @eq-model.
```

## 5) Citations, Bibliography & Academic Manuscripts

```yaml
bibliography: references.bib   # or [refs1.bib, refs2.bib]
csl: journal-style.csl         # download from https://www.zotero.org/styles
link-citations: true
```

| Syntax | Rendered |
|--------|----------|
| `[@wickham2023]` | (Wickham, 2023) |
| `@wickham2023` | Wickham (2023) |
| `[-@wickham2023]` | (2023) |
| `[see @wickham2023, ch. 5]` | (see Wickham, 2023, ch. 5) |
| `[@wickham2023; @kuhn2022]` | (Wickham, 2023; Kuhn, 2022) |

Control bibliography placement (e.g., before an appendix):

```markdown
## References

::: {#refs}
:::

## Appendix
```

### Journal Templates & Manuscript Projects

- Official templates: `quarto use template quarto-journals/<name>` (`acm`, `plos`, `asa`, `elsevier`, `acs`, `jss`, `biophysical`), or `quarto add quarto-journals/<name>` to add to an existing project.
- Word route (when no journal template exists): set `format: docx: reference-doc: templates/journal-reference.docx` plus `csl:`.
- Manuscript projects (`quarto create project manuscript`): use `project: { type: manuscript }`, optional `manuscript: { meca-bundle: true }`, and embed outputs from companion notebooks without copy-pasting via `{{< embed notebooks/analysis.qmd#fig-results >}}`.

## 6) PDF Output: Typst vs LaTeX

### Typst (Bundled with Quarto — Preferred for New Custom Templates)

No separate TeX installation is required; compilation is fast and errors are clear.

```yaml
format:
  typst:
    papersize: us-letter
    margin:
      x: 1in
      y: 1in
    mainfont: "Linux Libertine"
    fontsize: 11pt
    number-sections: true
    toc: true
    columns: 1
    pdf-standard: ua-1          # accessible tagged PDF/UA-1
    keep-typ: true              # retain intermediate .typ for debugging
    template-partials:          # prefer partials over large include-in-header blocks
      - partials/typst-template.typ
      - partials/typst-show.typ
bibliography: refs/library.bib
csl: csl/target-journal.csl
citeproc: true                  # use Pandoc/CSL instead of Typst's built-in style
```

- Raw Typst block: ```` ```{=typst} ... ``` ````
- Typst Universe packages auto-download on first compile via `#import "@preview/<pkg>:<ver>"`.
- Scaffold a reusable Typst extension: `quarto create extension format` (select `typst`).

### LaTeX (`format: pdf`)

Use LaTeX when a journal requires a `.cls`/`.sty` file or specialized CTAN packages (`tikz`, `mhchem`).

```yaml
format:
  pdf:
    documentclass: scrartcl
    pdf-engine: lualatex        # lualatex (default), pdflatex, xelatex, tectonic
    papersize: letter
    fontsize: 11pt
    number-sections: true
    colorlinks: true
    toc: true
    keep-tex: true
    geometry:
      - top=25mm
      - bottom=25mm
      - left=25mm
      - right=25mm
    include-in-header:
      - text: |
          \usepackage{amsmath}
          \usepackage{booktabs}
```

| Factor | LaTeX (`pdf`) | Typst (`typst`) |
|--------|---------------|-----------------|
| Install | Requires TeX distribution | Bundled with Quarto |
| Speed & errors | Multi-pass, verbose logs | Single-pass, clear line errors |
| Accessible PDF/UA-1 | Complex setup | Built-in (`pdf-standard: ua-1`) |
| Journal `.cls` files | Supported | Not reusable (use LaTeX) |
| New custom templates | Complex | Preferred |

## 7) HTML Features (Tabsets, Callouts, Code Tools)

### Tabsets

````markdown
::: {.panel-tabset}
## R
```r
summary(df)
```

## Python
```python
df.describe()
```
:::
````

### Callouts

```markdown
::: {.callout-note}
## Optional Title
Types: `note`, `tip`, `warning`, `caution`, `important`.
:::
```

### Code Display & Formatting

- Document-level HTML: `code-fold: true`, `code-tools: true`, `code-line-numbers: true`, `code-overflow: wrap` (or `scroll`), `highlight-style: github`, `anchor-sections: true`, `smooth-scroll: true`.
- Page breaks across formats: `{{< pagebreak >}}`.
- Mermaid diagrams: ```` ```{mermaid} ... ``` ````.

## 8) Projects (`_quarto.yml`) & Metadata Hierarchy

```yaml
# _quarto.yml
project:
  type: website          # default, website, book, manuscript, or extension type
  output-dir: _site
  execute-dir: project   # execute from project root (default: file's directory)
  render:
    - "*.qmd"
    - "!drafts/"

execute:
  freeze: auto

format:
  html:
    theme: cosmo
    toc: true
```

Metadata precedence (highest wins): **1. Document YAML** -> **2. Directory `_metadata.yml`** -> **3. Project `_quarto.yml`**.

Access project root in code: `Sys.getenv("QUARTO_PROJECT_DIR")` (R) or `os.environ["QUARTO_PROJECT_DIR"]` (Python).

## 9) Inline Code

- **R (Knitr):** ``The mean age was `{r} round(mean(df$age), 1)` years.``
- **Python (Jupyter):** ``The mean age was `{python} round(mean_age, 1)` years.``
- Keep inline expressions simple (pre-computed values); inline code is not evaluated inside YAML strings (titles, captions).

## 10) CLI Reference

```bash
quarto render doc.qmd                      # render all configured formats
quarto render doc.qmd --to typst           # render one format
quarto render                              # render entire project
quarto preview doc.qmd                     # live-reloading preview
quarto render notebook.ipynb               # preserve saved notebook outputs
quarto render notebook.ipynb --execute     # force notebook execution
quarto create project website mysite       # scaffold project
quarto add owner/repo                      # add Quarto extension under _extensions/
quarto publish connect                     # publish (connect, gh-pages, quarto-pub, netlify)
quarto check                               # verify Quarto, R/knitr, Python/jupyter, LaTeX/Typst
```
