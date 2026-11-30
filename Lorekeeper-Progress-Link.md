# Lorekeeper Progress Link

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [go/internal/server/lorekeeper.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper.go)
- [go/internal/server/lorekeeper_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper_test.go)

</details>



## Purpose and Scope

This page documents the Lorekeeper progress integration implemented in [go/internal/server/lorekeeper.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper.go). The Lorekeeper Progress Link provides an optional, read-only bridge to a sibling "Lorekeeper" local tracker application. Designed with a strict security posture, it is disabled by default, strictly loopback-constrained, and handles per-source progress synchronization for world tracking and spoiler management.

Sources: [go/internal/server/lorekeeper.go:14-20](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper.go#L14-L20)

---

## Security Architecture and Loopback Enforcement

The core security guarantee of the integration is that Worldloom initiates outbound HTTP requests *exclusively* to local loopback endpoints. This prevents data exfiltration or unauthorized remote connections.

The function `assertLoopback(raw string)` validates the configured base URL before any network interaction occurs [go/internal/server/lorekeeper.go:25-35](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper.go#L25-L35):
* **Protocol Check**: Must be strictly `http:` (no `https:` or other protocols) [go/internal/server/lorekeeper.go:31](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper.go#L31).
* **Credentials Prohibition**: Usernames and passwords are disallowed in the URL [go/internal/server/lorekeeper.go:31](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper.go#L31).
* **Hostname Restrictions**: The hostname must resolve precisely to `127.0.0.1`, `localhost`, or `::1` (after stripping IPv6 brackets) [go/internal/server/lorekeeper.go:30-33](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper.go#L30-L33).
* **Sanitization**: Pathnames, query parameters, and hashes are stripped, returning a sanitized `url.URL` [go/internal/server/lorekeeper.go:34](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper.go#L34).

Title: Loopback Validation Flow
```mermaid
graph TD
    A["User Configured URL"] --> B["assertLoopback(raw)"]
    B --> C{"Protocol is http:?"}
    C -- No --> D["Throw badRequest Error"]
    C -- Yes --> E{"No Credentials & Host in [127.0.0.1, localhost, ::1]?"}
    E -- No --> D
    E -- Yes --> F["Return Sanitized URL Origin"]
```
Sources: [go/internal/server/lorekeeper.go:25-35](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper.go#L25-L35), [go/internal/server/lorekeeper_test.go:13-24](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper_test.go#L13-L24)

---

## Client Implementation and Data Models

The `LorekeeperClient` struct encapsulates communication with the local Lorekeeper API [go/internal/server/lorekeeper.go:37-47](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper.go#L37-L47). 

### Key Symbols and Functions

| Symbol | File Path | Role |
| :--- | :--- | :--- |
| `LorekeeperConfig` | [go/internal/server/lorekeeper.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper.go) | Struct holding `Enabled`, `BaseURL`, and `Token` [go/internal/server/lorekeeper.go:16-20](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper.go#L16-L20) |
| `DefaultLorekeeper` | [go/internal/server/lorekeeper.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper.go) | Default configuration state (`BaseURL: "http://127.0.0.1:4317"`, `Enabled: false`) [go/internal/server/lorekeeper.go:22](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper.go#L22) |
| `assertLoopback` | [go/internal/server/lorekeeper.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper.go) | Validates that a string URL points exclusively to local loopback [go/internal/server/lorekeeper.go:25-35](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper.go#L25-L35) |
| `LorekeeperClient` | [go/internal/server/lorekeeper.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper.go) | Client handling API queries, Bearer tokens, and error mapping [go/internal/server/lorekeeper.go:37-47](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper.go#L37-L47) |
| `progressOf` | [go/internal/server/lorekeeper.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper.go) | Calculates the current numeric unit position or completion state for spoilers [go/internal/server/lorekeeper.go:192-205](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper.go#L192-L205) |

### Error Handling and Request Validation
The client enforces strict safety guarantees during HTTP requests:
* **Timeouts**: Requests timeout after 5 seconds via `net.Dialer` and `http.Client` timeouts [go/internal/server/lorekeeper.go:43-45](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper.go#L43-L45).
* **Redirects**: Redirection attempts are explicitly refused (`CheckRedirect` returns an error) [go/internal/server/lorekeeper.go:46](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper.go#L46).
* **Mapped Error Codes**: Throws structured `APIError` instances for `lorekeeper_unreachable`, `lorekeeper_unauthorized`, `lorekeeper_not_found`, and `lorekeeper_incompatible` [go/internal/server/lorekeeper.go:68-87](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper.go#L68-L87).

Title: Lorekeeper Client Request Pipeline
```mermaid
graph TD
    subgraph code["Code Entity Space"]
    A["LorekeeperClient.get()"] --> B["assertLoopback()"]
    B --> C["http.Client.Do(req) with 5s Timeout"]
    C --> D{"Response Status OK?"}
    D -- 401 --> E["Throw lorekeeper_unauthorized"]
    D -- 404 --> F["Throw lorekeeper_not_found"]
    D -- Other Error --> G["Throw lorekeeper_unreachable / lorekeeper_error"]
    D -- 200 OK --> H["json.NewDecoder().Decode()"]
    H -- Invalid --> I["Throw lorekeeper_incompatible"]
    H -- Valid --> J["Return Parsed Data"]

    end
```
Sources: [go/internal/server/lorekeeper.go:37-87](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper.go#L37-L87)

---

## Settings and Integration API Workflow

The integration exposes settings endpoints allowing users to enable or disable the bridge, test the connection status, search entries, and synchronize progress across sources.

* **Default State**: The feature is disabled out-of-the-box (`Enabled: false`) [go/internal/server/lorekeeper.go:16-20](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper.go#L16-L20).
* **Token Redirection**: Tokens are stored securely and never echoed back in full to client settings requests (returned as `hasToken: true` boolean flags instead) [go/internal/server/lorekeeper_test.go:87-94](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper_test.go#L87-L94).
* **Search & Summarization**: Entries retrieved from Lorekeeper are mapped using `summarize` to extract identifiers, titles, libraries, statuses, and consumption progress [go/internal/server/lorekeeper.go:177-189](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper.go#L177-L189).

Sources: [go/internal/server/lorekeeper.go:122-189](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper.go#L122-L189), [go/internal/server/lorekeeper_test.go:26-159](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/lorekeeper_test.go#L26-L159)

---
