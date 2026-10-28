<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/PRIVACY_AND_SYNC.md](https://github.com/reeper316099/Worldloom/blob/main/docs/PRIVACY_AND_SYNC.md)
- [packages/server/src/sync.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/sync.ts)
- [packages/server/test/sync.test.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/sync.test.ts)

</details>



This leaf page documents the offline synchronization architecture of Worldloom, covering portable world bundles, three-way folder sync, automated conflict resolution strategies, and privacy guarantees. Worldloom provides a local-first offline synchronization workflow using cryptographically verifiable bundles and shared-folder file synchronization without requiring a centralized server [docs/PRIVACY_AND_SYNC.md:20-23](https://github.com/reeper316099/Worldloom/blob/main/docs/PRIVACY_AND_SYNC.md#L20-L23).

---

## 1. Bundle Structure and Serialization (`sync.ts`)

Worldloom packages world state into portable files with the `.worldloom-bundle` format [docs/PRIVACY_AND_SYNC.md:21](https://github.com/reeper316099/Worldloom/blob/main/docs/PRIVACY_AND_SYNC.md#L21). The structural interface is defined by `Bundle` in `packages/server/src/sync.ts` [packages/server/src/sync.ts:12-22](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/sync.ts#L12-L22).

```typescript
export interface Bundle {
  format: 'worldloom-bundle';
  version: 1;
  origin: { worldId: string; deviceId: string; worldName: string; exportedAt: string };
  includesSpoilers: boolean;
  world: Record<string, unknown> & { sources?: unknown[]; continuities?: unknown[]; arcs?: unknown[]; tierSystems?: unknown[] };
  types: Array<{ slug: string }>;
  pages: Page[];
  relations: Array<{ id: string; fromId: string; toId: string }>;
  timeline: Array<{ id: string; pageIds: string[] }>;
}
```[packages/server/src/sync.ts:12-22](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/sync.ts#L12-L22)

### Export and Serialization Flow

Exporting a world bundle is handled by `makeBundle()`, which ensures a unique `syncId` is generated via `ensureSyncId()` before extracting the dataset [packages/server/src/sync.ts:36-53](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/sync.ts#L36-L53). Personal reading progress is explicitly stripped during export to preserve privacy [docs/PRIVACY_AND_SYNC.md:21] [packages/server/src/sync.ts:46-47](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/sync.ts#L46-L47). 

Serialization via `encodeBundle()` optionally accepts a passphrase to seal the payload using AES-GCM and scrypt (`sealWithPassphrase()`) [packages/server/src/sync.ts:55-59](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/sync.ts#L55-L59). Conversely, `decodeBundle()` parses input strings or objects, handles sealed decryption (`openSealed()`), and validates every page against `PageMetaSchema` [packages/server/src/sync.ts:60-74](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/sync.ts#L60-L74).

```mermaid
graph TD
  A["UserExportRequest"] --> B["makeBundle()"]
  B --> C["ensureSyncId()"]
  B --> D["exportJson() & exportViewer()"]
  D --> E["Strip progress property"]
  E --> F["Bundle Object"]
  F --> G["encodeBundle()"]
  G -->|"Passphrase provided"| H["sealWithPassphrase()"]
  G -->|"No passphrase"| I["JSON.stringify()"]
  H --> J[".worldloom-bundle Output"]
  I --> J[".worldloom-bundle Output"]

  sub-diagram-sources
    classDef sourceStyle fill:none,stroke:none;
    style sub-diagram-sources class sourceStyle;
    SRC1["Sources: packages/server/src/sync.ts:36-59"]
```
Sources: `packages/server/src/sync.ts:36-59` [packages/server/src/sync.ts:36-59](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/sync.ts#L36-L59)

---

## 2. Three-Way Merge Engine and Conflict Resolution

Merging external bundles into an existing world uses a three-way merge strategy driven by baseline snapshots [docs/PRIVACY_AND_SYNC.md:22](https://github.com/reeper316099/Worldloom/blob/main/docs/PRIVACY_AND_SYNC.md#L22). 

### State Tracking and Content Hashing

Each synchronization channel maintains baseline state in `sync-state.json` via `readState()` and `writeState()` [packages/server/src/sync.ts:77-86](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/sync.ts#L77-L86). The baseline records the SHA-1 content hash of each page at the moment of the last sync, calculated by `pageHash()` which ignores volatile properties like timestamps and internal IDs [packages/server/src/sync.ts:31-34](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/sync.ts#L31-L34).

`planMerge()` evaluates remote changes against local modifications and the shared base hash [packages/server/src/sync.ts:89-122](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/sync.ts#L89-L122). The four supported conflict resolution strategies (`Resolution`) are [packages/server/src/sync.ts:11](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/sync.ts#L11):
- `newer`: Keeps the modification with the later timestamp, saving the alternative version as a draft page tagged `sync-conflict` [docs/PRIVACY_AND_SYNC.md:22](https://github.com/reeper316099/Worldloom/blob/main/docs/PRIVACY_AND_SYNC.md#L22).
- `local`: Preserves the local version entirely.
- `remote`: Overwrites local changes with the remote bundle's version.
- `both`: Keeps both pages by renaming the incoming or conflicting page with a descriptive suffix.

```mermaid
graph TD
  A["Incoming Bundle"] --> B["planMerge()"]
  B --> C["readState() get base hashes"]
  C --> D{"Compare hL, hR, baseHash"}
  D -->|"Unchanged"| E["Action: unchanged"]
  D -->|"Only Remote Changed"| F["Action: update"]
  D -->|"Only Local Changed"| G["Action: keep-local"]
  D -->|"Both Changed"| H["Conflict Resolution"]
  H -->|"newer"| I["Keep latest, save other as draft sync-conflict"]
  H -->|"local"| J["Keep local version"]
  H -->|"remote"| K["Overwrite with remote version"]
  H -->|"both"| L["Add remote as separate titled page"]
  
  sub-diagram-sources
    classDef sourceStyle fill:none,stroke:none;
    style sub-diagram-sources class sourceStyle;
    SRC2["Sources: packages/server/src/sync.ts:77-122, docs/PRIVACY_AND_SYNC.md:22"]
```
Sources: `packages/server/src/sync.ts:77-122`, `docs/PRIVACY_AND_SYNC.md:22` [packages/server/src/sync.ts:77-122](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/sync.ts#L77-L122), [docs/PRIVACY_AND_SYNC.md:22](https://github.com/reeper316099/Worldloom/blob/main/docs/PRIVACY_AND_SYNC.md#L22)

---

## 3. Folder Sync and Shared Storage Workflows

In addition to discrete bundles, Worldloom supports continuous folder synchronization via shared directories (Dropbox, iCloud, USB drives) [docs/PRIVACY_AND_SYNC.md:23](https://github.com/reeper316099/Worldloom/blob/main/docs/PRIVACY_AND_SYNC.md#L23).

- **Sync File**: Worldloom reads and writes a single file named `<world-id>.worldloom-sync` in the shared folder [docs/PRIVACY_AND_SYNC.md:23](https://github.com/reeper316099/Worldloom/blob/main/docs/PRIVACY_AND_SYNC.md#L23).
- **Encryption**: For encrypted worlds, the sync file is sealed with the world passphrase [docs/PRIVACY_AND_SYNC.md:23](https://github.com/reeper316099/Worldloom/blob/main/docs/PRIVACY_AND_SYNC.md#L23).
- **Join Synced World**: Users on secondary machines use the *Join synced world…* flow to initialize a repository from an existing sync file [docs/PRIVACY_AND_SYNC.md:23](https://github.com/reeper316099/Worldloom/blob/main/docs/PRIVACY_AND_SYNC.md#L23).
- **Concurrency Protection**: If the underlying sync file changes concurrently during a synchronization run, the operation automatically aborts to prevent data corruption, requiring the user to retry [docs/PRIVACY_AND_SYNC.md:23](https://github.com/reeper316099/Worldloom/blob/main/docs/PRIVACY_AND_SYNC.md#L23).

Sources: `docs/PRIVACY_AND_SYNC.md:23` [docs/PRIVACY_AND_SYNC.md:23](https://github.com/reeper316099/Worldloom/blob/main/docs/PRIVACY_AND_SYNC.md#L23)

---

## 4. Privacy Guarantees and Security Boundaries

Worldloom's sync mechanisms enforce strict privacy and isolation guarantees:

1. **No Personal Data Leaks**: Reading progress, chapter tracking, and viewer metrics are strictly personal and are explicitly omitted from exported bundles (`_personal`) [packages/server/src/sync.ts:46-47](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/sync.ts#L46-L47) and sync files [docs/PRIVACY_AND_SYNC.md:21](https://github.com/reeper316099/Worldloom/blob/main/docs/PRIVACY_AND_SYNC.md#L21).
2. **Spoiler Gating on Export**: Bundles exported with `includesSpoilers: false` contain only content visible under the active restrictions, and enforce add-only protection rules so they cannot overwrite fuller local content [docs/PRIVACY_AND_SYNC.md:21](https://github.com/reeper316099/Worldloom/blob/main/docs/PRIVACY_AND_SYNC.md#L21).
3. **Zero-Knowledge Encryption**: Passphrase-protected bundles utilize `scrypt` key derivation and `AES-GCM` encryption, ensuring zero risk of leakage when transmitting bundles across untrusted channels [docs/PRIVACY_AND_SYNC.md:4-5, 21](https://github.com/reeper316099/Worldloom/blob/main/docs/PRIVACY_AND_SYNC.md#L4-L5).

Sources: `docs/PRIVACY_AND_SYNC.md:4-5, 21`, `packages/server/src/sync.ts:46-47` [docs/PRIVACY_AND_SYNC.md:4-5](https://github.com/reeper316099/Worldloom/blob/main/docs/PRIVACY_AND_SYNC.md#L4-L5), [docs/PRIVACY_AND_SYNC.md:21](https://github.com/reeper316099/Worldloom/blob/main/docs/PRIVACY_AND_SYNC.md#L21), [packages/server/src/sync.ts:46-47](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/sync.ts#L46-L47)
