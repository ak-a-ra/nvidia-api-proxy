# NVIDIA API Proxy Tech Stack

## Stack

- **Language**: JavaScript (ESM)
- **Runtime**: Node.js >= 20
- **Package Manager**: npm
- **Test Runner**: Node built-in `node --test`
- **Dependencies**: 0 (zero dependencies)
- **Dev Tooling** (devDependencies only, never shipped): ESLint 9, TypeScript 5 (`checkJs`, `strict: false`), Prettier 3 (`printWidth: 100`, `es5` trailing commas)
- **Quality Gates**: `npm test` stays install-free; `npm run check` (lint + typecheck + format:check) is the pre-commit gate and runs in CI as a separate `quality` job

Type annotations are JSDoc, not TypeScript syntax, and there are no `@ts-check`
pragmas: `checkJs` is enabled globally in `tsconfig.json` and the two shipped
files are the only ones included. `@types/node` is pinned to v20 to match the
oldest runtime in the CI matrix.

## Architecture

Entry point: `server.js`. Five source modules and no external dependencies: `server.js` owns HTTP handling, `config.js` owns every configuration rule, `admission.js` owns the concurrency ceiling and FIFO wait queue, `budget.js` owns rolling RPM/TPM windows and cost estimation, and `observer.js` owns copied-stream SSE/JSON usage observation.

### Module Lifecycle

Environment variables read at module import; server starts listening immediately. This explains why tests spawn child processes to achieve per-test isolation.

### Request/Response Data Flow

```
Client → server.js/http.createServer
    ↓
/health? → 200/503 (no auth)
    ↓
/v1/*? → 404 if bare /v1 or /v1/
    ↓
/v1/*? → 401 if auth fails
    ↓
/v1/*? → 503 if unconfigured (no upstream contact)
    ↓
/v1/*? → fetch() → pipeline() → Client
    ↓
  upstream abort? → AbortError swallowed only for "client disconnected"
      ↑           other aborts follow normal error path
  disconnect? → upstream fetch aborted
```

## Startup Configuration

| Variable | Required | Default | Invalid value | Rule |
| --- | --- | --- | --- | --- |
| `NVIDIA_BASE_URL` | Yes | — | Fatal, exit 1 | Missing, unparseable, or not http(s) |
| `NVIDIA_API_KEY` | Yes | — | Degrades, never fatal | Absent or whitespace-only → `unconfigured` → runtime 503 |
| `PROXY_AUTH_TOKEN` | Yes | — | Degrades, never fatal | Absent or whitespace-only → `unconfigured` → runtime 503 |
| `PORT` | No | `10000` | Fatal, exit 1 | Absent or blank → default `10000`; otherwise decimal digits only, integer `1`–`65535` |
| `UPSTREAM_CONNECT_TIMEOUT_SECONDS` | No | `30` (`0` disables) | Fatal, exit 1 | Blank → default `30`; otherwise decimal digits only (0 disables); non-digits name the variable and fail fast |
| `UPSTREAM_IDLE_TIMEOUT_SECONDS` | No | `120` (resets per chunk, `0` disables) | Fatal, exit 1 | Blank → default `120`; otherwise decimal digits only (0 disables); non-digits name the variable and fail fast |
| `PROXY_HOST` | No | `0.0.0.0` | Not parsed | Absent, empty, or whitespace-only → default; any other value reaches `listen()` verbatim, untrimmed. An unbindable address fails as a `listen()` error event, not as a named-variable message |
| `PROXY_RPM` | No | unset | Fatal, exit 1 | Mandatory pair with `PROXY_TPM`. Non-blank must be a positive integer, decimal digits only. Both absent or blank → rate limiting disabled. Read at request time since e04s04: the RPM ceiling of the rolling 60-second window |
| `PROXY_TPM` | No | unset | Fatal, exit 1 | Same pair rule, applied symmetrically. Read at request time since e04s04: the TPM ceiling of the rolling 60-second window; a request whose estimated cost exceeds the effective TPM on its own is answered `413` (`Payload too large`) without `Retry-After`, and window exhaustion is answered `429` with a positive `Retry-After` and never reaches the upstream |
| `PROXY_MAX_CONCURRENT_REQUESTS` | No | disabled | Fatal, exit 1 | Absent, blank, or `0` disables the ceiling; otherwise a positive integer, decimal digits only |
| `PROXY_MAX_QUEUE_SIZE` | No | `32` | Fatal, exit 1 | Positive integer, decimal digits only; `0` is fatal |
| `PROXY_QUEUE_TIMEOUT_SECONDS` | No | `30` | Fatal, exit 1 | Positive integer, decimal digits only; `0` is fatal |
| `PROXY_SAFETY_MARGIN_PCT` | No | `5` | Fatal, exit 1 | Integer `0`–`50`, decimal digits only. Read at request time since e04s04: each effective limit is `max(1, floor(limit * (1 - margin / 100)))` |
| `PROXY_MAX_BUFFERED_BODY_BYTES` | No | `8388608` (8 MiB) | Fatal, exit 1 | Positive integer, decimal digits only; `0` is fatal. Read at request time since e04s04: the body cap in rate-limit mode only, above which the request is answered 413 |
| `PROXY_MODEL_LIMITS_JSON` | No | unset | Fatal, exit 1 | Rejected whole, never partially, when supplied: bad JSON, non-object root, blank/padded/control-character model key, non-object entry, entry supplying neither `rpm` nor `tpm`, unknown field in an entry, non-positive-integer budget. Read at request time since e04s05: one rolling 60-second window per configured model, applied atomically with the global budget and inert without the global pair |
| `PROXY_LOG_REQUESTS` | No | off | Fatal, exit 1 | Closed vocabulary, case-insensitive after trimming: `1`/`true`/`yes`/`on` enable, `0`/`false`/`no`/`off` disable, unset or blank is off. Anything else is fatal — `maybe` must not start a feature nobody asked for. A live flag, like the concurrency ceiling trio above |

The concurrency ceiling is enforced at request time. `config.limits.maxConcurrentRequests`,
`config.limits.maxQueueSize`, and `config.limits.queueTimeoutSeconds` are read by the admission gate
in `server.js` — a root-level `admission.js` owns the active count and the FIFO queue — and a full
queue or an expired wait rejects with `429 {"error":"Too many requests"}` and a `Retry-After` header.
Since e04s03 the same admission owner also cancels a queued ticket on the downstream
abort signal, closes admission before SIGTERM (`close()`), rejects queued clients with
`503 {"error":"Service unavailable"}`, aborts admitted upstream work on client
disconnect, and keeps `/health` answering during saturation or shutdown.
The five rate-limiting limits above (`PROXY_RPM`, `PROXY_TPM`,
`PROXY_SAFETY_MARGIN_PCT`, `PROXY_MAX_BUFFERED_BODY_BYTES`, `PROXY_MODEL_LIMITS_JSON`) are read
at request time: the four global ones since e04s04, the per-model map since e04s05. `config.host`
and `config.logRequests` are the other two fields read after parsing, the first by `server.listen`
and the second by the request logger. Nothing of the five is merely stored: an operator who sets a
budget today sees a change in traffic. Regime rationale:
`docs/adr/0002-config-operational-fail-fast.md`.

## Path Mapping

Incoming `/v1/*` path + query forwarded verbatim to `BASE_ORIGIN`. Base origin (scheme + host) extracted from `NVIDIA_BASE_URL`; all base path/query are ignored. Bare `/v1` or `/v1/` returns 404.

Examples:
- Base: `https://nvidia.com/v1` → Origin: `https://nvidia.com`; client `/v1/models` → `https://nvidia.com/v1/models`
- Base: `https://nvidia.com` → Origin: `https://nvidia.com`; client `/v1/chat/completions` → `https://nvidia.com/v1/chat/completions`

## Authentication & Credential Swap

- Client authenticates with `Authorization: Bearer <PROXY_AUTH_TOKEN>`
- SHA-256 digest + `timingSafeEqual` comparison (no length-mismatch throw or timing leak)
- Authenticated request: client token replaced with `NVIDIA_API_KEY` in upstream request
- Unauthenticated `/v1/*`: 401 `{ error: "Unauthorized" }` — never contacts upstream
- Authenticated but unconfigured `/v1/*`: 503 `{ error: "Proxy is not configured" }` — never contacts upstream
- Response body never names missing credential

## Header & Cookie Fidelity

- Shared stripping set: hop-by-hop headers plus `host` and `content-length`: `connection`, `keep-alive`, `proxy-authenticate`, `proxy-authorization`, `te`, `trailer`, `transfer-encoding`, `upgrade`, `host`, `content-length`
- `host`: re-derived per upstream call
- `content-length`: stripped during copy, selectively restored for pass-through responses and HEAD
- Response additionally strips: `content-encoding` (fetch auto-decompresses)
- Multi-value `set-cookie`: copied via `upstream.headers.getSetCookie()`, not merged with `, `
- Request `set-cookie` arrays: collapsed to one comma-joined value before forwarding

## Streaming & Timeout Behavior

- SSE: unbuffered via `pipeline()`, chunks flow immediately; in rate-limit mode a `Transform` observes a copy for usage while bytes pass through unchanged
- `duplex: "half"` required when request body is stream and response read
- Connect timeout: `CONNECT_TIMEOUT_SECONDS` (default 30s) aborts before headers
- Idle timeout: `IDLE_TIMEOUT_SECONDS` (default 120s), resets on each chunk, cuts silent streams
- `pipeline()` owns error path: mid-stream upstream failure destroys response, never crashes process

## Request Logging

- Opt-in via `PROXY_LOG_REQUESTS`, default off; unset or blank is off and the disabled path registers no listener and reads no clock
- One JSON object per request on stdout, with `ts`, `method`, `path`, `status`, `ms` — no other field, so a header, body, credential, or upstream host cannot reach the line by construction
- `path` is the incoming request's pathname only — the query string is dropped, so a client that puts a secret in a query parameter cannot put it in the line. Forwarding is unaffected: the upstream still receives the full target, query included. The closed field set is what keeps the proxy's *own* key, token, headers and bodies out
- `status` is the last status written to the client, or `0` when the response was destroyed before any status reached it (`res.headersSent ? res.statusCode : 0`; `res.statusCode` defaults to 200 even when nothing was written, so recording it unconditionally would invent a 200)
- Written on the response's `close` event, so a streamed response is logged at completion and its client-visible bytes are unchanged
- Covers `/health` and every local rejection (401, 404, 503), not only proxied requests
- The write is wrapped in `try`/`catch`: an EPIPE/ENOSPC on a closed or full stdout is swallowed, because an uncaught throw inside a response event would kill the process over a log line

## Cancellation

- Client disconnect detected via `res.on("close")`
- Per-request `AbortController` aborted on disconnect
- AbortError for "client disconnected": swallowed silently, no 502 sent
- Other abort sources follow normal error path

## Shutdown

SIGTERM handler:
1. `server.closeIdleConnections()` — drop idle keep-alive sockets
2. `server.close(callback)` — graceful wait for in-flight streams; callback fires when complete
3. If callback hasn't fired by 10s: force `process.exit(0)` via unref'd timer

## Error Handling

- Local errors (401, 404, 503): generated via `sendJson()`, `req.resume()` drains first
- Upstream failures: 502 `{ error: "Bad gateway" }` — no internal details leaked
- Stream errors: `console.error`, response destroyed
- AbortError for client disconnect: swallowed silently

## API & Response Shapes

- Pass-through: upstream status, body, content-type; content-length preserved when no content-encoding
- Generated responses: lowercase-key JSON
  - 401: `{ error: "Unauthorized" }`
  - 404: `{ error: "Not found" }`
  - 502: `{ error: "Bad gateway" }`
  - 503: `{ error: "Proxy is not configured" }`
  - /health: `{ status: "ok" }` or `{ status: "unconfigured" }`
- All generated responses set `content-type: application/json; charset=utf-8` and `content-length`

## Gray Areas

- **Type Safety**: None — JavaScript dynamic typing
- **Observability**: Startup `console.log`; opt-in per-request JSON lines when `PROXY_LOG_REQUESTS` is on; `console.error` for config failures, caught errors, stream errors
- **Request Size Limits**: `PROXY_MAX_BUFFERED_BODY_BYTES` (default 8388608, 8 MiB) is enforced in rate-limit mode only; a body above it is answered `413 { "error": "Request too large" }` and never reaches the upstream. Outside rate-limit mode no limit is imposed and bodies stream untrimmed
- **Rate Limiting**: Admission enforced since e04s02 — the concurrency-ceiling trio (`PROXY_MAX_CONCURRENT_REQUESTS`, `PROXY_MAX_QUEUE_SIZE`, `PROXY_QUEUE_TIMEOUT_SECONDS`) gates traffic through the root-level `admission.js` queue. Global budgets enforced since e04s04 — when the `PROXY_RPM`/`PROXY_TPM` pair is present, the root-level `budget.js` holds one rolling 60-second window per dimension, applies `PROXY_SAFETY_MARGIN_PCT` to both effective limits (floored at one), and enforces `PROXY_MAX_BUFFERED_BODY_BYTES` (bodies are buffered only in this mode, to estimate cost and cap size). Per-model budgets enforced since e04s05 — `PROXY_MODEL_LIMITS_JSON` adds one rolling 60-second window per configured model, applied atomically with the global budget and only when the global pair is present. SSE usage reconciliation implemented since e04s06 — `observer.js` parses usage from a copied SSE stream and reconciles the reservation on successful completion, detaching on overflow or malformed input; non-streaming usage reconciliation implemented since e04s07 — `observer.js` provides `createJsonObserver` and `JSON_OBSERVATION_BYTE_BOUND` (1,048,576), plus shared `usageTotalFromUsage`, with no transform in the non-SSE forwarding path; issues #21–#22 remain. `PROXY_HOST` only selects the bind address
- **Retries**: Not implemented
- **Circuit Breaker**: Not implemented
- **Metrics**: Not implemented
- **Upstream Health Checks**: Not implemented

## Testing

- **Test Count**: 267 tests
- **Location**: `server.test.js`
- **Runner**: `node --test` (integration tests, no coverage instrumentation/thresholds)
- **Pattern**: Process-level integration tests with local HTTP stubs
- **Isolation**: Each test spawns proxy child process + stub upstream
- **Cleanup**: LIFO via `t.after` (proxy killed before stub closed)
- **Environment**: Child processes receive per-test environment; `null` = leave unset sentinel
- **Stub Modes**: `sse`, `stall`, `slowfinish`, `silent`, `activelong`, `midabort`, `abortable`
- **CI**: `.github/workflows/ci.yml` runs `npm test` on Node 20, 22, and 24 (push to `main` and every pull request)

## Deployment Signal

Render config in `render.yaml`:
- Free plan, health check on `/health`
- Pinned `NODE_VERSION=24`, matching a CI-tested leg
- Pinned defaults: `NVIDIA_BASE_URL=https://integrate.api.nvidia.com/v1`, connect/idle timeouts

## Known Limitations & Planning Signals

| Issue | Status | Plan |
| --- | --- | --- |
| #9: Opt-in request logging | Open | `plans/05-opt-in-request-logging.md` |
| #10: Token-side config guards | Closed | `plans/03-config-guard-tests-round-2.md` (`2b13861`) |
| #12: CI workflow | Closed | `plans/01-ci-github-actions.md` (`1bc34cd`) |

## Conventions & Constraints

- ESM only (`"type": "module"`)
- Node built-ins only: `node:http`, `node:stream`, `node:crypto`
- No lint/typecheck/formatter config
- Surgical patch philosophy
- Error messages never leak DNS names or URLs
