# Wiki Syntax Engine

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [go/go.mod](https://github.com/reeper316099/Worldloom/blob/main/go/go.mod)
- [go/go.sum](https://github.com/reeper316099/Worldloom/blob/main/go/go.sum)
- [go/internal/wikisyntax/render.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go)

</details>



The **Wiki Syntax Engine** ([go/internal/wikisyntax](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax)) provides custom Markdown parsing, GFM extensions, link resolution, custom container directives (spoilers, DM-only blocks, continuity filters), claims tracking, citations, and structural extraction utilities for Worldloom. It bridges raw user text with the structured world data model using `goldmark` and `bluemonday` [go/go.mod:8-10](https://github.com/reeper316099/Worldloom/blob/main/go/go.mod#L8-L10).

For details on the rendering pipeline and custom container directives, see [Rendering Pipeline and Directives](Rendering-Pipeline-and-Directives).
For details on link resolution, section carving, and claim parsing, see [Links, Sections and Claims Extraction](Links-Sections-and-Claims-Extraction).

Title: Wiki Syntax Engine Pipeline Architecture
```mermaid
graph TD
  A["RawMarkdownInput"] --> B["Render go/internal/wikisyntax/render.go"]
  B --> C["GoldmarkParser go/internal/wikisyntax/render.go"]
  C --> D["BluemondaySanitizer go/internal/wikisyntax/render.go"]
  D --> E["RenderResult go/internal/wikisyntax/render.go"]

  style A fill:none,stroke:#000
  style B fill:none,stroke:#000
  style C fill:none,stroke:#000
  style D fill:none,stroke:#000
  style E fill:none,stroke:#000
```
Sources: [go/internal/wikisyntax/render.go:1-69](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go#L1-L69), [go/go.mod:8-10](https://github.com/reeper316099/Worldloom/blob/main/go/go.mod#L8-L10)

---

## 4.1 Rendering Pipeline and Directives

The rendering subsystem operates via a unified pipeline built on top of `github.com/yuin/goldmark` [go/go.mod:10](https://github.com/reeper316099/Worldloom/blob/main/go/go.mod#L10) and `github.com/microcosm-cc/bluemonday` [go/go.mod:8](https://github.com/reeper316099/Worldloom/blob/main/go/go.mod#L8). It compiles custom markdown syntax including `[[Wikilinks]]`, `{{src}}` citations, `{{claim}}` markers, and block-level container directives like spoilers, continuity filters, and callouts handled via `directives.go` and `nodes.go`.

Security enforcement is built directly into this pipeline: raw HTML is stripped or sanitized, and hidden blocks (such as unrevealed spoilers or DM-only content in player views) are completely removed from the AST prior to stringification rather than merely hidden with CSS.

For comprehensive technical specifications on how `Render()` and `Redact()` manage state, custom AST transformations, and sanitization schemas, see [Rendering Pipeline and Directives](Rendering-Pipeline-and-Directives).

Title: Rendering Pipeline Flow
```mermaid
graph TD
  NL["UserMarkdownText"] --> RN["Render go/internal/wikisyntax/render.go"]
  RN --> PL["ParseLinkInner go/internal/wikisyntax/render.go"]
  RN --> SN["bluemondaySanitizer go/internal/wikisyntax/render.go"]
  SN --> HT["SafeHtmlOutput"]

  style NL fill:none,stroke:#000
  style RN fill:none,stroke:#000
  style PL fill:none,stroke:#000
  style SN fill:none,stroke:#000
  style HT fill:none,stroke:#000
```
Sources: [go/internal/wikisyntax/render.go:1-69](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go#L1-L69), [go/go.mod:8-10](https://github.com/reeper316099/Worldloom/blob/main/go/go.mod#L8-L10)

---

## 4.2 Links, Sections and Claims Extraction

Link management and text analysis utilities process markdown texts without requiring a full AST compilation pass. Located in `links.go`, these functions are responsible for masking code blocks, parsing complex wikilink descriptors (including aliases, section hashes, and explicit entity types), rewriting links during page renames, extracting specific document sections by heading slugs, and compiling claim matrices.

These utilities are heavily utilized by the server's page rename routines, health reports, and graph builders to maintain referential integrity across the world repository.

For low-level implementation details regarding string manipulation algorithms, mask code patterns, and section/claim extraction, see [Links, Sections and Claims Extraction](Links-Sections-and-Claims-Extraction).

Title: Link and Section Extraction Flow
```mermaid
graph TD
  MN["MarkdownContent"] --> MC["maskCode go/internal/wikisyntax/links.go"]
  MC --> EL["extractLinks go/internal/wikisyntax/links.go"]
  MC --> ES["extractSection go/internal/wikisyntax/links.go"]
  MC --> EC["extractClaims go/internal/wikisyntax/links.go"]
  EL --> RW["rewriteLinks go/internal/wikisyntax/links.go"]

  style MN fill:none,stroke:#000
  style MC fill:none,stroke:#000
  style EL fill:none,stroke:#000
  style ES fill:none,stroke:#000
  style EC fill:none,stroke:#000
  style RW fill:none,stroke:#000
```
Sources: [go/internal/wikisyntax/render.go:1-69](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go#L1-L69)

---
