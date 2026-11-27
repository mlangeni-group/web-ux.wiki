# perf.js — Performance Measurement Helpers

A minimal set of utilities for measuring elapsed time in the browser, using the high-resolution `performance.now()` clock. Supports both manual start/end timing and one-shot function measurement.

---

## Table of Contents

1. [Overview](#overview)
2. [Installation & Import](#installation--import)
3. [API Reference](#api-reference)
   - [start](#startlabel)
   - [end](#endlabel)
   - [measure](#measurelabel-fn)
4. [Behavior Details](#behavior-details)
5. [Type Reference](#type-reference)
6. [Examples](#examples)
7. [Best Practices](#best-practices)

---

## Overview

`perf.js` is a tiny timing utility built on `performance.now()`, which provides sub-millisecond, monotonic timestamps. It offers two patterns:

| Pattern | Use case |
| --- | --- |
| **`start` / `end`** | Measure a span of code across function boundaries — start a timer at one point, end it later. |
| **`measure`** | Measure a single synchronous function call in place. |

Every measurement is logged to `console.debug` with a `[Perf]` prefix and a duration rounded to two decimal places.

### Why `performance.now()`

- **High resolution** — typically microseconds, compared to `Date.now()`'s milliseconds.
- **Monotonic** — not affected by system clock adjustments.
- **Relative to page load** — timestamps are small, positive numbers.

### Requirements

- A browser or runtime with the `performance` API (all modern browsers and Node ≥ 8.5 via `perf_hooks`, though this module assumes the global).
- ES module support.

---

## Installation & Import

```js
import { start, end, measure } from './perf.js';
```

---

## API Reference

### `start(label)`

Records the current timestamp under `label`. Overwrites any existing timestamp for the same label.

```js
import { start, end } from './perf.js';

start('fetchUsers');
const users = await fetchUsers();
end('fetchUsers');   // → logs "[Perf] fetchUsers: 234.56 ms"
```

#### Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `label` | `string` | Identifier for the measurement. |

#### Behavior

- Stores `performance.now()` in a module-level `marks` object keyed by `label`.
- **No validation** — passing a non-string coerces via object key semantics (`marks[42]` becomes `"42"`). `undefined`/`null` become `"undefined"`/`"null"` keys and are unlikely to collide usefully.
- Calling `start` twice with the same label silently overwrites the first timestamp — the first span is lost.
- Returns `undefined`.

---

### `end(label)`

Closes the measurement started by `start(label)`, logs the elapsed time, and removes the mark.

```js
start('render');
render();
const ms = end('render');   // → 12.34 (and logs to console.debug)
```

#### Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `label` | `string` | The label used with `start`. |

#### Returns

`number` — elapsed milliseconds (with fractional precision). Returns `0` if no mark exists for the label.

#### Behavior

- If no mark exists (never started, or already ended), returns `0` and logs nothing.
- **Falsy-timestamp caveat:** the guard is `if (!marks[label]) return 0;`. If `performance.now()` ever returned `0` (possible very early in page load in some environments), the mark would be treated as missing. In practice this is extremely rare, but it's the reason `end` uses `!marks[label]` rather than `label in marks`.
- The label is deleted from `marks` after the measurement, so it can be reused with a fresh `start`.
- Logs to `console.debug` with two-decimal formatting: `[Perf] <label>: <duration> ms`.

---

### `measure(label, fn)`

Times the synchronous execution of `fn` and logs the duration.

```js
import { measure } from './perf.js';

measure('sortResults', () => {
  results.sort((a, b) => a.score - b.score);
});
// logs: [Perf] sortResults: 3.42 ms
```

#### Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `label` | `string` | Label used in the log message. |
| `fn` | `function` | The function to time. Called with no arguments. |

#### Returns

`number` — elapsed milliseconds.

#### Behavior

- Captures `performance.now()` before and after `fn()`.
- **The return value of `fn` is discarded.** `measure` returns the duration, not the result.
- **`fn` is not awaited.** If `fn` is `async`, the measurement only covers the synchronous part of the function body up to the first `await` — the returned duration will be misleadingly short.
- **If `fn` throws**, the exception propagates and **no measurement is logged**. The `t1`/`console.debug` lines never run, so the timing is lost.
- Does not use the `marks` object, so it's independent of any `start`/`end` labels in flight.

---

## Behavior Details

### Logging

All output goes to `console.debug`, prefixed with `[Perf]`:

```
[Perf] fetchUsers: 234.56 ms
[Perf] sortResults: 3.42 ms
```

Formatting uses `duration.toFixed(2)`, so durations are always shown with exactly two decimals.

> **Note:** `console.debug` is often hidden by default in some browser DevTools configurations. If you don't see `[Perf]` output, either enable verbose/debug logging or change the level in your console filter.

### The `marks` store

```js
const marks = {};   // module-level; shared across all importers in the same bundle
```

- A plain object, not a `Map`.
- Keys are labels; values are timestamps from `performance.now()`.
- **Inherited-property risk:** because `marks` is a plain object, labels like `'toString'` or `'constructor'` would collide with prototype properties. `end('toString')` would read the inherited function (truthy), then `performance.now() - marks['toString']` would be `NaN`, then `toFixed` would throw. Use ordinary label names (alphanumeric identifiers) to avoid this. `'hasOwnProperty'` and similar Object prototype names are also unsafe.

### Precision and units

- Values are in **milliseconds**, fractional.
- `performance.now()` resolution is typically 0.005 ms in modern browsers (clamped for Spectre mitigation); the values you measure will reflect that floor.
- `measure` returns full-precision floats; the console log truncates to two decimals. If you need to accumulate precise timings, use the return value rather than parsing the log.

### Async functions are not fully measured

```js
// Misleading: only times up to the first await
measure('loadData', async () => {
  const data = await fetch('/api/data').then(r => r.json());  // NOT measured
  processData(data);                                          // NOT measured
});
```

For async work, use the start/end pattern around the full `await`:

```js
start('loadData');
const data = await fetch('/api/data').then(r => r.json());
processData(data);
end('loadData');
```

Or write your own wrapper that awaits:

```js
async function measureAsync(label, fn) {
  const t0 = performance.now();
  try {
    return await fn();
  } finally {
    console.debug(`[Perf] ${label}: ${(performance.now() - t0).toFixed(2)} ms`);
  }
}
```

---

## Type Reference

### Exported API

```ts
start(label: string): void
end(label: string): number
measure(label: string, fn: () => void): number
```

### Internal state

| Name | Type | Purpose |
| --- | --- | --- |
| `marks` | `Record<string, number>` | Open timers keyed by label. |

---

## Examples

### Timing a network round-trip

```js
import { start, end } from './perf.js';

start('GET /api/users');
const res = await fetch('/api/users');
const users = await res.json();
const duration = end('GET /api/users');

if (duration > 500) {
  console.warn('Slow request:', duration.toFixed(0), 'ms');
}
```

### Nested measurements

Because labels are arbitrary, you can nest spans for overlapping work:

```js
start('render');
start('render:header');
renderHeader();
end('render:header');

start('render:body');
renderBody();
end('render:body');

end('render');   // includes both inner spans
```

### Timing a synchronous computation

```js
import { measure } from './perf.js';

const duration = measure('dedupeLargeList', () => {
  return dedupe(list);
});
```

### Timing per-item work in a loop

```js
import { measure } from './perf.js';

for (const item of items) {
  measure(`process:${item.id}`, () => process(item));
}
```

> Each iteration logs its own line. For long lists this produces a lot of console output — consider aggregating instead (see below).

### Aggregating timings

Because `measure` returns the duration, you can accumulate stats without touching the console:

```js
import { measure } from './perf.js';

let total = 0;
let count = 0;

for (const item of items) {
  total += measure(`process:${item.id}`, () => process(item));
  count += 1;
}

console.log(`Avg: ${(total / count).toFixed(2)} ms over ${count} items`);
```

### Measuring DOM update cost

```js
import { measure } from './perf.js';

measure('re-render list', () => {
  container.innerHTML = items.map(renderItem).join('');
});
```

### Debugging a suspected slow path

```js
import { start, end } from './perf.js';

start('bootstrap');
await loadConfig();
await loadUser();
renderShell();
end('bootstrap');   // compare across runs to spot regressions
```

---

## Best Practices

### Prefer start/end for anything asynchronous

`measure` is synchronous-only. For promises, time the whole span with `start`/`end` around the `await`, or wrap with your own async-aware helper.

### Use unique, stable labels

- Avoid labels that collide with `Object.prototype` members (`toString`, `constructor`, `valueOf`, `hasOwnProperty`, `__proto__`, etc.).
- Avoid reusing a label while an earlier measurement for it is still open — the earlier timestamp is overwritten silently.

### Don't leak open timers

If a code path can throw before reaching `end`, the mark stays in `marks` forever. Wrap in `try/finally` when an exception is plausible:

```js
import { start, end } from './perf.js';

start('criticalSection');
try {
  doRiskyThing();
} finally {
  end('criticalSection');
}
```

### Keep `[Perf]` output out of production builds

`measure` and `end` always call `console.debug`. To strip them in production, either:

- Replace this module with a no-op stub via your bundler, or
- Add a build-time guard at each call site, or
- Use a custom logger (e.g., `log.js`) and gate `debug` calls behind a level.

### Don't trust a single sample

Garbage collection, JIT warm-up, and CPU throttling can skew individual runs. For meaningful measurements:

- Run the operation multiple times and take the median or p95.
- Warm up with a few iterations first.
- Use the returned float values — not the two-decimal log output — when computing statistics.
- For serious profiling, use the browser's Performance panel (Chrome DevTools → Performance) or `performance.mark`/`performance.measure`, which integrate with the timeline.

### `measure` is not a profiler

It only reports wall-clock duration. For CPU breakdown (which functions are hot), use DevTools flame charts. `perf.js` answers "how long did this take?", not "where did the time go?".