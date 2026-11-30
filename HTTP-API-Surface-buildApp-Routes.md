# HTTP API Surface (buildApp Routes)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [go/internal/server/app.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/app.go)
- [go/internal/server/assets.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/assets.go)
- [go/internal/server/errors.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/errors.go)
- [go/internal/server/folders.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders.go)
- [go/internal/server/locale.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/locale.go)
- [go/internal/ui/ui.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/ui/ui.go)

</details>



## Purpose and Scope
This page details the implementation of the HTTP API server in Worldloom's Go backend, centered around `App` and `buildApp` logic located in [go/internal/server/app.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/app.go). It covers server initialization, the request middleware stack, timing-safe bearer token authentication (with specialized query-token exceptions for SSE and media streams), Content Security Policy (CSP) enforcement, centralized error handling ([go/internal/server/errors.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/errors.go)), validation, and static asset delivery ([go/internal/server/assets.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/assets.go), [go/internal/ui/ui.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/ui/ui.go)).

Sources: [go/internal/server/app.go:1-213](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/app.go#L1-L213), [go/internal/server/errors.go:1-23](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/errors.go#L1-L23), [go/internal/server/assets.go:1-117](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/assets.go#L1-L117), [go/internal/ui/ui.go:1-22](https://github.com/reeper316099/Worldloom/blob/main/go/internal/ui/ui.go#L1-L22)

---

## Server Bootstrap and Middleware Stack

The server is initialized via `NewApp()`, which configures an HTTP handler using `http.ServeMux` and subscribes to the world manager's event stream [go/internal/server/app.go:73-78](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/app.go#L73-L78).

Every request passing through `ServeHTTP` encounters a sequence of security headers, authentication checks, and logging hooks [go/internal/server/app.go:157-192](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/app.go#L157-L192):
1. **Request ID and Security Headers**: Assigns an `X-Request-Id` and injects hardening headers (`X-Content-Type-Options: nosniff`, `Cache-Control: no-store`, `Referrer-Policy: no-referrer`) [go/internal/server/app.go:159-165](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/app.go#L159-L165).
2. **Health Check Bypass**: Requests to `/healthz` return immediately with status `200` [go/internal/server/app.go:173-176](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/app.go#L173-L176).
3. **Static UI Serving**: Non-API routes (`!strings.HasPrefix(p, "/api/")`) with `GET` or `HEAD` methods are routed to static asset handlers if static file systems are available [go/internal/server/app.go:177-182](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/app.go#L177-L182).
4. **Token Authentication**: All `/api/` routes enforce strict bearer token validation [go/internal/server/app.go:183-186](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/app.go#L183-L186).
5. **Response Logging**: An `onResponse` defer block records request duration, status code, method, and route pattern [go/internal/server/app.go:167-171](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/app.go#L167-L171).

```mermaid
graph TD
    sub["go/internal/server/app.go"] --> req["ServeHTTP"]
    req --> health{{"p === /healthz"}}
    health -->|Yes| ok["Return 200 OK"]
    health -->|No| isApi{{"HasPrefix(p, /api/)"}}
    isApi -->|No| static["serveStatic (UI Shell)"]
    isApi -->|Yes| auth["authorized(r)"]
    auth -->|Fail| unauth["401 Unauthorized"]
    auth -->|Pass| mux["mux.ServeHTTP"]
    mux --> resp["Response & Logging (statusWriter)"]

    style sub fill:none,stroke:#000,stroke-width:1px
    style req fill:none,stroke:#000,stroke-width:1px
    style health fill:none,stroke:#000,stroke-width:1px
    style ok fill:none,stroke:#000,stroke-width:1px
    style isApi fill:none,stroke:#000,stroke-width:1px
    style static fill:none,stroke:#000,stroke-width:1px
    style auth fill:none,stroke:#000,stroke-width:1px
    style unauth fill:none,stroke:#000,stroke-width:1px
    style mux fill:none,stroke:#000,stroke-width:1px
    style resp fill:none,stroke:#000,stroke-width:1px
```
*Figure 1: Request execution lifecycle and middleware flow in Go backend.*

Sources: [go/internal/server/app.go:157-192](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/app.go#L157-L192)

---

## Authentication & Authorization Model

Worldloom enforces strict token-based authentication on all data routes.

### Bearer Token Verification
By default, incoming requests must supply an `Authorization` header containing a Bearer token [go/internal/server/app.go:196-200](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/app.go#L196-L200). To prevent timing attacks, token comparison uses a constant-time check via `subtle.ConstantTimeCompare()` on byte slices of equal length [go/internal/server/app.go:205](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/app.go#L205). Requests failing this check return a `401 Unauthorized` error [go/internal/server/app.go:183-186](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/app.go#L183-L186).

### Special Exceptions (`EventSource` and Assets)
Browser native `EventSource` (Server-Sent Events) and `<img>` tags cannot supply custom HTTP headers. To accommodate this, GET requests matching `/(events|events/poll|assets/[^/]+)$` are permitted to pass an access token via the `access_token` query parameter [go/internal/server/app.go:194-204](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/app.go#L194-L204).

Sources: [go/internal/server/app.go:183-206](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/app.go#L183-L206)

---

## Error Handling & Validation

Fastify/Express-style error handling is replaced in Go by centralized error writing in `writeError`, which catches and formats domain exceptions into consistent JSON error envelopes [go/internal/server/app.go:128-151](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/app.go#L128-L151).

```mermaid
graph TD
    err["Error Thrown in Handler"] --> checkAe{{"errors.As(err, &APIError)"}}
    checkAe -->|Yes| mapAe["Extract status, code, message, details"]
    checkAe -->|No| checkVe{{"errors.As(err, &ValidationError)"}}
    checkVe -->|Yes| mapVe["Status 400, code bad_request, path/message details"]
    checkVe -->|No| checkMbe{{"errors.As(err, &MaxBytesError)"}}
    checkMbe -->|Yes| mapMbe["Status 413, code bad_request, Request body too large"]
    checkMbe -->|No| mapInternal["Status 500, code internal, internal error"]
    
    mapAe --> send["writeJSON(w, status, { error: { code, message, requestId, details } })"]
    mapVe --> send
    mapMbe --> send
    mapInternal --> send

    style err fill:none,stroke:#000,stroke-width:1px
    style checkAe fill:none,stroke:#000,stroke-width:1px
    style mapAe fill:none,stroke:#000,stroke-width:1px
    style checkVe fill:none,stroke:#000,stroke-width:1px
    style mapVe fill:none,stroke:#000,stroke-width:1px
    style checkMbe fill:none,stroke:#000,stroke-width:1px
    style mapMbe fill:none,stroke:#000,stroke-width:1px
    style mapInternal fill:none,stroke:#000,stroke-width:1px
    style send fill:none,stroke:#000,stroke-width:1px
```
*Figure 2: Centralized error translation flow in `app.go` and `errors.go`.*

### Error Definitions
[go/internal/server/errors.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/errors.go) defines `APIError`, along with helper constructors like `notFound()`, `badRequest()`, and `conflict()`:
* `APIError`: Contains HTTP `Status`, error `Code`, `Message`, and optional `Details` [go/internal/server/errors.go:8-13](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/errors.go#L8-L13).
* `ValidationError`: Emitted during store or folder validation, mapping to a `400 Bad Request` response [go/internal/server/app.go:137-138](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/app.go#L137-L138).

Sources: [go/internal/server/app.go:128-155](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/app.go#L128-L155), [go/internal/server/errors.go:1-22](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/errors.go#L1-L22)

---

## Static Serving and Content Security Policy (CSP)

When a static file system is provided (`AppOptions.Static`), the server serves the embedded web UI (from [go/internal/ui/ui.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/ui/ui.go)) same-origin [go/internal/server/app.go:37](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/app.go#L37), [go/internal/server/app.go:177-181](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/app.go#L177-L181).

### Security Posture & CSP
To protect the web application from cross-site scripting and unauthorized data exfiltration, the server applies `AppCSP` [go/internal/server/app.go:26-27](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/app.go#L26-L27):

```go
const AppCSP = "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob:; font-src 'self' data:; connect-src 'self'; object-src 'none'; base-uri 'none'; form-action 'none'; frame-ancestors 'none'"
```

Sources: [go/internal/server/app.go:26-38](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/app.go#L26-L38), [go/internal/ui/ui.go:1-22](https://github.com/reeper316099/Worldloom/blob/main/go/internal/ui/ui.go#L1-L22)

---

## Asset Storage and Processing

[go/internal/server/assets.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/assets.go) provides endpoints and utility functions for uploading and serving media assets (images, SVGs). Asset handlers enforce strict validation rules:
* **Size Limitations**: Uploads are restricted by `MaxAssetBytes` (10 MB) [go/internal/server/assets.go:15](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/assets.go#L15).
* **MIME Sniffing**: Binary buffers are inspected (`sniff()`) to verify PNG, JPEG, GIF, or WebP headers [go/internal/server/assets.go:26-38](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/assets.go#L26-L38).
* **SVG Sanitization**: SVG uploads are subjected to `assertSafeSvg()`, rejecting scripts, foreign objects, external references, and event handlers [go/internal/server/assets.go:40-57](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/assets.go#L40-L57).
* **Storage**: Validated assets are written atomically using content-hashed filenames (`{hash}.{ext}`) via `jsonstore.AtomicWrite` [go/internal/server/assets.go:59-87](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/assets.go#L59-L87).

Sources: [go/internal/server/assets.go:1-117](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/assets.go#L1-L117)

---
