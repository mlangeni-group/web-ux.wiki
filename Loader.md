# loader.js — Loading UI Components

A jQuery-based collection of loading indicators for Bootstrap 5 interfaces: spinners, progress bars, full-page overlays, button loading states, skeleton screens, and a library of animated preset loaders.

---

## Table of Contents

1. [Overview](#overview)
2. [Installation & Import](#installation--import)
3. [Transition Speed](#transition-speed)
4. [Spinners](#spinners)
5. [Progress Bars](#progress-bars)
6. [Page Overlay](#page-overlay)
7. [Button Loading](#button-loading)
8. [Skeleton Screens](#skeleton-screens)
9. [Preset Loaders](#preset-loaders)
10. [Integration with ajax.js](#integration-with-ajaxjs)
11. [Type Reference](#type-reference)
12. [Examples](#examples)

---

## Overview

`loader.js` provides ready-made, Bootstrap-styled loading UI driven by simple imperative function calls. It covers every common loading pattern:

| Concern | API |
| --- | --- |
| Inline spinner in a container | `showSpinner` / `hideSpinner` |
| Determinate or indeterminate progress bar | `showProgress` / `hideProgress` |
| Full-page blocking overlay | `showPageLoader` / `hidePageLoader` |
| Disable a button while an action runs | `loadingButton` |
| Placeholder layout while content loads | `showSkeleton` / `hideSkeleton` |
| Library of animated indicators | Internal `getPresetLoader` (via `showPageLoader`'s `type`) |

### Dependencies

| Module | Purpose |
| --- | --- |
| `jquery` | DOM selection, fade animations, `.data()` storage. |

### Styling assumptions

All markup uses **Bootstrap 5** class names (`spinner-border`, `progress`, `progress-bar`, `spinner-grow`, `placeholder`, `bg-*`, `text-*`, etc.). Load Bootstrap's CSS for correct rendering.

### Requirements

- Browser environment with `document`.
- ES module support.

---

## Installation & Import

```js
import {
  setLoaderTransitionSpeed,
  showSpinner, hideSpinner,
  showProgress, hideProgress,
  showPageLoader, hidePageLoader,
  loadingButton,
  showSkeleton, hideSkeleton,
} from './loader.js';
```

---

## Transition Speed

### `setLoaderTransitionSpeed(ms)`

Sets the fade duration used by every loader show/hide (default **300 ms**).

```js
setLoaderTransitionSpeed(150);   // snappier
setLoaderTransitionSpeed(0);     // instant
```

#### Behavior

- Accepts any value jQuery's `.fadeIn`/`.fadeOut` accepts (number of ms).
- Not validated — passing an invalid type will cause jQuery to fall back to its default (400 ms) or behave unexpectedly.
- Affects spinners, progress bars, and the page overlay uniformly. Skeleton screens don't animate fades (they shimmer via CSS).

---

## Spinners

### `showSpinner(target = '#global-loader')`

Replaces the contents of `target` with a Bootstrap spinner and fades it in.

```html
<div id="global-loader" style="display:none"></div>
```

```js
showSpinner();              // uses '#global-loader'
showSpinner('#users-loader'); // custom target
```

#### Behavior

- **Overwrites** the target's content (via `.html()`).
- Uses jQuery's `.stop(true, true)` to cancel in-flight animations before fading in.
- No-op if the selector matches nothing.

### `hideSpinner(target = '#global-loader')`

Fades out the spinner and **empties** the target when the animation completes.

```js
hideSpinner();
```

#### Behavior

- `.fadeOut(transitionSpeed, () => $el.empty())` — the element's content is removed after fading.
- No-op if the target doesn't exist.
- Calling `hideSpinner` while a `showSpinner` is in progress will cancel it and start the fade-out (thanks to `.stop(true, true)`).

> The default spinner markup is:
> ```html
> <div class="spinner-border fs-2 text-dark mb-3" role="status">
>   <span class="visually-hidden">Loading...</span>
> </div>
> ```

---

## Progress Bars

### `showProgress(percent = 0, options = {})`

Renders (or updates) a Bootstrap progress bar inside the target.

```js
showProgress(0);                              // indeterminate (animated)
showProgress(40);                             // 40%
showProgress(75, { target: '#upload-bar' });  // custom target
showProgress(50, { height: '8px' });          // taller bar
```

#### Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `percent` | `number` | `0` | 0 disables determinate mode and enables the indeterminate animation. |
| `options.target` | `string` | `'#global-progress'` | Container selector. |
| `options.height` | `string` | `'4px'` | Bar height (CSS length). |

#### Behavior

- **First call** — injects the progress bar markup into the target, sets the bar's height, and fades the container in.
- **Subsequent calls** — just updates the width and ARIA value; no re-render or fade.
- **Determinate (`percent > 0`)** — sets width and `aria-valuenow`, removes `progress-bar-animated`.
- **Indeterminate (`percent <= 0`)** — sets width to `100%` and adds `progress-bar-animated` for the Bootstrap striped animation.
- **Percent is not clamped** — passing `150` produces a `150%` width, which the browser silently clamps. Pass a valid 0–100 value.
- If the target doesn't exist, the initial render attempt calls `$(target).html(...)` on an empty set (no-op) and `$bar.length` stays `0`; subsequent calls are effectively no-ops.

### `hideProgress(target = '#global-progress')`

Fades out the progress bar container. Does **not** remove its content, so a later `showProgress` can update the existing bar rather than re-render.

```js
hideProgress();
hideProgress('#upload-bar');
```

> Unlike `hideSpinner`, `hideProgress` does **not** empty the container. Call `showProgress(0)` to reset state before the next use, or remove the element yourself.

---

## Page Overlay

### `showPageLoader(options = {})`

Inserts a full-viewport blocking overlay into the DOM.

```js
showPageLoader();                                   // default spinner
showPageLoader({ type: 'dots', variant: 'success' });
showPageLoader({
  html: '<h2>Loading your dashboard…</h2>',
  container: '#app',
  className: 'bg-dark bg-opacity-50',
  style: { background: 'rgba(0,0,0,0.6)' },
  fadeInDelay: 500,
});
```

#### Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `html` | `string` | — | Custom HTML content. Overrides `type`. |
| `type` | `string` | `'spinner'` | Preset loader: `spinner`, `dots`, `pulse`, `bounce`, `bars`, `ring`, `progress`, `text`. |
| `style` | `object` | `{}` | Extra CSS applied to the overlay. |
| `className` | `string` | `''` | Extra classes on the overlay element. |
| `container` | `string` | `'body'` | Selector where the overlay is appended. |
| `showImmediately` | `boolean` | `true` | If `true`, fades in with `fadeInDelay`. If `false`, leaves the overlay hidden. |
| `fadeInDelay` | `number` | `300` | Fade-in duration (ms). |
| `variant` | `string` | `'primary'` | Bootstrap color variant passed to the preset loader. |
| `loadingClassName` | `string` | `''` | Extra classes on the loader element inside the overlay. |

#### Behavior

- **Idempotent** — if `#page-loader` is already present, it returns immediately (no stacking).
- The overlay has:
  - `id="page-loader"`
  - `position-fixed top-0 start-0 w-100 h-100`
  - Flex centering
  - `background: rgba(255,255,255,0.8)` (overridable via `style`)
  - `z-index: 1055` (above Bootstrap modals, below toasts)
- If `showImmediately` is `false`, the overlay is rendered but not shown; call `showPageLoader()` again or use your own `$('#page-loader').fadeIn()`.

> **Z-index note:** `1055` is Bootstrap's modal default. If you have a modal open, the overlay will sit **above** it, which is usually what you want for a blocking loader — but be aware.

### `hidePageLoader(options = {})`

Fades out and removes the overlay.

```js
hidePageLoader();
hidePageLoader({ fadeOutDelay: 150 });
```

#### Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `fadeOutDelay` | `number` | `300` | Fade-out duration in ms. |

#### Behavior

- Finds `#page-loader`, stops any running animation, fades out, and then removes the element.
- **Bug note:** the callback uses `$(this).remove()`, but `this` inside an arrow function is the enclosing lexical context (the module or the function's `this`), **not** the DOM element. In practice, this means the overlay's content is not automatically removed by that call. In most environments, the element remains in the DOM (hidden) after fade-out. If you need strict cleanup, follow up with `$('#page-loader').remove()`.
- No-op if no overlay is present.

> Because of the cleanup behavior above, **call `hidePageLoader` sparingly** and prefer a pattern that tolerates a lingering hidden element. `showPageLoader` is idempotent, so a leftover hidden overlay won't cause duplicate stacking — but it also won't visually re-appear unless you call `.fadeIn()` manually.

---

## Button Loading

### `loadingButton(selector, options = {})`

Toggles a button into and out of a loading state. Useful for disabling submit buttons during async operations.

```js
loadingButton('#save-btn');                                     // enter loading
loadingButton('#save-btn', { text: 'Saving…' });
loadingButton('#save-btn', { loading: false });                 // restore
```

#### Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `loading` | `boolean` | `true` | `true` to enter loading, `false` to restore. |
| `text` | `string` | `'Loading...'` | Text shown alongside the spinner. |

#### Behavior

**When entering loading** (`loading: true`):

1. Stores the button's original HTML in `$(btn).data('original-text')`.
2. Replaces the HTML with a small Bootstrap spinner followed by:
   - The button's `data-loading-text` attribute, if set.
   - Otherwise, the `text` option.
3. Disables the button (`disabled`).

**When exiting loading** (`loading: false`):

1. Reads `data('original-text')`.
2. If it exists, restores the original HTML.
3. Re-enables the button.

#### Notes

- If `loadingButton` is called twice with `loading: true` before a restore, the **second call overwrites `data('original-text')` with the spinner markup**, losing the original text. Don't double-enter.
- You can set the loading text per button via `data-loading-text`:
  ```html
  <button id="save" data-loading-text="Saving…">Save</button>
  ```
- If the selector matches nothing, all operations are no-ops.
- Does not restore `disabled` state — if the button was already disabled before entering loading, it will be enabled on restore. Reset it manually if needed.

---

## Skeleton Screens

### `showSkeleton(container, options = {})`

Replaces a container's content with a shimmering skeleton layout matching its size.

```js
showSkeleton('#user-card');
showSkeleton('#feed', { rows: 5, animation: 'glow' });
```

#### Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `rows` | `number` | `3` | Number of placeholder lines. Non-finite values default to `3`; values are floored to integers and clamped to a minimum of `1`. |
| `animation` | `string` | `'glow'` | A CSS class name (validated against `/^[a-zA-Z0-9_-]+$/`). Becomes `placeholder-<animation>` if it matches; otherwise the animation class is omitted. |

#### Behavior

- **Injecting shared CSS** — on first call, a `<style id="webux-skeleton-styles">` block is added to `<head>`. It includes:
  - Layout rules for `.webux-skeleton` and `.webux-skeleton__line`.
  - A `@keyframes webux-skeleton-shimmer` animation.
  - A `@media (prefers-reduced-motion: reduce)` block that disables animation for accessibility.
- **Preserves the container's size** — the skeleton is given `width` from the container's `.width()` and `minHeight` from its `.height()` (or `rows * 24px` if height is 0).
- **Marks the container busy** — sets `aria-busy="true"` so screen readers announce the loading state.
- **Empties the container** — replaces existing content (`.empty()`).
- The skeleton root gets `aria-hidden="true"` so screen readers skip decorative placeholders.
- **Row widths rotate** through `[100, 84, 66, 92, 76, 58]%` for a natural-looking layout.
- If the container selector matches nothing, it returns silently.

#### Custom animations

The `placeholder-glow` and `placeholder-wave` animations from Bootstrap can be applied by passing `animation: 'glow'` or `animation: 'wave'` — they add `placeholder-glow` / `placeholder-wave` classes to the skeleton root.

> The built-in shimmer animation is defined **in addition to** Bootstrap's placeholder animation. To use only Bootstrap's, set `animation` to something that doesn't match any Bootstrap class, or provide your own CSS.

### `hideSkeleton(container)`

Clears the container and marks it no longer busy.

```js
hideSkeleton('#user-card');
// Equivalent to: $(container).attr('aria-busy', 'false').empty();
```

#### Behavior

- Empties the container.
- Sets `aria-busy="false"`.
- **Does not** restore the original content — you must render your real content after calling this.

#### Typical pattern

```js
showSkeleton('#user-card', { rows: 4 });

try {
  const user = await fetchUser(id);
  renderUser(user);          // renderUser replaces the container's content
} finally {
  hideSkeleton('#user-card'); // ensures aria-busy is cleared even on error
}
```

> If your `renderUser` already replaces content, `hideSkeleton` mainly serves to reset `aria-busy` and clear the skeleton if rendering failed.

---

## Preset Loaders

`showPageLoader({ type })` uses an internal preset registry to render an animated indicator. Presets are passed as `html`-style strings and receive the `variant` and `loadingClassName` options.

| Type | Description |
| --- | --- |
| `spinner` (default) | Bootstrap `spinner-border`. |
| `dots` | Three `spinner-grow` dots. |
| `pulse` | Three pulsing circles with staggered delay. |
| `bounce` | Three dots bouncing vertically. |
| `bars` | Five vertical bars scaling in sequence. |
| `ring` | Custom spinning ring with a colored border. |
| `progress` | A sliding progress bar (indeterminate). |
| `text` | A simple "Loading…" text. |

### Variant colors

Pass `variant` to change the color for presets that use it:

```js
showPageLoader({ type: 'dots', variant: 'success' });
showPageLoader({ type: 'bars', variant: 'danger' });
```

Valid values are Bootstrap color names: `primary`, `secondary`, `success`, `danger`, `warning`, `info`, `light`, `dark`.

### Custom content

Bypass the presets entirely:

```js
showPageLoader({
  html: `
    <div class="text-center">
      <div class="spinner-border text-primary mb-3" role="status"></div>
      <p class="fw-semibold">Preparing your workspace…</p>
    </div>
  `,
});
```

> Preset animations for `pulse`, `bounce`, `bars`, `ring`, and `progress` inject `<style>` blocks **inline** with the loader markup. If you call `showPageLoader` multiple times across a session, each call injects a fresh copy. They are identical and harmless, but be aware if you inspect the DOM.

---

## Integration with ajax.js

`ajax.js` imports from this module and wires the loader into its request lifecycle. By default:

- The **spinner** loader (`loaderType: 'spinner'`) uses `showSpinner`/`hideSpinner` with `loaderTarget`.
- The **page overlay** loader (`loaderType: 'page-overlay'`) uses `showPageLoader`/`hidePageLoader`.
- Upload progress calls `showProgress(percent, { target })` per progress event.

### Example configuration

```js
import { configure } from './ajax.js';

configure({
  loaderType: 'spinner',
  loaderTarget: '#app-loader',
  showLoader: true,
});
```

### Manual coordination

If you don't use `ajax.js`'s built-in loader, manage it yourself:

```js
import { showPageLoader, hidePageLoader } from './loader.js';

async function loadDashboard() {
  showPageLoader({ type: 'dots' });
  try {
    const [stats, feed] = await Promise.all([fetchStats(), fetchFeed()]);
    render(stats, feed);
  } finally {
    hidePageLoader();
  }
}
```

> Because of the `hidePageLoader` cleanup issue noted above, you may need to add `$('#page-loader').remove()` after `hidePageLoader()` if a hidden overlay causes layout or accessibility issues in your app.

---

## Type Reference

### Exported API

```ts
setLoaderTransitionSpeed(ms: number): void

showSpinner(target?: string): void
hideSpinner(target?: string): void

showProgress(percent?: number, options?: ProgressOptions): void
hideProgress(target?: string): void

showPageLoader(options?: PageLoaderOptions): void
hidePageLoader(options?: { fadeOutDelay?: number }): void

loadingButton(selector: string, options?: ButtonOptions): void

showSkeleton(container: string, options?: SkeletonOptions): void
hideSkeleton(container: string): void
```

### Option types

```ts
interface ProgressOptions {
  target?: string;   // default '#global-progress'
  height?: string;   // default '4px'
}

interface PageLoaderOptions {
  html?: string;
  type?: 'spinner' | 'dots' | 'pulse' | 'bounce' | 'bars' | 'ring' | 'progress' | 'text';
  style?: Record<string, string>;
  className?: string;
  container?: string;          // default 'body'
  showImmediately?: boolean;   // default true
  fadeInDelay?: number;        // default 300
  variant?: string;            // default 'primary'
  loadingClassName?: string;
}

interface ButtonOptions {
  loading?: boolean;   // default true
  text?: string;       // default 'Loading...'
}

interface SkeletonOptions {
  rows?: number;       // default 3
  animation?: string;  // default 'glow'
}
```

### Internal helpers (not exported)

| Helper | Purpose |
| --- | --- |
| `getPresetLoader(type, options)` | Returns the markup string for a named preset. |
| `DEFAULTS` | Default spinner and progress HTML. |
| `transitionSpeed` | Module-level fade duration. |

---

## Examples

### Global spinner for ajax

```html
<div id="global-loader" class="text-center py-4" style="display:none"></div>
```

```js
import { showSpinner, hideSpinner } from './loader.js';

async function fetchUsers() {
  showSpinner('#global-loader');
  try {
    const res = await fetch('/api/users');
    return await res.json();
  } finally {
    hideSpinner('#global-loader');
  }
}
```

### Determinate upload progress

```html
<div id="upload-progress" style="display:none"></div>
```

```js
import { showProgress, hideProgress } from './loader.js';

function onProgress(percent) {
  showProgress(percent, { target: '#upload-progress', height: '6px' });
}

async function uploadFile(file) {
  const form = new FormData();
  form.append('file', file);
  await new Promise((resolve, reject) => {
    const xhr = new XMLHttpRequest();
    xhr.open('POST', '/api/upload');
    xhr.upload.onprogress = (e) => {
      if (e.lengthComputable) onProgress(Math.round((e.loaded / e.total) * 100));
    };
    xhr.onload = () => (xhr.status < 400 ? resolve() : reject(new Error(xhr.statusText)));
    xhr.onerror = reject;
    xhr.send(form);
  });
  hideProgress('#upload-progress');
}
```

### Blocking full-page loader

```js
import { showPageLoader, hidePageLoader } from './loader.js';

async function initializeApp() {
  showPageLoader({ type: 'ring', variant: 'primary' });
  await Promise.all([loadConfig(), loadUser(), loadNotifications()]);
  hidePageLoader();
  $('#page-loader').remove();   // ensure it's fully gone
}
```

### Button loading state

```html
<button id="save" class="btn btn-primary" data-loading-text="Saving…">Save</button>
```

```js
import { loadingButton } from './loader.js';

document.querySelector('#save').addEventListener('click', async () => {
  loadingButton('#save');
  try {
    await saveProfile();
    toastSuccess('Saved!');
  } catch (err) {
    toastError(err.message);
  } finally {
    loadingButton('#save', { loading: false });
  }
});
```

### Skeleton for a card feed

```html
<div id="feed"></div>
```

```js
import { showSkeleton, hideSkeleton } from './loader.js';

async function loadFeed() {
  showSkeleton('#feed', { rows: 5, animation: 'glow' });
  try {
    const items = await fetchFeed();
    const html = items.map(renderCard).join('');
    document.querySelector('#feed').innerHTML = html;
  } finally {
    hideSkeleton('#feed');
    document.querySelector('#feed').innerHTML = html;  // ensure real content
  }
}
```

Better pattern — render into the container first, then call `hideSkeleton` only to reset `aria-busy`:

```js
async function loadFeed() {
  showSkeleton('#feed', { rows: 5 });
  try {
    const items = await fetchFeed();
    document.querySelector('#feed').innerHTML = items.map(renderCard).join('');
  } finally {
    hideSkeleton('#feed');   // clears if fetch failed
  }
}
```

### Multiple independent spinners

```js
import { showSpinner, hideSpinner } from './loader.js';

showSpinner('#users-loader');
showSpinner('#stats-loader');

await Promise.allSettled([fetchUsers(), fetchStats()]);

hideSpinner('#users-loader');
hideSpinner('#stats-loader');
```

### Switching preset types at runtime

```js
import { showPageLoader, hidePageLoader } from './loader.js';

showPageLoader({ type: 'progress' });       // indeterminate bar
await longTask();
hidePageLoader();
$('#page-loader').remove();
```

### Custom loader content

```js
showPageLoader({
  html: `
    <div class="text-center">
      <div class="spinner-border text-primary mb-3" role="status" style="width:3rem;height:3rem"></div>
      <div class="fw-semibold">Preparing your dashboard…</div>
      <small class="text-muted">This should only take a moment.</small>
    </div>
  `,
  className: 'bg-white bg-opacity-75',
});
```