<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/server/src/search.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/search.ts)
- [packages/server/test/perf.test.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/perf.test.ts)

</details>



## Purpose and Scope

This page documents the performance thresholds, benchmarking harness, and optimization targets for Worldloom when managing large-scale fictional lore worlds and TTRPG campaigns. The performance suite targets a baseline scale of **5,000 pages** and **20,000+ relational edges**, verifying that core operations—such as world startup, full-text search, graph building, page rendering, and data mutation—remain fast and responsive. 

All performance assertions are executed via automated tests in `packages/server/test/perf.test.ts`, accommodating environment variances through CI scale multipliers.

Sources: `[packages/server/test/perf.test.ts:1-15](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/perf.test.ts#L1-L15)`

---

## Test Harness and Scale Parameters

The performance test suite (`packages/server/test/perf.test.ts`) provisions a temporary world directory on disk containing 5,000 generated markdown files (`.md`), a `world.json` manifest, entity-types configuration, and relational linkages [packages/server/test/perf.test.ts:22-41](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/perf.test.ts#L22-L41).

To account for runner hardware variance, a scale factor `K` is applied to all budget thresholds:

```ts
const K = process.env.CI ? 3 : 1;
```
*Local development environments enforce strict thresholds (`K = 1`), whereas shared CI runners permit a 3x multiplier (`K = 3`) to prevent flaky failures due to CPU throttling and noisy virtualization [packages/server/test/perf.test.ts:14-15](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/perf.test.ts#L14-L15).*

### Summary of Core Budgets

| Operation | Target Budget (Local) | Target Budget (CI, K=3) | Code Symbol / Reference |
| :--- | :--- | :--- | :--- |
| **Startup / Load** | `< 3,000 ms` | `< 9,000 ms` | `WorldRepo` constructor / `open()` [packages/server/test/perf.test.ts:43-53](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/perf.test.ts#L43-L53) |
| **Search (Median)** | `< 50 ms` | `< 150 ms` | `SearchIndex.search()` [packages/server/test/perf.test.ts:65](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/perf.test.ts#L65) |
| **Search (Max)** | `< 120 ms` | `< 360 ms` | `SearchIndex.search()` [packages/server/test/perf.test.ts:66](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/perf.test.ts#L66) |
| **Page Open / View** | `< 150 ms` | `< 450 ms` | `WorldRepo.view()` [packages/server/test/perf.test.ts:77](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/perf.test.ts#L77) |
| **Graph Build** | `< 1,500 ms` | `< 4,500 ms` | `buildGraph()` [packages/server/test/perf.test.ts:85-89](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/perf.test.ts#L85-L89) |
| **Entity Patch / Save** | `< 300 ms` | `< 900 ms` | `WorldRepo.patch()` [packages/server/test/perf.test.ts:96-99](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/perf.test.ts#L96-L99) |

Sources: `[packages/server/test/perf.test.ts:1-101](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/perf.test.ts#L1-L101)`

---

## Indexing and Search Performance

Full-text search and filtering across large worlds are powered by `SearchIndex` in `packages/server/src/search.ts`, which wraps the `MiniSearch` library [packages/server/src/search.ts:1-38](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/search.ts#L1-L38).

### Search Index Configuration

`SearchIndex` indexes five primary document fields with tuned relevance boosting and prefix matching:
* **Fields Indexed**: `title` (boost: 10), `aliases` (boost: 8), `headings` (boost: 3), `tags` (boost: 2), `body` (boost: 1).
* **Options**: `prefix: true`, `fuzzy: 0.2`, `combineWith: 'AND'` [packages/server/src/search.ts:41-45](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/search.ts#L41-L45).

### Query Parsing and Filtering
User queries can mix free-text terms with structural filters (e.g., `type:character tag:x some words`). `parseQuery()` extracts these filters before passing the text core to `MiniSearch`:

```mermaid
graph TD
  A["parseQuery(q)"] --> B["ExtractFilters: type, tag, cont, status, src"]
  A --> C["ExtractFreeText"]
  C --> D["SearchIndex.search(text)"]
  B --> E["ApplyPostFilter(pass(SearchDoc))"]
  D --> E
  E --> F["SliceTopHits(limit)"]

  subgraph "Code Entity Space"
    A
    D
    E
  end

  classDef default stroke:#333,fill:#fff;
```
*Figure 1: Query parsing and filtering data flow.*

Sources: `[packages/server/src/search.ts:25-77]`, `[packages/server/test/perf.test.ts:54-68](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/perf.test.ts#L54-L68)`

---

## Graph Building and Visual Tools Budgets

For visual tools like node-link graphs and relationship maps, WorldRepo computes relational edges across all loaded entities. In the performance test, a generated world yields over 15,000 distinct graph edges [packages/server/test/perf.test.ts:88](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/perf.test.ts#L88).

The graph generation function `buildGraph` must process these entities within strict time boundaries:

```mermaid
graph TD
  A["WorldRepo.open()"] --> B["WorldRepo.viewer(mode)"]
  B --> C["buildGraph(repo, viewer, options)"]
  C --> D["TraverseNodesAndEdges"]
  D --> E["Return GraphNode[] & GraphEdge[]"]

  subgraph "Code Entity Space"
    A
    B
    C
  end

  classDef default stroke:#333,fill:#fff;
```
*Figure 2: Graph construction pipeline.*

Sources: `[packages/server/test/perf.test.ts:79-90](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/perf.test.ts#L79-L90)`

---

## Startup and Lifecycle Budgets

World initialization involves reading all markdown page files from disk, parsing frontmatter, populating in-memory `Map` collections inside `WorldRepo`, and building initial indexing structures.

```ts
repo = await new WorldRepo(w, { revisionDebounceMs: 0 }).open();
```
* Startup time for 5,000 files is measured immediately after instantiation and is bounded below `3,000 ms` locally [packages/server/test/perf.test.ts:43-53](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/perf.test.ts#L43-L53).

Sources: `[packages/server/test/perf.test.ts:43-53](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/perf.test.ts#L43-L53)`
