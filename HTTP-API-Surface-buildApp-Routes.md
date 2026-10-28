<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/DATA_FORMAT.md](https://github.com/reeper316099/Worldloom/blob/main/docs/DATA_FORMAT.md)
- [packages/server/src/app.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/app.ts)
- [packages/server/src/assets.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/assets.ts)
- [packages/server/src/errors.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/errors.ts)
- [packages/server/src/infobox.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/infobox.ts)
- [packages/server/test/static.test.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/static.test.ts)

</details>



## Purpose and Scope
This page details the implementation of the Fastify-based HTTP API server in Worldloom, centered around `buildApp` located in `[packages/server/src/app.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/app.ts).` It covers server initialization, the request middleware stack, timing-safe bearer token authentication (with specialized query-token exceptions for SSE and media streams), Content Security Policy (CSP) enforcement, centralized error handling, Zod payload validation, and static asset delivery.

Sources: `[packages/server/src/app.ts:1-109](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/app.ts#L1-L109)`, `[packages/server/test/static.test.ts:1-33](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/static.test.ts#L1-L33)`

---

## Server Bootstrap and Middleware Stack

The server is initialized via `buildApp()`, which configures a Fastify instance with custom body limits, keep-alive timeouts, and request ID generation using cryptographic hex strings `[packages/server/src/app.ts:45-46](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/app.ts#L45-L46).`

Every request passing through `buildApp` encounters a sequence of hooks and content type parsers:
1. **Route Table Collection**: An `onRoute` hook populates an internal `routeTable` array (excluding `HEAD` and `OPTIONS`) attached to the `FastifyInstance` `[packages/server/src/app.ts:48-50](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/app.ts#L48-L50).`
2. **Content Type Parsers**: Custom binary parsers handle image and octet-stream uploads up to `MAX_ASSET_BYTES + 1024` `[packages/server/src/app.ts:52](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/app.ts#L52)`.
3. **`onRequest` Security Hook**: Injects standard hardening headers (`X-Content-Type-Options: nosniff`, `Cache-Control: no-store`, `Referrer-Policy: no-referrer`) and enforces authentication `[packages/server/src/app.ts:54-64](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/app.ts#L54-L64)`.
4. **`onResponse` Logging Hook**: Emits structured log events containing the request ID, HTTP method, matched route, status code, and elapsed time (`ms`) `[packages/server/src/app.ts:65-67](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/app.ts#L65-L67)`.

```mermaid
graph TD
    sub5["packages/server/src/app.ts"]
    sub5 --> req["onRequest"]
    req --> skip{{"url === /healthz or staticDir API check"}}
    skip -->|Pass| auth["Bearer Token Validation"]
    auth --> timing["crypto.timingSafeEqual"]
    timing --> handler["Route Handler / Static UI"]
    handler --> resp["onResponse (Logging)"]

    style sub5 fill:none,stroke:#000,stroke-width:1px
    style req fill:none,stroke:#000,stroke-width:1px
    style skip fill:none,stroke:#000,stroke-width:1px
    style auth fill:none,stroke:#000,stroke-width:1px
    style timing fill:none,stroke:#000,stroke-width:1px
    style handler fill:none,stroke:#000,stroke-width:1px
    style resp fill:none,stroke:#000,stroke-width:1px
```
*Figure 1: Request execution lifecycle and middleware flow.*

Sources: `[packages/server/src/app.ts:45-67](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/app.ts#L45-L67)`

---

## Authentication & Authorization Model

Worldloom enforces strict token-based authentication on all data routes. 

### Bearer Token Verification
By default, incoming requests must supply an `Authorization` header containing a Bearer token `[packages/server/src/app.ts:59](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/app.ts#L59)`. To prevent timing attacks, token comparison uses a constant-time check via `crypto.timingSafeEqual()` on buffers of equal length `[packages/server/src/app.ts:62-63](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/app.ts#L62-L63)`. Requests failing this check throw an `ApiError` with status code `401` `[packages/server/src/app.ts:63](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/app.ts#L63)`.

### Special Exceptions (`EventSource` and Assets)
Browser native `EventSource` (Server-Sent Events) and `<img>` tags cannot supply custom HTTP headers. To accommodate this, GET requests matching `/events` or `/assets/[^/]+$` are permitted to pass an access token via the `access_token` query parameter `[packages/server/src/app.ts:61](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/app.ts#L61)`.

### Viewer Modes (`ModeQ`)
Query parameters are validated using `ModeQ`, which parses reader versus author contexts, optional player targeting, and continuity specifiers `[packages/server/src/app.ts:31-35](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/app.ts#L31-L35)`. Mutations or administrative actions call `authorOnly()`, rejecting requests where `mode !== 'author'` with a `403` error `[packages/server/src/app.ts:99-101](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/app.ts#L99-L101)`.

Sources: `[packages/server/src/app.ts:31-35]`, `[packages/server/src/app.ts:59-64]`, `[packages/server/src/app.ts:99-101](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/app.ts#L99-L101)`

---

## Error Handling & Zod Validation

Fastify's error handling is centralized through `app.setErrorHandler()`, which catches and formats domain exceptions into consistent JSON error envelopes `[packages/server/src/app.ts:68-75](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/app.ts#L68-L75)`.

```mermaid
graph TD
    err["Error Thrown"] --> checkApi{{"err instanceof ApiError"}}
    checkApi -->|Yes| mapApi["Extract status, code, message, details"]
    checkApi -->|No| checkZod{{"err instanceof ZodError"}}
    checkZod -->|Yes| mapZod["Status 400, code bad_request"]
    checkZod -->|No| checkFastify{{"err.statusCode < 500"}}
    checkFastify -->|Yes| mapFastify["Use err.statusCode and message"]
    checkFastify -->|No| mapInternal["Status 500, code internal"]
    
    mapApi --> send["reply.status(status).send({ error: { code, message, requestId, details } })"]
    mapZod --> send
    mapFastify --> send
    mapInternal --> send

    style err fill:none,stroke:#000,stroke-width:1px
    style checkApi fill:none,stroke:#000,stroke-width:1px
    style mapApi fill:none,stroke:#000,stroke-width:1px
    style checkZod fill:none,stroke:#000,stroke-width:1px
    style mapZod fill:none,stroke:#000,stroke-width:1px
    style checkFastify fill:none,stroke:#000,stroke-width:1px
    style mapFastify fill:none,stroke:#000,stroke-width:1px
    style mapInternal fill:none,stroke:#000,stroke-width:1px
    style send fill:none,stroke:#000,stroke-width:1px
```
*Figure 2: Centralized error translation flow in `app.ts`.*

### Zod Validation Helper
Payloads and parameters are validated using the helper function `parse()`, which executes Zod schema validation and formats failures into a `400 Bad Request` containing detailed issues with dot-notation paths `[packages/server/src/app.ts:37-41](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/app.ts#L37-L41)`:

```typescript
function parse<S extends z.ZodTypeAny>(schema: S, data: unknown): z.infer<S> {
  const r = schema.safeParse(data);
  if (!r.success) throw badRequest('validation failed', r.error.issues.map((i) => ({ path: i.path.join('.'), message: i.message })));
  return r.data;
}
```

Sources: `[packages/server/src/app.ts:37-41]`, `[packages/server/src/app.ts:68-75]`, `[packages/server/src/errors.ts:1-13](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/errors.ts#L1-L13)`

---

## Static Serving and Content Security Policy (CSP)

When `staticDir` is supplied in `AppOptions`, the server mounts a catch-all route `/*` that serves the built React user interface same-origin [packages/server/src/app.ts:25](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/app.ts#L25), [packages/server/src/app.ts:81-93](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/app.ts#L81-L93).

### Security Posture & CSP
To protect the web application from cross-site scripting and unauthorized data exfiltration, the server applies `APP_CSP` [packages/server/src/app.ts:29](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/app.ts#L29):

```typescript
export const APP_CSP = "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob:; font-src 'self' data:; connect-src 'self'; object-src 'none'; base-uri 'none'; form-action 'none'; frame-ancestors 'none'";
```

### Path Traversal Defenses
The static file handler decodes relative paths, resolves files against `root`, and explicitly prevents directory traversal attacks outside the static boundary [packages/server/src/app.ts:81-85](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/app.ts#L81-L85):
* Resolves paths via `path.resolve(root, rel)` [packages/server/src/app.ts:84](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/app.ts#L84).
* Validates that `file === root` or `file.startsWith(root + path.sep)` [packages/server/src/app.ts:85](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/app.ts#L85).
* Falls back gracefully to `index.html` for client-side SPA routing [packages/server/src/app.ts:87](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/app.ts#L87).
* Sets immutable public caching headers on `/assets/` paths [packages/server/src/app.ts:90](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/app.ts#L90).

Sources: `[packages/server/src/app.ts:25-30]`, `[packages/server/src/app.ts:79-93]`, `[packages/server/test/static.test.ts:7-33](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/static.test.ts#L7-L33)`

---

## Asset Storage and Processing

Worldloom includes endpoints for uploading and serving media assets (images, SVGs). Asset handlers enforce strict validation rules:
* **Size Limitations**: Uploads are restricted by `MAX_ASSET_BYTES` (10 MB) `[packages/server/src/assets.ts:7](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/assets.ts#L7)`.
* **MIME Sniffing**: Binary buffers are inspected (`sniff()`) to verify PNG, JPEG, GIF, or WebP headers `[packages/server/src/assets.ts:10-16](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/assets.ts#L10-L16)`.
* **SVG Sanitization**: SVG uploads are subjected to `assertSafeSvg()`, rejecting scripts, foreign objects, external references, and event handlers `[packages/server/src/assets.ts:18-23](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/assets.ts#L18-L23)`.
* **Storage**: Validated assets are written atomically using content-hashed filenames (`{hash}.{ext}`) `[packages/server/src/assets.ts:35-37](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/assets.ts#L35-L37)`.

Sources: `[packages/server/src/assets.ts:1-53]`, `[packages/server/src/app.ts:17]`
