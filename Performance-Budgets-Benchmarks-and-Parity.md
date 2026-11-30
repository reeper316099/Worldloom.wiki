# Performance Budgets, Benchmarks and Parity

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/go-port/data/go-server-1.json](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/data/go-server-1.json)
- [docs/go-port/data/go-server-2.json](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/data/go-server-2.json)
- [docs/go-port/data/ts-baseline-2.json](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/data/ts-baseline-2.json)
- [go/bench/run-phase3.sh](https://github.com/reeper316099/Worldloom/blob/main/go/bench/run-phase3.sh)
- [go/cmd/wlbench/main.go](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/wlbench/main.go)
- [go/cmd/wlparity/main.go](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/wlparity/main.go)
- [go/internal/server/perf_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/perf_test.go)

</details>



## Purpose and Scope

This page documents the performance thresholds, benchmarking harness, and optimization targets for Worldloom when managing large-scale fictional lore worlds and TTRPG campaigns, specifically focusing on the Go backend implementation ([go/internal/server](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server), [go/cmd/wlbench](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/wlbench), [go/cmd/wlparity](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/wlparity), and recorded data under [docs/go-port/data](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/data)). The performance suite targets a baseline scale of **5,000 pages** and **20,000+ relational edges**, verifying that core operations—such as world startup, full-text search, graph building, page rendering, and data mutation—remain fast and responsive.

All performance assertions are executed via automated tests in [go/internal/server/perf_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/perf_test.go), accommodating environment variances through CI scale multipliers.

Sources: [go/internal/server/perf_test.go:1-40](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/perf_test.go#L1-L40), [docs/go-port/data/go-server-2.json:1-12](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/data/go-server-2.json#L1-L12)

---

## Test Harness and Scale Parameters

The performance test suite ([go/internal/server/perf_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/perf_test.go)) provisions a temporary world directory on disk containing 5,000 generated markdown files (`.md`), a `world.json` manifest, entity-types configuration, and relational linkages [go/internal/server/perf_test.go:113-140](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/perf_test.go#L113-L140).

To account for runner hardware variance, a scale factor `k` is applied to all budget thresholds:

```go
k := time.Duration(1)
if os.Getenv("CI") != "" {
    k = 3 // shared CI runners are slower and noisier
}
```
*Local development environments enforce strict thresholds (`k = 1`), whereas shared CI runners permit a 3x multiplier (`k = 3`) to prevent flaky failures due to CPU throttling and noisy virtualization [go/internal/server/perf_test.go:30-37](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/perf_test.go#L30-L37).*

### Summary of Core Budgets

| Operation | Target Budget (Local) | Target Budget (CI, k=3) | Code Symbol / Reference |
| :--- | :--- | :--- | :--- |
| **Startup / Load** | `< 3,000 ms` | `< 9,000 ms` | `OpenRepo()` [go/internal/server/perf_test.go:42-51](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/perf_test.go#L42-L51) |
| **Search (Median)** | `< 50 ms` | `< 150 ms` | `repo.SearchPages()` [go/internal/server/perf_test.go:54-67](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/perf_test.go#L54-L67) |
| **Search (Max)** | `< 120 ms` | `< 360 ms` | `repo.SearchPages()` [go/internal/server/perf_test.go:54-67](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/perf_test.go#L54-L67) |
| **Page Open / View** | `< 150 ms` | `< 450 ms` | `repo.View()` [go/internal/server/perf_test.go:68-79](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/perf_test.go#L68-L79) |
| **Graph Build** | `< 1,500 ms` | `< 4,500 ms` | `repo.Graph()` [go/internal/server/perf_test.go:80-91](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/perf_test.go#L80-L91) |
| **Entity Patch / Save** | `< 300 ms` | `< 900 ms` | `repo.Patch()` [go/internal/server/perf_test.go:92-104](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/perf_test.go#L92-L104) |

Sources: [go/internal/server/perf_test.go:30-105](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/perf_test.go#L30-L105)

---

## Synthetic Workload Measurement: `cmd/wlbench`

The `cmd/wlbench` utility ([go/cmd/wlbench/main.go](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/wlbench/main.go)) drives a Worldloom server instance (either legacy TypeScript or the Go port) over HTTP using a standardized synthetic workload generator (`generate()`) [go/cmd/wlbench/main.go:1-57](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/wlbench/main.go#L1-L57). It tracks startup times, RSS memory consumption (including child process trees via `rssMB()`), and HTTP latency percentiles for queries, page views, and graph generation [go/cmd/wlbench/main.go:105-181](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/wlbench/main.go#L105-L181).

Recorded benchmark data comparing the implementations is preserved under [docs/go-port/data](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/data) (e.g., [docs/go-port/data/go-server-2.json](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/data/go-server-2.json) and [docs/go-port/data/ts-baseline-2.json](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/data/ts-baseline-2.json)) [docs/go-port/data/go-server-2.json:1-68](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/data/go-server-2.json#L1-L68), [docs/go-port/data/ts-baseline-2.json:1-68](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/data/ts-baseline-2.json#L1-L68).

```mermaid
graph TD
  A["go run ./cmd/wlbench"] --> B["generate(dataDir, N=5000)"]
  B --> C["Start Server Instance"]
  C --> D["Measure RSS Idle & Loaded (rssMB)"]
  C --> E["Execute HTTP Workload Loop"]
  E --> F["search (author) & search (reader)"]
  E --> G["page view & list pages"]
  E --> H["graph (all) & health report"]
  F --> I["Write JSON Report (-out)"]
  G --> I
  H --> I

  subgraph "Code Entity Space"
    A
    B
    C
    D
    E
  end

  classDef default stroke:#333,fill:#fff;
```
*Figure 1: `cmd/wlbench` measurement and data flow pipeline.*

Sources: [go/cmd/wlbench/main.go:1-197](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/wlbench/main.go#L1-L197), [docs/go-port/data/go-server-2.json:1-68](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/data/go-server-2.json#L1-L68)

---

## Response Diffing and Parity: `cmd/wlparity`

To verify absolute fidelity between the TypeScript and Go backend implementations, `cmd/wlparity` ([go/cmd/wlparity/main.go](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/wlparity/main.go)) spins up both servers side-by-side on identical starter world copies. It exercises every read endpoint across viewer modes and scripts an edit session [go/cmd/wlparity/main.go:1-60](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/wlparity/main.go#L1-L60). 

Responses are normalized (stripping timestamps, random IDs, and handling float precision tolerances) via `normalizer` before recursive structural comparison (`firstDiff`) to classify discrepancies into equality, order differences, status code mismatches, or content diffs [go/cmd/wlparity/main.go:115-269](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/wlparity/main.go#L115-L269).

```mermaid
graph TD
  A["cmd/wlparity main()"] --> B["copyTree(starterWorlds)"]
  B --> C["start(ts-server)"]
  B --> D["start(worldloom-server)"]
  C --> E["HTTP GET /api/v1/..."]
  D --> E
  E --> F["normalizer.walk(respBody)"]
  F --> G["firstDiff(tsResp, goResp)"]
  G --> H["Report Diff / Save JSON"]

  subgraph "Code Entity Space"
    A
    B
    C
    D
    F
    G
  end

  classDef default stroke:#333,fill:#fff;
```
*Figure 2: `cmd/wlparity` side-by-side comparison pipeline.*

Sources: [go/cmd/wlparity/main.go:1-269](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/wlparity/main.go#L1-L269)

---

## Recorded Benchmark Data

Performance output files stored under [docs/go-port/data](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/data) capture metrics for 5,000 pages:

```json
{
  "target": "go",
  "pages": 5000,
  "startupMs": 217.369,
  "firstWorldOpenMs": 1601.651,
  "rssIdleMB": 16.64,
  "rssLoadedMB": 174.59
}
```

Key observations from benchmarking indicate that the Go backend (`worldloom-server`) achieves significantly lower idle memory overhead (~16 MB vs ~122 MB) and faster search latencies (P50 ~2.1 ms vs ~9.5 ms) compared to the TypeScript baseline while safely respecting all performance budgets [docs/go-port/data/go-server-2.json:1-68](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/data/go-server-2.json#L1-L68), [docs/go-port/data/ts-baseline-2.json:1-68](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/data/ts-baseline-2.json#L1-L68).

Sources: [docs/go-port/data/go-server-1.json:1-68](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/data/go-server-1.json#L1-L68), [docs/go-port/data/go-server-2.json:1-68](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/data/go-server-2.json#L1-L68), [docs/go-port/data/ts-baseline-2.json:1-68](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/data/ts-baseline-2.json#L1-L68)

---
