# Visibility, Progress and Reveals

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/reeper316099/Worldloom/blob/main/README.md)
- [docs/SECURITY.md](https://github.com/reeper316099/Worldloom/blob/main/docs/SECURITY.md)
- [docs/SPOILERS.md](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md)
- [go/internal/shared/schemas.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go)
- [package-lock.json](https://github.com/reeper316099/Worldloom/blob/main/package-lock.json)

</details>



## Purpose and Scope

The visibility system ensures that readers only see lore items, pages, infobox fields, and relations that they have unlocked through their progress in the world's narrative sources. Authors bypass all gates, while players operate under reader rules with additional restrictions on DM-only content (`dmOnly`). Gating decisions are computed server-side to prevent leaks during rendering, search indexing, and export operations.

Sources: [docs/SPOILERS.md:1-20](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L1-L20), [go/internal/shared/schemas.go:52-92](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L52-L92)

---

## Viewer Contexts and Modes

When requests arrive at the Go server backend ([go/internal/server](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server)), a viewer context is constructed per request depending on the user's selected mode, continuity, and progress state.

```mermaid
graph TD
    A["IncomingHTTPRequest"] --> B["BuildViewerContext"]
    B --> C["ViewerStruct"]
    C --> D["Mode: author / reader"]
    C --> E["Player: bool"]
    C --> F["HideTitles: bool"]
    C --> G["Progress: Progress"]
    C --> H["Arcs: []Arc"]
```

Sources: []Source
*Diagram: Viewer Context Construction bridging request parsing to [go/internal/shared/schemas.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go) data models.*

Sources: [docs/SPOILERS.md:1-20](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L1-L20), [go/internal/shared/schemas.go:252-255](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L252-L255)

### Modes
- **Author Mode (`mode: 'author'`):** Bypasses all gates. Every page, field, and relation is visible. Author mode displays gating badges in the UI for administrative review [docs/SPOILERS.md:7](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L7).
- **Reader Mode (`mode: 'reader'`):** Applies progress-based gating rules. Content whose requirements are not met is withheld or redacted [docs/SPOILERS.md:7](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L7).
- **Player View (`player: true`):** A sub-mode of reader mode that additionally suppresses any content marked `dmOnly` (such as DM blocks or GM-only pages) [docs/SPOILERS.md:7](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L7).

Sources: [docs/SPOILERS.md:1-8](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L1-L8)

---

## Gating Rules and Data Model

Gates (`Reveal`) can be attached to pages, markdown spoiler blocks (`:::spoiler`), infobox fields, explicit relations, and tier systems [docs/SPOILERS.md:5](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L5).

### Reveal Types
1. **Source Position Gate:** `{ sourceId: string; at: number }` — Satisfied when the user's progress in `sourceId` is greater than or equal to `at` (inclusive) [docs/SPOILERS.md:5](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L5), [go/internal/shared/schemas.go:52-56](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L52-L56).
2. **Arc Gate:** `{ arcId: string }` — Satisfied when the specified narrative arc is completed [docs/SPOILERS.md:5](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L5), [go/internal/shared/schemas.go:52-56](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L52-L56).

### Progress State & Checkpoints
Progress per world is tracked via:
- A position mapping per source (chapter, episode, or session number) [go/internal/shared/schemas.go:252-254](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L252-L254).
- An optional finished arc checkpoint (`ArcCheckpoint`) [go/internal/shared/schemas.go:254](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L254).
- Per-item overrides (`revealed`), which allow manual unlocking of specific gates via UI actions [docs/SPOILERS.md:4](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L4).

### Implied Floors
When a checkpoint is completed, it implies baseline progress floors for each source. Primary-continuity sources take the range end, while secondary sources take the range start (lowest), unless `impliedFloor: 'full'` forces range ends everywhere [docs/SPOILERS.md:6](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L6).

Sources: [docs/SPOILERS.md:1-8](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L1-L8), [go/internal/shared/schemas.go:52-92](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L52-L92), [go/internal/shared/schemas.go:252-255](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L252-L255)

---

## Implementation Details in Go Evaluators

The core visibility checks and shared evaluators are implemented across [go/internal/server/visibility.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/visibility.go) and [go/internal/shared/reveal.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/reveal.go).

```mermaid
graph TD
    A["ClientRequest"] --> B["EvaluateVisibility"]
    B --> C{{"IsAuthorMode?"}}
    C -- Yes --> D["ReturnVisible"]
    C -- No --> E{{"IsPlayerAndDMOnly?"}}
    E -- Yes --> F["ReturnHidden"]
    E -- No --> G["EvaluateRevealRules"]
    G --> H["CheckSourcePositionOrArc"]
    H --> I["CheckProgressAndOverrides"]
```
*Diagram: Code Entity Flow for Server-Side Gating in [go/internal/server/visibility.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/visibility.go).*

### Key Functions
- `RevealOk`: Evaluates whether a specific reveal condition (`Reveal`) is met for the given viewer and progress state [go/internal/shared/schemas.go:52-92](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L52-L92).
- `PageVisible`: Determines whether a page is accessible to the viewer. If a page is hidden and `hideTitles` is disabled, its title is shown greyed out; otherwise, it is completely masked [docs/SPOILERS.md:7](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L7).

Sources: [docs/SPOILERS.md:1-20](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L1-L20), [go/internal/shared/schemas.go:52-92](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L52-L92)

---

## Reveal Overrides and UI Integration

Readers can manually reveal gated pages or blocks via UI interaction. When a reader clicks a hidden spoiler or page banner, the client dispatches a mutation to record an explicit override [docs/SPOILERS.md:4](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L4):

```mermaid
sequenceDiagram
    participant User
    participant PageScreen as PageScreen.tsx
    participant API as /worlds/:w/progress/reveal
    participant Server as GoServer

    User->>PageScreen: Click "Reveal this page anyway"
    PageScreen->>API: POST { key: "page:uuid" }
    API->>Server: Update progress overrides in repo
    Server-->>API: Invalidate queries & persist state
    API-->>PageScreen: Refetch page with author/revealed context
    PageScreen-->>User: Render revealed content
```
*Diagram: Sequence flow for Reveal Overrides interacting with the Go backend API.*

- **Page-level Reveals:** Handled by clicking the reveal prompt on hidden page views [docs/SPOILERS.md:4](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L4).
- **Inline Spoilers:** Delegated click handlers on prose containers inspect dataset keys and trigger targeted reveals [docs/SPOILERS.md:5](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L5).

Sources: [docs/SPOILERS.md:1-10](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L1-L10)

---

## Security Guarantee & Leak Prevention

Worldloom guarantees that withheld content is completely removed during server-side rendering rather than simply hidden via CSS [docs/SPOILERS.md:10](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L10). 

- **Redaction:** Rendered HTML replaces unearned spoilers and gated blocks with inert placeholders [docs/SPOILERS.md:10](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L10).
- **Search & Suggest:** Search indexes are built separately for readers, with internal links flattened so hidden titles cannot leak through anchor text [docs/SPOILERS.md:10](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L10).
- **Route Protection:** Author-only routes return `403 Forbidden` when accessed under reader mode [docs/SPOILERS.md:10](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L10).
- **Automated Leak Tests ([go/internal/server/leaks_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/leaks_test.go)):** Walks every registered GET route across all pages, search terms, and comparisons with zero progress and `hideTitles` enabled, failing the test suite if any gated string escapes [docs/SPOILERS.md:14-15](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L14-L15).

Sources: [docs/SPOILERS.md:9-18](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L9-L18)

---

## Sources
- [docs/SPOILERS.md](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md)
- [docs/SECURITY.md](https://github.com/reeper316099/Worldloom/blob/main/docs/SECURITY.md)
- [go/internal/shared/schemas.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go)

---
