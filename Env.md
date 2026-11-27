# env.js — Client-Side Environment Configuration

A lightweight client-side environment variable store for browser applications. Load configuration from the server, a JSON endpoint, or set it at runtime — with a single, consistent API.

---

## Table of Contents

1. [Overview](#overview)
2. [Installation & Import](#installation--import)
3. [Loading Strategies](#loading-strategies)
   - [1. Pre-set `window.__ENV`](#1-pre-set-window__env)
   - [2. Server-rendered `<script>` block](#2-server-rendered-script-block)
   - [3. Fetch from a JSON endpoint](#3-fetch-from-a-json-endpoint)
   - [4. Explicit runtime override](#4-explicit-runtime-override)
4. [API Reference](#api-reference)
   - [Reading values](#reading-values)
   - [Writing values](#writing-values)
   - [Loaders](#loaders)
5. [The `envStore` Instance](#the-envstore-instance)
6. [Window Synchronization](#window-synchronization)
7. [Validation & Normalization](#validation--normalization)
8. [Type Reference](#type-reference)
9. [Examples](#examples)
10. [Best Practices](#best-practices)

---

## Overview

`env.js` provides a client-side equivalent of server-side environment variables. Because browsers have no `process.env`, configuration such as API URLs, feature flags, and public keys must be delivered to the client by some other mechanism. This module supports **four** ways to populate the environment, all feeding into a single shared store.

| Strategy | When to use |
| --- | --- |
| Pre-set `window.__ENV` | A server template (PHP, Rails, etc.) has already injected config before your bundle loads. |
| `<script id="__env-data">` block | Same idea, but as structured JSON you parse on demand. |
| `loadFromUrl()` | Config lives at a JSON endpoint (e.g., `/api/config`). |
| `setEnv()` / `mergeEnv()` | Tests, Storybook, or runtime overrides. |

All strategies **merge** into a single store (except `setEnv`, which replaces). The store is also mirrored to `window.__ENV` for easy debugging and interop with legacy code.

### Requirements

- Browser environment (the module degrades gracefully in non-browser contexts — see [Window Synchronization](#window-synchronization)).
- ES module support.
- `fetch` for `loadFromUrl()` (all modern browsers).

---

## Installation & Import

```js
import envStore, {
  env,
  getEnv,
  hasEnv,
  setEnv,
  mergeEnv,
  resetEnv,
  loadFromUrl,
  loadFromBackend,
} from './env.js';
```

The default export is the `envStore` instance; the named exports are thin wrappers around it.

---

## Loading Strategies

### 1. Pre-set `window.__ENV`

If a server-side template renders something like:

```html
<script>
  window.__ENV = {
    API_URL: 'https://api.example.com',
    DEBUG: false,
    FEATURE_X: true
  };
</script>
```

…then simply importing `env.js` picks it up automatically. The module reads `window.__ENV` at import time (as long as it's a plain object) and seeds the store.

```js
import { env } from './env.js';
env('API_URL'); // 'https://api.example.com'
```

> **Order matters.** `window.__ENV` must be set **before** the module is imported. If it's set afterward, call `setEnv(window.__ENV)` or `mergeEnv(window.__ENV)` manually.

---

### 2. Server-rendered `<script>` block

Your server can render a JSON config block:

```html
<script id="__env-data" type="application/json">
  {
    "API_URL": "https://api.example.com",
    "SENTRY_DSN": "https://…",
    "DEBUG": false
  }
</script>
```

Then in your bootstrap code:

```js
import { loadFromBackend } from './env.js';

loadFromBackend();
// env now contains API_URL, SENTRY_DSN, DEBUG
```

#### Behavior

- Looks for `document.getElementById('__env-data')` (custom ID supported).
- Trims and JSON-parses the script's `textContent`.
- Merges the parsed object into the store.
- **Never throws** — failures are logged and the current env is returned unchanged. This makes it safe to call unconditionally.
- Returns the full environment object (merged).

#### Warnings / errors

| Situation | Result |
| --- | --- |
| No matching script element | `console.warn`, returns current env |
| Script present but empty | `console.warn`, returns current env |
| Invalid JSON | `console.error`, returns current env |
| No `window` (SSR / Node) | No-op, returns current env |

---

### 3. Fetch from a JSON endpoint

```js
import { loadFromUrl } from './env.js';

await loadFromUrl('/api/config', { timeout: 5000 });
// merged env returned
```

#### Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `headers` | `object` | `{}` | Request headers. |
| `timeout` | `number` | `0` | Milliseconds before aborting. `0` disables timeout. |
| `credentials` | `string` | `'same-origin'` | Fetch credentials mode. |

#### Behavior

- Issues a `GET` request via `fetch`.
- If `timeout > 0`, wraps the request in an `AbortController` and aborts after the given delay.
- Non-2xx responses throw `Error: "Failed to load env from <url>: <status>"`.
- On success, the JSON body is **merged** into the store.
- Any error (network, timeout, parse, non-OK status) is logged via `console.error` and **rethrown** — the caller must handle it.
- Returns the merged environment object.

#### Errors

| Situation | Thrown |
| --- | --- |
| `url` missing or not a string | `Error: "env.loadFromUrl requires a valid URL string"` |
| Non-OK HTTP status | `Error: "Failed to load env from …"` |
| Network failure | The underlying `TypeError` from `fetch` |
| Timeout | `AbortError` (from the `AbortController`) |
| Invalid JSON body | `SyntaxError` from `response.json()` |

> **Tip:** Wrap `loadFromUrl` in `try/catch` if the endpoint is optional. A missing config endpoint shouldn't break the app.

---

### 4. Explicit runtime override

```js
import { setEnv, mergeEnv } from './env.js';

// Replace everything
setEnv({ API_URL: 'https://staging.example.com', DEBUG: true });

// Add/overwrite specific keys
mergeEnv({ FEATURE_Y: true });
```

Useful in tests, Storybook, or when you defer loading until user action.

---

## API Reference

### Reading values

#### `env(key, defaultValue = null)`

Returns the value of `key`, or `defaultValue` if it isn't present.

```js
const apiUrl = env('API_URL');                       // 'https://api.example.com'
const port = env('PORT', 8080);                      // 8080 if PORT is unset
const debug = env('DEBUG');                          // false (the stored value)
const missing = env('NOT_THERE');                    // null
```

> **Note:** The default is only used when the key is **absent**. A present `0`, `false`, `''`, or `null` is returned as-is.

#### `getEnv()`

Returns a **shallow copy** of the entire environment object. Mutating the returned object does **not** affect the store.

```js
const all = getEnv();
// { API_URL: '…', DEBUG: false, … }
```

#### `hasEnv(key)`

Returns `true` if `key` exists as an own property (even if its value is `undefined` or `null`).

```js
hasEnv('API_URL');     // true
hasEnv('NOT_THERE');   // false
```

Uses `Object.prototype.hasOwnProperty`, so it is safe against prototype pollution (`hasEnv('toString')` is `false` for a plain object).

---

### Writing values

#### `setEnv(obj)`

**Replaces** the entire environment with the provided object. Returns the new full env.

```js
setEnv({ API_URL: 'https://api.example.com' });
// any previously-set keys are gone
```

- Non-object input (arrays, `null`, primitives) is normalized to `{}`, effectively clearing the store.
- A `Date` instance is **not** treated as a plain object, so `setEnv(new Date())` also clears.

#### `mergeEnv(obj)`

**Merges** the provided keys into the existing environment (later keys overwrite earlier ones). Returns the new full env.

```js
mergeEnv({ FEATURE_X: true });
// existing keys preserved, FEATURE_X added/updated
```

- Non-object input is ignored (treated as `{}`), so `mergeEnv(null)` is a no-op.

#### `resetEnv(obj = {})`

Resets the environment. Functionally identical to `setEnv(obj)` but reads more clearly as a teardown/reset operation.

```js
resetEnv();                       // clear everything
resetEnv({ DEBUG: true });        // replace with a fresh object
```

---

### Loaders

#### `loadFromUrl(url, options)`

Async. Fetches JSON and merges it. See [Load from a JSON endpoint](#3-fetch-from-a-json-endpoint).

**Returns:** `Promise<object>` — the merged env.

#### `loadFromBackend(scriptId = '__env-data')`

Sync. Parses a `<script type="application/json">` block and merges it. See [Server-rendered `<script>` block](#2-server-rendered-script-block).

**Returns:** `object` — the merged env (never throws).

---

## The `envStore` Instance

The default export is an `EnvStore` instance with the same methods, plus a few internal ones.

```js
import envStore from './env.js';

envStore.get('API_URL');
envStore.setEnv({ … });
envStore.mergeEnv({ … });
envStore.reset({ … });
envStore.has('DEBUG');
envStore.getAll();

await envStore.loadFromUrl('/api/config');
envStore.loadFromBackend();
```

### EnvStore methods

| Method | Returns | Description |
| --- | --- | --- |
| `getAll()` | `object` | Shallow copy of the store. |
| `get(key, default)` | `any` | Value or default. |
| `has(key)` | `boolean` | Own-property check. |
| `setEnv(obj)` | `object` | Replace the store. |
| `mergeEnv(obj)` | `object` | Merge into the store. |
| `reset(obj)` | `object` | Reset to the provided object (default `{}`). |
| `loadFromUrl(url, opts)` | `Promise<object>` | Fetch and merge. |
| `loadFromBackend(id)` | `object` | Parse script tag and merge. |

> The named exports (`env`, `getEnv`, `setEnv`, etc.) are thin wrappers around a **single shared** `envStore` instance. Mutations via either API affect the same underlying store.

---

## Window Synchronization

Every mutation of the store (`setEnv`, `mergeEnv`, `reset`, and both loaders) also writes the current environment to `window.__ENV`:

```js
window.__ENV = { ...currentEnv };
```

This provides:

- **Debugging** — inspect the current config in DevTools with `window.__ENV`.
- **Interop** — legacy scripts that read `window.__ENV` keep working.
- **Cross-bundle sharing** — multiple bundles using different copies of `env.js` share state through `window.__ENV` (though each module keeps its own private `_env`; see the note below).

### Non-browser environments

- If `window` is `undefined` (SSR, Node, Web Workers), the module **still works** — it just skips the `window` sync.
- `loadFromBackend()` returns the current env without doing anything when there's no `window` or no `document`.

> **Note on multiple module instances:** Each copy of `env.js` (e.g., two separate bundles) maintains its own module-level `_env`. They all write to `window.__ENV`, but they don't *read* from it after initialization. If you need shared state across bundles, either use a single shared module instance or read `window.__ENV` directly.

---

## Validation & Normalization

The store is forgiving by design. A small set of guards prevents common failure modes:

### `isPlainObject(value)`

Returns `true` for `{}`-like objects, and `false` for:

- `null`
- Arrays
- `Date` instances
- Primitives (`string`, `number`, `boolean`, `undefined`, `symbol`, `bigint`)
- Functions

Any non-plain-object passed to `setEnv` / `mergeEnv` / `resetEnv` / the loaders is normalized to `{}` (for `setEnv`/`reset`) or ignored (for `merge`).

### `normalizeEnvObject(value)`

Returns `{}` for non-plain objects; otherwise returns a **shallow copy** of the object's own enumerable keys. This means:

- **Prototypes are stripped.** `Object.create({ inherited: 1 })` passed to `setEnv` will not carry `inherited`.
- **Symbol keys are dropped** (only string keys are copied).
- **Getters are invoked** (since `Object.keys` + bracket access reads values).

### What is *not* validated

- **Value types** — numbers, booleans, `null`, nested objects, arrays are all stored verbatim. No coercion or stringification.
- **Key naming** — no rules on key format. `'API-URL'`, `'__proto__'`, etc. are stored as-is. (Values for `__proto__` won't pollute the prototype because the store is a plain object literal and assignment goes through bracket access on an own-property — but be cautious.)
- **Missing keys** — `env('MISSING')` returns `null`, not an error.

---

## Type Reference

### Exported API

```ts
// Named exports (operate on the shared store)
setEnv(obj: object): Record<string, unknown>
mergeEnv(obj: object): Record<string, unknown>
resetEnv(obj?: object): Record<string, unknown>
env<T = unknown>(key: string, defaultValue?: T): unknown | T
getEnv(): Record<string, unknown>
hasEnv(key: string): boolean
loadFromUrl(url: string, options?: LoadOptions): Promise<Record<string, unknown>>
loadFromBackend(scriptId?: string): Record<string, unknown>

// Default export
const envStore: EnvStore;
export default envStore;
```

### Option types

```ts
interface LoadOptions {
  headers?: Record<string, string>;
  timeout?: number;       // ms; 0 = no timeout
  credentials?: RequestCredentials;  // default 'same-origin'
}
```

### EnvStore class

```ts
class EnvStore {
  constructor(initial?: object);

  getAll(): Record<string, unknown>;
  get<T = unknown>(key: string, defaultValue?: T): unknown | T;
  has(key: string): boolean;

  setEnv(obj: object): Record<string, unknown>;
  mergeEnv(obj: object): Record<string, unknown>;
  reset(obj?: object): Record<string, unknown>;

  loadFromUrl(url: string, options?: LoadOptions): Promise<Record<string, unknown>>;
  loadFromBackend(scriptId?: string): Record<string, unknown>;
}
```

### Internal helpers (not exported)

| Helper | Purpose |
| --- | --- |
| `hasWindow()` | Guards `window`-dependent code for SSR safety. |
| `getGlobalWindow()` | Returns `window` or `undefined`. |
| `isPlainObject(value)` | Rejects arrays, `Date`, `null`, primitives. |
| `normalizeEnvObject(value)` | Shallow-copies own enumerable string keys. |
| `syncWindowEnvStore()` | Mirrors `_env` to `window.__ENV`. |

---

## Examples

### Server-injected config (PHP example)

```php
<script>
  window.__ENV = <?= json_encode([
    'API_URL'    => getenv('API_URL'),
    'SENTRY_DSN' => getenv('SENTRY_DSN'),
    'DEBUG'      => getenv('APP_DEBUG') === '1',
  ]) ?>;
</script>
<script type="module" src="/js/app.js"></script>
```

```js
// app.js
import { env } from './env.js';

fetch(`${env('API_URL')}/users`);
```

### `<script id="__env-data">` block (Rails / Django / etc.)

```html
<script id="__env-data" type="application/json">
  {"API_URL":"https://api.example.com","DEBUG":false}
</script>
```

```js
import { loadFromBackend } from './env.js';

loadFromBackend();
console.log('API:', env('API_URL'));
```

### Lazy config fetch with fallback

```js
import { loadFromUrl, env } from './env.js';

async function bootstrap() {
  try {
    await loadFromUrl('/api/config', { timeout: 3000 });
  } catch (err) {
    console.warn('Config endpoint unavailable, using defaults.');
  }

  const apiUrl = env('API_URL', 'http://localhost:3000');
  init(apiUrl);
}
```

### Conditional feature flag

```js
import { env } from './env.js';

if (env('FEATURE_NEW_UI', false)) {
  renderNewUI();
} else {
  renderLegacyUI();
}
```

### Environment-aware logging

```js
import { env } from './env.js';

const debug = env('DEBUG', false);
const log = debug ? console.log.bind(console) : () => {};
```

### Testing overrides

```js
import { setEnv, env, resetEnv } from './env.js';

beforeEach(() => setEnv({ API_URL: 'http://test.local', DEBUG: true }));
afterEach(() => resetEnv());

test('uses API_URL from env', () => {
  expect(env('API_URL')).toBe('http://test.local');
});
```

### Snapshotting the current config

```js
import { getEnv } from './env.js';

console.table(getEnv());
// Copy the object into a bug report
```

### Reading config in a Web Worker

```js
// worker.js — no `window`, but the store still works
import { setEnv, env } from './env.js';

self.onmessage = (e) => {
  setEnv(e.data.env);
  self.postMessage({ api: env('API_URL') });
};
```

---

## Best Practices

### Only ship **public** configuration

Anything in `window.__ENV` or a JSON endpoint is visible to every visitor. Never put:

- API secrets
- Private keys
- Database credentials
- Internal service URLs you don't want exposed

Use this module for **public** config only (API base URLs, public keys like Stripe's `pk_*`, Sentry DSNs, feature flags, locale defaults). Secrets belong on the server.

### Load config **before** your app boots

The cleanest pattern:

```js
import { loadFromBackend } from './env.js';
import { startApp } from './app.js';

loadFromBackend();  // sync — reads the server-rendered <script>
startApp();
```

Or, if fetching:

```js
import { loadFromUrl } from './env.js';
import { startApp } from './app.js';

await loadFromUrl('/api/config', { timeout: 5000 });
startApp();
```

### Prefer `mergeEnv` over `setEnv` for additions

`setEnv` wipes the store. If you're adding a single override, use `mergeEnv`:

```js
mergeEnv({ FEATURE_X: true });   // keeps everything else
```

### Treat `loadFromUrl` errors as recoverable

Network hiccups and missing endpoints are common. Catch and provide sensible defaults:

```js
try {
  await loadFromUrl('/api/config');
} catch {
  /* use defaults via env('KEY', fallback) */
}
```

### Don't rely on `window.__ENV` as the source of truth after import

The module syncs **out** to `window.__ENV` on every mutation, but doesn't read **from** it after initialization. If another script mutates `window.__ENV` directly, call `mergeEnv(window.__ENV)` to sync it back in.

### Version your config endpoint

If `loadFromUrl` points at a server you control, version the payload (`{ v: 2, config: { … } }`) so you can evolve the shape without breaking old clients.

### Validate critical keys at startup

The store doesn't validate values. Add explicit checks for required config:

```js
import { env } from './env.js';

for (const key of ['API_URL', 'SENTRY_DSN']) {
  if (!env(key)) throw new Error(`Missing required env: ${key}`);
}
```