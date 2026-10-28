<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [starter-worlds/the-ashen-ascent/pages/character/kael-marrow.md](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/pages/character/kael-marrow.md)
- [starter-worlds/the-ashen-ascent/pages/character/orrin-vale.md](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/pages/character/orrin-vale.md)
- [starter-worlds/the-ashen-ascent/pages/event/siege-of-keld-pass.md](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/pages/event/siege-of-keld-pass.md)
- [starter-worlds/the-ashen-ascent/timeline.json](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/timeline.json)

</details>



### Purpose and Scope

This page details the structural implementation, configuration files, and gating mechanics of **The Ashen Ascent**, Worldloom's flagship demo world. Located within the starter content repository, The Ashen Ascent serves as a comprehensive reference implementation for multi-continuity storytelling, complex source tracking, event timelines, and granular spoiler/visibility gating. It exercises nearly every feature of the Worldloom markdown syntax and server-side visibility engine.

Sources: `starter-worlds/the-ashen-ascent/pages/character/kael-marrow.md:1-49` [starter-worlds/the-ashen-ascent/timeline.json:1-129](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/timeline.json#L1-L129)

---

## World Directory Layout and `world.json`

The Ashen Ascent is bundled as a self-contained directory under the starter worlds package. It includes core metadata (`world.json`), structural indexes (`timeline.json`, `relations.json`), and a rich collection of markdown pages organized by entity type (`character`, `event`, `location`, `faction`).

```
starter-worlds/the-ashen-ascent/
├── world.json
├── timeline.json
├── relations.json
└── pages/
    ├── character/
    │   ├── kael-marrow.md
    │   ├── orrin-vale.md
    │   └── ...
    └── event/
        └── siege-of-keld-pass.md
```

The root `world.json` configuration defines the world's global schema settings, default continuity parameters, available source tracks (such as the web novel versus adaptation), and structural arc definitions (`a1` through `a5`).

Sources: `starter-worlds/the-ashen-ascent/timeline.json:1-129` [starter-worlds/the-ashen-ascent/pages/character/kael-marrow.md:1-49](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/pages/character/kael-marrow.md#L1-L49)

---

## Continuities, Sources, and Arcs Model

The Ashen Ascent demonstrates how Worldloom handles divergent narrative timelines across different media formats. It configures two primary continuity tracks:
1. **`wn` (Web Novel)**: The primary, uncompressed source material containing granular chapter progression.
2. **`adapt` (Adaptation)**: A secondary continuity track where certain plot outcomes (such as character survivals) differ from the web novel.

Narrative progression is segmented into chronological arcs (`a1` to `a5`), which govern timeline event ordering and chapter-based reveal thresholds.

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        A["Web Novel Continuity (wn)"]
        B["Adaptation Continuity (adapt)"]
        C["Narrative Arcs (a1 - a5)"]
    end
    subgraph "CodeEntitySpace"
        D["world.json"]
        E["timeline.json"]
        F["kael-marrow.md"]
        G["orrin-vale.md"]
    end
    A -->|Configured in| D
    B -->|Configured in| D
    C -->|Ordered in| E
    A -->|Governs blocks in| F
    B -->|Diverges in| G
```

Sources: `starter-worlds/the-ashen-ascent/pages/character/kael-marrow.md:35-46` [starter-worlds/the-ashen-ascent/pages/character/orrin-vale.md:15-19](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/pages/character/orrin-vale.md#L15-L19), `starter-worlds/the-ashen-ascent/timeline.json:4-126`

---

## Timeline Structure (`timeline.json`)

The `timeline.json` file maps narrative events to specific arcs, order indices, page references, and conditional reveal rules. Events can be bound to particular source tracks using `trackId` or gated behind specific progress thresholds.

For example, the divergence of character fates during the Siege of Keld Pass is explicitly modeled via distinct timeline events for each continuity:

```json
{
  "arcId": "a3",
  "id": "ev-orrin-wn",
  "label": "Year 6",
  "order": 6.5,
  "pageIds": ["st_character_orrin-vale"],
  "reveal": { "at": 140, "sourceId": "wn" },
  "summary": "Orrin Vale falls at the Siege of Keld Pass.",
  "title": "Orrin Vale falls at Keld Pass",
  "trackId": "wn"
}
```

Sources: `starter-worlds/the-ashen-ascent/timeline.json:1-129`

---

## Page Frontmatter, Fields, and Gating Syntax

Pages within The Ashen Ascent use Markdown frontmatter combined with specialized parsing directives to handle metadata, rich property fields, and conditional visibility.

### Character Frontmatter and Field-Level Reveals

Character pages such as `kael-marrow.md` and `orrin-vale.md` define structured entity fields, including nested reveal rules and continuity overrides:

```yaml
fields:
  status:
    value: dead
    reveal:
      sourceId: wn
      at: 140
    byContinuity:
      adapt: alive
  tier: Pyre
```

Sources: `starter-worlds/the-ashen-ascent/pages/character/kael-marrow.md:1-49` [starter-worlds/the-ashen-ascent/pages/character/orrin-vale.md:1-33](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/pages/character/orrin-vale.md#L1-L33)

### Markdown Rendering and Continuity Diffs

Body content utilizes container directives (`:::spoiler`, `::::diff`, `:::continuity`) to manage spoiler disclosure and alternative continuity paths directly inside the document.

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        H["Spoiler Block (wn at=120)"]
        I["Continuity Diff Block"]
    end
    subgraph "CodeEntitySpace"
        J["packages/wikisyntax/render.ts"]
        K["packages/wikisyntax/links.ts"]
        L["kael-marrow.md"]
    end
    H -->|Processed by| J
    I -->|Parsed in| L
    J -->|Extracts links via| K
```

Sources: `starter-worlds/the-ashen-ascent/pages/character/kael-marrow.md:51-81` [starter-worlds/the-ashen-ascent/pages/character/orrin-vale.md:34-51](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/pages/character/orrin-vale.md#L34-L51), `starter-worlds/the-ashen-ascent/pages/event/siege-of-keld-pass.md:1-29`
