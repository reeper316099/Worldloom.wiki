<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/jsonstore/src/watcher.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/watcher.ts)
- [packages/jsonstore/test/jsonstore.test.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/test/jsonstore.test.ts)
- [packages/server/src/transfer.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/transfer.ts)
- [packages/server/test/transfer.test.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/transfer.test.ts)
- [packages/wikisyntax/src/links.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/links.ts)
- [packages/wikisyntax/test/wikisyntax.test.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/test/wikisyntax.test.ts)

</details>



## Purpose and Scope
This page details the implementation of the wiki syntax engine's link management, section parsing, and claim extraction utilities located in `packages/wikisyntax/src/links.ts`. These core primitives are responsible for identifying, parsing, rewriting, and extracting structural components (such as wikilinks, markdown sections, and annotation claims) from narrative text while protecting code blocks from false matches. They are heavily utilized across page renames, export flattening, dependency tracking, and health reports.

---

## 1. The `WikiLink` Model & Parsing Pipeline

The extraction engine normalizes all variations of Worldloom internal links into a standard `WikiLink` interface [packages/wikisyntax/src/links.ts:1-12]. 

```typescript
export interface WikiLink {
  raw: string;
  name: string;
  type?: string;
  section?: string;
  label?: string;
  start: number;
  end: number;
}
```

To prevent false positives inside code examples or technical documentation, the pipeline first masks all code blocks and inline code using `maskCode()` [packages/wikisyntax/src/links.ts:18-21]. This replaces characters inside code fences (`FENCE`) and backticks (`INLINE`) with whitespace characters of identical length, preserving character offsets [packages/wikisyntax/src/links.ts:14-16].

```mermaid
graph TD
    sub52[""NaturalLanguageSource""] --> mask[""packages/wikisyntax/src/links.ts:maskCode()""]
    mask --> regex[""packages/wikisyntax/src/links.ts:WIKILINK_RE""]
    regex --> inner[""packages/wikisyntax/src/links.ts:parseLinkInner()""]
    inner --> struct[""packages/wikisyntax/src/links.ts:WikiLink""]
```
*Sources: `packages/wikisyntax/src/links.ts:1-62`*

The inner content of a link (`[[target|label]]`) is parsed by `parseLinkInner`, which handles:
* Pipe separation for custom display labels [packages/wikisyntax/src/links.ts:24-26].
* Hash separation for section anchors (`[[Page#Section]]`) [packages/wikisyntax/src/links.ts:29-33].
* Type disambiguation prefixes (`[[type:Character/Name]]`) [packages/wikisyntax/src/links.ts:34-39].

---

## 2. Link Extraction and Rewriting

### Extraction
`extractLinks` scans the code-masked source text using a global regular expression `WIKILINK_RE` [packages/wikisyntax/src/links.ts:49-62]. For every match, it computes the absolute start and end offsets relative to the *original* unmasked source string, ensuring that subsequent link rewriting operations can perform precise string splicing.

### Rewriting
`rewriteLinks` allows callers to supply a mapper function `fn(l: WikiLink)` that returns partial replacement fields [packages/wikisyntax/src/links.ts:68-86]. If a link requires modification, the function reconstructs the document by stitching together unchanged segments with formatted replacements, returning the updated source string and a mutation counter (`changed`).

```mermaid
graph TD
    orig[""SourceDocument""] --> ext[""packages/wikisyntax/src/links.ts:extractLinks()""]
    ext --> mapper[""CallbackFn: fn(l: WikiLink)""]
    mapper --> fmt[""packages/wikisyntax/src/links.ts:formatLink()""]
    fmt --> splice[""ReconstructedSourceString""]
```
*Sources: `packages/wikisyntax/src/links.ts:52-86`*

---

## 3. Section and Claim Extraction

### Section Extraction
`extractSection` isolates the markdown content underneath a specific heading title [packages/wikisyntax/src/links.ts:88-99]. 
1. It masks code blocks and matches all markdown headers using a multiline regular expression [packages/wikisyntax/src/links.ts:90-91].
2. It locates the target heading (case-insensitive) [packages/wikisyntax/src/links.ts:92-93].
3. It identifies the next heading of equal or higher level (smaller or equal number of `#` characters) to determine the boundary [packages/wikisyntax/src/links.ts:95-97].
4. It returns the trimmed markdown text falling between the start and end boundaries [packages/wikisyntax/src/links.ts:98].

### Claim Extraction
`extractClaims` scans narrative text for structured claim directives (`{{claim: kind}}...{{/claim}}`) [packages/wikisyntax/src/links.ts:101-111]. It supports four primary claim kinds: `confirmed`, `inferred`, `theory`, and `retconned` [packages/wikisyntax/src/links.ts:101]. 

```mermaid
graph TD
    docBody[""PageMarkdown""] --> scan[""packages/wikisyntax/src/links.ts:extractClaims()""]
    scan --> reg[""packages/wikisyntax/src/links.ts:CLAIM_RE""]
    reg --> sanitize[""StripMarkupAndWikilinks""]
    sanitize --> checkCite[""DetectCitation: {{src:...}}""]
    checkCite --> output[""ClaimRecordArray""]
```
*Sources: `packages/wikisyntax/src/links.ts:101-111`*

For each extracted claim, the utility:
* Strips nested markup and converts wikilinks to their display text or raw name [packages/wikisyntax/src/links.ts:106-107].
* Inspects whether the claim block carries an embedded citation using `{{src:...}}` [packages/wikisyntax/src/links.ts:108].
* Returns a lightweight array containing the claim kind, plain text representation, and citation status, which is heavily relied upon by health reporting engines [packages/wikisyntax/src/links.ts:103-109].

---

## 4. Downstream Consumers

These utility functions serve as foundational building blocks for higher-level features across the server and frontend packages:

| Consumer Module | Function Used | Purpose |
| :--- | :--- | :--- |
| `packages/server/src/transfer.ts` | `extractLinks`, `parseLinkInner` | Flattens hidden or gated links during export so that unrevealed page titles do not leak to unauthorized viewers [packages/server/src/transfer.ts:15-30]. |
| `packages/server/src/repo.ts` | `rewriteLinks` | Automatically updates inbound and outbound page references when a page is renamed or its slug changes. |
| Health Reporting / Linters | `extractClaims`, `extractSection` | Audits narrative pages for unconfirmed theories lacking citations or scans specific lore sections for consistency checks. |

*Sources: `packages/wikisyntax/src/links.ts:1-112`, `packages/server/src/transfer.ts:15-30`*
