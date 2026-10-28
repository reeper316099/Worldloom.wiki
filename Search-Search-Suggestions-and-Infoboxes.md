<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/DATA_FORMAT.md](https://github.com/reeper316099/Worldloom/blob/main/docs/DATA_FORMAT.md)
- [packages/server/src/assets.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/assets.ts)
- [packages/server/src/errors.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/errors.ts)
- [packages/server/src/infobox.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/infobox.ts)
- [packages/server/src/search.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/search.ts)
- [packages/server/src/seed.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/seed.ts)

</details>



## Purpose and Scope
This page covers the implementation details of full-text search indexing, query parsing, autocomplete suggestion mechanisms, infobox construction with spoiler gating, and default entity type seeding within the `@worldloom/server` package. These subsystems bridge stored Markdown files, schema definitions, and client-facing query tools.

---

## 1. Search Indexing and Querying (`search.ts`)

The search subsystem uses `minisearch` to maintain an in-memory inverted index of world pages `[packages/server/src/search.ts:1-77](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/search.ts#L1-L77)`. 

### Search Documents and Indexing

Each indexed document is represented by the `SearchDoc` interface, aggregating core metadata, aliases, headings, body text, tags, entity types, publication status, applicable continuities, and source associations `[packages/server/src/search.ts:3-14]`.

```ts
export interface SearchDoc {
  id: string;
  title: string;
  aliases: string;
  headings: string;
  body: string;
  tags: string;
  type: string;
  status: string;
  appliesTo: string[] | 'all';
  sources: string;
}
```

The `SearchIndex` class wraps `MiniSearch`, configuring field boosting (`title: 10`, `aliases: 8`, `headings: 3`, `tags: 2`, `body: 1`), prefix searching, fuzzy matching (`0.2`), and conjunction (`AND`) combination `[packages/server/src/search.ts:37-46]`. Pages are added or updated via `upsert()` and discarded via `remove()` `[packages/server/src/search.ts:50-59]`.

### Query Parsing and Filters

The `parseQuery()` function extracts structured filter keys (`type`, `tag`, `cont`, `status`, `src`) from free-text search queries (e.g., `type:character tag:protagonist name`) while leaving the remaining string for full-text matching `[packages/server/src/search.ts:25-35]`. 

The `SearchIndex.search()` method applies these filters post-retrieval or during search execution via MiniSearch's filter callback, enforcing multi-criteria rules across tags, types, continuities, and source references before returning sorted matches with scores `[packages/server/src/search.ts:64-76]`.

Snippet generation is handled by `snippet()`, which strips wikilink and markdown formatting, locates matching search terms within the plain-text body, and extracts a context window around the first hit `[packages/server/src/search.ts:80-87]`.

Diagram: Search Indexing and Query Flow
```mermaid
graph TD
  PageFiles["Markdown Page Files"] -->|Ingest| SearchIndex["SearchIndex Class"]
  SearchIndex --> MiniSearch["MiniSearch Instance"]
  UserQuery["Raw Query String"] -->|parseQuery| ParsedQuery["{ text, filters }"]
  ParsedQuery --> SearchExec["SearchIndex.search()"]
  MiniSearch --> SearchExec
  SearchExec --> FilteredHits["Filtered & Scored Hits"]
  FilteredHits --> SnippetGen["snippet() Context Window"]
```
Sources: `[packages/server/src/search.ts:1-87](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/search.ts#L1-L87)`

---

## 2. Suggest and Autocomplete

Autocomplete and suggestion features leverage the underlying prefix-matching capabilities of `SearchIndex` (`prefix: true`) configured in `[packages/server/src/search.ts:44]`. When users type queries or construct wikilinks in the editor interface, search fragments are processed through `parseQuery()` to scope suggestions by entity type or tag if explicit filters are specified (`[packages/server/src/search.ts:25-35](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/search.ts#L25-L35)`). The matching records are ranked by boost weights assigned to titles and aliases (`[packages/server/src/search.ts:44](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/search.ts#L44)`).

Sources: `[packages/server/src/search.ts:37-77](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/search.ts#L37-L77)`

---

## 3. Infobox Construction and Resolution (`infobox.ts`)

Infoboxes dynamically aggregate page attributes based on the entity's `EntityType` schema, resolving field values across continuities and enforcing visibility checks `[packages/server/src/infobox.ts:1-83]`.

### Field Resolution and Gating

The `resolveField()` function inspects wrapped field values (which may contain per-continuity overrides or visibility rules) and verifies whether the current `Viewer` context has permission to view the field via `revealOk()` `[packages/server/src/infobox.ts:31-47]`. If gated, the value is masked with `???` and flagged as hidden `[packages/server/src/infobox.ts:60]`.

```ts
export function resolveField(raw: unknown, continuity: string | undefined, v: Viewer, key: string) {
  let value = raw;
  let reveal: Reveal | undefined;
  if (isWrapped(raw)) {
    reveal = raw.reveal;
    value = raw.value;
    if (raw.byContinuity) {
      const pick = continuity !== undefined && continuity in raw.byContinuity ? raw.byContinuity[continuity] : raw.value;
      if (isWrapped(pick)) {
        reveal = pick.reveal ?? reveal;
        value = pick.value;
      } else value = pick;
    }
  }
  const ok = revealOk(v, reveal, `field:${key}`);
  return { value: ok ? value : undefined, hidden: !ok };
}
```

### Infobox Building and HTML Rendering

* `buildInfobox()`: Merges schema-defined field definitions (`EntityType['fields']`) with extra un-schematized page fields, checks field visibility, and returns a structured `Infobox` object containing rows, title, entity type, and optional image reference `[packages/server/src/infobox.ts:49-65]`.
* `infoboxHtml()`: Serializes an `Infobox` structure into trusted HTML strings (`<aside class="infobox">`), utilizing a callback link generator to transform relation fields into interactive anchor tags `[packages/server/src/infobox.ts:70-83]`.

Diagram: Infobox Construction Pipeline
```mermaid
graph TD
  PageData["Page Frontmatter Fields"] --> BuildInfobox["buildInfobox()"]
  EntityTypeSchema["EntityType Field Definitions"] --> BuildInfobox
  BuildInfobox --> ResolveField["resolveField()"]
  ViewerContext["Viewer & Continuity Context"] --> ResolveField
  ResolveField -->|Gated?| MaskedValue["Masked '???' (Hidden)"]
  ResolveField -->|Allowed?| RawValue["Resolved Field Value"]
  MaskedValue --> InfoboxObj["Infobox Structure"]
  RawValue --> InfoboxObj
  InfoboxObj --> InfoboxHtml["infoboxHtml()"]
  InfoboxHtml --> TrustedHTML["<aside class='infobox'>"]
```
Sources: `[packages/server/src/infobox.ts:1-83](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/infobox.ts#L1-L83)`

---

## 4. Seed Data and Default Entity Types (`seed.ts`)

Worldloom initializes new worlds with a baseline set of default entity types defined in `seed.ts` `[packages/server/src/seed.ts:1-77]`. 

The helper function `f()` standardizes the creation of `FieldDef` objects with minimal boilerplate `[packages/server/src/seed.ts:3-10]`. The `defaultEntityTypes()` function returns standard domain schemas for core lore structures:

1. **Character**: Includes fields for species, status (per-continuity select), first appearance, affiliations, allies, abilities, and tier (`[packages/server/src/seed.ts:14-29]`).
2. **Faction**: Includes kind, leaders, and territory relations (`[packages/server/src/seed.ts:31-41]`).
3. **Location**: Includes kind and regional hierarchy relations (`[packages/server/src/seed.ts:43-49]`).
4. **Ability**: Includes kind, tier, and cost/limits (`[packages/server/src/seed.ts:51-57]`).
5. **Item**: Includes owners and tier (`[packages/server/src/seed.ts:59-65]`).
6. **Concept**: Un-fielded conceptual entry (`[packages/server/src/seed.ts:66]`).
7. **Event**: Includes in-world date tracking (`when`) and participant relations (`[packages/server/src/seed.ts:67-75]`).

Sources: `[packages/server/src/seed.ts:1-76](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/seed.ts#L1-L76)`
