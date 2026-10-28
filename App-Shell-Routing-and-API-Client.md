<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/index.html](https://github.com/reeper316099/Worldloom/blob/main/apps/web/index.html)
- [apps/web/src/App.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/App.tsx)
- [apps/web/src/api.ts](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/api.ts)
- [apps/web/src/components/CodeEditor.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/CodeEditor.tsx)
- [apps/web/src/components/LorekeeperLink.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/LorekeeperLink.tsx)
- [apps/web/src/components/ProgressPanel.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/ProgressPanel.tsx)
- [apps/web/src/components/RenameDialog.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/RenameDialog.tsx)
- [apps/web/src/components/SyncCard.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/SyncCard.tsx)
- [apps/web/src/components/UnlockDialog.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/UnlockDialog.tsx)
- [apps/web/src/hooks.ts](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/hooks.ts)
- [apps/web/src/main.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/main.tsx)
- [apps/web/src/store.ts](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/store.ts)
- [apps/web/src/styles.css](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/styles.css)

</details>



This page details the web frontend architecture (`apps/web`) of Worldloom. It covers application bootstrap (`main.tsx`), root component shell (`App.tsx`), state management (`store.ts`), routing logic (`router.ts`), data-fetching hooks (`hooks.ts`), the HTTP/API client (`api.ts`), and styling/theming (`styles.css`).

---

## 1. Application Bootstrap and Shell

The entry point of the React application is `main.tsx`, which initializes a TanStack `QueryClient` instance configured with aggressive caching, automated retries for idempotent requests, and reconnection listeners [apps/web/src/main.tsx:1-13](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/main.tsx#L1-L13). It mounts the `<App />` component inside a `QueryClientProvider` [apps/web/src/main.tsx:9-13](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/main.tsx#L9-L13).

The root shell component (`App`) coordinates theme injection, global keyboard shortcuts, native desktop menu bindings, error boundary protection, and route-based screen rendering [apps/web/src/App.tsx:110-140](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/App.tsx#L110-L140). To prevent rendering failures from crashing the entire application, screen components are wrapped in the `Boundary` React error boundary class [apps/web/src/App.tsx:100-108](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/App.tsx#L100-L108).

```mermaid
graph TD
    EntryPoint["main.tsx"] --> QueryProvider["QueryClientProvider"]
    QueryProvider --> RootApp["App.tsx: App()"]
    RootApp --> ThemeHook["useTheme() & useWorldTheme()"]
    RootApp --> HotkeyHook["useHotkeys()"]
    RootApp --> EventHook["useLiveEvents()"]
    RootApp --> ErrorBoundary["Boundary class"]
    ErrorBoundary --> ScreenRenderer["Route Screen Switch"]

    sub-graph-sources
    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*Sources: [apps/web/src/main.tsx:1-13](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/main.tsx#L1-L13), [apps/web/src/App.tsx:29-140](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/App.tsx#L29-L140)*

---

## 2. Global State Management (`store.ts`)

Global UI state is managed via Zustand in `store.ts` [apps/web/src/store.ts:1-28](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/store.ts#L1-L28). The `useApp` store centralizes user preferences and modal visibility states, persisting key settings to `localStorage`.

State properties include:
*   `theme`: Theme preference (`'dark' | 'light' | 'system'`) [apps/web/src/store.ts:3](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/store.ts#L3).
*   `density`: UI layout density (`'comfortable' | 'compact'`) [apps/web/src/store.ts:9](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/store.ts#L9).
*   `mode`: Spoiler visibility mode (`'author' | 'reader'`) [apps/web/src/store.ts:9](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/store.ts#L9).
*   `continuity`: Active continuity scope filter [apps/web/src/store.ts:9](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/store.ts#L9).
*   `palette`: Command palette or quick-open selector state (`null | 'command' | 'open'`) [apps/web/src/store.ts:10](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/store.ts#L10).
*   `toasts`: Active notification queue with optional actions [apps/web/src/store.ts:7](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/store.ts#L7).

```mermaid
graph TD
    ZustandStore["useApp store.ts"] --> ThemeState["theme preference"]
    ZustandStore --> DensityState["density setting"]
    ZustandStore --> ModeState["author/reader mode"]
    ZustandStore --> PaletteState["palette modal state"]
    ZustandStore --> ToastQueue["toasts notifications"]

    sub-graph-sources
    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*Sources: [apps/web/src/store.ts:1-28](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/store.ts#L1-L28)*

---

## 3. API Client Architecture (`api.ts`)

The API wrapper (`api.ts`) acts as the communication layer between the React application and the Fastify backend server. Configuration is read from `window.worldloom`, falling back to default values for standalone development [apps/web/src/api.ts:1-3](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/api.ts#L1-L3).

The core request engine `req<T>` handles token injection via Bearer authentication, JSON serialization, automatic retries for idempotent methods (`GET`, `PUT`, `DELETE`) on network or server errors, and error parsing [apps/web/src/api.ts:12-45](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/api.ts#L12-L45). When a 423 Locked response is received, it triggers a custom `wl-locked` event to prompt the user for a passphrase unlock [apps/web/src/api.ts:38-42](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/api.ts#L38-L42).

```mermaid
graph TD
    ClientCall["api.get / api.post / api.put"] --> ReqWrapper["req() in api.ts"]
    ReqWrapper --> FetchAPI["fetch() with Authorization Bearer"]
    FetchAPI --> CheckStatus{"Status Check"}
    CheckStatus -->|Error 5xx / Network| RetryLogic["Retry with exponential backoff"]
    CheckStatus -->|Error 423 Locked| LockEvent["Dispatch wl-locked event"]
    CheckStatus -->|Success| ParseJSON["Parse JSON payload or throw ApiErr"]

    sub-graph-sources
    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*Sources: [apps/web/src/api.ts:12-52](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/api.ts#L12-L52)*

---

## 4. Data Fetching Hooks (`hooks.ts`)

Data retrieval is organized into React Query hooks in `hooks.ts` [apps/web/src/hooks.ts:1-39](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/hooks.ts#L1-L39). These hooks wrap API client methods with typed query keys, ensuring automatic background refetching and cache invalidation.

Key hooks include:
*   `useWorlds()`: Fetches world summaries [apps/web/src/hooks.ts:6](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/hooks.ts#L6).
*   `useWorld(w)`: Fetches specific world configuration details [apps/web/src/hooks.ts:7](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/hooks.ts#L7).
*   `useTypes(w)`: Retrieves custom entity type definitions [apps/web/src/hooks.ts:8](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/hooks.ts#L8).
*   `useList(w, params)`: Queries paginated page listings respecting current spoiler modes [apps/web/src/hooks.ts:16-19](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/hooks.ts#L16-L19).
*   `useLiveEvents()`: Subscribes to Server-Sent Events (`/api/v1/events`) to invalidate query caches when files change on disk [apps/web/src/hooks.ts:28-39](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/hooks.ts#L28-L39).

```mermaid
graph TD
    ReactComponent["React Screen Component"] --> QueryHook["useWorld / useList / useSearch"]
    QueryHook --> TanStackQuery["TanStack Query Cache"]
    TanStackQuery --> ApiClient["api.get() in api.ts"]
    SSEvents["useLiveEvents() EventSource"] --> InvalidateCache["qc.invalidateQueries()"]
    InvalidateCache --> TanStackQuery

    sub-graph-sources
    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*Sources: [apps/web/src/hooks.ts:1-39](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/hooks.ts#L1-L39)*

---

## 5. Theming and Design System (`styles.css`)

The application layout and design tokens are defined in `styles.css` using CSS custom properties [apps/web/src/styles.css:1-43](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/styles.css#L1-L43). The stylesheet supports dark and light themes via `[data-theme='dark']` and `[data-theme='light']` selectors, density scaling via `[data-density='compact']`, and reading font configurations (`[data-read='serif']`) [apps/web/src/styles.css:1-27](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/styles.css#L1-L27).

Per-world custom accents and reading fonts are injected dynamically into the document root via `useWorldTheme`, updating `--primary` and dataset attributes at runtime [apps/web/src/App.tsx:43-55](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/App.tsx#L43-L55).

```mermaid
graph TD
    RootStyles["styles.css :root variables"] --> ThemeSelectors["data-theme='dark' / 'light'"]
    ThemeSelectors --> ColorTokens["--bg, --surface, --primary, --text"]
    RootStyles --> DensitySelectors["data-density='compact'"]
    RootStyles --> FontSelectors["data-read='serif'"]
    DynamicInjection["useWorldTheme()"] --> RootStyles

    sub-graph-sources
    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*Sources: [apps/web/src/App.tsx:43-55](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/App.tsx#L43-L55), [apps/web/src/styles.css:1-30]*
