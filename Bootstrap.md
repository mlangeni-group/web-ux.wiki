# bootstrap.js — UI Component Helpers

A high-level wrapper around Bootstrap 5 and jQuery that provides imperative, programmatic UI components — modals, offcanvas panels, toasts, alerts, and more — with sensible "cozy" defaults, reduced-motion awareness, and a small notification center.

---

## Table of Contents

1. [Overview](#overview)
2. [Installation & Import](#installation--import)
3. [Global Options](#global-options)
4. [Modals](#modals)
5. [Offcanvas Panels](#offcanvas-panels)
6. [Toasts](#toasts)
7. [Alerts](#alerts)
8. [Tooltips & Popovers](#tooltips--popovers)
9. [Carousel, Collapse, Tabs, Dropdown](#carousel-collapse-tabs-dropdown)
10. [Notification Center](#notification-center)
11. [Accessibility & Motion](#accessibility--motion)
12. [Type Reference](#type-reference)

---

## Overview

`bootstrap.js` wraps the Bootstrap 5 JavaScript API (and jQuery for animation) into simple function calls. Instead of writing markup in HTML and wiring up `data-bs-*` attributes, you call a function with plain options and get back a live Bootstrap instance.

Key features:

- **Imperative components** — create modals, offcanvas, toasts, and alerts entirely from JavaScript.
- **Auto-generated IDs** — every component gets a unique, collision-safe ID.
- **"Cozy" defaults** — blurred modal backdrops, fade transitions, and reduced-motion awareness, configurable globally.
- **Safe content handling** — text is escaped by default; opt into HTML with `html: true`.
- **Toast queueing** — a queued toast system shows one toast at a time.
- **Notification center** — an in-memory store with toast integration.
- **Reduced-motion support** — animations are skipped when the user prefers reduced motion.

### Dependencies

| Module | Purpose |
| --- | --- |
| `jquery` | DOM manipulation and animation (`.animate`, `.slideDown`, event binding). |
| `bootstrap` | Core UI components (`Modal`, `Offcanvas`, `Toast`, `Tooltip`, `Popover`, `Carousel`, `Collapse`, `Tab`, `Dropdown`). |
| `./utils.js` | `events` — event emitter (used by the notification center). |

---

## Installation & Import

```js
import {
  // Global
  setCozyOptions,

  // Tooltips & Popovers
  initTooltipsAndPopovers, tooltip, popover,

  // Components
  modal, offcanvas,
  toast, toastQueue, toastSuccess, toastError, toastWarning,
  alert,
  carousel, collapse, tab, dropdown,

  // Notification center
  notify, getNotifications, markNotificationRead, clearNotifications,
} from './bootstrap.js';
```

Requires the Bootstrap CSS to be loaded on the page for components to render correctly.

---

## Global Options

### `setCozyOptions(opts)`

Merges options into the global "cozy" defaults. These defaults are consulted whenever a component option is not explicitly provided.

```js
setCozyOptions({
  blurBackdrop: false,   // disable the blurred modal backdrop
  toastFade: false,      // disable toast fade animations
});
```

| Option | Type | Default | Applies to |
| --- | --- | --- | --- |
| `blurBackdrop` | `boolean` | `true` | Modal backdrop blur (adds `cozy-blur` class). |
| `modalFade` | `boolean` | `true` | Modal fade transition. |
| `toastFade` | `boolean` | `true` | Toast entrance/exit animation. |
| `offcanvasFade` | `boolean` | `true` | Offcanvas cozy transition class. |
| `alertFade` | `boolean` | `true` | Alert slide-down animation. |
| `smoothError` | `boolean` | `true` | Reserved for smooth error presentation. |

> These are module-level defaults; they are **not** reactive — changing them only affects components created afterward.

---

## Modals

### `modal(options)`

Creates, appends, and shows a Bootstrap modal. Returns the live `bootstrap.Modal` instance.

```js
const m = modal({
  title: 'Delete item?',
  body: 'This action cannot be undone.',
  buttons: [
    { text: 'Cancel', class: 'btn-secondary', dismiss: true },
    { text: 'Delete', class: 'btn-danger', handler: (event, instance) => {
        deleteItem();
        instance.hide();
    }},
  ],
});
```

#### Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `string` | `''` | Modal heading. Rendered as text (escaped). |
| `body` | `string \| Node` | `''` | Modal body content. |
| `buttons` | `Button[]` | `[]` | Footer buttons (see below). |
| `html` | `boolean` | `false` | When `true`, `body` is rendered as HTML. **Only pass trusted content.** |
| `static` | `boolean` | `true` | Disallow closing via backdrop click / Escape key. |
| `fade` | `boolean` | `cozyDefaults.modalFade` | Apply the `fade` class. |
| `blurBackdrop` | `boolean` | `cozyDefaults.blurBackdrop` | Add `cozy-blur` to the backdrop. |
| `customClass` | `string` | `''` | Extra classes on the modal root (validated per class). |

#### Button objects

```ts
{
  text: string;                                   // label
  class?: string;                                 // e.g. 'btn-primary'
  dismiss?: boolean;                              // adds data-bs-dismiss="modal"
  handler?: (event: MouseEvent, instance: bootstrap.Modal) => void;
}
```

#### Behavior

- A unique `id` (`webux-modal-<timestamp>-<seq>`) is generated and wired into `aria-labelledby`.
- On `shown.bs.modal`, the first focusable element receives focus.
- If `blurBackdrop` is enabled, the `.modal-backdrop` receives `cozy-blur` during show/hide.
- The modal element is **removed from the DOM** on `hidden.bs.modal`, so no cleanup is required.
- `static: true` sets Bootstrap's `backdrop: 'static'` and disables keyboard dismissal.

---

## Offcanvas Panels

### `offcanvas(options)`

Creates, appends, and shows a Bootstrap offcanvas panel. Returns the `bootstrap.Offcanvas` instance.

```js
offcanvas({
  title: 'Filters',
  body: filtersFormElement,   // a Node
  placement: 'end',
});
```

#### Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `string` | — | Panel heading (text). |
| `body` | `string \| Node` | — | Panel body content. |
| `html` | `boolean` | `false` | Render `body` as HTML. |
| `placement` | `'start' \| 'end' \| 'top' \| 'bottom'` | `'start'` | Slide-in direction. **Throws `TypeError` for invalid values.** |
| `fade` | `boolean` | `cozyDefaults.offcanvasFade` | Adds the `cozy-offcanvas` class. |

#### Behavior

- The panel is appended to `document.body` and shown immediately.
- A close button (`data-bs-dismiss="offcanvas"`) is included in the header.
- Unlike modals, the element is **not** auto-removed on hide — call `.hide()` and remove it yourself if needed.

---

## Toasts

### `toast(options)`

Creates and shows a Bootstrap toast in a container. Returns the `bootstrap.Toast` instance.

```js
toast({
  title: 'Saved',
  message: 'Your changes were saved.',
  variant: 'success',
  delay: 4000,
});
```

#### Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `string` | `''` | Header text (falls back to the uppercased variant name). |
| `message` | `string` | — | Body text (rendered as plain text). |
| `variant` | `'success' \| 'danger' \| 'warning' \| 'info'` | `'info'` | Color scheme. |
| `delay` | `number` | `5000` | Auto-hide delay in ms. **Must be a non-negative finite number.** |
| `container` | `string` | `'#toast-container'` | CSS selector for the toast container. |
| `fade` | `boolean` | `cozyDefaults.toastFade` | Entrance/exit animation. |
| `assertive` | `boolean` | `variant === 'danger'` | Uses `role="alert"` / `aria-live="assertive"`. |
| `onHidden` | `function` | — | Called after the toast is hidden and removed. |

#### Container resolution

1. If `document.querySelector(container)` finds an element, it's used.
2. If the container is `'#toast-container'` and missing, a fixed bottom-right container is created and appended to `<body>`.
3. If a non-default selector is missing, an `Error` is thrown — except for simple `#id` or `.class` selectors, in which case a container is created with that id/class.

#### Animation

- Honors `prefers-reduced-motion`; animations are skipped when reduced motion is requested.
- Entrance animates opacity and a 20px upward translate over 300ms; exit animates opacity and margin over 200ms, then removes the element.

#### Accessibility

- `danger` (and any toast with `assertive: true`) uses `role="alert"` and `aria-live="assertive"`.
- All others use `role="status"` and `aria-live="polite"`.
- `aria-atomic="true"` is always set.

### `toastQueue(options)`

Queues a toast so that only one displays at a time. Each toast's `onHidden` triggers the next.

```js
toastQueue({ title: 'Step 1', message: 'Starting…' });
toastQueue({ title: 'Step 2', message: 'Almost there…' });
```

> **Note:** `toastQueue` overrides any `onHidden` you pass — don't rely on it for queued toasts.

### Convenience helpers

```js
toastSuccess(message, title = 'Success')
toastError(message, title = 'Error')     // uses the 'danger' variant
toastWarning(message, title = 'Warning')
```

---

## Alerts

### `alert(message, variant = 'info', target = 'body', dismissible = true, fade = cozyDefaults.alertFade)`

Prepends a Bootstrap alert into a target container. Returns a **jQuery object** wrapping the alert (unlike other component functions, which return Bootstrap instances).

```js
alert('Your session will expire soon.', 'warning', '#notifications');
```

#### Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `string` | — | Alert text (escaped). |
| `variant` | `string` | `'info'` | Alert variant; validated against `/^[\w-]+$/`, falling back to `info`. |
| `target` | `string` | `'body'` | Selector for the container. **Throws `Error` if not found.** |
| `dismissible` | `boolean` | `true` | Adds a close button. |
| `fade` | `boolean` | `cozyDefaults.alertFade` | Slides the alert down on insert (0ms with reduced motion). |

> The alert is **prepended**, not appended.

---

## Tooltips & Popovers

### `initTooltipsAndPopovers(scope = 'body')`

Scans a scope for `[data-bs-toggle="tooltip"]` and `[data-bs-toggle="popover"]` elements and initializes them.

```js
initTooltipsAndPopovers();          // whole page
initTooltipsAndPopovers('#sidebar'); // a subtree
```

### `tooltip(element, options = {})` / `popover(element, options = {})`

Create a single instance. Accepts a selector, DOM element, or jQuery object (normalized via `$(element)[0]`).

```js
tooltip('#help-icon', { title: 'Need help?' });
```

> These do **not** guard against a missing element — passing an unmatched selector will throw when Bootstrap dereferences `undefined`. Verify existence first if the selector may be absent.

---

## Carousel, Collapse, Tabs, Dropdown

Convenience wrappers for Bootstrap's interactive components.

### `carousel(selector, options = {})`

Returns a `bootstrap.Carousel` instance, or `null` if the selector doesn't match.

```js
carousel('#hero-carousel', { interval: 3000 });
```

### `collapse(selector, options = {})`

Returns a `bootstrap.Collapse` instance, or `null` if unmatched.

```js
collapse('#faq-item-1');
```

### `tab(selector)`

Activates a tab by its **target** (not the trigger selector). Looks up `[data-bs-target="<selector>"]` and calls `.show()`.

```js
tab('#profile-pane');
```

> Returns `undefined` and does nothing if no matching trigger exists.

### `dropdown(element)`

Returns a `bootstrap.Dropdown` instance for the given element.

```js
dropdown('#settings-menu');
```

> No existence guard — ensure the element exists.

---

## Notification Center

An in-memory notification store that also surfaces each notification as a toast.

### `notify({ title, message, variant = 'info' })`

Adds a notification to the store, shows a toast, and emits a `notification:new` event. Returns the notification `id`.

```js
notify({ title: 'Build complete', message: 'Deployed to staging.', variant: 'success' });
```

> **Note:** The emitted payload is the **entire notifications array**, and the `events` check is `events && events.emit(...)` — this throws a `ReferenceError` if `events` isn't imported (which it is, at module top). Ensure `./utils.js` exports `events`.

#### Notification shape

```ts
{
  id: number;          // Date.now() — may collide if two are created in the same millisecond
  title: string;
  message: string;
  variant: 'info' | 'success' | 'danger' | 'warning';
  read: boolean;
  timestamp: Date;
}
```

### `getNotifications()`

Returns the live `_notifications` array (**not** a copy).

```js
const all = getNotifications();
const unread = all.filter(n => !n.read);
```

### `markNotificationRead(id)`

Sets `read: true` on the matching notification. No-op if not found.

```js
markNotificationRead(notification.id);
```

### `clearNotifications()`

Resets the store to an empty array. The previous array reference is discarded, so any held references become stale.

```js
clearNotifications();
```

### Event integration

```js
import { events } from './utils.js';
events.on('notification:new', (list) => renderBadge(list.filter(n => !n.read).length));
```

---

## Accessibility & Motion

The module takes several steps to remain accessible and respectful of user preferences:

- **ARIA wiring** — modals and offcanvas panels generate `aria-labelledby` pointing at a generated title id; modals set `aria-hidden="true"` on the root.
- **Toast live regions** — toasts use `role="status"`/`aria-live="polite"` by default, switching to `role="alert"`/`aria-live="assertive"` for danger variants.
- **Focus management** — modals focus their first focusable element when shown.
- **Reduced motion** — toasts and alert slide-downs check `prefers-reduced-motion: reduce` and skip animation when set. Modal fade can be disabled via `modalFade`.
- **Static modals** — `static: true` (the default) prevents accidental dismissal via backdrop or Escape; pass `static: false` to allow it.

---

## Type Reference

### Exported API

```ts
// Global
setCozyOptions(opts: Partial<CozyOptions>): void

// Tooltips & Popovers
initTooltipsAndPopovers(scope?: string): void
tooltip(element: string | Element | JQuery, options?: object): bootstrap.Tooltip
popover(element: string | Element | JQuery, options?: object): bootstrap.Popover

// Modals
modal(options?: ModalOptions): bootstrap.Modal

// Offcanvas
offcanvas(options: OffcanvasOptions): bootstrap.Offcanvas

// Toasts
toast(options?: ToastOptions): bootstrap.Toast
toastQueue(options: ToastOptions): void
toastSuccess(message: string, title?: string): bootstrap.Toast
toastError(message: string, title?: string): bootstrap.Toast
toastWarning(message: string, title?: string): bootstrap.Toast

// Alerts
alert(message: string, variant?: string, target?: string, dismissible?: boolean, fade?: boolean): JQuery

// Components
carousel(selector: string, options?: object): bootstrap.Carousel | null
collapse(selector: string, options?: object): bootstrap.Collapse | null
tab(selector: string): void
dropdown(element: string | Element | JQuery): bootstrap.Dropdown

// Notification center
notify(notification: { title: string; message: string; variant?: string }): number
getNotifications(): Notification[]
markNotificationRead(id: number): void
clearNotifications(): void
```

### Option types

```ts
interface CozyOptions {
  blurBackdrop: boolean;
  modalFade: boolean;
  toastFade: boolean;
  offcanvasFade: boolean;
  alertFade: boolean;
  smoothError: boolean;
}

interface ModalOptions {
  title?: string;
  body?: string | Node;
  buttons?: ModalButton[];
  html?: boolean;
  static?: boolean;
  fade?: boolean;
  blurBackdrop?: boolean;
  customClass?: string;
}

interface ModalButton {
  text: string;
  class?: string;
  dismiss?: boolean;
  handler?: (event: MouseEvent, instance: bootstrap.Modal) => void;
}

interface OffcanvasOptions {
  title?: string;
  body?: string | Node;
  html?: boolean;
  placement?: 'start' | 'end' | 'top' | 'bottom';
  fade?: boolean;
}

interface ToastOptions {
  title?: string;
  message?: string;
  variant?: 'success' | 'danger' | 'warning' | 'info';
  delay?: number;
  container?: string;
  fade?: boolean;
  assertive?: boolean;
  onHidden?: () => void;
}
```

### Internal helpers (not exported)

| Helper | Purpose |
| --- | --- |
| `makeId(prefix)` | Generates `prefix-<timestamp>-<sequence>` ids. |
| `appendContent(target, value, allowHtml)` | Appends a `Node`, HTML string, or escaped text. |
| `addClasses(element, value)` | Adds classes validated against `/^[A-Za-z_][A-Za-z\d_-]*$/`. |
| `createButton(text, className, dismiss)` | Builds a footer button element. |
| `showNextToast()` | Internal queue pump. |

---

## Quick-Start Example

```js
import {
  setCozyOptions, modal, offcanvas, toastSuccess, toastError,
  alert, notify, getNotifications, markNotificationRead,
} from './bootstrap.js';

// Tune the cozy defaults
setCozyOptions({ blurBackdrop: false });

// Confirmation modal
modal({
  title: 'Publish changes?',
  body: 'Your edits will go live immediately.',
  buttons: [
    { text: 'Cancel', class: 'btn-secondary', dismiss: true },
    { text: 'Publish', class: 'btn-primary', handler: (e, m) => {
        publish().then(() => { m.hide(); toastSuccess('Published!'); })
                 .catch(err => toastError(err.message));
    }},
  ],
});

// Slide-out settings panel
offcanvas({ title: 'Settings', body: settingsNode, placement: 'end' });

// Inline page alert
alert('Maintenance tonight at 11 PM.', 'warning', '#banner');

// Notification with a toast + badge event
const id = notify({ title: 'New comment', message: 'Ada replied to you.', variant: 'info' });
console.log(getNotifications().length);
markNotificationRead(id);
```