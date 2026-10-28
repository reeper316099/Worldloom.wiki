<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [e2e/app.spec.ts](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts)
- [packages/server/src/main.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/main.ts)
- [packages/server/test/api.test.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/api.test.ts)

</details>



## Purpose and Scope

Worldloom employs a comprehensive, multi-layered quality assurance strategy spanning unit tests, API integration tests, strict spoiler-leak enforcement, performance budgets, and end-to-end Electron application testing. Because Worldloom is a local-first desktop application operating on local file storage (`WorldRepo`, `jsonstore`), testing validates both the headless Fastify backend (`packages/server`) and the React web UI (`apps/web`) executing inside an Electron container (`apps/desktop`).

For detailed implementation specifics, refer to the child pages:
- Server and Package Unit/API Tests: [Server and Package Unit/API Tests](Server-and-Package-Unit-API-Tests)
- End-to-End Testing Harness: [End-to-End Tests (Playwright + Electron)](End-to-End-Tests-Playwright-Plus-Electron)
- Performance Baselines: [Performance Budgets](Performance-Budgets)

---

## Test Suite Architecture

The test suite links human-readable test scenarios directly to core code entities across the monorepo packages.

```mermaid
graph TD
    subgraph "Natural Language Space"
        A["E2E User Journeys"] --> B["API & Integration Testing"]
        B --> C["Performance Budgets"]
    end

    subgraph "Code Entity Space"
        D["e2e/app.spec.ts"] -->|Electron Launch & Axe| E["apps/desktop/src/desktop.ts"]
        F["packages/server/test/api.test.ts"] -->|Fastify Inject| G["buildApp packages/server/src/app.ts"]
        H["perf.test.ts"] -->|Indexing & Search| I["WorldManager packages/server/src/manager.ts"]
    end

    A -.-> D
    B -.-> F
    C -.-> H
```
*Sources: [e2e/app.spec.ts:1-22](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L1-L22), [packages/server/test/api.test.ts:5-36](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/api.test.ts#L5-L36), [packages/server/src/main.ts:7-24](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/main.ts#L7-L24)*

---

## 9.1 Server and Package Unit/API Tests

The server backend and shared utility packages are tested primarily via Vitest suites located within individual package directories (`packages/server/test/`, `packages/jsonstore/`, `packages/wikisyntax/`). 

The primary API harness initializes an ephemeral Fastify instance via `buildApp()` [packages/server/test/api.test.ts:26](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/api.test.ts#L26) backed by an isolated temporary `WorldManager` instance [packages/server/test/api.test.ts:24-25](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/api.test.ts#L24-L25). Tests validate:
- Bearer token authentication and strict permission boundaries across endpoints [packages/server/test/api.test.ts:41-47](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/api.test.ts#L41-L47).
- Frontmatter parsing, Markdown page CRUD, and slug/alias resolution [packages/server/test/api.test.ts:63-78](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/api.test.ts#L63-L78).
- Link extraction, redlinks, backlinks, and health reporting [packages/server/test/api.test.ts:79-91](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/api.test.ts#L79-L91).
- Transaction rollback, history diffing, and revision restoration [packages/server/test/api.test.ts:120-130](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/api.test.ts#L120-L130).

For detailed suite breakdowns, test file inventories, and package-specific assertions, see [Server and Package Unit/API Tests](Server-and-Package-Unit-API-Tests).

*Sources: [packages/server/test/api.test.ts:1-36](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/api.test.ts#L1-L36) *

---

## 9.2 End-to-End Tests (Playwright + Electron)

End-to-end testing validates the packaged desktop application workflow using Playwright paired with `@playwright/test`'s built-in Electron launcher. The harness (`[e2e/app.spec.ts:1-42](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L1-L42)`) boots the main Electron process (`apps/desktop`) against a temporary file-system data directory (`WORLDLOOM_DATA_DIR`), running complete user scenarios including:
- First-run onboarding and demo world installation [e2e/app.spec.ts:44-55](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L44-L55).
- Viewer progress updates and strict spoiler-hiding assertions [e2e/app.spec.ts:57-91](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L57-L91).
- CodeMirror wikilink autocompletion, autosave, and page rename operations with inbound link rewriting [e2e/app.spec.ts:93-120](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L93-L120).
- In-page WCAG accessibility audits using `axe-core` injected via CDP [e2e/app.spec.ts:28-39](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L28-L39).

For configuration details, setup scripts, and test runner options, see [End-to-End Tests (Playwright + Electron)](End-to-End-Tests-Playwright-Plus-Electron).

*Sources: [e2e/app.spec.ts:1-42](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L1-L42) *

---

## 9.3 Performance Budgets

Worldloom maintains performance thresholds to ensure responsiveness when handling large fictional worlds containing thousands of interconnected pages, complex relation graphs, and extensive timelines. Performance tests (`perf.test.ts`) assert maximum execution durations and memory ceilings for:
- Full-text indexing and fuzzy search query latency.
- Relation graph construction and hierarchy traversal depth.
- List pagination and backlink collection metrics.

For explicit regression thresholds and benchmark criteria, see [Performance Budgets](Performance-Budgets).
