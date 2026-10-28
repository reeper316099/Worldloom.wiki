<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/WIKI_SYNTAX.md](https://github.com/reeper316099/Worldloom/blob/main/docs/WIKI_SYNTAX.md)
- [packages/wikisyntax/src/render.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts)

</details>



This page covers the technical implementation of the wiki syntax parsing, rendering, and redaction pipeline housed in `packages/wikisyntax`. The engine processes raw Markdown files, custom container directives, inline annotations, and security barriers (such as spoiler gates and DM blocks) into sanitized HTML alongside structured metadata like headings, links, citations, and claims.

Sources: `packages/wikisyntax/src/render.ts` [packages/wikisyntax/src/render.ts:1-321](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L1-L321), `docs/WIKI_SYNTAX.md` [docs/WIKI_SYNTAX.md:1-20](https://github.com/reeper316099/Worldloom/blob/main/docs/WIKI_SYNTAX.md#L1-L20)

---

## 1. Unified `render()` and `redact()` Pipeline Architecture

The rendering pipeline is driven by `unified` [packages/wikisyntax/src/render.ts:1-7](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L1-L7), combining `remark-parse`, `remark-gfm`, and `remark-directive` to parse Markdown into an Abstract Syntax Tree (MDAST), transforming custom Worldloom nodes via custom visitor passes, converting to Rehype (HTML AST), applying robust sanitization via `rehype-sanitize`, and serializing out to an HTML string along with extracted metadata (`RenderResult`) [packages/wikisyntax/src/render.ts:43-52](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L43-L52).

```mermaid
graph TD
    sub5 ["Natural Language Space"]
    sub5 -->|Markdown & Directives| A["Raw Content String"]
    
    sub6 ["Code Entity Space"]
    A --> B["unified().use(remarkParse).use(remarkDirective)"]
    B --> C["MDAST (Markdown AST)"]
    C --> D["transformChildren() / Visitor Pass"]
    D --> E["inlineNodes() & applyClaims()"]
    D --> F["revealFromAttrs() & Gating Check"]
    E --> G["Rehype Conversion (remarkRehype)"]
    G --> H["rehypeSanitize(schema)"]
    H --> I["rehypeStringify()"]
    I --> J["RenderResult (html, headings, links, claims, citations)"]
    
    style B fill:none,stroke:#000,stroke-width:2px
    style D fill:none,stroke:#000,stroke-width:2px
    style H fill:none,stroke:#000,stroke-width:2px
```

Sources: `packages/wikisyntax/src/render.ts` [packages/wikisyntax/src/render.ts:1-163](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L1-L163)

---

## 2. Options and Configuration Model

The pipeline accepts a `RenderOptions` configuration object controlling external link resolution, citation parsing, visibility filters, and widget generators [packages/wikisyntax/src/render.ts:24-36](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L24-L36).

| Option | Type | Description |
| :--- | :--- | :--- |
| `resolveLink` | `(l: WikiLink) => LinkResolution` | Resolves `[[Wikilinks]]` to target hrefs, existence flags, and title overrides [packages/wikisyntax/src/render.ts:25](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L25) |
| `resolveCitation` | `(text: string) => {...}` | Maps citation text strings to source chips [packages/wikisyntax/src/render.ts:26](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L26) |
| `hideDm` | `boolean` | Drops `:::dm` container blocks entirely when in player view [packages/wikisyntax/src/render.ts:28](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L28) |
| `continuity` | `string` | Filters continuity blocks; blocks not matching are omitted [packages/wikisyntax/src/render.ts:30](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L30) |
| `isRevealed` | `(reveal: Reveal, key: string) => boolean` | Spoiler gating callback; hidden content is entirely stripped from the output [packages/wikisyntax/src/render.ts:32](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L32) |
| `infobox` | `() => string \| undefined` | Generator for dynamic infobox widgets [packages/wikisyntax/src/render.ts:34](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L34) |
| `embed` | `(l: WikiLink) => string \| undefined` | Transcludes embedded sections or pages [packages/wikisyntax/src/render.ts:35](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L35) |

Sources: `packages/wikisyntax/src/render.ts` [packages/wikisyntax/src/render.ts:24-36](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L24-L36)

---

## 3. Container Directives and Security Gating

Worldloom leverages `remark-directive` to introduce custom container block types. These containers manage lore continuity filtering, spoiler gating, DM-only blocks, and callout formatting [docs/WIKI_SYNTAX.md:13-17](https://github.com/reeper316099/Worldloom/blob/main/docs/WIKI_SYNTAX.md#L13-L17).

### Continuity Filtering
`:::continuity{ids="wn,ln"}` blocks are inspected against the active continuity option [docs/WIKI_SYNTAX.md:13](https://github.com/reeper316099/Worldloom/blob/main/docs/WIKI_SYNTAX.md#L13). If a block does not apply to the selected continuity, it is dropped from the AST before serialization. Nested structures such as `::::diff` allow side-by-side comparative views where outer fences use more colons than inner ones [docs/WIKI_SYNTAX.md:14](https://github.com/reeper316099/Worldloom/blob/main/docs/WIKI_SYNTAX.md#L14).

### Spoiler Gating
`:::spoiler{src="wn" at=120}` and `:::spoiler{arc="a3"}` apply visibility checks via `isRevealed` [packages/wikisyntax/src/render.ts:32](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L32), [docs/WIKI_SYNTAX.md:15](https://github.com/reeper316099/Worldloom/blob/main/docs/WIKI_SYNTAX.md#L15). Crucially, hidden spoiler content is **removed** from the output tree entirely rather than being hidden via CSS [packages/wikisyntax/src/render.ts:31](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L31), preventing data leaks in downstream web payloads and API routes.

### DM-Only Blocks
`:::dm` blocks wrap lore meant solely for Dungeon Masters [docs/WIKI_SYNTAX.md:16](https://github.com/reeper316099/Worldloom/blob/main/docs/WIKI_SYNTAX.md#L16). When `hideDm` is true, these nodes are pruned during AST transformation.

```mermaid
graph TD
    sub1 ["Natural Language Space"]
    sub1 -->|":::spoiler{src='wn' at=120}"| A["Container Directive Node"]
    
    sub2 ["Code Entity Space"]
    A --> B["revealFromAttrs()"]
    B --> C["RenderOptions.isRevealed(reveal, key)"]
    C -->|False| D["Prune Node from AST"]
    C -->|True| E["Process Children & Render"]
    
    style B fill:none,stroke:#000,stroke-width:2px
    style C fill:none,stroke:#000,stroke-width:2px
    style D fill:none,stroke:#000,stroke-width:2px
```

Sources: `packages/wikisyntax/src/render.ts` [packages/wikisyntax/src/render.ts:87-92](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L87-L92), `docs/WIKI_SYNTAX.md` [docs/WIKI_SYNTAX.md:13-16](https://github.com/reeper316099/Worldloom/blob/main/docs/WIKI_SYNTAX.md#L13-L16)

---

## 4. Inline Widgets: Links, Citations, and Claims

Inline syntax elements are matched via regular expressions (`INLINE_RE`) within text nodes [packages/wikisyntax/src/render.ts:57](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L57) and expanded into structured HTML elements.

### Wikilinks (`[[...]]`)
Wikilinks support targets, labels, sections, and entity prefixes (e.g., `[[Page]]`, `[[Page|label]]`, `[[Page#Section]]`, `[[type:Character/Name]]`) [docs/WIKI_SYNTAX.md:7](https://github.com/reeper316099/Worldloom/blob/main/docs/WIKI_SYNTAX.md#L7). The `inlineNodes()` function parses the inner syntax using `parseLinkInner`, queries `resolveLink`, and constructs an anchor element (`<a>`) with classes such as `wikilink`, `redlink` (if missing), or `gated` [packages/wikisyntax/src/render.ts:106-123](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L106-L123).

### Citations (`{{src:...}}`)
Citations like `{{src: Web Novel ch 120}}` produce citation chips (`<span class="cite">`) and append the identifier to `RenderResult.citations` [packages/wikisyntax/src/render.ts:125-127](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L125-L127), [docs/WIKI_SYNTAX.md:11](https://github.com/reeper316099/Worldloom/blob/main/docs/WIKI_SYNTAX.md#L11).

### Claims (`{{claim:...}}...{{/claim}}`)
Claim tags track epistemic status (`confirmed`, `inferred`, `theory`, `retconned`) [packages/wikisyntax/src/render.ts:12-13](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L12-L13), [docs/WIKI_SYNTAX.md:12](https://github.com/reeper316099/Worldloom/blob/main/docs/WIKI_SYNTAX.md#L12). The `applyClaims()` function scans text nodes for open/close markers, extracts the inner text, checks if a citation is present, records the claim into `RenderResult.claims`, and wraps the content in a `<mark class="claim claim-{kind}">` element [packages/wikisyntax/src/render.ts:141-160](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L141-L160).

Sources: `packages/wikisyntax/src/render.ts` [packages/wikisyntax/src/render.ts:106-160](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L106-L160), `docs/WIKI_SYNTAX.md` [docs/WIKI_SYNTAX.md:7-12](https://github.com/reeper316099/Worldloom/blob/main/docs/WIKI_SYNTAX.md#L7-L12)

---

## 5. Block Widgets and Sanitization

Block-level directives manage page structure and layout insertion:
* `{{infobox}}`: Replaced by dynamic infobox generators supplied by the renderer options [docs/WIKI_SYNTAX.md:8](https://github.com/reeper316099/Worldloom/blob/main/docs/WIKI_SYNTAX.md#L8).
* `{{toc}}`: Generates a Table of Contents extracted from document headings [docs/WIKI_SYNTAX.md:9](https://github.com/reeper316099/Worldloom/blob/main/docs/WIKI_SYNTAX.md#L9).
* `{{embed: Page#Section}}`: Transcludes content from another page or section [docs/WIKI_SYNTAX.md:10](https://github.com/reeper316099/Worldloom/blob/main/docs/WIKI_SYNTAX.md#L10).

### Sanitization Pipeline
All rendered outputs pass through `rehype-sanitize` using a custom schema that extends `defaultSchema` [packages/wikisyntax/src/render.ts:6-7](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L6-L7), [packages/wikisyntax/src/render.ts:64-79](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L64-L79). Permitted tag names are expanded to include semantic tags like `span`, `div`, `nav`, `aside`, `section`, and `mark`, while attribute rules allow safe usage of `className`, `id`, and `data-*` attributes for styling and interactive behaviors [packages/wikisyntax/src/render.ts:67-78](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L67-L78). Raw HTML is stripped, and protocol filters neutralize XSS payloads [docs/WIKI_SYNTAX.md:19](https://github.com/reeper316099/Worldloom/blob/main/docs/WIKI_SYNTAX.md#L19).

Sources: `packages/wikisyntax/src/render.ts` [packages/wikisyntax/src/render.ts:1-7](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L1-L7), [packages/wikisyntax/src/render.ts:64-79](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L64-L79), `docs/WIKI_SYNTAX.md` [docs/WIKI_SYNTAX.md:8-19](https://github.com/reeper316099/Worldloom/blob/main/docs/WIKI_SYNTAX.md#L8-L19)
