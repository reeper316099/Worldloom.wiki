# Shared Schemas and Field Types

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/go-port/phase-1-core.md](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-1-core.md)
- [go/internal/shared/schemas.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go)

</details>



## Purpose and Scope

The [go/internal/shared](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared) package provides the core data structures, validation rules, JSON serialization handlers, field-type coercion, slug generation, and spoiler reveal evaluators for Worldloom's Go backend ([go/internal/server](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server)) and desktop shell ([go/desktop](https://github.com/reeper316099/Worldloom/blob/main/go/desktop)). Originally written in TypeScript with Zod schemas, the shared domain logic was ported to Go during Phase 1 of the Go migration, providing native validation, high performance, and zero runtime dependencies.

Sources: [docs/go-port/phase-1-core.md:1-7](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-1-core.md#L1-L7), [go/internal/shared/schemas.go:1-12](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L1-L12)

---

## Core Go Models (`schemas.go`)

The [go/internal/shared/schemas.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go) file defines the Go structs and validation/normalization methods corresponding to the world repository domain models. These models replace the previous TypeScript Zod schemas while maintaining exact data layout and validation fidelity.

### Primary Domain Structs
* **`World`**: Global configuration of a lore repository, including schema version, synchronization ID (`SyncID`), display name, slug, description, themes, continuities, sources, arcs, tier systems, and reading progress [go/internal/shared/schemas.go:1-100](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L1-L100).
* **`Continuity` & `Source`**: Structural timeline frameworks. Sources belong to specific continuities and track units of media (chapters, episodes, sessions) as well as optional external tool links [go/internal/shared/schemas.go:96-177](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L96-L177).
* **`Arc`**: Chronological narrative blocks with range mappings across sources [go/internal/shared/schemas.go:184-206](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L184-L206).
* **`Reveal`**: Spoiler gating rules supporting either a specific `SourceID` and numeric position `At`, or an `ArcID`. It implements custom `MarshalJSON` and `UnmarshalJSON` to handle polymorphic JSON payloads [go/internal/shared/schemas.go:52-92](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L52-L92).
* **`Progress`**: User consumption state across sources and active arc checkpoints [go/internal/shared/schemas.go:252-254](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L252-L254).

```mermaid
graph TD
    WS["World"] --> CS["Continuity"]
    WS --> SS["Source"]
    WS --> AS["Arc"]
    WS --> TS["TierSystem"]
    WS --> PS["Progress"]
    PS --> RS["Reveal"]
    
    ETS["EntityType"] --> FDS["FieldDef"]
    FDS --> RS
    
    PMS["PageMeta"] --> RS
    PMS --> ETS
    
    classDef default stroke:#000,fill:#fff;
```
*Sources: [go/internal/shared/schemas.go:52-254](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L52-L254)*

---

## Field Type System and Coercion (`fields.go`)

Worldloom supports extensible custom field types attached to entity definitions. The field type system is implemented in [go/internal/shared/fields.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/fields.go) and handles input sanitization, type coercion, and container structures (such as per-continuity values or reveal wrappers).

### Coercion Engine
The field coercion engine processes raw API or form input and coerces it into typed Go structures according to the field definition (`FieldDef`):
1. **Wrapped Values**: Handles inputs structured as objects containing `{ value, reveal, byContinuity }`, recursively processing inner values and continuity dictionaries.
2. **Collections (`multiselect`, multiple `relation`)**: Coerces comma-separated strings or JSON arrays into validated string slices.
3. **Numerics (`number`, `stat`)**: Parses strings and numbers into finite floating-point numbers, enforcing boundary checks against defined maximums.
4. **Booleans**: Coerces explicit booleans as well as string representations such as `"true"`, `"yes"`, or `"1"`.

```mermaid
graph TD
    Input["RawInputData"] --> CheckWrapped{"Is Wrapped Object?"}
    CheckWrapped -- Yes --> CoerceInner["Recursive Coercion of value / byContinuity"]
    CheckWrapped -- No --> CheckType{"Field Type Definition"}
    
    CheckType -- "number / stat" --> ParseNum["Parse float & max boundary check"]
    CheckType -- "boolean" --> ParseBool["Boolean parsing"]
    CheckType -- "multiselect / relation" --> ParseArray["Slice / comma-split parsing"]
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
*Sources: [go/internal/shared/schemas.go:1-12](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L1-L12), [docs/go-port/phase-1-core.md:1-7](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-1-core.md#L1-L7)*

---

## Slugs, Reveals, and Constants (`slug.go`, `reveal.go`, `constants.go`)

In addition to schemas and fields, [go/internal/shared](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared) includes dedicated utility modules:
* **`slug.go`**: Provides optimized slug generation (`Slugify`), avoiding regular expressions and Unicode normalization overhead for plain ASCII titles to achieve high performance (over 2× faster than the legacy TS implementation).
* **`reveal.go`**: Spoiler reveal evaluators (`EvaluateReveal`), checking whether a given viewer context or progress state satisfies a spoiler gate.
* **`constants.go`**: Default type packs, entity type templates, and application constants.

Sources: [docs/go-port/phase-1-core.md:1-28](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-1-core.md#L1-L28)

---

## Natural Language to Code Entity Mapping

To bridge natural language domain concepts to Go runtime code entities, the following mappings link user-facing architectural concepts directly to their Go implementation symbols:

```mermaid
graph LR
    NL1["World Repository Configuration"] --> Code1["World struct (go/internal/shared/schemas.go)"]
    NL2["Spoiler Gating Criteria"] --> Code2["Reveal struct (go/internal/shared/schemas.go)"]
    NL3["Field Form Input Validation"] --> Code3["CoerceField (go/internal/shared/fields.go)"]
    NL4["URL Title Slugification"] --> Code4["Slugify (go/internal/shared/slug.go)"]
    NL5["Spoiler Visibility Evaluation"] --> Code5["EvaluateReveal (go/internal/shared/reveal.go)"]

    classDef default stroke:#000,fill:#fff;
```
*Sources: [docs/go-port/phase-1-core.md:1-12](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-1-core.md#L1-L12), [go/internal/shared/schemas.go:1-92](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L1-L92)*

---
