# Bundles and Three-Way Folder Sync

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [go/internal/server/sync.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go)
- [go/internal/server/sync_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync_test.go)

</details>



This leaf page documents the offline synchronization architecture of Worldloom, covering portable world bundles, three-way folder synchronization, automated conflict resolution strategies, and privacy guarantees implemented in Go ([go/internal/server/sync.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go)) [go/internal/server/sync.go:1-204](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L1-L204). Worldloom provides a local-first offline synchronization workflow using cryptographically verifiable bundles and shared-folder file synchronization without requiring a centralized server.

---

## 1. Bundle Structure and Serialization (`sync.go`)

Worldloom packages world state into portable files with the `.worldloom-bundle` format. The structural interface is defined by the `Bundle` and `BundleOrigin` structs in [go/internal/server/sync.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go) [go/internal/server/sync.go:15-33](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L15-L33).

```go
type Bundle struct {
	Format           string                 `json:"format"`
	Version          int                    `json:"version"`
	Origin           BundleOrigin           `json:"origin"`
	IncludesSpoilers bool                   `json:"includesSpoilers"`
	ExportedAt       string                 `json:"exportedAt,omitempty"`
	World            map[string]any         `json:"world"`
	Types            []shared.EntityType    `json:"types"`
	Pages            []shared.Page          `json:"pages"`
	Relations        []shared.Relation      `json:"relations"`
	Timeline         []shared.TimelineEvent `json: "timeline"`
}

type BundleOrigin struct {
	WorldID    string `json:"worldId"`
	DeviceID   string `json:"deviceId"`
	WorldName  string `json:"worldName"`
	ExportedAt string `json:"exportedAt"`
}
```[go/internal/server/sync.go:15-33](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L15-L33)

### Export and Serialization Flow

Exporting a world bundle is handled by `WorldRepo.MakeBundle()`, which acquires a repository lock and delegates to `makeBundle()` [go/internal/server/sync.go:69-89](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L69-L89). Before exporting, `ensureSyncId()` guarantees a unique sync identifier is attached to the world config [go/internal/server/sync.go:60-67](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L60-L67). Personal reading progress (`progress`) is explicitly stripped from the exported world map during serialization to preserve user privacy [go/internal/server/sync.go:75-77](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L75-L77).

Serialization via `EncodeBundle()` optionally accepts a passphrase to seal the payload using AES-GCM and scrypt via `sealWithPassphrase()` [go/internal/server/sync.go:91-98](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L91-L98). Conversely, `DecodeBundle()` parses raw JSON bytes, handles sealed decryption (`openSealed()`), and validates page schemas before returning a normalized `Bundle` struct [go/internal/server/sync.go:100-143](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L100-L143).

Diagram: Bundle Export and Serialization Pipeline
```mermaid
graph TD
  A["API Request / MakeBundle()"] --> B["WorldRepo.makeBundle()"]
  B --> C["WorldRepo.ensureSyncId()"]
  B --> D["WorldRepo.exportJSON()"]
  D --> E["Strip progress property (sync.go:77)"]
  E --> F["Bundle Struct (sync.go:15)"]
  F --> G["EncodeBundle()"]
  G -->|"passphrase != ''"| H["sealWithPassphrase()"]
  G -->|"passphrase == ''"| I["jsonCompact()"]
  H --> J[".worldloom-bundle Output"]
  I --> J[".worldloom-bundle Output"]

  sub_diagram_sources
    classDef sourceStyle fill:none,stroke:none;
```

Sources: [go/internal/server/sync.go:60-98](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L60-L98)
Sources: [go/internal/server/sync.go:60-98](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L60-L98), [go/internal/server/sync.go:60-98](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L60-L98)

---

## 2. Three-Way Merge Engine and Conflict Resolution

Merging external bundles into an existing world repository uses a three-way merge strategy driven by baseline snapshots [go/internal/server/sync_test.go:68-130](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync_test.go#L68-L130). 

### State Tracking and Content Hashing

Each synchronization channel maintains baseline state in `sync-state.json` via `readState()` and `writeState()` [go/internal/server/sync.go:154-186](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L154-L186). The baseline records the SHA-1 content hash of each page at the moment of the last sync, calculated by `pageHash()` which strips volatile properties such as internal `id`, `slug`, `createdAt`, and `updatedAt` [go/internal/server/sync.go:49-58](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L49-L58).

`WorldRepo` records synchronization milestones via `MarkSynced()`, which persists the current page set as the shared base for a given channel [go/internal/server/sync.go:197-201](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L197-L201). Conflict resolution strategies handle overlapping edits by classifying them into plan items (`PlanItem` and `Plan`) with actions such as `add`, `update`, `keep-local`, `conflict`, `unchanged`, or `skip` [go/internal/server/sync.go:35-47](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L35-L47).

Diagram: Three-Way Merge Decision Flow
```mermaid
graph TD
  A["Incoming Bundle Pages"] --> B["pageHash() (sync.go:49)"]
  B --> C["Compare with sync-state.json Base"]
  C --> D{"Detection Logic"}
  D -->|"Remote Changed Only"| E["PlanItem Action: update"]
  D -->|"Local Changed Only"| F["PlanItem Action: keep-local"]
  D -->|"Both Changed"| G["Conflict Resolution"]
  G -->|"Resolution: newer"| H["Keep latest, save other as sync-conflict draft"]
  G -->|"Resolution: local"| I["Keep local version"]
  G -->|"Resolution: remote"| J["Overwrite with remote version"]
  G -->|"Resolution: both"| K["Add remote as separate titled page"]

  sub_diagram_sources
    classDef sourceStyle fill:none,stroke:none;
```

Sources: [go/internal/server/sync.go:35-58](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L35-L58), [go/internal/server/sync.go:154-186](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L154-L186), [go/internal/server/sync_test.go:73-130](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync_test.go#L73-L130)
Sources: [go/internal/server/sync.go:35-58](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L35-L58), [go/internal/server/sync.go:154-186](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L154-L186), [go/internal/server/sync_test.go:73-130](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync_test.go#L73-L130), [go/internal/server/sync.go:35-58](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L35-L58), [go/internal/server/sync.go:154-186](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L154-L186), [go/internal/server/sync_test.go:73-130](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync_test.go#L73-L130)

---

## 3. Folder Sync and Testing Harness (`sync_test.go`)

Integration testing for the sync and folder workflow is implemented in `TestSyncBundlesAndFolders()` within [go/internal/server/sync_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync_test.go) [go/internal/server/sync_test.go:13-152](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync_test.go#L13-L152).

- **Multi-Device Simulation**: Tests initialize independent device repositories (`devA`, `devB`) to simulate synchronization across environments [go/internal/server/sync_test.go:21-22](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync_test.go#L21-L22).
- **Backup Generation**: Applying sync bundles automatically generates pre-sync backups under the world's backup directory (e.g., `pre-sync` backup files) to allow reliable transaction rollbacks (`/tx/{id}/undo`) [go/internal/server/sync_test.go:84-97](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync_test.go#L84-L97).
- **Conflict Isolation**: When concurrent edits occur on identical pages without resolution, the server preserves the local version and saves the incoming conflicting edit as a separate draft page tagged with `sync-conflict` [go/internal/server/sync_test.go:100-122](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync_test.go#L100-L122).

Sources: [go/internal/server/sync_test.go:13-152](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync_test.go#L13-L152), [go/internal/server/sync_test.go:13-152](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync_test.go#L13-L152)

---

## 4. Privacy Guarantees and Security Boundaries

Worldloom's bundle and sync mechanisms enforce strict privacy and isolation guarantees:

1. **No Personal Data Leaks**: Reading progress and viewer state are strictly personal and are explicitly deleted from the world dictionary during `makeBundle()` (`delete(world, "progress")`) [go/internal/server/sync.go:77](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L77).
2. **Spoiler Gating**: Bundles exported via `MakeBundle()` respect spoiler visibility settings, ensuring restricted data does not escape unauthorized export channels [go/internal/server/sync.go:69-89](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L69-L89).
3. **Passphrase Encryption**: `EncodeBundle()` and `DecodeBundle()` leverage AES-256-GCM and scrypt encryption when a passphrase is provided, enabling secure transmission across untrusted storage and sync channels [go/internal/server/sync.go:91-114](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L91-L114).

Sources: [go/internal/server/sync.go:69-114](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L69-L114), [go/internal/server/sync.go:69-114](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L69-L114)

---
