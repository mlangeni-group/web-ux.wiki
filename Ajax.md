# ajax.js — API Reference

A lightweight, dependency-light HTTP client built on the Fetch API with opt-in caching, automatic retries with exponential backoff, upload/download progress tracking via XHR, server-sent events, and global loader integration.

---

## Table of Contents

1. [Overview](#overview)
2. [Installation & Import](#installation--import)
3. [Configuration](#configuration)
4. [Core Request API](#core-request-api)
5. [Convenience Methods](#convenience-methods)
6. [File Upload & Download](#file-upload--download)
7. [Server-Sent Events (SSE)](#server-sent-events-sse)
8. [Caching](#caching)
9. [Retries & Timeouts](#retries--timeouts)
10. [Aborting Requests](#aborting-requests)
11. [Interceptors](#interceptors)
12. [Error Handling](#error-handling)
13. [Batch Requests](#batch-requests)
14. [Loaders & Progress UI](#loaders--progress-ui)
15. [Events](#events)
16. [Type Reference](#type-reference)

---

## Overview

`ajax.js` is a fetch-based HTTP client designed for browser applications. Key features:

- **Fetch-based** core with **XHR fallback** for upload/download progress.
- **Opt-in caching** with TTL, size limits, and stale-if-error support.
- **Automatic retries** with exponential backoff and `Retry-After` header support.
- **Request cancellation** via `AbortController`, both per-request and global.
- **Interceptor pipeline** (`beforeRequest`, `afterResponse`, `onError`).
- **Global loader integration** (spinner or page-overlay) with pending-request tracking.
- **Upload/download progress** callbacks.
- **Server-Sent Events** with automatic reconnection.
- **Batch request** helper with a shared page loader.

The module integrates with two sibling modules:

| Module | Purpose |
| --- | --- |
| `./loader.js` | `showSpinner`, `hideSpinner`, `showPageLoader`, `hidePageLoader`, `showProgress` |
| `./utils.js` | `events` — an event emitter with `.emit(name, payload)` |

---

## Installation & Import

```js
import {
  configure,
  request,
  get, post, put, patch, del,
  upload, download,
  sse,
  requestAll,
  clearCache, removeCacheEntry,
  abort, abortAll,
  isPending,
  HttpError,
} from './ajax.js';
```

---

## Configuration

### `configure(options)`

Merges the provided options into the global configuration. Throws `TypeError` if `options` is not a plain object. The `interceptors` object is shallow-merged with existing interceptors.

```js
configure({
  baseUrl: 'https://api.example.com',
  timeout: 15000,
  tokenGetter: () => localStorage.getItem('token'),
  cache: true,
  cacheTTL: 120,
});
```

### Default configuration

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `baseUrl` | `string` | `''` | Base URL prepended to relative request URLs. |
| `contentType` | `string` | `'application/json'` | Content-Type used when serializing object bodies. |
| `dataType` | `string` | `'json'` | Default response parser: `json`, `text`, `blob`, `arrayBuffer`, or `response`. |
| `timeout` | `number` | `30000` | Request timeout in milliseconds (`0` disables). |
| `credentials` | `string` | `'same-origin'` | Fetch credentials mode. |
| `showLoader` | `boolean` | `true` | Whether requests toggle the global loader by default. |
| `showToasts` | `boolean` | `true` | Whether errors trigger a toast (via dynamic `./bootstrap.js` import). |
| `retries` | `number` | `0` | Number of retry attempts for retryable failures. |
| `retryDelay` | `number` | `300` | Base delay (ms) between retries. |
| `useExponentialBackoff` | `boolean` | `true` | Multiply delay by `2^attempt` with jitter. |
| `retryUnsafeMethods` | `boolean` | `false` | Allow retries for `POST`/`PATCH`. |
| `tokenGetter` | `function \| null` | `null` | Returns a bearer token to attach. |
| `cache` | `boolean` | `false` | Enable GET response caching. |
| `cacheTTL` | `number` | `60` | Cache time-to-live in **seconds**. |
| `staleIfError` | `boolean` | `false` | Serve stale cache when a retryable error occurs. |
| `maxCacheEntries` | `number` | `100` | Maximum cached entries (FIFO eviction). |
| `loaderType` | `string` | `'spinner'` | `'spinner'` or `'page-overlay'`. |
| `loaderTarget` | `string` | `'#global-loader'` | Selector for the spinner target. |
| `interceptors` | `object` | see below | `{ beforeRequest: [], afterResponse: [], onError: [] }`. |

> **Note:** `dataType`, `contentType`, `timeout`, `credentials`, `baseUrl`, `retries`, `cache`, `cacheTTL`, `staleIfError`, `maxCacheEntries`, and `tokenGetter` can all be overridden per-request.

---

## Core Request API

### `request(options)`

The primary function. Returns a `Promise` that resolves to the parsed response body (or the raw `Response` when `raw: true`).

```js
const user = await request({
  url: '/users/42',
  method: 'GET',
  data: { expand: 'profile' }, // appended as query string for GET
});
```

#### Options

All global config options are accepted, plus:

| Option | Type | Description |
| --- | --- | --- |
| `url` | `string` | **Required.** Relative or absolute URL. |
| `method` | `string` | HTTP method (default `'GET'`). Uppercased. |
| `data` | `any` | For `GET`: serialized into the query string. For other methods: serialized into the body (unless `body` is provided). |
| `body` | `BodyInit` | Explicit request body. Overrides `data` serialization. |
| `headers` | `object \| Headers` | Request headers. |
| `raw` | `boolean` | Return the raw `Response` instead of the parsed body. Disables caching. |
| `requestId` | `string` | Identifier used to register the `AbortController` for `abort(requestId)`. |
| `signal` | `AbortSignal` | External abort signal. |
| `showLoader` | `boolean` | Per-request override of the global loader. |

#### Behavior details

- **URL resolution:** Absolute URLs (containing a scheme) pass through untouched. Relative URLs are joined with `baseUrl`. If no `baseUrl` is set, relative URLs are normalized to start with `/`.
- **Query serialization:** Arrays are serialized as repeated parameters. `null`/`undefined` values are skipped.
- **Body serialization:** If `data` is a `string`, `FormData`, `Blob`, `URLSearchParams`, `ArrayBuffer`, or typed array, it is sent as-is. Otherwise it is serialized per `contentType` (JSON by default, `URLSearchParams` otherwise).
- **Authorization:** If `tokenGetter()` returns a truthy value and no `Authorization` header exists, `Bearer <token>` is attached.
- **Loader lifecycle:** The loader is shown before the first attempt and hidden in the `finally` block, even on error.
- **Abort handling:** External `signal` aborts propagate as `AbortError` (the original `signal.reason` is rethrown).

---

## Convenience Methods

All are thin wrappers over `request`:

```js
get(url, data, options)     // request({ method: 'GET', url, data, ...options })
post(url, data, options)    // request({ method: 'POST', url, data, ...options })
put(url, data, options)     // request({ method: 'PUT', url, data, ...options })
patch(url, data, options)   // request({ method: 'PATCH', url, data, ...options })
del(url, options)           // request({ method: 'DELETE', url, ...options })
```

Example:

```js
const created = await post('/users', { name: 'Ada' });
await del('/users/42');
```

> Note the argument order: `data` comes second for `get`/`post`/`put`/`patch`, but is omitted for `del`.

---

## File Upload & Download

These use XHR internally (not `fetch`) so upload/download progress events are available.

### `upload(url, files, extraData = {}, options = {})`

Builds a `FormData` payload from:

- a single `File` → appended as `file`;
- a `FileList` → appended as `file0`, `file1`, …;
- a named object (`{ avatar: File }`) → each entry appended by key.

Additional fields from `extraData` are appended to the form.

Returns a `Promise` resolving to the parsed JSON response (or `null` for empty bodies).

```js
await upload('/avatars', fileInput.files, { userId: 42 }, {
  onProgress: (percent) => console.log(`${percent}%`),
  showProgress: true,
  progressTarget: '#upload-bar',
});
```

Throws `TypeError` if `files` is not a `File`, `FileList`, or plain object.

#### `options`

| Option | Description |
| --- | --- |
| `onProgress` | `(percent: number) => void` — called on each progress event. |
| `showProgress` | Whether to call `showProgress(percent, { target })` from `loader.js` (default `true`). |
| `progressTarget` | Selector passed to `showProgress` (default `'#global-progress'`). |
| `signal`, `timeout`, `headers`, `credentials` | Standard overrides. |

### `download(url, filename, options = {})`

Fetches the URL as a `Blob` and triggers a browser download via a temporary `<a download>` element.

```js
await download('/reports/q3.pdf', 'q3-report.pdf');
```

- Requires a browser environment (`document`); throws otherwise.
- Resolves to `{ success: true }`.
- The object URL is revoked on the next tick after the click.

---

## Server-Sent Events (SSE)

### `sse(url, options)`

Wraps `EventSource` with optional automatic reconnection.

```js
const stream = sse('/events', {
  onMessage: (e) => console.log(e.data),
  onOpen: () => console.log('connected'),
  onError: (e) => console.error('stream failed', e),
  reconnect: true,
  maxReconnect: 5,
  retryDelay: 3000,
});

// later
stream.close();
```

#### Options

| Option | Default | Description |
| --- | --- | --- |
| `onMessage` | — | Handler for `message` events. |
| `onOpen` | — | Handler for connection open (also resets the reconnect counter). |
| `onError` | — | Called when reconnection is exhausted or disabled. |
| `reconnect` | `true` | Whether to auto-reconnect on error. |
| `maxReconnect` | `5` | Maximum reconnection attempts. |
| `retryDelay` | `3000` | Delay (ms) between reconnect attempts. |

#### Return value

```ts
{
  close(): void;        // Permanently closes the stream and clears timers.
  readonly source: EventSource | undefined;
}
```

---

## Caching

Caching applies **only to `GET` requests** (and only when `raw` is `false`). The cache key is composed of method, resolved URL, serialized `data`, and the `Authorization` header.

```js
configure({ cache: true, cacheTTL: 60 });

await get('/config');          // network
await get('/config');          // served from cache (within 60s)
```

- **Eviction:** FIFO — when `maxCacheEntries` is reached, the oldest key is deleted.
- **Cloning:** Cached values are deep-cloned on read and write (via `structuredClone` when available, `Blob.slice()` for blobs, or `JSON` round-trip as a fallback).
- **Stale-if-error:** When `staleIfError: true`, a cached value is returned if the request fails with a retryable status, network error, or timeout.

### `clearCache()`

Clears the entire cache.

### `removeCacheEntry(url, method = 'GET', data)`

Removes all cache entries whose key matches the resolved URL, method, and `data` prefix (regardless of the `Authorization` component).

```js
removeCacheEntry('/users', 'GET');
```

---

## Retries & Timeouts

Retries are attempted for:

- **Status codes:** `408`, `429`, and any `5xx`.
- **Network errors** (`TypeError` from `fetch`).
- **Timeouts.**

**Method eligibility:** by default only idempotent methods are retried — `GET`, `HEAD`, `OPTIONS`, `PUT`, `DELETE`. Set `retryUnsafeMethods: true` to include `POST`/`PATCH`.

**Delay calculation:**

1. If the response has a `Retry-After` header (seconds or HTTP date), that delay is used.
2. Otherwise: `baseDelay * 2^attempt` when `useExponentialBackoff` is `true`, multiplied by a random jitter factor in `[0.5, 1.5)`; otherwise the constant `retryDelay`.

```js
await get('/flaky', null, {
  retries: 3,
  retryDelay: 500,
  useExponentialBackoff: true,
});
```

**Timeout:** each attempt gets a fresh timer. A timed-out attempt throws an `HttpError` with the message `"The request timed out."`. The original `AbortError`-ish reason is preserved as `cause`.

> **Aborts are never retried** — an explicit external abort short-circuits the retry loop.

---

## Aborting Requests

### `abort(requestId)`

Aborts the request registered under `requestId` (set via the `requestId` option) and removes it from the registry.

```js
request({ url: '/search', requestId: 'search' });
// later
abort('search');
```

### `abortAll()`

Aborts every tracked in-flight request.

> Aborted requests reject with the `signal.reason` (or an `AbortError` if no reason is set). Aborted requests do **not** trigger `onError` interceptors or error toasts.

---

## Interceptors

Register callbacks via `configure({ interceptors: { ... } })`.

```js
configure({
  interceptors: {
    beforeRequest: [(cfg) => {
      cfg.headers.set('X-Trace-Id', crypto.randomUUID());
    }],
    afterResponse: [(body, response) => {
      console.log(response.status, body);
    }],
    onError: [(err) => {
      if (err.status === 401) redirectToLogin();
    }],
  },
});
```

| Interceptor | Signature | When |
| --- | --- | --- |
| `beforeRequest` | `(requestConfig) => void` | After the request is fully prepared, before the first attempt. |
| `afterResponse` | `(parsedBody, response) => void` | On a successful response (after caching). |
| `onError` | `(httpError) => void` | On a final, non-abort error. |

> Interceptors are synchronous callbacks. A non-function interceptor throws `TypeError`. Note that interceptors are **not** invoked on cache hits.

---

## Error Handling

### `HttpError`

All non-abort failures are normalized into an `HttpError`:

```ts
class HttpError extends Error {
  name: 'HttpError';
  status: number;                    // 0 for network errors
  response: unknown | null;          // parsed error body
  headers: Headers | null;           // response headers
  cause?: unknown;                   // underlying error, if any
}
```

Properties:

- **`message`** — derived from `body.message` when the error body is an object with a `message` string; otherwise `"<status> <statusText>"` or `"The request failed."`.
- **`status`** — HTTP status, or `0` for network/timeout errors.

Abort errors are rethrown as-is (the `signal.reason` or an `AbortError`).

### Error toasts

When `showToasts` is `true` and `document` exists, errors trigger a dynamically-imported toast:

```js
import('./bootstrap.js').then(({ toast }) =>
  toast({ title: 'Request Failed', message: err.message, variant: 'danger' })
);
```

Failures to load the toast module are logged to `console.error` and swallowed.

---

## Batch Requests

### `requestAll(requests, { showLoader = true } = {})`

Runs multiple requests in parallel with individual loaders suppressed, wrapped in a single page loader.

```js
const [users, teams] = await requestAll([
  { url: '/users' },
  { url: '/teams' },
]);
```

- Each request is called with `showLoader: false`.
- Uses `Promise.all` — rejects as soon as any request fails.
- The page loader is hidden in a `finally` block, regardless of outcome.

---

## Loaders & Progress UI

### Pending-request tracking

The module maintains a `pendingCount`. Each loader-enabled request:

1. Increments the count and emits `ajax:pending`.
2. On completion, decrements the count and emits `ajax:pending`.
3. When the count reaches `0`, hides the loader.

### Loader selection

- `loaderType: 'spinner'` → `showSpinner(config.loaderTarget)` / `hideSpinner(config.loaderTarget)`.
- `loaderType: 'page-overlay'` → `showPageLoader()` / `hidePageLoader()`.

### `isPending()`

Returns `true` when at least one loader-enabled request is in flight.

```js
if (isPending()) console.log('A request is still running');
```

> `requestAll` calls `showPageLoader`/`hidePageLoader` directly and does **not** affect `pendingCount`.

---

## Events

The module emits events via `events.emit` from `./utils.js`:

| Event | Payload | When |
| --- | --- | --- |
| `ajax:pending` | `number` (current pending count) | Each time the pending count changes. |

```js
import { events } from './utils.js';
events.on('ajax:pending', (count) => console.log(count));
```

---

## Type Reference

### Internal helpers (not exported)

| Helper | Purpose |
| --- | --- |
| `runInterceptors(type, ...args)` | Iterates and validates interceptor callbacks. |
| `appendQuery(url, data)` | Serializes `data` into a query string, preserving `#hash`. |
| `resolveUrl(path, baseUrl)` | Joins/absolutes URLs. |
| `buildCacheKey(...)` | Builds the cache key. |
| `cacheValue(...)` / `cloneCacheValue(...)` | Store/clone cache entries. |
| `isBody(value)` | Detects already-serialized body types. |
| `parseResponse(response, dataType)` | Parses the response body per `dataType`. |
| `errorMessage(...)` / `retryAfter(...)` | Error/retry utilities. |
| `wait(delay, signal)` | Abortable `setTimeout` promise. |
| `notifyError(error)` | Dynamically imports and calls `toast`. |
| `xhrRequest(...)` | Shared XHR implementation for upload/download. |

### Exported API

```ts
configure(options: object): void
request(options: object): Promise<unknown>
get(url: string, data?: unknown, options?: object): Promise<unknown>
post(url: string, data?: unknown, options?: object): Promise<unknown>
put(url: string, data?: unknown, options?: object): Promise<unknown>
patch(url: string, data?: unknown, options?: object): Promise<unknown>
del(url: string, options?: object): Promise<unknown>
upload(url: string, files: File | FileList | Record<string, File>, extraData?: object, options?: object): Promise<unknown>
download(url: string, filename?: string, options?: object): Promise<{ success: true }>
sse(url: string, options?: object): { close(): void; readonly source?: EventSource }
requestAll(requests: object[], options?: { showLoader?: boolean }): Promise<unknown[]>
clearCache(): void
removeCacheEntry(url: string, method?: string, data?: unknown): void
abort(requestId: string): void
abortAll(): void
isPending(): boolean
class HttpError extends Error { status; response; headers; cause }
```

---

## Quick-Start Example

```js
import { configure, get, post, upload, abort, HttpError } from './ajax.js';

configure({
  baseUrl: 'https://api.example.com/v1',
  tokenGetter: () => localStorage.getItem('token'),
  retries: 2,
  cache: true,
  cacheTTL: 30,
  loaderType: 'spinner',
  loaderTarget: '#app-loader',
  interceptors: {
    beforeRequest: [cfg => cfg.headers.set('X-Client', 'web')],
    onError: [err => {
      if (err instanceof HttpError && err.status === 401) location.assign('/login');
    }],
  },
});

// Typed GET with cancel support
request({ url: '/search', data: { q: 'ada' }, requestId: 'search' });

try {
  const user = await get('/users/42');
  const updated = await post('/users/42', { ...user, active: true });
  await upload('/avatars', fileInput.files, { userId: 42 }, {
    onProgress: p => console.log(`${p}%`),
  });
} catch (err) {
  if (err.name === 'AbortError') console.info('cancelled');
  else if (err instanceof HttpError) console.error(`HTTP ${err.status}: ${err.message}`);
  else throw err;
}

abort('search'); // if still in flight
```