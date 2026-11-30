# Page Files and Data Format

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/DATA_FORMAT.md](https://github.com/reeper316099/Worldloom/blob/main/docs/DATA_FORMAT.md)
- [go/cmd/worldloom-server/main.go](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/worldloom-server/main.go)
- [go/internal/server/pagefile.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/pagefile.go)
- [go/internal/server/pagefile_roundtrip_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/pagefile_roundtrip_test.go)
- [go/internal/server/starters.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/starters.go)

</details>



## Purpose and Scope
This section covers the low-level data structures, file formats, and parsing/serialization mechanisms used by Worldloom to persist worlds locally in the Go backend. Worldloom uses a file-based storage architecture where each world resides in a dedicated directory under `WORLDLOOM_DATA_DIR` [docs/DATA_FORMAT.md:3-13](https://github.com/reeper316099/Worldloom/blob/main/docs/DATA_FORMAT.md#L3-L13). We detail the Markdown frontmatter page format, the Go implementation of `ParsePageFile` and `SerializePage` [go/internal/server/pagefile.go:77-226](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/pagefile.go#L77-L226), the byte-fidelity roundtrip tests [go/internal/server/pagefile_roundtrip_test.go:14-36](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/pagefile_roundtrip_test.go#L14-L36), and the JSON schemas governing global world state (`world.json`), relations (`relations.json`), timelines (`timeline.json`), entity type definitions (`schema/entity-types.json`), and wrapped field values [docs/DATA_FORMAT.md:6-18](https://github.com/reeper316099/Worldloom/blob/main/docs/DATA_FORMAT.md#L6-L18).

Sources: [docs/DATA_FORMAT.md:3-18](https://github.com/reeper316099/Worldloom/blob/main/docs/DATA_FORMAT.md#L3-L18), [go/internal/server/pagefile.go:77-226](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/pagefile.go#L77-L226), [go/internal/server/pagefile_roundtrip_test.go:14-36](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/pagefile_roundtrip_test.go#L14-L36)

---

## Directory Layout and Storage Format
Worlds are stored locally under the directory resolved by `WORLDLOOM_DATA_DIR` (falling back to OS-specific configuration directories such as `%APPDATA%\Worldloom` on Windows, `~/Library/Application Support/Worldloom` on macOS, or `$XDG_CONFIG_HOME|~/.config/Worldloom` on Linux) [docs/DATA_FORMAT.md:3-13](https://github.com/reeper316099/Worldloom/blob/main/docs/DATA_FORMAT.md#L3-L13). Within a world folder (`worlds/<slug>/`), files are organized into structured subdirectories:

```
worlds/<slug>/world.json                    # Global world metadata, continuities, sources, arcs, tier systems, progress
worlds/<slug>/schema/entity-types.json      # Entity type definitions and custom fields
worlds/<slug>/pages/<type>/<slug>.md        # Markdown pages with YAML frontmatter
worlds/<slug>/relations.json                # Inter-entity relation records
worlds/<slug>/timeline.json                 # Timeline events and chronological records
worlds/<slug>/assets/<hash>.<ext>           # Hashed binary assets (images/SVGs)
worlds/<slug>/history/<page-id>/<ts>.json   # Page revision history and undo journals
```

Sources: [docs/DATA_FORMAT.md:3-15](https://github.com/reeper316099/Worldloom/blob/main/docs/DATA_FORMAT.md#L3-L15)

---

## Page Files (.md) & Parser/Serialize Engine (`pagefile.go`)
Each lore or TTRPG entry is stored as an individual Markdown file containing a YAML frontmatter block demarcated by `---` delimiters, followed by the Markdown body content [docs/DATA_FORMAT.md:17](https://github.com/reeper316099/Worldloom/blob/main/docs/DATA_FORMAT.md#L17).

### Frontmatter Schema and Key Ordering
Frontmatter properties are parsed and decoded into `shared.Page` structs [go/internal/server/pagefile.go:77-124](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/pagefile.go#L77-L124). When serializing pages back to disk, `SerializePage` enforces a deterministic key layout defined by `keyOrder` and `canonicalOrder` to minimize git diff noise and preserve exact user formatting [go/internal/server/pagefile.go:144-226](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/pagefile.go#L144-L226).

```go
var keyOrder = []string{"id", "type", "title", "slug", "aliases", "redirectsTo", "status", "tags", "categories", "appliesTo", "reveal", "dmOnly", "fields", "createdAt", "updatedAt"}
```
*(Cited from [go/internal/server/pagefile.go:180](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/pagefile.go#L180))*

### Implementation Details: `ParsePageFile` and `SerializePage`
The package [go/internal/server](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server) implements robust parsing and serialization in `pagefile.go`:
1. `ParsePageFile(text string) (shared.Page, error)`: Normalizes Windows line endings (`\r\n` to `\n`), executes the frontmatter regular expression match (`fmRe`), parses the YAML block using `gopkg.in/yaml.v3` via `yamlToGo`, decodes into shared metadata structs, collects map key order hints for nested fields, and extracts the Markdown body text [go/internal/server/pagefile.go:76-124](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/pagefile.go#L76-L124). If parsing fails, a custom `PageFileError` is returned carrying the precise line number [go/internal/server/pagefile.go:18-24](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/pagefile.go#L18-L24).
2. `SerializePage(p shared.Page) string`: Converts page structures back into YAML nodes using `goToYAML` while respecting original key order hints and `canonicalOrder`, encodes the frontmatter, and appends the markdown body [go/internal/server/pagefile.go:182-255](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/pagefile.go#L182-L255).

Sources: [go/internal/server/pagefile.go:1-255](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/pagefile.go#L1-L255)

### Diagram: Markdown Page File to Parse/Serialize Code Entities
```mermaid
graph TD
  MDFile["PageMarkdownFile (.md)"] -->|"text string"| ParseFn["server.ParsePageFile() [go/internal/server/pagefile.go:77]"]
  ParseFn -->|"fmRe Regexp"| YamlParse["yaml.Unmarshal() [go/internal/server/pagefile.go:85]"]
  YamlParse -->|"yaml.Node"| YamlToGo["server.yamlToGo() [go/internal/server/pagefile.go:27]"]
  YamlToGo -->|"Decoded Metadata"| PageObj["shared.Page [go/internal/shared/schemas.go]"]
  
  PageObj -->|"server.SerializePage() [go/internal/server/pagefile.go:226]"| KeySort["server.orderedKeys() [go/internal/server/pagefile.go:146]"]
  KeySort -->|"server.goToYAML() [go/internal/server/pagefile.go:182]"| SerializedStr["Serialized String (.md)"]
```
Sources: [go/internal/server/pagefile.go:27-226](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/pagefile.go#L27-L226), [go/internal/shared/schemas.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go)

---

## Byte-Fidelity Roundtrip Tests (`pagefile_roundtrip_test.go`)
To guarantee that saving an unedited page never rewrites its file (preserving key order, number formatting, and unquoted timestamps), Worldloom includes strict test suites [go/internal/server/pagefile_roundtrip_test.go:12-14](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/pagefile_roundtrip_test.go#L12-L14).

`TestStarterPagesSerializeIdentically` walks through all starter world pages under `starter-worlds`, parses each file with `ParsePageFile`, re-serializes it with `SerializePage`, and asserts that the resulting string matches the raw file content byte-for-byte [go/internal/server/pagefile_roundtrip_test.go:14-36](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/pagefile_roundtrip_test.go#L14-L36).

```go
func TestStarterPagesSerializeIdentically(t *testing.T) {
	// Walks starter-worlds, parses via ParsePageFile, asserts SerializePage(page) == string(b)
}
```
*(Cited from [go/internal/server/pagefile_roundtrip_test.go:14-36](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/pagefile_roundtrip_test.go#L14-L36))*

Sources: [go/internal/server/pagefile_roundtrip_test.go:1-36](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/pagefile_roundtrip_test.go#L1-L36)

---

## Global World Schema and Supporting Data Files
World-level configurations and structural metadata are stored in JSON files defined by shared schemas under [go/internal/shared](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared).

### 1. `world.json` (`World`)
Contains the world's core identity, settings, timeline continuities, narrative sources, narrative arcs, tier systems, and progress tracking [docs/DATA_FORMAT.md:6](https://github.com/reeper316099/Worldloom/blob/main/docs/DATA_FORMAT.md#L6) [go/internal/shared/schemas.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go).

### 2. Entity Types Schema (`schema/entity-types.json`)
Governs the structural type definitions available in the world, defining custom fields and body templates [docs/DATA_FORMAT.md:7](https://github.com/reeper316099/Worldloom/blob/main/docs/DATA_FORMAT.md#L7).

### 3. Relations and Timeline Files (`relations.json` and `timeline.json`)
Encapsulates directed relationships between entities (`relations.json`) and chronological event entries (`timeline.json`) with optional visibility gating (`reveal`), time spans, and continuity scopes [docs/DATA_FORMAT.md:9](https://github.com/reeper316099/Worldloom/blob/main/docs/DATA_FORMAT.md#L9) [go/internal/shared/schemas.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go).

### 4. Wrapped Field Values and Reveal Overrides
Field values within page frontmatter can be wrapped to support continuity-specific overrides and conditional spoiler gating [docs/DATA_FORMAT.md:20-21](https://github.com/reeper316099/Worldloom/blob/main/docs/DATA_FORMAT.md#L20-L21):
```json
{
  "value": "Default Value",
  "reveal": { "sourceId": "src-1", "at": 12 },
  "byContinuity": {
    "continuity-alt": { "value": "Alternate Continuity Value" }
  }
}
```
*(Cited from [docs/DATA_FORMAT.md:20-21](https://github.com/reeper316099/Worldloom/blob/main/docs/DATA_FORMAT.md#L20-L21))*

Sources: [docs/DATA_FORMAT.md:6-21](https://github.com/reeper316099/Worldloom/blob/main/docs/DATA_FORMAT.md#L6-L21), [go/internal/shared/schemas.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go)

### Diagram: Architecture of Storage Schema Interrelations
```mermaid
graph TD
  WorldJson["world.json"] -->|"decoded into"| WorldStruct["shared.World [go/internal/shared/schemas.go]"]
  TypesJson["schema/entity-types.json"] -->|"decoded into"| EntityTypesStruct["shared.EntityType [go/internal/shared/schemas.go]"]
  RelationsJson["relations.json"] -->|"decoded into"| RelationsStruct["shared.Relation [go/internal/shared/schemas.go]"]
  TimelineJson["timeline.json"] -->|"decoded into"| TimelineStruct["shared.Timeline [go/internal/shared/schemas.go]"]

  WorldStruct --> WorldManager["server.WorldManager [go/internal/server/manager.go]"]
  EntityTypesStruct --> WorldManager
  RelationsStruct --> WorldManager
  TimelineStruct --> WorldManager
```
Sources: [docs/DATA_FORMAT.md:6-21](https://github.com/reeper316099/Worldloom/blob/main/docs/DATA_FORMAT.md#L6-L21), [go/internal/shared/schemas.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go), [go/internal/server/manager.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go)

---
