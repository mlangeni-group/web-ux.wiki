# form.js — Form Validation & Utilities

A jQuery-based form validation and utilities module for Bootstrap-style forms. Provides declarative validation rules (sync and async), live validation with debouncing, error summaries, field value helpers, input masking, autosave, file previews, and character counters.

---

## Table of Contents

1. [Overview](#overview)
2. [Installation & Import](#installation--import)
3. [Quick Start](#quick-start)
4. [Validation Rules](#validation-rules)
   - [Built-in Rules](#built-in-rules)
   - [Adding Custom Rules](#adding-custom-rules)
5. [Validation Functions](#validation-functions)
   - [validate](#validateformselector-rules-options)
   - [validateAsync](#validateasyncformselector-rules-options)
   - [validateField](#validatefieldform-fieldname-fieldrules-options)
6. [Live Validation](#live-validation)
7. [Error Summaries](#error-summaries)
8. [Field Helpers](#field-helpers)
   - [setValues](#setvaluesformselector-data)
   - [clear](#clearformselector)
   - [serializeForm](#serializeformform-asjson--false)
9. [Input Utilities](#input-utilities)
   - [mask](#maskselector-pattern)
   - [charCounter](#charcounterinputselector-targetselector-max)
   - [filePreview](#filepreviewinputselector-previewselector)
   - [autoSave](#autosaveformselector-savefn-interval--2000)
   - [confirmReset](#confirmresetformselector-message)
10. [Styling & Accessibility](#styling--accessibility)
11. [Type Reference](#type-reference)
12. [Examples](#examples)

---

## Overview

`form.js` provides a declarative validation layer on top of jQuery. You describe rules per field, and the module handles:

- **Field lookup** via `form.elements.namedItem()`
- **Value extraction** for text inputs, checkboxes, radio groups, and multi-selects
- **Error display** as Bootstrap `.invalid-feedback` with ARIA wiring
- **Valid state** marking (`is-valid` / `is-invalid`)
- **Focus management** (focuses the first invalid field on submit)
- **Live validation** after first submit, with debouncing
- **Async rules** (e.g., server-side uniqueness checks) with stale-result protection
- **Error summaries** rendered into a list

### Dependencies

| Module | Purpose |
| --- | --- |
| `jquery` | DOM selection, event binding, `.serializeArray()`, animations. |

### Styling assumptions

The module assumes **Bootstrap 5** class names (`is-invalid`, `is-valid`, `invalid-feedback`, `alert alert-danger`). You can override the error/valid class names via options, but the feedback element class (`.invalid-feedback`) and summary markup are hardcoded to Bootstrap conventions.

### Requirements

- Browser environment.
- ES module support.

---

## Installation & Import

```js
import {
  validate, validateAsync, validateField,
  addRule,
  setValues, clear, serializeForm,
  mask, charCounter, filePreview, autoSave, confirmReset,
} from './form.js';
```

---

## Quick Start

```html
<form id="signup">
  <input name="email" type="email">
  <input name="password" type="password">
  <input name="confirm" type="password">
  <button type="submit">Sign up</button>
</form>
```

```js
import { validate } from './form.js';

validate('#signup', {
  email:    { required: true, email: true },
  password: { required: true, minlength: 8 },
  confirm:  { required: true, match: 'password' },
}, {
  onSubmit: (data) => console.log('Submit:', data),
  liveValidate: true,
});
```

On submit, the form is validated; on failure, the first invalid field is focused and errors appear beneath each field. On success, `onSubmit(data)` receives the serialized form.

---

## Validation Rules

### Built-in Rules

Rules are objects keyed by rule name with a parameter value. Setting a rule to `false`, `null`, or `undefined` disables it.

```js
{ required: true, minlength: 8, email: true }
```

| Rule | Parameter | Behavior |
| --- | --- | --- |
| `required` | `true` | Fails on empty string, whitespace-only string, empty array, `null`, or `undefined`. |
| `minlength` | `number` | Fails when the string length (or array length) is below the value. |
| `maxlength` | `number` | Fails when the string length (or array length) exceeds the value. |
| `email` | `true` | Regex check: `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`. Empty values pass. |
| `url` | `true` | Uses `new URL(value)`. Empty values pass. |
| `pattern` | `string \| RegExp` | Tests the value against the pattern. Global/sticky flags are reset before each test. |
| `match` | `string \| element \| function` | Compares to another field's value (see below). |

#### Rule details

**`required`**

- Treats arrays as valid if they contain at least one truthy element.
- Trims strings before checking.
- Disabled when the parameter is `false`, `null`, or `undefined`.

**`minlength` / `maxlength`**

- For arrays, checks the array's `.length`.
- For other values, stringifies with `String(value ?? '')` and checks `.length`.

**`email` / `url`**

- **Skip validation on empty values.** Combine with `required: true` if the field must be filled.

**`pattern`**

- Accepts a string (compiled via `new RegExp`) or a `RegExp` instance.
- If the regex is global or sticky, `lastIndex` is reset to `0` before `.test()` to avoid stateful surprises.

**`match`**

The target can be:

| Target type | Behavior |
| --- | --- |
| `string` (field name) | Resolves via `form.elements.namedItem()`, falling back to `$(target)` selector, then to the literal string as a comparison value. |
| `HTMLElement` / `SVGElement` | Reads its jQuery `.val()`. |
| jQuery object | Reads `.val()` of the first element. |
| `function` | Invokes the function and uses its return value. |
| Anything else | Used as-is for comparison. |

Values are compared after `String()` coercion, so `42 === '42'`.

### Adding Custom Rules

#### `addRule(name, ruleFn)`

Registers a custom rule. Overrides any existing rule with the same name, including built-ins.

```js
addRule('strongPassword', (value) => {
  if (!value) return true;
  const hasUpper = /[A-Z]/.test(value);
  const hasDigit = /\d/.test(value);
  return hasUpper && hasDigit ? true : 'Password must contain an uppercase letter and a number.';
});
```

#### Rule function signature

```ts
type RuleFn = (
  value: string | string[],        // field value (array for checkboxes/multi-select)
  param: any,                     // the parameter from the rules object
  $form: JQuery<HTMLFormElement>,
  $input: JQuery<HTMLElement>,
) => true | string | Promise<true | string>
```

- Return `true` to pass.
- Return a **string** to fail with that message.
- Return anything else (e.g., `false`) to fail with the default `Invalid <ruleName>.` message.
- Return a `Promise` for async rules — only `validateAsync` awaits them.

**Throws** `Error` if `name` is not a non-empty string or `ruleFn` is not a function.

#### Throwing from a custom rule

If a rule throws, `validate`/`validateAsync` will propagate the exception to the caller's `onError` handler (for async) or reject the whole submit (for sync). Prefer returning an error message.

---

## Validation Functions

### `validate(formSelector, rules, options)`

Synchronous validation. Binds a submit handler, validates all fields, and calls `onSubmit` on success.

```js
const instance = validate('#my-form', rules, options);
instance.destroy();
```

#### Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `formSelector` | `string \| Element \| JQuery` | Form selector, element, or jQuery object. |
| `rules` | `object` | Map of field name → rule object. |
| `options` | `object` | See below. |

#### Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `errorClass` | `string` | `'is-invalid'` | Class applied to invalid fields. |
| `validClass` | `string` | `'is-valid'` | Class applied to valid fields. |
| `onSubmit` | `function` | — | Called with `(serializedData, event)` on successful validation. |
| `preventDefault` | `boolean` | `true` | Calls `event.preventDefault()` on submit. |
| `liveValidate` | `boolean` | `false` | Enable debounced re-validation after first submit. |
| `liveDebounce` | `number` | `300` | Debounce delay in ms for live validation. |
| `smooth` | `boolean` | `true` | Slides error messages down (uses jQuery `.slideDown(200)`). |
| `errorSummary` | `true \| string` | — | Render an error summary; `true` = default slot, string = selector. |

#### Returns

```ts
{ destroy(): void }
```

`destroy()` removes the submit handler, clears timers, and unbinds live handlers.

#### Behavior

- **Form not found** → `console.warn` and returns a no-op instance (`{ destroy: () => {} }`).
- On submit:
  1. Marks `submitted = true`.
  2. Calls `event.preventDefault()` if `preventDefault` is on.
  3. Validates all fields **synchronously**.
  4. If any fail: focuses the first invalid field, renders the summary if configured, and stops.
  5. If all pass: invokes `onSubmit(serializeForm($form), event)`.
- **Without `preventDefault` and without `onSubmit`**, the native form submission proceeds (if the form is valid). This lets you layer validation over normal form behavior.
- **`onSubmit` errors** are **not caught** — they propagate out of the submit handler (typically to the browser console). Use `validateAsync` for built-in error handling.

---

### `validateAsync(formSelector, rules, options)`

Asynchronous validation with per-field stale-result protection and `try/catch` around submit.

```js
const instance = await? validateAsync('#signup', {
  email:    { required: true, email: true },
  username: { required: true, uniqueUsername: true },  // async rule
}, {
  onSubmit: async (data) => { await createUser(data); },
  onError: (err) => console.error(err),
});
```

#### Differences from `validate`

| Feature | `validate` | `validateAsync` |
| --- | --- | --- |
| Awaits async rules | ❌ | ✅ |
| Per-field versioning | ❌ | ✅ (stale async results are discarded) |
| `onError` handler | ❌ | ✅ |
| Throws if form not found | ❌ (warns) | ✅ (`Error: "Form not found: …"`) |
| `allowNativeSubmit` option | ❌ | ✅ |

#### Options

Same as `validate`, plus:

| Option | Type | Description |
| --- | --- | --- |
| `onError` | `function` | Called with any error thrown during validation or submission. Defaults to `console.error`. |
| `allowNativeSubmit` | `boolean` | When `true` and no `onSubmit` is provided, calls `HTMLFormElement.prototype.submit.call(form)` after validation passes. |

#### Async rule with stale-result protection

Each field tracks a version number. When `validateOne(field)` starts, the version is incremented and captured; after each async rule resolves, the `isCurrent()` check confirms the version hasn't changed. If a new validation started for the same field, the old result is discarded.

```js
addRule('uniqueUsername', async (value) => {
  if (!value) return true;
  const taken = await checkUsernameAvailability(value);
  return taken ? 'This username is taken.' : true;
});
```

#### Behavior on submit

1. `event.preventDefault()` is **always** called (no `preventDefault` option in async mode).
2. All fields validated in parallel via `Promise.all`.
3. If any fail: focus first invalid field, render summary if configured.
4. If all pass:
   - `onSubmit(data, event)` is awaited, OR
   - if `allowNativeSubmit` is set, native submission is invoked.
5. Any error from validation or `onSubmit` is routed to `onError` (or `console.error` if none).

---

### `validateField(form, fieldName, fieldRules, options)`

Validates a **single field** synchronously. Useful for on-blur validation or manual checks.

```js
const ok = validateField('#signup', 'email', { required: true, email: true });
```

#### Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `form` | selector/element/jQuery | Form to look up the field in. |
| `fieldName` | `string` | The field's `name` attribute. |
| `fieldRules` | `object` | Rule object for this field. |
| `options` | `object` | `{ errorClass, validClass, smooth }`. |

**Returns:** `boolean` — `true` if valid, `false` if invalid.

**Short-circuits** to `true` if the field doesn't exist or `fieldRules` is not an object.

#### Behavior

1. Clears previous validation state (classes, ARIA, feedback elements).
2. Iterates rules in object order (insertion order).
3. Disabled rules (`false`/`null`/`undefined`) are skipped.
4. Unknown rule names are silently skipped.
5. On the first failure: renders the message and returns `false`.
6. If all pass: adds `validClass`, removes `aria-invalid`, returns `true`.

---

## Live Validation

Enable `liveValidate: true` in `validate` or `validateAsync` to re-validate fields on `input`, `change`, and `blur`.

```js
validate('#signup', rules, {
  liveValidate: true,
  liveDebounce: 300,
});
```

#### Behavior

- Live validation only kicks in **after the first submit attempt** (`submitted === true`). Before that, typing has no validation effect.
- Each field has an independent debounce timer keyed by field name.
- Multiple rapid changes reset the timer.
- For `validateAsync`, the stale-result versioning applies to live checks too.
- The handler is bound to `input change blur`, so selecting from a dropdown, blurring a field, and typing all trigger re-validation.

#### Cleanup

Call `instance.destroy()` to:
- Unbind the submit handler.
- Clear all debounce timers.
- Unbind live handlers.

---

## Error Summaries

Enable with the `errorSummary` option. Render a `<ul>` of failing fields, labeled using their associated `<label>` text (falling back to the field name).

```js
validate('#signup', rules, {
  errorSummary: '#error-box',   // or: true (uses default slot)
});
```

#### Behavior

- If `errorSummary` is a string, the first matching element is used as the slot. If not found, a summary is **prepended** to the form.
- If `true`, looks for `[data-webux-error-summary]` inside the form; if absent, creates one and prepends it.
- The summary element has:
  - `class="alert alert-danger"`
  - `role="alert"`, `tabindex="-1"`
  - `data-webux-error-summary` marker
  - A `<p>` heading and a `<ul>` list.
- Each `<li>` shows `"<label>: <message>"` or just `"<label>"` when no message is available.
- The summary is **hidden** (`display: none`) when there are no invalid fields.

#### Label resolution

The module looks for a `<label>` whose `htmlFor` matches the input's `id`. If no label exists, the field's `name` is used.

---

## Field Helpers

### `setValues(formSelector, data)`

Populates a form from a plain object.

```js
setValues('#profile', {
  name: 'Ada Lovelace',
  tags: ['math', 'computing'],      // multi-select or checkbox group
  newsletter: true,                 // radio/checkbox
});
```

#### Behavior by field type

| Field type | Behavior |
| --- | --- |
| `:checkbox` / `:radio` | Checks fields whose `value` is in the provided array (or equals the scalar value). |
| `select[multiple]` | Sets value to the array (or wraps the scalar in an array). |
| Other | Calls `.val(value)`. |

- **Missing fields are skipped silently.**
- Does **not** clear existing values for fields not mentioned in `data`.

---

### `clear(formSelector)`

Resets a form's fields and clears validation state.

```js
clear('#profile');
```

#### Behavior

For each `input`, `textarea`, and `select`:

| Field | Action |
| --- | --- |
| `:checkbox` / `:radio` | `prop('checked', false)` |
| `input[type="file"]` | Sets the native `value` to `''` (jQuery `.val('')` doesn't work on file inputs). |
| Other | `.val('')` |

Additionally:
- Removes `is-valid` / `is-invalid` classes.
- Removes `aria-invalid`.
- Removes sibling `.invalid-feedback` elements.

> **Note:** This does **not** remove an error summary. If you have one, it remains visible until the next validation run.

---

### `serializeForm(form, asJson = false)`

Serializes a form into a plain object or JSON string. Similar to the `dom.js` helper but with a subtle difference: it uses `Object.defineProperty` to add keys, avoiding prototype pollution issues with fields named `__proto__`.

```js
const data = serializeForm('#signup');
// { name: 'Ada', tags: ['math', 'computing'] }

const json = serializeForm('#signup', true);
// '{"name":"Ada","tags":["math","computing"]}'
```

#### Behavior

- Uses jQuery's `.serializeArray()`, so disabled fields and unchecked checkboxes/radios are excluded.
- Duplicate names produce arrays (e.g., checkbox groups, multi-selects).
- File inputs yield a filename string, not a `File` object.

---

## Input Utilities

### `mask(selector, pattern)`

Applies a numeric input mask. Uses `0` as a digit placeholder in the pattern.

```js
mask('#phone', '(000) 000-0000');
mask('#ssn', '000-00-0000');
```

| Pattern character | Meaning |
| --- | --- |
| `0` | A digit slot (filled from typed digits). |
| Anything else | Literal character inserted automatically. |

#### Behavior

- Strips all non-digits from the current value.
- Truncates to the number of `0` slots in the pattern.
- Rebuilds the string, inserting literals.
- Bound to `input` — fires on every keystroke.

> **Note:** This is a **simple mask**, not a full-featured one. It does not support:
> - Letter slots
> - Optional sections
> - Cursor position preservation (cursor jumps to the end on each input)
> - Paste of pre-formatted values
> - Deletion handling (deleting a literal character may behave unexpectedly)

---

### `charCounter(inputSelector, targetSelector, max)`

Displays a live character count and marks the field invalid when over the limit.

```html
<textarea id="bio" maxlength="200"></textarea>
<small id="bio-count"></small>
```

```js
charCounter('#bio', '#bio-count', 200);
// Renders "14/200"; adds is-invalid when length > 200
```

#### Behavior

- Updates on `input`.
- Initial render happens immediately on setup.
- Toggles `is-invalid` when `max` is a number and the length exceeds it.
- **Does not prevent typing beyond `max`** — it's informational + visual only. Use the `maxlength` attribute for hard limits.

> **Note:** Bound only to `input` — programmatic `.val(...)` changes won't update the counter unless you dispatch an `input` event.

---

### `filePreview(inputSelector, previewSelector)`

Renders a preview of the selected image file via `FileReader`.

```html
<input type="file" id="avatar" accept="image/*">
<img id="avatar-preview">
```

```js
filePreview('#avatar', '#avatar-preview');
```

#### Behavior

- Listens for `change`.
- Takes the **first** file only.
- Checks `file.type.startsWith('image/')` — non-image files are ignored (no error).
- Sets the preview's `src` to a data URL and shows it.

> **Note:** This function **does not return a destroy handle** — you must unbind manually if needed (`$('#avatar').off('change')` will remove *all* change handlers). The preview image is never hidden or cleared if a new file is selected and then rejected.

---

### `autoSave(formSelector, saveFn, interval = 2000)`

Debounced autosave on form changes.

```js
const saver = autoSave('#draft', (data) => {
  localStorage.setItem('draft', JSON.stringify(data));
}, 2000);

saver.destroy();
```

#### Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `formSelector` | selector | — | The form to observe. |
| `saveFn` | `(data) => void` | — | Called with the serialized form data. |
| `interval` | `number` | `2000` | Debounce delay in ms. |

#### Returns

```ts
{ destroy(): void }
```

#### Behavior

- Bound to `input change` on the form (event delegation via jQuery's bubbling).
- Debounced: every change resets the timer.
- If `saveFn` is not a function, saves are silently skipped (no error).
- **Form not found** → returns a no-op `{ destroy: () => {} }`.
- `saveFn` is **not** awaited and its errors are **not** caught.

---

### `confirmReset(formSelector, message = 'Unsaved changes will be lost. Continue?')`

Asks for confirmation before resetting a form via the native `reset` event.

```js
confirmReset('#draft', 'Discard your draft?');
```

#### Behavior

- Listens for `reset` on the form.
- If `window.confirm` exists and the user cancels, calls `event.preventDefault()`.
- Uses the native `confirm()` dialog — no custom modal.

> **Note:** In environments where `window.confirm` is unavailable (some embedded webviews), the reset proceeds without confirmation.

---

## Styling & Accessibility

### Bootstrap integration

Default classes assume Bootstrap 5:

| Element | Class / attribute |
| --- | --- |
| Invalid field | `is-invalid` + `aria-invalid="true"` |
| Valid field | `is-valid` |
| Error message | `<div class="invalid-feedback" id="webux-validation-N">` |
| Error summary | `alert alert-danger`, `role="alert"`, `tabindex="-1"` |

Override `errorClass` and `validClass` via options if you're not using Bootstrap, but the `.invalid-feedback` selector used to find/remove messages is hardcoded.

### ARIA wiring

- Invalid fields get `aria-invalid="true"`.
- Each error message gets a unique ID (`webux-validation-<seq>`).
- The field's `aria-describedby` is updated to include the message ID (space-separated, deduplicated).
- When the field becomes valid or validation state is cleared, the message ID is **removed** from `aria-describedby` (other referenced IDs are preserved).

### Focus management

- On submit failure, the **first invalid field** is focused.
- The error summary has `tabindex="-1"` so it can be focused programmatically (the module does not focus it automatically).

### Smooth animation

Error messages are animated in with `$feedback.hide().slideDown(200)` when `smooth: true` (the default). Set `smooth: false` for instant rendering. Animations are **not** currently disabled based on `prefers-reduced-motion` — jQuery's slide is generally short enough to be tolerable, but if this matters to you, pass `smooth: false`.

---

## Type Reference

### Exported API

```ts
// Rules
addRule(name: string, ruleFn: RuleFn): void

// Validation
validate(formSelector: string | Element | JQuery, rules?: Rules, options?: ValidateOptions): { destroy(): void }
validateAsync(formSelector: string | Element | JQuery, rules?: Rules, options?: ValidateAsyncOptions): { destroy(): void }
validateField(form: string | Element | JQuery, fieldName: string, fieldRules: Rules[string], options?: FieldOptions): boolean

// Field helpers
setValues(formSelector: string | Element | JQuery, data: object): void
clear(formSelector: string | Element | JQuery): void
serializeForm(form: string | Element | JQuery, asJson?: boolean): object | string

// Input utilities
mask(selector: string, pattern: string): void
charCounter(inputSelector: string, targetSelector: string, max: number): void
filePreview(inputSelector: string, previewSelector: string): void
autoSave(formSelector: string | Element | JQuery, saveFn: (data: object) => void, interval?: number): { destroy(): void }
confirmReset(formSelector: string | Element | JQuery, message?: string): void
```

### Option types

```ts
type RuleFn = (
  value: string | string[],
  param: any,
  $form: JQuery<HTMLFormElement>,
  $input: JQuery<HTMLElement>,
) => true | string | Promise<true | string>;

interface Rules {
  [fieldName: string]: {
    required?: boolean;
    minlength?: number;
    maxlength?: number;
    email?: boolean;
    url?: boolean;
    pattern?: string | RegExp;
    match?: string | HTMLElement | JQuery | (() => string);
    [customRule: string]: any;
  };
}

interface ValidateOptions {
  errorClass?: string;      // default 'is-invalid'
  validClass?: string;      // default 'is-valid'
  onSubmit?: (data: object, event: SubmitEvent) => void;
  preventDefault?: boolean; // default true
  liveValidate?: boolean;   // default false
  liveDebounce?: number;    // default 300
  smooth?: boolean;         // default true
  errorSummary?: true | string;
}

interface ValidateAsyncOptions extends ValidateOptions {
  onError?: (error: unknown) => void;
  allowNativeSubmit?: boolean;
}

interface FieldOptions {
  errorClass?: string;
  validClass?: string;
  smooth?: boolean;
}
```

### Internal helpers (not exported)

| Helper | Purpose |
| --- | --- |
| `normalizeFieldValue(value)` | Normalizes a value for comparison. |
| `resolveField($form, fieldName)` | Looks up a field via `form.elements.namedItem()`. |
| `resolveTargetValue(target, form)` | Resolves a `match` target to its value. |
| `getInputValue($input)` | Extracts values for checkboxes/radios/multi-selects/others. |
| `removeValidationState($input, …)` | Clears classes, ARIA, and feedback elements. |
| `showValidationError($input, message, opts)` | Renders `.invalid-feedback` with ARIA wiring. |
| `validateFieldAsync(...)` | Internal async single-field validator. |
| `renderErrorSummary($form, invalidFields, target)` | Renders the summary block. |

---

## Examples

### Complete signup form

```html
<form id="signup" novalidate>
  <div id="error-box"></div>

  <div class="mb-3">
    <label for="email">Email</label>
    <input id="email" name="email" type="email" class="form-control">
  </div>

  <div class="mb-3">
    <label for="password">Password</label>
    <input id="password" name="password" type="password" class="form-control">
  </div>

  <div class="mb-3">
    <label for="confirm">Confirm</label>
    <input id="confirm" name="confirm" type="password" class="form-control">
  </div>

  <button type="submit">Sign up</button>
</form>
```

```js
import { validate } from './form.js';

validate('#signup', {
  email:    { required: true, email: true },
  password: { required: true, minlength: 8 },
  confirm:  { required: true, match: 'password' },
}, {
  errorSummary: '#error-box',
  liveValidate: true,
  onSubmit: async (data) => {
    await fetch('/api/signup', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(data),
    });
    location.assign('/welcome');
  },
});
```

### Async username availability

```js
import { addRule, validateAsync } from './form.js';

addRule('uniqueUsername', async (value) => {
  if (!value) return true;
  const res = await fetch(`/api/users/${encodeURIComponent(value)}`);
  return res.status === 404 ? true : 'This username is taken.';
});

validateAsync('#profile-form', {
  username: { required: true, minlength: 3, maxlength: 20, uniqueUsername: true },
  bio:      { maxlength: 200 },
}, {
  liveValidate: true,
  liveDebounce: 500,
  onSubmit: saveProfile,
  onError: (err) => toast.error(err.message),
});
```

### Custom rule: password strength

```js
addRule('strongPassword', (value) => {
  if (!value) return true;
  if (value.length < 10) return 'Use at least 10 characters.';
  if (!/[A-Z]/.test(value)) return 'Include an uppercase letter.';
  if (!/\d/.test(value)) return 'Include a number.';
  if (!/[^A-Za-z0-9]/.test(value)) return 'Include a symbol.';
  return true;
});
```

### Manual field validation (on blur)

```js
import { validateField } from './form.js';

$('#email').on('blur', () => {
  validateField('#signup', 'email', { required: true, email: true });
});
```

### Multi-step form state save

```js
import { setValues, serializeForm, autoSave } from './form.js';

setValues('#checkout', savedDraft);
const saver = autoSave('#checkout', (data) => {
  localStorage.setItem('checkout-draft', JSON.stringify(data));
}, 1500);
```

### Phone number mask

```html
<input id="phone" name="phone" class="form-control">
```

```js
import { mask } from './form.js';
mask('#phone', '(000) 000-0000');
// Typing "5551234567" yields "(555) 123-4567"
```

### Image preview with a character counter

```html
<input type="file" id="avatar" accept="image/*">
<img id="avatar-preview" width="96" height="96" alt="" style="display:none">

<textarea id="bio" name="bio" maxlength="200"></textarea>
<small id="bio-count" class="text-muted"></small>
```

```js
import { filePreview, charCounter } from './form.js';

filePreview('#avatar', '#avatar-preview');
charCounter('#bio', '#bio-count', 200);
```

### Confirm before reset

```html
<form id="draft">
  <textarea name="content"></textarea>
  <button type="reset">Discard</button>
</form>
```

```js
import { confirmReset } from './form.js';
confirmReset('#draft', 'Discard your changes?');
```

### Clean teardown in SPAs

```js
import { validate } from './form.js';

let validator;

function mountForm() {
  validator = validate('#signup', rules, { onSubmit });
}

function unmountForm() {
  validator?.destroy();
  validator = null;
}
```