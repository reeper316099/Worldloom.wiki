<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/src/App.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/App.tsx)
- [apps/web/src/api.ts](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/api.ts)

</details>



The `apps/web` package is the React-based frontend for Worldloom, responsible for rendering the complete user experience—from reading and editing wiki pages to exploring interactive graphs, timelines, and managing world settings. Built with Vite and TanStack Query, the application communicates exclusively with the local Fastify backend via a token-authenticated JSON API client [apps/web/src/api.ts:1-52](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/api.ts#L1-L52).

As a parent page, this document provides a high-level structural overview of the frontend architecture. For deep implementation details, see the dedicated child pages:
- App Shell, Routing and API Client ([App Shell, Routing and API Client](App-Shell-Routing-and-API-Client))
- Reading and Editing Screens ([Reading and Editing Screens](Reading-and-Editing-Screens))
- Visual Lore Screens ([Visual Lore Screens](Visual-Lore-Screens))
- Shared Components and Overlays ([Shared Components and Overlays](Shared-Components-and-Overlays))

---

## Frontend Architecture and Data Flow

The frontend state is partitioned between server-cached resources (managed via TanStack Query) and ephemeral client-side UI states (managed via Zustand in `store.ts`). Network requests are routed through a robust fetch wrapper (`api.ts`) that attaches bearer tokens, handles automatic retries for idempotent calls, and intercepts world-locking status codes (`423 Locked`) to trigger unlock dialog overlays [apps/web/src/api.ts:12-45](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/api.ts#L12-L45).

Title: Frontend Architecture and State Flow
```mermaid
graph TD
  User["User Interaction"] --> Hotkeys["useHotkeys() apps/web/src/App.tsx"]
  User --> Router["router.ts Route Dispatch"]
  Router --> AppShell["App.tsx Shell & Boundary"]
  
  subgraph StateManagement ["State Management"]
    AppShell --> ZustandStore["store.ts Zustand Store"]
    AppShell --> QueryClient["TanStack Query Client"]
  end

  subgraph ApiLayer ["API & Transport Layer"]
    QueryClient --> ApiFetch["api.ts fetch Wrapper"]
    ApiFetch --> AuthHeader["Bearer Token & Headers"]
    AuthHeader --> FastifyServer["Fastify Server /api/v1"]
  end

  FastifyServer --> ApiFetch
  ApiFetch --> QueryClient
  QueryClient --> ScreenComponents["Screen Components (PageScreen, GraphScreen, etc.)"]
  ScreenComponents --> User
```
Sources: `apps/web/src/App.tsx:1-125`, `apps/web/src/api.ts:1-52`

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
Sources: `apps/web/src/App.tsx:110-140`

---

## Sub-Topics and Child Pages

### 5.1 App Shell, Routing and API Client
Covers the core application container (`App.tsx`), hash-based navigation (`router.ts`), client initialization (`main.tsx`), the type-safe fetch wrapper with bearer tokens (`api.ts`), custom React hooks (`hooks.ts`), global UI store (`store.ts`), and global CSS variables and theme definitions (`styles.css`).
- For details, see [App Shell, Routing and API Client](App-Shell-Routing-and-API-Client)

### 5.2 Reading and Editing Screens
Details the dashboard view, the document reader (`PageScreen`) supporting infoboxes, backlinks, and version history, the CodeMirror-powered markdown editor (`EditorScreen`) featuring wikilink autocomplete, and administrative screens such as `CanonScreen`, `CompareScreen`, and `TypesScreen`.
- For details, see [Reading and Editing Screens](Reading-and-Editing-Screens)

### 5.3 Visual Lore Screens
Explores the spatial and temporal visualization components, including `GraphScreen`, `TreeScreen`, `TimelineScreen`, `TiersScreen`, `BoardsScreen`, `CompareManyScreen`, and the reusable `PagePicker` component.
- For details, see [Visual Lore Screens](Visual-Lore-Screens)

### 5.4 Shared Components and Overlays
Examines layout structures and interactive overlays such as `WorldNav`, the command palette (`Palette`), toast notifications, hover previews (`HoverCard`), spoiler/reveal selection (`RevealPicker`), progress panels, sync dialogs, and security overlays (`UnlockDialog`, `RenameDialog`).
- For details, see [Shared Components and Overlays](Shared-Components-and-Overlays)
