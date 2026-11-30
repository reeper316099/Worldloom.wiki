# Shared Components and Overlays

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/index.html](https://github.com/reeper316099/Worldloom/blob/main/apps/web/index.html)
- [apps/web/src/components/CodeEditor.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/CodeEditor.tsx)
- [apps/web/src/components/FolderTree.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/FolderTree.tsx)
- [apps/web/src/components/Overlays.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/Overlays.tsx)
- [apps/web/src/components/RenameDialog.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/RenameDialog.tsx)
- [apps/web/src/components/WorldNav.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/WorldNav.tsx)
- [apps/web/src/screens/DataScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/DataScreen.tsx)
- [apps/web/src/screens/SettingsScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/SettingsScreen.tsx)
- [apps/web/src/screens/TimelineScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/TimelineScreen.tsx)

</details>



This page details the implementation, data flow, and architecture of shared React components, global dialogs, overlays, code editors, and system management screens within the Worldloom frontend ([apps/web](https://github.com/reeper316099/Worldloom/blob/main/apps/web)). These components provide cross-cutting UI capabilities such as virtual folder trees, world subnavigation, global command bars, modal dialogs, markdown editing, spoiler progress tracking, synchronization panels, hover previews, and configuration management.

---

## 1. Core State Architecture (`useApp` Store)

Global UI state is managed by a centralized Zustand store defined in [apps/web/src/store.ts](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/store.ts). This store coordinates application-wide preferences and transient modal visibility without requiring deep prop drilling.

The state interface includes theme preferences (`dark`, `light`, `system`), information density (`comfortable`, `compact`), spoiler viewing mode (`author`, `reader`), active continuity, focus mode, command palette state, help modal visibility, progress panel visibility, world unlock state, and a transient toast notification queue.

```mermaid
graph TD
    subgraph subcode["Natural Language Space: Core UI Store"]
        ZustandStore["useAppStore"]:::system
        ThemePref["ThemeAndDensitySettings"]:::config
        SpoilerMode["AuthorVsReaderMode"]:::config
        Modals["GlobalDialogOverlays"]:::ui
    end

    subgraph subentity["Code Entity Space: apps/web/src/store.ts"]
        StoreDef["create<S> in apps/web/src/store.ts:1-28"]:::code
        StoreState["interface S in apps/web/src/store.ts:8-13"]:::code
        ToastHandler["toast in apps/web/src/store.ts:23-27"]:::code
    end

    ZustandStore --> StoreDef
    StoreDef --> StoreState
    Modals --> ToastHandler

    classDef system fill:#fff,stroke:#333,stroke-width:2px;
    classDef config fill:#fff,stroke:#333,stroke-width:1px;
    classDef ui fill:#fff,stroke:#333,stroke-width:1px;
    classDef code fill:#fff,stroke:#333,stroke-dasharray: 5 5;
```
*Fig 1: Mapping the global UI state architecture from conceptual state management to [apps/web/src/store.ts](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/store.ts).*

Sources: [apps/web/src/store.ts:1-28](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/store.ts#L1-L28)

---

## 2. Navigation and Layout Components (`WorldNav`, `FolderTree`)

Worldloom provides specialized navigation containers to switch between world views and manage virtual folder hierarchies.

* **`WorldNav`**: Renders the subnavigation bar for a specific world ([apps/web/src/components/WorldNav.tsx:5-13](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/WorldNav.tsx#L5-L13)). It exposes route items for Overview, Graph, Trees, Timeline, Tiers, Compare, Tier lists, Canon, Types, and Import/Export ([apps/web/src/components/WorldNav.tsx:3](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/WorldNav.tsx#L3)).
* **`FolderTree`**: Implements a sidebar tree of virtual world folders (`config/folders.json`) [apps/web/src/components/FolderTree.tsx:1](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/FolderTree.tsx#L1) supporting drag-and-drop organization of worlds and nested folders. Worlds remain flat on disk while virtual folders group them in the UI. Key helper functions include `childrenOf [apps/web/src/components/FolderTree.tsx:13-15](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/FolderTree.tsx#L13-L15), pathTo [apps/web/src/components/FolderTree.tsx:18-26](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/FolderTree.tsx#L18-L26), counts [apps/web/src/components/FolderTree.tsx:29-34](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/FolderTree.tsx#L29-L34), dragWorld` [apps/web/src/components/FolderTree.tsx:36-39](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/FolderTree.tsx#L36-L39), and `moveWorld` [apps/web/src/components/FolderTree.tsx:41-43](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/FolderTree.tsx#L41-L43).

```mermaid
graph TD
    subgraph subcode["Natural Language Space: Virtual Folder Tree"]
        Sidebar["FolderTreeSidebar"]:::ui
        DropHandler["DragAndDropManager"]:::logic
        FolderAPI["WorldFolderEndpoints"]:::data
    end

    subgraph subentity["Code Entity Space: apps/web/src/components/FolderTree.tsx"]
        FolderTreeComp["FolderTree in apps/web/src/components/FolderTree.tsx:45-108"]:::code
        MoveWorldFn["moveWorld in apps/web/src/components/FolderTree.tsx:41-43"]:::code
        ChildrenOfFn["childrenOf in apps/web/src/components/FolderTree.tsx:13-15"]:::code
        PathToFn["pathTo in apps/web/src/components/FolderTree.tsx:18-26"]:::code
    end

    Sidebar --> FolderTreeComp
    FolderTreeComp --> ChildrenOfFn
    FolderTreeComp --> PathToFn
    DropHandler --> MoveWorldFn
    MoveWorldFn --> FolderAPI

    classDef ui fill:#fff,stroke:#333,stroke-width:1px;
    classDef logic fill:#fff,stroke:#333,stroke-width:1px;
    classDef data fill:#fff,stroke:#333,stroke-width:1px;
    classDef code fill:#fff,stroke:#333,stroke-dasharray: 5 5;
```
*Fig 2: Structure and data flow of `FolderTree` virtual folder organization.*

Sources: [apps/web/src/components/WorldNav.tsx:1-13](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/WorldNav.tsx#L1-L13), [apps/web/src/components/FolderTree.tsx:1-131](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/FolderTree.tsx#L1-L131)

---

## 3. Command Palette and Quick Open (`Palette`)

The `Palette` component ([apps/web/src/components/Palette.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/Palette.tsx)) implements a dual-mode modal interface activated via global keyboard shortcuts (`Ctrl/Cmd+K` for commands, `Ctrl/Cmd+P` for quick page open). 

`Palette` acts as a thin wrapper that checks whether the palette kind is active ([apps/web/src/components/Palette.tsx:9-14](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/Palette.tsx#L9-L14)), rendering `PaletteInner` when triggered. Inside `PaletteInner`, user input drives real-time queries using `useSearch` and `useTypes` ([apps/web/src/components/Palette.tsx:23-24](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/Palette.tsx#L23-L24)).

The component filters navigation commands (such as switching themes, toggling author/reader mode, jumping to dashboard, or managing types) alongside live page search results. Keyboard navigation (`ArrowDown`, `ArrowUp`, `Enter`) updates the selected index (`sel`) and executes the associated callback (`run`) [apps/web/src/components/Palette.tsx:59-63](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/Palette.tsx#L59-L63).

Sources: [apps/web/src/components/Palette.tsx:1-76](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/Palette.tsx#L1-L76), [apps/web/src/store.ts:1-28](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/store.ts#L1-L28)

---

## 4. Notifications and Help Overlays (`Toasts` and `Help`)

Transient feedback and reference modals are housed in [apps/web/src/components/Overlays.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/Overlays.tsx).

* **`Toasts`**: Renders an accessible status region (`role="status"`, `aria-live="polite"`) displaying active toast items from the `useApp` store ([apps/web/src/components/Overlays.tsx:3-15](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/Overlays.tsx#L3-L15)). Toasts automatically expire after 8 seconds or provide action buttons (such as undoing a transaction).
* **`Help`**: Displays a modal dialog outlining keyboard shortcuts (e.g., `Ctrl/Cmd+K`, `Ctrl/Cmd+P`, `Ctrl/Cmd+E`, `G`, `T`) when `help` state is true ([apps/web/src/components/Overlays.tsx:17-32](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/Overlays.tsx#L17-L32)).

Sources: [apps/web/src/components/Overlays.tsx:1-32](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/Overlays.tsx#L1-L32), [apps/web/src/store.ts:23-28](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/store.ts#L23-L28)

---

## 5. Code Mirror Markdown Editor (`CodeEditor`)

The `CodeEditor` component ([apps/web/src/components/CodeEditor.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/CodeEditor.tsx)) provides an advanced code-editing interface for raw markdown pages using CodeMirror 6. 

It configures CodeMirror extensions for line numbering, history, markdown language support, line wrapping, autocomplete (for `[[` wikilinks fetching via `/suggest` and `/` snippet blocks), and optional Vim keybindings (`@replit/codemirror-vim`) managed via dynamic compartments (`vimC`, `spellC`) [apps/web/src/components/CodeEditor.tsx:2-64](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/CodeEditor.tsx#L2-L64).

Sources: [apps/web/src/components/CodeEditor.tsx:1-79](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/CodeEditor.tsx#L1-L79)

---

## 6. Spoiler Gating, Progress Tracking, and Integration Modals

Several specialized components handle world progression, spoiler gating, renaming, and external application links.

### Unlock Dialog (`UnlockDialog`)
When an encrypted world returns a `423 Locked` HTTP status or a `wl-locked` custom window event is dispatched, `UnlockDialog` opens to capture the user's passphrase ([apps/web/src/components/UnlockDialog.tsx:8-18](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/UnlockDialog.tsx#L8-L18)). Submitting the form posts to `/worlds/${slug}/unlock` and invalidates query caches upon success ([apps/web/src/components/UnlockDialog.tsx:21-29](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/UnlockDialog.tsx#L21-L29)).

### Rename Dialog (`RenameDialog`)
`RenameDialog` handles renaming a page title and coordinates inbound link behavior ([apps/web/src/components/RenameDialog.tsx:6-43](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/RenameDialog.tsx#L6-L43)). It offers three link options upon rename: rewriting all inbound wikilinks (`rewrite`), leaving a redirect alias (`redirect`), or doing nothing (`none`) [apps/web/src/components/RenameDialog.tsx:8](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/RenameDialog.tsx#L8), [apps/web/src/components/RenameDialog.tsx:32-38](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/RenameDialog.tsx#L32-L38). It supports undo transactions via transaction IDs (`r.txId`) returned by the server [apps/web/src/components/RenameDialog.tsx:17-21](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/RenameDialog.tsx#L17-L21).

### Reveal Picker (`RevealPicker`)
`RevealPicker` allows authors to configure spoiler gates on entities or sections ([apps/web/src/components/RevealPicker.tsx:6-35](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/RevealPicker.tsx#L6-L35)). It supports three gating modes:
1. `none`: Unconditional visibility.
2. `source`: Bound to a specific publication source and position/unit index (`sourceId`, `at`) [apps/web/src/components/RevealPicker.tsx:21-25](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/RevealPicker.tsx#L21-L25).
3. `arc`: Bound to completion of a narrative arc (`arcId`) [apps/web/src/components/RevealPicker.tsx:28-31](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/RevealPicker.tsx#L28-L31).

### Progress Panel (`ProgressPanel`)
`ProgressPanel` provides readers and authors with an interactive control panel for managing their viewing progress across world sources and arc checkpoints ([apps/web/src/components/ProgressPanel.tsx:8-74](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/ProgressPanel.tsx#L8-L74)). It computes implied floors for non-primary sources based on arc range definitions and integrates optional synchronization with the local Lorekeeper app.

### Lorekeeper Link (`LorekeeperLink`)
`LorekeeperLink` connects a world source to an external Lorekeeper library entry ([apps/web/src/components/LorekeeperLink.tsx:9-42](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/LorekeeperLink.tsx#L9-L42)). It queries local loopback endpoints (`/integrations/lorekeeper/search`) to search external media entries and map consumption progress directly into Worldloom's spoiler progression model.

Sources: [apps/web/src/components/UnlockDialog.tsx:1-41](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/UnlockDialog.tsx#L1-L41), [apps/web/src/components/RenameDialog.tsx:1-43](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/RenameDialog.tsx#L1-L43), [apps/web/src/components/RevealPicker.tsx:1-35](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/RevealPicker.tsx#L1-L35), [apps/web/src/components/ProgressPanel.tsx:1-74](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/ProgressPanel.tsx#L1-L74), [apps/web/src/components/LorekeeperLink.tsx:1-42](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/LorekeeperLink.tsx#L1-L42)

---

## 7. Synchronization and Data Management Screens

Data sharing, backups, vault imports, and folder synchronization are managed through dedicated cards and screens.

### Sync Card (`SyncCard`)
`SyncCard` ([apps/web/src/components/SyncCard.tsx:28-104](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/SyncCard.tsx#L28-L104)) manages offline synchronization and bundle distribution:
* **Bundle Export**: Generates encrypted or unencrypted `.worldloom-bundle` files containing pages, relations, events, and types ([apps/web/src/components/SyncCard.tsx:42-46](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/SyncCard.tsx#L42-L46)).
* **Bundle Merge**: Previews and applies bundle imports with three-way merge conflict resolution strategies (`newer`, `local`, `remote`, `both`) [apps/web/src/components/SyncCard.tsx:47-53](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/SyncCard.tsx#L47-L53).
* **Folder Sync**: Maintains synchronization against a designated local directory path via desktop IPC bindings ([apps/web/src/components/SyncCard.tsx:54-61](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/SyncCard.tsx#L54-L61)).

### Data Screen (`DataScreen`)
`DataScreen` ([apps/web/src/screens/DataScreen.tsx:20-145](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/DataScreen.tsx#L20-L145)) handles full-world export formats (JSON backup, Markdown ZIP vault, single HTML file, static site archive, and typed CSV tables) as well as bulk import previews and commits for Markdown vaults and CSV files. Import operations return transaction identifiers (`txId`) supporting immediate undo actions.

Sources: [apps/web/src/components/SyncCard.tsx:1-104](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/SyncCard.tsx#L1-L104), [apps/web/src/screens/DataScreen.tsx:1-145](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/DataScreen.tsx#L1-L145)

---

## 8. Interactive Document Overlays (`HoverCard`)

The `useHoverCards` hook ([apps/web/src/components/HoverCard.tsx:9-36](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/HoverCard.tsx#L9-L36)) enhances rendered wiki markdown by providing server-filtered preview cards when users hover over internal wikilinks (`a.wikilink[data-target]`).

```mermaid
sequenceDiagram
    participant User as UserMouse
    participant Hook as useHoverCardsInHoverCardFile
    participant Server as FastifyAPIEndpoint

    User->>Hook: onMouseOverTargetAnchor
    Note over Hook: DebounceTimer280ms
    Hook->>Server: GETCardPayloadWithModeAndCont
    Server-->>Hook: ReturnCardPayloadHiddenTitleExcerptRows
    Hook->>User: RenderFloatingTooltipHoverCard
    User->>Hook: onMouseOutAnchor
    Hook->>User: DismissTooltip
```
*Fig 3: Sequence of events for server-side spoiler-filtered hover card previews.*

Sources: [apps/web/src/components/HoverCard.tsx:1-36](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/HoverCard.tsx#L1-L36)

---

## 9. Settings and Preferences Screen (`SettingsScreen`)

The settings screen ([apps/web/src/screens/SettingsScreen.tsx:35-75](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/SettingsScreen.tsx#L35-L75)) provides centralized configuration for:
* **Appearance**: Theme selection (`dark`, `light`, `system`) and information density (`comfortable`, `compact`) [apps/web/src/screens/SettingsScreen.tsx:47-50](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/SettingsScreen.tsx#L47-L50).
* **Spoilers**: Toggling title visibility for gated pages (`hideTitles`) [apps/web/src/screens/SettingsScreen.tsx:51-55](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/SettingsScreen.tsx#L51-L55).
* **Security**: Configuring automatic locking intervals for encrypted worlds (`autoLockMinutes`) [apps/web/src/screens/SettingsScreen.tsx:56-63](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/SettingsScreen.tsx#L56-L63).
* **Integrations**: `LorekeeperCard` for configuring local media progress sync ([apps/web/src/screens/SettingsScreen.tsx:9-33](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/SettingsScreen.tsx#L9-L33)).
* **Data Storage**: Resolving local data directory paths and invoking desktop file manager actions via `window.worldloomDesktop` IPC bindings ([apps/web/src/screens/SettingsScreen.tsx:65-71](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/SettingsScreen.tsx#L65-L71)).

Sources: [apps/web/src/screens/SettingsScreen.tsx:1-75](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/SettingsScreen.tsx#L1-L75)

---
