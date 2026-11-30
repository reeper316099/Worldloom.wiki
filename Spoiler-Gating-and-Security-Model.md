# Spoiler Gating & Security Model

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/reeper316099/Worldloom/blob/main/README.md)
- [docs/SECURITY.md](https://github.com/reeper316099/Worldloom/blob/main/docs/SECURITY.md)
- [docs/SPOILERS.md](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md)
- [package-lock.json](https://github.com/reeper316099/Worldloom/blob/main/package-lock.json)

</details>



## Purpose and Scope
This page provides a high-level overview of the server-side spoiler/visibility architecture and the local security posture of Worldloom. Worldloom is built around a strict "spoilers as a privacy boundary" model [docs/SECURITY.md:10-10](https://github.com/reeper316099/Worldloom/blob/main/docs/SECURITY.md#L10) where content gating and filtering are enforced directly by the Go server API rather than relying on client-side CSS or UI hiding [docs/SPOILERS.md:10-10](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L10). 

For comprehensive technical details, consult the following child pages:
- **[Visibility, Progress and Reveals](Visibility-Progress-and-Reveals)** — Deep dive into visibility rule evaluation in [go/internal/server/visibility.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/visibility.go) and [go/internal/shared/reveal.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/reveal.go), viewer contexts (`author`, `reader`, `player`), progress tracking per source, arcs, checkpoints, implied floors, and reveal overrides [docs/SPOILERS.md:1-8](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L1-L8).
- **[Leak Testing and Enforcement](Leak-Testing-and-Enforcement)** — Details on route-walking test suites ([go/internal/server/leaks_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/leaks_test.go)), response filtering guarantees, and automated regression protection against data leaks [docs/SPOILERS.md:9-18](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L9-L18).
- **[World Encryption and At-Rest Security](World-Encryption-and-At-Rest-Security)** — Technical coverage of [go/internal/server/cryptoworld.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/cryptoworld.go), jsonstore codecs, passphrase lifecycle, key derivation, Content Security Policy (CSP) headers, and bearer-token authentication [docs/SECURITY.md:3-14](https://github.com/reeper316099/Worldloom/blob/main/docs/SECURITY.md#L3-L14).

---

## 3.1 Visibility, Progress and Reveals

Worldloom manages narrative progression and spoiler boundaries through a centralized evaluation engine [docs/SPOILERS.md:1-8](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L1-L8). Viewers operate under distinct modes:
- **Author Mode**: Bypasses all restrictions, exposing metadata, history, and unredacted text [docs/SPOILERS.md:7-7](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L7), [docs/SPOILERS.md:10-10](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L10).
- **Reader Mode**: Applies progress metrics, revealing content incrementally based on active sources, arcs, and checkpoints [docs/SPOILERS.md:4-8](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L4-L8).
- **Player View**: Extends reader mode by filtering out `dmOnly` pages and Dungeon Master (`:::dm`) blocks [docs/SPOILERS.md:7-7](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L7).

Content items and pages are guarded by explicit `Reveal` structures (source range or arc triggers) [docs/SPOILERS.md:5-5](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L5). When a user requests a page view, the server evaluates these gates against the user's recorded progress, stripping out unauthorized prose, masking titles if `hideTitles` is enabled, and returning placeholder structures for gated content [docs/SPOILERS.md:10-10](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L10).

```mermaid
graph TD
  ClientReq["Client API Request (/pages/:slug)"] --> API["Go Server Router"]
  API --> VisibilityEngine["visibility.go (Evaluate Viewer Progress)"]
  VisibilityEngine -->|Author Mode| Unfiltered["Unfiltered PageView (PageScreen.tsx)"]
  VisibilityEngine -->|Reader/Player Mode| Gated["Gated/Redacted Response"]
  Gated --> CheckHideTitles["Settings: hideTitles Check"]
  CheckHideTitles --> FinalResponse["Sanitized Payload Delivered"]
```

Sources: [docs/SPOILERS.md:1-8](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L1-L8)

For details on progress computation, implied floors, and per-source overrides, see [Visibility, Progress and Reveals](Visibility-Progress-and-Reveals).

Sources: [docs/SPOILERS.md:1-8](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L1-L8), [docs/SECURITY.md:10-10](https://github.com/reeper316099/Worldloom/blob/main/docs/SECURITY.md#L10)

---

## 3.2 Leak Testing and Enforcement

To ensure that confidential or gated lore never escapes to unauthorized viewers, Worldloom employs rigorous automated enforcement and testing strategies [docs/SPOILERS.md:9-18](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L9-L18). The server-side API strictly removes withheld content from JSON payloads rather than hiding them via front-end stylesheets [docs/SPOILERS.md:10-10](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L10). 

Automated test suites instantiate demo worlds with minimal progress and active title-hiding settings, walking every registered `GET` route across all pages, search endpoints, and visual metadata maps to verify that no secret strings leak [docs/SPOILERS.md:14-16](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L14-L16). Any addition of a new unclassified route or regression in filtering causes automated build failures [docs/SPOILERS.md:15-15](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L15).

```mermaid
graph TD
  RouteWalk["leaks_test.go (Route-Walking Suite)"] --> InvokeGET["Request All GET Endpoints"]
  InvokeGET --> CheckPayload["Inspect JSON/HTML Response"]
  CheckPayload --> ContainsGated{"Contains Gated Strings?"}
  ContainsGated -->|Yes| FailBuild["Fail Test Suite / Build"]
  ContainsGated -->|No| Pass["Route Security Verified"]
```

Sources: [docs/SPOILERS.md:9-18](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L9-L18), [docs/SECURITY.md:5-9](https://github.com/reeper316099/Worldloom/blob/main/docs/SECURITY.md#L5-L9)

For details on automated test coverage and route classification tables, see [Leak Testing and Enforcement](Leak-Testing-and-Enforcement).

Sources: [docs/SPOILERS.md:9-18](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md#L9-L18), [docs/SECURITY.md:5-9](https://github.com/reeper316099/Worldloom/blob/main/docs/SECURITY.md#L5-L9)

---

## 3.3 World Encryption and At-Rest Security

At the desktop and local infrastructure layer, Worldloom implements a defense-in-depth posture [docs/SECURITY.md:3-14](https://github.com/reeper316099/Worldloom/blob/main/docs/SECURITY.md#L3-L14). The backend binds exclusively to local loopback addresses (`127.0.0.1`) on ephemeral ports [docs/SECURITY.md:5-5](https://github.com/reeper316099/Worldloom/blob/main/docs/SECURITY.md#L5). Communication between the Wails desktop shell and the local server is secured via a per-launch random bearer token, with strict process isolation and asset handlers [docs/SECURITY.md:4-5](https://github.com/reeper316099/Worldloom/blob/main/docs/SECURITY.md#L4-L5).

For sensitive lore, users can opt-in to encryption-at-rest per world [docs/SECURITY.md:14-14](https://github.com/reeper316099/Worldloom/blob/main/docs/SECURITY.md#L14). Worldloom uses `cryptoworld.go` alongside the `jsonstore` codec architecture to transparently wrap data keys using scrypt-derived keys and AES-256-GCM encryption [docs/SECURITY.md:14-14](https://github.com/reeper316099/Worldloom/blob/main/docs/SECURITY.md#L14).

For details on passphrase handling, key derivation, and storage codecs, see [World Encryption and At-Rest Security](World-Encryption-and-At-Rest-Security).

Sources: [docs/SECURITY.md:3-14](https://github.com/reeper316099/Worldloom/blob/main/docs/SECURITY.md#L3-L14)

---
