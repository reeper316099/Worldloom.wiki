# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/reeper316099/Worldloom/blob/main/README.md)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md)
- [docs/SECURITY.md](https://github.com/reeper316099/Worldloom/blob/main/docs/SECURITY.md)
- [docs/SPOILERS.md](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md)
- [eslint.config.js](https://github.com/reeper316099/Worldloom/blob/main/eslint.config.js)
- [go/internal/shared/schemas.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go)
- [package-lock.json](https://github.com/reeper316099/Worldloom/blob/main/package-lock.json)
- [package.json](https://github.com/reeper316099/Worldloom/blob/main/package.json)
- [scripts/dev.mjs](https://github.com/reeper316099/Worldloom/blob/main/scripts/dev.mjs)

</details>



## Purpose and Scope
This page defines the core architectural, domain, and UI terms specific to Worldloom. Each entry provides a technical definition, operational semantics, and direct source-code citations pointing to Go schemas, repositories, storage engines, and rendering pipelines where the concept is implemented.

---

## Core Data Entities & Schema Models

### World
The root container representing an entire fictional universe, TTRPG campaign, or lore repository. It aggregates metadata, continuities, sources, arcs, tier systems, and user progress.
- **Code Entity:** `World` type and related configuration structs defined in [go/internal/shared/schemas.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go) [go/internal/shared/schemas.go:96-254](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L96-L254).
- **Storage:** Persisted as `world.json` at the root of each world directory via `jsonstore` [docs/ARCHITECTURE.md:28](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L28).

### Page
The fundamental atomic unit of information in Worldloom. Represents a character, location, item, event, or custom entity type. Contains YAML frontmatter metadata and a Markdown prose body.
- **Code Entity:** `Page` model and parsing/serialization logic defined in [go/internal/server/pagefile.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/pagefile.go) [go/internal/server/pagefile.go:1-1](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/pagefile.go#L1) and [go/internal/shared/schemas.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go) [go/internal/shared/schemas.go:1-1](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L1).

### Arc
A narrative chronological block (e.g., "Season 1", "Act I") defined by chapter or episode number ranges across sources. Used for coarse-grained spoiler gating.
- **Code Entity:** `Arc` struct defined in [go/internal/shared/schemas.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go) [go/internal/shared/schemas.go:184-190](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L184-L190).

### Continuity
A distinct timeline or canon track (e.g., "Web Novel" vs. "Anime Adaptation") within a multi-continuity world. Pages can apply to all or specific continuities.
- **CodeEntity:** `Continuity` struct defined in [go/internal/shared/schemas.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go) [go/internal/shared/schemas.go:96-102](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L96-L102).

### Canon
The active truth framework of the world. Worldloom supports multi-continuity canon where a single page contains diverging facts across different adaptations [README.md:5](https://github.com/reeper316099/Worldloom/blob/main/README.md#L5).

### Source
An external media publication or medium (novel volume, anime episode, TTRPG session) tracked to measure reader consumption progress.
- **Code Entity:** `Source` struct defined in [go/internal/shared/schemas.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go) [go/internal/shared/schemas.go:135-144](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L135-L144).

### Type Pack & Starter World
Bundled collections of pre-configured entity types and fully invented demo worlds (such as *The Ashen Ascent* and *Gloamreach Campaign*) shipped under `starter-worlds/` and unpacked via `starters.go` [README.md:46](https://github.com/reeper316099/Worldloom/blob/main/README.md#L46).

```mermaid
graph TD
    node_world["Continuity struct<br/>[schemas.go]"] -->|"groups"| node_source["Source struct<br/>[schemas.go]"]
    node_world -->|"spans"| node_arc["Arc struct<br/>[schemas.go]"]
    node_world -->|"tracks"| node_progress["Progress struct<br/>[schemas.go]"]
    node_page["Page model<br/>[pagefile.go]"] -->|"belongs to"| node_world
    
    classDef default stroke:#000,fill:none;
```
*Diagram 1: Core Schema Hierarchy Mapping to Go Entities*

Sources: [go/internal/shared/schemas.go:96-254](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L96-L254), [go/internal/server/pagefile.go:1-1](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/pagefile.go#L1)

---

## Storage & Persistence Layer

### WorldRepo
The central repository class responsible for ingesting, indexing, caching, validating, and mutating a single world's files on disk. Maintains in-memory maps of pages, search indexes, and transaction history.
- **Code Entity:** `WorldRepo` defined in [go/internal/server/repo.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go) [docs/ARCHITECTURE.md:26](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L26).

### WorldManager
The server-side bootstrap and lifecycle supervisor that discovers world folders, instantiates `WorldRepo` instances, handles cryptographic unlocking, and coordinates active world sessions.
- **Code Entity:** `manager.go` in [go/internal/server](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server) [docs/ARCHITECTURE.md:25](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L25).

### Codec / Encryption
The at-rest security layer providing transparent AES-256-GCM encryption/decryption of `world.json`, JSON schemas, and markdown page files using a user-supplied passphrase.
- **Code Entity:** Encryption codec implemented in [go/internal/jsonstore/codec.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/jsonstore/codec.go) and `cryptoworld.go` [docs/SECURITY.md:14](https://github.com/reeper316099/Worldloom/blob/main/docs/SECURITY.md#L14).

### App-Data Folder & WORLDLOOM_DATA_DIR
The local filesystem directory where Worldloom stores all user worlds, backups, and configurations. By default points to OS-specific application data paths, but can be explicitly overridden by setting the `WORLDLOOM_DATA_DIR` environment variable [README.md:38](https://github.com/reeper316099/Worldloom/blob/main/README.md#L38).

### Transaction / Undo
An atomic operation log maintained by `WorldRepo` that records state snapshots prior to modifications, enabling rollback and undo functionality for bulk edits, renames, and migrations [docs/ARCHITECTURE.md:26](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L26).

### Bundle & Folder Sync
Mechanisms for exporting self-contained, spoiler-safe `.worldloom` zip archives or performing three-way folder synchronization across local directories without relying on a central cloud server [README.md:10](https://github.com/reeper316099/Worldloom/blob/main/README.md#L10).

### Virtual folder
A hierarchical arrangement of worlds managed via `config/folders.json` ([go/internal/server/folders.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders.go)), allowing users to organize flat on-disk world repositories into nested folders in the sidebar UI [docs/ARCHITECTURE.md:25](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L25).

```mermaid
graph TD
    node_manager["WorldManager<br/>[manager.go]"] -->|"instantiates"| node_repo["WorldRepo<br/>[repo.go]"]
    node_repo -->|"uses store"| node_jsonstore["jsonstore engine<br/>[store.go]"]
    node_jsonstore -->|"applies codec"| node_codec["Encryption Codec<br/>[codec.go]"]
    node_repo -->|"watches changes"| node_watcher["Watcher<br/>[watcher.go]"]
    
    classDef default stroke:#000,fill:none;
```
*Diagram 2: Storage and Repository Architecture*

Sources: [go/internal/server/repo.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go), [go/internal/server/manager.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go), [go/internal/jsonstore/codec.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/jsonstore/codec.go), [docs/ARCHITECTURE.md:25-28](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L25-L28)

---

## Wiki Syntax & Rendering Engine

### Wikilink
An internal reference link using double brackets (e.g., `[[Page Title]]` or `[[Slug|Custom Label]]`) that resolves dynamically to target pages or sections within the repository.
- **Code Entity:** Handled via [go/internal/wikisyntax](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax) link extraction and rendering [docs/ARCHITECTURE.md:6](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L6).

### Redlink
A wikilink pointing to a page title or slug that does not currently exist in the repository. Rendered with distinct visual styling (`.redlink`) and configured to trigger quick-creation workflows on click.
- **Code Entity:** Resolved via link mapping in [go/internal/wikisyntax/links.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/links.go) [docs/ARCHITECTURE.md:6](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L6).

### Claim
An inline assertion marked within lore text with epistemological status classifications (`confirmed`, `inferred`, `theory`, or `retconned`).
- **Code Entity:** Extracted and parsed in [go/internal/wikisyntax](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax) [docs/ARCHITECTURE.md:6](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L6).

### Citation
An inline reference anchor pointing to an external source or chapter milestone (`{{src: Source Name}}`).
- **Code Entity:** Rendered via [go/internal/wikisyntax](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax) directives [docs/ARCHITECTURE.md:6](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L6).

### Infobox
A structured sidebar rendering key-value attributes defined by an entity type schema for a given page.
- **Code Entity:** `infobox.go` in [go/internal/server](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server) [docs/ARCHITECTURE.md:7](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L7).

### Board & Tier Ladder
Visual organizational tools. A **Tier Ladder** structures power scaling or hierarchy tiers (`TierSystem` in [go/internal/shared/schemas.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go)), while a **Board** provides a Kanban or tier-list card arrangement interface [README.md:8](https://github.com/reeper316099/Worldloom/blob/main/README.md#L8).

Sources: [go/internal/wikisyntax](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax), [go/internal/shared/schemas.go:208-250](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L208-L250)

---

## Spoilers, Visibility & Security

### Viewer
The runtime context object describing who is inspecting content—including their role (`author`, `reader`), active continuity, and consumer progress markers.
- **Code Entity:** Implemented in [go/internal/server/visibility.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/visibility.go) [docs/ARCHITECTURE.md:27](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L27).

### Reveal & Gate
A visibility barrier (`Reveal`) attached to pages, markdown blocks, fields, or relations. Consists of either a source chapter requirement (`{sourceId, at}`) or an arc milestone (`{arcId}`).
- **Code Entity:** `Reveal` struct defined in [go/internal/shared/schemas.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go) [go/internal/shared/schemas.go:52-92](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L52-L92).

### Progress
The user's current consumption state across all tracked sources, plus explicit manual item reveals and implied floor calculation rules.
- **Code Entity:** `Progress` struct defined in [go/internal/shared/schemas.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go) [go/internal/shared/schemas.go:252-254](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L252-L254).

### DM Block
A container directive (`:::dm`) in Markdown prose reserved exclusively for Dungeon Masters or Game Masters.
- **Code Entity:** Filtered out when `player=1` or `hideDm` is enforced in [go/internal/server/visibility.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/visibility.go) [docs/SPOILERS.md:7](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L7).

### Player View
An execution mode (`player=1`) that strips all `dmOnly` pages and `:::dm` blocks from API responses to prepare safe views for TTRPG players [docs/SPOILERS.md:7](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L7).

### hideTitles
A global setting that completely masks the titles of spoiler-gated pages across search, hover cards, and link rendering (replacing them with generic placeholders), preventing title leaks [docs/SPOILERS.md:7](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L7).

### Lorekeeper Link
An optional, loopback-only local integration (`127.0.0.1`) connecting a Worldloom source to an external Lorekeeper application instance to automatically synchronize reading/watching progress. Disabled by default [README.md:9](https://github.com/reeper316099/Worldloom/blob/main/README.md#L9), [go/internal/shared/schemas.go:171-175](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L171-L175).

Sources: [go/internal/shared/schemas.go:52-92](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L52-L92), [go/internal/shared/schemas.go:252-254](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L252-L254), [go/internal/server/visibility.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/visibility.go), [docs/SPOILERS.md:3-10](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L3-L10)

---

## Desktop Runtime, Build & Execution

### Wails Asset Handler
The desktop integration mechanism in [go/desktop](https://github.com/reeper316099/Worldloom/blob/main/go/desktop) where the UI and `/api/v1` routes are served **in-process** without opening a TCP port, communicating via Wails runtime bindings and events [docs/ARCHITECTURE.md:18-23](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L18-L23).

### Smoke Mode
A validation run mode invoked via desktop bindings or `smoke.sh` to test application startup, data directory resolution, and core server routes [docs/ARCHITECTURE.md:19](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L19).

### webbuild
A Node-free UI build tool located at [go/cmd/webbuild](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild) that reads [package-lock.json](https://github.com/reeper316099/Worldloom/blob/main/package-lock.json), downloads verified npm production tarballs against integrity hashes, and bundles the React frontend using esbuild into [go/internal/ui/dist](https://github.com/reeper316099/Worldloom/blob/main/go/internal/ui/dist) for binary embedding [docs/ARCHITECTURE.md:12](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L12), [docs/ARCHITECTURE.md:34](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L34).

Sources: [go/desktop/main.go](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/main.go), [go/cmd/webbuild](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild), [docs/ARCHITECTURE.md:18-34](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L18-L34)
