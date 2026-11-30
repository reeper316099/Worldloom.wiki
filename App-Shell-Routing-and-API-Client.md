# App Shell, Routing and API Client

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/src/App.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/App.tsx)
- [apps/web/src/api.ts](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/api.ts)
- [apps/web/src/components/LorekeeperLink.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/LorekeeperLink.tsx)
- [apps/web/src/components/ProgressPanel.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/ProgressPanel.tsx)
- [apps/web/src/components/SyncCard.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/SyncCard.tsx)
- [apps/web/src/components/UnlockDialog.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/UnlockDialog.tsx)
- [apps/web/src/hooks.ts](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/hooks.ts)
- [apps/web/src/store.ts](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/store.ts)

</details>



This page details the web frontend architecture ([apps/web](https://github.com/reeper316099/Worldloom/blob/main/apps/web)) of Worldloom. It covers application bootstrap (`main.tsx`), root component shell, hotkeys, and error boundary (`App.tsx`), routing logic (`router.ts`), desktop integration bridges (`desktop.ts`), the API fetch wrapper with authentication and retries (`api.ts`), data-fetching hooks (`hooks.ts`), and global application state (`store.ts`).

---

## 1. Application Bootstrap, Shell, and Hotkeys

The entry point of the React application initializes a TanStack `QueryClient` instance configured with aggressive caching, automated retries for idempotent requests, and reconnection listeners [apps/web/src/main.tsx:1-13](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/main.tsx#L1-L13). It mounts the `<App />` component inside a `QueryClientProvider` [apps/web/src/main.tsx:9-13](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/main.tsx#L9-L13).

The root shell component (`App`) coordinates theme injection (`useTheme` and `useWorldTheme`), global keyboard shortcuts (`useHotkeys`), native desktop menu actions, error boundary protection via the `Boundary` class, and route-based screen rendering [apps/web/src/App.tsx:29-140](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/App.tsx#L29-L140). Hotkeys support commands like `Cmd/Ctrl+K` for the command palette, `Cmd/Ctrl+P` for file opening, spoiler mode toggling (`Cmd/Ctrl+Shift+S`), and quick navigation [apps/web/src/App.tsx:57-84](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/App.tsx#L57-L84). Screen rendering failures are isolated using the `Boundary` React error boundary class, preventing the entire application from blanking out [apps/web/src/App.tsx:100-108](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/App.tsx#L100-L108).

```mermaid
graph TD
    EntryPoint["main.tsx"] --> QueryProvider["QueryClientProvider"]
    QueryProvider --> RootApp["App.tsx: App()"]
    RootApp --> ThemeHook["useTheme() & useWorldTheme()"]
    RootApp --> HotkeyHook["useHotkeys()"]
    RootApp --> EventHook["useLiveEvents()"]
    RootApp --> DesktopBridge["window.worldloomDesktop.onMenu()"]
    RootApp --> ErrorBoundary["Boundary class"]
    ErrorBoundary --> ScreenRenderer["Route Screen Switch"]

    sub_graph_sources
    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*Sources: [apps/web/src/main.tsx:1-13](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/main.tsx#L1-L13), [apps/web/src/App.tsx:29-140](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/App.tsx#L29-L140)*

---

## 2. Global State Management (`store.ts`)

Global UI state is managed via Zustand in `store.ts` [apps/web/src/store.ts:1-28](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/store.ts#L1-L28). The `useApp` store centralizes user preferences, active filters, and modal visibility states, persisting core preferences such as `theme`, `density`, and `mode` to `localStorage`.

State properties and actions include:
*   `theme`: Theme preference (`'dark' | 'light' | 'system'`) [apps/web/src/store.ts:3](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/store.ts#L3).
*   `density`: UI layout density (`'comfortable' | 'compact'`) [apps/web/src/store.ts:9](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/store.ts#L9).
*   `mode`: Spoiler visibility mode (`'author' | 'reader'`) [apps/web/src/store.ts:9](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/store.ts#L9).
*   `continuity`: Active continuity scope filter [apps/web/src/store.ts:9](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/store.ts#L9).
*   `palette`: Command palette or quick-open selector state (`null | 'command' | 'open'`) [apps/web/src/store.ts:10](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/store.ts#L10).
*   `unlock`: Active world slug requiring passphrase entry [apps/web/src/store.ts:10](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/store.ts#L10).
*   `toasts`: Active notification queue with optional action callbacks [apps/web/src/store.ts:7](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/store.ts#L7).

```mermaid
graph TD
    ZustandStore["store.ts: useApp()"] --> ThemeState["theme preference"]
    ZustandStore --> DensityState["density setting"]
    ZustandStore --> ModeState["author/reader mode"]
    ZustandStore --> ContinuityState["continuity filter"]
    ZustandStore --> PaletteState["palette modal state"]
    ZustandStore --> UnlockState["unlock slug state"]
    ZustandStore --> ToastQueue["toasts notifications"]

    sub_graph_sources
    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*Sources: [apps/web/src/store.ts:1-28](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/store.ts#L1-L28)*

---

## 3. API Client Architecture and Desktop Bridge (`api.ts`)

The API wrapper in `api.ts` handles communication between the React frontend and the Go backend server [apps/web/src/api.ts:1-54](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/api.ts#L1-L54). Configuration is retrieved lazily from `window.worldloom`, which is populated asynchronously by the Wails desktop bridge before the app renders [apps/web/src/api.ts:3-4](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/api.ts#L3-L4).

The core request function `req<T>` handles:
*   **Bearer Token Authentication**: Injects `Authorization: Bearer <token>` into HTTP headers [apps/web/src/api.ts:21](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/api.ts#L21).
*   **Automatic Retries**: Retries idempotent methods (`GET`, `PUT`, `DELETE`) up to 3 times with exponential backoff on network dropouts or intermittent 5xx gateway/proxy errors [apps/web/src/api.ts:13-36](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/api.ts#L13-L36).
*   **Error Parsing**: Converts non-ok HTTP responses into structured `ApiErr` instances containing status codes and server error details [apps/web/src/api.ts:6-8](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/api.ts#L6-L8), [apps/web/src/api.ts:45](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/api.ts#L45).
*   **Lock Handling**: Intercepts HTTP `423 Locked` responses and dispatches a custom `wl-locked` window event to prompt the user for an encryption passphrase via `UnlockDialog` [apps/web/src/api.ts:40-44](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/api.ts#L40-L44), [apps/web/src/components/UnlockDialog.tsx:7-18](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/UnlockDialog.tsx#L7-L18).

```mermaid
graph TD
    ClientCall["api.get() / api.post()"] --> ReqWrapper["api.ts: req()"]
    ReqWrapper --> FetchAPI["fetch() with Authorization Bearer"]
    FetchAPI --> CheckStatus{"Response Status Check"}
    CheckStatus -->|Error 5xx / Proxy Fail| RetryLogic["Exponential backoff & retry"]
    CheckStatus -->|Error 423 Locked| LockEvent["Dispatch wl-locked event"]
    CheckStatus -->|Success| ParseJSON["Parse JSON payload or throw ApiErr"]

    sub_graph_sources
    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*Sources: [apps/web/src/api.ts:1-54](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/api.ts#L1-L54)*

---

## 4. Data Fetching Hooks and Live Events (`hooks.ts`)

Data retrieval and server synchronization are organized into TanStack Query hooks in `hooks.ts` [apps/web/src/hooks.ts:1-39](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/hooks.ts#L1-L39). These hooks wrap API client methods with typed query keys, ensuring automated background refetching and caching.

Key hooks include:
*   `useWorlds()`: Fetches world summaries [apps/web/src/hooks.ts:7](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/hooks.ts#L7).
*   `useWorld(w)`: Fetches specific world configuration details [apps/web/src/hooks.ts:9](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/hooks.ts#L9).
*   `useTypes(w)`: Retrieves custom entity type definitions [apps/web/src/hooks.ts:10](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/hooks.ts#L10).
*   `useList(w, params)`: Queries paginated page listings respecting current spoiler modes [apps/web/src/hooks.ts:18-21](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/hooks.ts#L18-L21).
*   `useLiveEvents()`: Subscribes to SSE/live file updates via `subscribeEvents` from `./desktop`, coalescing bursts of disk changes to invalidate query caches (`qc.invalidateQueries()`) [apps/web/src/hooks.ts:31-39](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/hooks.ts#L31-L39).

```mermaid
graph TD
    ReactComponent["React Screen Component"] --> QueryHook["hooks.ts: useWorld() / useList()"]
    QueryHook --> TanStackQuery["TanStack Query Cache"]
    TanStackQuery --> ApiClient["api.ts: api.get()"]
    SSEvents["hooks.ts: useLiveEvents()"] --> SubEvents["subscribeEvents() from desktop.ts"]
    SubEvents --> InvalidateCache["qc.invalidateQueries()"]
    InvalidateCache --> TanStackQuery

    sub_graph_sources
    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*Sources: [apps/web/src/hooks.ts:1-39](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/hooks.ts#L1-L39)*

---

## 5. Shell Dialogs and Overlays

The shell integrates critical global dialogs and management panels to handle application state transitions:
*   `ProgressPanel`: Manages per-source reading position, arc checkpoints, implied floors, and Lorekeeper integration syncing [apps/web/src/components/ProgressPanel.tsx:7-74](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/ProgressPanel.tsx#L7-L74).
*   `UnlockDialog`: Prompts for passphrase input when interacting with locked or encrypted worlds [apps/web/src/components/UnlockDialog.tsx:7-41](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/UnlockDialog.tsx#L7-L41).
*   `SyncCard`: Manages bundle exports, imports, merge previews, conflict resolutions, and folder synchronization [apps/web/src/components/SyncCard.tsx:27-103](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/SyncCard.tsx#L27-L103).
*   `LorekeeperLink`: Links world sources to external Lorekeeper libraries for automated reading progress tracking [apps/web/src/components/LorekeeperLink.tsx:8-42](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/LorekeeperLink.tsx#L8-L42).

```mermaid
graph TD
    AppShell["App.tsx Shell"] --> ProgressDialog["ProgressPanel.tsx"]
    AppShell --> UnlockDialog["UnlockDialog.tsx"]
    AppShell --> SyncCard["SyncCard.tsx"]
    AppShell --> LorekeeperLink["LorekeeperLink.tsx"]
    UnlockDialog --> ApiUnlock["api.post /worlds/slug/unlock"]
    ProgressPanel --> ApiProgress["api.put /worlds/slug/progress"]

    sub_graph_sources
    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*Sources: [apps/web/src/App.tsx:86-98](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/App.tsx#L86-L98), [apps/web/src/components/ProgressPanel.tsx:7-74](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/ProgressPanel.tsx#L7-L74), [apps/web/src/components/UnlockDialog.tsx:7-41](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/UnlockDialog.tsx#L7-L41), [apps/web/src/components/SyncCard.tsx:27-103](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/SyncCard.tsx#L27-L103)*

---
