<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/server/src/index.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/index.ts)
- [packages/shared/src/fields.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/fields.ts)
- [packages/shared/src/index.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/index.ts)
- [packages/shared/src/schemas.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts)

</details>



## Purpose and Scope

The `packages/shared` module provides the core data contracts, Zod validation schemas, and field coercion utilities used across both the Fastify backend (`packages/server`) and the React web UI (`apps/web`). By centralizing these definitions, Worldloom ensures strict type safety, runtime validation for incoming API payloads, and uniform handling of complex domain concepts such as spoiler gating reveals, dynamic entity fields, and multi-source reading progress.

Sources: `[packages/shared/src/index.ts:1-5](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/index.ts#L1-L5), [packages/shared/src/schemas.ts:1-10](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L1-L10)`

---

## Core Zod Models

The system architecture relies on Zod schemas to parse and validate JSON files stored on disk (via `packages/jsonstore`) as well as HTTP request bodies. The primary models include:

### World and Configuration Schemas
* **`WorldSchema`**: Defines the global parameters of a lore repository, including its schema version, unique synchronization identifier (`syncId`), display name, slug, description, theme, custom reading fonts, and references to continuities, sources, arcs, tier systems, and reading progress [packages/shared/src/schemas.ts:82-100](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L82-L100).
* **`ContinuitySchema` & `SourceSchema`**: Establish the structural timeline framework. Sources belong to specific continuities and track units of media (chapters, episodes, sessions) as well as optional integrations with external lore tracking tools [packages/shared/src/schemas.ts:13-42](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L13-L42).
* **`ArcSchema`**: Defines chronological narrative blocks with range mappings across sources [packages/shared/src/schemas.ts:44-51](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L44-L51).

### Reveal and Progress Schemas
* **`RevealSchema`**: Encapsulates spoiler gating rules. A reveal can be tied to a specific `sourceId` and unit number (`at`), or alternatively to an entire `arcId` [packages/shared/src/schemas.ts:7-10](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L7-L10).
* **`ProgressSchema`**: Stores the user's current consumption state across sources, active arc checkpoints, revealed items, and the `impliedFloor` calculation strategy (`conservative` vs `full`) [packages/shared/src/schemas.ts:71-80](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L71-L80).

### Entities and Pages
* **`EntityTypeSchema` & `FieldDefSchema`**: Define custom entity structures (such as characters, locations, or items) with customizable fields, types, and default reveals [packages/shared/src/schemas.ts:106-130](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L106-L130).
* **`PageMetaSchema` & `PageCreateSchema`**: Represent markdown frontmatter metadata for lore pages, including identity tags, categories, custom fields record, application scoping (`appliesTo`), DM-only visibility flags, and revision timestamps [packages/shared/src/schemas.ts:138-174](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L138-L174).

```mermaid
graph TD
    WS["WorldSchema"] --> CS["ContinuitySchema"]
    WS --> SS["SourceSchema"]
    WS --> AS["ArcSchema"]
    WS --> TS["TierSystemSchema"]
    WS --> PS["ProgressSchema"]
    PS --> RS["RevealSchema"]
    
    ETS["EntityTypeSchema"] --> FDS["FieldDefSchema"]
    FDS --> RS
    
    PMS["PageMetaSchema"] --> RS
    PMS --> ETS
    
    classDef default stroke:#000,fill:#fff;
```
*Sources: `[packages/shared/src/schemas.ts:7-189](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L7-L189)`*

---

## Field Type System and Coercion

Worldloom supports extensible custom field types attached to entity definitions. The field type system is implemented in `packages/shared/src/fields.ts` and handles validation, type coercion, and container structures (such as per-continuity values or reveal wrappers).

### Supported Field Types
The `FieldTypes` constant array enumerates all supported field categories:
```typescript
['text', 'longtext', 'number', 'select', 'multiselect', 'boolean', 'date', 'inWorldDate', 'relation', 'tier', 'stat', 'image', 'url', 'source', 'arc']
```
Sources: `[packages/shared/src/schemas.ts:102-105](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L102-L105)`

### Coercion Engine (`coerceField` / `coerceFields`)
The `coerceField` function accepts a `FieldDef` and a raw input value, returning a strictly typed and validated output [packages/shared/src/fields.ts:8-47](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/fields.ts#L8-L47). 

1. **Wrapped Values**: If an input is structured as an object containing `{ value, reveal, byContinuity }`, the coercion engine recursively processes the inner value and continuity mapping dictionaries [packages/shared/src/fields.ts:10-16](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/fields.ts#L10-L16).
2. **Collections (`multiselect`, multiple `relation`)**: Coerces comma-separated strings or arrays into validated string arrays, verifying options against `def.options` where applicable [packages/shared/src/fields.ts:17-23](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/fields.ts#L17-L23).
3. **Numerics (`number`, `stat`)**: Parses strings/numbers into finite numbers and checks against `def.max` thresholds, throwing a `FieldError` if invalid [packages/shared/src/fields.ts:25-31](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/fields.ts#L25-L31).
4. **Booleans**: Coerces explicit booleans as well as string representations such as `'true'`, `'yes'`, or `'1'` [packages/shared/src/fields.ts:32-36](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/fields.ts#L32-L36).
5. **Select Options**: Validates input against allowed `def.options` lists [packages/shared/src/fields.ts:37-41](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/fields.ts#L37-L41).

```mermaid
graph TD
    Input["RawInputData"] --> CheckWrapped{"Is Wrapped Object?"}
    CheckWrapped -- Yes --> CoerceInner["Recursive Coercion of value / byContinuity"]
    CheckWrapped -- No --> CheckType{"Field Type Definition"}
    
    CheckType -- "number / stat" --> ParseNum["Number.parse & max check"]
    CheckType -- "boolean" --> ParseBool["Boolean parsing / regex"]
    CheckType -- "multiselect / relation" --> ParseArray["Array / comma split parsing"]
    CheckType -- "select" --> ParseSelect["Option inclusion validation"]
    CheckType -- "text / other" --> ParseStr["String conversion"]
    
    ParseNum --> Output["Coerced Validated Value"]
    ParseBool --> Output
    ParseArray --> Output
    ParseSelect --> Output
    ParseStr --> Output
    CoerceInner --> Output

    classDef default stroke:#000,fill:#fff;
```
*Sources: `[packages/shared/src/fields.ts:8-58](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/fields.ts#L8-L58)`*

---

## Schema-to-Code Mapping Bridge

To bridge natural language concepts (such as user lore definitions, UI forms, and file structures) to code execution entities, the following mapping links user-facing abstractions directly to their runtime representations:

```mermaid
graph LR
    NL1["World Repository Configuration"] --> Code1["WorldSchema (packages/shared/src/schemas.ts)"]
    NL2["Markdown Frontmatter / Page Meta"] --> Code2["PageMetaSchema (packages/shared/src/schemas.ts)"]
    NL3["Entity Field Configuration"] --> Code3["FieldDefSchema & FieldTypes (packages/shared/src/schemas.ts)"]
    NL4["Field Form Input Validation"] --> Code4["coerceField & coerceFields (packages/shared/src/fields.ts)"]
    NL5["Spoiler Gating Criteria"] --> Code5["RevealSchema (packages/shared/src/schemas.ts)"]

    classDef default stroke:#000,fill:#fff;
```
*Sources: `[packages/shared/src/schemas.ts:1-189](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L1-L189), [packages/shared/src/fields.ts:1-58](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/fields.ts#L1-L58)`*
