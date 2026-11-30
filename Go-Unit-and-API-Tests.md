# Go Unit and API Tests

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [go/internal/server/api_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/api_test.go)
- [go/internal/server/diff_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/diff_test.go)
- [go/internal/server/helpers_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/helpers_test.go)
- [go/internal/server/race_off_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/race_off_test.go)
- [go/internal/server/race_on_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/race_on_test.go)

</details>



## Purpose and Scope
This page details the testing infrastructure and test suites for Worldloom's Go backend packages ([go/internal/server](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server), [go/internal/jsonstore](https://github.com/reeper316099/Worldloom/blob/main/go/internal/jsonstore), [go/internal/shared](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared), and [go/internal/wikisyntax](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax)). The test suites leverage Go's standard `testing` package coupled with `net/http/httptest` request injection harnesses to validate API routing, authentication, multi-tenant world management, markdown diffing, storage safety, and concurrent race-condition resistance.

---

## Test Infrastructure and Harness (`helpers_test.go`)
Worldloom tests run within isolated temporary directories created via `t.TempDir()`. The test infrastructure centers around the `testEnv` harness and helper functions defined in [go/internal/server/helpers_test.go:1-148](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/helpers_test.go#L1-L148). 

The following diagram bridges natural language test concepts to the physical Go code entities responsible for test execution:

```mermaid
graph TD
    subgraph Natural Language Space
        E["Ephemeral Test Environment"]
        R["HTTP Request Injection"]
        M["Isolated Storage Manager"]
    end

    subgraph Code Entity Space
        E -->|wraps| TE["testEnv[go/internal/server/helpers_test.go:16-21]"]
        R -->|invokes| DH["doH[go/internal/server/helpers_test.go:66-89]"]
        R -->|invokes| Do["do[go/internal/server/helpers_test.go:62-64]"]
        M -->|initializes| WM["NewWorldManager[go/internal/server/helpers_test.go:31]"]
        DH -->|dispatches to| App["App.ServeHTTP[go/internal/server/helpers_test.go:86]"]
    end
```
Sources: [go/internal/server/helpers_test.go:16-89](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/helpers_test.go#L16-L89)

The `newEnv()` and `newEnvOpts()` functions initialize temporary data directories, instantiate a `WorldManager`, and attach an `App` router configured with a test token (`testToken = "t"`) [go/internal/server/helpers_test.go:14-44](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/helpers_test.go#L14-L44). Test requests are dispatched via `e.do()` or `e.doH()` using `httptest.NewRecorder()` and `httptest.NewRequest()`, allowing full HTTP integration testing without binding to physical network ports [go/internal/server/helpers_test.go:62-89](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/helpers_test.go#L62-L89).

---

## Core API and Routing Tests (`api_test.go`)
The `api_test.go` suite exercises end-to-end HTTP route integration, bearer-token enforcement, error code formatting, path traversal protection, and page lifecycle operations [go/internal/server/api_test.go:36-174](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/api_test.go#L36-L174).

### Authentication and Error Consistency
`TestAuthAndErrors` verifies that missing or malformed `Authorization: Bearer <token>` headers result in `401 Unauthorized` responses across protected world and system endpoints, while public probes like `/healthz` remain accessible [go/internal/server/api_test.go:36-48](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/api_test.go#L36-L48). Error payloads return structured objects containing error codes (`not_found`) and unique request IDs [go/internal/server/api_test.go:49-53](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/api_test.go#L49-L53). Path traversal attempts using URL-encoded directory traversal sequences (`..%2F`) are rejected at the routing layer with `404 Not Found` [go/internal/server/api_test.go:57-62](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/api_test.go#L57-L62).

### Page CRUD, Renames, and Transactions
`TestWorldsAndPages` validates page creation, storage persistence in Markdown files with YAML frontmatter, identifier resolution across IDs, slugs, and aliases, backlink collection, red-link detection in health reports, and transactional renames [go/internal/server/api_test.go:65-174](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/api_test.go#L65-L174).

```mermaid
graph TD
    subgraph Natural Language Space
        Create["Create Page Request"]
        Rename["Rename Page with Link Rewrite"]
        Undo["Transaction Rollback (Undo)"]
    end

    subgraph Code Entity Space
        Create -->|posts to| PAPI["apiEnv / pages endpoint[go/internal/server/api_test.go:33]"]
        Rename -->|invokes| RN["POST /pages/:id/rename[go/internal/server/api_test.go:124]"]
        Undo -->|invokes| U["POST /tx/:txId/undo[go/internal/server/api_test.go:134]"]
    end
```
Sources: [go/internal/server/api_test.go:33-136](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/api_test.go#L33-L136)

When a page is renamed, inbound links are dynamically rewritten across repository files, and the operation can be completely rolled back via the transaction undo endpoint (`/api/v1/worlds/:slug/tx/:txId/undo`) [go/internal/server/api_test.go:124-136](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/api_test.go#L124-L136).

Sources: [go/internal/server/api_test.go:1-174](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/api_test.go#L1-L174)

---

## Diff and Utility Tests (`diff_test.go`)
The `diff_test.go` test suite validates line-by-line diff computation used by page revision history viewers [go/internal/server/diff_test.go:1-30](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/diff_test.go#L1-L30).

`TestDiffLines` evaluates multiple text comparison edge cases (empty strings, single-line modifications, block additions, and deletions) [go/internal/server/diff_test.go:8-10](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/diff_test.go#L8-L10). It asserts that reconstructing text from the resulting diff operational parts (`add`, `del`, `eq`) perfectly matches original inputs, and verifies operation correctness for line insertions and deletions [go/internal/server/diff_test.go:11-29](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/diff_test.go#L11-L29).

Sources: [go/internal/server/diff_test.go:1-29](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/diff_test.go#L1-L29)

---

## Race Condition Detection Builds (`race_on_test.go` and `race_off_test.go`)
Worldloom utilizes Go build tags to manage race-detector-dependent test behavior and constants across builds.

* [go/internal/server/race_on_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/race_on_test.go): Compiled when the `-race` flag is active (`//go:build race`), setting `raceEnabled = true` [go/internal/server/race_on_test.go:1-6](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/race_on_test.go#L1-L6).
* [go/internal/server/race_off_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/race_off_test.go): Compiled during standard non-race test runs (`//go:build !race`), setting `raceEnabled = false` [go/internal/server/race_off_test.go:1-6](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/race_off_test.go#L1-L6).

These build constraints allow test suites to scale timeout thresholds or adjust concurrent worker counts when the Go race detector imposes additional runtime overhead.

Sources: [go/internal/server/race_on_test.go:1-5](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/race_on_test.go#L1-L5), [go/internal/server/race_off_test.go:1-5](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/race_off_test.go#L1-L5)

---

## Additional Package Test Coverage (`jsonstore`, `shared`, `wikisyntax`)
Beyond [go/internal/server](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server), ancillary internal packages maintain dedicated test suites:
* **`jsonstore`**: Validates atomic writes via temp-file fsync and rename, advisory instance locking, backup rotation, and quarantine mechanics for corrupted JSON files.
* **`shared`**: Tests schema coercion rules, slug generation utilities, and reveal/progress calculation logic.
* **`wikisyntax`**: Covers Goldmark-based markdown rendering, directive parsing (`[[link]]`, spoilers, callouts, claims), Bluemonday sanitization, and section extraction.

Sources: [go/internal/server/helpers_test.go:1-147](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/helpers_test.go#L1-L147)

---
