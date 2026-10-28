<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/server/src/lorekeeper.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/lorekeeper.ts)
- [packages/server/test/lorekeeper.test.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/lorekeeper.test.ts)

</details>



## Purpose and Scope

This page documents the Lorekeeper progress integration implemented in `packages/server/src/lorekeeper.ts`. The Lorekeeper Progress Link provides an optional, read-only bridge to a sibling "Lorekeeper" local tracker application. Designed with a strict security posture, it is disabled by default, strictly loopback-constrained, and handles per-source progress synchronization for world tracking and spoiler management.

Sources: [packages/server/src/lorekeeper.ts:4-9](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/lorekeeper.ts#L4-L9)

---

## Security Architecture and Loopback Enforcement

The core security guarantee of the integration is that Worldloom initiates outbound HTTP requests *exclusively* to local loopback endpoints. This prevents data exfiltration or unauthorized remote connections.

The function `assertLoopback(raw: string)` validates the configured base URL before any network interaction occurs [packages/server/src/lorekeeper.ts:12-27](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/lorekeeper.ts#L12-L27):
* **Protocol Check**: Must be strictly `http:` (no `https:` or other protocols) [packages/server/src/lorekeeper.ts:20](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/lorekeeper.ts#L20).
* **Credentials Prohibition**: Usernames and passwords are disallowed in the URL [packages/server/src/lorekeeper.ts:20](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/lorekeeper.ts#L20).
* **Hostname Restrictions**: The hostname must resolve precisely to `127.0.0.1`, `localhost`, or `::1` (after stripping IPv6 brackets) [packages/server/src/lorekeeper.ts:19-20](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/lorekeeper.ts#L19-L20).
* **Sanitization**: Pathnames, query parameters, and hashes are stripped, leaving only the origin [packages/server/src/lorekeeper.ts:23-25](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/lorekeeper.ts#L23-L25).

```mermaid
graph TD
    A["User Configured URL"] --> B["assertLoopback(raw)"]
    B --> C{"Protocol is http:?"}
    C -- No --> D["Throw badRequest Error"]
    C -- Yes --> E{"No Credentials & Host in [127.0.0.1, localhost, ::1]?"}
    E -- No --> D
    E -- Yes --> F["Return Sanitized URL Origin"]
```
*Sources: [packages/server/src/lorekeeper.ts:12-27](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/lorekeeper.ts#L12-L27), [packages/server/test/lorekeeper.test.ts:48-53](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/lorekeeper.test.ts#L48-L53)*

---

## Client Implementation and Data Models

The `LorekeeperClient` class encapsulates communication with the local Lorekeeper API [packages/server/src/lorekeeper.ts:37-72](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/lorekeeper.ts#L37-L72). 

### Key Classes and Functions

| Symbol | File Path | Role |
| :--- | :--- | :--- |
| `LorekeeperConfig` | `packages/server/src/lorekeeper.ts` | Interface holding `enabled`, `baseUrl`, and `token` [packages/server/src/lorekeeper.ts:8](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/lorekeeper.ts#L8) |
| `DEFAULT_LOREKEEPER` | `packages/server/src/lorekeeper.ts` | Default configuration state (`enabled: false`) [packages/server/src/lorekeeper.ts:9](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/lorekeeper.ts#L9) |
| `assertLoopback` | `packages/server/src/lorekeeper.ts` | Validates that a string URL points exclusively to local loopback [packages/server/src/lorekeeper.ts:12-27](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/lorekeeper.ts#L12-L27) |
| `LorekeeperClient` | `packages/server/src/lorekeeper.ts` | Client handling API queries, Bearer tokens, and error mapping [packages/server/src/lorekeeper.ts:37-72](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/lorekeeper.ts#L37-L72) |
| `progressOf` | `packages/server/src/lorekeeper.ts` | Calculates the current numeric unit position or completion state for spoilers [packages/server/src/lorekeeper.ts:80-84](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/lorekeeper.ts#L80-L84) |

### Error Handling & Validation
The client enforces strict safety guarantees during requests:
* **Timeouts**: Requests timeout after 5 seconds via `AbortSignal.timeout(5000)` [packages/server/src/lorekeeper.ts:47](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/lorekeeper.ts#L47).
* **Redirects**: Redirection attempts are rejected (`redirect: 'error'`) [packages/server/src/lorekeeper.ts:47](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/lorekeeper.ts#L47).
* **Zod Parsing**: Responses are validated against `EntrySchema` and `ListSchema` using `safeParse` to prevent malformed payload exploitation [packages/server/src/lorekeeper.ts:29-34, 55-56](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/lorekeeper.ts#L29-L34).
* **Mapped Error Codes**: Throws structured `ApiError` instances for `lorekeeper_unreachable`, `lorekeeper_unauthorized`, `lorekeeper_not_found`, and `lorekeeper_incompatible` [packages/server/src/lorekeeper.ts:50-56](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/lorekeeper.ts#L50-L56).

```mermaid
graph TD
    sub-graph-code["Code Entity Space"]
    A["LorekeeperClient.get()"] --> B["assertLoopland()"]
    B --> C["doFetch() with AbortSignal.timeout(5000)"]
    C --> D{"Response Status OK?"}
    D -- 401 --> E["Throw lorekeeper_unauthorized"]
    D -- 404 --> F["Throw lorekeeper_not_found"]
    D -- Other Error --> G["Throw lorekeeper_unreachable / lorekeeper_error"]
    D -- 200 OK --> H["schema.safeParse()"]
    H -- Invalid --> I["Throw lorekeeper_incompatible"]
    H -- Valid --> J["Return Parsed Data"]
```
*Sources: [packages/server/src/lorekeeper.ts:37-58]*

---

## Settings and Integration API Workflow

The integration exposes settings endpoints allowing users to enable or disable the bridge, test the connection status, search entries, and synchronize progress across sources.

* **Default State**: The feature is disabled out-of-the-box (`enabled: false`) [packages/server/src/lorekeeper.ts:9](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/lorekeeper.ts#L9).
* **Token Redirection**: Tokens are stored securely and never echoed back in full to client settings requests (returned as `hasToken: true` boolean flags instead) [packages/server/test/lorekeeper.test.ts:70-73](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/lorekeeper.test.ts#L70-L73).
* **Search & Summarization**: Entries retrieved from Lorekeeper are mapped using `summarize` to extract identifiers, titles, libraries, statuses, and consumption progress [packages/server/src/lorekeeper.ts:65-77](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/lorekeeper.ts#L65-L77).

Sources: [packages/server/src/lorekeeper.ts:60-84](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/lorekeeper.ts#L60-L84), [packages/server/test/lorekeeper.test.ts:55-105](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/lorekeeper.test.ts#L55-L105)
