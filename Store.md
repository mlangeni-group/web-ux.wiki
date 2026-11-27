# store.js — Minimal Reactive State Store

A tiny, dependency-free state container with per-key subscriptions. Create a store, read and write values, and subscribe to changes for individual keys — with strict equality checks and safe, idempotent unsubscription.

---

## Table of Contents

1. [Overview](#overview)
2. [Installation & Import](#installation--import)
3. [Quick Start](#quick-start)
4. [API Reference](#api-reference)
   - [create](#createinitialstate--)
   - [get](#getkey)
   - [set](#setkey-value)
   - [subscribe](#subscribekey-fn)
5. [Behavior Details](#behavior-details)
6. [Type Reference](#type-reference)
7. [Examples](#examples)
8. [Limitations & Best Practices](#limitations--best-practices)

---

## Overview

`store.js` is a minimal reactive state primitive. It exposes a single factory, `create`, that returns an object with three methods:

| Method | Purpose |
| --- | --- |
| `get(key?)` | Read one value, or a shallow copy of the whole state. |
| `set(key, value)` | Write a value; notifies subscribers if it changed. |
| `subscribe(key, fn)` | Listen for changes to a specific key; returns an unsubscribe function. |

### Design characteristics

- **Per-key subscriptions** — subscribers are notified only when *their* key changes, not on every write.
- **Strict change detection** — uses `Object.is`, so `NaN → NaN` and `+0 → -0` are handled correctly.
- **Null-prototype state** — the internal state object has no prototype, so keys like `toString` or `constructor` are safe to use.
- **Idempotent unsubscribe** — calling the returned unsubscribe function more than once is harmless.
- **No batching, no deep equality, no middleware** — deliberately minimal. See [Limitations](#limitations--best-practices).

### Requirements

- Any modern JavaScript environment (browser, Node, Deno, Bun).
- ES module support.

---

## Installation & Import

```js
import { create } from './store.js';
```

---

## Quick Start

```js
import { create } from './store.js';

const store = create({ count: 0, user: null });

// Read
store.get('count');        // 0
store.get();               // { count: 0, user: null }

// Subscribe
const unsubscribe = store.subscribe('count', (value, oldValue) => {
  console.log(`count: ${oldValue} → ${value}`);
});

// Write — notifies the subscriber
store.set('count', 1);     // logs: "count: 0 → 1"

// Unsubscribe
unsubscribe();
store.set('count', 2);     // no log
```

---

## API Reference

### `create(initialState = {})`

Creates a new store initialized with the given object.

```js
const store = create({ theme: 'light', page: 1 });
const empty = create();          // starts with {}
```

#### Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `initialState` | `object` | `{}` | Initial key/value pairs. |

#### Returns

```ts
{
  get(key?: string | symbol): any
  set(key: string | symbol, value: any): void
  subscribe(key: string | symbol, fn: (value: any, oldValue: any) => void): () => void
}
```

#### Behavior

- **Throws `TypeError`** if `initialState` is `null`, a non-object, or an array.
- The initial values are **copied** into a new **null-prototype** object via `Object.assign(Object.create(null), initialState)`. The caller's object is not retained.
- Initial values are **not** validated — any values (including `undefined`) are accepted.
- Keys from the initial object are accessible via `get`/`set`/`subscribe`, but **no change notifications fire during creation**.

---

### `get(key)`

Reads a single value, or returns a shallow copy of the whole state.

```js
store.get('theme');    // 'light'
store.get();           // { theme: 'light', page: 1 } — a copy
```

#### Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `key` | `string \| symbol` | Optional. If omitted (zero arguments), returns the full state. |

#### Returns

| Call | Returns |
| --- | --- |
| `get('missing')` | `undefined` |
| `get()` | A **shallow copy** of the internal state (mutating it doesn't affect the store) |

#### Behavior

- Uses `arguments.length` to distinguish `get()` from `get(undefined)`:
  - `get()` → returns the full state.
  - `get(undefined)` → treats `undefined` as the key `"undefined"` and returns that value (usually `undefined`).
- Keys are normalized: symbols are kept as-is; everything else is coerced via `String(key)`. So `get(1)` and `get('1')` are the same key.
- The returned full-state object is a **shallow** copy — top-level keys are independent, but nested objects are shared by reference.

---

### `set(key, value)`

Writes a value and notifies subscribers if the value actually changed.

```js
store.set('theme', 'dark');
store.set('page', 2);
```

#### Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `key` | `string \| symbol` | The key to write. |
| `value` | `any` | The new value. |

#### Behavior

- **Notifies only if the value changed**, per `Object.is`:
  - `Object.is(old, new)` → **no notification**, even if the key existed.
  - `!hadKey` → always notifies (setting a new key counts as a change).
  - `NaN → NaN` → **no notification** (handled correctly by `Object.is`).
  - `+0 → -0` → **notifies** (treated as different values).
- **Subscribers are iterated over a snapshot** of the subscriber set (`[...subscribers]`). If a subscriber unsubscribes (or a new one subscribes) during notification, the current round is unaffected. New subscribers added mid-notification won't fire for the current write.
- **A throwing subscriber aborts the rest.** If a subscriber throws, subsequent subscribers in the same write are **not called**, and the exception propagates to the caller of `set`. If a notify must not break the store, wrap subscriber bodies in `try/catch`.
- The callback receives `(newValue, oldValue)`.
- `set` returns `undefined`.

#### Notification matrix

| Before | After | Notifies? |
| --- | --- | --- |
| key absent | value set | ✅ |
| `1` | `1` | ❌ |
| `1` | `2` | ✅ |
| `NaN` | `NaN` | ❌ |
| `+0` | `-0` | ✅ |
| `{a: 1}` | `{a: 1}` (new object) | ✅ (reference differs) |

---

### `subscribe(key, fn)`

Registers a callback for changes to a specific key. Returns an unsubscribe function.

```js
const off = store.subscribe('theme', (value, old) => {
  document.documentElement.dataset.theme = value;
});

// later
off();
```

#### Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `key` | `string \| symbol` | The key to watch. |
| `fn` | `(newValue, oldValue) => void` | Called whenever the key changes. |

#### Returns

`() => void` — an unsubscribe function.

#### Behavior

- **Throws `TypeError`** if `fn` is not a function.
- The same function can be subscribed multiple times to the same key — each registration is a separate entry in the internal `Set`, so each fires independently. Unsubscribing one removes only that registration.
- Multiple subscribers per key are supported and notified in insertion order.
- The returned unsubscribe function:
  - Is **idempotent** — calling it more than once is safe (subsequent calls are no-ops).
  - Removes the specific `fn` from the key's subscriber set.
  - When the last subscriber for a key is removed, the key's entry is deleted from the internal map.
- Does **not** fire immediately for the current value. It only fires on subsequent `set` calls. To initialize from the current value:
  ```js
  fn(store.get(key));
  store.subscribe(key, fn);
  ```

---

## Behavior Details

### Key normalization

Every `get`, `set`, and `subscribe` normalizes the key:

```js
function normalizeKey(key) {
  return typeof key === 'symbol' ? key : String(key);
}
```

| Input | Normalized |
| --- | --- |
| `'theme'` | `'theme'` |
| `42` | `'42'` |
| `true` | `'true'` |
| `undefined` | `'undefined'` |
| `null` | `'null'` |
| `Symbol('x')` | `Symbol('x')` (unchanged) |

**Consequences:**

- Numeric and string keys collide (`set(42, …)` and `set('42', …)` are the same slot).
- `set(undefined, value)` writes the key `"undefined"` — surprising if you pass an unset variable.
- Symbols are supported as keys but won't be copied by `Object.assign` if they came through `initialState` — the store's internal state is created by `Object.assign` from the user object, so symbol-keyed initial values **are** copied (since `Object.assign` copies own enumerable symbols). However, `get()` returns `{ ...state }`, and spread **also** copies enumerable own symbols, so symbol keys round-trip correctly through `get()`.

### Null-prototype state

```js
const state = Object.assign(Object.create(null), initialState);
```

This makes the internal state object have **no inherited properties**, which means:

- Keys like `'toString'`, `'constructor'`, `'hasOwnProperty'`, `'valueOf'` are **safe** — they don't resolve to prototype methods.
- `hasOwnProperty.call(state, key)` is used instead of `state.hasOwnProperty(key)` for the same reason.
- `JSON.stringify(store.get())` still works because `JSON.stringify` doesn't rely on the prototype for plain own properties.

### Shallow copy semantics

`get()` returns `{ ...state }` — a shallow copy. Common implications:

```js
const state = store.get();
state.theme = 'dark';              // store is NOT changed
state.user.name = 'Ada';           // MUTATES store.user.name! (shared ref)
```

`set('user', { ...store.get('user'), name: 'Ada' })` is the correct pattern for immutable updates.

### Per-key listeners

The internal `listeners` is a `Map<string | symbol, Set<Function>>`. Each key has its own subscriber set, so:

- Writing `theme` does not notify `page` subscribers.
- Subscribers are notified only when `Object.is(old, new)` is `false` (or the key is new).
- A key's listener entry is cleaned up when its last subscriber unsubscribes.

### No full-state subscription

There is **no** `subscribeAll` or `onChange` for the entire store. If you need whole-state observation, subscribe to each key individually, or wrap `set` with your own notification logic.

### No async/debounce

Notifications fire **synchronously** inside `set`. There is no batching, debouncing, or microtask scheduling. If you update many keys in a tight loop, subscribers fire for each write.

### Immutable state only (by convention)

The store does not deep-freeze state. If you `set('user', someObject)` and then mutate `someObject` elsewhere, `get('user')` returns the mutated object, and subscribers will **not** have been notified. Treat values as immutable to make subscriptions reliable.

---

## Type Reference

### Exported API

```ts
create(initialState?: object): Store

interface Store {
  get(key: string | symbol): any;
  get(): Record<string | symbol, any>;
  set(key: string | symbol, value: any): void;
  subscribe(key: string | symbol, fn: Subscriber): Unsubscribe;
}

type Subscriber = (newValue: any, oldValue: any) => void;
type Unsubscribe = () => void;
```

### Internal state

| Name | Type | Purpose |
| --- | --- | --- |
| `state` | `null`-prototype object | The current values. |
| `listeners` | `Map<string \| symbol, Set<Subscriber>>` | Per-key subscriber sets. |
| `normalizeKey` | function | Coerces non-symbol keys to strings. |

---

## Examples

### Theme switcher

```js
import { create } from './store.js';

const store = create({ theme: 'light' });

store.subscribe('theme', (value) => {
  document.documentElement.dataset.theme = value;
});

document.querySelector('#toggle-theme').addEventListener('click', () => {
  store.set('theme', store.get('theme') === 'light' ? 'dark' : 'light');
});
```

### Multiple subscribers to one key

```js
const store = create({ count: 0 });

const offA = store.subscribe('count', (n) => console.log('A:', n));
const offB = store.subscribe('count', (n) => console.log('B:', n));

store.set('count', 1);
// logs: A: 1
// logs: B: 1

offA();
store.set('count', 2);
// logs: B: 2
```

### Initializing a subscriber from the current value

Since `subscribe` doesn't fire immediately, call your handler manually first:

```js
function bindText(store, key, element) {
  const render = (value) => { element.textContent = value; };
  render(store.get(key));            // initial render
  return store.subscribe(key, render);
}

const off = bindText(store, 'theme', document.querySelector('#label'));
```

### Per-key cleanup in a component

```js
import { create } from './store.js';

const store = create({ user: null, cart: [] });

function createCartBadge(container) {
  const render = (cart) => { container.textContent = String(cart.length); };
  render(store.get('cart'));

  const unsubCart = store.subscribe('cart', render);
  const unsubUser = store.subscribe('user', () => { /* … */ });

  return {
    destroy() {
      unsubCart();
      unsubUser();
    },
  };
}
```

### Immutable updates (the safe pattern)

```js
// Replace an array immutably
store.set('cart', [...store.get('cart'), item]);

// Replace an object immutably
const user = store.get('user');
store.set('user', { ...user, name: 'Ada' });
```

### Symbol keys

```js
const ThemeKey = Symbol('theme');
const store = create({ [ThemeKey]: 'light' });

store.get(ThemeKey);             // 'light'
store.set(ThemeKey, 'dark');     // works

store.subscribe(ThemeKey, (v) => applyTheme(v));
```

> Remember: `get()` returns a spread of state, which **does** include symbol-keyed entries, but `JSON.stringify(store.get())` will omit them.

### Safe unsubscribe

```js
const off = store.subscribe('count', handler);
off();
off();     // no error — safe to call repeatedly
```

### Guard against throwing subscribers

```js
const store = create({ data: null });

store.subscribe('data', (v) => render(v));
store.subscribe('data', (v) => { throw new Error('boom'); });
store.subscribe('data', (v) => save(v));   // ← NOT called if the one above throws

// Safer:
store.subscribe('data', (v) => {
  try { riskyRender(v); } catch (e) { console.error(e); }
});
```

### Testing state changes

```js
import { create } from './store.js';

test('notifies only on actual change', () => {
  const store = create({ count: 0 });
  const spy = vi.fn();
  store.subscribe('count', spy);

  store.set('count', 0);   // no change — no call
  store.set('count', 1);   // change — 1 call

  expect(spy).toHaveBeenCalledTimes(1);
  expect(spy).toHaveBeenCalledWith(1, 0);
});
```

### Snapshotting state

```js
const snapshot = store.get();          // shallow copy
localStorage.setItem('state', JSON.stringify(snapshot));
```

---

## Limitations & Best Practices

### What this store deliberately lacks

| Feature | Status |
| --- | --- |
| Deep equality change detection | ❌ — uses `Object.is` (reference equality for objects) |
| Immutable/structural sharing | ❌ — you build new objects yourself |
| Derived/computed values | ❌ — compute in subscribers or wrappers |
| Middleware / plugins | ❌ |
| Whole-store subscription | ❌ — subscribe per key |
| Batching writes | ❌ — each `set` notifies immediately |
| Async/debounced notifications | ❌ |
| Persistence | ❌ — wire it yourself (e.g., in a subscriber) |
| DevTools integration | ❌ |
| State freezing | ❌ — mutate values at your own risk |

If you need most of these, reach for Zustand, Redux, MobX, or Svelte stores.

### Update values immutably

Because change detection is reference-based, always create new objects/arrays:

```js
// ❌ Not detected
const user = store.get('user');
user.name = 'Ada';

// ✅ Detected
store.set('user', { ...store.get('user'), name: 'Ada' });
```

### Don't rely on subscriber ordering

Subscribers fire in insertion order *within the same notification round*, but insertion order across multiple subscriptions is an implementation detail. If subscriber A depends on subscriber B's side effects, compose them explicitly.

### Handle subscriber exceptions

One throwing subscriber prevents later subscribers from running. Either keep subscriber bodies short and defensive, or wrap the risky parts in `try/catch`.

### Symbol-key pitfalls

- `get()` copies own enumerable symbols — fine for reads.
- `JSON.stringify` omits symbol keys — snapshots won't include them.
- `Object.assign` copies own enumerable symbols — `create` handles symbol-keyed initial state correctly.

### Key normalization can surprise

`set(1, x)` and `set('1', y)` write the same slot. If you use numeric or boolean keys, be aware they're stringified. If you pass a possibly-`undefined` variable as a key, it writes the key `"undefined"` — validate keys at the boundary.

### Choose the right subscription granularity

Subscribing to `'cart'` and receiving the whole cart array is fine. Subscribing to `'cart'` and diffing it inside the callback on every change is a sign you might want per-item keys instead (e.g., `cart:${id}`), if your store's shape allows it.

### Test the change-detection edge cases

If a write must notify on every call (e.g., for an event-like signal), don't rely on `set` — set to a unique wrapper or call subscribers directly. `set` is intentionally silent on `Object.is`-equal writes.