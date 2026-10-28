<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/src/components/HoverCard.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/HoverCard.tsx)
- [apps/web/src/components/LorekeeperLink.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/LorekeeperLink.tsx)
- [apps/web/src/components/Overlays.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/Overlays.tsx)
- [apps/web/src/components/Palette.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/Palette.tsx)
- [apps/web/src/components/ProgressPanel.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/ProgressPanel.tsx)
- [apps/web/src/components/RevealPicker.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/RevealPicker.tsx)
- [apps/web/src/components/SyncCard.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/SyncCard.tsx)
- [apps/web/src/components/UnlockDialog.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/UnlockDialog.tsx)
- [apps/web/src/screens/DataScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/DataScreen.tsx)
- [apps/web/src/screens/SettingsScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/SettingsScreen.tsx)
- [apps/web/src/store.ts](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/store.ts)
- [docs/SECURITY.md](https://github.com/reeper316099/Worldloom/blob/main/docs/SECURITY.md)

</details>



This page details the implementation, data flow, and architecture of shared React components, global dialogs, overlays, and system management screens within the Worldloom frontend (`apps/web`). These components provide cross-cutting UI capabilities such as global command bars, modal dialogs, spoiler progress tracking, synchronization panels, hover previews, and configuration management.

---

## 1. Core State Architecture (`useApp` Store)

Global UI state is managed by a centralized Zustand store defined in `apps/web/src/store.ts`. This store coordinates application-wide preferences and transient modal visibility without requiring deep prop drilling.

The state interface includes theme preferences (`dark`, `light`, `system`), information density (`comfortable`, `compact`), spoiler viewing mode (`author`, `reader`), active continuity, focus mode, command palette state, help modal visibility, progress panel visibility, world unlock state, and a transient toast notification queue.

```mermaid
graph TD
    subcode["Natural Language Space: Core UI Store"]
        ZustandStore["useApp Store"]:::system
        ThemePref["Theme & Density Settings"]:::config
        SpoilerMode["Author vs Reader Mode"]:::config
        Modals["Global Dialog Overlays"]:::ui
    end

    subentity["Code Entity Space: apps/web/src/store.ts"]
        StoreDef["create<S> in apps/web/src/store.ts:1-28"]:::code
        StoreState["interface S in apps/web/src/store.ts:8-13"]:::code
        ToastHandler["toast() in apps/web/src/store.ts:23-27"]:::code
    end

    ZustandStore --> StoreDef
    StoreDef --> StoreState
    Modals --> ToastHandler

    classDef system fill:#fff,stroke:#333,stroke-width:2px;
    classDef config fill:#fff,stroke:#333,stroke-width:1px;
    classDef ui fill:#fff,stroke:#333,stroke-width:1px;
    classDef code fill:#fff,stroke:#333,stroke-dasharray: 5 5;
```
*Fig 1: Mapping the global UI state architecture from conceptual state management to `apps/web/src/store.ts`.*

Sources: `apps/web/src/store.ts:1-28`

---

## 2. Command Palette and Quick Open (`Palette`)

The `Palette` component (`apps/web/src/components/Palette.tsx`) implements a dual-mode modal interface activated via global keyboard shortcuts (`Ctrl/Cmd+K` for commands, `Ctrl/Cmd+P` for quick page open). 

`Palette` acts as a thin wrapper that checks whether the palette kind is active (`apps/web/src/components/Palette.tsx:9-14`), rendering `PaletteInner` when triggered. Inside `PaletteInner`, user input drives real-time queries using `useSearch` and `useTypes` (`apps/web/src/components/Palette.tsx:23-24`).

```mermaid
graph TD
    subcode["Natural Language Space: Command Palette Execution"]
        UserKey["User Press Ctrl+K or Ctrl+P"]:::input
        PaletteWrapper["Palette Component"]:::ui
        InnerEval["PaletteInner Mode Routing"]:::logic
        SearchAPI["useSearch & useTypes Hooks"]:::data
        RouterAction["Navigation via router go()"]:::action
    end

    subentity["Code Entity Space: apps/web/src/components/Palette.tsx"]
        PaletteFn["Palette() in apps/web/src/components/Palette.tsx:9-14"]:::code
        PaletteInnerFn["PaletteInner() in apps/web/src/components/Palette.tsx:16-76"]:::code
        ItemsMemo["items useMemo hook in apps/web/src/components/Palette.tsx:27-52"]:::code
        KeydownHandler["onKeyDown event in apps/web/src/components/Palette.tsx:59-63"]:::code
    end

    UserKey --> PaletteWrapper
    PaletteWrapper --> PaletteFn
    PaletteFn --> PaletteInnerFn
    PaletteInnerFn --> ItemsMemo
    PaletteInnerFn --> KeydownHandler
    ItemsMemo --> SearchAPI
    KeydownHandler --> RouterAction

    classDef input fill:#fff,stroke:#333,stroke-width:1px;
    classDef ui fill:#fff,stroke:#333,stroke-width:1px;
    classDef logic fill:#fff,stroke:#333,stroke-width:1px;
    classDef data fill:#fff,stroke:#333,stroke-width:1px;
    classDef action fill:#fff,stroke:#333,stroke-width:1px;
    classDef code fill:#fff,stroke:#333,stroke-dasharray: 5 5;
```
*Fig 2: Control flow of the command and quick-open palette.*

The component filters navigation commands (such as switching themes, toggling author/reader mode, jumping to dashboard, or managing types) alongside live page search results. Keyboard navigation (`ArrowDown`, `ArrowUp`, `Enter`) updates the selected index (`sel`) and executes the associated callback (`run`) [apps/web/src/components/Palette.tsx:59-63](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/Palette.tsx#L59-L63).

Sources: `apps/web/src/components/Palette.tsx:1-76`, `apps/web/src/store.ts:1-28`

---

## 3. Notifications and Help Overlays (`Toasts` and `Help`)

Transient feedback and reference modals are housed in `apps/web/src/components/Overlays.tsx`.

* **`Toasts`**: Renders an accessible status region (`role="status"`, `aria-live="polite"`) displaying active toast items from the `useApp` store (`apps/web/src/components/Overlays.tsx:3-15`). Toasts automatically expire after 8 seconds or provide action buttons (such as undoing a transaction).
* **`Help`**: Displays a modal dialog outlining keyboard shortcuts (e.g., `Ctrl/Cmd+K`, `Ctrl/Cmd+P`, `Ctrl/Cmd+E`, `G`, `T`) when `help` state is true (`apps/web/src/components/Overlays.tsx:17-32`).

Sources: `apps/web/src/components/Overlays.tsx:1-32`, `apps/web/src/store.ts:23-28`

---

## 4. Spoiler Gating, Progress Tracking, and Integration Modals

Several specialized components handle world progression, spoiler gating, and external application links.

### Unlock Dialog (`UnlockDialog`)
When an encrypted world returns a `423 Locked` HTTP status or a `wl-locked` custom window event is dispatched, `UnlockDialog` opens to capture the user's passphrase (`apps/web/src/components/UnlockDialog.tsx:8-18`). Submitting the form posts to `/worlds/${slug}/unlock` and invalidates query caches upon success (`apps/web/src/components/UnlockDialog.tsx:21-29`).

### Reveal Picker (`RevealPicker`)
`RevealPicker` allows authors to configure spoiler gates on entities or sections (`apps/web/src/components/RevealPicker.tsx:6-35`). It supports three gating modes:
1. `none`: Unconditional visibility.
2. `source`: Bound to a specific publication source and position/unit index (`sourceId`, `at`) [apps/web/src/components/RevealPicker.tsx:21-25](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/RevealPicker.tsx#L21-L25).
3. `arc`: Bound to completion of a narrative arc (`arcId`) [apps/web/src/components/RevealPicker.tsx:28-31](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/RevealPicker.tsx#L28-L31).

### Progress Panel (`ProgressPanel`)
`ProgressPanel` provides readers and authors with an interactive control panel for managing their viewing progress across world sources and arc checkpoints (`apps/web/src/components/ProgressPanel.tsx:8-74`). It computes implied floors for non-primary sources based on arc range definitions and integrates optional synchronization with the local Lorekeeper app.

### Lorekeeper Link (`LorekeeperLink`)
`LorekeeperLink` connects a world source to an external Lorekeeper library entry (`apps/web/src/components/LorekeeperLink.tsx:9-42`). It queries local loopback endpoints (`/integrations/lorekeeper/search`) to search external media entries and map consumption progress directly into Worldloom's spoiler progression model.

Sources: `apps/web/src/components/UnlockDialog.tsx:1-41`, `apps/web/src/components/RevealPicker.tsx:1-35`, `apps/web/src/components/ProgressPanel.tsx:1-74`, `apps/web/src/components/LorekeeperLink.tsx:1-42`

---

## 5. Synchronization and Data Management Screens

Data sharing, backups, vault imports, and folder synchronization are managed through dedicated cards and screens.

### Sync Card (`SyncCard`)
`SyncCard` (`apps/web/src/components/SyncCard.tsx:28-104`) manages offline synchronization and bundle distribution:
* **Bundle Export**: Generates encrypted or unencrypted `.worldloom-bundle` files containing pages, relations, events, and types (`apps/web/src/components/SyncCard.tsx:42-46`).
* **Bundle Merge**: Previews and applies bundle imports with three-way merge conflict resolution strategies (`newer`, `local`, `remote`, `both`) [apps/web/src/components/SyncCard.tsx:47-53](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/SyncCard.tsx#L47-L53).
* **Folder Sync**: Maintains synchronization against a designated local directory path via desktop IPC bindings (`apps/web/src/components/SyncCard.tsx:54-61`).

### Data Screen (`DataScreen`)
`DataScreen` (`apps/web/src/screens/DataScreen.tsx:20-145`) handles full-world export formats (JSON backup, Markdown ZIP vault, single HTML file, static site archive, and typed CSV tables) as well as bulk import previews and commits for Markdown vaults and CSV files. Import operations return transaction identifiers (`txId`) supporting immediate undo actions.

Sources: `apps/web/src/components/SyncCard.tsx:1-104`, `apps/web/src/screens/DataScreen.tsx:1-145`

---

## 6. Interactive Document Overlays (`HoverCard`)

The `useHoverCards` hook (`apps/web/src/components/HoverCard.tsx:9-36`) enhances rendered wiki markdown by providing server-filtered preview cards when users hover over internal wikilinks (`a.wikilink[data-target]`).

```mermaid
sequenceDiagram
    participant User as User Mouse
    participant Hook as useHoverCards (HoverCard.tsx)
    participant Server as Fastify API (/api/v1/worlds/:w/card/:target)

    User->>Hook: onMouseOver target anchor
    Note over Hook: Debounce timer (280ms)
    Hook->>Server: GET /card/:target?mode=...&cont=...
    Server-->>Hook: Return Card payload (hidden, title, excerpt, rows)
    Hook->>User: Render floating tooltip (hovercard)
    User->>Hook: onMouseOut anchor
    Hook->>User: Dismiss tooltip
```
*Fig 3: Sequence of events for server-side spoiler-filtered hover card previews.*

Sources: `apps/web/src/components/HoverCard.tsx:1-36`

---

## 7. Settings and Preferences Screen (`SettingsScreen`)

The settings screen (`apps/web/src/screens/SettingsScreen.tsx:35-75`) provides centralized configuration for:
* **Appearance**: Theme selection (`dark`, `light`, `system`) and information density (`comfortable`, `compact`) [apps/web/src/screens/SettingsScreen.tsx:47-50](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/SettingsScreen.tsx#L47-L50).
* **Spoilers**: Toggling title visibility for gated pages (`hideTitles`) [apps/web/src/screens/SettingsScreen.tsx:51-55](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/SettingsScreen.tsx#L51-L55).
* **Security**: Configuring automatic locking intervals for encrypted worlds (`autoLockMinutes`) [apps/web/src/screens/SettingsScreen.tsx:56-63](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/SettingsScreen.tsx#L56-L63).
* **Integrations**: `LorekeeperCard` for configuring local media progress sync (`apps/web/src/screens/SettingsScreen.tsx:9-33`).
* **Data Storage**: Resolving local data directory paths and invoking desktop file manager actions via `window.worldloomDesktop` IPC bindings (`apps/web/src/screens/SettingsScreen.tsx:65-71`).

Sources: `apps/web/src/screens/SettingsScreen.tsx:1-75`
