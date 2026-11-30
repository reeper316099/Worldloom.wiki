# Web UI (apps/web)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/package.json](https://github.com/reeper316099/Worldloom/blob/main/apps/web/package.json)
- [apps/web/src/App.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/App.tsx)

</details>



The [apps/web](https://github.com/reeper316099/Worldloom/blob/main/apps/web) package is the React-based frontend for Worldloom, responsible for rendering the complete user experience—from reading and editing wiki pages to exploring interactive graphs, timelines, and managing world settings. Built with Vite and TanStack Query, the application communicates with the Go backend via a token-authenticated JSON API client [apps/web/src/App.tsx:2-5](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/App.tsx#L2-L5).

As a parent page, this document provides a high-level structural overview of the frontend architecture. For deep implementation details, see the dedicated child pages:
- [App Shell, Routing and API Client](App-Shell-Routing-and-API-Client)
- [Reading and Editing Screens](Reading-and-Editing-Screens)
- [Visual Lore Screens](Visual-Lore-Screens)
- [Shared Components and Overlays](Shared-Components-and-Overlays)
- [Block Editor (TipTap)](Block-Editor-TipTap)
- [Styling, Theming and Design Tokens](Styling-Theming-and-Design-Tokens)

---

## Frontend Architecture and Data Flow

The frontend state is partitioned between server-cached resources (managed via TanStack Query) and ephemeral client-side UI states (managed via Zustand in `store.ts`). Network requests are routed through a robust fetch wrapper that attaches bearer tokens, handles automatic retries, and intercepts locking status codes to trigger unlock dialog overlays [apps/web/src/App.tsx:2-4](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/App.tsx#L2-L4).

Title: Frontend Architecture and State Flow
```mermaid
graph TD
  User["User Interaction"] --> Hotkeys["useHotkeys() apps/web/src/App.tsx"]
  User --> Router["router.ts Route Dispatch"]
  Router --> AppShell["App.tsx Shell & Boundary"]
  
  subgraph StateManagement["State Management"]
    AppShell --> ZustandStore["store.ts Zustand Store"]
    AppShell --> QueryClient["TanStack Query Client"]
  end

  subgraph ApiLayer["API & Transport Layer"]
    QueryClient --> ApiFetch["api.ts fetch Wrapper"]
    ApiFetch --> AuthHeader["Bearer Token & Headers"]
    AuthHeader --> Server["Go Backend API /api/v1"]
  end

  Server --> ApiFetch
  ApiFetch --> QueryClient
  QueryClient --> ScreenComponents["Screen Components (PageScreen, GraphScreen, etc.)"]
  ScreenComponents --> User
```
Sources: [apps/web/src/App.tsx:1-125](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/App.tsx#L1-L125)

---

## Screen Routing and Component Dispatch

The application root (`App.tsx`) monitors current route parameters using `useRoute()` [apps/web/src/App.tsx:111-140](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/App.tsx#L111-L140). It handles global layout elements such as theme application (`useTheme`), world-specific accent overrides (`useWorldTheme`), global keyboard shortcuts (`useHotkeys`), and error containment via the `Boundary` class component [apps/web/src/App.tsx:29-108](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/App.tsx#L29-L108).

Title: Route Dispatch and Screen Mapping
```mermaid
graph TD
  HashRouter["window.location.hash"] --> RouteHook["useRoute()"]
  RouteHook --> PathMatch{"Route Path Pattern"}

  PathMatch -->|"#/settings"| Settings["SettingsScreen apps/web/src/screens/SettingsScreen.tsx"]
  PathMatch -->|"#/"| Home["Home apps/web/src/screens/Home.tsx"]
  PathMatch -->|"#/w/{slug}"| Dashboard["Dashboard apps/web/src/screens/Dashboard.tsx"]
  PathMatch -->|"#/w/{slug}/p/{ref}"| PageScreen["PageScreen apps/web/src/screens/PageScreen.tsx"]
  PathMatch -->|"#/w/{slug}/p/{ref}/edit"| EditorScreen["EditorScreen apps/web/src/screens/EditorScreen.tsx"]
  PathMatch -->|"#/w/{slug}/graph"| GraphScreen["GraphScreen apps/web/src/screens/GraphScreen.tsx"]
  PathMatch -->|"#/w/{slug}/timeline"| TimelineScreen["TimelineScreen apps/web/src/screens/TimelineScreen.tsx"]
  PathMatch -->|"#/w/{slug}/tiers"| TiersScreen["TiersScreen apps/web/src/screens/TiersScreen.tsx"]
```
Sources: [apps/web/src/App.tsx:110-140](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/App.tsx#L110-L140)

---

## Sub-Topics and Child Pages

### 5.1 App Shell, Routing and API Client
Covers the core application container (`App.tsx`), hash-based navigation (`router.ts`), client initialization (`main.tsx`), the type-safe fetch wrapper with bearer tokens (`api.ts`), custom React hooks (`hooks.ts`), and the global UI store (`store.ts`).
- For details, see [App Shell, Routing and API Client](App-Shell-Routing-and-API-Client)

### 5.2 Reading and Editing Screens
Details the dashboard view, the document reader (`PageScreen`) supporting infoboxes, backlinks, and version history, the markdown editor (`EditorScreen`) featuring wikilink autocomplete, and administrative screens such as `CanonScreen`, `CompareScreen`, and `TypesScreen`.
- For details, see [Reading and Editing Screens](Reading-and-Editing-Screens)

### 5.3 Visual Lore Screens
Explores spatial and temporal visualization components, including `GraphScreen`, `TreeScreen`, `TimelineScreen`, `TiersScreen`, `BoardsScreen`, `CompareManyScreen`, and the reusable `PagePicker` component.
- For details, see [Visual Lore Screens](Visual-Lore-Screens)

### 5.4 Shared Components and Overlays
Examines layout structures and interactive overlays such as `WorldNav`, the command palette (`Palette`), toast notifications, hover previews (`HoverCard`), spoiler/reveal selection (`RevealPicker`), progress panels, sync dialogs, and security overlays (`UnlockDialog`, `RenameDialog`).
- For details, see [Shared Components and Overlays](Shared-Components-and-Overlays)

### 5.5 Block Editor (TipTap)
Explores the AppFlowy-style TipTap/ProseMirror block editor ([apps/web/src/blockeditor](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor)), custom nodes (spoiler, continuity, DM, callout, infobox), slash menus, wikilink chips, and lossless markdown-to-block conversion.
- For details, see [Block Editor (TipTap)](Block-Editor-TipTap)

### 5.6 Styling, Theming and Design Tokens
Covers design tokens in `styles.css`, light/dark themes, density and reading-font modes, shell and prose layouts, and component-specific styling.
- For details, see [Styling, Theming and Design Tokens](Styling-Theming-and-Design-Tokens)

---
