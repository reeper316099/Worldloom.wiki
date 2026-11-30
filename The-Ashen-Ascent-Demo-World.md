# The Ashen Ascent (Demo World)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [starter-worlds/the-ashen-ascent/pages/character/kael-marrow.md](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/pages/character/kael-marrow.md)
- [starter-worlds/the-ashen-ascent/relations.json](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/relations.json)
- [starter-worlds/the-ashen-ascent/timeline.json](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/timeline.json)
- [starter-worlds/the-ashen-ascent/world.json](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/world.json)

</details>



### Purpose and Scope

This page details the structural implementation, configuration files, and gating mechanics of **The Ashen Ascent**, Worldloom's flagship demo world. Located within the starter content repository under [starter-worlds/the-ashen-ascent](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent), The Ashen Ascent serves as a comprehensive reference implementation for multi-continuity storytelling, complex source tracking, event timelines, relations, and granular spoiler/visibility gating. It exercises nearly every feature of the Worldloom markdown syntax, entity schema configuration, and server-side visibility engine.

Sources: [starter-worlds/the-ashen-ascent/world.json:1-235](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/world.json#L1-L235), [starter-worlds/the-ashen-ascent/pages/character/kael-marrow.md:1-80](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/pages/character/kael-marrow.md#L1-L80)

---

## World Directory Layout and `world.json`

The Ashen Ascent is bundled as a self-contained directory within the starter worlds package. It includes core global configuration (`world.json`), structural relationship maps (`relations.json`), chronological timelines (`timeline.json`), and a collection of markdown pages organized by entity type (`character`, `event`, `location`, `faction`).

```
starter-worlds/the-ashen-ascent/
├── world.json
├── timeline.json
├── relations.json
└── pages/
    ├── character/
    │   ├── kael-marrow.md
    │   └── ...
    └── event/
        └── ...
```

The root `world.json` configuration file defines the world's metadata, accent color, default continuity parameters, available source tracks (such as web novels versus animated adaptations), structural arc definitions (`a1` through `a5`), and ordinal tier systems (e.g., the `tempering` realm scales).

```json
{
  "accent": "#f08a4b",
  "schemaVersion": 1,
  "slug": "the-ashen-ascent",
  "name": "The Ashen Ascent",
  "description": "An invented system web-novel setting used to demo every Worldloom feature: two continuities, spoiler gates, citations and claims."
}
```

Sources: [starter-worlds/the-ashen-ascent/world.json:1-134](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/world.json#L1-L134), [starter-worlds/the-ashen-ascent/world.json:173-234](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/world.json#L173-L234)

---

## Continuities, Sources, and Arcs Model

The Ashen Ascent demonstrates how Worldloom handles divergent narrative timelines across different media formats. It configures two primary continuity tracks inside `world.json`:
1. **`wn` (Web Novel)**: The primary, uncompressed source material containing granular chapter progression (indexed up to 300 chapters) [starter-worlds/the-ashen-ascent/world.json:108-112](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/world.json#L108-L112).
2. **`adapt` (Adaptation)**: A secondary continuity track representing an anime or visual adaptation where certain plot outcomes and character survival states diverge from the web novel [starter-worlds/the-ashen-ascent/world.json:113-119](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/world.json#L113-L119).

Narrative progression is segmented into chronological arcs (`a1` through `a5`), which govern timeline event ordering and chapter-based reveal thresholds across the configured sources (`wn`, `adapt`, and `recap`) [starter-worlds/the-ashen-ascent/world.json:3-104](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/world.json#L3-L104).

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        A["Web Novel Continuity wn"]
        B["Adaptation Continuity adapt"]
        C["Narrative Arcs a1 to a5"]
    end
    subgraph "CodeEntitySpace"
        D["starter-worlds/the-ashen-ascent/world.json"]
        E["starter-worlds/the-ashen-ascent/timeline.json"]
        F["starter-worlds/the-ashen-ascent/pages/character/kael-marrow.md"]
    end
    A -->|"Configured in"| D
    B -->|"Configured in"| D
    C -->|"Ordered in"| E
    A -->|"Governs blocks in"| F
```

Sources: [starter-worlds/the-ashen-ascent/world.json:3-169](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/world.json#L3-L169), [starter-worlds/the-ashen-ascent/pages/character/kael-marrow.md:35-46](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/pages/character/kael-marrow.md#L35-L46)

---

## Timeline Structure (`timeline.json`)

The `timeline.json` file maps narrative events to specific arcs, order indices, page references, and conditional reveal rules [starter-worlds/the-ashen-ascent/timeline.json:1-129](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/timeline.json#L1-L129). Events can be bound to particular source tracks using `trackId` or gated behind specific progress thresholds.

For example, the divergence of character fates during the Siege of Keld Pass is explicitly modeled via distinct timeline events for each continuity, including conditional reveals tied to the web novel chapter count:

```json
{
  "arcId": "a3",
  "id": "ev-orrin-wn",
  "label": "Year 6",
  "order": 6.5,
  "pageIds": [
    "st_character_orrin-vale"
  ],
  "reveal": {
    "at": 140,
    "sourceId": "wn"
  },
  "summary": "Orrin Vale falls at the Siege of Keld Pass.",
  "title": "Orrin Vale falls at Keld Pass",
  "trackId": "wn"
}
```

Sources: [starter-worlds/the-ashen-ascent/timeline.json:1-129](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/timeline.json#L1-L129)

---

## Relations Model (`relations.json`)

The `relations.json` dataset defines directed, typed edges between entities (such as characters, factions, and locations). Relations can be restricted to specific continuity IDs, limited to specific time spans, or guarded by reveal rules [starter-worlds/the-ashen-ascent/relations.json:1-82](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/relations.json#L1-L82).

For instance, Kael Marrow and Mira Ashgrove have a family relation in the web novel continuity (`wn`), but are registered as childhood friends in the adaptation continuity (`adapt`):

```json
{
  "continuityIds": [
    "wn"
  ],
  "fromId": "st_character_kael-marrow",
  "id": "r1",
  "kind": "family",
  "label": "sister",
  "toId": "st_character_mira-ashgrove"
}
```

Sources: [starter-worlds/the-ashen-ascent/relations.json:1-83](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/relations.json#L1-L83)

---

## Page Frontmatter, Fields, and Gating Syntax

Pages within The Ashen Ascent combine Markdown frontmatter with specialized parsing directives to handle metadata, rich property fields, and conditional visibility [starter-worlds/the-ashen-ascent/pages/character/kael-marrow.md:1-80](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/pages/character/kael-marrow.md#L1-L80).

### Character Frontmatter and Field-Level Reveals

Character pages like `kael-marrow.md` define structured entity fields, including tier progressions, dynamic reveal thresholds, and history logs tied to arcs [starter-worlds/the-ashen-ascent/pages/character/kael-marrow.md:13-48](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/pages/character/kael-marrow.md#L13-L48).

```yaml
fields:
  tier:
    value: Cinder
    reveal:
      sourceId: wn
      at: 100
    byContinuity:
      adapt: Ember
    history:
      - arcId: a1
        value: Spark
      - arcId: a2
        value: Ember
      - arcId: a3
        value: Cinder
```

Sources: [starter-worlds/the-ashen-ascent/pages/character/kael-marrow.md:1-49](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/pages/character/kael-marrow.md#L1-L49)

### Markdown Rendering and Continuity Diffs

Body content utilizes container directives (`:::spoiler`, `::::diff`, `:::continuity`) and citation markers (`{{src:...}}`) to manage spoiler disclosure and alternative continuity paths directly inside the document flow [starter-worlds/the-ashen-ascent/pages/character/kael-marrow.md:51-80](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/pages/character/kael-marrow.md#L51-L80).

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
    H["Spoiler Block wn at=120"]
    I["Continuity Diff Block"]
    end
    subgraph "CodeEntitySpace"
    J["go/internal/wikisyntax/render.go"]
    K["go/internal/wikisyntax/links.go"]
    L["starter-worlds/the-ashen-ascent/pages/character/kael-marrow.md"]
    end
    H -->|"Processed by"| J
    I -->|"Parsed in"| L
    J -->|"Extracts links via"| K
```

Sources: [starter-worlds/the-ashen-ascent/pages/character/kael-marrow.md:51-81](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/the-ashen-ascent/pages/character/kael-marrow.md#L51-L81)

---
