<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/server/src/visual.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/visual.ts)
- [packages/server/test/visual.test.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/visual.test.ts)
- [starter-worlds/gloamreach-campaign/timeline.json](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/gloamreach-campaign/timeline.json)
- [starter-worlds/the-ashen-ascent/timeline.json](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/timeline.json)

</details>



## Purpose and Scope
The visual tools backend, implemented in `packages/server/src/visual.ts`, is responsible for computing structured representations of world data for interactive UI components. These include relation graphs, hierarchical trees, parallel timelines, tier ladders, comparisons, and boards [packages/server/src/visual.ts:1-241](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/visual.ts#L1-L241). It works in tandem with the server's visibility and repo indexing layers (`WorldRepo` and `visibility.ts`) to ensure that gated content, continuity filters, and arc progression rules are automatically enforced across all visual outputs. Comprehensive test coverage for these capabilities is provided in `packages/server/test/visual.test.ts` [packages/server/test/visual.test.ts:1-115](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/visual.test.ts#L1-L115).

Sources: [packages/server/src/visual.ts:1-241](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/visual.ts#L1-L241), [packages/server/test/visual.test.ts:1-115](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/visual.test.ts#L1-L115)

---

## Graph Computation (`buildGraph`)

The graph engine builds network representations of entities and their relations. The core function `buildGraph` takes a `WorldRepo`, a `Viewer` context, and `GraphOpts` (continuity, types, kinds, focus, hops, and arc) [packages/server/src/visual.ts:12-48](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/visual.ts#L12-L48).

### Implementation Details
1. **Base Relations**: Fetches raw graph nodes and edges via `repo.relations(v, o.cont)` [packages/server/src/visual.ts:14](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/visual.ts#L14).
2. **Time-Bounded Edges**: Filters edges by their `timeSpan` (`fromArcId` and `toArcId`) against the current arc's chronological order index [packages/server/src/visual.ts:15-22](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/visual.ts#L15-L22).
3. **Filtering**: Applies filters for edge `kinds` and entity `types` [packages/server/src/visual.ts:23-25](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/visual.ts#L23-L25).
4. **Neighborhood Focus & Hops**: If a `focus` page slug or ID is provided, `buildGraph` validates visibility and performs a breadth-first search (BFS) up to `hops` levels deep (defaulting to 2 hops), filtering out disconnected nodes [packages/server/src/visual.ts:26-43](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/visual.ts#L26-L43).
5. **Degree Calculation**: Computes node degrees based on surviving edges and compiles a sorted list of unique edge kinds [packages/server/src/visual.ts:44-47](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/visual.ts#L44-L47).

```mermaid
graph TD
    subcode["Code Entity Space"]
    A["buildGraph(repo, v, o)"] --> B["repo.relations(v, o.cont)"]
    B --> C["TimeSpan Filter"]
    C --> D["Kind and Type Filters"]
    D --> E["Focus BFS & Hops Expansion"]
    E --> F["Degree Calculation & Return"]

    Sources: [packages/server/src/visual.ts:13-48]
```
Sources: [packages/server/src/visual.ts:13-48](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/visual.ts#L13-L48)

---

## Hierarchies and Trees (`buildTree` & `breadcrumbs`)

Tree structures and breadcrumb trails are computed by `buildTree` and `breadcrumbs` in `packages/server/src/visual.ts` [packages/server/src/visual.ts:54-120](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/visual.ts#L54-L120).

### Tree Construction (`buildTree`)
`buildTree` constructs a forest of `TreeNode` objects using either:
* **Parent-Pointer Fields**: A relation field on pages pointing to a parent entity (e.g., location hierarchies) [packages/server/src/visual.ts:64-76](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/visual.ts#L64-L76).
* **Relation Edge Kinds**: Explicit relation edges of a specified `kind` (e.g., `master_student`), supporting direction flipping via `parent='from'` [packages/server/src/visual.ts:77-85](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/visual.ts#L77-L85).

Cycles are prevented via path-tracking sets during recursive traversal, and nodes/forests are sorted alphabetically by title [packages/server/src/visual.ts:88-101](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/visual.ts#L88-L101).

### Breadcrumbs (`breadcrumbs`)
`breadcrumbs` traces the ancestry of a given page `p` by inspecting single-valued relation fields marked with `relationKind: 'parent'` (up to a depth of 6), verifying visibility at each step [packages/server/src/visual.ts:104-120](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/visual.ts#L104-L120).

```mermaid
graph TD
    subcode["Code Entity Space"]
    T["buildTree(repo, v, o)"] --> P["Field or Edge Parsing"]
    P --> V["pageVisible & Continuity Check"]
    V --> R["Recursive Forest Building"]
    BC["breadcrumbs(repo, p, v)"] --> F["Parent Relation Field Lookup"]
    F --> SF["Sequence Validation & Unshift"]

    Sources: [packages/server/src/visual.ts:54-120]
```
Sources: [packages/server/src/visual.ts:54-120](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/visual.ts#L54-L120)

---

## Parallel Timelines (`buildTimeline`)

The timeline system organizes world events across parallel narrative tracks (such as different continuities or adaptations) [packages/server/src/visual.ts:124-130](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/visual.ts#L124-L130).

### Timeline Processing
`buildTimeline` queries `repo.timelineFile.get()` and filters events based on:
1. **Reveal Gates**: Evaluated via `revealOk(v, e.reveal, ...)` [packages/server/src/visual.ts:129](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/visual.ts#L129)
2. **Arc Progress**: Evaluated via `reached(repo, v, e.arcId)` which checks author mode, `showAll`, or reveal satisfaction rules [packages/server/src/visual.ts:8-9, 130](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/visual.ts#L8-L9)

```mermaid
graph TD
    subcode["Code Entity Space"]
    TL["buildTimeline(repo, v, q)"] --> RE["repo.timelineFile.get()"]
    RE --> RV["revealOk(v, e.reveal)"]
    RV --> AC["reached(repo, v, e.arcId)"]
    AC --> TR["Filter by Continuity & Page Focus"]
    TR --> OUT["Return Sorted Tracks & Events"]

    Sources: [packages/server/src/visual.ts:124-130]
```
Sources: [packages/server/src/visual.ts:8-10, 124-130](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/visual.ts#L8-L10)

---

## Visual Tests Suite

The visual tools backend is rigorously tested in `packages/server/test/visual.test.ts`. The test suite validates:
* **Graph Filtering**: Testing continuity, entity types, edge kinds, and hop-bounded focus queries [packages/server/test/visual.test.ts:28-42](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/visual.test.ts#L28-L42).
* **Time-Bounded Edges**: Verifying that edge visibility respects arc boundaries [packages/server/test/visual.test.ts:43-50](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/visual.test.ts#L43-L50).
* **Performance Resilience**: Ensuring large node volumes do not degrade query latency [packages/server/test/visual.test.ts:51-60](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/visual.test.ts#L51-L60).
* **Trees & Breadcrumbs**: Validating location hierarchies and parent-chain breadcrumb construction [packages/server/test/visual.test.ts:63-78](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/visual.test.ts#L63-L78).
* **Timeline Tracks**: Testing independent gate layers across parallel continuity tracks [packages/server/test/visual.test.ts:80-107](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/visual.test.ts#L80-L107).

Sources: [packages/server/test/visual.test.ts:1-115](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/visual.test.ts#L1-L115)
