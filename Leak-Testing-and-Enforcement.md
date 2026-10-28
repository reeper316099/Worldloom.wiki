<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/server/test/leaks.test.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/leaks.test.ts)
- [packages/wikisyntax/src/render.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts)

</details>



This page details the implementation of spoiler leak prevention, runtime redaction paths during rendering and export, and the automated route-walking test suite (`leaks.test.ts`) that guarantees no gated strings or unauthorized secrets escape through API endpoints.

---

## 1. Redaction and Enforcement in Render and Export Paths

Worldloom enforces strict privacy and spoiler boundaries at the syntax and rendering layer. Rather than relying on cascading style sheets (CSS) to hide sensitive information client-side, hidden blocks and gated entries are scrubbed entirely from the output stream during parsing and transformation.

The core rendering engine is defined in `packages/wikisyntax/src/render.ts` [packages/wikisyntax/src/render.ts:1](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L1). The `RenderOptions` interface configures how spoilers, continuity blocks, and DM-only content are filtered:

- `isRevealed`: A function that evaluates whether a specific `Reveal` configuration or key is unlocked for the current viewer [packages/wikisyntax/src/render.ts:31-32](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L31-L32). If `isRevealed` returns `false`, the block is omitted from the resulting AST and rendered HTML.
- `hideDm`: A boolean flag that drops all `:::dm` container blocks, ensuring player-facing views cannot access Dungeon Master annotations [packages/wikisyntax/src/render.ts:27-28](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L27-L28).

```mermaid
graph TD
    MarkdownInput["Markdown Content Input"] --> UnifiedParser["unified() ParserPackagesWikisyntaxRender"]
    UnifiedParser --> RemarkPlugins["remarkParse & remarkDirective"]
    RemarkPlugins --> TransformChildren["transformChildren() packages/wikisyntax/src/render.ts"]
    TransformChildren --> CheckReveal{"isRevealed() / hideDm enabled?"}
    CheckReveal -- "Hidden / Gated" --> StripContent["Scrub Content from AST"]
    CheckReveal -- "Visible" --> EmitHTML["Emit Sanitized HTML PackagesWikisyntaxRender"]
    StripContent --> EmitHTML
    
    sub:Sources
    %% Sources: packages/wikisyntax/src/render.ts:1-163
    end
```

Sources: [packages/wikisyntax/src/render.ts:1-163](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/render.ts#L1-L163)

---

## 2. The Route-Walking Leak Test Suite (`leaks.test.ts`)

To ensure that no new API routes inadvertently expose gated text, Worldloom employs a strict integration test suite located at `packages/server/test/leaks.test.ts` [packages/server/test/leaks.test.ts:1-5](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/leaks.test.ts#L1-L5). 

The test harness initializes the Fastify application via `buildApp` [packages/server/test/leaks.test.ts:46] and installs the flagship starter worlds (`The Ashen Ascent` and `Gloamreach Campaign`) with zero user progress (`progress` set to `0`) [packages/server/test/leaks.test.ts:47,78] and `hideTitles` enabled [packages/server/test/leaks.test.ts:79]. It then programmatically walks every registered `GET` route in the application routing table as an unprivileged reader, executing payload comparisons against known spoiler secrets.

```mermaid
graph TD
    TestInit["beforeAll() packages/server/test/leaks.test.ts"] --> BuildApp["buildApp() packages/server/src"]
    BuildApp --> InstallStarters["Install Starter Worlds packages/server/test/leaks.test.ts"]
    InstallStarters --> FetchRoutes["app.routeTable GET routes"]
    FetchRoutes --> ClassifyCheck["Assert all routes present in CLASSIFY map"]
    ClassifyCheck --> RouteWalk["app.inject() for each 'filtered' route"]
    RouteWalk --> AssertNoLeak{"Response contains spoiler secrets?"}
    AssertNoLeak -- "Yes" --> FailTest["Fail Build / Test"]
    AssertNoLeak -- "No" --> PassTest["Test Passes"]

    sub:Sources
    %% Sources: packages/server/test/leaks.test.ts:43-101
    end
```

Sources: [packages/server/test/leaks.test.ts:43-101](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/leaks.test.ts#L43-L101)

---

## 3. Route Classification Rules and Enforcement

Every registered HTTP route in the server must be explicitly classified within the `CLASSIFY` dictionary in `packages/server/test/leaks.test.ts` [packages/server/test/leaks.test.ts:17-36]. The allowed classifications are:

- `safe`: Endpoints that contain no world-specific or gated lore (e.g., `/healthz`, `/api/v1/settings`, `/api/v1/type-packs`) [packages/server/test/leaks.test.ts:17,20](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/leaks.test.ts#L17).
- `filtered`: Endpoints that return world content and must undergo automated redaction and spoiler checks against the active viewer context [packages/server/test/leaks.test.ts:17,22-30](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/leaks.test.ts#L17).
- `author-only`: Endpoints restricted exclusively to author mode, which return raw or unredacted content (e.g., `/pages/:ref/raw`, `/history`) [packages/server/test/leaks.test.ts:17,25,34](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/leaks.test.ts#L17).
- `skip`: Endpoints that deal with content-addressed binary assets or real-time event streams lacking textual lore leaks [packages/server/test/leaks.test.ts:17,21,35](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/leaks.test.ts#L17).

The test suite enforces that any newly added route missing from the `CLASSIFY` map causes an immediate test failure, preventing developers from introducing endpoints without intentional security classification [packages/server/test/leaks.test.ts:54-59](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/leaks.test.ts#L54-L59). Furthermore, mutating routes (`POST`, `PUT`, `DELETE`) are inspected to ensure read-like operations (such as rendering or sync previews) are properly guarded [packages/server/test/leaks.test.ts:60-67](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/leaks.test.ts#L60-L67).

Sources: [packages/server/test/leaks.test.ts:17-67](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/leaks.test.ts#L17-L67)
