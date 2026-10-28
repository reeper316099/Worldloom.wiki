<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/reeper316099/Worldloom/blob/main/README.md)
- [apps/desktop/src/desktop.ts](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/src/desktop.ts)
- [apps/desktop/src/preload.ts](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/src/preload.ts)
- [apps/web/src/screens/Home.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/Home.tsx)
- [apps/web/vite.config.ts](https://github.com/reeper316099/Worldloom/blob/main/apps/web/vite.config.ts)
- [scripts/adhoc-sign.cjs](https://github.com/reeper316099/Worldloom/blob/main/scripts/adhoc-sign.cjs)
- [scripts/build-desktop.mjs](https://github.com/reeper316099/Worldloom/blob/main/scripts/build-desktop.mjs)

</details>



## Purpose and Scope

This page covers the architecture and implementation of the Worldloom desktop shell and its supporting build/packaging scripts. It details the Electron main process lifecycle (`apps/desktop/src/desktop.ts`), the context-isolated preload bridge (`apps/desktop/src/preload.ts`), security sandboxing and network isolation policies, the esbuild/Vite build pipeline (`scripts/build-desktop.mjs`), macOS ad-hoc signing (`scripts/adhoc-sign.cjs`), and the web bundle configuration (`apps/web/vite.config.ts`).

---

## Main Process and Server Lifecycle

The Electron main process initializes the application environment, manages user data directories, starts the embedded Fastify backend server, controls native menu structures, and handles application window persistence.

```mermaid
graph TD
  A["app.whenReady()"] --> B["startServer() from @worldloom/server"]
  B --> C["createWindow() BrowserWindow"]
  C --> D["hardenSession() & buildMenu()"]
  D --> E["ipcMain.on('wl:config')"]
  
  style A fill:none,stroke:#000,stroke-width:1px
  style B fill:none,stroke:#000,stroke-width:1px
  style C fill:none,stroke:#000,stroke-width:1px
  style D fill:none,stroke:#000,stroke-width:1px
  style E fill:none,stroke:#000,stroke-width:1px
```
*Figure 1: Main process boot sequence and IPC wiring.*

* **Data Directory Resolution**: The app name is set via `app.setName(APP_NAME)` [apps/desktop/src/desktop.ts:8-9](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/src/desktop.ts#L8-L9). The storage root defaults to `userData`, with support for overrides via the `WORLDLOOM_DATA_DIR` environment variable or a local `meta.json` configuration file [apps/desktop/src/desktop.ts:10-12](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/src/desktop.ts#L10-L12).
* **Server Boot**: Upon application readiness, `startServer` initializes the Fastify backend, binding it to a local port and generating a cryptographically secure authentication token [apps/desktop/src/desktop.ts:94-98](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/src/desktop.ts#L94-L98). Static assets (the web UI build) and starter worlds are passed directly to the server bootstrap routine [apps/desktop/src/desktop.ts:96](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/src/desktop.ts#L96).
* **Window State Persistence**: Window bounds (position and dimensions) are read from and written to `window-state.json` via `loadState()` and `saveState()`, including safety checks to ensure restored windows land on currently active displays [apps/desktop/src/desktop.ts:19-31](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/src/desktop.ts#L19-L31).
* **Application Menu**: Custom menus are built dynamically using `Menu.buildFromTemplate()`, mapping keyboard accelerators (like `CmdOrCtrl+Shift+H` for home and `CmdOrCtrl+K` for the command palette) to renderer IPC signals [apps/desktop/src/desktop.ts:34-56](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/src/desktop.ts#L34-L56).

Sources:
- `apps/desktop/src/desktop.ts` [apps/desktop/src/desktop.ts:1-120](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/src/desktop.ts#L1-L120)

---

## Preload and IPC Security Bridge

Worldloom strictly isolates the renderer web application from Node.js privileges, enforcing context isolation and sandboxing. Communication between the React UI and the main process occurs through a secure context bridge.

```mermaid
graph TD
  Renderer["Renderer Web UI (apps/web)"] -->|window.worldloom| Preload["apps/desktop/src/preload.ts"]
  Preload -->|ipcRenderer.sendSync / invoke| Main["apps/desktop/src/desktop.ts"]
  Main -->|trusted() validation| API["Local Fastify API / OS Dialogs"]

  style Renderer fill:none,stroke:#000,stroke-width:1px
  style Preload fill:none,stroke:#000,stroke-width:1px
  style Main fill:none,stroke:#000,stroke-width:1px
  style API fill:none,stroke:#000,stroke-width:1px
```
*Figure 2: Security boundary and IPC bridge architecture.*

* **Exposed APIs**: The preload script (`apps/desktop/src/preload.ts`) requests runtime configuration via a synchronous IPC call (`wl:config`) and exposes two namespaces to the renderer window: `window.worldloom` (containing the local API base URL and authentication token) and `window.worldloomDesktop` (containing folder picker and data directory management functions) [apps/desktop/src/preload.ts:4-11](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/src/preload.ts#L4-L11).
* **Origin Validation (`trusted`)**: Main process IPC event handlers validate incoming requests using the `trusted()` helper function, ensuring that messages originate exclusively from the primary window's trusted web contents and local origin [apps/desktop/src/desktop.ts:85-88](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/src/desktop.ts#L85-L88).
* **Native Dialogs**: Exposed desktop methods invoke native operating system file dialogs (`dialog.showOpenDialog`) to select custom data directories or shared folders securely [apps/desktop/src/desktop.ts:102-116](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/src/desktop.ts#L102-L116).

Sources:
- `apps/desktop/src/desktop.ts` [apps/desktop/src/desktop.ts:84-116](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/src/desktop.ts#L84-L116)
- `apps/desktop/src/preload.ts` [apps/desktop/src/preload.ts:1-11](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/src/preload.ts#L1-L11)

---

## Session Hardening and Network Isolation

To fulfill Worldloom’s strict local-first privacy guarantees, the Electron session layer implements aggressive restrictions on permissions and external network activity.

* **Permission Blocking**: `session.defaultSession` overrides permission request and check handlers to automatically deny all permission prompts (`setPermissionRequestHandler` and `setPermissionCheckHandler` return `false`) [apps/desktop/src/desktop.ts:58-61](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/src/desktop.ts#L58-L61).
* **Zero Network Calls Policy**: The session registers a `webRequest.onBeforeRequest` listener targeting all external protocol schemas (`http`, `https`, `ws`, `wss`, `ftp`). Any request whose origin does not match the local Fastify server origin is unconditionally cancelled [apps/desktop/src/desktop.ts:62-65](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/src/desktop.ts#L62-L65).
* **Navigation and Window Open Restrictions**: `webContents.setWindowOpenHandler` denies all attempts to open external popup windows (`{ action: 'deny' }`), and `will-navigate` event handlers prevent navigation outside the local origin [apps/desktop/src/desktop.ts:78-79](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/src/desktop.ts#L78-L79).

Sources:
- `apps/desktop/src/desktop.ts` [apps/desktop/src/desktop.ts:58-82](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/src/desktop.ts#L58-L82)

---

## Build Scripts and Packaging Pipeline

The compilation and bundling process is orchestrated via `scripts/build-desktop.mjs`, which aggregates the web UI, main process, preload script, and starter worlds into a cohesive distribution package (`apps/desktop/dist`).

```mermaid
graph TD
  Start["scripts/build-desktop.mjs"] --> Vite["npx vite build (apps/web)"]
  Start --> EsbuildMain["esbuild (desktop.ts -> desktop.cjs)"]
  Start --> EsbuildPreload["esbuild (preload.ts -> preload.cjs)"]
  Start --> Starters["Copy starter-worlds/"]
  Vite --> Dist["apps/desktop/dist/"]
  EsbuildMain --> Dist
  EsbuildPreload --> Dist
  Starters --> Dist

  style Start fill:none,stroke:#000,stroke-width:1px
  style Vite fill:none,stroke:#000,stroke-width:1px
  style EsbuildMain fill:none,stroke:#000,stroke-width:1px
  style EsbuildPreload fill:none,stroke:#000,stroke-width:1px
  style Starters fill:none,stroke:#000,stroke-width:1px
  style Dist fill:none,stroke:#000,stroke-width:1px
```
*Figure 3: Desktop packaging pipeline execution flow.*

* **Web UI Compilation**: The Vite CLI builds the React frontend located in `apps/web`, outputting static bundles to `apps/web/dist`, which are then copied into `apps/desktop/dist/renderer` [scripts/build-desktop.mjs:14-15](https://github.com/reeper316099/Worldloom/blob/main/scripts/build-desktop.mjs#L14-L15).
* **Main and Preload Bundling**: `esbuild` compiles `apps/desktop/src/desktop.ts` into a CommonJS bundle (`desktop.cjs`) with `electron` marked as external, configuring proper `import.meta.url` shims [scripts/build-desktop.mjs:17-21](https://github.com/reeper316099/Worldloom/blob/main/scripts/build-desktop.mjs#L17-L21). It similarly builds `apps/desktop/src/preload.ts` into `preload.cjs` [scripts/build-desktop.mjs:22](https://github.com/reeper316099/Worldloom/blob/main/scripts/build-desktop.mjs#L22).
* **Starter Content Inclusion**: Bundled starter worlds (`the-ashen-ascent` and `gloamreach-campaign`) are verified and copied directly into the distribution output directory [scripts/build-desktop.mjs:24-28](https://github.com/reeper316099/Worldloom/blob/main/scripts/build-desktop.mjs#L24-L28).
* **macOS Ad-Hoc Signing**: For macOS builds lacking a formal Apple Developer signing certificate (`CSC_LINK` or `CSC_NAME`), `scripts/adhoc-sign.cjs` runs as an `electron-builder` `afterPack` hook, applying an ad-hoc signature via `codesign --force --deep --sign -` to prevent macOS Gatekeeper from marking the binary as damaged [scripts/adhoc-sign.cjs:1-13](https://github.com/reeper316099/Worldloom/blob/main/scripts/adhoc-sign.cjs#L1-L13).

Sources:
- `scripts/build-desktop.mjs` [scripts/build-desktop.mjs:1-29](https://github.com/reeper316099/Worldloom/blob/main/scripts/build-desktop.mjs#L1-L29)
- `scripts/adhoc-sign.cjs` [scripts/adhoc-sign.cjs:1-13](https://github.com/reeper316099/Worldloom/blob/main/scripts/adhoc-sign.cjs#L1-L13)

---

## Web Bundle Configuration (`vite.config.ts`)

The Vite configuration in `apps/web/vite.config.ts` manages development tooling, local server proxies, and Content Security Policy injection for the React frontend.

* **Development CSP Plugin**: A custom Vite plugin (`devCsp`) injects a development-oriented Content Security Policy meta tag during `serve` mode to support Hot Module Replacement (HMR) and inline scripts [apps/web/vite.config.ts:5-9](https://github.com/reeper316099/Worldloom/blob/main/apps/web/vite.config.ts#L5-L9). Production builds rely on strict CSP headers served directly by the backend Fastify server.
* **API Proxying**: The development server development config proxies all requests starting with `/api` and `/healthz` directly to the local Fastify backend running at `http://127.0.0.1:4777` [apps/web/vite.config.ts:14](https://github.com/reeper316099/Worldloom/blob/main/apps/web/vite.config.ts#L14).

Sources:
- `apps/web/vite.config.ts` [apps/web/vite.config.ts:1-15](https://github.com/reeper316099/Worldloom/blob/main/apps/web/vite.config.ts#L1-L15)
