# cookie.js — Secure Cookie Utilities

A small, dependency-free module for reading, writing, and deleting browser cookies with strict validation, sane security defaults, and support for both a simple "expires in N days" API and a rich options object.

---

## Table of Contents

1. [Overview](#overview)
2. [Installation & Import](#installation--import)
3. [API](#api)
   - [setCookie](#setcookiename-value-daysoroptions--0-path---domain---secure--false)
   - [getCookie](#getcookiename)
   - [deleteCookie](#deletecookiename-optionsorpath---domain--)
4. [Options Object](#options-object)
5. [Legacy Signature](#legacy-signature)
6. [Validation Rules](#validation-rules)
7. [Encoding](#encoding)
8. [Security Notes](#security-notes)
9. [Type Reference](#type-reference)
10. [Examples](#examples)

---

## Overview

`cookie.js` provides three functions — `setCookie`, `getCookie`, and `deleteCookie` — that wrap `document.cookie` with:

- **Strict validation** of cookie names, values, paths, domains, and attributes.
- **Secure defaults**: `SameSite=Lax` on every cookie; `Secure` is auto-enabled on HTTPS pages.
- **Safe encoding**: names and values are round-tripped through `encodeURIComponent` / `decodeURIComponent`.
- **Two calling conventions** on `setCookie`: a friendly "days" API and an options object.

> **Important:** JavaScript **cannot** create `HttpOnly` cookies. Authentication/session cookies must be set by the server. See [Security Notes](#security-notes).

### Requirements

- A browser environment (`document` must exist).
- ES module support (the file uses `export`).

---

## Installation & Import

```js
import { setCookie, getCookie, deleteCookie } from './cookie.js';
```

---

## API

### `setCookie(name, value, daysOrOptions = 0, path = '/', domain = '', secure = false)`

Writes a cookie. Accepts either a number of days (legacy signature) or an options object.

**Returns:** `void`

```js
// Simple: session cookie
setCookie('theme', 'dark');

// Expires in 7 days
setCookie('theme', 'dark', 7);

// Full control
setCookie('theme', 'dark', {
  path: '/',
  maxAge: 60 * 60 * 24 * 7,   // one week, in seconds
  sameSite: 'Strict',
});
```

#### Behavior

- `name` is validated with `validateName` (see [Validation Rules](#validation-rules)).
- `value` **must be a string** — non-strings throw `TypeError`. Serialize objects with `JSON.stringify` first.
- `SameSite` defaults to `'Lax'`.
- `Secure` defaults to `true` when `location.protocol === 'https:'`, otherwise `false` (unless explicitly set).
- `path` defaults to `'/'`.

---

### `getCookie(name)`

Returns the decoded value of a cookie, or `null` if it doesn't exist.

**Returns:** `string | null`

```js
const theme = getCookie('theme');   // 'dark' or null
```

#### Behavior

- `name` is validated (throws `TypeError` on invalid names).
- The name is URL-encoded before matching, so names with special characters are handled consistently with `setCookie`.
- Only the **first** matching cookie is returned. On a `document.cookie` string of `"a=1; a=2"`, you get `1`.
- An empty value (`"name="`) returns `''` — not `null`.
- `decodeURIComponent` is applied to the value; malformed percent-encoding will throw a `URIError`.

---

### `deleteCookie(name, optionsOrPath = '/', domain = '')`

Deletes a cookie by setting it to an empty value with `Max-Age=0` and an epoch `Expires` date.

**Returns:** `void`

```js
deleteCookie('theme');

// With a custom path
deleteCookie('theme', '/app');

// Full options — must match the attributes used when setting
deleteCookie('theme', { path: '/app', domain: 'example.com', sameSite: 'Strict' });
```

#### Behavior

- Accepts either a path string (legacy) or an options object.
- When passing an options object, it's serialized through the same `serializeAttributes` used by `setCookie`, so all validation rules apply.
- **A cookie is only deleted if the `path` and `domain` match the ones it was set with.** Browsers treat these as part of the cookie's identity.
- `Max-Age` and `Expires` are forced to `0` / epoch, overriding anything in the options object.

---

## Options Object

Used by both `setCookie` (as the third argument) and `deleteCookie`.

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `string` | `'/'` | Cookie path. Must be a string with no `;` or line breaks. |
| `domain` | `string` | `''` | Cookie domain. Empty means host-only. No `;` or line breaks allowed. |
| `secure` | `boolean` | auto | Defaults to `true` on HTTPS pages. Forced `true` when `sameSite === 'None'`. |
| `sameSite` | `'Strict' \| 'Lax' \| 'None'` | `'Lax'` | Case-sensitive. Invalid values throw `TypeError`. |
| `maxAge` | `integer` | — | Lifetime in **seconds**. Must be an integer. |
| `expires` | `Date \| string` | — | Absolute expiry. Strings are passed to `new Date()`; invalid dates throw. |

### `maxAge` vs `expires`

- `maxAge` is relative (seconds from now) and takes precedence in modern browsers.
- `expires` is absolute. It's converted with `toUTCString()`.
- You may provide both; both attributes are emitted.

### `sameSite: 'None'` requires `Secure`

A `SameSite=None` cookie with `secure: false` throws a `TypeError`. This matches browser enforcement for cross-site cookies.

---

## Legacy Signature

For simple cases, pass a number of **days** as the third argument:

```js
setCookie(name, value, days, path, domain, secure)
```

| Argument | Type | Default | Description |
| --- | --- | --- | --- |
| `days` | `number` | `0` | Days until expiry. `0` (or any falsy value) = session cookie. |
| `path` | `string` | `'/'` | Cookie path. |
| `domain` | `string` | `''` | Cookie domain. |
| `secure` | `boolean` | `false` | Emits the `Secure` attribute (also auto-enabled on HTTPS). |

Internally, `days` is converted to an `Expires` date: `new Date(Date.now() + days * 864e5)`.

> Mixing conventions is not supported. If the third argument is an object, **all** positional arguments after it are ignored.

---

## Validation Rules

All validation throws `TypeError` with a descriptive message.

### Cookie name (`validateName`)

- Must be a non-empty string.
- Must not contain `=`, `;`, or whitespace.

```js
setCookie('user id', 'x');  // TypeError: Cookie name must be a non-empty token...
setCookie('', 'x');          // TypeError
setCookie('a=b', 'x');       // TypeError
```

### Cookie value

- Must be a string (for `setCookie`). Numbers, objects, etc. throw.

```js
setCookie('count', 5);                       // TypeError
setCookie('count', String(5));               // OK
setCookie('user', JSON.stringify(obj));      // OK
```

### Path

- Must be a string.
- Must not contain `;` or line breaks (`\r`, `\n`).

### Domain

- Must be a string.
- Must not contain `;` or line breaks.

### SameSite

- Must be exactly `'Strict'`, `'Lax'`, or `'None'` (case-sensitive).

### Max-Age

- Must be an integer (`Number.isInteger`).

### Expires

- Must be a `Date`, or a value parseable by `new Date()`.
- Invalid dates (where `getTime()` is `NaN`) throw.

---

## Encoding

Both the **name** and **value** are round-tripped through `encodeURIComponent` / `decodeURIComponent`.

| Input | Stored as | Retrieved as |
| --- | --- | --- |
| `name: 'user'`, `value: 'Ada Lovelace'` | `user=Ada%20Lovelace` | `'Ada Lovelace'` |
| `name: 'a b'` | `a%20b=...` | — (name validation rejects spaces) |
| `value: 'a=b;c'` | `a%3Db%3Bc` | `'a=b;c'` |

This means **`=` and `;` are safe inside values** even though they're reserved in the raw cookie grammar.

> Names with characters that fail `validateName` (spaces, `=`, `;`) are rejected *before* encoding.

---

## Security Notes

### JavaScript cannot set `HttpOnly`

There is no client-side API for `HttpOnly` cookies. The module documents this explicitly:

> *"JavaScript cannot create HttpOnly cookies. Set authentication cookies on the server."*

Session/auth cookies must be issued by the server with the `HttpOnly` attribute. Use this module only for non-sensitive, client-accessible data (theme, locale, feature flags, UI state).

### Defaults applied to every cookie

| Attribute | Default | Why |
| --- | --- | --- |
| `SameSite` | `Lax` | Mitigates CSRF for cross-site requests. |
| `Secure` | auto-on-HTTPS | Prevents transmission over plaintext when served over HTTPS. |
| `path` | `/` | Applies site-wide unless narrowed. |

### `SameSite=None` hardening

`SameSite=None` is only allowed when `secure` is truthy. This prevents the common misconfiguration of cross-site cookies that browsers reject anyway.

### Prefer narrow scope

- Set the most restrictive `path` you can (`/app` rather than `/`).
- Set `domain` only if you need the cookie shared across subdomains; leaving it empty makes it host-only.
- Use short `maxAge` values for anything stateful.

### Deleting requires exact attributes

Because browsers key cookies by `(name, domain, path)`, `deleteCookie` must be called with the **same** `path` and `domain` used when the cookie was created. Passing the wrong path silently leaves the cookie in place.

---

## Type Reference

### Exported API

```ts
setCookie(
  name: string,
  value: string,
  daysOrOptions?: number | CookieOptions,
  path?: string,
  domain?: string,
  secure?: boolean,
): void

getCookie(name: string): string | null

deleteCookie(
  name: string,
  optionsOrPath?: CookieOptions | string,
  domain?: string,
): void
```

### Option types

```ts
interface CookieOptions {
  path?: string;        // default '/', no ';' or line breaks
  domain?: string;      // default '', no ';' or line breaks
  secure?: boolean;     // default: location.protocol === 'https:'
  sameSite?: 'Strict' | 'Lax' | 'None';  // default 'Lax'
  maxAge?: number;      // seconds, integer
  expires?: Date | string;  // absolute expiry
}
```

### Internal helpers (not exported)

| Helper | Purpose |
| --- | --- |
| `normalizeOptions(daysOrOptions, path, domain, secure)` | Normalizes the two calling conventions into a single options object, defaulting `sameSite` to `'Lax'`. |
| `serializeAttributes(options)` | Validates options and builds the `path=…; SameSite=…; …` attribute string. |
| `validateName(name)` | Enforces the token grammar for cookie names. |

---

## Examples

### Theme preference (session cookie)

```js
setCookie('theme', 'dark');
const theme = getCookie('theme') ?? 'light';
```

### Long-lived preference with strict scope

```js
setCookie('lang', 'en-GB', {
  path: '/',
  maxAge: 60 * 60 * 24 * 365,   // one year
  sameSite: 'Lax',
});
```

### Storing structured data

```js
setCookie('prefs', JSON.stringify({ compact: true, pageSize: 25 }), 30);

const prefs = JSON.parse(getCookie('prefs') ?? '{}');
```

### Cross-subdomain cookie over HTTPS

```js
setCookie('tenant', 'acme', {
  domain: '.example.com',
  path: '/',
  maxAge: 60 * 60 * 24 * 30,
  sameSite: 'Lax',
  secure: true,   // required on HTTPS for SameSite=None, recommended anyway
});
```

### Cross-site cookie (`SameSite=None`)

```js
// Must be Secure. On a non-HTTPS page this throws.
setCookie('embed', '1', {
  sameSite: 'None',
  secure: true,
  path: '/',
});
```

### Updating a cookie

Setting a cookie with the same name, path, and domain overwrites it:

```js
setCookie('theme', 'light', { path: '/' });
setCookie('theme', 'dark',  { path: '/' });   // replaces the previous value
```

### Deleting a cookie

```js
// Match the attributes used when it was set
deleteCookie('lang', { path: '/', sameSite: 'Lax' });
```

### Safe error handling

```js
try {
  setCookie('userId', 12345);            // throws: value must be a string
} catch (err) {
  console.error('Invalid cookie:', err.message);
}

try {
  setCookie('tracker', 'x', { sameSite: 'None' });   // throws on http pages
} catch (err) {
  console.error('Cannot set cross-site cookie without HTTPS:', err.message);
}
```