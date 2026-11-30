# Visual Lore Screens

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/src/components/PagePicker.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/PagePicker.tsx)
- [apps/web/src/screens/BoardsScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/BoardsScreen.tsx)
- [apps/web/src/screens/CompareManyScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/CompareManyScreen.tsx)
- [apps/web/src/screens/GraphScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/GraphScreen.tsx)
- [apps/web/src/screens/TiersScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/TiersScreen.tsx)
- [apps/web/src/screens/TreeScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/TreeScreen.tsx)

</details>



## Purpose and Scope
Section 5.3 covers the interactive visual lore and analysis screens within the [apps/web](https://github.com/reeper316099/Worldloom/blob/main/apps/web) React frontend ([apps/web/src/screens](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens) and [apps/web/src/components](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components)) [apps/web/src/components/PagePicker.tsx:1-25](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/PagePicker.tsx#L1-L25). These components allow users to explore relationship networks, traverse hierarchies, inspect power ladders, manage custom tier lists, and compare multiple pages side-by-side. All visual screens respect current spoiler gating, continuity modes, and progression rules enforced by the backend server API.

---

## 1. PagePicker Component & Auto-Suggest Integration
The `PagePicker` component ([apps/web/src/components/PagePicker.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/PagePicker.tsx)) provides an autocomplete type-ahead mechanism used across multiple visual screens (`GraphScreen`, `TimelineScreen`, `CompareManyScreen`, and `BoardsScreen`) to select entities [apps/web/src/components/PagePicker.tsx:5-6](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/PagePicker.tsx#L5-L6).

It utilizes the `useSearch` hook ([apps/web/src/hooks.ts](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/hooks.ts)) to query the backend's `/suggest` endpoint, returning spoiler-filtered page hits (`Hit`) containing identifiers, titles, types, and aliases [apps/web/src/components/PagePicker.tsx:9-20](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/PagePicker.tsx#L9-L20).

```mermaid
graph TD
  subgraph "Natural Language Space"
    A["User types page name"] --> B["PagePicker input field"]
  end
  subgraph "Code Entity Space"
    B --> C["useSearch hook in apps/web/src/hooks.ts"]
    C --> D["GET /worlds/w/suggest route via api.get in apps/web/src/api.ts"]
    D --> E["Server WorldRepo suggest lookup"]
    E --> F["onPickHit callback executed in target screen"]
  end
```
Sources: [apps/web/src/components/PagePicker.tsx:1-25](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/PagePicker.tsx#L1-L25)

---

## 2. Relationship Graph Screen (`GraphScreen`)
The `GraphScreen` ([apps/web/src/screens/GraphScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/GraphScreen.tsx)) renders interactive relationship networks for a world. It translates graph data fetched from `/worlds/:w/graph` into a force-directed network layout using `graphology`, `forceAtlas2`, and `sigma` rendering [apps/web/src/screens/GraphScreen.tsx:35-51](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/GraphScreen.tsx#L35-L51).

### Key Implementation Details
- **Data Fetching**: Queries `/worlds/:w/graph` with parameters for mode, continuity, focus page, hop depth, and arc filter using `useQuery` [apps/web/src/screens/GraphScreen.tsx:35-38](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/GraphScreen.tsx#L35-L38).
- **Layout Engine**: Initializes a directed multi-graph (`Graph`) via `graphology`, assigns initial circular coordinates, and applies `forceAtlas2` layout physics [apps/web/src/screens/GraphScreen.tsx:45-51](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/GraphScreen.tsx#L45-L51).
- **Rendering & Reducers**: Uses `Sigma` with custom node/edge reducers to filter out hidden types/kinds and highlight search matches or selections [apps/web/src/screens/GraphScreen.tsx:53-67](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/GraphScreen.tsx#L53-L67).
- **Exporting**: Supports exporting the current canvas view to PNG or generating an SVG representation [apps/web/src/screens/GraphScreen.tsx:79-99](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/GraphScreen.tsx#L79-L99).

```mermaid
graph TD
  subgraph "Natural Language Space"
    A["User explores relationship network"] --> B["GraphScreen UI controls"]
  end
  subgraph "Code Entity Space"
    B --> C["useQuery fetches GData from GET /worlds/w/graph"]
    C --> D["New Graph from graphology with multi and directed"]
    D --> E["forceAtlas2.assign layout computation"]
    E --> F["Sigma instance rendering with EdgeArrowProgram"]
  end
```
Sources: [apps/web/src/screens/GraphScreen.tsx:1-138](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/GraphScreen.tsx#L1-L138)

---

## 3. Trees & Hierarchies Screen (`TreeScreen`)
The `TreeScreen` ([apps/web/src/screens/TreeScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/TreeScreen.tsx)) displays hierarchical relationships such as location containment trees, organizational charts, and family or mentor lines [apps/web/src/screens/TreeScreen.tsx:9-13](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/TreeScreen.tsx#L9-L13).

### Key Implementation Details
- **Source Selection**: Dynamically gathers relation fields from world types and available relation kinds [apps/web/src/screens/TreeScreen.tsx:11-13](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/TreeScreen.tsx#L11-L13).
- **Data Fetching**: Requests tree structures via `GET /worlds/:w/tree` supplying field, type, or relation kind parameters [apps/web/src/screens/TreeScreen.tsx:18-21](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/TreeScreen.tsx#L18-L21).
- **Recursive Rendering**: Renders hierarchical nodes using the recursive `Branch` component with collapsible twisties [apps/web/src/screens/TreeScreen.tsx:38-47](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/TreeScreen.tsx#L38-L47).

Sources: [apps/web/src/screens/TreeScreen.tsx:1-48](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/TreeScreen.tsx#L1-L48)

---

## 4. Horizontal Timeline Screen (`TimelineScreen`)
The `TimelineScreen` ([apps/web/src/screens/TimelineScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/TimelineScreen.tsx)) renders a zoomable, pannable horizontal timeline with distinct lanes per continuity/track and arc interval bands.

### Key Implementation Details
- **Data Fetching**: Queries `GET /worlds/:w/timeline` with mode, continuity, arc, and page filters.
- **SVG Viewport & Interactivity**: Implements wheel-based zooming and pointer drag-panning over an SVG canvas.
- **Event Mapping**: Computes track index coordinates and maps event orders to horizontal pixel positions.

Sources: [apps/web/src/screens/TimelineScreen.tsx:1-96](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/TimelineScreen.tsx#L1-L96)

---

## 5. Power Tiers Screen (`TiersScreen`)
The `TiersScreen` ([apps/web/src/screens/TiersScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/TiersScreen.tsx)) visualizes power scaling systems and vertical ladders of entities [apps/web/src/screens/TiersScreen.tsx:8-15](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/TiersScreen.tsx#L8-L15).

### Key Implementation Details
- **System Discovery**: Fetches available tier systems via `GET /worlds/:w/tiers` [apps/web/src/screens/TiersScreen.tsx:11](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/TiersScreen.tsx#L11).
- **Ladder Data**: Requests ladder definitions and placements via `GET /worlds/:w/tiers/:id/ladder` [apps/web/src/screens/TiersScreen.tsx:15](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/TiersScreen.tsx#L15).
- **Rendering**: Displays reversed tiers containing entry cards linked to their respective page slugs [apps/web/src/screens/TiersScreen.tsx:24-31](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/TiersScreen.tsx#L24-L31).

Sources: [apps/web/src/screens/TiersScreen.tsx:1-36](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/TiersScreen.tsx#L1-L36)

---

## 6. Tier Lists / Boards Screen (`BoardsScreen`)
The `BoardsScreen` ([apps/web/src/screens/BoardsScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/BoardsScreen.tsx)) provides custom drag-and-drop tier list boards (`BoardList` and `BoardEditor`) with auto-saving and PNG export capabilities [apps/web/src/screens/BoardsScreen.tsx:15-17](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/BoardsScreen.tsx#L15-L17) [apps/web/src/screens/BoardsScreen.tsx:43-47](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/BoardsScreen.tsx#L43-L47).

### Key Implementation Details
- **Board Management**: Supports creating new boards and editing existing ones via `GET/PUT /worlds/:w/boards/:id` [apps/web/src/screens/BoardsScreen.tsx:24-29](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/BoardsScreen.tsx#L24-L29) [apps/web/src/screens/BoardsScreen.tsx:47](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/BoardsScreen.tsx#L47).
- **Auto-Save & Debounce**: Implements a debounced `useEffect` timer to synchronize dirty board state changes back to the server API [apps/web/src/screens/BoardsScreen.tsx:51-58](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/BoardsScreen.tsx#L51-L58).
- **Drag-and-Drop Zones**: Uses HTML5 drag events to move entities between the unplaced pool and tier zones [apps/web/src/screens/BoardsScreen.tsx:84-93](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/BoardsScreen.tsx#L84-L93).

Sources: [apps/web/src/screens/BoardsScreen.tsx:1-127](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/BoardsScreen.tsx#L1-L127)

---

## 7. Compare Many Screen (`CompareManyScreen`)
The `CompareManyScreen` ([apps/web/src/screens/CompareManyScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/CompareManyScreen.tsx)) enables side-by-side comparison of 2 to 5 pages [apps/web/src/screens/CompareManyScreen.tsx:16-17](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/CompareManyScreen.tsx#L16-L17).

### Key Implementation Details
- **URL Query Sync**: Reads and updates selected page IDs via URL search parameters (`?ids=...`) using `useRoute` and `go` [apps/web/src/screens/CompareManyScreen.tsx:19-22](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/CompareManyScreen.tsx#L19-L22).
- **Comparison API**: Fetches aligned field values, tier placements, shared neighbors, and per-field diffs from `GET /worlds/:w/compare` [apps/web/src/screens/CompareManyScreen.tsx:21](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/CompareManyScreen.tsx#L21).
- **Display Matrix**: Renders an aligned table highlighting differing fields and shared connection chips [apps/web/src/screens/CompareManyScreen.tsx:36-56](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/CompareManyScreen.tsx#L36-L56).

Sources: [apps/web/src/screens/CompareManyScreen.tsx:1-61](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/CompareManyScreen.tsx#L1-L61)

---
