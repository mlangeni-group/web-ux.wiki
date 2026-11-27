# utils.js — Utility Toolkit

A comprehensive, dependency-light utility module covering function control (debounce, throttle, once), async helpers, data structures, storage, clipboard, formatting, validation, randomness, an event bus, theming, lazy loading, and DOM orchestration.

---

## Table of Contents

1. [Overview](#overview)
2. [Installation & Import](#installation--import)
3. [Function Utilities](#function-utilities)
   - [debounce](#debouncefn-delay-options)
   - [debounceLeading](#debounceleadingfn-delay)
   - [throttle](#throttlefn-limit-options)
   - [once](#oncefn)
4. [Async Utilities](#async-utilities)
   - [sleep](#sleepdelay-options)
5. [Data Utilities](#data-utilities)
   - [clamp](#clampvalue-min-max)
   - [isPlainObject](#isplainobjectvalue)
   - [deepClone](#deepclonevalue)
   - [deepMerge](#deepmergetarget-source)
6. [Randomness & IDs](#randomness--ids)
   - [randomId](#randomidlength--8)
   - [uuid](#uuid)
7. [Storage](#storage)
8. [Clipboard](#clipboard)
   - [copyToClipboard](#copytoclipboardtext)
9. [Formatting](#formatting)
   - [formatBytes](#formatbytesbytes-decimals--2)
   - [queryString](#querystring)
   - [date](#date)
   - [number](#number)
10. [Validation](#validation)
    - [isEmail](#isemailstr)
    - [isUrl](#isurlvalue-protocols)
    - [isNumeric](#isnumericvalue)
11. [Event Bus](#event-bus)
    - [events](#events)
12. [Theming](#theming)
    - [cozyTheme](#cozythemeoptions)
    - [initColorScheme](#initcolorschemeoptions)
13. [DOM Orchestration](#dom-orchestration)
    - [waitForElement](#waitforelementselector-options)
    - [loadScript](#loadscripturl-attrs)
    - [lazyLoadImages](#lazyloadimagesselector-rootmargin)
    - [scrollTo](#scrolltotarget-offset)
    - [onBreakpoint](#onbreakpointcallback)
    - [triggerTransition](#triggertransitionel-classname-duration)
14. [Type Reference](#type-reference)
15. [Examples](#examples)

---

## Overview

`utils.js` is the shared toolkit for the rest of the library. It provides:

- **Function control**: debounce (leading/trailing/flush/cancel), throttle (leading/trailing/flush/cancel), once.
- **Async**: abortable sleep.
- **Data**: finite clamp, plain-object checks, deep clone (with `structuredClone` and a full fallback), pollution-safe deep merge.
- **Randomness**: unbiased `randomId`, RFC 4122 `uuid`.
- **Storage**: namespaced, versioned, TTL-aware localStorage wrapper.
- **Formatting**: byte sizes, query strings, dates (format + relative), numbers (format + currency).
- **Validation**: email, URL (with protocol allowlist), numeric.
- **Event bus**: `on`/`once`/`off`/`emit`/`clear`/`listenerCount`.
- **Theming**: injectable "cozy" theme CSS and light/dark/system color-scheme manager.
- **DOM**: lazy image loading, dynamic script loading, element waiting, smooth scrolling, breakpoint listener, transition triggers.

### Dependencies

| Module | Purpose |
| --- | --- |
| `jquery` | Used only by `triggerTransition`. |

All other functions are pure browser/DOM/standard-library code.

### Requirements

- Browser environment for DOM/storage/clipboard functions.
- ES module support.
- `structuredClone` (optional — falls back to a custom cloner).
- `crypto.getRandomValues` for `randomId`/`uuid`.

---

## Installation & Import

```js
import {
  debounce, debounceLeading, throttle, once, sleep,
  clamp, isPlainObject, deepClone, deepMerge,
  randomId, uuid,
  storage,
  copyToClipboard,
  formatBytes, queryString, date, number,
  isEmail, isUrl, isNumeric,
  events,
  cozyTheme, initColorScheme,
  lazyLoadImages, loadScript, waitForElement, scrollTo, onBreakpoint, triggerTransition,
} from './utils.js';
```

---

## Function Utilities

### `debounce(fn, delay, options)`

Delays `fn` until `delay` ms have elapsed since the last call. Supports leading execution, trailing execution, and both.

```js
const search = debounce(query => fetchResults(query), 300);
input.addEventListener('input', e => search(e.target.value));
```

#### Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `fn` | `function` | — | The function to debounce. |
| `delay` | `number` | — | Milliseconds to wait. Must be a non-negative finite number. |
| `options.leading` | `boolean` | `false` | Invoke on the leading edge. |
| `options.trailing` | `boolean` | `true` | Invoke on the trailing edge. |

**Throws `TypeError`** if `fn` isn't a function, `delay` isn't a non-negative finite number, or both `leading` and `trailing` are `false`.

#### Returns

A debounced function with two extra methods:

| Method | Description |
| --- | --- |
| `.cancel()` | Cancels the pending call. |
| `.flush()` | Immediately invokes the pending call (if any) and returns its result. |

#### Behavior

- **Leading mode**: the first call in a burst runs immediately; subsequent calls within `delay` are queued for trailing execution (if enabled).
- **Trailing mode**: the last call in a burst runs after `delay` of silence.
- **Both modes**: leading runs immediately; the final call of the burst runs after silence.
- The debounced function **returns the last result** (from the leading or previous trailing run). This is best-effort — it's `undefined` until the first call completes.
- `this` context and arguments are preserved.
- If `leading` is set and the first call fires immediately, the pending trailing call (when both are enabled) uses the **most recent** arguments.

---

### `debounceLeading(fn, delay)`

Shorthand for `debounce(fn, delay, { leading: true, trailing: false })`. Fires only on the first call of a burst.

```js
const onScrollStart = debounceLeading(() => markScrolling(), 150);
```

---

### `throttle(fn, limit, options)`

Invokes `fn` at most once per `limit` ms. Supports leading and trailing execution.

```js
const onScroll = throttle(() => updateHeader(), 100);
window.addEventListener('scroll', onScroll, { passive: true });
```

#### Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `fn` | `function` | — | The function to throttle. |
| `limit` | `number` | — | Minimum ms between invocations. |
| `options.leading` | `boolean` | `true` | Invoke on the leading edge. |
| `options.trailing` | `boolean` | `false` | Invoke on the trailing edge. |

**Throws `TypeError`** if `fn` isn't a function, `limit` isn't a non-negative finite number, or both `leading` and `trailing` are `false`.

#### Returns

A throttled function with `.cancel()` and `.flush()` (same semantics as debounce's).

#### Behavior

- **Leading (default)**: the first call fires immediately; further calls within `limit` are dropped (or queued for trailing, if enabled).
- **Trailing**: the last call within a window fires at the end of the window.
- **Both**: first call fires immediately; the last call within the window fires at window end.
- `this` context and arguments preserved.
- Returns the result of the most recent invocation.

> **Note:** Uses `Date.now()` for timing. If the system clock jumps backward, `remaining > limit` is treated as "fire now" — this matches the standard throttling behavior seen in lodash/underscore.

---

### `once(fn)`

Wraps a function so it runs at most once. Subsequent calls return the first result.

```js
const init = once(() => {
  console.log('init');
  return { ready: true };
});

init();   // logs 'init', returns { ready: true }
init();   // returns { ready: true }, no log
```

- Preserves `this` and arguments for the first call.
- The result is cached and returned on subsequent calls, even after the function's internal state changes.

---

## Async Utilities

### `sleep(delay, options)`

Returns a promise that resolves after `delay` ms. Supports abort signals.

```js
await sleep(1000);

const controller = new AbortController();
setTimeout(() => controller.abort(), 100);
await sleep(5000, { signal: controller.signal });   // rejects early
```

#### Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `delay` | `number` | Milliseconds. Must be a non-negative finite number. |
| `options.signal` | `AbortSignal` | Optional abort signal. |

**Throws `TypeError`** if `delay` is invalid. Rejects with the signal's `reason` (or an `AbortError`) if the signal is already aborted or aborts during the sleep.

---

## Data Utilities

### `clamp(value, min, max)`

Restricts `value` to `[min, max]`.

```js
clamp(15, 0, 10);     // 10
clamp(-5, 0, 10);     // 0
clamp(5, 0, 10);      // 5
```

**Throws `TypeError`** if any argument isn't finite or `min > max`.

---

### `isPlainObject(value)`

Returns `true` only for `{}`-like objects. Returns `false` for `null`, arrays, class instances, `Date`, `Map`, `Set`, and primitives.

```js
isPlainObject({});                          // true
isPlainObject(Object.create(null));         // true
isPlainObject([]);                          // false
isPlainObject(new Date());                  // false
isPlainObject(Object.create({}));           // false (inherited prototype)
```

---

### `deepClone(value)`

Deep clones a value. Uses `structuredClone` when available; otherwise a comprehensive fallback.

```js
const copy = deepClone({ users: [{ name: 'Ada' }], meta: new Map([['v', 1]]) });
copy.users[0].name = 'Grace';   // original unchanged
```

#### Supported types

| Type | `structuredClone` | Fallback |
| --- | --- | --- |
| Plain objects | ✅ | ✅ |
| Arrays | ✅ | ✅ (own property descriptors preserved) |
| `Date` | ✅ | ✅ |
| `RegExp` | ✅ | ✅ |
| `Map` | ✅ | ✅ (recursively cloned keys + values) |
| `Set` | ✅ | ✅ (recursively cloned items) |
| `ArrayBuffer` / TypedArrays / `DataView` | ✅ | ✅ |
| Cyclic references | ✅ | ✅ (via `WeakMap`) |
| Functions | ❌ (throws) | ❌ (throws) |
| DOM nodes | ❌ | ❌ |
| Class instances (non-plain) | ✅ (becomes plain object with same prototype) | ❌ (throws in fallback) |

#### Fallback behavior

- Preserves **property descriptors** (`getters`, `setters`, `enumerable`, `writable`, etc.) via `Object.defineProperty`.
- Copies **symbol keys** via `Reflect.ownKeys`.
- Preserves the **prototype** of cloned objects.
- Detects cycles with a `WeakMap`.
- Throws `TypeError` for values it can't safely clone (functions, DOM nodes, non-plain non-special objects).

---

### `deepMerge(target, source)`

Recursively merges `source` into `target`, returning a new object. Neither input is mutated.

```js
const result = deepMerge(
  { theme: { color: 'blue', radius: 4 } },
  { theme: { color: 'red' } }
);
// { theme: { color: 'red', radius: 4 } }
```

#### Behavior

- Only plain objects are merged recursively. Arrays, primitives, class instances, and functions **replace** the target's value.
- **Prototype pollution safe** — skips `__proto__`, `constructor`, and `prototype` keys at every level.
- Returns a **shallow copy of `target`** at the top level, with merged values for overlapping keys.
- **Throws `TypeError`** if either argument isn't a plain object.

---

## Randomness & IDs

### `randomId(length = 8)`

Generates a URL-safe random string from `[0-9a-z]`, using `crypto.getRandomValues` with **unbiased** rejection sampling.

```js
randomId();       // "a7k2m9p1"
randomId(16);     // "4h8j2l0n6q3r5t7v"
randomId(0);      // ""
```

| Parameter | Type | Default | Constraints |
| --- | --- | --- | --- |
| `length` | `integer` | `8` | 0–1024 |

**Throws `TypeError`** if `length` is not an integer in range. **Throws `Error`** if `crypto.getRandomValues` is unavailable.

#### Properties

- Not cryptographically strong enough for secrets, but fine for IDs and cache keys.
- Output is uniformly distributed (no modulo bias).
- Uses a 16-byte minimum buffer for efficiency even for short IDs.

---

### `uuid()`

Generates a UUID v4 string. Uses `crypto.randomUUID` when available; otherwise builds one from `getRandomValues` bytes with correct version/variant bits.

```js
uuid();   // "9b2b0f2e-4a4c-4d2a-8a9a-1c2b3c4d5e6f"
```

**Throws `Error`** if `crypto` is unavailable.

---

## Storage

A namespaced, versioned wrapper around `localStorage` with optional TTL and JSON serialization.

### `storage.set(key, value, ttlSeconds = null)`

```js
storage.set('user', { name: 'Ada' });
storage.set('token', 'abc123', 3600);   // expires in 1 hour
```

| Parameter | Type | Description |
| --- | --- | --- |
| `key` | `string` | Non-empty key (namespaced automatically). |
| `value` | `any` | JSON-serializable value. |
| `ttlSeconds` | `number \| null` | Lifetime in seconds, or `null` for no expiry. |

**Throws `TypeError`** if:
- `key` is not a non-empty string.
- `ttlSeconds` is not `null` or a non-negative finite number.
- `value` is `undefined`, a function, or a symbol.
- The value is not JSON-serializable (e.g., contains circular references — this surfaces as a `JSON.stringify` `TypeError`).
- The resulting `expires` is not finite (TTL too large).

#### Stored format

```json
{
  "version": 1,
  "value": { "name": "Ada" },
  "expires": 1735689600000
}
```

---

### `storage.get(key)`

Returns the stored value, or `null` if the key doesn't exist, has expired, or has an invalid format.

```js
const user = storage.get('user');   // { name: 'Ada' } or null
```

#### Behavior

- Reads from the namespaced key, falling back to the **raw key** (for compatibility with earlier, non-namespaced data).
- **Auto-cleans corrupt or expired entries** by removing them from storage before returning `null`.
- Validates the version (only `1` is accepted).
- Expired entries (`Date.now() >= expires`) return `null` and are removed.

---

### `storage.remove(key)`

Removes both the namespaced and raw key entries.

```js
storage.remove('user');
```

---

### `storage.clear()`

Removes **all** entries under the `webux:storage:` namespace. Other `localStorage` keys are untouched.

```js
storage.clear();
```

---

## Clipboard

### `copyToClipboard(text)`

Copies `text` to the clipboard, using the Clipboard API or a `textarea` + `execCommand` fallback.

```js
await copyToClipboard('https://example.com');
```

**Throws `TypeError`** if `text` isn't a string. **Throws `Error`** if clipboard access is unavailable or denied.

#### Behavior

- Uses `navigator.clipboard.writeText` when available (secure contexts).
- Falls back to a hidden textarea + `document.execCommand('copy')`.
- Restores focus to the previously focused element after copying.
- Cleans up the temporary textarea even if copying fails.

---

## Formatting

### `formatBytes(bytes, decimals = 2)`

Formats a byte count with a unit suffix (Bytes, KB, MB, GB, TB, PB, EB).

```js
formatBytes(0);           // "0 Bytes"
formatBytes(512);         // "512 Bytes"
formatBytes(1024);        // "1 KB"
formatBytes(1536, 1);     // "1.5 KB"
formatBytes(1e9);         // "953.67 MB"
```

| Parameter | Type | Constraints |
| --- | --- | --- |
| `bytes` | `number` | Non-negative finite number. |
| `decimals` | `integer` | 0–20. |

**Throws `TypeError`** for invalid inputs.

> Uses **binary** units (1024-based) despite the "KB"/"MB" labels. If you need SI units (1000-based), use a different formatter.

---

### `queryString`

#### `queryString.stringify(object)`

Serializes an object into a query string. Arrays become repeated parameters. `null`/`undefined` values are skipped.

```js
queryString.stringify({ q: 'hello', tags: ['a', 'b'], skip: null });
// "q=hello&tags=a&tags=b"
```

**Throws `TypeError`** if `object` isn't a plain object.

#### `queryString.parse(query)`

Parses a query string into an object. Repeated keys become arrays. Strips leading `?` or `#`, and stops at the first `#`.

```js
queryString.parse('?a=1&b=2&a=3');
// { a: ['1', '3'], b: '2' }
```

- Uses `Object.defineProperty` to safely handle keys like `__proto__`.
- Values are strings (URL-decoded by `URLSearchParams`).

---

### `date`

#### `date.format(value, format = 'YYYY-MM-DD')`

Formats a date using a token-based format string.

```js
date.format(new Date(), 'YYYY-MM-DD HH:mm:ss');
// "2025-04-23 14:30:00"
```

| Token | Meaning |
| --- | --- |
| `YYYY` | 4-digit year |
| `MM` | 2-digit month |
| `DD` | 2-digit day |
| `HH` | 2-digit hour (24h) |
| `mm` | 2-digit minute |
| `ss` | 2-digit second |

**Throws `TypeError`** for invalid dates or non-string formats. Unknown tokens are left as-is.

> Token replacement is naive — any literal string containing `MM`, `DD`, etc. will be replaced. Don't use `date.format` for arbitrary text.

#### `date.relativeTime(value)`

Returns a human-readable relative time (e.g., "3 days ago", "in 2 hours") using `Intl.RelativeTimeFormat` with the runtime's default locale.

```js
date.relativeTime(Date.now() - 86_400_000);   // "yesterday" (with numeric: 'auto')
```

**Throws `TypeError`** for invalid dates.

---

### `number`

#### `number.format(num, locales = 'en-US', options = {})`

Wraps `Intl.NumberFormat`.

```js
number.format(1234.56);                             // "1,234.56"
number.format(0.42, 'en-US', { style: 'percent' }); // "42%"
```

**Throws `TypeError`** if `num` isn't a finite number.

#### `number.currency(num, currency = 'USD', locales = 'en-US', options = {})`

Wraps `Intl.NumberFormat` with `style: 'currency'`.

```js
number.currency(19.99);              // "$19.99"
number.currency(19.99, 'EUR', 'de'); // "19,99 €"
```

The module **always** forces `style: 'currency'` and the given `currency`, overriding any conflicting options.

---

## Validation

### `isEmail(str)`

Returns `true` if `str` looks like an email address (simple regex, not RFC-compliant).

```js
isEmail('a@b.co');      // true
isEmail('a b@c.com');   // false
```

---

### `isUrl(value, protocols = ['http:', 'https:'])`

Returns `true` if `value` parses as a `URL` with an allowed protocol.

```js
isUrl('https://example.com');                  // true
isUrl('ftp://example.com');                    // false (default allowlist)
isUrl('ftp://example.com', ['ftp:']);          // true
```

**Returns `false`** (never throws) for non-strings, invalid URLs, or disallowed protocols.

---

### `isNumeric(value)`

Returns `true` if `value` is a number or numeric string representing a finite number.

```js
isNumeric(42);        // true
isNumeric('3.14');    // true
isNumeric('');        // false
isNumeric('abc');     // false
isNumeric('Infinity');// false (not finite)
```

---

## Event Bus

### `events`

A singleton pub/sub bus. Events can be keyed by strings or symbols.

```js
import { events } from './utils.js';

const off = events.on('user:login', (user) => console.log('Welcome', user.name));

events.emit('user:login', { name: 'Ada' });   // logs
events.listenerCount('user:login');            // 1
off();                                         // unsubscribe

events.once('app:ready', () => console.log('ready once'));
events.emit('app:ready');  // logs
events.emit('app:ready');  // no log
```

#### Methods

| Method | Description |
| --- | --- |
| `on(event, fn)` | Subscribe. Returns an unsubscribe function. **Throws `TypeError`** if `fn` isn't a function. |
| `once(event, fn)` | Subscribe for one emission. Returns an unsubscribe function. |
| `off(event, fn?)` | Unsubscribe `fn`, or all listeners for `event` if `fn` is omitted. |
| `emit(event, ...args)` | Call all listeners with `args`. Iterates over a snapshot (safe against mid-emit mutations). |
| `clear(event?)` | Remove all listeners for `event`, or all listeners if `event` is omitted. |
| `listenerCount(event)` | Number of listeners for `event`. |

#### Event name validation

Event names must be **non-empty strings or symbols**. Invalid names throw `TypeError` in `on`, `once`, and `off`. `emit` with an invalid name is a no-op (empty snapshot).

> **Note:** `on` and `once` return `undefined`-safe unsubscribe functions via `events.off`. If the event name is invalid, `on` throws before returning.

---

## Theming

### `cozyTheme(options)`

Injects a "cozy" stylesheet globally, with soft shadows, rounded corners, and smooth transitions.

```js
cozyTheme({
  primaryColor: '#0d6efd',
  backgroundColor: '#f8f9fa',
  borderRadius: '0.75rem',
});
```

#### Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `primaryColor` | `string` | `'#6c757d'` | CSS color for `.btn-primary`. |
| `backgroundColor` | `string` | `'#f8f9fa'` | Body background. |
| `borderRadius` | `string` | `'0.5rem'` | Radius for cards, modals, buttons, etc. |
| `boxShadow` | `string` | `'0 0.5rem 1rem rgba(0,0,0,0.05)'` | Subtle shadow. |

#### Behavior

- Validates each value with `CSS.supports` when available; invalid values throw `TypeError`.
- **Idempotent** — if `#cozy-theme-style` already exists, does nothing.
- Injects `:root` CSS variables (`--webux-cozy-primary`, etc.) and rules for Bootstrap components.
- Respects `prefers-reduced-motion: no-preference` for transitions.
- Includes a `.cozy-blur` backdrop rule and a `.cozy-offcanvas` transition rule (used by `bootstrap.js`).
- After appending the stylesheet, verifies the rule exists; if not, removes the style element and throws `Error`.

---

### `initColorScheme(options)`

Manages light/dark/system color schemes, persisting manual choices and following the OS preference.

```js
const scheme = initColorScheme();

scheme.toggle();          // switch dark ↔ light
scheme.set('system');     // follow OS preference
scheme.destroy();         // remove media-query listener
```

#### Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `storageKey` | `string` | `'color-scheme'` | localStorage key for manual choice. |
| `attribute` | `string` | `'data-bs-theme'` | Attribute to set on the target element. |
| `target` | `Element` | `document.documentElement` | Element to apply the attribute to. |

**Throws `TypeError`** if `target` isn't an element or if `storageKey`/`attribute` isn't a non-empty string.

#### Behavior

- On init, applies `'dark'` or `'light'` based on stored preference or OS preference.
- `'system'` removes the stored preference and applies the OS preference.
- Listens for OS preference changes (using `addEventListener` or `addListener` for older browsers) and updates only if no manual override is stored.
- **Returns an API** with:
  - `toggle()` — flip between `'dark'` and `'light'`.
  - `set(scheme)` — set `'dark'`, `'light'`, or `'system'`.
  - `destroy()` — remove the media-query listener.

---

## DOM Orchestration

### `waitForElement(selector, options)`

Returns a promise that resolves with the first element matching `selector`, polling via `MutationObserver` until it appears or times out.

```js
const el = await waitForElement('#dynamic-content', { timeout: 5000 });
```

#### Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Element` | `document.documentElement` | Root to query. |
| `timeout` | `number` | `5000` | Max ms to wait. `0` disables timeout. |
| `signal` | `AbortSignal` | — | Abort signal. |

**Rejects with `TypeError`** for invalid inputs, an `AbortError` on abort, or `Error` on timeout. Resolves immediately if the element already exists.

**Rejects with `Error`** if `MutationObserver` is unavailable and the element isn't already present.

---

### `loadScript(url, attrs)`

Dynamically loads a `<script>` tag and resolves when it loads.

```js
const script = await loadScript('/vendor/library.js', { crossorigin: 'anonymous' });
```

#### Behavior

- **Rejects with `TypeError`** if the URL isn't a non-empty string, resolves to a non-HTTP/HTTPS/blob URL, or contains embedded credentials.
- **Rejects with `TypeError`** if `attrs` isn't a plain object.
- **`attrs` filtering**: skips `on*` event handlers (security), `src`, `async` (handled separately), and values that are `null`/`undefined`/`false`.
- `async` defaults to `true`; set `async: false` for synchronous scripts.
- Boolean `true` attributes are set with an empty string value.
- On error, removes the `<script>` element and rejects with `Error`.

---

### `lazyLoadImages(selector = 'img[data-src]', rootMargin = '200px')`

Lazy-loads images using `IntersectionObserver`. Falls back to loading all images immediately when `IntersectionObserver` is unavailable.

```js
const stop = lazyLoadImages('img[data-src]');
// later
stop();
```

#### Behavior

- Swaps `data-src` → `src` and `data-srcset` → `srcset` when an image enters the viewport (with the given `rootMargin` buffer).
- Unobserves each image after loading.
- Returns a **disconnect function** to stop observing.
- **Fallback**: without `IntersectionObserver`, all matching images are loaded immediately; returns a no-op disconnect.

> Images added **after** the call are not picked up. Re-run `lazyLoadImages()` after appending new content.

---

### `scrollTo(target, offset = 0)`

Smooth-scrolls to an element (or selector) with an optional offset.

```js
scrollTo('#section-2');            // scroll to element
scrollTo('#section-2', 80);        // leave 80px for a sticky header
scrollTo(element, 60);
```

**Returns `true`** if the element was found and the scroll was initiated; **`false`** otherwise. **Throws `TypeError`** if `offset` is not finite.

---

### `onBreakpoint(callback)`

Listens for Bootstrap-5-style breakpoint changes and invokes `callback(breakpoint)` on transitions (and once at setup).

```js
const off = onBreakpoint((bp) => {
  console.log('Current breakpoint:', bp);   // 'xs' | 'sm' | 'md' | 'lg' | 'xl' | 'xxl'
});
// later
off();
```

#### Breakpoints (Bootstrap 5)

| Name | Min width |
| --- | --- |
| `xs` | 0 |
| `sm` | 576px |
| `md` | 768px |
| `lg` | 992px |
| `xl` | 1200px |
| `xxl` | 1400px |

#### Behavior

- **Throws `TypeError`** if `callback` isn't a function.
- Calls `callback` immediately with the current breakpoint.
- Listens to `resize` (passive) and calls `callback` only when the breakpoint **changes**.
- Returns an unsubscribe function.

---

### `triggerTransition(el, className, duration = 300)`

Adds a CSS class to an element, then removes it after `duration` ms. Useful for one-shot CSS transitions.

```js
triggerTransition('#toast', 'shake', 500);
```

**Throws `TypeError`** if `className` isn't a single non-empty class name (no whitespace allowed) or if `duration` isn't a non-negative finite number.

> Uses `setTimeout` — the timer is not cancellable. If the element is removed before the timeout fires, `.removeClass` is a no-op.

---

## Type Reference

### Exported API

```ts
// Function utilities
debounce<T extends (...args: any[]) => any>(
  fn: T, delay: number, options?: { leading?: boolean; trailing?: boolean }
): T & { cancel(): void; flush(): ReturnType<T> | undefined }
debounceLeading<T extends (...args: any[]) => any>(fn: T, delay: number): T
throttle<T extends (...args: any[]) => any>(
  fn: T, limit: number, options?: { leading?: boolean; trailing?: boolean }
): T & { cancel(): void; flush(): ReturnType<T> | undefined }
once<T extends (...args: any[]) => any>(fn: T): T

// Async
sleep(delay: number, options?: { signal?: AbortSignal }): Promise<void>

// Data
clamp(value: number, min: number, max: number): number
isPlainObject(value: unknown): boolean
deepClone<T>(value: T): T
deepMerge<T extends object, U extends object>(target: T, source: U): T & U

// Randomness
randomId(length?: number): string
uuid(): string

// Storage
storage.set(key: string, value: unknown, ttlSeconds?: number | null): void
storage.get<T = unknown>(key: string): T | null
storage.remove(key: string): void
storage.clear(): void

// Clipboard
copyToClipboard(text: string): Promise<void>

// Formatting
formatBytes(bytes: number, decimals?: number): string
queryString.stringify(object: object): string
queryString.parse(query: string): Record<string, string | string[]>
date.format(value: Date | string | number, format?: string): string
date.relativeTime(value: Date | string | number): string
number.format(num: number, locales?: string | string[], options?: Intl.NumberFormatOptions): string
number.currency(num: number, currency?: string, locales?: string | string[], options?: Intl.NumberFormatOptions): string

// Validation
isEmail(str: unknown): boolean
isUrl(value: unknown, protocols?: string[]): boolean
isNumeric(value: unknown): boolean

// Events
events.on(event: string | symbol, fn: (...args: any[]) => void): () => void
events.once(event: string | symbol, fn: (...args: any[]) => void): () => void
events.off(event: string | symbol, fn?: (...args: any[]) => void): void
events.emit(event: string | symbol, ...args: any[]): void
events.clear(event?: string | symbol): void
events.listenerCount(event: string | symbol): number

// Theming
cozyTheme(options?: CozyThemeOptions): void
initColorScheme(options?: ColorSchemeOptions): {
  toggle(): void;
  set(scheme: 'dark' | 'light' | 'system'): void;
  destroy(): void;
}

// DOM
waitForElement(selector: string, options?: { root?: Element; timeout?: number; signal?: AbortSignal }): Promise<Element>
loadScript(url: string, attrs?: Record<string, string | boolean | number>): Promise<HTMLScriptElement>
lazyLoadImages(selector?: string, rootMargin?: string): () => void
scrollTo(target: string | Element, offset?: number): boolean
onBreakpoint(callback: (bp: string) => void): () => void
triggerTransition(el: string | Element | JQuery, className: string, duration?: number): void
```

### Option types

```ts
interface CozyThemeOptions {
  primaryColor?: string;
  backgroundColor?: string;
  borderRadius?: string;
  boxShadow?: string;
}

interface ColorSchemeOptions {
  storageKey?: string;   // default 'color-scheme'
  attribute?: string;    // default 'data-bs-theme'
  target?: Element;      // default document.documentElement
}
```

---

## Examples

### Debounced search

```js
import { debounce } from './utils.js';

const search = debounce(async (query) => {
  const res = await fetch(`/api/search?q=${encodeURIComponent(query)}`);
  renderResults(await res.json());
}, 300, { leading: false, trailing: true });

input.addEventListener('input', (e) => search(e.target.value));
```

### Throttled scroll handler

```js
import { throttle } from './utils.js';

const updateHeader = throttle(() => {
  header.classList.toggle('scrolled', window.scrollY > 100);
}, 100, { leading: true, trailing: true });

window.addEventListener('scroll', updateHeader, { passive: true });
```

### Abortable delay with retry

```js
import { sleep } from './utils.js';

async function retry(fn, { attempts = 3, delay = 1000, signal } = {}) {
  for (let i = 0; i < attempts; i++) {
    try {
      return await fn();
    } catch (err) {
      if (i === attempts - 1) throw err;
      await sleep(delay * 2 ** i, { signal });
    }
  }
}
```

### Persistent state with TTL

```js
import { storage } from './utils.js';

// Cache API data for one hour
async function getUser(id) {
  const key = `user:${id}`;
  const cached = storage.get(key);
  if (cached) return cached;

  const user = await fetch(`/api/users/${id}`).then(r => r.json());
  storage.set(key, user, 3600);
  return user;
}
```

### Event-driven feature flags

```js
import { events } from './utils.js';

events.on('feature:enabled', (name) => {
  console.log(`Feature "${name}" is now on`);
});

events.emit('feature:enabled', 'dark-mode');
```

### Theme + color scheme

```js
import { cozyTheme, initColorScheme } from './utils.js';

cozyTheme({ primaryColor: '#6f42c1', borderRadius: '0.75rem' });

const scheme = initColorScheme();
document.querySelector('#theme-toggle').addEventListener('click', () => scheme.toggle());
document.querySelector('#theme-system').addEventListener('click', () => scheme.set('system'));
```

### Lazy images + smooth anchor links

```js
import { lazyLoadImages, scrollTo } from './utils.js';

const stopLazy = lazyLoadImages('img[data-src]');

document.querySelectorAll('a[href^="#"]').forEach(link => {
  link.addEventListener('click', (e) => {
    e.preventDefault();
    scrollTo(link.getAttribute('href'), 80);
  });
});
```

### Responsive layout switching

```js
import { onBreakpoint } from './utils.js';

const stop = onBreakpoint((bp) => {
  const isMobile = bp === 'xs' || bp === 'sm';
  layout.classList.toggle('layout-mobile', isMobile);
  layout.classList.toggle('layout-desktop', !isMobile);
});
```

### Wait for a dynamically-mounted widget

```js
import { waitForElement, loadScript } from './utils.js';

await loadScript('https://cdn.example.com/widget.js');
const root = await waitForElement('#widget-root', { timeout: 8000 });
initWidget(root);
```

### Clipboard with user feedback

```js
import { copyToClipboard } from './utils.js';

document.querySelector('#copy-link').addEventListener('click', async () => {
  try {
    await copyToClipboard(location.href);
    toastSuccess('Link copied');
  } catch {
    toastError('Could not copy link');
  }
});
```