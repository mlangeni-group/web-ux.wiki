# log.js — Configurable Console Logger

A tiny, zero-dependency logging utility that wraps `console` with configurable levels and a consistent `[web-ux]` prefix.

---

## Table of Contents

1. [Overview](#overview)
2. [Installation & Import](#installation--import)
3. [Log Levels](#log-levels)
4. [API Reference](#api-reference)
   - [setLevel](#setlevellevel)
   - [debug / info / warn / error](#debug--info--warn--error)
5. [Behavior Details](#behavior-details)
6. [Type Reference](#type-reference)
7. [Examples](#examples)
8. [Best Practices](#best-practices)

---

## Overview

`log.js` is a minimal logging facade. It provides four log methods (`debug`, `info`, `warn`, `error`) that:

- Respect a **global minimum level** (default: `info`).
- Prefix every message with `[web-ux]` for easy filtering in DevTools.
- Delegate to the corresponding native `console` method.

It's designed to be dropped into a larger library or app and swapped for a more capable logger later without touching call sites.

### Why use it

- **Filterable output** — set the level once (e.g., in dev vs. prod) and all call sites respect it.
- **Consistent prefix** — `[web-ux]` makes it trivial to filter the console to library logs only.
- **Cheap abstraction** — no external dependencies, a few hundred bytes.
- **No-op in production** — set the level to `'error'` (or higher) to silence everything but errors.

### Requirements

- A JavaScript environment with a `console` object (browser or Node).
- ES module support.

---

## Installation & Import

```js
import { setLevel, debug, info, warn, error } from './log.js';
```

---

## Log Levels

| Level | Numeric value | Purpose |
| --- | --- | --- |
| `debug` | `0` | Verbose diagnostic output. Development only. |
| `info` | `1` | General informational messages. **Default.** |
| `warn` | `2` | Recoverable issues, deprecations, fallbacks. |
| `error` | `3` | Failures that need attention. |

A message is emitted when its level's numeric value is **greater than or equal to** the current minimum level.

### Filtering matrix

With the current level set to the column header, which messages are shown?

| Emitted level ↓ / Current → | `debug` | `info` | `warn` | `error` |
| --- | --- | --- | --- | --- |
| `debug()` | ✅ | ❌ | ❌ | ❌ |
| `info()` | ✅ | ✅ | ❌ | ❌ |
| `warn()` | ✅ | ✅ | ✅ | ❌ |
| `error()` | ✅ | ✅ | ✅ | ✅ |

> The default level is `'info'`, so `debug` messages are silenced until you call `setLevel('debug')`.

---

## API Reference

### `setLevel(level)`

Sets the minimum level that will be emitted.

```js
import { setLevel } from './log.js';

setLevel('debug');   // show everything
setLevel('warn');    // only warnings and errors
setLevel('error');   // only errors
```

#### Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `level` | `string` | One of `'debug'`, `'info'`, `'warn'`, `'error'`. |

#### Behavior

- **Silently ignores** unknown values. `setLevel('verbose')` is a no-op; the current level is unchanged.
- Accepts only lowercase strings exactly as listed. `'INFO'`, `'Warning'`, etc. are ignored.
- Does **not** validate the input type — passing a number, object, or `undefined` is silently ignored (because `levels[value]` is `undefined`).
- Takes effect immediately for all subsequent log calls.

#### Resetting to the default

There's no dedicated reset function. Call `setLevel('info')` to restore the default behavior.

---

### `debug / info / warn / error`

The four log methods. Each accepts any number of arguments, exactly like `console.log`.

```js
import { debug, info, warn, error } from './log.js';

debug('Cache miss for key', key);
info('App initialized', { version: '1.2.0' });
warn('Retry attempt', attempt, 'of', maxRetries);
error('Request failed', err, { url });
```

#### Signatures

```ts
debug(...args: unknown[]): void
info(...args: unknown[]): void
warn(...args: unknown[]): void
error(...args: unknown[]): void
```

#### Behavior

- Each method calls the matching `console` method (`console.debug`, `console.info`, `console.warn`, `console.error`).
- The first argument is always the literal string `'[web-ux]'`; the caller's arguments follow.

  ```js
  info('Hello', 42);
  // console output: [web-ux] Hello 42
  ```

- When the level is filtered out, the method returns immediately — **arguments are not evaluated lazily**, so any computation you pass as an argument runs regardless. See [Best Practices](#best-practices).

---

## Behavior Details

### Prefix

Every message is prefixed with the literal string `'[web-ux]'` as the **first argument** to the console method, not concatenated into a single string. This preserves object inspection:

```js
info('User', { id: 42, name: 'Ada' });
// Console shows: [web-ux]  User  { id: 42, name: 'Ada' }
```

You can filter in DevTools using `web-ux` as the filter text.

### Console method mapping

| Logger method | Console method |
| --- | --- |
| `debug` | `console.debug` |
| `info` | `console.info` |
| `warn` | `console.warn` |
| `error` | `console.error` |

This matters in some environments: `console.debug` may be hidden by default in DevTools, and `console.info` sometimes renders with a special icon.

### Arguments are not lazy

Because the methods are plain variadic functions, any expression passed as an argument is evaluated **before** the call, even if the level filters the call out:

```js
// JSON.stringify runs even when level is 'error'
debug('State:', JSON.stringify(hugeObject));
```

If serialization is expensive, guard the call manually:

```js
import { debug } from './log.js';
import { isDebugEnabled } from './log.js'; // (not exported by this module — see below)

if (isDebugEnabled) debug('State:', JSON.stringify(hugeObject));
```

This module doesn't export an `isDebugEnabled` helper, but you can implement the pattern by wrapping the level in your own module or by checking a build-time flag.

### No timestamps, colors, or call-site info

The logger does not add timestamps, stack traces, or ANSI colors. If you need those, wrap or replace this module. Its value is consistency, not feature richness.

### Singleton state

`currentLevel` is module-level state, shared across every importer within the same module instance (i.e., the same bundle). In multi-bundle setups, each copy of the module has its own level — set it once per bundle.

---

## Type Reference

### Exported API

```ts
setLevel(level: 'debug' | 'info' | 'warn' | 'error'): void

debug(...args: unknown[]): void
info(...args: unknown[]): void
warn(...args: unknown[]): void
error(...args: unknown[]): void
```

### Internal state

| Name | Type | Purpose |
| --- | --- | --- |
| `levels` | `{ debug: 0, info: 1, warn: 2, error: 3 }` | Numeric severity map. |
| `currentLevel` | `string` | Active minimum level (default `'info'`). |
| `log(level, ...args)` | Internal function | Shared filtering + dispatch. |

---

## Examples

### Configure per environment

```js
import { setLevel } from './log.js';

const isDev = import.meta.env?.MODE === 'development';
setLevel(isDev ? 'debug' : 'error');
```

### Module-scoped logger with context

```js
import { info, warn, error } from './log.js';

const ctx = '[auth]';
info(ctx, 'Session restored');
warn(ctx, 'Token expires in 5 minutes');
error(ctx, 'Refresh failed', err);
```

### Logging objects and errors

```js
import { error } from './log.js';

try {
  await riskyOperation();
} catch (err) {
  error('Operation failed', {
    name: err.name,
    message: err.message,
    cause: err.cause,
  });
}
```

> Passing `err` directly works too, but some console implementations render it minimally. Extracting the useful fields often produces more readable output.

### Temporarily elevating verbosity

```js
import { setLevel, debug } from './log.js';

setLevel('debug');
debug('Inspecting state before save', state);
setLevel('info');   // restore
```

### Replacing with a no-op in production

Set the level to `'error'` if you still want failures visible, or to any value **higher** than `'error'` — but note the allowed set only goes up to `'error'`. To fully silence all logs, you'd need to either:

- Not import the module in production, or
- Provide a build-time alias that points `./log.js` to a stub, or
- Set `setLevel` to an unknown value (which is a no-op and keeps the default `'info'`).

The cleanest approach is to strip calls at build time (e.g., a Vite/Rollup plugin replacing `log.js` with a no-op stub) or to configure your bundler to remove `debug` calls in production.

### Testing with levels

```js
import { setLevel, info } from './log.js';

test('logs are filtered by level', () => {
  const spy = vi.spyOn(console, 'info');
  setLevel('error');
  info('hidden');
  expect(spy).not.toHaveBeenCalled();

  setLevel('info');
  info('visible');
  expect(spy).toHaveBeenCalledWith('[web-ux]', 'visible');
});
```

### Adding a runtime level indicator

```js
import { setLevel, info } from './log.js';

function useVerboseLogging() {
  setLevel('debug');
  info('Verbose logging enabled');
}
```

---

## Best Practices

### Set the level once, at app boot

Import `setLevel` in your entry file and configure it based on the environment:

```js
import { setLevel } from './log.js';
setLevel(import.meta.env.DEV ? 'debug' : 'error');
```

Do this **before** any other module that logs, so early init messages respect the level.

### Keep the prefix

If you wrap this logger with a context helper, keep `'[web-ux]'` in the output by delegating to the exported functions rather than calling `console.*` directly:

```js
import { info as _info } from './log.js';

export const info = (ctx, ...args) => _info(ctx, ...args);
```

### Don't use `debug` for sensitive data

Even at `'debug'`, arguments are passed to `console`, which in browsers is visible in DevTools and (in some setups) captured by telemetry tools. Avoid logging tokens, passwords, PII, and full request bodies at any level.

### Guard expensive `debug` calls

Since arguments are eagerly evaluated, wrap expensive serialization in a guard when you enable debug logging:

```js
import { debug } from './log.js';

let debugEnabled = false;
export function enableDebug() {
  debugEnabled = true;
}

export function traceState(state) {
  if (debugEnabled) debug('state', JSON.stringify(state));
}
```

### Prefer structured arguments over string concatenation

Passing objects as separate arguments keeps the console's expandable inspection intact:

```js
// Good — inspectable
info('Response', { status, duration, size });

// Less good — flattened to a string
info(`Response ${status} in ${duration}ms (${size}b)`);
```

### Handle the production stripping question explicitly

Because the module has no "off" level, decide up front whether you'll:

1. Set the level to `'error'` and accept that errors are logged, or
2. Replace the module with a no-op stub at build time.

Document the choice so contributors don't accidentally ship debug output.