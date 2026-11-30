# Testing & Quality

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [go/internal/server/api_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/api_test.go)
- [vitest.config.ts](https://github.com/reeper316099/Worldloom/blob/main/vitest.config.ts)

</details>



## Purpose and Scope

Worldloom employs a comprehensive quality assurance strategy spanning Go unit and API tests, leak enforcement tests, performance benchmarks, response parity harnesses, and Playwright end-to-end suites. Because Worldloom operates as a local-first desktop application combining a Go backend ([go/internal/server](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server)), a Wails desktop wrapper ([go/desktop](https://github.com/reeper316099/Worldloom/blob/main/go/desktop)), and a React frontend ([apps/web](https://github.com/reeper316099/Worldloom/blob/main/apps/web)), testing validates both domain logic integrity and full desktop execution.

For detailed implementation specifics, refer to the child pages:
- Go Unit and API Tests: [Go Unit and API Tests](Go-Unit-and-API-Tests)
- End-to-End Tests (Playwright): [End-to-End Tests (Playwright)](End-to-End-Tests-Playwright)
- Performance Budgets, Benchmarks and Parity: [Performance Budgets, Benchmarks and Parity](Performance-Budgets-Benchmarks-and-Parity)

---

## Test Suite Architecture

The test suite links human-readable test scenarios directly to core code entities across the Go backend and frontend packages.

```mermaid
graph TD
    subgraph "Natural Language Space"
        A["E2E User Journeys"] --> B["Go API & Leak Testing"]
        B --> C["Performance & Parity"]
    end

    subgraph "Code Entity Space"
        D["e2e/app.spec.ts"] -->|Playwright & Axe| E["go/desktop/main.go"]
        F["go/internal/server/api_test.go"] -->|testEnv & HTTP| G["go/internal/server"]
        H["perf_test.go"] -->|Benchmarks| I["go/internal/jsonstore"]
    end

    A -.-> D
    B -.-> F
    C -.-> H
```
*Sources: [go/internal/server/api_test.go:1-25](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/api_test.go#L1-L25), [vitest.config.ts:1-4](https://github.com/reeper316099/Worldloom/blob/main/vitest.config.ts#L1-L4)*

---

## 9.1 Go Unit and API Tests

The Go backend is extensively tested via `go test` suites located under [go/internal/server](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server) (covering API routes, canon, diff, pagefile, folders, starters, static, sync, encryption, and lorekeeper with race detection on/off options), alongside `jsonstore`, `shared`, and `wikisyntax` packages [go/internal/server/api_test.go:1-48](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/api_test.go#L1-L48). The test harness (`helpers_test.go`) initializes ephemeral test environments (`testEnv`) with temporary data directories and isolates state for concurrent validation.

For detailed suite breakdowns, test file inventories, and harness mechanics, see [Go Unit and API Tests](Go-Unit-and-API-Tests).

*Sources: [go/internal/server/api_test.go:1-48](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/api_test.go#L1-L48)*

---

## 9.2 End-to-End Tests (Playwright)

End-to-end testing validates the desktop application workflow using Playwright ([e2e/app.spec.ts](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts)), spawning the backend server or desktop application, exercising token-authenticated API helpers, running accessibility audits via `axe`, and executing user scenarios covering onboarding, spoiler gating, block editing, folder manipulation, and encryption workflows [go/internal/server/api_test.go:1-25](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/api_test.go#L1-L25).

For configuration details and setup scripts, see [End-to-End Tests (Playwright)](End-to-End-Tests-Playwright).

*Sources: [vitest.config.ts:1-4](https://github.com/reeper316099/Worldloom/blob/main/vitest.config.ts#L1-L4)*

---

## 9.3 Performance Budgets, Benchmarks and Parity

Worldloom maintains performance thresholds (`perf_test.go`) for large worlds, synthetic latency and RSS measurements via `cmd/wlbench`, and response diffing parity harnesses (`cmd/wlparity`) comparing Go behavior against reference data, with recorded benchmark metrics stored under [docs/go-port/data](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/data).

For explicit regression thresholds and benchmark criteria, see [Performance Budgets, Benchmarks and Parity](Performance-Budgets-Benchmarks-and-Parity).

*Sources: [go/internal/server/api_test.go:1-25](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/api_test.go#L1-L25)*

---
