# Go Port: Migration History and Phases

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/go-port/PLAN.md](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/PLAN.md)
- [docs/go-port/data/ts-baseline-1.json](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/data/ts-baseline-1.json)
- [docs/go-port/phase-0-baseline.md](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-0-baseline.md)
- [docs/go-port/phase-1-core.md](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-1-core.md)
- [docs/go-port/phase-2-wikisyntax.md](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-2-wikisyntax.md)
- [docs/go-port/phase-3-server.md](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-3-server.md)
- [docs/go-port/phase-5-folders.md](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-5-folders.md)
- [docs/go-port/phase-6-final.md](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-6-final.md)

</details>



## Purpose and Scope
This page details the architectural migration of Worldloom from an Electron and TypeScript stack to a native Go backend paired with a Wails v2 webview shell ([go/desktop/main.go](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/main.go)). It outlines the incremental phase strategy ([docs/go-port/PLAN.md](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/PLAN.md)), the compatibility and parity verification harness ([go/cmd/wlparity](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/wlparity)), and comparative benchmark telemetry collected across the transition.

Sources: [docs/go-port/PLAN.md:1-13](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/PLAN.md#L1-L13), [docs/go-port/phase-6-final.md:1-35](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-6-final.md#L1-L35)

---

## 1. Motivations for Migration
The initial TypeScript architecture relied on Node.js running inside an Electron main process (`packages/server`), bundled with a rich ecosystem of unified/remark packages (`packages/wikisyntax`), heavy schema validations (`packages/shared`), and an atom-based filesystem layer (`packages/jsonstore`). 

The primary drivers for replacing TypeScript/Electron with Go/Wails included:
- **Binary Size and Distribution:** Electron introduced a ~240 MB framework footprint ([docs/go-port/phase-0-baseline.md:33-43](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-0-baseline.md#L33-L43)), resulting in a 249 MB unpacked desktop app ([docs/go-port/phase-6-final.md:62-72](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-6-final.md#L62-L72)). The Go/Wails port compiles into a single stripped binary of roughly 11 MB ([docs/go-port/phase-6-final.md:69](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-6-final.md#L69)).
- **Memory Footprint:** Node.js idle memory hovered around 121 MB, scaling to 321 MB under load ([docs/go-port/phase-0-baseline.md:19-20](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-0-baseline.md#L19-L20)), whereas the Go server idles at 17 MB and scales to 175 MB under a 5,000-page benchmark world ([docs/go-port/phase-3-server.md:85-86](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-3-server.md#L85-L86)).
- **Rendering Speed:** Markdown processing and search index redaction shifted from JavaScript parser trees (unified/remark) to Go's `goldmark` and `bluemonday` pipelines, yielding multi-fold throughput increases ([docs/go-port/phase-2-wikisyntax.md:31-41](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-2-wikisyntax.md#L31-L41)).

Sources: [docs/go-port/PLAN.md:5-13](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/PLAN.md#L5-L13), [docs/go-port/phase-0-baseline.md:33-43](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-0-baseline.md#L33-L43), [docs/go-port/phase-2-wikisyntax.md:31-51](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-2-wikisyntax.md#L31-L51), [docs/go-port/phase-3-server.md:72-87](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-3-server.md#L72-L87), [docs/go-port/phase-6-final.md:61-72](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-6-final.md#L61-L72)

---

## 2. Phase-by-Phase Migration Strategy
The port was broken down into seven sequential phases, beginning with the baseline establishment and ending with the complete removal of TypeScript server packages ([docs/go-port/PLAN.md:14-23](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/PLAN.md#L14-L23)).

```mermaid
graph TD
    subgraph "Natural Language Space"
        P0["Phase 0: Baseline & wlbench"]
        P1["Phase 1: Shared Core & JSON Store"]
        P2["Phase 2: Wiki Syntax Engine"]
        P3["Phase 3: Server & API Layer"]
        P4["Phase 4: Wails Shell & Block Editor"]
        P5["Phase 5: Virtual Folders"]
        P6["Phase 6: Packaging & TS Removal"]
    end

    subgraph "Code Entity Space"
        P0 -->|"go/bench/wlbench"| P1
        P1 -->|"go/internal/shared & go/internal/jsonstore"| P2
        P2 -->|"go/internal/wikisyntax"| P3
        P3 -->|"go/internal/server & go/cmd/worldloom-server"| P4
        P4 -->|"go/desktop/main.go & apps/web/src/blockeditor"| P5
        P5 -->|"go/internal/server/folders.go"| P6
        P6 -->|"ci.yml & release.yml"| Done["Go-Only Repository"]
    end

    style P0 fill:none,stroke:#000,stroke-width:1px
    style P1 fill:none,stroke:#000,stroke-width:1px
    style P2 fill:none,stroke:#000,stroke-width:1px
    style P3 fill:none,stroke:#000,stroke-width:1px
    style P4 fill:none,stroke:#000,stroke-width:1px
    style P5 fill:none,stroke:#000,stroke-width:1px
    style P6 fill:none,stroke:#000,stroke-width:1px
    style Done fill:none,stroke:#000,stroke-width:1px
```
Sources: [docs/go-port/PLAN.md:14-23](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/PLAN.md#L14-L23), [docs/go-port/phase-6-final.md:1-28](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-6-final.md#L1-L28)

### Phase Breakdown Details
- **Phase 0 ([docs/go-port/phase-0-baseline.md:1-12](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-0-baseline.md#L1-L12)):** Established `wlbench` to drive both implementations over HTTP with a synthetic workload of 5,000 pages and 20,000 relation edges.
- **Phase 1 ([docs/go-port/phase-1-core.md:1-7](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-1-core.md#L1-L7)):** Ported [go/internal/shared](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared) (schemas, slugification, spoiler evaluation, field coercion) and [go/internal/jsonstore](https://github.com/reeper316099/Worldloom/blob/main/go/internal/jsonstore) (atomic writes via tmp-fsync-rename, AES-256-GCM codec, rolling backups, and instance locking).
- **Phase 2 ([docs/go-port/phase-2-wikisyntax.md:1-13](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-2-wikisyntax.md#L1-L13)):** Implemented [go/internal/wikisyntax](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax) using `goldmark` and `bluemonday` for wiki links, directives (`:::spoiler`, `:::continuity`, `:::dm`, `:::callout`), claims, citations, and fast search redaction line-scanning.
- **Phase 3 ([docs/go-port/phase-3-server.md:1-15](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-3-server.md#L1-L15)):** Delivered [go/internal/server](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server) and [go/cmd/worldloom-server](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/worldloom-server), porting all `/api/v1` routes, search indexes, visual computation engines, backup/transfer utilities, and encryption.
- **Phase 4 ([go/desktop/main.go](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/main.go) & [docs/go-port/PLAN.md:21](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/PLAN.md#L21)):** Built the Wails v2 desktop shell with native bindings, token-authenticated in-process asset handlers, a Node-free esbuild UI build pipeline ([go/cmd/webbuild](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild)), and the AppFlowy-style TipTap block editor ([apps/web/src/blockeditor](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor)).
- **Phase 5 ([docs/go-port/phase-5-folders.md:1-20](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-5-folders.md#L1-L20)):** Introduced virtual nested folders for worlds via [go/internal/server/folders.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders.go) and `config/folders.json`, maintaining flat on-disk storage compatibility.
- **Phase 6 ([docs/go-port/phase-6-final.md:1-28](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-6-final.md#L1-L28)):** Cleaned up CI/CD workflows (`ci.yml`, `release.yml`), verified Playwright end-to-end suites against headless WebKit/Chromium, and purged all TypeScript server code and Electron bindings.

Sources: [docs/go-port/PLAN.md:14-23](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/PLAN.md#L14-L23), [docs/go-port/phase-0-baseline.md:1-12](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-0-baseline.md#L1-L12), [docs/go-port/phase-1-core.md:1-7](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-1-core.md#L1-L7), [docs/go-port/phase-2-wikisyntax.md:1-13](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-2-wikisyntax.md#L1-L13), [docs/go-port/phase-3-server.md:1-15](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-3-server.md#L1-L15), [docs/go-port/phase-5-folders.md:1-20](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-5-folders.md#L1-L20), [docs/go-port/phase-6-final.md:1-28](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-6-final.md#L1-L28)

---

## 3. Parity Strategy and Verification Harness
To ensure zero regression in data processing or API contracts during the transition, Worldloom employed an automated differential testing utility: [go/cmd/wlparity](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/wlparity) ([docs/go-port/phase-3-server.md:20-29](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-3-server.md#L20-L29)).

```mermaid
graph TD
    subgraph "Natural Language Space"
        TS["TypeScript Server (packages/server)"]
        GoServer["Go Server (go/internal/server)"]
        Parity["Parity Harness (go/cmd/wlparity)"]
        Leak["Leak Testing Suite (leaks_test.go)"]
    end

    subgraph "Code Entity Space"
        TS -->|"1,756 HTTP Requests"| Parity
        GoServer -->|"1,756 HTTP Requests"| Parity
        Parity -->|"Response Diffing & Normalization"| Assert["Exact Parity Match"]
        Leak -->|"Walk GET routes with testdata/leak-fixture.json"| Verify["Zero Spoiler Leakage"]
    end

    style TS fill:none,stroke:#000,stroke-width:1px
    style GoServer fill:none,stroke:#000,stroke-width:1px
    style Parity fill:none,stroke:#000,stroke-width:1px
    style Leak fill:none,stroke:#000,stroke-width:1px
    style Assert fill:none,stroke:#000,stroke-width:1px
    style Verify fill:none,stroke:#000,stroke-width:1px
```
Sources: [docs/go-port/phase-3-server.md:20-46](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-3-server.md#L20-L46)

### Parity Mechanics
- **Request Matrix:** `wlparity` executed 1,756 identical requests against both servers running on identical starter worlds ([docs/go-port/phase-3-server.md:20-26](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-3-server.md#L20-L26)).
- **Normalization:** Volatile elements (timestamps, transaction IDs, random page IDs) were normalized, and HTML structures were parsed and compared ignoring whitespace and formatting nuances ([docs/go-port/phase-3-server.md:27](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-3-server.md#L27)).
- **Spoiler Leak Checks:** `leaks_test.go` walks every registered `GET` route under reader viewer context using secrets defined in `testdata/leak-fixture.json` to guarantee zero gated text escapes into reader-mode payloads ([docs/go-port/phase-3-server.md:46](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-3-server.md#L46)).

Sources: [docs/go-port/phase-3-server.md:20-46](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-3-server.md#L20-L46)

---

## 4. Recorded Benchmark Data and Resource Footprint
Performance comparisons between the TypeScript baseline ([docs/go-port/data/ts-baseline-1.json](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/data/ts-baseline-1.json)) and the final Go implementation were measured using `wlbench` on an Apple Silicon Mac ([docs/go-port/phase-0-baseline.md:8-11](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-0-baseline.md#L8-L11), [docs/go-port/phase-6-final.md:36-72](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-6-final.md#L36-L72)).

### Speed Comparison Table
| Operation | TypeScript (Node) | Go / Wails | Performance Delta | Source |
| --- | ---: | ---: | ---: | --- |
| Server start (process launch → answering) | 1,097 ms | 217 ms | **5.0× faster** | [docs/go-port/phase-3-server.md:74](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-3-server.md#L74) |
| First reader search (build index) | 1,861 ms | 270 ms | **6.9× faster** | [docs/go-port/phase-3-server.md:76](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-3-server.md#L76) |
| Search, reader | 17.8 ms | 2.2 ms | **8.1× faster** | [docs/go-port/phase-3-server.md:78](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-3-server.md#L78) |
| Page view (render, infobox, links) | 6.85 ms | 0.15 ms | **47× faster** | [docs/go-port/phase-3-server.md:79](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-3-server.md#L79) |
| Backlinks resolution | 2.07 ms | 0.11 ms | **19× faster** | [docs/go-port/phase-3-server.md:81](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-3-server.md#L81) |
| Health report generation | 25.0 ms | 9.8 ms | **2.6× faster** | [docs/go-port/phase-3-server.md:83](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-3-server.md#L83) |
| Rich page render (wikisyntax engine) | 605 µs | 132 µs | **4.6× faster** | [docs/go-port/phase-2-wikisyntax.md:34](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-2-wikisyntax.md#L34) |
| Redact spoilers for search index | 291 µs | 2.7 µs | **106× faster** | [docs/go-port/phase-2-wikisyntax.md:36](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-2-wikisyntax.md#L36) |

Sources: [docs/go-port/phase-2-wikisyntax.md:32-38](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-2-wikisyntax.md#L32-L38), [docs/go-port/phase-3-server.md:72-87](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-3-server.md#L72-L87)

### Memory and Binary Footprint Table
| Metric | TypeScript / Electron | Go / Wails | Delta | Source |
| --- | ---: | ---: | ---: | --- |
| Unpacked Desktop App (macOS) | 249 MB | 15.3 MB | **16× smaller** | [docs/go-port/phase-6-final.md:64](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-6-final.md#L64) |
| Compressed Download (.zip) | 95 MB | 6.1 MB | **16× smaller** | [docs/go-port/phase-6-final.md:65](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-6-final.md#L65) |
| App Open Memory (Home Screen) | 344 MB | 207 MB | **1.7× less** | [docs/go-port/phase-6-final.md:66](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-6-final.md#L66) |
| Server Memory (Idle) | 121 MB | 17 MB | **7.3× less** | [docs/go-port/phase-3-server.md:85](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-3-server.md#L85) |
| Server Memory (5,000 pages loaded) | 321 MB | 175 MB | **1.8× less** | [docs/go-port/phase-3-server.md:86](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-3-server.md#L86) |

Sources: [docs/go-port/phase-3-server.md:85-86](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-3-server.md#L85-L86), [docs/go-port/phase-6-final.md:62-72](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-6-final.md#L62-L72)

---
