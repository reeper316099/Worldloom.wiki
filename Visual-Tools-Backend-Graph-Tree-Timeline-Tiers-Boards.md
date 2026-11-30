# Visual Tools Backend (Graph, Tree, Timeline, Tiers, Boards)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [go/internal/server/canon_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/canon_test.go)
- [go/internal/server/repo.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go)

</details>



## Purpose and Scope
The visual tools backend computes structured representations of world data for interactive UI components, including relation graphs, hierarchical trees, parallel timelines, tier ladders, comparisons, and boards. It integrates with `WorldRepo` and visibility rules to ensure gated content, continuity filters, and arc progression rules are enforced across all visual outputs.

Sources: [go/internal/server/repo.go:1-205](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go#L1-L205)

---

## Graph Computation (`buildGraph`)

The graph engine constructs network representations of entities and their relations. The core function `buildGraph` takes a `*WorldRepo`, viewer context, and graph options (continuity, types, kinds, focus, hops, and arc) to query and filter relation data.

### Implementation Details
1. **Base Relations**: Fetches raw graph nodes and edges via repository relationship methods [go/internal/server/repo.go:137-144](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go#L137-L144).
2. **Time-Bounded Edges**: Filters edges by their `timeSpan` against chronological order indexes.
3. **Filtering**: Applies filters for edge kinds and entity types.
4. **Neighborhood Focus & Hops**: Validates visibility and performs breadth-first search (BFS) up to specified hops when a focus page is provided.
5. **Degree Calculation**: Computes node degrees and compiles sorted lists of unique edge kinds.

```mermaid
graph TD
    subcode["Code Entity Space"]
    A["buildGraph(repo, v, o)"] --> B["repo.relations()"]
    B --> C["TimeSpanFilter"]
    C --> D["KindAndTypeFilters"]
    D --> E["FocusBFSAndHopsExpansion"]
    E --> F["DegreeCalculationAndReturn"]
```

Sources: [go/internal/server/repo.go:137-144](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go#L137-L144)
Sources: [go/internal/server/repo.go:137-144](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go#L137-L144)

---

## Hierarchies and Trees (`buildTree` & `breadcrumbs`)

Tree structures and breadcrumb trails are computed by tree-building functions in the visual backend.

### Tree Construction (`buildTree`)
`buildTree` constructs forest structures using parent-pointer fields or explicit relation edge kinds (supporting direction flipping). Cycles are prevented via path-tracking sets during recursive traversal, sorting nodes alphabetically by title.

### Breadcrumbs (`breadcrumbs`)
`breadcrumbs` traces the ancestry of a given page by inspecting single-valued relation fields marked with parent semantics, verifying visibility at each step.

```mermaid
graph TD
    subcode["Code Entity Space"]
    T["buildTree(repo, v, o)"] --> P["FieldOrEdgeParsing"]
    P --> V["pageVisibleAndContinuityCheck"]
    V --> R["RecursiveForestBuilding"]
    BC["breadcrumbs(repo, p, v)"] --> F["ParentRelationFieldLookup"]
    F --> SF["SequenceValidationAndUnshift"]
```

Sources: [go/internal/server/repo.go:122-174](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go#L122-L174)
Sources: [go/internal/server/repo.go:122-174](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go#L122-L174)

---

## Parallel Timelines (`buildTimeline`)

The timeline system organizes world events across parallel narrative tracks and continuities.

### Timeline Processing
`buildTimeline` queries timeline event stores and filters events based on reveal gates and arc progress rules.

```mermaid
graph TD
    subcode["Code Entity Space"]
    TL["buildTimeline(repo, v, q)"] --> RE["timelineFile.Get()"]
    RE --> RV["revealOk(v, e.reveal)"]
    RV --> AC["reached(repo, v, e.arcId)"]
    AC --> TR["FilterByContinuityAndPageFocus"]
    TR --> OUT["ReturnSortedTracksAndEvents"]
```

Sources: [go/internal/server/repo.go:137-144](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go#L137-L144)
Sources: [go/internal/server/repo.go:137-144](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go#L137-L144)

---

## Visual Tests Suite

Visual tools and canon comparisons are tested in test suites such as `TestContinuityCompare` and `TestCanonIntegrity`, which validate continuity comparisons, reader versus author mode visibility leaks, and relationship integrity.

Sources: [go/internal/server/canon_test.go:41-80](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/canon_test.go#L41-L80)

---
