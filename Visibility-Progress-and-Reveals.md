<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/src/components/HoverCard.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/HoverCard.tsx)
- [apps/web/src/components/RevealPicker.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/RevealPicker.tsx)
- [apps/web/src/screens/PageScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/PageScreen.tsx)
- [docs/SPOILERS.md](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md)
- [packages/server/src/visibility.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/visibility.ts)

</details>



This page covers the spoiler gating, visibility rules, and security model implemented in `packages/server/src/visibility.ts` and shared across Worldloom [packages/server/src/visibility.ts:1-35](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/visibility.ts#L1-L35).

## Purpose and Scope

The visibility system ensures that readers only see lore items, pages, infobox fields, and relations that they have unlocked through their progress in the world's narrative sources. Authors bypass all gates, while players operate under reader rules with additional restrictions on DM-only content (`dmOnly`). Gating decisions are computed server-side to prevent leaks during rendering, search indexing, and export operations.

Sources: [docs/SPOILERS.md:1-20](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L1-L20), [packages/server/src/visibility.ts:1-35](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/visibility.ts#L1-L35)

---

## Viewer Contexts and Modes

When requests arrive at the Fastify backend, a `Viewer` context is constructed per request depending on the user's selected mode, continuity, and progress state [packages/server/src/visibility.ts:4-13](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/visibility.ts#L4-L13).

```
+-------------------------------------------------------+
|                       Viewer                          |
|  - mode: "reader" | "author"                          |
|  - player: boolean                                    |
|  - hideTitles: boolean                                |
|  - progress: Progress                                 |
|  - arcs: Arc[]                                        |
|  - sources: Source[]                                  |
|  - primarySourceIds: string[]                         |
+-------------------------------------------------------+
```

### Modes
- **Author Mode (`mode: 'author'`):** Bypasses all gates. Every page, field, and relation is visible. Author mode displays gating badges in the UI for administrative review [docs/SPOILERS.md:7](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L7).
- **Reader Mode (`mode: 'reader'`):** Applies progress-based gating rules. Content whose requirements are not met is withheld or redacted [docs/SPOILERS.md:7](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L7).
- **Player View (`player: true`):** A sub-mode of reader mode that additionally suppresses any content marked `dmOnly` (such as DM blocks or GM-only pages) [docs/SPOILERS.md:7](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L7).

Sources: [docs/SPOILERS.md:1-20](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L1-L20), [packages/server/src/visibility.ts:4-13](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/visibility.ts#L4-L13)

---

## Gating Rules and Data Model

Gates (`Reveal`) can be attached to pages, markdown spoiler blocks (`:::spoiler`), infobox fields, explicit relations, and tier systems [docs/SPOILERS.md:5](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L5).

### Reveal Types
1. **Source Position Gate:** `{ sourceId: string; at: number }` — Satisfied when the user's progress in `sourceId` is greater than or equal to `at` (inclusive) [docs/SPOILERS.md:5](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L5).
2. **Arc Gate:** `{ arcId: string }` — Satisfied when the specified narrative arc is completed [docs/SPOILERS.md:5](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L5).

### Progress State & Checkpoints
Progress per world is tracked via:
- A position mapping per source (chapter, episode, or session number).
- An optional finished arc checkpoint (`finishedArcs`).
- A `showAll` boolean flag for debugging or full unlocks.
- Per-item overrides (`revealed`), which allow manual unlocking of specific gates via UI actions [docs/SPOILERS.md:4](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L4).

### Implied Floors
When a checkpoint is completed, it implies baseline progress floors for each source. Primary-continuity sources take the range end, while secondary sources take the range start (lowest), unless `impliedFloor: 'full'` forces range ends everywhere [docs/SPOILERS.md:6](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L6).

Sources: [docs/SPOILERS.md:1-8](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L1-L8)

---

## Implementation Details in `visibility.ts`

The core visibility checks are implemented in `packages/server/src/visibility.ts` [packages/server/src/visibility.ts:1-35](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/visibility.ts#L1-L35):

```mermaid
graph TD
    A["Client Request"] --> B["Build Viewer Context"]
    B --> C{{"v.mode === 'author'?"}}
    C -- Yes --> D["Return True (Visible)"]
    C -- No --> E{{"v.player && p.dmOnly?"}}
    E -- Yes --> F["Return False (Hidden)"]
    E -- No --> G["Call isVisible([p.reveal], ctx(v), pageKey(p))"]
    G --> H["Evaluate Sources, Arcs & Overrides"]
```

### Key Functions
- `revealOk(v: Viewer, reveal: Reveal | undefined | null, key?: string): boolean`: Evaluates whether a specific reveal condition is met for the given viewer [packages/server/src/visibility.ts:21-24](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/visibility.ts#L21-L24).
- `pageVisible(v: Viewer, p: Pick<Page, 'id' | 'reveal' | 'dmOnly'>): boolean`: Determines whether a page is accessible to the viewer. If a page is hidden and `hideTitles` is disabled, its title is shown greyed out; otherwise, it is completely masked [packages/server/src/visibility.ts:31-35](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/visibility.ts#L31-L35).

Sources: [packages/server/src/visibility.ts:1-35](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/visibility.ts#L1-L35)

---

## Reveal Overrides and UI Integration

Readers can manually reveal gated pages or blocks via UI interaction. When a reader clicks a hidden spoiler or page banner, the client dispatches a mutation to record an explicit override [apps/web/src/screens/PageScreen.tsx:24-30](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/PageScreen.tsx#L24-L30):

```mermaid
sequenceDiagram
    participant User
    participant PageScreen as PageScreen.tsx
    participant API as /worlds/:w/progress/reveal
    participant Server as Server (visibility.ts)

    User->>PageScreen: Click "Reveal this page anyway"
    PageScreen->>API: POST { key: "page:uuid" }
    API->>Server: Update progress overrides
    Server-->>API: Invalidate queries
    API-->>PageScreen: Refetch page with author/revealed context
    PageScreen-->>User: Render revealed content
```

- **Page-level Reveals:** Handled by clicking the reveal prompt on hidden page views [apps/web/src/screens/PageScreen.tsx:46-54](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/PageScreen.tsx#L46-L54).
- **Inline Spoilers:** Delegated click handlers on prose containers inspect dataset keys and trigger targeted reveals [apps/web/src/screens/PageScreen.tsx:55-58](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/PageScreen.tsx#L55-L58).
- **RevealPicker Component:** Allows authors to assign gates to entities using a dropdown for source position or arc selection [apps/web/src/components/RevealPicker.tsx:6-34](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/RevealPicker.tsx#L6-L34).

Sources: [apps/web/src/screens/PageScreen.tsx:1-104](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/PageScreen.tsx#L1-L104), [apps/web/src/components/RevealPicker.tsx:1-35](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/RevealPicker.tsx#L1-L35)

---

## Security Guarantee & Leak Prevention

Worldloom guarantees that withheld content is completely removed during server-side rendering rather than simply hidden via CSS [docs/SPOILERS.md:10](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L10). 

- **Redaction:** Rendered HTML replaces unearned spoilers and gated blocks with inert placeholders.
- **Search & Suggest:** Search indexes are built separately for readers, with internal links flattened so hidden titles cannot leak through anchor text [docs/SPOILERS.md:10](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L10).
- **Route Protection:** Author-only routes return `403 Forbidden` when accessed under reader mode [docs/SPOILERS.md:10](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L10).
- **Automated Leak Tests (`leaks.test.ts`):** Walks every registered GET route across all pages, search terms, and comparisons with zero progress and `hideTitles` enabled, failing the test suite if any gated string escapes [docs/SPOILERS.md:14-15](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L14-L15).

Sources: [docs/SPOILERS.md:9-18](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L9-L18)

---

## Sources
- [docs/SPOILERS.md](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md)
- [packages/server/src/visibility.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/visibility.ts)
- [apps/web/src/screens/PageScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/PageScreen.tsx)
- [apps/web/src/components/RevealPicker.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/RevealPicker.tsx)
- [apps/web/src/components/HoverCard.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/components/HoverCard.tsx)
