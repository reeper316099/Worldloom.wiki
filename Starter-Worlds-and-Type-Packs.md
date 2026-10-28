<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/src/screens/TypesScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/TypesScreen.tsx)
- [packages/server/src/packs.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/packs.ts)
- [packages/server/src/starters.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/starters.ts)
- [packages/server/test/starters.test.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/starters.test.ts)
- [starter-worlds/gloamreach-campaign/world.json](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/gloamreach-campaign/world.json)
- [starter-worlds/src/build.ts](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/src/build.ts)
- [starter-worlds/src/campaign.ts](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/src/campaign.ts)
- [starter-worlds/src/dsl.ts](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/src/dsl.ts)
- [starter-worlds/src/series.ts](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/src/series.ts)
- [starter-worlds/the-ashen-ascent/pages/character/mira-ashgrove.md](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/pages/character/mira-ashgrove.md)
- [starter-worlds/the-ashen-ascent/relations.json](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/relations.json)
- [starter-worlds/the-ashen-ascent/world.json](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/world.json)

</details>



Worldloom includes pre-bundled starter worlds and type packs designed to showcase platform capabilities such as multi-continuity tracking, spoiler gating, DM-only content, and TTRPG campaign management. Users can instantly instantiate these worlds or import/export type definitions via dedicated server endpoints.

For detailed breakdowns of the bundled demo worlds, see the child pages:
- [The Ashen Ascent (Demo World)](The-Ashen-Ascent-Demo-World)
- [Gloamreach Campaign (TTRPG Starter)](Gloamreach-Campaign-TTRPG-Starter)

---

## 1. Starter World Domain Specific Language (DSL)

Starter worlds are authored using a TypeScript-based Domain Specific Language (DSL) located in `starter-worlds/src/`. The DSL defines page structures, relations, timelines, and gating secrets using typed interfaces like `StarterWorld`, `PageDef`, `RelationDef`, and `TimelineDef` defined in `starter-worlds/src/dsl.ts:3-48`.

The build script (`starter-worlds/src/build.ts`) compiles these TypeScript definitions into on-disk JSON structures (`world.json`, `relations.json`, `timeline.json`) and Markdown page files (`starter-worlds/src/build.ts:20-47`). This ensures that the committed static starter assets match the programmatic definitions tested in test suites like `packages/server/test/starters.test.ts:23-32`.

### Starter Generation Architecture
```mermaid
graph TD
    sub5["Natural Language Space: Starter Definition"]
    sub5 -->|Authoring| n1["Series and Campaign Data"]
    n1 -->|Compiled via| n2["starter-worlds/src/build.ts"]
    
    sub6["Code Entity Space: Build & Install Engine"]
    n2 -->|Executes| n3["buildWorld(w: StarterWorld, outDir: string)"]
    n3 -->|Parses via| n4["WorldSchema (@worldloom/shared)"]
    n3 -->|Serializes via| n5["serializePage() (packages/server/src/pagefile.ts)"]
    n3 -->|Writes Files| n6["world.json, relations.json, timeline.json, pages/*.md"]
    
    n7["packages/server/src/starters.ts"] -->|Exposes| n8["listStarters()"]
    n7 -->|Exposes| n9["installStarter()"]
    n6 -.->|Read by| n8
```
*Sources: starter-worlds/src/dsl.ts:1-48, starter-worlds/src/build.ts:20-47, packages/server/src/starters.ts:21-54*

Sources: `starter-worlds/src/dsl.ts:1-48`, `starter-worlds/src/build.ts:20-47`, `packages/server/src/starters.ts:21-54`

---

## 2. Built-in Type Packs

Worldloom separates domain modeling schemas from individual worlds via reusable type packs. Defined in `packages/server/src/packs.ts`, built-in packs supply pre-configured entity types, custom fields, and Markdown body templates [packages/server/src/packs.ts:8-66].

Two core type packs are built into the platform:
1. `series-lore` (`SERIES_PACK`): Geared toward web novels, anime, and serial fiction, featuring entity types for characters, factions, locations, abilities, items, races, concepts, and tier systems [packages/server/src/packs.ts:8-46].
2. `ttrpg-campaign` (`CAMPAIGN_PACK`): Geared toward tabletop roleplaying games, providing entity types for player characters, NPCs, locations, factions, quests, session logs, and items with native support for DM-only blocks [packages/server/src/packs.ts:48-64].

Users can export, import, or modify these schemas dynamically via the UI in `apps/web/src/screens/TypesScreen.tsx:45-57` or through REST endpoints backed by `TypePackSchema` [@worldloom/shared].

### Type Pack Integration Architecture
```mermaid
graph TD
    sub1["Natural Language Space: Schema Concepts"]
    sub1 -->|Domain Definitions| t1["Series Lore and TTRPG Campaigns"]
    
    sub2["Code Entity Space: Type System Execution"]
    t1 -->|Parsed by| t2["TypePackSchema (@worldloom/shared)"]
    t2 -->|Stored in| t3["BUILTIN_PACKS (packages/server/src/packs.ts)"]
    t3 -->|Provides| t4["SERIES_PACK & CAMPAIGN_PACK"]
    t4 -->|Managed by| t5["TypesScreen.tsx (apps/web)"]
    t5 -->|Calls API| t6["/api/v1/worlds/:w/type-pack/import"]
```
*Sources: packages/server/src/packs.ts:1-66, apps/web/src/screens/TypesScreen.tsx:45-57*

Sources: `packages/server/src/packs.ts:1-66`, `apps/web/src/screens/TypesScreen.tsx:45-57`

---

## 3. Starter Installation Endpoints

The server exposes dedicated backend logic for discovering and installing starter worlds into a user's data directory. Handled within `packages/server/src/starters.ts`, the module provides two primary functions:
- `listStarters(starterDir)`: Scans the starter directory, parses each world's `world.json` using `WorldSchema`, and counts available Markdown pages [packages/server/src/starters.ts:21-33].
- `installStarter(starterDir, id, worldsDir, taken)`: Copies a selected starter folder into the user's workspace, generates a unique slug if collisions occur, updates timestamps, and performs an atomic write on `world.json` [packages/server/src/starters.ts:35-54].

Sources: `packages/server/src/starters.ts:1-54`, `packages/server/test/starters.test.ts:38-49`

---

## 4. Child Pages

For deep technical specifications on each bundled starter environment, refer to the child documentation:

- **[The Ashen Ascent (Demo World)](The-Ashen-Ascent-Demo-World)**: Explores the multi-continuity web-novel setting (`the-ashen-ascent`), examining its arc ranges, tier systems (`tempering`), spoiler gating rules, and example character pages.
- **[Gloamreach Campaign (TTRPG Starter)](Gloamreach-Campaign-TTRPG-Starter)**: Explores the tabletop roleplaying game starter (`gloamreach-campaign`), focusing on session logs, quests, faction structures, and server-side filtering of `dmOnly` content.

Sources: `starter-worlds/the-ashen-ascent/world.json:1-236`, `starter-worlds/gloamreach-campaign/world.json:1-69`
