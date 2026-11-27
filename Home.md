# Welcome to @mlangeni-group/web-ux

> A browser-first frontend utility toolkit for jQuery and Bootstrap 5 projects — bundle AJAX, UI, i18n, forms, storage, encryption, and environment helpers into one lightweight package.

[![npm version](https://img.shields.io/npm/v/%40mlangeni-group%2Fweb-ux?logo=npm&label=npm)](https://www.npmjs.com/package/@mlangeni-group/web-ux)
[![License](https://img.shields.io/npm/l/%40mlangeni-group%2Fweb-ux?label=license)](https://www.npmjs.com/package/@mlangeni-group/web-ux)
[![Bootstrap 5](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![jQuery](https://img.shields.io/badge/jQuery-3.x-0769AD?logo=jquery&logoColor=white)](https://jquery.com/)

---

## Why web-ux?

Stop re-implementing the same frontend patterns across every project. `@mlangeni-group/web-ux` gives you a single, ergonomic utility layer for modern web apps built on jQuery and Bootstrap 5.

**Designed for teams that want:**

- **Ergonomic AJAX helpers** — caching, retry logic, upload/download support, SSE, and abort handling
- **Bootstrap 5 wrappers** — modals, toasts, alerts, offcanvas, tooltips, popovers, and notifications
- **Form validation & masking** — built-in rules, custom validators, auto-save, and file previews
- **State & storage** — lightweight subscribe-based stores and namespaced local storage
- **i18n & environment config** — runtime translation catalogs and production-hardened env loading
- **Crypto utilities** — Web Crypto AES-GCM, base64, SHA-256, and JWT decoding/verification
- **Loading UX** — spinners, page loaders, skeletons, and progress indicators
- **General utilities** — debounce, throttle, deep merge, clipboard, date/number formatting, and more

---

## Quick Links

| Section | Description |
| --- | --- |
| [Installation](#installation) | Get started in under a minute |
| [Quick Start](#quick-start) | Copy-paste examples for common tasks |
| [Module Reference](#module-reference) | Deep dive into each exported module |
| [Environment Variables](#environment-variables) | Runtime configuration patterns |
| [Browser Conventions](#browser-patterns-and-conventions) | What the toolkit assumes about your runtime |
| [Notes & Limitations](#notes) | Peer dependencies and design intent |

---

## Installation

Install the package and its required browser dependencies:

```bash
npm install @mlangeni-group/web-ux jquery bootstrap jsonwebtoken
```

### Using a plain HTML page

Include jQuery and Bootstrap **before** your bundle:

```html
<script src="/node_modules/jquery/dist/jquery.min.js"></script>
<script src="/node_modules/bootstrap/dist/js/bootstrap.bundle.min.js"></script>
<script type="module" src="dist/web-ux.js"></script>
```

### Importing

Use **named imports** for the modules you need:

```js
import {
  ajax,
  bootstrap,
  form,
  utils,
  env,
  i18n,
  encryption,
  loader,
  cookie,
  store,
  perf,
  dom,
} from '@mlangeni-group/web-ux';
```

Or import the **whole bundle**:

```js
import webUx from '@mlangeni-group/web-ux';

const { ajax, bootstrap, form, utils } = webUx;
```

---

## Quick Start

### 1. Configure the AJAX client

```js
import { ajax } from '@mlangeni-group/web-ux';

ajax.configure({
  baseUrl: '/api',
  timeout: 30000,
  showLoader: true,
  loaderType: 'spinner',
  tokenGetter: () => localStorage.getItem('token'),
  showToasts: true,
});

ajax.get('/users', { page: 1, limit: 20 })
  .then((users) => console.log(users))
  .catch((error) => console.error(error));
```

### 2. Send a POST request

```js
ajax.post('/auth/login', {
  email: 'user@example.com',
  password: 'secret-password',
})
  .then((response) => console.log('Logged in:', response))
  .catch((error) => console.error('Login failed:', error.message));
```

### 3. Use Bootstrap helpers

```js
import { bootstrap } from '@mlangeni-group/web-ux';

bootstrap.toastSuccess('Profile updated successfully');

bootstrap.modal({
  title: 'Are you sure?',
  body: 'This action cannot be undone.',
  buttons: [
    { text: 'Cancel', class: 'btn-secondary', dismiss: true },
    { text: 'Delete', class: 'btn-danger', dismiss: false, handler: () => {
      console.log('Deleted');
    } },
  ],
});
```

### 4. Validate a form

```js
import { form } from '@mlangeni-group/web-ux';

form.validate('#login-form', {
  email: { required: true, email: true },
  password: { required: true, minlength: 8 },
}, {
  onSubmit: (data) => console.log('Form payload:', data),
});
```

### 5. Use the storage utility

```js
import { utils } from '@mlangeni-group/web-ux';

utils.storage.set('user', { id: 1, name: 'Ada' }, 3600);
const user = utils.storage.get('user');
```

---

## Module Reference

### `ajax`

A jQuery-based HTTP helper with caching, retries, upload/download, SSE, and abort support.

**Exports:** `configure`, `request`, `get`, `post`, `put`, `patch`, `del`, `upload`, `download`, `sse`, `clearCache`, `removeCacheEntry`, `abort`, `abortAll`, `isPending`

```js
ajax.configure({
  cache: true,
  cacheTTL: 300,
  retries: 2,
  retryDelay: 1000,
  useExponentialBackoff: true,
});

ajax.get('/api/products', { category: 'books' });
```

---

### `bootstrap`

Simplified wrappers around Bootstrap 5 components.

**Supports:** `initTooltipsAndPopovers`, `modal`, `offcanvas`, `toast`, `toastSuccess`, `toastError`, `toastWarning`, `toastQueue`, `alert`, `carousel`, `collapse`, `tab`, `popover`, `tooltip`, `dropdown`, `notify`

```js
bootstrap.toast({ title: 'Info', message: 'Saved successfully', variant: 'success', delay: 5000 });
bootstrap.alert('Your session is about to expire.', 'warning');
bootstrap.offcanvas({ title: 'Filters', body: '<div>…</div>', placement: 'end' });
```

---

### `form`

Validation, masking, and form automation.

**Validators:** `required`, `minlength`, `maxlength`, `email`, `url`, `pattern`, `match`

**Helpers:** `validateField`, `validate`, `setValues`, `clear`, `mask`, `serializeForm`, `autoSave`, `filePreview`, `charCounter`, `confirmReset`

**Custom rule example:**

```js
form.addRule('strongPassword', (value) => {
  return /^(?=.*[A-Z])(?=.*\d).{8,}$/.test(value)
    ? true
    : 'Password must be at least 8 characters and include one uppercase letter and one number.';
});
```

---

### `encryption`

Web Crypto-based helpers for AES, base64, SHA-256, and JWT.

```js
const secret = 'my-very-secret-key';
const cipher = await encryption.encryptAES('Hello world', secret);
const plain = await encryption.decryptAES(cipher, secret);
```

**Includes:** `encryptAES`, `decryptAES`, `sha256`, `importRawKey`, `encryptWithKey`, `decryptWithKey`, `encryptToJson`, `decryptFromJson`, `base64.encode/decode`, `jwt.decode`, `jwt.verify`

> ⚠️ JWT verification is delegated to the `jsonwebtoken` package.

---

### `utils`

General-purpose browser utilities.

```js
utils.queryString.stringify({ page: 1, q: 'search term' });
utils.date.format(new Date(), 'YYYY-MM-DD');
utils.deepMerge({ a: { b: 1 } }, { a: { c: 2 } });
utils.copyToClipboard('copied text');
```

**Highlights:**

- `debounce`, `throttle`, `once`, `sleep`, `clamp`
- `deepClone`, `deepMerge`, `uuid`, `randomId`
- `storage.set/get/remove/clear` (namespaced)
- `formatBytes`, `queryString.stringify/parse`
- `date.format`, `date.relativeTime`, `number.format`, `number.currency`
- `isEmail`, `isUrl`, `isNumeric`
- `events.on/once/off/emit/clear/listenerCount`
- `lazyLoadImages`, `loadScript`, `waitForElement`, `onBreakpoint`, `initColorScheme`

> 💡 Debounced and throttled functions support `cancel()` and `flush()`. Random IDs use Web Crypto.

---

### `env`

Production-hardened runtime config loading.

```js
env.setEnv({ API_URL: 'https://api.example.com', DEBUG: true });
env.env('API_URL', '/api');
env.getEnv();
env.hasEnv('DEBUG');
env.mergeEnv({ FEATURE_X: true, API_TIMEOUT: 5000 });
env.resetEnv({ API_URL: '/api' });
```

**Load from a JSON script tag:**

```html
<script id="__env-data" type="application/json">
  {"API_URL":"https://api.example.com","DEBUG":true}
</script>
```

```js
env.loadFromBackend();
await env.loadFromUrl('/config/runtime.json', { timeout: 5000, credentials: 'same-origin' });
```

---

### `i18n`

Small translation helper with nested catalog support.

```js
i18n.load({ greeting: 'Hello, {{name}}!', logout: 'Sign out' });
i18n.t('greeting', { name: 'Ada' });

i18n.load({ greeting: 'Bonjour, {{name}}!' }, 'fr');
i18n.setLocale('fr');
i18n.t('greeting', { name: 'Ada' });
```

> Missing keys fall back to English, then to the key itself.

---

### `store`

Subscribe-based state container.

```js
const appStore = store.create({ theme: 'light' });
appStore.subscribe('theme', (value) => console.log('Theme changed:', value));
appStore.set('theme', 'dark');
appStore.get('theme');
```

---

### `loader`

Loading indicators and skeletons for async UI states.

**Page loader presets:** `spinner`, `dots`, `pulse`, `bounce`, `bars`, `ring`, `progress`, `text`

**Helpers:** `showSpinner`, `hideSpinner`, `showProgress`, `hideProgress`, `showPageLoader`, `hidePageLoader`, `loadingButton`, `showSkeleton`, `hideSkeleton`

```js
loader.showPageLoader({ type: 'dots' });
loader.loadingButton('#save-button', true);
loader.showSkeleton('#card');
```

> Skeletons measure their targets before replacing content and respect `prefers-reduced-motion`.

---

### `cookie`

```js
cookie.setCookie('token', 'abc123', 7, '/');
const token = cookie.getCookie('token');
```

---

### `dom`

Scroll, viewport, and simple DOM-based form handling.

```js
dom.scrollTo('#pricing-section');
dom.infiniteScroll(window, async () => console.log('Load more items'));
```

---

### `perf`

Simple performance timing utilities.

```js
perf.start('render-chart');
// do work
perf.end('render-chart');

perf.measure('api-call', () => {
  // expensive operation
});
```

---

## Environment Variables

Load environment settings from a global `window.__ENV` value or an inline JSON block:

```js
window.__ENV = {
  API_URL: 'https://api.example.com',
  DEBUG: true,
};
```

```js
import { env } from '@mlangeni-group/web-ux';
const apiUrl = env.env('API_URL', '/api');
```

---

## Browser Patterns and Conventions

This toolkit is intentionally opinionated toward browser-based workflows. Most helpers assume:

- ✅ A **modern browser** environment
- ✅ **Bootstrap 5** is available for UI components
- ✅ **jQuery** is available for DOM operations and AJAX
- ✅ `window`, `document`, `localStorage`, and `crypto.subtle` are available at runtime

---

## Notes

- 📦 This is a **frontend utility toolkit**, not a framework.
- 🔑 JWT verification requires the `jsonwebtoken` peer dependency.
- 🔐 Crypto helpers follow Web Crypto best practices and are browser-focused.
- 🧩 Best suited for apps already built on **jQuery + Bootstrap**, or migration projects needing a shared frontend utility layer.

---

## License

MIT

## Author

**Precious Lyson**, Mlangeni Group

---

<div align="center">

**Ready to build faster?** → `npm install @mlangeni-group/web-ux jquery bootstrap jsonwebtoken`

[View on npm](https://www.npmjs.com/package/@mlangeni-group/web-ux)

</div>