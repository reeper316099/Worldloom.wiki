# Search, Search Suggestions, and Infoboxes

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [go/internal/server/data/default-types.json](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/data/default-types.json)
- [go/internal/server/infobox.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/infobox.go)
- [go/internal/server/search.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/search.go)

</details>



## Purpose and Scope
This page covers the implementation details of full-text search indexing, query parsing, autocomplete suggestion mechanisms, infobox construction with spoiler gating, and default entity type seeding within the [go/internal/server](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server) package. These subsystems bridge stored Markdown files, schema definitions, and client-facing query tools in the Go backend.

---

## 1. Search Indexing and Querying (`search.go`)

The search subsystem implements a custom in-memory BM25+ inverted index in Go ([go/internal/server/search.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/search.go)) designed to mirror the behavior and scoring of MiniSearch 7 ($k=1.2, b=0.7, d=0.5$) [go/internal/server/search.go:1-120](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/search.go#L1-L120).

### Search Documents and Indexing

Each indexed document is represented by the `SearchDoc` struct, aggregating core metadata, aliases, headings, body text, tags, entity types, publication status, sources, and applicable continuities [go/internal/server/search.go:13-17](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/search.go#L13-L17).

```go
type SearchDoc struct {
	ID, Title, Aliases, Headings, Body, Tags, Type, Status, Sources string
	AppliesTo                                                       shared.AppliesTo
}
```

The `SearchIndex` struct maintains maps for documents, terms, term frequencies across fields (title, aliases, headings, body, tags), and field boosts (`title: 10`, `aliases: 8`, `headings: 3`, `tags: 2`, `body: 1`) [go/internal/server/search.go:97-116](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/search.go#L97-L116). Pages are indexed via `Upsert()` and removed via `Remove()` [go/internal/server/search.go:124-181](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/search.go#L124-L181).

### Query Parsing and Filters

The `ParseQuery()` function extracts structured filter operators (`type`, `tag`, `cont`, `status`, `src`) from free-text search queries (e.g., `type:character tag:protagonist name`) while leaving the remaining string for full-text matching [go/internal/server/search.go:22-45](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/search.go#L22-L45). 

```go
var opRe = regexp.MustCompile(`(?i)\b(type|tag|cont|status|src):("[^"]+"|\S+)`)

func ParseQuery(q string) (string, SearchFilters) {
    // ...
}
```

Diagram: Search Indexing and Query Flow
```mermaid
graph TD
  PageFiles["Markdown Page Files"] -->|Ingest| SearchIndex["SearchIndex Struct"]
  SearchIndex --> InvertedIndex["Inverted Term Maps"]
  UserQuery["Raw Query String"] -->|ParseQuery| ParsedQuery["SearchFilters & Cleaned Text"]
  ParsedQuery --> SearchExec["SearchIndex pass() & expand()"]
  InvertedIndex --> SearchExec
  SearchExec --> FilteredHits["Filtered & Scored SearchHits"]
```
Sources: [go/internal/server/search.go:1-261](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/search.go#L1-L261)

---

## 2. Suggest and Autocomplete

Autocomplete and suggestion features leverage the underlying term expansion and prefix-matching capabilities of `SearchIndex` (`expand()`) [go/internal/server/search.go:218-248](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/search.go#L218-L248). When users type queries or construct wikilinks in the editor interface, search fragments are processed through `ParseQuery()` to scope suggestions by entity type or tag if explicit filters are specified [go/internal/server/search.go:22-45](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/search.go#L22-L45). Matching records are ranked by term frequency and field boost weights assigned to titles and aliases [go/internal/server/search.go:97-99](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/search.go#L97-L99).

Sources: [go/internal/server/search.go:218-248](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/search.go#L218-L248)

---

## 3. Infobox Construction and Resolution (`infobox.go`)

Infoboxes dynamically aggregate page attributes based on the entity's `EntityType` schema, resolving field values across continuities and enforcing visibility checks [go/internal/server/infobox.go:1-114](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/infobox.go#L1-L114).

### Field Resolution and Gating

The `resolveField()` function inspects wrapped field values (which may contain per-continuity overrides or visibility rules) and verifies whether the current `Viewer` context has permission to view the field via `revealOk()` [go/internal/server/infobox.go:50-76](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/infobox.go#L50-L76). If gated, the value is masked and flagged as hidden [go/internal/server/infobox.go:106-107](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/infobox.go#L106-L107).

```go
func resolveField(raw any, continuity string, v Viewer, key string) (value any, hidden bool) {
	value = raw
	var reveal *shared.Reveal
	if w, ok := wrappedOf(raw); ok {
		reveal = revealFrom(w["reveal"])
		value = w["value"]
		// continuity overrides...
	}
	if !revealOk(v, reveal, "field:"+key) {
		return nil, true
	}
	return value, false
}
```

### Infobox Building and HTML Rendering

* `buildInfobox()`: Merges schema-defined field definitions (`EntityType.Fields`) with extra un-schematized page fields, checks field visibility, and returns a structured `Infobox` object containing rows, title, entity type, and optional image reference [go/internal/server/infobox.go:80-114](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/infobox.go#L80-L114).
* `infoboxHTML()`: Serializes an `Infobox` structure into trusted HTML strings (`<aside class="infobox">`), utilizing a callback link generator to transform relation fields into interactive anchor tags [go/internal/server/infobox.go:162-192](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/infobox.go#L162-L192).

Diagram: Infobox Construction Pipeline
```mermaid
graph TD
  PageData["Page.Fields Map"] --> buildInfobox["buildInfobox()"]
  EntityTypeSchema["EntityType.Fields Definitions"] --> buildInfobox
  buildInfobox --> resolveField["resolveField()"]
  ViewerContext["Viewer & Continuity Context"] --> resolveField
  resolveField -->|Gated?| MaskedValue["Masked '???' (Hidden Row)"]
  resolveField -->|Allowed?| RawValue["Resolved Field Value"]
  MaskedValue --> InfoboxStruct["Infobox Struct"]
  RawValue --> InfoboxStruct
  InfoboxStruct --> infoboxHTML["infoboxHTML()"]
  infoboxHTML --> TrustedHTML["<aside class='infobox'>"]
```
Sources: [go/internal/server/infobox.go:1-192](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/infobox.go#L1-L192)

---

## 4. Default Entity Types and Pack Data (`default-types.json`)

Worldloom initializes new worlds with a baseline set of default entity types defined in [go/internal/server/data/default-types.json](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/data/default-types.json) [go/internal/server/data/default-types.json:1-205](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/data/default-types.json#L1-L205). 

The default dataset provides standard domain schemas for core lore structures:

1. **Character**: Includes fields for species, status (per-continuity select), first appearance, affiliations, allies, abilities, and tier with standard body template containing `{{infobox}}` [go/internal/server/data/default-types.json:2-66](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/data/default-types.json#L2-L66).
2. **Faction**: Includes kind, leaders, and territory relations [go/internal/server/data/default-types.json:67-99](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/data/default-types.json#L67-L99).
3. **Location**: Includes kind and regional hierarchy relations [go/internal/server/data/default-types.json:100-122](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/data/default-types.json#L100-L122).
4. **Ability**: Includes kind, tier, and cost/limits [go/internal/server/data/default-types.json:123-149](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/data/default-types.json#L123-L149).
5. **Item**: Includes owners and tier [go/internal/server/data/default-types.json:150-173](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/data/default-types.json#L150-L173).
6. **Concept**: Un-fielded conceptual entry [go/internal/server/data/default-types.json:174-181](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/data/default-types.json#L174-L181).
7. **Event**: Includes in-world date tracking (`when`) and participant relations [go/internal/server/data/default-types.json:182-204](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/data/default-types.json#L182-L204).

Sources: [go/internal/server/data/default-types.json:1-205](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/data/default-types.json#L1-L205)

---
