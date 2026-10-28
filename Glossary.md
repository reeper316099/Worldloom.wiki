<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/reeper316099/Worldloom/blob/main/README.md)
- [apps/web/src/screens/PageScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/PageScreen.tsx)
- [docs/SPOILERS.md](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md)
- [packages/server/src/repo.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/repo.ts)
- [packages/shared/src/schemas.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts)
- [packages/wikisyntax/src/render.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts)
- [scripts/adhoc-sign.cjs](https://github.com/reeper316099/Worldloom/blob/main/scripts/adhoc-sign.cjs)

</details>



## Purpose and Scope
This page defines the core architectural, domain, and UI terms specific to Worldloom. Each entry provides a technical definition, operational semantics, and direct source-code citations pointing to schemas, repositories, and rendering pipelines where the concept is implemented.

---

## Core Data Entities & Schema Models

### World
The root container representing an entire fictional universe, TTRPG campaign, or lore repository. It aggregates metadata, continuities, sources, arcs, tier systems, and user progress.
- **Code Entity:** `World` type and `WorldSchema` defined in `packages/shared/src/schemas.ts:82-100` [packages/shared/src/schemas.ts:82-100](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L82-L100).
- **Storage:** Persisted as `world.json` at the root of each world directory via `WorldFile` (`packages/server/src/repo.ts:103`) [packages/server/src/repo.ts:103](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/repo.ts#L103).

### Page
The fundamental atomic unit of information in Worldloom. Represents a character, location, item, event, or custom entity type. Contains YAML frontmatter metadata and a Markdown prose body.
- **Code Entity:** `PageMetaSchema`, `Page`, and `PageMeta` defined in `packages/shared/src/schemas.ts:138-156` [packages/shared/src/schemas.ts:138-156](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L138-L156).
- **Parsing/Serialization:** Managed by `parsePageFile()` and `serializePage()` in `packages/server/src/pagefile.ts` [packages/server/src/pagefile.ts:1-1](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/pagefile.ts#L1-L1).

### Arc
A narrative chronological block (e.g., "Season 1", "Act I") defined by chapter or episode number ranges across sources. Used for coarse-grained spoiler gating.
- **Code Entity:** `ArcSchema` and `Arc` type defined in `packages/shared/src/schemas.ts:44-51` [packages/shared/src/schemas.ts:44-51](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L44-L51).

### Continuity
A distinct timeline or canon track (e.g., "Web Novel" vs. "Anime Adaptation") within a multi-continuity world. Pages can apply to all or specific continuities.
- **Code Entity:** `ContinuitySchema` and `Continuity` type defined in `packages/shared/src/schemas.ts:13-20` [packages/shared/src/schemas.ts:13-20](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L13-L20).

### Canon
The active truth framework of the world. Worldloom supports multi-continuity canon where a single page contains diverging facts across different adaptations [README.md:5](https://github.com/reeper316099/Worldloom/blob/main/README.md#L5).

### Source
An external media publication or medium (novel volume, anime episode, TTRPG session) tracked to measure reader consumption progress.
- **Code Entity:** `SourceSchema` and `Source` type defined in `packages/shared/src/schemas.ts:26-42` [packages/shared/src/schemas.ts:26-42](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L26-L42).

### Type Pack & Starter World
Bundled collections of pre-configured entity types (`packages/shared/src/schemas.ts:121-130`) [packages/shared/src/schemas.ts:121-130](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L121-L130) and fully invented demo worlds (such as *The Ashen Ascent* and *Gloamreach Campaign*) built via the starter DSL (`starter-worlds/src/dsl.ts`) to bootstrap new users [README.md:46](https://github.com/reeper316099/Worldloom/blob/main/README.md#L46).

```mermaid
graph TD
    A["WorldSchema"] -->|"contains"| B["ContinuitySchema"]
    A -->|"contains"| C["SourceSchema"]
    A -->|"contains"| D["ArcSchema"]
    A -->|"contains"| E["ProgressSchema"]
    F["PageMetaSchema"] -->|"references"| A["WorldSchema"]
    
    classDef default stroke:#000,fill:none;
```
*Diagram 1: Core Schema Hierarchy Mapping*

Sources: `packages/shared/src/schemas.ts:13-100`, `packages/shared/src/schemas.ts:138-156`

---

## Storage & Persistence Layer

### WorldRepo
The central repository class responsible for ingesting, indexing, caching, validating, and mutating a single world's files on disk. Maintains in-memory maps of pages, search indexes, and transaction history.
- **Code Entity:** `WorldRepo` class defined in `packages/server/src/repo.ts:46-80` [packages/server/src/repo.ts:46-80](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/repo.ts#L46-L80).

### WorldManager
The server-side bootstrap and lifecycle supervisor that discovers world folders, instantiates `WorldRepo` instances, handles cryptographic unlocking, and coordinates active world sessions.
- **Code Entity:** Managed via `manager.ts` and repository initialization (`packages/server/src/repo.ts:101-121`) [packages/server/src/repo.ts:101-121](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/repo.ts#L101-L121).

### Codec / Encryption
The at-rest security layer providing transparent AES-GCM encryption/decryption of `world.json`, JSON schemas, and markdown page files using a user-supplied passphrase.
- **Code Entity:** `Codec` interface and implementation in `packages/jsonstore/src/codec.ts` (invoked via `WorldRepo.rd()` and `WorldRepo.wr()` at `packages/server/src/repo.ts:86-91`) [packages/server/src/repo.ts:86-91](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/repo.ts#L86-L91).

### App-Data Folder & WORLDLOOM_DATA_DIR
The local filesystem directory where Worldloom stores all user worlds, backups, and configurations. By default points to OS-specific application data paths, but can be explicitly overridden by setting the `WORLDLOOM_DATA_DIR` environment variable [README.md:34](https://github.com/reeper316099/Worldloom/blob/main/README.md#L34).

### Transaction / Undo
An atomic operation log maintained by `WorldRepo` (`packages/server/src/repo.ts:34-38`) that records state snapshots prior to modifications, enabling rollback and undo functionality for bulk edits, renames, and migrations [packages/server/src/repo.ts:34-38](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/repo.ts#L34-L38).

### Bundle & Folder Sync
Mechanisms for exporting self-contained, spoiler-safe `.worldloom` zip archives (`packages/server/src/transfer.ts`) or performing three-way folder synchronization across local directories without relying on a central cloud server [README.md:10](https://github.com/reeper316099/Worldloom/blob/main/README.md#L10).

### Ad-Hoc Signing
A macOS build script (`scripts/adhoc-sign.cjs`) that applies a local cryptographic signature to the Electron app bundle during packaging when formal Apple Developer certificates (`CSC_LINK`) are absent, converting "damaged app" errors into standard Gatekeeper prompts [scripts/adhoc-sign.cjs:7-13](https://github.com/reeper316099/Worldloom/blob/main/scripts/adhoc-sign.cjs#L7-L13).

```mermaid
graph TD
    A["WorldManager"] -->|"spawns"| B["WorldRepo"]
    B -->|"reads/writes"| C["JsonFile"]
    C -->|"applies"| D["Codec"]
    B -->|"triggers"| E["watchDir"]
    
    classDef default stroke:#000,fill:none;
```
*Diagram 2: Storage and Repository Architecture*

Sources: `packages/server/src/repo.ts:46-121`, `packages/jsonstore/src/`

---

## Wiki Syntax & Rendering Engine

### Wikilink
An internal reference link using double brackets (e.g., `[[Page Title]]` or `[[Slug|Custom Label]]`) that resolves dynamically to target pages or sections within the repository.
- **Code Entity:** Parsed via `parseLinkInner()` and rendered in `packages/wikisyntax/src/render.ts:113-123` [packages/wikisyntax/src/render.ts:113-123](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L113-L123).

### Redlink
A wikilink pointing to a page title or slug that does not currently exist in the repository. Rendered with distinct visual styling (`.redlink`) and configured to trigger quick-creation workflows on click.
- **Code Entity:** `LinkResolution` interface with `exists: false` at `packages/wikisyntax/src/render.ts:15-22` [packages/wikisyntax/src/render.ts:15-22](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L15-L22).

### Claim
An inline assertion marked within lore text with epistemological status classifications (`confirmed`, `inferred`, `theory`, or `retconned`).
- **Code Entity:** `ClaimKind` and parsing logic defined in `packages/wikisyntax/src/render.ts:12-13, 128-135` [packages/wikisyntax/src/render.ts:12-13, 128-135](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L12-L13).

### Citation
An inline reference anchor pointing to an external source or chapter milestone (`{{src: Source Name}}`).
- **Code Entity:** Rendered and extracted in `packages/wikisyntax/src/render.ts:124-127` [packages/wikisyntax/src/render.ts:124-127](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L124-L127).

### Infobox
A structured sidebar rendering key-value attributes defined by an entity type schema for a given page.
- **Code Entity:** `buildInfobox()` and HTML generators in `packages/server/src/infobox.ts` (invoked via `packages/server/src/repo.ts:18`) [packages/server/src/repo.ts:18](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/repo.ts#L18).

### Board & Tier Ladder
Visual organizational tools. A **Tier Ladder** structures power scaling or hierarchy tiers (`TierSystemSchema` at `packages/shared/src/schemas.ts:53-69`), while a **Board** provides a Kanban or tier-list card arrangement interface [README.md:8](https://github.com/reeper316099/Worldloom/blob/main/README.md#L8).

Sources: `packages/wikisyntax/src/render.ts:12-135`, `packages/shared/src/schemas.ts:53-69`

---

## Spoilers, Visibility & Security

### Viewer
The runtime context object describing who is inspecting content—including their role (`author`, `reader`), active continuity, and consumer progress markers.
- **Code Entity:** `Viewer` type interface referenced in `packages/server/src/repo.ts:19` and implemented in `packages/server/src/visibility.ts` [packages/server/src/repo.ts:19](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/repo.ts#L19).

### Reveal & Gate
A visibility barrier (`RevealSchema`) attached to pages, markdown blocks, fields, or relations. Consists of either a source chapter requirement (`{sourceId, at}`) or an arc milestone (`{arcId}`).
- **Code Entity:** `RevealSchema` and `Reveal` type defined in `packages/shared/src/schemas.ts:7-11` [packages/shared/src/schemas.ts:7-11](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L7-L11).

### Progress
The user's current consumption state across all tracked sources, plus explicit manual item reveals and implied floor calculation rules (`impliedFloor`).
- **Code Entity:** `ProgressSchema` and `Progress` type defined in `packages/shared/src/schemas.ts:71-80` [packages/shared/src/schemas.ts:71-80](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L71-L80).

### DM Block
A container directive (`:::dm`) in Markdown prose reserved exclusively for Dungeon Masters or Game Masters.
- **Code Entity:** Filtered out when `hideDm: true` is passed in `RenderOptions` (`packages/wikisyntax/src/render.ts:27-28`) [packages/wikisyntax/src/render.ts:27-28](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L27-L28).

### Player View
An execution mode (`player=1`) that strips all `dmOnly` pages and `:::dm` blocks from API responses to prepare safe views for TTRPG players [docs/SPOILERS.md:7](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L7).

### hideTitles
A global setting that completely masks the titles of spoiler-gated pages across search, hover cards, and link rendering (replacing them with generic placeholders), preventing title leaks [docs/SPOILERS.md:7](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L7).

### Lorekeeper Link
An optional, loopback-only local integration (`127.0.0.1`) connecting a Worldloom source to an external Lorekeeper application instance to automatically synchronize reading/watching progress. Disabled by default [README.md:9, packages/shared/src/schemas.ts:38-40](https://github.com/reeper316099/Worldloom/blob/main/README.md#L9).

```mermaid
graph TD
    A["Viewer"] -->|"evaluated against"| B["RevealSchema"]
    B -->|"checked by"| C["revealSatisfied"]
    C -->|"filters content in"| D["render() / redact()"]
    D -->|"produces"| E["RenderResult"]
    
    classDef default stroke:#000,fill:none;
```
*Diagram 3: Spoiler Enforcement and Rendering Pipeline*

Sources: `packages/shared/src/schemas.ts:7-80`, `packages/wikisyntax/src/render.ts:24-52`, `docs/SPOILERS.md:3-10`
