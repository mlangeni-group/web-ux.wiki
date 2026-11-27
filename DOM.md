# dom.js — DOM Utilities

A collection of pragmatic DOM and form helpers: smooth scrolling, viewport detection, form serialization, infinite scroll, and lazy image loading. Built on top of jQuery for selector convenience, with native browser APIs underneath for performance-sensitive features.

---

## Table of Contents

1. [Overview](#overview)
2. [Installation & Import](#installation--import)
3. [Scrolling](#scrolling)
   - [scrollTo](#scrolltotarget-options--)
   - [scrollToTop](#scrolltotop)
4. [Viewport Detection](#viewport-detection)
   - [isInViewport](#isinviewportel)
5. [Form Handling](#form-handling)
   - [serializeForm](#serializeformform-asjson--false)
   - [getFormData](#getformdataform)
6. [Infinite Scroll](#infinite-scroll)
7. [Lazy Loading](#lazy-loading)
8. [Type Reference](#type-reference)
9. [Examples](#examples)

---

## Overview

`dom.js` bundles small, commonly-needed browser utilities into a single module:

| Function | Purpose |
| --- | --- |
| `scrollTo` | Smooth-scroll to a selector, element, or Y coordinate. |
| `scrollToTop` | Scroll to the top of the page. |
| `isInViewport` | Check whether an element is fully visible. |
| `serializeForm` | Convert a form into a plain object or JSON string. |
| `getFormData` | Alias for `serializeForm(form, false)`. |
| `infiniteScroll` | Trigger a callback when a scroll container nears its end. |
| `lazyLoad` | Defer loading of images/iframes via `IntersectionObserver`. |

### Dependencies

| Module | Purpose |
| --- | --- |
| `jquery` | Selector convenience, `.serializeArray()`, and event binding for infinite scroll. |

All scrolling and lazy-loading APIs use native browser features (`scrollIntoView`, `scrollTo`, `IntersectionObserver`). No other dependencies.

### Environment

- Browser-only. Requires `window`, `document`, and (for `lazyLoad`) `IntersectionObserver`.
- ES module (`export` syntax).

---

## Installation & Import

```js
import {
  scrollTo, scrollToTop,
  isInViewport,
  serializeForm, getFormData,
  infiniteScroll,
  lazyLoad,
} from './dom.js';
```

---

## Scrolling

### `scrollTo(target, options = {})`

Smooth-scrolls to a target. The target can be a CSS selector, a DOM element, or a numeric Y coordinate.

```js
scrollTo('#section-2');
scrollTo(document.getElementById('footer'));
scrollTo(0, { behavior: 'auto' });   // jump to top, no animation
scrollTo(1200);                      // scroll to y = 1200
```

#### Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `target` | `string \| number \| HTMLElement` | Selector, Y coordinate, or element. |
| `options` | `object` | `behavior` (default `'smooth'`) plus any `ScrollIntoViewOptions`. |

#### Behavior

- **String** → resolved with `document.querySelector`. If no element matches, the function is a no-op.
- **HTMLElement** → scrolled into view directly.
- **Number** → calls `window.scrollTo({ top, left: 0, behavior })`. The `left` is always `0`.
- For element targets, the full options object is spread into `scrollIntoView`, so `block`, `inline`, and `behavior` are all honored.
- `options.behavior` defaults to `'smooth'` for both element and numeric targets.

#### Edge cases

- Passing a non-matching selector silently does nothing (no error).
- Numbers are distinguished from strings — `scrollTo('100')` looks for an element, while `scrollTo(100)` scrolls to y = 100.
- Non-`HTMLElement` objects (e.g., SVG elements, `NodeList`) are not handled and do nothing.

---

### `scrollToTop()`

Scrolls the window to the top with smooth behavior. Shorthand for `window.scrollTo({ top: 0, behavior: 'smooth' })`.

```js
scrollToTop();
```

> No options — always smooth. Use `scrollTo(0, { behavior: 'auto' })` if you need an instant jump.

---

## Viewport Detection

### `isInViewport(el)`

Returns `true` only if the element is **fully** inside the viewport.

```js
if (isInViewport('#promo-banner')) {
  trackImpression('promo-banner');
}

isInViewport(document.querySelector('.hero'));
```

#### Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `el` | `HTMLElement \| string` | Element or CSS selector. |

#### Returns

`boolean` — `false` if the selector matches nothing, the element is missing, or any part of it is outside the viewport.

#### Behavior

Uses `getBoundingClientRect()` and checks:

```js
rect.top    >= 0 &&
rect.left   >= 0 &&
rect.bottom <= innerHeight &&
rect.right  <= innerWidth
```

This is a **strict containment** check:

- An element **partially** visible (e.g., its top is `-5px`) returns `false`.
- Elements larger than the viewport always return `false`.
- It only checks against the window viewport, not scrollable ancestor containers.

> If you need "at least partially visible" semantics, use `rect.top < innerHeight && rect.bottom > 0` (and the horizontal equivalent) instead.

---

## Form Handling

### `serializeForm(form, asJson = false)`

Serializes a form into a plain object (default) or a JSON string. Uses jQuery's `.serializeArray()`, which respects standard form semantics (named fields only, successful controls, checkbox/radio state, etc.).

```js
const data = serializeForm('#signup-form');
// { name: 'Ada', email: 'ada@example.com', interests: ['math', 'code'] }

const json = serializeForm('#signup-form', true);
// '{"name":"Ada","email":"ada@example.com","interests":["math","code"]}'
```

#### Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `form` | `HTMLFormElement \| string` | — | Form element or selector. |
| `asJson` | `boolean` | `false` | When `true`, returns `JSON.stringify(obj)`. |

#### Returns

`object | string` — a plain object of field name → value, or its JSON representation.

#### Multiple values

When the same name appears multiple times (multi-select, checkbox groups, or duplicate inputs), values are collected into an array:

```js
// <input type="checkbox" name="tags" value="a" checked>
// <input type="checkbox" name="tags" value="b" checked>
serializeForm('#form');   // { tags: ['a', 'b'] }
```

The first occurrence stores a string; subsequent occurrences promote it to an array.

#### Notes

- Fields without a `name` attribute are skipped (jQuery behavior).
- Disabled controls and unchecked checkboxes/radios are excluded (standard behavior).
- File inputs yield the file name as a string — **not** a `File` object. For file uploads, use `FormData` directly.
- If the selector matches nothing, `$form.serializeArray()` returns an empty array, and the result is `{}` (or `'{}'`).

---

### `getFormData(form)`

Convenience alias for `serializeForm(form, false)`. Returns the plain-object form.

```js
const data = getFormData('#search-form');
```

> Despite the name, this does **not** return a native `FormData` object. Use `new FormData(formElement)` for that.

---

## Infinite Scroll

### `infiniteScroll(containerSelector, callback, threshold = 100)`

Attaches a scroll listener that invokes an async `callback` when the scroll position is within `threshold` pixels of the bottom. Includes a simple re-entrancy guard so overlapping scroll events don't fire duplicate loads.

```js
const scroller = infiniteScroll('#feed', async () => {
  const nextPage = await fetchPage(currentPage + 1);
  renderItems(nextPage);
}, 200);

// later
scroller.off();
```

#### Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `containerSelector` | `string` | — | Selector for the scroll container, or `window`. |
| `callback` | `() => Promise<void>` | — | Async loader. Must return a promise. |
| `threshold` | `number` | `100` | Pixels from the bottom that trigger loading. |

#### Returns

```ts
{ off(): void }
```

Call `.off()` to unbind the scroll listener.

#### Behavior

- **Scroll container detection** — if `$(containerSelector)[0] === window`, the window/document is used; otherwise the matched element's own scroll metrics apply. Pass `'window'` (or any selector whose first match is `window`) to scroll-track the page.
- **Trigger condition** — `scrollTop + clientHeight >= scrollHeight - threshold`.
- **Re-entrancy guard** — while `callback()` is pending, further scroll events are ignored. When the promise settles (resolve *or* reject), the guard is released. Errors are swallowed — they are **not** rethrown or logged by this module.
- **Callback contract** — return a `Promise`. A non-promise return value will throw `TypeError` at `.then(...)`.

#### Metrics source

| Container | `scrollTop` source | `scrollHeight` source | `clientHeight` source |
| --- | --- | --- | --- |
| `window` | `$(window).scrollTop()` | `document.body.scrollHeight` | `window.innerHeight` |
| element | `el.scrollTop` | `el.scrollHeight` | `el.clientHeight` |

#### Caveats

- Only checks on **scroll**. If the container starts with insufficient content to scroll, it never fires. Prime the first load manually.
- No debounce/throttle beyond the `loading` flag.
- Passing an unmatched selector leaves `$container[0]` as `undefined`, and `$(undefined).on(...)` will not bind — effectively a no-op.
- The `threshold` is not validated; negative or non-numeric values behave unexpectedly.

---

## Lazy Loading

### `lazyLoad(selector = '[data-src]')`

Observes elements matching `selector` and swaps their `data-src` into `src` when they approach the viewport, then unobserves each loaded element.

```js
// Images: <img data-src="/img/hero.jpg" alt="Hero">
lazyLoad();

// Custom selector
lazyLoad('img[data-lazy]');
```

#### Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `selector` | `string` | `'[data-src]'` | CSS selector for elements to lazy-load. |

#### Returns

`void` — the function is fire-and-forget. There's no handle to disconnect the observer early.

#### Behavior

- Creates an `IntersectionObserver` with a `rootMargin` of `0px 0px 200px 0px`, so elements begin loading 200px *before* entering the viewport.
- On intersection:
  1. Reads `data-src`.
  2. Sets it as `src`.
  3. Removes the `data-src` attribute.
  4. Unobserves the element (one-shot).
- Elements are **snapshotted once** at call time with `document.querySelectorAll(selector)`. Elements added later to the DOM are **not** picked up — call `lazyLoad()` again after appending new content.

#### Notes

- If `data-src` is empty or missing, the element is skipped but **remains observed** forever (it's only unobserved after a successful `src` swap).
- Works for any element with a `src` attribute — `<img>`, `<iframe>`, `<video>` — but not for `srcset`, background images, or `<source>` children.
- No cleanup API: if you replace the whole DOM, the observer keeps references to detached nodes until the page is unloaded. For long-lived SPAs with heavy DOM churn, consider a manual `IntersectionObserver` instead.
- Requires browser support for `IntersectionObserver` (all modern browsers).

---

## Type Reference

### Exported API

```ts
scrollTo(
  target: string | number | HTMLElement,
  options?: { behavior?: ScrollBehavior } & ScrollIntoViewOptions,
): void

scrollToTop(): void

isInViewport(el: HTMLElement | string): boolean

serializeForm(form: HTMLFormElement | string, asJson?: boolean): Record<string, string | string[]> | string

getFormData(form: HTMLFormElement | string): Record<string, string | string[]>

infiniteScroll(
  containerSelector: string,
  callback: () => Promise<void>,
  threshold?: number,
): { off: () => void }

lazyLoad(selector?: string): void
```

### Option types

```ts
interface ScrollOptions extends ScrollIntoViewOptions {
  behavior?: 'auto' | 'smooth';
  block?: 'start' | 'center' | 'end' | 'nearest';
  inline?: 'start' | 'center' | 'end' | 'nearest';
}
```

---

## Examples

### Anchor navigation with active state

```js
import { scrollTo, isInViewport } from './dom.js';

document.querySelectorAll('a[href^="#"]').forEach(link => {
  link.addEventListener('click', (e) => {
    e.preventDefault();
    scrollTo(link.getAttribute('href'));
  });
});

const sections = ['#intro', '#features', '#pricing'];
window.addEventListener('scroll', () => {
  const active = sections.find(id => isInViewport(id));
  highlightNav(active);
});
```

### "Back to top" button

```js
import { scrollToTop } from './dom.js';

const btn = document.querySelector('#back-to-top');

window.addEventListener('scroll', () => {
  btn.hidden = window.scrollY < 400;
});

btn.addEventListener('click', scrollToTop);
```

### Submitting a form via ajax

```js
import { serializeForm } from './dom.js';
import { post } from './ajax.js';

document.querySelector('#contact-form').addEventListener('submit', async (e) => {
  e.preventDefault();
  const payload = serializeForm(e.target);   // { name, email, message }
  await post('/api/contact', payload);
});
```

### Multi-value fields

```html
<form id="f">
  <input name="title" value="Hello">
  <input type="checkbox" name="tags" value="js" checked>
  <input type="checkbox" name="tags" value="css" checked>
  <input type="checkbox" name="tags" value="html">
</form>
```

```js
serializeForm('#f');
// { title: 'Hello', tags: ['js', 'css'] }
```

### Infinite scroll feed

```js
import { infiniteScroll } from './dom.js';

let page = 1;
const feed = infiniteScroll('#feed', async () => {
  const res = await fetch(`/api/feed?page=${++page}`);
  const items = await res.json();
  renderItems(items);
  if (!items.length) feed.off();
}, 300);
```

### Lazy-loading images

```html
<img data-src="/img/1.jpg" alt="" width="400" height="300">
<img data-src="/img/2.jpg" alt="" width="400" height="300">
<img data-src="/img/3.jpg" alt="" width="400" height="300">
```

```js
import { lazyLoad } from './dom.js';

lazyLoad();                     // init on page load

// after appending more <img data-src> elements:
document.querySelector('#grid').append(renderMore());
lazyLoad();                     // re-scan
```