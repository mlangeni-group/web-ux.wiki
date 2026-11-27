# types.d.ts — TypeScript Definitions

TypeScript type declarations for the entire library. This file describes the public API of every module in one place, provides the aggregated `webUx` default export, and serves as machine-readable documentation for consumers using TypeScript.

---

## Table of Contents

1. [Overview](#overview)
2. [Installation & Usage](#installation--usage)
3. [Module Namespaces](#module-namespaces)
   - [ajax](#ajax)
   - [bootstrap](#bootstrap)
   - [encryption](#encryption)
   - [utils](#utils)
   - [env](#env)
   - [loader](#loader)
   - [dom](#dom)
   - [cookie](#cookie)
   - [form](#form)
   - [i18n](#i18n)
   - [store](#store)
   - [log](#log)
   - [perf](#perf)
4. [Shared Interfaces](#shared-interfaces)
5. [The `webUx` Default Export](#the-webux-default-export)
6. [Type Reference Index](#type-reference-index)
7. [Examples](#examples)

---

## Overview

`types.d.ts` is a **single ambient declaration file** that types the entire library. It:

- Declares **namespace objects** (`ajax`, `bootstrap`, `encryption`, etc.) matching each module's named exports.
- Declares **shared interfaces** (`RequestOptions`, `AjaxConfig`, `ToastOptions`, `EncryptedData`, `CookieOptions`, `ValidationOptions`) used across modules.
- Exposes an **aggregated default export**, `webUx`, that nests every namespace.
- Declares the `HttpError` class so it can be referenced as both a value and a type.

### Design

The declarations mirror the runtime shape produced by a typical barrel entry (e.g., an `index.js` that re-exports each module as a namespace). Consumers can import from the package root and get either:

- the **default** `webUx` object, or
- the **named** namespace objects (`ajax`, `utils`, …).

### Caveats

The types are **optimistic**: they describe the intended API but aren't auto-generated from the implementation, so a few signatures are looser or stricter than the runtime. Notable gaps are called out per-module below.

---

## Installation & Usage

```ts
// Namespace-style
import webUx from 'web-ux';

webUx.ajax.get<User>('/api/users');
webUx.utils.debounce(handler, 300);
webUx.toast({ title: 'Saved', variant: 'success' });  // ⚠ see bootstrap note

// Named imports
import { ajax, utils, i18n } from 'web-ux';

await ajax.get<User[]>('/api/users');
```

> **`webUx.bootstrap` is the namespace**, not the Bootstrap library. It contains `modal`, `toast`, and friends. Bootstrap itself is a peer dependency and is not typed here.

---

## Module Namespaces

### `ajax`

Typed surface for the fetch-based HTTP client.

```ts
import type { RequestOptions, AjaxConfig, HttpError } from 'web-ux';
```

#### Key types

##### `RequestOptions`

Extends `Omit<RequestInit, 'body'>`, so all `fetch` options (`headers`, `credentials`, `signal`, etc.) are accepted, with `body` re-typed to allow `data` serialization.

| Property | Type | Notes |
| --- | --- | --- |
| `url` | `string` | Relative or absolute. |
| `data` | `unknown` | Serialized to query (`GET`) or body (others). |
| `body` | `BodyInit \| null` | Explicit body; overrides `data`. |
| `raw` | `boolean` | Return the raw `Response`. |
| `timeout` | `number` | Per-attempt ms. |
| `retries` | `number` | Retry count. |
| `retryDelay` | `number` | Base delay ms. |
| `useExponentialBackoff` | `boolean` | Default `true`. |
| `retryUnsafeMethods` | `boolean` | Allow `POST`/`PATCH` retries. |
| `requestId` | `string` | For `abort(requestId)`. |
| `cache` / `cacheTTL` / `staleIfError` / `maxCacheEntries` | | Cache options. |
| `showLoader` | `boolean` | Per-request loader toggle. |
| `dataType` | `'json' \| 'text' \| 'blob' \| 'arrayBuffer' \| 'response'` | Response parser. |
| `contentType` | `string` | For body serialization. |
| `baseUrl` | `string` | Per-request override. |

##### `AjaxConfig`

Extends `Partial<RequestOptions>` and adds global-only options:

| Property | Type |
| --- | --- |
| `tokenGetter` | `(() => string \| null \| undefined) \| null` |
| `showToasts` | `boolean` |
| `loaderType` | `'spinner' \| 'page-overlay'` |
| `loaderTarget` | `string` |
| `interceptors.beforeRequest` | `Array<(request: RequestOptions) => void>` |
| `interceptors.afterResponse` | `Array<(data: unknown, response: Response) => void>` |
| `interceptors.onError` | `Array<(error: HttpError) => void>` |

##### `HttpError`

Declared as both a value (`class`) and a type:

```ts
class HttpError extends Error {
  status: number;
  response: unknown;
  headers: Headers | null;
}
```

#### API surface

```ts
ajax.configure(options: AjaxConfig): void
ajax.request<T = unknown>(options: RequestOptions): Promise<T>
ajax.get<T = unknown>(url: string, data?: Record<string, unknown>, options?: RequestOptions): Promise<T>
ajax.post<T = unknown>(url: string, data?: unknown, options?: RequestOptions): Promise<T>
ajax.put<T = unknown>(url: string, data?: unknown, options?: RequestOptions): Promise<T>
ajax.patch<T = unknown>(url: string, data?: unknown, options?: RequestOptions): Promise<T>
ajax.del<T = unknown>(url: string, options?: RequestOptions): Promise<T>
ajax.upload<T = unknown>(url, files, extraData?, options?): Promise<T>
ajax.download(url, filename?, options?): Promise<{ success: true }>
ajax.abort(requestId: string): void
ajax.abortAll(): void
ajax.clearCache(): void
ajax.removeCacheEntry(url: string, method?: string, data?: unknown): void
ajax.requestAll<T = unknown>(requests: RequestOptions[], options?: { showLoader?: boolean }): Promise<T[]>
ajax.sse(url, options?): { close(): void; readonly source: EventSource | undefined }
ajax.isPending(): boolean
```

> **Known mismatches with the runtime:**
> - `get`'s `data` is typed as `Record<string, unknown>`, but the runtime accepts any serializable value.
> - `sse`'s `onMessage` is typed `(event: MessageEvent) => void`, which matches the `EventSource.onmessage` signature; `onOpen`/`onError` are typed `(event: Event) => void`, matching the runtime.
> - `request<T>` types the resolved value but not `raw: true`; if `raw` is set, callers must cast to `Response` themselves.

---

### `bootstrap`

Typed surface for the UI helpers. **This is the library namespace, not the Bootstrap framework.**

```ts
bootstrap.setCozyOptions(options: Record<string, boolean>): void
bootstrap.initTooltipsAndPopovers(scope?: string): void
bootstrap.modal(options?): unknown
bootstrap.offcanvas(options?): unknown
bootstrap.toast(options: ToastOptions): unknown
bootstrap.toastSuccess(message: string, title?: string): unknown
bootstrap.toastError(message: string, title?: string): unknown
bootstrap.toastWarning(message: string, title?: string): unknown
bootstrap.toastQueue(options: ToastOptions): void
bootstrap.alert(message, variant?, target?, dismissible?, fade?): object
bootstrap.carousel(selector: string, options?: object): unknown
bootstrap.collapse(selector: string, options?: object): unknown
bootstrap.tab(selector: string): void
bootstrap.popover(element: Element, options?: object): unknown
bootstrap.tooltip(element: Element, options?: object): unknown
bootstrap.dropdown(element: Element): unknown
bootstrap.notify(options: ToastOptions): number
bootstrap.getNotifications(): Array<Notification>
bootstrap.markNotificationRead(id: number): void
bootstrap.clearNotifications(): void
```

#### Notes and gaps

- Return types for the Bootstrap-instance-returning methods are `unknown` (Bootstrap's own types are not imported). If you want real types, install `@types/bootstrap` and cast.
- `toast({ message })` — `message` is optional in `ToastOptions`, but the runtime always tries to render it. The type is permissive; the runtime is lenient for `''`.
- `modal`'s `buttons[].handler` is typed `(event: Event, instance: unknown) => void` — the runtime passes `(event, bootstrap.Modal)`.
- `alert` returns a **jQuery object** at runtime; the type says `object`.
- `notify` takes a `ToastOptions`, but the runtime expects `{ title, message, variant }` and ignores `delay`/`fade`/etc.
- `setCozyOptions` is typed `Record<string, boolean>`, but at runtime any value type is accepted (invalid values fail CSS validation later).

---

### `encryption`

Typed surface for the Web Crypto helpers.

```ts
encryption.encryptAES(plaintext: string, password: string): Promise<string>
encryption.decryptAES(ciphertextBase64: string, password: string): Promise<string>
encryption.importRawKey(key: string): Promise<CryptoKey>
encryption.encryptWithKey(plaintext: string, key: CryptoKey | string): Promise<EncryptedData>
encryption.decryptWithKey(dataBase64: string, ivBase64: string, tagBase64: string, key: CryptoKey | string): Promise<string>
encryption.encryptToJson(plaintext: string, key: CryptoKey | string): Promise<string>
encryption.decryptFromJson(jsonString: string, key: CryptoKey | string): Promise<string>
encryption.sha256(message: string): Promise<string>
encryption.base64: { encode(value: string): string; decode(value: string): string }
encryption.jwt: { decode(token: string): Record<string, unknown> | string | null }
```

#### `EncryptedData`

```ts
interface EncryptedData {
  data: string;   // Base64 ciphertext (tag excluded)
  iv: string;     // Base64 12-byte IV
  tag: string;    // Base64 16-byte GCM tag
  v: string;      // version marker, e.g. 'v1'
}
```

#### Notes

- `jwt.decode` is typed to return `Record<string, unknown> | string | null`. At runtime it returns `object | null` — a **string payload** would be a JSON string like `"hello"`, parsed to a string. The union reflects that.
- `base64` and `jwt` are typed as nested objects rather than namespaces — access via `encryption.base64.encode(…)` etc.

---

### `utils`

Typed surface for the utility toolkit — the largest namespace.

```ts
utils.debounce<T>(fn, delay, options?): T & { cancel(): void; flush(): ReturnType<T> | undefined }
utils.throttle<T>(fn, limit, options?): T & { cancel(): void; flush(): ReturnType<T> | undefined }
utils.debounceLeading<T>(fn, delay): T & { cancel(): void; flush(): ReturnType<T> | undefined }
utils.once<T>(fn): T
utils.sleep(delay, options?): Promise<void>
utils.clamp(value, min, max): number
utils.isPlainObject(value): boolean
utils.deepClone<T>(value: T): T
utils.deepMerge<T>(target: T, source: Partial<T>): T
utils.uuid(): string
utils.randomId(length?): string
utils.queryString: { stringify, parse }
utils.date: { format, relativeTime }
utils.number: { format, currency }
utils.isEmail(value: string): boolean
utils.isUrl(value: string, protocols?): boolean
utils.isNumeric(value: string | number): boolean
utils.storage: { set, get<T>, remove, clear }
utils.copyToClipboard(text: string): Promise<void>
utils.formatBytes(bytes: number, decimals?): string
utils.events: { on, once, off, emit, clear, listenerCount }
utils.cozyTheme(options?): void
utils.lazyLoadImages(selector?, rootMargin?): () => void
utils.loadScript(url, attrs?): Promise<HTMLScriptElement>
utils.waitForElement(selector, options?): Promise<Element>
utils.onBreakpoint(callback): () => void
utils.initColorScheme(options?): { toggle, set, destroy }
utils.scrollTo(target, offset?): boolean
utils.triggerTransition(element: Element, className: string, duration?): void
```

#### Notes and gaps

| Function | Type discrepancy |
| --- | --- |
| `isEmail(value: string)` | Runtime is `unknown`-safe; type requires a string. |
| `isUrl(value: string, …)` | Runtime is `unknown`-safe; type requires a string. |
| `isNumeric(value: string \| number)` | Runtime accepts `unknown`; type is narrower. |
| `waitForElement` `root` | Typed `ParentNode`; runtime requires `querySelector`, which `ParentNode` provides. Good match. |
| `triggerTransition` `element` | Typed `Element`; runtime accepts jQuery objects and selector strings too. |
| `cozyTheme(options?: object)` | `object` is loosely typed; the runtime accepts `CozyThemeOptions`. |
| `deepMerge` | Typed `Partial<T>`, which is slightly wrong — nested partials aren't required by the type but the runtime allows arbitrary depth. |
| `storage.get<T>` | Generic but unvalidated; the stored shape isn't checked at runtime. |

---

### `env`

Typed surface for the environment store.

```ts
env.setEnv(value: Record<string, unknown>): Record<string, unknown>
env.mergeEnv(value: Record<string, unknown>): Record<string, unknown>
env.getEnv(): Record<string, unknown>
env.hasEnv(key: string): boolean
env.resetEnv(value?: Record<string, unknown>): Record<string, unknown>
env.env<T = unknown>(key: string, defaultValue?: T): unknown | T
env.loadFromUrl(url: string, options?): Promise<Record<string, unknown>>
env.loadFromBackend(scriptId?: string): Record<string, unknown>
env.envStore: unknown
```

#### Notes

- `env<T>` is typed `unknown | T`. If the key exists, the value could be anything; if it doesn't, you get `T`. Consumers typically provide a concrete `T` and accept the `unknown`.
- `envStore` is `unknown` — the class instance isn't typed. Use the named functions instead.

---

### `loader`

Typed surface for the loading UI.

```ts
loader.setLoaderTransitionSpeed(ms: number): void
loader.showSpinner(target?: string): void
loader.hideSpinner(target?: string): void
loader.showProgress(percent?: number, options?: object): void
loader.hideProgress(target?: string): void
loader.showPageLoader(options?: object): void
loader.hidePageLoader(options?: object): void
loader.loadingButton(selector: string, loading?: boolean | object): void
loader.showSkeleton(container: string | Element, options?: { rows?: number; animation?: string }): void
loader.hideSkeleton(container: string | Element): void
```

#### Notes and gaps

- `showProgress`'s `options` is `object`; the runtime accepts `{ target?: string; height?: string }`.
- `showPageLoader`'s `options` is `object`; the runtime accepts a much richer object (see the loader README).
- `loadingButton(selector, loading)` is typed with a union — at runtime the second argument is always an options object (`{ loading?, text? }`), **not** a boolean. Calling `loadingButton('#btn', false)` at runtime treats `false` as the options object, so `loading` defaults to `true` — this is a **type/runtime mismatch**. Call `loadingButton('#btn', { loading: false })`.
- `container` in skeleton functions is typed `string | Element`, but the runtime uses jQuery selectors — jQuery accepts both, so this is fine.

---

### `dom`

Typed surface for the DOM helpers.

```ts
dom.scrollTo(target: string | Element, options?: object): void
dom.scrollToTop(): void
dom.isInViewport(element: Element): boolean
dom.serializeForm(form: HTMLFormElement, asJson?: boolean): object | string
dom.getFormData(form: HTMLFormElement): FormData
dom.infiniteScroll(container: string | Element, callback: () => Promise<void>, threshold?: number): { off(): void }
dom.lazyLoad(selector?: string): void
```

#### Notes and gaps

- `dom.scrollTo`'s `target` doesn't include `number`, but the runtime accepts a Y coordinate. The `scrollTo` in `utils` **does not** overlap — they're different functions with different signatures.
- `serializeForm`'s return type is `object | string`; to get proper narrow types, use a generic (the declaration doesn't provide one).
- `getFormData` is typed to return `FormData`, but the runtime returns a plain object. **This is a mismatch.** The runtime's `getFormData` is an alias for `serializeForm(form, false)` returning an object. Use `new FormData(form)` if you need a real `FormData`.
- `isInViewport`'s parameter is typed `Element`; the runtime accepts a selector string too.

---

### `cookie`

Typed surface for the cookie helpers.

```ts
cookie.setCookie(name: string, value: string, daysOrOptions?: number | CookieOptions, path?: string, domain?: string, secure?: boolean): void
cookie.getCookie(name: string): string | null
cookie.deleteCookie(name: string, optionsOrPath?: CookieOptions | string, domain?: string): void
```

#### `CookieOptions`

```ts
interface CookieOptions {
  expires?: Date | string | number;
  maxAge?: number;
  path?: string;
  domain?: string;
  secure?: boolean;
  sameSite?: 'Strict' | 'Lax' | 'None';
}
```

#### Notes

- `expires` typed `Date | string | number` matches the runtime (it calls `new Date(expires)`).
- `sameSite` is a string union — matches the runtime validation.

---

### `form`

Typed surface for form validation and utilities.

```ts
form.addRule(name, rule): void
form.validateField(form, fieldName, rules, options?): boolean
form.validate(formSelector, rules, options?): { destroy(): void }
form.validateAsync(formSelector, rules, options?): { destroy(): void }
form.setValues(formSelector, data): void
form.clear(formSelector): void
form.mask(selector: string, pattern: string): void
form.serializeForm(form, asJson?): Record<string, unknown> | string
form.autoSave(formSelector, saveFn, interval?): { destroy(): void }
form.filePreview(inputSelector: string, previewSelector: string): void
form.charCounter(inputSelector: string, targetSelector: string, max: number): void
form.confirmReset(formSelector: string, message?: string): void
```

#### `ValidationOptions`

```ts
interface ValidationOptions {
  errorClass?: string;
  validClass?: string;
  onSubmit?: (data: Record<string, unknown>, event: SubmitEvent) => unknown;
  onError?: (error: unknown) => void;
  liveValidate?: boolean;
  liveDebounce?: number;
  smooth?: boolean;
  errorSummary?: boolean | string;
}
```

#### Notes and gaps

- `rules` is typed `Record<string, unknown>` — the shape of individual rules isn't constrained, so there's no autocomplete for `required`, `minlength`, etc.
- `addRule`'s `rule` callback's parameters are typed `object` for `form` and `field` (runtime passes jQuery objects).
- `validateAsync` is typed as returning `{ destroy(): void }` synchronously. The runtime also returns the object synchronously (validation is asynchronous, but the binding is sync) — correct.
- `validate`'s `formSelector` type lacks `object` (jQuery), which the runtime accepts. `validateField`'s does include `object`.

---

### `i18n`

Typed surface for translations and formatting.

```ts
i18n.load(translations: Record<string, unknown>, locale?: string): void
i18n.t(key: string, params?: Record<string, unknown>): string
i18n.tp(key: string, count: number, params?: Record<string, unknown>): string
i18n.formatNumber(value: number, options?: Intl.NumberFormatOptions, locale?: string): string
i18n.formatCurrency(value: number, currency: string, options?: Intl.NumberFormatOptions, locale?: string): string
i18n.formatDate(value: string | number | Date, options?: Intl.DateTimeFormatOptions, locale?: string): string
i18n.formatRelativeTime(value: number, unit: Intl.RelativeTimeFormatUnit, options?: Intl.RelativeTimeFormatOptions, locale?: string): string
i18n.setLocale(locale: string): void
i18n.getLocale(): string
```

#### Notes

- `formatRelativeTime`'s `unit` is `Intl.RelativeTimeFormatUnit` (the built-in type), which matches the runtime's validated allow-list.
- `load`'s `translations` is `Record<string, unknown>` — nested plural groups aren't typed.

---

### `store`

Typed surface for the reactive store factory.

```ts
store.create<T extends Record<string, unknown>>(initialState?: T): {
  get(): T;
  get<K extends keyof T>(key: K): T[K];
  set<K extends string | symbol>(key: K, value: unknown): void;
  subscribe<K extends keyof T>(key: K, callback: (value: T[K], previous: T[K] | undefined) => void): () => void;
};
```

#### Notes

- The overloads on `get` use `keyof T` for type-safe access. Since `normalizeKey` stringifies keys at runtime, numeric keys in `T` are keyed by their string form, which is generally fine but worth knowing.
- `subscribe`'s `key` is `keyof T`, so subscribing to keys not in the initial state isn't typed. At runtime, you can subscribe to any key.
- The `previous` argument is typed `T[K] | undefined` — correct, since a first `set` has no previous value.

---

### `log`

Typed surface for the logger.

```ts
log.setLevel(level: 'debug' | 'info' | 'warn' | 'error' | 'none'): void
log.debug(...args: unknown[]): void
log.info(...args: unknown[]): void
log.warn(...args: unknown[]): void
log.error(...args: unknown[]): void
```

#### Notes

- The type includes `'none'` in the `setLevel` union, but the **runtime ignores it** — the implementation only accepts `'debug' | 'info' | 'warn' | 'error'`. Passing `'none'` is a no-op at runtime. To silence logs, use a build-time stub.
- All methods accept `...args: unknown[]`.

---

### `perf`

Typed surface for timing.

```ts
perf.start(label: string): void
perf.end(label: string): number
perf.measure<T>(label: string, fn: () => T): T
```

#### Notes and gaps

- `measure<T>` is typed to return `T` (the result of `fn`), but the **runtime returns the duration number**, discarding `fn`'s result. This is a **type/runtime mismatch.** Treat the declared return as `number`:
  ```ts
  const ms = perf.measure('work', () => { ... }) as unknown as number;
  ```
  Or rely on the declaration and expect a `T` (wrong). Prefer the start/end pattern for reliability.

---

## Shared Interfaces

These interfaces are exported and can be imported directly:

| Interface | Used by | Purpose |
| --- | --- | --- |
| `RequestOptions` | `ajax` | Full request configuration. |
| `AjaxConfig` | `ajax.configure` | Global configuration. |
| `ToastOptions` | `bootstrap` | Toast configuration. |
| `EncryptedData` | `encryption` | Raw-key encryption payload. |
| `CookieOptions` | `cookie` | Cookie attribute configuration. |
| `ValidationOptions` | `form` | Validation behavior configuration. |

```ts
import type {
  RequestOptions,
  AjaxConfig,
  ToastOptions,
  EncryptedData,
  CookieOptions,
  ValidationOptions,
} from 'web-ux';
```

---

## The `webUx` Default Export

The file's default export is a typed aggregate of every namespace:

```ts
declare const webUx: {
  ajax: typeof ajax;
  bootstrap: typeof bootstrap;
  encryption: typeof encryption;
  utils: typeof utils;
  env: typeof env;
  loader: typeof loader;
  dom: typeof dom;
  cookie: typeof cookie;
  form: typeof form;
  i18n: typeof i18n;
  store: typeof store;
  log: typeof log;
  perf: typeof perf;
};

export default webUx;
```

This matches a typical barrel `index.js`:

```js
// index.js
import * as ajax from './ajax.js';
import * as bootstrap from './bootstrap.js';
// …
export default { ajax, bootstrap, encryption, utils, env, loader, dom, cookie, form, i18n, store, log, perf };
export { ajax, bootstrap, /* … */ };
```

### Typed usage

```ts
import webUx from 'web-ux';

webUx.ajax.request<User>({ url: '/api/me' });
webUx.utils.debounce(onInput, 300);
webUx.i18n.t('greeting', { name: 'Ada' });
webUx.log.info('ready');
```

---

## Type Reference Index

| Exported type / value | Kind | Module |
| --- | --- | --- |
| `RequestOptions` | interface | ajax |
| `AjaxConfig` | interface | ajax |
| `HttpError` | class | ajax |
| `ajax` | const | ajax |
| `ToastOptions` | interface | bootstrap |
| `bootstrap` | const | bootstrap |
| `EncryptedData` | interface | encryption |
| `encryption` | const | encryption |
| `utils` | const | utils |
| `env` | const | env |
| `loader` | const | loader |
| `dom` | const | dom |
| `CookieOptions` | interface | cookie |
| `cookie` | const | cookie |
| `ValidationOptions` | interface | form |
| `form` | const | form |
| `i18n` | const | i18n |
| `store` | const | store |
| `log` | const | log |
| `perf` | const | perf |
| `webUx` (default) | const | aggregate |

---

## Examples

### Typed HTTP client

```ts
import { ajax } from 'web-ux';
import type { RequestOptions, HttpError } from 'web-ux';

interface User {
  id: number;
  name: string;
}

async function loadUser(id: number): Promise<User | null> {
  try {
    return await ajax.get<User>(`/api/users/${id}`);
  } catch (err) {
    if (err instanceof ajax.HttpError && err.status === 404) return null;
    throw err;
  }
}
```

### Interceptors with full typing

```ts
import { ajax } from 'web-ux';
import type { AjaxConfig, RequestOptions, HttpError } from 'web-ux';

const config: AjaxConfig = {
  baseUrl: 'https://api.example.com',
  tokenGetter: () => localStorage.getItem('token'),
  interceptors: {
    beforeRequest: [(req: RequestOptions) => req.headers instanceof Headers && req.headers.set('X-Trace', '1')],
    onError: [(err: HttpError) => {
      if (err.status === 401) location.assign('/login');
    }],
  },
};
ajax.configure(config);
```

### Store with inferred state type

```ts
import { store } from 'web-ux';

const s = store.create({ count: 0, user: null as { name: string } | null });

const count: number = s.get('count');
s.subscribe('count', (value, previous) => {
  // value: number, previous: number | undefined
});
```

### Form validation options

```ts
import { form } from 'web-ux';
import type { ValidationOptions } from 'web-ux';

const options: ValidationOptions = {
  liveValidate: true,
  liveDebounce: 400,
  errorSummary: '#errors',
  onSubmit: async (data) => {
    await fetch('/api/save', { method: 'POST', body: JSON.stringify(data) });
  },
};

form.validate('#profile', {
  email: { required: true, email: true },
  password: { required: true, minlength: 8 },
}, options);
```

### Encryption payload

```ts
import { encryption } from 'web-ux';
import type { EncryptedData } from 'web-ux';

const payload: EncryptedData = await encryption.encryptWithKey('secret', key);
const plain = await encryption.decryptWithKey(payload.data, payload.iv, payload.tag, key);
```

### Working around the `perf.measure` mismatch

```ts
import { perf } from 'web-ux';

// The declaration says this returns T, but at runtime it's the duration (number).
const duration = perf.measure('sort', () => list.sort(cmp)) as unknown as number;

// Safer: use start/end
perf.start('sort');
list.sort(cmp);
const ms = perf.end('sort');
```

### Namespace barrel

```ts
import webUx from 'web-ux';

const unsub = webUx.utils.events.on('notification:new', (list) => {
  webUx.bootstrap.toast({ message: `${list.length} new notifications`, variant: 'info' });
});

unsub();
```