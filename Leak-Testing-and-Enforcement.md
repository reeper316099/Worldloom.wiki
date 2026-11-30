# Leak Testing and Enforcement

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [go/internal/server/leaks_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/leaks_test.go)
- [go/internal/server/testdata/leak-fixture.json](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/testdata/leak-fixture.json)

</details>



This page details the implementation of spoiler leak prevention, runtime redaction paths during rendering and export, and the automated route-walking test suite ([go/internal/server/leaks_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/leaks_test.go)) that guarantees no gated strings or unauthorized secrets escape through API endpoints.

---

## Purpose and Scope

Worldloom is designed for storing complex fictional lore and TTRPG campaigns where spoiler isolation is critical. To ensure that players or unprivileged readers cannot access protected information through any API route, the backend implements automated leak testing and strict redaction rules. This document covers the server-side validation harness, fixture definitions, and route classification enforcement.

Sources: [go/internal/server/leaks_test.go:1-5](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/leaks_test.go#L1-L5)

---

## 1. Redaction and Enforcement in Render and Export Paths

Worldloom enforces strict privacy and spoiler boundaries at the syntax and rendering layer. Rather than relying solely on cascading style sheets (CSS) to hide sensitive information client-side, hidden blocks and gated entries are scrubbed entirely from the output stream during parsing, transformation, and export processing.

```mermaid
graph TD
    MarkdownInput["MarkdownContentInput"] --> GoParser["go/internal/wikisyntax"]
    GoParser --> TransformAST["TransformASTNode"]
    TransformAST --> CheckReveal{"IsRevealed() / hideDm enabled?"}
    CheckReveal -- "Hidden / Gated" --> StripContent["ScrubContentFromAST"]
    CheckReveal -- "Visible" --> EmitHTML["EmitSanitizedHTML"]
    StripContent --> EmitHTML

    sub_Sources
```

Sources: [go/internal/server/leaks_test.go:1-22](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/leaks_test.go#L1-L22)

Sources: [go/internal/server/leaks_test.go:1-22](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/leaks_test.go#L1-L22)

---

## 2. The Route-Walking Leak Test Suite (`leaks_test.go`)

To ensure that no new API routes inadvertently expose gated text, Worldloom employs a strict integration test suite located at [go/internal/server/leaks_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/leaks_test.go) [go/internal/server/leaks_test.go:1-5](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/leaks_test.go#L1-L5). 

The test harness initializes the server environment and installs the flagship starter worlds (`the-ashen-ascent` and `gloamreach-campaign`) with zero user progress (`sources` set to `0`) and `hideTitles` enabled [go/internal/server/leaks_test.go:144-161](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/leaks_test.go#L144-L161). It then programmatically walks every registered `GET` route in the application routing table as an unprivileged reader, executing payload comparisons against known spoiler secrets defined in [go/internal/server/testdata/leak-fixture.json](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/testdata/leak-fixture.json) [go/internal/server/leaks_test.go:60-70](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/leaks_test.go#L60-L70), [go/internal/server/leaks_test.go:144-194](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/leaks_test.go#L144-L194).

```mermaid
graph TD
    TestInit["TestLeaks() go/internal/server/leaks_test.go"] --> LoadDefs["loadLeakDefs() go/internal/server/testdata/leak-fixture.json"]
    LoadDefs --> SetupWorld["Install Starter Worlds & Set Zero Progress"]
    SetupWorld --> WalkRoutes["routeSet() go/internal/server/leaks_test.go"]
    WalkRoutes --> InspectPayload["Assert No Spoiler Secrets in Response"]
    InspectPayload -- "Leak Detected" --> FailTest["t.Fatalf()"]
    InspectPayload -- "Clean" --> PassTest["Test Passes"]

    sub_Sources
```

Sources: [go/internal/server/leaks_test.go:60-92](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/leaks_test.go#L60-L92), [go/internal/server/leaks_test.go:144-194](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/leaks_test.go#L144-L194)

Sources: [go/internal/server/leaks_test.go:60-92](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/leaks_test.go#L60-L92), [go/internal/server/leaks_test.go:144-194](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/leaks_test.go#L144-L194)

---

## 3. Route Classification Rules and Enforcement

Every registered HTTP route in the server must be explicitly classified within the `classify` map in [go/internal/server/leaks_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/leaks_test.go) [go/internal/server/leaks_test.go:26-44](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/leaks_test.go#L26-L44). The allowed classifications are:

- `safe`: Endpoints that contain no world-specific or gated lore (e.g., `/api/v1/settings`, `/api/v1/worlds`, `/api/v1/type-packs`) [go/internal/server/leaks_test.go:27](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/leaks_test.go#L27).
- `filtered`: Endpoints that return world content and must undergo automated redaction and spoiler checks against the active viewer context [go/internal/server/leaks_test.go:29-38](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/leaks_test.go#L29-L38).
- `author-only`: Endpoints restricted exclusively to author mode, which return raw or unredacted content (e.g., `/api/v1/worlds/{w}/pages/{ref}/raw`, `/history`) [go/internal/server/leaks_test.go:32](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/leaks_test.go#L32), [go/internal/server/leaks_test.go:40-41](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/leaks_test.go#L40-L41).
- `skip`: Endpoints that deal with content-addressed binary assets or real-time event streams lacking textual lore leaks [go/internal/server/leaks_test.go:28](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/leaks_test.go#L28), [go/internal/server/leaks_test.go:42](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/leaks_test.go#L42).

The test suite function `TestRouteClassification` enforces that any newly added route missing from the `classify` map causes an immediate test failure, preventing developers from introducing endpoints without intentional security classification [go/internal/server/leaks_test.go:94-127](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/leaks_test.go#L94-L127). Furthermore, mutating routes are inspected to ensure read-like operations are properly guarded [go/internal/server/leaks_test.go:116-127](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/leaks_test.go#L116-L127).

Sources: [go/internal/server/leaks_test.go:26-127](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/leaks_test.go#L26-L127)

---
