<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/PRIVACY_AND_SYNC.md](https://github.com/reeper316099/Worldloom/blob/main/docs/PRIVACY_AND_SYNC.md)
- [packages/server/src/sync.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/sync.ts)

</details>



This page provides a high-level overview of offline synchronization via bundles and folder shares, local loopback integration with the Lorekeeper progress-tracking application, and bundled starter worlds and type packs. 

As a local-first application, Worldloom avoids cloud dependencies while offering structured mechanisms for peer-to-peer data sharing and pre-configured campaign setups. For comprehensive technical specifications, see the child pages:
- [Bundles and Three-Way Folder Sync](Bundles-and-Three-Way-Folder-Sync)
- [Lorekeeper Progress Link](Lorekeeper-Progress-Link)
- [Starter Worlds and Type Packs](Starter-Worlds-and-Type-Packs)

---

## 7.1 Bundles and Three-Way Folder Sync

Worldloom handles offline sharing through portable `.worldloom-bundle` files and continuous folder synchronization over local network shares, USB drives, or directory-synced folders (such as Dropbox or iCloud). 

Bundles encapsulate a world's pages, metadata, relation maps, and timelines, optionally sealed with a passphrase using `scrypt` key derivation and `AES-GCM` encryption [docs/PRIVACY_AND_SYNC.md:21](https://github.com/reeper316099/Worldloom/blob/main/docs/PRIVACY_AND_SYNC.md#L21). When importing or merging a bundle, `planMerge` in `packages/server/src/sync.ts` executes a three-way merge strategy against a shared state baseline [docs/PRIVACY_AND_SYNC.md:22](https://github.com/reeper316099/Worldloom/blob/main/docs/PRIVACY_AND_SYNC.md#L22). Conflicts are handled by comparing content hashes (`pageHash`) [packages/server/src/sync.ts:31-34](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/sync.ts#L31-L34), allowing safe multi-device iteration without centralized servers.

For details, see [Bundles and Three-Way Folder Sync](Bundles-and-Three-Way-Folder-Sync).

```mermaid
graph TD
    sub:CodeEntities ["Code Entity Space"]
    BundleGen["makeBundle() packages/server/src/sync.ts:43"] --> Encode["encodeBundle() packages/server/src/sync.ts:56"]
    Encode --> Sealed["sealWithPassphrase() packages/server/src/crypto-world.ts"]
    MergePlan["planMerge() packages/server/src/sync.ts:89"] --> PageHash["pageHash() packages/server/src/sync.ts:31"]
    FolderSync["Folder Sync .worldloom-sync docs/PRIVACY_AND_SYNC.md:23"] --> Atomic["atomicWrite() packages/jsonstore"]
    
    classDef default fill:none,stroke:#000,stroke-width:1px;
```
*Figure 7.1: Code mapping for synchronization and bundle generation routines.*

**Sources:** [docs/PRIVACY_AND_SYNC.md:20-23](https://github.com/reeper316099/Worldloom/blob/main/docs/PRIVACY_AND_SYNC.md#L20-L23), [packages/server/src/sync.ts:31-122](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/sync.ts#L31-L122)

---

## 7.2 Lorekeeper Progress Link

To automatically synchronize reading or viewing progress without leaking user data to external services, Worldloom includes an opt-in integration with the companion *Lorekeeper* app [docs/PRIVACY_AND_SYNC.md:12-14](https://github.com/reeper316099/Worldloom/blob/main/docs/PRIVACY_AND_SYNC.md#L12-L14).

The server polls Lorekeeper’s local API (`GET /api/v1/entries`) exclusively over loopback addresses (`127.0.0.1`, `localhost`, `::1`) with a short 5-second timeout [docs/PRIVACY_AND_SYNC.md:14](https://github.com/reeper316099/Worldloom/blob/main/docs/PRIVACY_AND_SYNC.md#L14). This integration is strictly disabled by default and ensures that personal data never traverses an external network [docs/PRIVACY_AND_SYNC.md:14](https://github.com/reeper316099/Worldloom/blob/main/docs/PRIVACY_AND_SYNC.md#L14). Users map local sources to Lorekeeper entries in the Canon settings, updating spoiler visibility gates automatically as consumed media progresses [docs/PRIVACY_AND_SYNC.md:15-16](https://github.com/reeper316099/Worldloom/blob/main/docs/PRIVACY_AND_SYNC.md#L15-L16).

For details, see [Lorekeeper Progress Link](Lorekeeper-Progress-Link).

```mermaid
graph TD
    sub:LorekeeperIntegration ["Lorekeeper Integration Space"]
    SettingsUI["SettingsUI apps/web"] --> ServerAPI["Fastify /api/lorekeeper packages/server"]
    ServerAPI --> LoopbackClient["Loopback Fetch Client docs/PRIVACY_AND_SYNC.md:14"]
    LoopbackClient --> LocalAPI["Lorekeeper Local API GET /api/v1/entries"]
    LocalAPI --> ProgressSync["progress sync packages/server/src/lorekeeper.ts"]
    
    classDef default fill:none,stroke:#000,stroke-width:1px;
```
*Figure 7.2: Integration path linking web settings to local Lorekeeper API endpoints.*

**Sources:** [docs/PRIVACY_AND_SYNC.md:12-19](https://github.com/reeper316099/Worldloom/blob/main/docs/PRIVACY_AND_SYNC.md#L12-L19)

---

## 7.3 Starter Worlds and Type Packs

To help users bootstrap new projects, Worldloom includes a built-in domain-specific language (DSL) located in `starter-worlds/src` (comprising `dsl.ts`, `series.ts`, `campaign.ts`, and `build.ts`) that programmatically constructs pre-populated worlds [Starter Worlds and Type Packs](Starter-Worlds-and-Type-Packs).

These packages generate two flagship templates:
1. **The Ashen Ascent**: A rich demo world demonstrating continuities, arcs, timeline events, and spoiler-gated entities [The Ashen Ascent (Demo World)](The-Ashen-Ascent-Demo-World).
2. **Gloamreach Campaign**: A TTRPG-oriented starter world tailored for game masters, featuring NPC, quest, session-log, and faction entity types alongside specialized schema rules [Gloamreach Campaign (TTRPG Starter)](Gloamreach-Campaign-TTRPG-Starter).

Install endpoints (`starters.ts` and `packs.ts`) allow users to initialize these packs directly into their active workspace [Starter Worlds and Type Packs](Starter-Worlds-and-Type-Packs).

For details, see [Starter Worlds and Type Packs](Starter-Worlds-and-Type-Packs).

**Sources:** [docs/PRIVACY_AND_SYNC.md:1-23](https://github.com/reeper316099/Worldloom/blob/main/docs/PRIVACY_AND_SYNC.md#L1-L23)
