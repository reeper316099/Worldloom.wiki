<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/src/screens/CanonScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/CanonScreen.tsx)
- [apps/web/src/screens/CompareScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/CompareScreen.tsx)
- [apps/web/src/screens/EditorScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/EditorScreen.tsx)
- [packages/jsonstore/src/watcher.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/watcher.ts)
- [packages/jsonstore/test/jsonstore.test.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/test/jsonstore.test.ts)
- [packages/server/src/main.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/main.ts)
- [packages/server/test/api.test.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/api.test.ts)
- [packages/server/test/canon.test.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/canon.test.ts)
- [packages/server/test/visual.test.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/visual.test.ts)
- [packages/wikisyntax/test/wikisyntax.test.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/test/wikisyntax.test.ts)

</details>



## Purpose and Scope
This page details the testing infrastructure and test suites for Worldloom's backend server (`packages/server/test/`) and atomic packages (`packages/wikisyntax/test/`, `packages/jsonstore/test/`). The test suites leverage `vitest` alongside property-based testing (`fast-check`) and Fastify’s request injection mechanism (`app.inject()`) to validate route handling, security postures, visual graph computations, canon integrity rules, markdown rendering pipelines, and atomic file-system storage behavior.

---

## Test Infrastructure and Harness
Worldloom tests run entirely in-memory or within isolated temporary directories created via `node:os` and `node:fs` `fs.mkdtemp`. For API and server tests, an ephemeral Fastify application instance is initialized using `buildApp()` [packages/server/src/main.ts:3-12] coupled with an isolated `WorldManager` instance operating on a temporary data directory.

The following diagram bridges natural language test concepts to the physical code entities responsible for test execution:

```mermaid
graph TD
    sub5["Test Suites"]
    sub5 -->|api.test.ts| T1["apiTest[packages/server/test/api.test.ts]"]
    sub5 -->|canon.test.ts| T2["canonTest[packages/server/test/canon.test.ts]"]
    sub5 -->|visual.test.ts| T3["visualTest[packages/server/test/visual.test.ts]"]
    sub5 -->|wikisyntax.test.ts| T4["syntaxTest[packages/wikisyntax/test/wikisyntax.test.ts]"]
    sub5 -->|jsonstore.test.ts| T5["storeTest[packages/jsonstore/test/jsonstore.test.ts]"]

    sub6["Runtime Code Entities"]
    T1 -->|calls| A["buildApp[packages/server/src/app.ts]"]
    T1 -->|manages| M["WorldManager[packages/server/src/manager.ts]"]
    T2 -->|installs starter| S["installStarter[packages/server/src/starters.ts]"]
    T3 -->|computes graph| V["visualRoutes[packages/server/src/visual.ts]"]
    T4 -->|parses/renders| R["render/redact[packages/wikisyntax/src/index.ts]"]
    T5 -->|handles persistence| J["JsonFile/atomicWrite[packages/jsonstore/src/atomic.ts]"]
```
Sources: [packages/server/test/api.test.ts:1-36](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/api.test.ts#L1-L36), [packages/server/test/canon.test.ts:1-30](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/canon.test.ts#L1-L30), [packages/server/test/visual.test.ts:1-26](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/visual.test.ts#L1-L26), [packages/wikisyntax/test/wikisyntax.test.ts:1-50](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/test/wikisyntax.test.ts#L1-L50), [packages/jsonstore/test/jsonstore.test.ts:1-15](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/test/jsonstore.test.ts#L1-L15)

---

## Core API and Routing Tests (`api.test.ts`)
The `api.test.ts` suite exercises end-to-end Fastify route integration, bearer-token enforcement, payload validation, revision management, and path-traversal resilience.

### Authentication and Error Consistency
Tests verify that any missing or malformed `Authorization: Bearer <token>` header results in `401 Unauthorized` responses across protected world and system endpoints, while public probes such as `/healthz` remain accessible [packages/server/test/api.test.ts:40-47]. Error payloads follow a consistent schema containing structured error codes (`not_found`, `bad_request`) and unique request IDs [packages/server/test/api.test.ts:48-55].

### Path Traversal Defense
The test suite ensures that malicious path segments containing URL-encoded directory traversal payloads (`..%2F`) are rejected at the routing layer, returning `404 Not Found` or `400 Bad Request` rather than leaking filesystem contents [packages/server/test/api.test.ts:56-60].

### Page CRUD and Rename Transactions
Pages are persisted as Markdown files containing YAML frontmatter [packages/server/test/api.test.ts:63-71]. Tests validate identifier resolution across IDs, slugs, and aliases [packages/server/test/api.test.ts:72-78], backlink collection, red-link detection in health reports [packages/server/test/api.test.ts:79-91], and transactional renames [packages/server/test/api.test.ts:98-112]. When a page is renamed, inbound links are dynamically rewritten across the repository, and the operation can be completely rolled back via the transaction undo endpoint (`/api/v1/worlds/:slug/tx/:txId/undo`) [packages/server/test/api.test.ts:107-111].

Sources: [packages/server/test/api.test.ts:1-131](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/api.test.ts#L1-L131)

---

## Canon, Continuity, and Citation Tests (`canon.test.ts`)
The `canon.test.ts` suite verifies the consistency rules governing multi-track storytelling, continuity switching, progress-based spoiler filtering, and reference integrity.

### Comparative Continuity Diffing
Tests evaluate page comparison across diverging canon branches (`/pages/:slug/compare`), ensuring that infobox values, markdown content, and distinct timeline placements are accurately contrasted, while strictly redacting gated values when evaluated under restricted reader progression contexts [packages/server/test/canon.test.ts:33-47].

### Referential Integrity and Deletion Guards
The canon backend prevents the deletion or modification of entities that are actively referenced elsewhere in the world [packages/server/test/canon.test.ts:72-81]:
* Attempting to remove a source that is still referenced by pages or timeline events yields a `409 Conflict` error containing detailed usage counts [packages/server/test/canon.test.ts:72-76].
* Removing unused sources automatically cascades into cleaning up associated arc ranges and progress maps [packages/server/test/canon.test.ts:82-89].
* Continuities enforce normalization rules requiring exactly one primary continuity [packages/server/test/canon.test.ts:90-95].

Sources: [packages/server/test/canon.test.ts:1-96](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/canon.test.ts#L1-L96)

---

## Visual Tools Backend Tests (`visual.test.ts`)
The `visual.test.ts` suite validates graph traversals, hierarchical tree building, timeline track projections, and tier ladder evaluations [packages/server/test/visual.test.ts:28-115].

```mermaid
graph TD
    sub7["Visual Request Pipeline"]
    Q["Client Query: /graph?mode=reader&types=character&hops=1"] --> F["Filter by Viewer Context[packages/server/src/visual.ts]"]
    F --> H["Hop Distance Limiter"]
    H --> E["Edge Origin & Arc Bounding"]
    E --> Res["JSON Graph Nodes & Edges"]
```
Sources: [packages/server/test/visual.test.ts:28-61](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/visual.test.ts#L28-L61)

### Graph Filtering and Bounding
Tests assert that graph queries correctly filter nodes by entity types (`types=character`), relationship kinds (`kinds=rival`), and restriction modes (`mode=reader` vs `mode=author`) [packages/server/test/visual.test.ts:29-42]. Time-bounded edges correctly terminate at their respective story arcs, disappearing when viewed prior to the arc's unlock threshold [packages/server/test/visual.test.ts:43-50].

### Timeline Tracks and Infobox Ladders
Timeline tests confirm that event tracks are segregated per continuity and that independent gate layers (such as web-novel versus adaptation milestones) filter events without cross-contamination [packages/server/test/visual.test.ts:80-96]. Tier ladders accurately place entities into chronological rank tiers according to active progression points [packages/server/test/visual.test.ts:109-115].

Sources: [packages/server/test/visual.test.ts:1-115](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/visual.test.ts#L1-L115)

---

## Wikisyntax Engine Tests (`wikisyntax.test.ts`)
The `packages/wikisyntax` unit tests validate markdown parsing, wikilink extraction, section navigation, spoiler block gating, and XSS payload neutralization.

### Property-Based Testing with `fast-check`
Using `fast-check` (`fc`), the test suite subjects the syntax engine to property-based invariants:
* **Roundtrip Formatting**: Parsing a formatted link always matches its input values [packages/wikisyntax/test/wikisyntax.test.ts:36-43].
* **Link Rewriting Integrity**: Rewriting links updates target identifiers while preserving label/section syntax and leaving inline code blocks untouched [packages/wikisyntax/test/wikisyntax.test.ts:25-35].
* **Crash Resistance**: Arbitrary, malformed, or randomized strings passed to `render()` never throw exceptions [packages/wikisyntax/test/wikisyntax.test.ts:132-134].

### Security and XSS Defense
Tests verify that malicious injection payloads containing `<script>`, `onerror`, `javascript:` protocol handlers, or `<iframe>` tags are stripped or rendered completely inert across all rendering contexts [packages/wikisyntax/test/wikisyntax.test.ts:109-125].

Sources: [packages/wikisyntax/test/wikisyntax.test.ts:1-135](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/test/wikisyntax.test.ts#L1-L135)

---

## Jsonstore Storage Tests (`jsonstore.test.ts`)
The `packages/jsonstore` test suite covers atomic file persistence, concurrency mutexes, corruption quarantine recovery, file watching, and instance locking [packages/jsonstore/test/jsonstore.test.ts:15-112].

```mermaid
graph TD
    sub8["Jsonstore Resilience Cycle"]
    W["atomicWrite(file, data)[packages/jsonstore/src/atomic.ts]"] --> T["Write to .tmp file"]
    T --> R["Rename to target path"]
    R -->|Corruption detected| Q["Quarantine to .corrupt-<timestamp>"]
    Q --> B["Restore latest valid zip backup"]
```
Sources: [packages/jsonstore/test/jsonstore.test.ts:16-58](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/test/jsonstore.test.ts#L16-L58)

### Key Storage Invariants Tested
* **Atomic Writes**: Rapid concurrent writes leave zero orphan `.tmp` files behind [packages/jsonstore/test/jsonstore.test.ts:20-24].
* **Mutex Serialization**: Asynchronous concurrent updates through `JsonFile` are strictly serialized, ensuring no race conditions corrupt internal state counters [packages/jsonstore/test/jsonstore.test.ts:26-31].
* **Corruption Quarantine & Recovery**: When a JSON file on disk becomes malformed, `JsonFile.load()` automatically quarantines the bad file into a `.corrupt-<timestamp>` file and restores the latest valid snapshot from the backup directory [packages/jsonstore/test/jsonstore.test.ts:47-58].
* **Instance Locking**: `acquireInstanceLock()` prevents concurrent server processes from mounting the same data directory simultaneously [packages/jsonstore/test/jsonstore.test.ts:106-111].

Sources: [packages/jsonstore/test/jsonstore.test.ts:1-112](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/test/jsonstore.test.ts#L1-L112)
