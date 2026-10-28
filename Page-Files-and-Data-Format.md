<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/DATA_FORMAT.md](https://github.com/reeper316099/Worldloom/blob/main/docs/DATA_FORMAT.md)
- [packages/server/src/assets.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/assets.ts)
- [packages/server/src/errors.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/errors.ts)
- [packages/server/src/infobox.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/infobox.ts)
- [packages/server/src/pagefile.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/pagefile.ts)
- [packages/shared/src/schemas.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts)

</details>



## Purpose and Scope
This section covers the low-level data structures, file formats, and parsing/serialization mechanisms used by Worldloom to persist worlds locally. Worldloom uses a file-based storage architecture where each world resides in a dedicated directory under `WORLDLOOM_DATA_DIR` [docs/DATA_FORMAT.md:3-13](https://github.com/reeper316099/Worldloom/blob/main/docs/DATA_FORMAT.md#L3-L13). We detail the Markdown frontmatter page format, the implementation of `parsePageFile` and `serializePage` [packages/server/src/pagefile.ts:16-48](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/pagefile.ts#L16-L48), and the JSON schemas governing global world state (`world.json`), relations (`relations.json`), entity type definitions (`schema/entity-types.json`), and wrapped field values [docs/DATA_FORMAT.md:6-18](https://github.com/reeper316099/Worldloom/blob/main/docs/DATA_FORMAT.md#L6-L18).

Sources: [docs/DATA_FORMAT.md:3-18](https://github.com/reeper316099/Worldloom/blob/main/docs/DATA_FORMAT.md#L3-L18), [packages/server/src/pagefile.ts:16-48](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/pagefile.ts#L16-L48)

---

## Directory Layout and Storage Format
Worlds are stored locally under the directory resolved by `WORLDLOOM_DATA_DIR` (falling back to OS-specific configuration directories such as `%APPDATA%\Worldloom` on Windows or `~/.config/Worldloom` on Linux/macOS) [docs/DATA_FORMAT.md:3-13](https://github.com/reeper316099/Worldloom/blob/main/docs/DATA_FORMAT.md#L3-L13). Within a world folder (`worlds/<slug>/`), files are organized into structured subdirectories:

```
worlds/<slug>/world.json                    # Global world metadata, continuities, sources, arcs, tier systems
worlds/<slug>/schema/entity-types.json      # Entity type definitions and custom fields
worlds/<slug>/pages/<type>/<slug>.md        # Markdown pages with YAML frontmatter
worlds/<slug>/relations.json                # Inter-entity relation records
worlds/<slug>/assets/<hash>.<ext>           # Hashed binary assets (images/SVGs)
worlds/<slug>/history/<page-id>/<ts>.json   # Page revision history and undo journals
```

Sources: [docs/DATA_FORMAT.md:3-13](https://github.com/reeper316099/Worldloom/blob/main/docs/DATA_FORMAT.md#L3-L13)

---

## Page Files (.md) & Parser/Serialize Engine
Each lore or TTRPG entry is stored as an individual Markdown file containing a YAML frontmatter block demarcated by `---` delimiters, followed by the Markdown body content [docs/DATA_FORMAT.md:15](https://github.com/reeper316099/Worldloom/blob/main/docs/DATA_FORMAT.md#L15). 

### Frontmatter Schema and Key Ordering
The frontmatter properties are validated at runtime against `PageMetaSchema` [packages/shared/src/schemas.ts:138-154](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L138-L154) using Zod. When serializing pages back to disk, `serializePage` enforces a deterministic key layout defined by `KEY_ORDER` to minimize git diff noise [packages/server/src/pagefile.ts:35-48](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/pagefile.ts#L35-L48).

```typescript
const KEY_ORDER = [
  'id', 'type', 'title', 'slug', 'aliases', 'redirectsTo', 
  'status', 'tags', 'categories', 'appliesTo', 'reveal', 
  'dmOnly', 'fields', 'createdAt', 'updatedAt'
];
```

### Implementation Details: `parsePageFile` and `serializePage`
The module `packages/server/src/pagefile.ts` exposes two primary routines:
1. `parsePageFile(text: string): Page`: Normalizes Windows line endings (`\r\n` to `\n`), executes the frontmatter regex match (`FM`), parses the YAML block using the `yaml` library, validates the payload with `PageMetaSchema`, and extracts the body text following the frontmatter block [packages/server/src/pagefile.ts:16-33](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/pagefile.ts#L16-L33). If parsing fails, a custom `PageFileError` is thrown containing the precise line number [packages/server/src/pagefile.ts:6-13](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/pagefile.ts#L6-L13).
2. `serializePage(p: Page): string`: Strips undefined properties, drops empty arrays (except `aliases`), drops `dmOnly: false`, sorts keys according to `KEY_ORDER`, stringifies the YAML object, and appends the markdown body [packages/server/src/pagefile.ts:37-48](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/pagefile.ts#L37-L48).

Sources: [packages/server/src/pagefile.ts:1-48](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/pagefile.ts#L1-L48), [packages/shared/src/schemas.ts:138-156](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L138-L156)

### Diagram: Markdown Page File to Parse/Serialize Code Entities
```mermaid
graph TD
  MDFile["PageMarkdownFile (.md)"] -->|"Input String"| ParseFn["parsePageFile() [packages/server/src/pagefile.ts:16]()"]
  ParseFn -->|"Regex Match (FM)"| YamlParse["YAML.parse()"]
  YamlParse -->|"Raw Object"| ZodVal["PageMetaSchema.safeParse() [packages/shared/src/schemas.ts:138]()"]
  ZodVal -->|"PageMeta & Body"| PageObj["Page Object [packages/shared/src/schemas.ts:156]()"]
  
  PageObj -->|"serializePage() [packages/server/src/pagefile.ts:37]()"| KeySort["KEY_ORDER Sorting [packages/server/src/pagefile.ts:35]()"]
  KeySort -->|"YAML.stringify()"| SerializedStr["Serialized String"]
```
Sources: [packages/server/src/pagefile.ts:16-48](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/pagefile.ts#L16-L48), [packages/shared/src/schemas.ts:138-156](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L138-L156)

---

## Global World Schema and Supporting Data Files
World-level configurations and structural metadata are stored in JSON files validated by Zod schemas in `packages/shared/src/schemas.ts`.

### 1. `world.json` (`WorldSchema`)
Contains the world's core identity, settings, and structural dimensions [packages/shared/src/schemas.ts:82-100](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L82-L100):
- `schemaVersion`: Numeric version tag (default `1`).
- `syncId`: Stable unique identifier used across folder and bundle synchronizations [packages/shared/src/schemas.ts:84](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L84).
- `name` & `slug`: Human-readable name and URL-safe identifier [packages/shared/src/schemas.ts:86-87](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L86-L87).
- `continuities`: Array of timeline branches (`ContinuitySchema`) [packages/shared/src/schemas.ts:13-20](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L13-L20).
- `sources`: Array of narrative sources / books / campaigns (`SourceSchema`) [packages/shared/src/schemas.ts:26-41](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L26-L41).
- `arcs`: Narrative arcs used for spoiler gating (`ArcSchema`) [packages/shared/src/schemas.ts:44-51](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L44-L51).
- `tierSystems`: Power scaling and hierarchical tier ladders (`TierSystemSchema`) [packages/shared/src/schemas.ts:53-68](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L53-L68).
- `progress`: User reading/viewer progress tracking (`ProgressSchema`) [packages/shared/src/schemas.ts:71-80](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L71-L80).

### 2. Entity Types Schema (`schema/entity-types.json`)
Governs the structural type definitions available in the world. Validated by `EntityTypesFileSchema` [packages/shared/src/schemas.ts:131-134](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L131-L134), each `EntityType` defines custom fields (`FieldDefSchema`) and body templates [packages/shared/src/schemas.ts:121-130](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L121-L130). Supported field types include primitives (`text`, `number`, `boolean`, `date`), relations, tiers, and source pointers [packages/shared/src/schemas.ts:102-105](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L102-L105).

### 3. Relations File (`relations.json`)
Stored at the world root, validated by `RelationsFileSchema` [packages/shared/src/schemas.ts:186-189](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L186-L189). Encapsulates directed relationships between entities (`RelationSchema`) with optional visibility gating (`reveal`), time spans, and continuity scopes [packages/shared/src/schemas.ts:175-184](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L175-L184).

### 4. Wrapped Field Values and Reveal Overrides
Field values within page frontmatter can be wrapped to support continuity-specific overrides and conditional spoiler gating [docs/DATA_FORMAT.md:18](https://github.com/reeper316099/Worldloom/blob/main/docs/DATA_FORMAT.md#L18), handled by resolution logic in `packages/server/src/infobox.ts`:
```json
{
  "value": "Default Value",
  "reveal": { "sourceId": "src-1", "at": 12 },
  "byContinuity": {
    "continuity-alt": { "value": "Alternate Continuity Value" }
  }
}
```

Sources: [docs/DATA_FORMAT.md:6-18](https://github.com/reeper316099/Worldloom/blob/main/docs/DATA_FORMAT.md#L6-L18), [packages/shared/src/schemas.ts:82-189](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L82-L189), [packages/server/src/infobox.ts:31-47](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/infobox.ts#L31-L47)

### Diagram: Architecture of Storage Schema Interrelations
```mermaid
graph TD
  WorldJson["world.json"] -->|"Validated By"| WorldSchema["WorldSchema [packages/shared/src/schemas.ts:82]()"]
  TypesJson["schema/entity-types.json"] -->|"Validated By"| EntityTypesSchema["EntityTypesFileSchema [packages/shared/src/schemas.ts:131]()"]
  RelationsJson["relations.json"] -->|"Validated By"| RelationsSchema["RelationsFileSchema [packages/shared/src/schemas.ts:186]()"]
  PageMd["pages/<type>/<slug>.md"] -->|"Parsed By"| PageSchema["PageMetaSchema [packages/shared/src/schemas.ts:138]()"]

  WorldSchema --> WorldManager["WorldManager / WorldRepo"]
  EntityTypesSchema --> WorldManager
  RelationsSchema --> WorldManager
  PageSchema --> WorldManager
```
Sources: [docs/DATA_FORMAT.md:6-18](https://github.com/reeper316099/Worldloom/blob/main/docs/DATA_FORMAT.md#L6-L18), [packages/shared/src/schemas.ts:82-189](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L82-L189)
