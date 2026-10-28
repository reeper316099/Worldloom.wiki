<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [starter-worlds/gloamreach-campaign/pages/npc/captain-rook.md](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/gloamreach-campaign/pages/npc/captain-rook.md)
- [starter-worlds/gloamreach-campaign/pages/session-log/session-1-arrival-in-brinemouth.md](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/gloamreach-campaign/pages/session-log/session-1-arrival-in-brinemouth.md)
- [starter-worlds/gloamreach-campaign/relations.json](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/gloamreach-campaign/relations.json)
- [starter-worlds/gloamreach-campaign/schema/entity-types.json](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/gloamreach-campaign/schema/entity-types.json)

</details>



## Purpose and Scope

The **Gloamreach Campaign** is a pre-packaged, TTRPG-oriented starter world provided within Worldloom (`starter-worlds/gloamreach-campaign/`). Its primary purpose is to give Game Masters (GMs) an out-of-the-box template optimized for running tabletop roleplaying games. It demonstrates custom entity types (`npc`, `quest`, `session-log`, `faction`, `pc`, `location`, `item`, `lore`), GM-only restricted content (`:::dm`), session tracking, and structured relationships with conditional reveal rules.

Sources: [starter-worlds/gloamreach-campaign/schema/entity-types.json:1-231](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/gloamreach-campaign/schema/entity-types.json#L1-L231)

---

## Entity Types Schema (`entity-types.json`)

The campaign defines its structural domain via `starter-worlds/gloamreach-campaign/schema/entity-types.json`. This schema configures icons, default markdown body templates, and custom frontmatter fields for each entity type.

The schema establishes eight core entity types:
1. **Player character (`pc`)**: Tracks player names, classes, levels, and ally relations [starter-worlds/gloamreach-campaign/schema/entity-types.json:4-39](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/gloamreach-campaign/schema/entity-types.json#L4-L39).
2. **NPC (`npc`)**: Captures roles, attitudes (`friendly`, `neutral`, `hostile`), locations, and faction memberships. It includes a built-in `:::dm` block for confidential Game Master notes [starter-worlds/gloamreach-campaign/schema/entity-types.json:40-83](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/gloamreach-campaign/schema/entity-types.json#L40-L83).
3. **Location (`location`)**: Represents regions and points of interest with parent-child hierarchical relations [starter-worlds/gloamreach-campaign/schema/entity-types.json:84-107](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/gloamreach-campaign/schema/entity-types.json#L84-L107).
4. **Faction (`faction`)**: Manages faction goals and leadership hierarchies, featuring true agendas hidden in DM-only blocks [starter-worlds/gloamreach-campaign/schema/entity-types.json:108-131](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/gloamreach-campaign/schema/entity-types.json#L108-L131).
5. **Quest (`quest`)**: Tracks quest states (`rumor`, `active`, `completed`, `failed`), quest givers, and rewards [starter-worlds/gloamreach-campaign/schema/entity-types.json:132-167](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/gloamreach-campaign/schema/entity-types.json#L132-L167).
6. **Session log (`session-log)****: Records chronological session numbers, dates played, and attending player characters using a structured recap format [starter-worlds/gloamreach-campaign/schema/entity-types.json:168-197](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/gloamreach-campaign/schema/entity-types.json#L168-L197).
7. **Item (`item`)**: Handles magical or quest items, holders, and mechanical effects with GM property overrides [starter-worlds/gloamreach-campaign/schema/entity-types.json:198-221](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/gloamreach-campaign/schema/entity-types.json#L198-L221).
8. **Lore (`lore`)**: General freeform background information and worldbuilding notes [starter-worlds/gloamreach-campaign/schema/entity-types.json:222-230](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/gloamreach-campaign/schema/entity-types.json#L222-L230).

```mermaid
graph TD
    EntityTypeSchema[""entity-types.json""] --> PC[""pc (Player character)""]
    EntityTypeSchema --> NPC[""npc (NPC)""]
    EntityTypeSchema --> Loc[""location (Location)""]
    EntityTypeSchema --> Fac[""faction (Faction)""]
    EntityTypeSchema --> Quest[""quest (Quest)""]
    EntityTypeSchema --> Session[""session-log (Session log)""]
    EntityTypeSchema --> Item[""item (Item)""]
    EntityTypeSchema --> Lore[""lore (Lore)""]

    NPC -->|Field: location| Loc
    NPC -->|Field: faction| Fac
    Quest -->|Field: giver| NPC
    Session -->|Field: present| PC
    
    sub5[""DM Content""]
    NPC -->|BodyTemplate| DMBlock["":::dm Notes :::""]
    Fac -->|BodyTemplate| DMAgenda["":::dm True agenda :::""]
```

Sources: [starter-worlds/gloamreach-campaign/schema/entity-types.json:1-231](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/gloamreach-campaign/schema/entity-types.json#L1-L231)

---

## Relations and Dynamic Reveals (`relations.json`)

Inter-entity connections in Gloamreach are managed centrally through `relations.json`, supporting direct relationship types like `member_of`, `ally`, `found_at`, and `leader`. Furthermore, relationships can be conditionally gated using the `reveal` object, which couples visibility to campaign progress milestones.

For example, the membership of `st_npc_ossian-pike` in `st_faction_saltglass-syndicate` is hidden until session source progress reaches milestone `6`:

```json
{
  "fromId": "st_npc_ossian-pike",
  "id": "r1",
  "kind": "member_of",
  "reveal": {
    "at": 6,
    "sourceId": "sessions"
  },
  "toId": "st_faction_saltglass-syndicate"
}
```

```mermaid
graph LR
    Ossian[""st_npc_ossian-pike""] -->|""kind: member_of (reveal at: 6)""| Syndicate[""st_faction_saltglass-syndicate""]
    Marta[""st_npc_marta-brine""] -->|""kind: ally""| Ossian
```

Sources: [starter-worlds/gloamreach-campaign/relations.json:1-21](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/gloamreach-campaign/relations.json#L1-L21)

---

## Sample Pages and Markdown Structure

Pages in the Gloamreach campaign follow Worldloom's standard Markdown frontmatter format, augmented by starter-specific fields and wiki directives.

### NPC Example: Captain Rook
The NPC page for `captain-rook.md` utilizes frontmatter fields (`role`, `attitude`, `location`), an `{{infobox}}` widget, and a spoiler container restricted to session 3 [starter-worlds/gloamreach-campaign/pages/npc/captain-rook.md:1-23](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/gloamreach-campaign/pages/npc/captain-rook.md#L1-L23).

```markdown
---
id: st_npc_captain-rook
type: npc
title: Captain Rook
slug: captain-rook
aliases: []
status: draft
appliesTo: all
fields:
  role: Rival captain
  attitude: hostile
  location: Brinemouth
createdAt: 2026-01-01T00:00:00.000Z
updatedAt: 2026-01-01T00:00:00.000Z
---

{{infobox}}

A swaggering privateer who shadows the party.

:::spoiler{src="sessions" at=3}
Rook is seen leaving the lighthouse at night.
:::
```

### Session Log Example
Session logs chronicle the campaign history, utilizing wikilinks (`[[...]]`) to connect sessions to locations, NPCs, and quest items [starter-worlds/gloamreach-campaign/pages/session-log/session-1-arrival-in-brinemouth.md:1-21](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/gloamreach-campaign/pages/session-log/session-1-arrival-in-brinemouth.md#L1-L21).

```markdown
---
id: st_session-log_session-1-arrival-in-brinemouth
type: session-log
title: "Session 1: Arrival in Brinemouth"
slug: session-1-arrival-in-brinemouth
aliases: []
status: complete
appliesTo: all
fields:
  session: 1
createdAt: 2026-01-01T00:00:00.000Z
updatedAt: 2026-01-01T00:00:00.000Z
---

## Recap

The party arrives at [[The Drowned Bell Inn]] and meets [[Marta Brine]].

## Loose threads

- Who stole the [[The Missing Ledger]]?
```

Sources: [starter-worlds/gloamreach-campaign/pages/npc/captain-rook.md:1-23](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/gloamreach-campaign/pages/npc/captain-rook.md#L1-L23), [starter-worlds/gloamreach-campaign/pages/session-log/session-1-arrival-in-brinemouth.md:1-21](https://github.com/reeper316099/Worldloom/blob/main/starter-worlds/gloamreach-campaign/pages/session-log/session-1-arrival-in-brinemouth.md#L1-L21)
