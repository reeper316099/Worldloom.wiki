<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/server/src/pagefile.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/pagefile.ts)
- [packages/server/src/repo.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/repo.ts)
- [packages/server/test/pagefile.test.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/pagefile.test.ts)

</details>



This page covers the core storage, memory indexing, file observation, and transactional editing engine implemented by `WorldRepo` in `packages/server/src/repo.ts`. `WorldRepo` serves as the central data access layer for a loaded world in Worldloom, orchestrating Markdown page files, JSON schemas, relational files, timeline data, full-text search indexing, and undo capabilities.

For detailed information on file formats, see [Page Files and Data Format](Page-Files-and-Data-Format). For indexing and query mechanisms, see [Search, Suggest and Infoboxes](Search-Search-Suggestions-and-Infoboxes).

---

## 1. WorldRepo Architecture and In-Memory State

The `WorldRepo` class [packages/server/src/repo.ts:46-76](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/repo.ts#L46-L76) maintains the complete state of a world in memory while keeping synchronized with the underlying file system. When a world is opened via `open()`, it loads configuration files (`world.json`, `schema/entity-types.json`, `relations.json`, `timeline.json`) using `JsonFile` wrappers from `@worldloom/jsonstore`, scans the `pages/` directory recursively, and ingests all Markdown files [packages/server/src/repo.ts:101-121](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/repo.ts#L101-L121).

```mermaid
graph TD
  sub5["Natural Language Space"]
  sub6["Code Entity Space"]

  sub5 -->|"World Repository"| sub6
  sub6 --> WRepo["WorldRepo (repo.ts:46)"]
  sub6 --> WJson["JsonFile (jsonstore/store.ts)"]
  sub6 --> PFile["parsePageFile (pagefile.ts:16)"]
  sub6 --> SIndex["SearchIndex (search.ts)"]

  WRepo -->|Loads Metadata| WJson
  WRepo -->|Parses Pages| PFile
  WRepo -->|Indexes Text| SIndex
```
*Figure 1: Bridging WorldRepo structures to code entities.*

### Key In-Memory Maps
- `pages`: A `Map<string, Page>` storing active pages indexed by internal page IDs [packages/server/src/repo.ts:50](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/repo.ts#L50).
- `fileOf` & `idOf`: Bidirectional maps linking page IDs to absolute file paths [packages/server/src/repo.ts:55-56](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/repo.ts#L55-L56).
- `titleMap` & `aliasMap`: Index structures tracking titles and aliases for quick resolution and wikilink target matching [packages/server/src/repo.ts:58-59](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/repo.ts#L58-L59).
- `search`: An instance of `SearchIndex` maintaining full-text tokens [packages/server/src/repo.ts:66](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/repo.ts#L66).

Sources: [packages/server/src/repo.ts:46-121](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/repo.ts#L46-L121), [packages/jsonstore/src/store.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/store.ts)

---

## 2. Watcher-Driven Reload and File Ingest

`WorldRepo` supports live synchronization with external file modifications through a Chokidar-based file watcher wrapper [packages/server/src/repo.ts:137-145](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/repo.ts#L137-L145). 

When `startWatching()` is active [packages/server/src/repo.ts:137](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/repo.ts#L137), changes under the world directory trigger granular updates:
- Modifications or creations of `.md` files in `pages/` trigger `ingestFile()`.
- Deletions trigger `removeFile()`.
- Changes to `world.json` trigger `reloadWorld()` [packages/server/src/repo.ts:146-153](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/repo.ts#L146-L153).
- Changes to `schema/entity-types.json` trigger `reloadTypes()`.

If syntax or YAML frontmatter parsing errors occur during ingest, they are caught and recorded in the `fileErrors` map without crashing the server instance [packages/server/src/repo.ts:75](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/repo.ts#L75).

```mermaid
graph TD
  sub3["File Watcher Event"]
  sub4["Code Implementation"]

  sub3 -->|"Disk Change"| sub4
  sub4 --> Chokidar["watchDir (jsonstore/watcher.ts)"]
  sub4 --> Ingest["WorldRepo.ingestFile (repo.ts)"]
  sub4 --> Reload["WorldRepo.reloadWorld (repo.ts)"]

  Chokidar -->|Page File| Ingest
  Chokidar -->|World Config| Reload
```
*Figure 2: Watcher and Ingest execution flow.*

Sources: [packages/server/src/repo.ts:125-153](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/repo.ts#L125-L153), [packages/jsonstore/src/watcher.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/watcher.ts)

---

## 3. Page CRUD and Rename with Link Rewrite

Page management includes creation, updating, deletion, and renaming. Pages are stored on disk as Markdown files containing YAML frontmatter and a Markdown body. Parsing and serialization are handled by `parsePageFile` and `serializePage` [packages/server/src/pagefile.ts:16-48](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/pagefile.ts#L16-L48).

### Renaming and Link Rewriting
When a page is renamed or its slug changes, `WorldRepo` updates the file location and scans all other pages in the world to rewrite any broken `[[wikilinks]]` pointing to the old title or slug, utilizing link resolution utilities from `@worldloom/wikisyntax` [packages/server/src/repo.ts:13](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/repo.ts#L13).

Sources: [packages/server/src/repo.ts:1-121](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/repo.ts#L1-L121), [packages/server/src/pagefile.ts:1-48](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/pagefile.ts#L1-L48)

---

## 4. Transactions, Undo, History and Snapshots

Modifications to pages and world files can be bundled into transactions (`Tx`) [packages/server/src/repo.ts:34-38](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/repo.ts#L34-L38) to support atomic multi-file operations and undo functionality. 

- **Transactions (`Tx`):** Tracks file state before modification, allowing rollback if an operation fails or if an undo action is requested [packages/server/src/repo.ts:34-38](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/repo.ts#L34-L38).
- **History & Diffs:** Revision histories are tracked using line diff utilities (`diffLines`) to compute changes between page saves [packages/server/src/repo.ts:5](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/repo.ts#L5).
- **Snapshots & Backups:** Automatic file rotation and backups are delegated to `@worldloom/jsonstore` via `zipBackup` and atomic file writes (`atomicWrite`) [packages/server/src/repo.ts:12](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/repo.ts#L12).

Sources: [packages/server/src/repo.ts:34-92](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/repo.ts#L34-L92), [packages/jsonstore/src/atomic.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/atomic.ts), [packages/jsonstore/src/backup.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/backup.ts)

---

## 5. Sub-Topics and Related Modules

For deeper details on the subsystems supporting `WorldRepo`, refer to the following child pages:

- **[Page Files and Data Format](Page-Files-and-Data-Format)** — Detailed breakdown of Markdown frontmatter schemas, `world.json`, `relations.json`, `timeline.json`, entity types, and the page file parse/serialize implementation [packages/server/src/pagefile.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/pagefile.ts).
- **[Search, Suggest and Infoboxes](Search-Search-Suggestions-and-Infoboxes)** — In-depth guide to `search.ts` index building, query evaluation, autocomplete suggestions, `infobox.ts` construction, and seed data initialization [packages/server/src/search.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/search.ts), [packages/server/src/infobox.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/infobox.ts), [packages/server/src/seed.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/seed.ts).

Sources: [packages/server/src/pagefile.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/pagefile.ts), [packages/server/src/search.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/search.ts), [packages/server/src/infobox.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/infobox.ts)
