# Reading and Editing Screens

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/src/components/Palette.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/Palette.tsx)
- [apps/web/src/screens/CanonScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/CanonScreen.tsx)
- [apps/web/src/screens/CompareScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/CompareScreen.tsx)
- [apps/web/src/screens/EditorScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/EditorScreen.tsx)
- [apps/web/src/screens/Home.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/Home.tsx)
- [apps/web/src/screens/PageScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/PageScreen.tsx)

</details>



## Purpose and Scope
This section covers the primary reading, authoring, and structural configuration screens of the Worldloom React frontend ([apps/web](https://github.com/reeper316099/Worldloom/blob/main/apps/web)). These screens provide the user interface for interacting with local world repositories, rendering spoiler-gated wiki pages with rich infoboxes and backlinks, authoring content with live server-side preview, comparing content across narrative continuities, managing canonical sources and arcs, and configuring entity types and search commands.

---

## 1. Home and Dashboard
The application entry point begins at the global `Home` screen ([apps/web/src/screens/Home.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/Home.tsx)), which lists all locally discovered worlds, starter demo worlds retrieved via `/starter-worlds`, and provides options for importing backups or joining synced folders (`JoinDialog`) [apps/web/src/screens/Home.tsx:27-51](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/Home.tsx#L27-L51), [apps/web/src/screens/Home.tsx:65-79](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/Home.tsx#L65-L79). World selection is filtered through virtual folder states stored locally (`localStorage` key `wl-folder`) [apps/web/src/screens/Home.tsx:57-61](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/Home.tsx#L57-L61). Upon selecting a world, the user navigates into the active world router context (`/w/:slug`).

```mermaid
graph TD
    HomeComponent["Home"] -->|"/api/v1/worlds"| GetWorlds["useWorlds()"]
    HomeComponent -->|"/api/v1/starter-worlds"| GetStarters["useQuery()"]
    HomeComponent -->|"/api/v1/import/backup"| ImportBackup["api.post()"]
    HomeComponent -->|"/api/v1/sync/join"| JoinWorld["JoinDialog"]
```

Sources: [apps/web/src/screens/Home.tsx:27-116](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/Home.tsx#L27-L116)
Sources: [apps/web/src/screens/Home.tsx:27-116](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/Home.tsx#L27-L116)

---

## 2. PageScreen: Rendering, Spoilers, Infoboxes and Backlinks
The `PageScreen` component ([apps/web/src/screens/PageScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/PageScreen.tsx)) handles the loading and presentation of individual wiki pages. It queries the server for page content using the active navigation mode (`author` or `reader`) and continuity context [apps/web/src/screens/PageScreen.tsx:17-20](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/PageScreen.tsx#L17-L20).

Key UI features rendered on `PageScreen`:
- **Breadcrumbs and Badges**: Displays hierarchical location crumbs, entity type badges, status markers, and `dmOnly` indicators [apps/web/src/screens/PageScreen.tsx:61-70](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/PageScreen.tsx#L61-L70).
- **Spoiler Gating**: If a page is hidden or contains gated spoiler blocks (`.spoiler-hidden`), user interaction triggers a reveal mutation via the server progress API (`POST /worlds/:w/progress/reveal`) [apps/web/src/screens/PageScreen.tsx:24-30](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/PageScreen.tsx#L24-L30), [apps/web/src/screens/PageScreen.tsx:46-58](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/PageScreen.tsx#L46-L58).
- **Infobox & Backlinks**: The sidebar (`aside.rail`) hosts the structured `Infobox` component, backlink queries (`/worlds/:w/backlinks/:id`), author-mode history logs (`/worlds/:w/history/:id`), extracted claims, categories, and tags [apps/web/src/screens/PageScreen.tsx:21-23](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/PageScreen.tsx#L21-L23), [apps/web/src/screens/PageScreen.tsx:78-98](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/PageScreen.tsx#L78-L98).

```mermaid
graph TD
    UserNav["UserNavigation"] -->|"wPath(w, 'p', ref_)"| PageScreen["PageScreen.tsx"]
    PageScreen -->|"/worlds/:w/pages/:ref"| FetchPage["api.get()"]
    PageScreen -->|"/worlds/:w/backlinks/:id"| FetchBacklinks["useQuery()"]
    PageScreen -->|"/worlds/:w/history/:id"| FetchHistory["useQuery()"]
    PageScreen -->|"/worlds/:w/progress/reveal"| PostReveal["useMutation()"]
```

Sources: [apps/web/src/screens/PageScreen.tsx:11-104](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/PageScreen.tsx#L11-L104)
Sources: [apps/web/src/screens/PageScreen.tsx:11-104](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/PageScreen.tsx#L11-L104)

---

## 3. EditorScreen: Live Preview and Autosave
The `EditorScreen` component ([apps/web/src/screens/EditorScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/EditorScreen.tsx)) provides the authoring interface for page markdown bodies, metadata, and structured fields. It retrieves raw page data (`GET /worlds/:w/pages/:ref/raw`) and manages local editing state [apps/web/src/screens/EditorScreen.tsx:27](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/EditorScreen.tsx#L27).

Key mechanisms:
- **Live Preview**: Debounces updates to send the raw markdown body to the server-side render endpoint (`POST /worlds/:w/render`), ensuring syntax highlighting, wikilinks, and infobox evaluations mirror the reader experience [apps/web/src/screens/EditorScreen.tsx:59-65](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/EditorScreen.tsx#L59-L65).
- **Debounced Autosave**: Modifications to body, metadata, or fields trigger a debounced `PATCH` request to `/worlds/:w/pages/:page.id` after a 1200ms quiet period [apps/web/src/screens/EditorScreen.tsx:68-96](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/EditorScreen.tsx#L68-L96).
- **View Modes**: Supports toggling between the block editor (`BlockEditor`) and raw markdown source (`CodeEditor`), alongside Vim keybindings and preview split-panes [apps/web/src/screens/EditorScreen.tsx:48-52](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/EditorScreen.tsx#L48-L52), [apps/web/src/screens/EditorScreen.tsx:109-112](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/EditorScreen.tsx#L109-L112).

```mermaid
graph TD
    EditorInput["EditorScreen"] -->|"/worlds/:w/pages/:ref/raw"| GetRaw["api.get()"]
    EditorInput -->|"/worlds/:w/render"| PostRender["api.post()"]
    EditorInput -->|"/worlds/:w/pages/:id"| PatchPage["api.patch()"]
```

Sources: [apps/web/src/screens/EditorScreen.tsx:25-112](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/EditorScreen.tsx#L25-L112)
Sources: [apps/web/src/screens/EditorScreen.tsx:25-112](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/EditorScreen.tsx#L25-L112)

---

## 4. CanonScreen: Managing Continuities, Sources and Arcs
The `CanonScreen` component ([apps/web/src/screens/CanonScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/CanonScreen.tsx)) implements the administrative interface for world architecture. It uses the `useSection` hook to manage local state arrays for three core canonical domains [apps/web/src/screens/CanonScreen.tsx:17-32](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/CanonScreen.tsx#L17-L32):
1. **Continuities**: Narrative branches (e.g., Web Novel vs. Adaptation) with color pickers and primary flags [apps/web/src/screens/CanonScreen.tsx:48-63](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/CanonScreen.tsx#L48-L63).
2. **Sources**: External origin points mapped to specific continuities with unit definitions and Lorekeeper link integration [apps/web/src/screens/CanonScreen.tsx:65-84](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/CanonScreen.tsx#L65-L84).
3. **Arcs**: Shared narrative checkpoints mapping proportional ranges across multiple sources [apps/web/src/screens/CanonScreen.tsx:86-89](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/CanonScreen.tsx#L86-L89).

Sources: [apps/web/src/screens/CanonScreen.tsx:34-89](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/CanonScreen.tsx#L34-L89)

---

## 5. CompareScreen: Continuity Differential Analysis
The `CompareScreen` component ([apps/web/src/screens/CompareScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/CompareScreen.tsx)) allows users to examine divergences between two narrative continuities for a given page [apps/web/src/screens/CompareScreen.tsx:9-52](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/CompareScreen.tsx#L9-L52).

- **API Integration**: Requests comparison payloads from `/worlds/:w/pages/:ref/compare` with query parameters `?mode=author&a=<id>&b=<id>` [apps/web/src/screens/CompareScreen.tsx:16](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/CompareScreen.tsx#L16).
- **Infobox Diff Table**: Renders a structured comparison table highlighting differing field values between continuity `a` and continuity `b` [apps/web/src/screens/CompareScreen.tsx:31-38](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/CompareScreen.tsx#L31-L38).
- **Side-by-Side Prose**: Displays dual rendered markdown columns representing each continuity's interpretation [apps/web/src/screens/CompareScreen.tsx:39-47](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/CompareScreen.tsx#L39-L47).

Sources: [apps/web/src/screens/CompareScreen.tsx:9-52](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/CompareScreen.tsx#L9-L52)

---

## 6. Palette and Search Mechanics
Global command navigation and search suggest functionality are unified within the `Palette` component ([apps/web/src/components/Palette.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/Palette.tsx)) `apps/web/src/screens/Palette.tsx:9-76`. 

- **Command Palette (`kind === 'command'`)**: Offers fast execution of actions such as toggling reading/author mode, cycling themes, navigating to canon management, or creating new pages of specific entity types [apps/web/src/components/Palette.tsx:34-48](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/Palette.tsx#L34-L48).
- **Quick Open (`kind === 'open'`)**: Uses `useSearch` hooks to query server-side BM25 indexes for real-time page suggestions and aliases [apps/web/src/components/Palette.tsx:23-31](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/Palette.tsx#L23-L31).

Sources: [apps/web/src/components/Palette.tsx:9-76](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/Palette.tsx#L9-L76)

---
