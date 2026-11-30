# Sync, Integrations and Starter Content

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [go/internal/server/starters_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/starters_test.go)
- [go/internal/server/sync.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go)

</details>



This page provides a high-level overview of offline synchronization via bundles and folder shares, local loopback integration with the Lorekeeper progress-tracking application, and bundled starter worlds and type packs. 

As a local-first application, Worldloom avoids cloud dependencies while offering structured mechanisms for peer-to-peer data sharing and pre-configured campaign setups. For comprehensive technical specifications, see the child pages:
- [Bundles and Three-Way Folder Sync](Bundles-and-Three-Way-Folder-Sync)
- [Lorekeeper Progress Link](Lorekeeper-Progress-Link)
- [Starter Worlds and Type Packs](Starter-Worlds-and-Type-Packs)

Sources: [go/internal/server/sync.go:14-89](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L14-L89), [go/internal/server/starters_test.go:12-38](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/starters_test.go#L12-L38)

---

## 7.1 Bundles and Three-Way Folder Sync

Worldloom handles offline sharing through portable `.worldloom-bundle` files and continuous folder synchronization over local network shares, USB drives, or directory-synced folders (such as Dropbox or iCloud). 

Bundles encapsulate a world's pages, metadata, relation maps, and timelines, optionally sealed with a passphrase using `scrypt` key derivation and `AES-GCM` encryption [go/internal/server/sync.go:91-98](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L91-L98). When importing or merging a bundle, `WorldRepo` executes a three-way merge strategy against a shared state baseline [go/internal/server/sync.go:147-186](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L147-L186). Conflicts are handled by comparing content hashes (`pageHash`) [go/internal/server/sync.go:50-58](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L50-L58), allowing safe multi-device iteration without centralized servers.

For details, see [Bundles and Three-Way Folder Sync](Bundles-and-Three-Way-Folder-Sync).

```mermaid
graph TD
    sub_CodeEntities["Code Entity Space"]
    BundleGen["makeBundle() go/internal/server/sync.go:69"] --> Encode["EncodeBundle() go/internal/server/sync.go:92"]
    Encode --> Sealed["sealWithPassphrase() go/internal/server/cryptoworld.go"]
    SyncState["readState() go/internal/server/sync.go:156"] --> PageHash["pageHash() go/internal/server/sync.go:50"]
    FolderSync["MarkSynced() go/internal/server/sync.go:197"] --> Atomic["AtomicWrite() go/internal/jsonstore/atomic.go"]
    
    classDef default fill:none,stroke:#000,stroke-width:1px;
```
*Figure 7.1: Code mapping for synchronization and bundle generation routines.*

Sources: [go/internal/server/sync.go:14-204](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/sync.go#L14-L204)

---

## 7.2 Lorekeeper Progress Link

To automatically synchronize reading or viewing progress without leaking user data to external services, Worldloom includes an opt-in integration with the companion *Lorekeeper* app.

The server polls Lorekeeper’s local API (`GET /api/v1/entries`) exclusively over loopback addresses (`127.0.0.1`, `localhost`, `::1`) with a short timeout. This integration is strictly disabled by default and ensures that personal data never traverses an external network. Users map local sources to Lorekeeper entries, updating spoiler visibility gates automatically as consumed media progresses.

For details, see [Lorekeeper Progress Link](Lorekeeper-Progress-Link).

```mermaid
graph TD
    sub_LorekeeperIntegration["Lorekeeper Integration Space"]
    SettingsUI["SettingsUI apps/web"] --> ServerAPI["Server API go/internal/server"]
    ServerAPI --> LoopbackClient["Loopback Fetch Client go/internal/server/lorekeeper.go"]
    LoopbackClient --> LocalAPI["Lorekeeper Local API GET /api/v1/entries"]
    LocalAPI --> ProgressSync["progress sync go/internal/server/lorekeeper.go"]
    
    classDef default fill:none,stroke:#000,stroke-width:1px;
```
*Figure 7.2: Integration path linking web settings to local Lorekeeper API endpoints.*

Sources: [go/internal/server/starters_test.go:56-108](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/starters_test.go#L56-L108)

---

## 7.3 Starter Worlds and Type Packs

To help users bootstrap new projects, Worldloom includes built-in starter worlds and type packs shipped with the application. These include programmatic templates and installation endpoints defined in the server backend [go/internal/server/starters_test.go:12-38](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/starters_test.go#L12-L38).

These packages generate two flagship templates:
1. **The Ashen Ascent**: A rich demo world demonstrating continuities, arcs, timeline events, and spoiler-gated entities [go/internal/server/starters_test.go:39-54](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/starters_test.go#L39-L54).
2. **Gloamreach Campaign**: A TTRPG-oriented starter world tailored for game masters, featuring NPC, quest, session-log, and faction entity types alongside specialized schema rules [go/internal/server/starters_test.go:110-132](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/starters_test.go#L110-L132).

Install endpoints allow users to initialize these packs directly into their active workspace [go/internal/server/starters_test.go:23-27](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/starters_test.go#L23-L27).

For details, see [Starter Worlds and Type Packs](Starter-Worlds-and-Type-Packs).

Sources: [go/internal/server/starters_test.go:12-144](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/starters_test.go#L12-L144)

---
