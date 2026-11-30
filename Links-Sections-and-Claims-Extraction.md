# Links, Sections and Claims Extraction

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [go/internal/wikisyntax/links.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/links.go)
- [go/internal/wikisyntax/parity_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/parity_test.go)
- [go/internal/wikisyntax/wikisyntax_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/wikisyntax_test.go)

</details>



## Purpose and Scope
This page details the implementation of the wiki syntax engine's link management, section parsing, and link extraction/rewriting utilities located in [go/internal/wikisyntax/links.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/links.go). These core primitives are responsible for identifying, parsing, rewriting, and extracting structural components (such as wikilinks and markdown sections) from narrative text while protecting code blocks from false matches. They are heavily utilized across page renames, export flattening, dependency tracking, and health reports, with rigorous parity tests against the TypeScript renderer ([go/internal/wikisyntax/parity_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/parity_test.go)).

---

## 1. The `WikiLink` Model & Parsing Pipeline

The extraction engine normalizes all variations of Worldloom internal links into a standard `WikiLink` struct [go/internal/wikisyntax/links.go:12-21](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/links.go#L12-L21). 

```go
type WikiLink struct {
	Raw     string `json:"raw"`
	Name    string `json:"name"`
	Type    string `json:"type,omitempty"`
	Section string `json:"section,omitempty"`
	Label   string `json:"label,omitempty"`
	HasLbl  bool   `json:"-"`
	Start   int    `json:"start"`
	End     int    `json:"end"`
}
```

To prevent false positives inside code examples or technical documentation, the pipeline first masks all fenced code blocks and inline code spans using `MaskCode()` [go/internal/wikisyntax/links.go:68-138](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/links.go#L68-L138). This replaces characters inside code fences (` ``` ` or ` ~~~ `) and backtick code spans with whitespace characters of identical length, preserving byte offsets [go/internal/wikisyntax/links.go:68-138](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/links.go#L68-L138).

```mermaid
graph TD
    NaturalLanguageSource["NaturalLanguageSource"] --> MaskCode["go/internal/wikisyntax/links.go:MaskCode()"]
    MaskCode --> ExtractLinks["go/internal/wikisyntax/links.go:ExtractLinks()"]
    ExtractLinks --> ParseLinkInner["go/internal/wikisyntax/links.go:ParseLinkInner()"]
    ParseLinkInner --> WikiLink["go/internal/wikisyntax/links.go:WikiLink"]
```
*Sources: [go/internal/wikisyntax/links.go:12-138](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/links.go#L12-L138)*

The inner content of a link (`[[target|label]]`) is parsed by `ParseLinkInner`, which handles:
* Pipe separation for custom display labels [go/internal/wikisyntax/links.go:27-31](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/links.go#L27-L31).
* Hash separation for section anchors (`[[Page#Section]]`) [go/internal/wikisyntax/links.go:33-36](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/links.go#L33-L36).
* Type disambiguation prefixes (`[[type:Character/Name]]`) [go/internal/wikisyntax/links.go:37-42](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/links.go#L37-L42).

---

## 2. Link Extraction and Rewriting

### Extraction
`ExtractLinks` scans the code-masked source text for `[ and ]` delimiters [go/internal/wikisyntax/links.go:167-192](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/links.go#L167-L192). For every valid match, it computes the absolute start and end byte offsets relative to the *original* unmasked source string, ensuring that subsequent link rewriting operations can perform precise string splicing.

### Rewriting
`RewriteLinks` allows callers to supply a mapper function `fn(l: WikiLink) *LinkChange` that returns partial replacement fields [go/internal/wikisyntax/links.go:194-235](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/links.go#L194-L235). If a link requires modification, the function reconstructs the document by stitching together unchanged segments with formatted replacements via `FormatLink`, returning the updated source string and a mutation counter (`changed`).

```mermaid
graph TD
    SourceDocument["SourceDocument"] --> ExtractLinks["go/internal/wikisyntax/links.go:ExtractLinks()"]
    ExtractLinks --> CallbackFn["LinkChange: fn(l: WikiLink)"]
    CallbackFn --> FormatLink["go/internal/wikisyntax/links.go:FormatLink()"]
    FormatLink --> ReconstructedSourceString["ReconstructedSourceString"]
```
*Sources: [go/internal/wikisyntax/links.go:167-235](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/links.go#L167-L235)*

---

## 3. Section and Claim Extraction

### Section Extraction
`ExtractSection` isolates the markdown content underneath a specific heading title [go/internal/wikisyntax/links.go:237-255](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/links.go#L237-L255). 
1. It masks code blocks and matches all markdown headers using a multiline regular expression `headingRe` [go/internal/wikisyntax/links.go:237-242](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/links.go#L237-L242).
2. It locates the target heading (case-insensitive, trimmed) [go/internal/wikisyntax/links.go:243-247](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/links.go#L243-L247).
3. It identifies the next heading of equal or higher level (smaller or equal number of `#` characters) to determine the boundary [go/internal/wikisyntax/links.go:248-254](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/links.go#L248-L254).
4. It returns the markdown text falling between the start and end boundaries [go/internal/wikisyntax/links.go:237-255](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/links.go#L237-L255).

### Claim and Citation Extraction
Within the broader rendering pipeline ([go/internal/wikisyntax](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax)), structured claim directives (`{{claim: kind}}...{{/claim}}`) and citations (`{{src:...}}`) are parsed and extracted alongside links [go/internal/wikisyntax/wikisyntax_test.go:123-139](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/wikisyntax_test.go#L123-L139). The engine extracts claim types (such as `theory`, `confirmed`, `inferred`, `retconned`), strips nested markup, and resolves embedded citations into structured `Claim` records used by health checking and verification systems.

```mermaid
graph TD
    PageMarkdown["PageMarkdown"] --> RenderPipeline["go/internal/wikisyntax:Render()"]
    RenderPipeline --> ExtractClaims["Claim Directives & Citations"]
    ExtractClaims --> StripMarkup["Strip Markup & Wikilinks"]
    StripMarkup --> ClaimRecordArray["ClaimRecordArray"]
```
*Sources: [go/internal/wikisyntax/wikisyntax_test.go:123-139](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/wikisyntax_test.go#L123-L139)*

---

## 4. Parity Testing and Downstream Consumers

To ensure behavioral parity with the original TypeScript implementation, the Go package maintains comprehensive test suites, including `TestParityWithTypeScript` which loads fixtures from [go/internal/wikisyntax/testdata/ts-render.json](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/testdata/ts-render.json) [go/internal/wikisyntax/parity_test.go:35-85](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/parity_test.go#L35-L85).

| Consumer / Test Module | Function Used | Purpose |
| :--- | :--- | :--- |
| [go/internal/wikisyntax/parity_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/parity_test.go) | `Render`, `Redact`, `ExtractLinks` | Validates full AST rendering, heading extraction, link lists, claims, and redaction against TypeScript reference output. |
| Server Page Rename / Refactoring | `RewriteLinks`, `ExtractLinks` | Automatically updates inbound and outbound page references when a page is renamed or its slug changes. |
| Health Reporting / Linters | `ExtractSection`, `ExtractLinks` | Audits narrative pages for unconfirmed theories lacking citations or scans specific lore sections for consistency checks. |

*Sources: [go/internal/wikisyntax/links.go:1-255](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/links.go#L1-L255), [go/internal/wikisyntax/parity_test.go:35-85](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/parity_test.go#L35-L85), [go/internal/wikisyntax/wikisyntax_test.go:34-151](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/wikisyntax_test.go#L34-L151)*

---
