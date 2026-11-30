# Starter Worlds and Type Packs

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [go/cmd/syncstarters/main.go](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/syncstarters/main.go)
- [go/internal/server/data/packs.json](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/data/packs.json)
- [go/internal/server/starters_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/starters_test.go)

</details>



Worldloom ships with pre-bundled starter worlds and type packs designed to showcase platform capabilities such as multi-continuity tracking, spoiler gating, DM-only content, and TTRPG campaign management. Users can instantly instantiate these worlds or import/export type definitions via dedicated Go server endpoints.

For detailed breakdowns of the bundled demo worlds, see the child pages:
- [The Ashen Ascent (Demo World)](The-Ashen-Ascent-Demo-World)
- [Gloamreach Campaign (TTRPG Starter)](Gloamreach-Campaign-TTRPG-Starter)

---

## 1. Starter Worlds Content Tree and Embedding

Starter worlds are authored as static content trees located in the root `starter-worlds/` directory. Because the Go desktop binary needs access to these starters without depending on external runtime folders, the [go/cmd/syncstarters/main.go](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/syncstarters/main.go) build utility copies starter folders into `desktop/starters` so they can be embedded directly into the Go binary using `go:embed` [go/cmd/syncstarters/main.go:1-12](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/syncstarters/main.go#L1-L12).

The sync tool scans `../starter-worlds`, verifies the presence of `world.json` files to filter out non-world directories, strips out iCloud conflict markers matching `dup` patterns, and writes clean files into the desktop embedding path [go/cmd/syncstarters/main.go:31-61](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/syncstarters/main.go#L31-L61).

### Starter Embedding Architecture
```mermaid
graph TD
    sub1["Natural Language Space: Starter Content"]
    sub1 -->|Authors Folders| n1["starter-worlds/"]
    
    sub2["Code Entity Space: Build & Sync Engine"]
    n1 -->|Processed by| n2["main() (go/cmd/syncstarters/main.go)"]
    n2 -->|Filters via| n3["os.ReadDir() & os.Stat()"]
    n3 -->|Copies to| n4["desktop/starters"]
    n4 -->|Embedded by| n5["go:embed (go/desktop/main.go)"]
    n5 -->|Installed via| n6["POST /starter-worlds/:id/install"]
```
*Sources: [go/cmd/syncstarters/main.go:1-63](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/syncstarters/main.go#L1-L63)*

Sources: [go/cmd/syncstarters/main.go:1-63](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/syncstarters/main.go#L1-L63)

---

## 2. Built-in Type Packs

Worldloom separates domain modeling schemas from individual worlds via reusable type packs. Built-in packs supply pre-configured entity types, custom fields, and Markdown body templates stored as structured JSON data [go/internal/server/data/packs.json:1-100](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/data/packs.json#L1-L100).

For example, the `series-lore` pack provides domain models for characters, factions, locations, abilities, and items equipped with specialized fields (e.g., species, status, tier ladders, and relational links) [go/internal/server/data/packs.json:2-99](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/data/packs.json#L2-L99). These packs can be exported from active worlds, imported in `add` or `replace` modes, or instantiated alongside new worlds.

### Type Pack Schema Architecture
```mermaid
graph TD
    sub1["Natural Language Space: Domain Models"]
    sub1 -->|Defines Types| t1["Series Lore & TTRPG Packs"]
    
    sub2["Code Entity Space: JSON Storage & API"]
    t1 -->|Stored in| t2["packs.json (go/internal/server/data/packs.json)"]
    t2 -->|Loaded by| t3["BuiltinPacks (go/internal/server/)"]
    t3 -->|Exposed via| t4["GET /worlds/:slug/type-pack/export"]
    t3 -->|Imported via| t5["POST /worlds/:slug/type-pack/import"]
```
*Sources: [go/internal/server/data/packs.json:1-100](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/data/packs.json#L1-L100)*

Sources: [go/internal/server/data/packs.json:1-100](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/data/packs.json#L1-L100)

---

## 3. Starter and Type Pack Endpoints

The Go backend exposes robust REST endpoints for listing starters, installing them into user workspaces (handling duplicate slug collisions automatically), and managing type pack imports. These workflows are thoroughly validated by integration test suites [go/internal/server/starters_test.go:12-30](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/starters_test.go#L12-L30).

The test harness verifies starter listing (`GET /starter-worlds`), installation (`POST /starter-worlds/:id/install`), health report validations across author and reader modes, leak-testing against unauthorized spoiler extraction, and type pack import/export rules [go/internal/server/starters_test.go:12-144](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/starters_test.go#L12-L144).

Sources: [go/internal/server/starters_test.go:1-144](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/starters_test.go#L1-L144)

---

## 4. Child Pages

For deep technical specifications on each bundled starter environment, refer to the child documentation:

- **[The Ashen Ascent (Demo World)](The-Ashen-Ascent-Demo-World)**: Explores the multi-continuity web-novel setting (`the-ashen-ascent`), examining its arc ranges, tier systems (`tempering`), spoiler gating rules, and example character pages.
- **[Gloamreach Campaign (TTRPG Starter)](Gloamreach-Campaign-TTRPG-Starter)**: Explores the tabletop roleplaying game starter (`gloamreach-campaign`), focusing on session logs, quests, faction structures, and server-side filtering of `dmOnly` content.

Sources: [go/cmd/syncstarters/main.go:1-63](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/syncstarters/main.go#L1-L63), [go/internal/server/data/packs.json:1-100](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/data/packs.json#L1-L100), [go/internal/server/starters_test.go:1-144](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/starters_test.go#L1-L144)

---
