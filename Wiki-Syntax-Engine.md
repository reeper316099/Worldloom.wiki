<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/WIKI_SYNTAX.md](https://github.com/reeper316099/Worldloom/blob/main/docs/WIKI_SYNTAX.md)
- [packages/wikisyntax/src/render.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts)

</details>



The **Wiki Syntax Engine** (`packages/wikisyntax`) provides custom Markdown parsing, GFM extensions, link resolution, custom container directives (spoilers, DM-only blocks, continuity filters), claims tracking, citations, and structural extraction utilities for Worldloom. It bridges raw user text with the structured world data model.

For details on the rendering pipeline and custom container directives, see [Rendering Pipeline and Directives](Rendering-Pipeline-and-Directives).
For details on link resolution, section carving, and claim parsing, see [Links, Sections and Claims Extraction](Links-Sections-and-Claims-Extraction).

```mermaid
graph TD
  A["RawMarkdownInput"] --> B["renderFunction packages/wikisyntax/src/render.ts"]
  B --> C["remarkParse packages/wikisyntax/src/render.ts"]
  C --> D["rehypeSanitize packages/wikisyntax/src/render.ts"]
  D --> E["RenderResultOutput"]

  sub-sections
  style A fill:none,stroke:#000
  style B fill:none,stroke:#000
  style C fill:none,stroke:#000
  style D fill:none,stroke:#000
  style E fill:none,stroke:#000
```
Sources: [packages/wikisyntax/src/render.ts:1-7](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L1-L7)

---

## 4.1 Rendering Pipeline and Directives

The rendering subsystem operates via a unified pipeline using `unified`, `remark`, and `rehype` packages. It compiles custom markdown syntax including `[[Wikilinks]]`, `{{src}}` citations, `{{claim}}` markers, and block-level container directives like `:::spoiler`, `:::continuity`, `:::dm`, and `:::callout`. 

Security enforcement is built directly into this pipeline: raw HTML is stripped or escaped, URLs are protocol-filtered, and hidden blocks (such as unrevealed spoilers or DM-only content in player views) are completely removed from the AST prior to stringification rather than merely hidden with CSS.

For comprehensive technical specifications on how `render()` and `redact()` manage state, custom AST transformations, and sanitization schemas, see [Rendering Pipeline and Directives](Rendering-Pipeline-and-Directives).

```mermaid
graph TD
  NL["UserMarkdownText"] --> RN["render packages/wikisyntax/src/render.ts"]
  RN --> PL["parseLinkInner packages/wikisyntax/src/links.ts"]
  RN --> SN["rehypeSanitize packages/wikisyntax/src/render.ts"]
  SN --> HT["SafeHtmlOutput"]

  Sources: [packages/wikisyntax/src/render.ts:1-79](), [docs/WIKI_SYNTAX.md:1-20]()
```

---

## 4.2 Links, Sections and Claims Extraction

Link management and text analysis utilities process markdown texts without requiring a full AST compilation pass. These functions are responsible for masking code blocks, parsing complex wikilink descriptors (including aliases, section hashes, and explicit entity types), rewriting links during page renames, extracting specific document sections by heading slugs, and compiling claim matrices.

These utilities are heavily utilized by the server's page rename routines, health reports, and graph builders to maintain referential integrity across the world repository.

For low-level implementation details regarding string manipulation algorithms, mask code patterns, and section/claim extraction, see [Links, Sections and Claims Extraction](Links-Sections-and-Claims-Extraction).

```mermaid
graph TD
  MN["MarkdownContent"] --> MC["maskCode packages/wikisyntax/src/links.ts"]
  MC --> EL["extractLinks packages/wikisyntax/src/links.ts"]
  MC --> ES["extractSection packages/wikisyntax/src/links.ts"]
  MC --> EC["extractClaims packages/wikisyntax/src/links.ts"]
  EL --> RW["rewriteLinks packages/wikisyntax/src/links.ts"]

  Sources: [docs/WIKI_SYNTAX.md:3-17]()
```
