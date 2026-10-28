<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/desktop/src/desktop.ts](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/src/desktop.ts)
- [apps/desktop/src/preload.ts](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/src/preload.ts)
- [apps/web/src/screens/CanonScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/CanonScreen.tsx)
- [apps/web/src/screens/CompareScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/CompareScreen.tsx)
- [apps/web/src/screens/Dashboard.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/Dashboard.tsx)
- [apps/web/src/screens/EditorScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/EditorScreen.tsx)
- [apps/web/src/screens/Home.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/Home.tsx)
- [apps/web/src/screens/PageScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/PageScreen.tsx)
- [apps/web/src/screens/TypesScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/TypesScreen.tsx)
- [docs/SPOILERS.md](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md)
- [packages/server/src/packs.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/packs.ts)
- [packages/server/src/starters.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/starters.ts)
- [packages/server/test/canon.test.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/canon.test.ts)

</details>



## Purpose and Scope
This section covers the primary reading, authoring, and structural configuration screens of the Worldloom React frontend (`apps/web`). These screens provide the user interface for interacting with local world repositories, rendering spoiler-gated wiki pages with rich infoboxes and backlinks, authoring markdown content with live server-side preview and CodeMirror integration, comparing content across narrative continuities, managing canonical sources and arcs, and configuring entity types and custom fields.

---

## 1. Home and Dashboard
The application entry point begins at the global `Home` screen (`apps/web/src/screens/Home.tsx`), which lists all locally discovered worlds, starter demo worlds, and provides options for importing backups or joining synced folders. Upon selecting a world, the user is directed to the world-specific `Dashboard` (`apps/web/src/screens/Dashboard.tsx`), which serves as the hub for the active world.

The dashboard surfaces recent edits via `useList` hooks, wiki health metrics (stubs, red links, unsourced claims, orphans, and completeness percentages), browse-by-type shortcuts, and progress panel integrations.

```mermaid
graph TD
    sub52_Home["HomeComponent"] -->|"/api/v1/worlds"| sub52_GetWorlds["api.get()"]
    sub52_Home -->|"/api/v1/starter-worlds"| sub52_GetStarters["api.get()"]
    sub52_Dashboard["DashboardComponent"] -->|"/worlds/:w/health-report"| sub52_HealthApi["api.get()"]
    sub52_Dashboard -->|"/worlds/:w/pages"| sub52_ListApi["useList()"]
    
    Sources: apps/web/src/screens/Home.tsx:52-116, apps/web/src/screens/Dashboard.tsx:8-78
```
Sources: `apps/web/src/screens/Home.tsx:52-116`, `apps/web/src/screens/Dashboard.tsx:8-78`

---

## 2. PageScreen: Rendering, Spoilers, Infoboxes and Backlinks
The `PageScreen` component (`apps/web/src/screens/PageScreen.tsx`) handles the loading and presentation of individual wiki pages. It queries the server for the page content using the current navigation mode (`author` or `reader`) and active continuity context [apps/web/src/screens/PageScreen.tsx:17-20].

Key UI features rendered on `PageScreen`:
- **Breadcrumbs and Badges**: Displays hierarchical navigation breadcrumbs, entity type badges, status markers, and `dmOnly` indicators [apps/web/src/screens/PageScreen.tsx:61-70].
- **Spoiler Gating**: If a page is hidden or contains gated spoiler blocks (`.spoiler-hidden`), user interaction dispatches a reveal mutation to the server progress API (`/worlds/:w/progress/reveal`) [apps/web/src/screens/PageScreen.tsx:24-30, 46-58].
- **Infobox & Backlinks**: The sidebar (`aside.rail`) hosts the structured `Infobox` component, a "What links here" backlink list, extracted claims, categories, tags, and revision history (in author mode) [apps/web/src/screens/PageScreen.tsx:78-98].

```mermaid
graph TD
    sub52_PageRender["PageScreen"] -->|"/worlds/:w/pages/:ref"| sub52_PageApi["api.get()"]
    sub52_PageRender -->|"/worlds/:w/backlinks/:id"| sub52_BackApi["api.get()"]
    sub52_PageRender -->|"/worlds/:w/history/:id"| sub52_HistApi["api.get()"]
    sub52_PageRender -->|"/worlds/:w/progress/reveal"| sub52_RevealApi["api.post()"]
    
    Sources: apps/web/src/screens/PageScreen.tsx:11-122
```
Sources: `apps/web/src/screens/PageScreen.tsx:11-122`

---

## 3. EditorScreen: CodeMirror, Live Preview and Autosave
The `EditorScreen` component (`apps/web/src/screens/EditorScreen.tsx`) provides the authoring interface for page content and metadata. It manages raw page state, form fields mapped from entity type definitions, continuity-specific overrides, and visibility gatelists.

Key mechanisms:
- **Live Preview**: Periodically sends the raw markdown body to the server-side render endpoint (`POST /worlds/:w/render`) to ensure syntax highlighting, wiki-links, and infoboxes mirror the reader experience [apps/web/src/screens/EditorScreen.tsx:55-60].
- **Debounced Autosave**: Changes to the body, metadata, or structured fields trigger a debounced `PATCH` request to `/worlds/:w/pages/:page.id` after a 1200ms quiet period [apps/web/src/screens/EditorScreen.tsx:63-94].
- **Editor Enhancements**: Supports Vim keybindings, spellcheck toggles, focus mode, and quick spoiler block wrapping [apps/web/src/screens/EditorScreen.tsx:104-107].

```mermaid
graph TD
    sub52_EditInput["EditorComponent"] -->|"/worlds/:w/render"| sub52_RenderApi["api.post()"]
    sub52_EditInput -->|"/worlds/:w/pages/:id"| sub52_PatchApi["api.patch()"]
    sub52_EditInput -->|"/worlds/:w/pages/:ref/raw"| sub52_RawApi["api.get()"]
    
    Sources: apps/web/src/screens/EditorScreen.tsx:25-111
```
Sources: `apps/web/src/screens/EditorScreen.tsx:25-111`

---

## 4. CanonScreen: Managing Continuities, Sources and Arcs
The `CanonScreen` component (`apps/web/src/screens/CanonScreen.tsx`) implements the administrative interface for world architecture. It uses the `useSection` hook to manage local state arrays for three core canonical domains:
1. **Continuities**: Narrative branches (e.g., Web Novel vs. Adaptation), including primary continuity flags and custom color pickers [apps/web/src/screens/CanonScreen.tsx:48-63].
2. **Sources**: External origin points (chapters, episodes, sessions) mapped to specific continuities with unit definitions and Lorekeeper link integration [apps/web/src/screens/CanonScreen.tsx:65-84].
3. **Arcs**: Shared narrative checkpoints mapping proportional ranges across multiple sources to synchronize progress tracking [apps/web/src/screens/CanonScreen.tsx:86-89].

Sources: `apps/web/src/screens/CanonScreen.tsx:34-89`

---

## 5. CompareScreen: Continuity Differential Analysis
The `CompareScreen` component (`apps/web/src/screens/CompareScreen.tsx`) allows authors and readers to examine divergences between two narrative continuities for a given page.

- **API Integration**: Requests comparison payloads from `/worlds/:w/pages/:ref/compare` with query parameters `?mode=author&a=<id>&b=<id>` [apps/web/src/screens/CompareScreen.tsx:16].
- **Infobox Diff Table**: Renders a structured comparison table highlighting differing field values between continuity `a` and continuity `b` [apps/web/src/screens/CompareScreen.tsx:31-38].
- **Side-by-Side Prose**: Displays dual rendered markdown columns representing each continuity's interpretation of the page [apps/web/src/screens/CompareScreen.tsx:39-47].

Sources: `apps/web/src/screens/CompareScreen.tsx:9-52`

---

## 6. TypesScreen: Entity Types and Field Schemas
The `TypesScreen` component (`apps/web/src/screens/TypesScreen.tsx`) manages schema definitions for page categories across a world.

- **Field Configuration**: Allows administrators to add, reorder, and configure custom field definitions (`FieldDef`) using supported field types (`text`, `longtext`, `number`, `select`, `multiselect`, `boolean`, `date`, `relation`, `tier`, etc.) [apps/web/src/screens/TypesScreen.tsx:7-8, 85-91].
- **Type Pack Import/Export**: Supports exporting type schemas as JSON bundles (`/worlds/:w/type-pack/export`) and importing packs with conflict strategies (`add`, `overwrite`, `replace`) [apps/web/src/screens/TypesScreen.tsx:45-57].

Sources: `apps/web/src/screens/TypesScreen.tsx:10-96`
