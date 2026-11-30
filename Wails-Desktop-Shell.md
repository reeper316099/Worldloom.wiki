# Wails Desktop Shell

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/go-port/phase-4-desktop.md](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-4-desktop.md)
- [go/desktop/build/darwin/Info.plist](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/build/darwin/Info.plist)
- [go/desktop/copy.go](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/copy.go)
- [go/desktop/main.go](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/main.go)
- [go/desktop/measure.sh](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/measure.sh)
- [go/desktop/smoke.sh](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/smoke.sh)
- [go/desktop/wails.json](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/wails.json)

</details>



## Purpose and Scope

This page covers the architecture and implementation of the Worldloom desktop application shell ([go/desktop/main.go](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/main.go)) built using Wails v2. It details the in-process asset handler replacing TCP loopbacks, the per-launch security token, native desktop bindings (`Desktop`), window state persistence, single-instance locking, embedded starter worlds, Wails configuration (`wails.json`), and automated testing/measurement via `smoke.sh` and `measure.sh`.

---

## Architecture and In-Process Asset Handler

Worldloom replaces its legacy Electron/Node stack with a native Wails v2 webview containing the Go server and React frontend in a single binary. 

```mermaid
graph TD
  A["main()"] -->|AcquireInstanceLock| B["server.NewWorldManager()"]
  B --> C["server.NewApp()"]
  C -->|Wails Asset Server| D["ui.FS() In-process Handler"]
  D --> E["WebView UI"]
  E -->|"window.go.main.Desktop.Config()"| F["Desktop Bindings"]

  style A fill:none,stroke:#000,stroke-width:1px
  style B fill:none,stroke:#000,stroke-width:1px
  style C fill:none,stroke:#000,stroke-width:1px
  style D fill:none,stroke:#000,stroke-width:1px
  style E fill:none,stroke:#000,stroke-width:1px
  style F fill:none,stroke:#000,stroke-width:1px
```
*Figure 1: Wails application bootstrap and in-process asset routing.*

* **No TCP Port**: Unlike traditional desktop wrappers that bind a local port (e.g., `127.0.0.1`), the webview communicates with `/api/v1` through Wails' in-process asset handler [go/desktop/main.go:1-3](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/main.go#L1-L3).
* **Per-Launch Token**: A cryptographic token is generated on startup via `rand.Read` and injected into the frontend via binding configuration, ensuring authorization for all API requests [go/desktop/main.go:81-84](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/main.go#L81-L84).

Sources:
- [go/desktop/main.go](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/main.go) [go/desktop/main.go:1-84](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/main.go#L1-L84)

---

## Desktop Bindings (`Desktop`)

The `Desktop` struct is exposed to the frontend webview as `window.go.main.Desktop`, handling native operating system interactions and runtime configurations [go/desktop/main.go:73-84](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/main.go#L73-L84).

```mermaid
graph TD
  UI["React Frontend UI"] -->|"Config()"| C["Desktop.Config()"]
  UI -->|"ChooseFolder()"| F["Desktop.ChooseFolder()"]
  UI -->|"ChooseDataDir()"| D["Desktop.ChooseDataDir()"]
  UI -->|"RevealDataDir()"| R["Desktop.RevealDataDir()"]
  UI -->|"SmokeDone()"| S["Desktop.SmokeDone()"]

  style UI fill:none,stroke:#000,stroke-width:1px
  style C fill:none,stroke:#000,stroke-width:1px
  style F fill:none,stroke:#000,stroke-width:1px
  style D fill:none,stroke:#000,stroke-width:1px
  style R fill:none,stroke:#000,stroke-width:1px
  style S fill:none,stroke:#000,stroke-width:1px
```
*Figure 2: Frontend-to-backend communication via Wails Desktop bindings.*

* `Config()`: Returns a map containing an empty `baseUrl`, the per-launch authentication `token`, and `"transport": "wails"` [go/desktop/main.go:81-84](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/main.go#L81-L84).
* `Smoke()` / `SmokeDone()`: Manages automated smoke-testing lifecycles when `WORLDLOOM_SMOKE_FILE` is set in the environment [go/desktop/main.go:88-100](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/main.go#L88-L100).
* `ChooseFolder()`: Prompts the user with a directory selection dialog via `wruntime.OpenDirectoryDialog` [go/desktop/main.go:102-104](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/main.go#L102-L104).
* `ChooseDataDir()`: Stores a newly selected data directory inside `meta.json` using atomic writes and triggers an application relaunch [go/desktop/main.go:107-122](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/main.go#L107-L122).
* `RevealDataDir()`: Opens the current data directory in the host OS file explorer (`open`, `explorer`, or `xdg-open`) [go/desktop/main.go:124-135](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/main.go#L124-L135).

Sources:
- [go/desktop/main.go](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/main.go) [go/desktop/main.go:73-135](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/main.go#L73-L135)

---

## Lifecycle, Window State, and Single Instance

The main application function (`main`) orchestrates startup verification, locks, and window geometry.

* **Single-Instance Lock**: `jsonstore.AcquireInstanceLock(dataDir)` prevents multiple concurrent processes from locking the same data directory [go/desktop/main.go:159-163](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/main.go#L159-L163).
* **Embedded Starter Worlds**: Starter worlds are embedded directly into the binary using `go:embed` (`starterFS`) and unpacked into `.starters` within the data directory during initialization [go/desktop/main.go:34-36](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/main.go#L34-L36).
* **Window State Persistence**: Window dimensions and position are loaded from and saved to `window-state.json`, defaulting to `1360x880` with size validation checks [go/desktop/main.go:52-71](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/main.go#L52-L71).

Sources:
- [go/desktop/main.go](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/main.go) [go/desktop/main.go:34-185](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/main.go#L34-L185)

---

## Build Assets and Configuration (`wails.json`)

The Wails project configuration ([go/desktop/wails.json](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/wails.json)) defines build properties, binary names, and frontend build command hooks.

* **Frontend Build Hook**: The `"frontend:build"` property executes `go run ./cmd/webbuild && go run ./cmd/syncstarters` to compile the web assets without requiring Node.js on the execution path [go/desktop/wails.json:7](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/wails.json#L7).
* **Output Configuration**: Specifies the output binary name as `Worldloom` and configures target metadata including product version and copyright notices [go/desktop/wails.json:4-17](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/wails.json#L4-L17).

Sources:
- [go/desktop/wails.json](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/wails.json) [go/desktop/wails.json:1-18](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/wails.json#L1-L18)

---

## Testing and Metrics (`smoke.sh` and `measure.sh`)

Automated validation scripts execute the desktop application in headless or instrumented modes to verify integrity and resource consumption.

* **Smoke Testing (`smoke.sh`)**: Launches the compiled application bundle with `WORLDLOOM_SMOKE_FILE` set on a temporary directory. The webview initializes, contacts the API through the in-process handler, writes a verification report, and terminates without displaying a window [go/desktop/smoke.sh:1-17](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/smoke.sh#L1-L17).
* **Performance Measurement (`measure.sh`)**: Executes repeated hidden runs to measure time-to-first-API-response, application process RSS memory, and WebKit content process RSS memory [go/desktop/measure.sh:1-29](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/measure.sh#L1-L29).

Sources:
- [go/desktop/smoke.sh](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/smoke.sh) [go/desktop/smoke.sh:1-17](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/smoke.sh#L1-L17)
- [go/desktop/measure.sh](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/measure.sh) [go/desktop/measure.sh:1-29](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/measure.sh#L1-L29)

---
