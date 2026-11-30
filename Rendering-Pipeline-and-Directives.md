# Rendering Pipeline and Directives

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [go/go.mod](https://github.com/reeper316099/Worldloom/blob/main/go/go.mod)
- [go/go.sum](https://github.com/reeper316099/Worldloom/blob/main/go/go.sum)
- [go/internal/wikisyntax/bench_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/bench_test.go)
- [go/internal/wikisyntax/directives.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/directives.go)
- [go/internal/wikisyntax/nodes.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/nodes.go)
- [go/internal/wikisyntax/render.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go)

</details>



This page covers the technical implementation of the wiki syntax parsing, rendering, and redaction pipeline housed in [go/internal/wikisyntax](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax). The engine processes raw Markdown files, custom container directives, inline annotations, and security barriers (such as spoiler gates and DM blocks) into sanitized HTML via `goldmark` and `bluemonday`, accompanied by structured metadata like headings, links, citations, and claims.

Sources: [go/internal/wikisyntax/render.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go), [go/internal/wikisyntax/render.go:1-100](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go#L1-L100), [go/internal/wikisyntax/directives.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/directives.go), [go/internal/wikisyntax/directives.go:1-52](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/directives.go#L1-L52), [go/internal/wikisyntax/nodes.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/nodes.go), [go/internal/wikisyntax/nodes.go:1-56](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/nodes.go#L1-L56)

---

## 1. Unified `Render()` and `Redact()` Pipeline Architecture

The rendering pipeline is driven by Go's `goldmark` package [go/go.mod:10](https://github.com/reeper316099/Worldloom/blob/main/go/go.mod#L10), combining custom markdown extensions, inline parsers ([go/internal/wikisyntax/nodes.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/nodes.go)), AST transformers ([go/internal/wikisyntax/render.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go)), and robust sanitization via `bluemonday` [go/go.mod:8](https://github.com/reeper316099/Worldloom/blob/main/go/go.mod#L8).

```mermaid
graph TD
    sub5["Natural Language Space"]
    sub5 -->|Markdown & Directives| A["RawContentString"]
    
    sub6["Code Entity Space"]
    A --> B["parseBlocks go/internal/wikisyntax/directives.go"]
    B --> C["goldmark.New Parser & AST"]
    C --> D["transformer.Transform go/internal/wikisyntax/render.go"]
    D --> E["wikiLinkParser & macroParser go/internal/wikisyntax/nodes.go"]
    D --> F["revealFromAttrs & Gating Check"]
    E --> G["Goldmark HTML Renderer"]
    G --> H["bluemonday.UGCPolicy Sanitization"]
    H --> I["RenderResult html, headings, links, claims, citations"]
    
    style B fill:none,stroke:#000,stroke-width:2px
    style D fill:none,stroke:#000,stroke-width:2px
    style H fill:none,stroke:#000,stroke-width:2px
```

Sources: [go/internal/wikisyntax/render.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go), [go/internal/wikisyntax/render.go:1-21](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go#L1-L21), [go/internal/wikisyntax/directives.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/directives.go), [go/internal/wikisyntax/directives.go:50-127](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/directives.go#L50-L127), [go/internal/wikisyntax/nodes.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/nodes.go), [go/internal/wikisyntax/nodes.go:57-124](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/nodes.go#L57-L124)

---

## 2. Options and Configuration Model

The pipeline accepts a `RenderOptions` configuration object controlling external link resolution, citation parsing, visibility filters, and widget generators.

| Option | Type | Description |
| :--- | :--- | :--- |
| `ResolveLink` | `func(WikiLink) LinkResolution` | Resolves `[[Wikilinks]]` to target hrefs, existence flags, titles, and hidden states [go/internal/wikisyntax/render.go:25-31](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go#L25-L31) |
| `ResolveCitation` | `func(text string) (label, sourceID string, ok bool)` | Maps citation text strings to source chips [go/internal/wikisyntax/render.go:36](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go#L36) |
| `HideDm` | `bool` | Drops `:::dm` container blocks entirely when in player view [go/internal/wikisyntax/render.go:37](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go#L37) |
| `Continuity` | `string` | Filters continuity blocks; blocks not matching are omitted [go/internal/wikisyntax/render.go:38](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go#L38) |
| `IsRevealed` | `func(r shared.Reveal, key string) bool` | Spoiler gating callback; hidden content is entirely stripped from output [go/internal/wikisyntax/render.go:39](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go#L39) |
| `Infobox` | `func() (string, bool)` | Generator for dynamic infobox widgets (trusted HTML) [go/internal/wikisyntax/render.go:40](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go#L40) |
| `Embed` | `func(WikiLink) (string, bool)` | Transcludes embedded sections or pages [go/internal/wikisyntax/render.go:41](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go#L41) |

Sources: [go/internal/wikisyntax/render.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go), [go/internal/wikisyntax/render.go:33-42](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go#L33-L42)

---

## 3. Container Directives and Security Gating

Worldloom uses `parseBlocks` in [go/internal/wikisyntax/directives.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/directives.go) to parse custom container block types (`:::name{attrs}...:::`) [go/internal/wikisyntax/directives.go:8-52](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/directives.go#L8-L52). These containers manage lore continuity filtering, spoiler gating, DM-only blocks, and comparative diffs.

### Continuity and Spoiler Gating
`:::spoiler{src="wn" at=120}` and `:::spoiler{arc="a3"}` apply visibility checks via `revealFromAttrs` and `IsRevealed` [go/internal/wikisyntax/render.go:82-91](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go#L82-L91). Hidden spoiler content is pruned from the AST entirely rather than hidden via CSS, preventing data leaks in downstream web payloads and API routes. `:::continuity{ids="wn,ln"}` blocks are inspected against active continuity options, dropping unselected blocks.

```mermaid
graph TD
    sub1["Natural Language Space"]
    sub1 -->|":::spoiler{src='wn' at=120}"| A["ContainerDirectiveBlock"]
    
    sub2["Code Entity Space"]
    A --> B["revealFromAttrs go/internal/wikisyntax/render.go"]
    B --> C["RenderOptions.IsRevealed go/internal/wikisyntax/render.go"]
    C -->|False| D["PruneNodeFromAST"]
    C -->|True| E["ProcessChildrenAndRender"]
    
    style B fill:none,stroke:#000,stroke-width:2px
    style C fill:none,stroke:#000,stroke-width:2px
    style D fill:none,stroke:#000,stroke-width:2px
```

Sources: [go/internal/wikisyntax/directives.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/directives.go), [go/internal/wikisyntax/directives.go:8-127](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/directives.go#L8-L127), [go/internal/wikisyntax/render.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go), [go/internal/wikisyntax/render.go:82-91](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go#L82-L91)

---

## 4. Inline Widgets: Links, Citations, and Claims

Inline syntax elements are matched via custom parsers in [go/internal/wikisyntax/nodes.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/nodes.go).

### Wikilinks (`[[...]]`)
Wikilinks support targets, labels, sections, and entity prefixes processed by `wikiLinkParser` [go/internal/wikisyntax/nodes.go:59-92](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/nodes.go#L59-L92). The renderer calls `ResolveLink` to construct anchor elements with classes such as `wikilink`, `redlink`, or `gated` [go/internal/wikisyntax/render.go:157-185](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go#L157-L185).

### Citations (`{{src:...}}`) and Claims (`{{claim:...}}...{{/claim}}`)
Citations produce citation chips and append identifiers to `RenderResult.citations` [go/internal/wikisyntax/render.go:65](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go#L65). Claims track epistemic statuses (`confirmed`, `inferred`, `theory`, `retconned`), wrapping content in `<mark class="claim claim-{kind}">` elements [go/internal/wikisyntax/render.go:23-24](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go#L23-L24).

Sources: [go/internal/wikisyntax/nodes.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/nodes.go), [go/internal/wikisyntax/nodes.go:1-124](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/nodes.go#L1-L124), [go/internal/wikisyntax/render.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go), [go/internal/wikisyntax/render.go:23-68](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go#L23-L68)

---

## 5. Block Widgets and Sanitization

Block-level macros manage page layout insertion:
* `{{infobox}}`: Replaced by dynamic infobox generators supplied by renderer options [go/internal/wikisyntax/render.go:40](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go#L40).
* `{{toc}}`: Generates a Table of Contents extracted from document headings [go/internal/wikisyntax/render.go:44-48](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go#L44-L48).
* `{{embed: Page#Section}}`: Transcludes content from another page or section [go/internal/wikisyntax/render.go:41](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go#L41).

### Bluemonday Sanitization
All rendered outputs pass through `bluemonday.UGCPolicy()` sanitization to neutralize malicious payloads while allowing trusted application-specific class attributes and data attributes.

Sources: [go/internal/wikisyntax/render.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go), [go/internal/wikisyntax/render.go:1-21](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go#L1-L21), [go/go.mod](https://github.com/reeper316099/Worldloom/blob/main/go/go.mod), [go/go.mod:8](https://github.com/reeper316099/Worldloom/blob/main/go/go.mod#L8)

---
