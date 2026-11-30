# WorldRepo: Storage, Indexing and Transactions

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [go/internal/server/diff.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/diff.go)
- [go/internal/server/repo.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go)
- [go/internal/server/repo_write.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo_write.go)

</details>



This page covers the core storage, memory indexing, file observation, and transactional editing engine implemented by `WorldRepo` in [go/internal/server/repo.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go) [go/internal/server/repo.go:1](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go#L1) and [go/internal/server/repo_write.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo_write.go) [go/internal/server/repo_write.go:1](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo_write.go#L1). `WorldRepo` serves as the central data access layer for a loaded world in Worldloom, orchestrating Markdown page files, JSON schemas, relational files, timeline data, full-text search indexing, and undo capabilities.

For detailed information on file formats, see [Page Files and Data Format](Page-Files-and-Data-Format). For indexing and query mechanisms, see [Search, Suggest and Infoboxes](Search-Suggest-and-Infoboxes).

---

## 1. WorldRepo Architecture and In-Memory State

The `WorldRepo` struct [go/internal/server/repo.go:80-114](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go#L80-L114) maintains the complete state of a world in memory while keeping synchronized with the underlying file system. When a world is opened via `OpenRepo` [go/internal/server/repo.go:122](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go#L122), it loads configuration files (`world.json`, `schema/entity-types.json`, `relations.json`, `timeline.json`) using `jsonstore.JSONFile` wrappers [go/internal/server/repo.go:132-144](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go#L132-L144), scans the `pages/` directory recursively, and ingests all Markdown files [go/internal/server/repo.go:161-169](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go#L161-L169).

```mermaid
graph TD
  sub5["Natural_Language_Space"]
  sub6["Code_Entity_Space"]

  sub5 -->|"World Repository"| sub6
  sub6 --> WRepo["WorldRepo (repo.go:80)"]
  sub6 --> WJson["JSONFile (jsonstore/store.go)"]
  sub6 --> PFile["ParsePageFile (pagefile.go)"]
  sub6 --> SIndex["SearchIndex (search.go)"]

  WRepo -->|Loads Metadata| WJson
  WRepo -->|Parses Pages| PFile
  WRepo -->|Indexes Text| SIndex
```
*Figure 1: Bridging WorldRepo structures to code entities.*

### Key In-Memory Maps
- `pages`: A map storing active pages indexed by internal page IDs `map[string]*shared.Page` [go/internal/server/repo.go:87](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go#L87).
- `fileOf` & `idOf`: Bidirectional maps linking page IDs to absolute file paths [go/internal/server/repo.go:96](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go#L96).
- `titleMap` & `aliasMap`: Index structures tracking titles and aliases for quick resolution and wikilink target matching [go/internal/server/repo.go:97](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go#L97).
- `search`: An instance of `SearchIndex` maintaining full-text tokens [go/internal/server/repo.go:104](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go#L104).

Sources: [go/internal/server/repo.go:80-174](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go#L80-L174), [go/internal/jsonstore/store.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/jsonstore/store.go)

---

## 2. Watcher-Driven Reload and File Ingest

`WorldRepo` supports live synchronization with external file modifications through file watcher wrappers implemented in `jsonstore` [go/internal/server/repo.go:111](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go#L111). 

When watcher mode is active via `startWatching()` [go/internal/server/repo.go:171](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go#L171), changes under the world directory trigger granular updates:
- Modifications or creations of `.md` files trigger page ingest and re-indexing.
- Deletions remove entries from memory maps.
- Changes to configuration files trigger world or schema reloads.

If syntax or YAML frontmatter parsing errors occur during ingest, they are caught and recorded in the `fileErrors` map without crashing the server instance [go/internal/server/repo.go:112](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go#L112).

```mermaid
graph TD
  sub3["File_Watcher_Event"]
  sub4["Code_Implementation"]

  sub3 -->|"Disk Change"| sub4
  sub4 --> Watcher["Watcher (jsonstore/watcher.go)"]
  sub4 --> Ingest["WorldRepo.loadAll (repo.go)"]
  sub4 --> Reload["WorldRepo.reloadWorld (repo.go)"]

  Watcher -->|Page File| Ingest
  Watcher -->|World Config| Reload
```
*Figure 2: Watcher and Ingest execution flow.*

Sources: [go/internal/server/repo.go:111-174](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go#L111-L174), [go/internal/jsonstore/watcher.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/jsonstore/watcher.go)

---

## 3. Page CRUD and Rename with Link Rewrite

Page management includes creation, updating, deletion, and renaming, handled across `repo_write.go` [go/internal/server/repo_write.go:1](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo_write.go#L1) and related helpers. Pages are stored on disk as Markdown files containing YAML frontmatter and a Markdown body.

### Renaming and Link Rewriting
When a page is renamed or its slug changes, `WorldRepo` updates the file location on disk and scans other pages in the world to rewrite any broken `[[wikilinks]]` pointing to the old title or slug, utilizing link resolution utilities from `wikisyntax` [go/internal/server/repo.go:24](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go#L24).

Sources: [go/internal/server/repo.go:1-25](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go#L1-L25), [go/internal/server/repo_write.go:1-189](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo_write.go#L1-L189)

---

## 4. Transactions, Undo, History and Snapshots

Modifications to pages and world files can be bundled into transactions (`Tx`) [go/internal/server/repo.go:58-63](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go#L58-L63) to support atomic multi-file operations and undo functionality via `UndoTx` [go/internal/server/repo_write.go:221](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo_write.go#L221). 

- **Transactions (`Tx`):** Tracks file state before modification, allowing rollback if an operation fails or if an undo action is requested [go/internal/server/repo.go:58-63](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go#L58-L63).
- **History & Diffs:** Revision histories are tracked using line diff utilities (`diffLines`) to compute changes between page saves [go/internal/server/diff.go:27-125](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/diff.go#L27-L125).
- **Snapshots & Backups:** Automatic file rotation and backups are delegated to `jsonstore` via atomic file writes and quarantine mechanisms [go/internal/server/repo.go:132](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go#L132).

Sources: [go/internal/server/repo.go:58-63](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go#L58-L63), [go/internal/server/repo_write.go:221-248](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo_write.go#L221-L248), [go/internal/server/diff.go:27-125](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/diff.go#L27-L125)

---

## 5. Sub-Topics and Related Modules

For deeper details on the subsystems supporting `WorldRepo`, refer to the following child pages:

- **[Page Files and Data Format](Page-Files-and-Data-Format)** — Detailed breakdown of Markdown frontmatter schemas, `world.json`, `relations.json`, `timeline.json`, entity types, and the page file parse/serialize implementation.
- **[Search, Suggest and Infoboxes](Search-Suggest-and-Infoboxes)** — In-depth guide to `search.go` index building, query evaluation, autocomplete suggestions, infobox construction, and seed data initialization.

Sources: [go/internal/server/repo.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go), [go/internal/server/repo_write.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo_write.go)

---
