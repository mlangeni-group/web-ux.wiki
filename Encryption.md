# encryption.js — Web Crypto Helpers

A browser-focused cryptography module built on the **Web Crypto API**. It provides password-based AES‑256‑GCM encryption, hashing, Base64/JWT helpers, and a compatibility layer that matches a PHP `Bangwe` class using raw AES‑256‑GCM keys.

---

## Table of Contents

1. [Overview](#overview)
2. [Installation & Import](#installation--import)
3. [Password-Based Encryption](#password-based-encryption)
   - [encryptAES](#encryptaesplaintext-password)
   - [decryptAES](#decryptaesciphertextbase64-password)
4. [Hashing & Encoding Utilities](#hashing--encoding-utilities)
   - [sha256](#sha256message)
   - [base64](#base64)
   - [jwt](#jwt)
5. [Raw-Key Encryption (Bangwe Compatibility)](#raw-key-encryption-bangwe-compatibility)
   - [importRawKey](#importrawkeykey)
   - [encryptWithKey](#encryptwithkeyplaintext-key)
   - [decryptWithKey](#decryptwithkeydatabase-ivbase64-tagbase64-key)
   - [encryptToJson](#encrypttojsonplaintext-key)
   - [decryptFromJson](#decryptfromjsonjsonstring-key)
6. [Data Formats](#data-formats)
7. [Security Notes](#security-notes)
8. [Type Reference](#type-reference)
9. [Examples](#examples)

---

## Overview

`encryption.js` wraps the browser's native `crypto.subtle` API with two distinct encryption models:

| Model | Key source | Use case |
| --- | --- | --- |
| **Password-based** | PBKDF2-derived from a password + random salt | Encrypting data with a user-supplied password. Self-contained output (salt + IV + ciphertext in one Base64 string). |
| **Raw-key (Bangwe)** | A 32-byte AES‑256 key (Base64 or raw string) | Interop with the PHP `Bangwe` class. Separate `data`, `iv`, `tag` components. |

Plus general utilities: SHA‑256 hashing, Base64 encode/decode with full Unicode support, and JWT payload decoding (no verification).

### Requirements

- A secure context (`https://` or `localhost`). `crypto.subtle` is unavailable on insecure origins.
- A browser with Web Crypto support (all modern browsers).
- ES module support.

> **Important:** This module performs encryption/decryption only. It does **not** verify JWTs, manage keys, or protect against all attack classes. See [Security Notes](#security-notes).

---

## Installation & Import

```js
import {
  // Password-based
  encryptAES, decryptAES,

  // Utilities
  sha256, base64, jwt,

  // Bangwe-compatible raw-key API
  importRawKey,
  encryptWithKey, decryptWithKey,
  encryptToJson, decryptFromJson,
} from './encryption.js';
```

---

## Password-Based Encryption

These functions derive an AES‑256‑GCM key from a password using **PBKDF2** (100,000 iterations, SHA‑256, 16-byte random salt). The output is a single Base64 string containing `salt || iv || ciphertext+tag`, making it self-contained and portable.

### `encryptAES(plaintext, password)`

Encrypts a string with a password.

```js
const ciphertext = await encryptAES('my secret message', 'correct horse battery staple');
// e.g. "3q2+7wAAAAB...==" (Base64)
```

#### Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `plaintext` | `string` | Data to encrypt (UTF-8 encoded). |
| `password` | `string` | Password used to derive the key. |

#### Returns

`Promise<string>` — Base64-encoded `salt (16 bytes) || iv (12 bytes) || ciphertext+tag`.

#### Layout

| Bytes | Contents |
| --- | --- |
| `0..15` | 16-byte random salt (PBKDF2) |
| `16..27` | 12-byte random IV (AES‑GCM) |
| `28..end` | Ciphertext with the 16-byte GCM tag appended |

---

### `decryptAES(ciphertextBase64, password)`

Decrypts a string produced by `encryptAES`.

```js
const plaintext = await decryptAES(ciphertext, 'correct horse battery staple');
// "my secret message"
```

#### Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `ciphertextBase64` | `string` | Base64 string from `encryptAES`. |
| `password` | `string` | The same password used to encrypt. |

#### Returns

`Promise<string>` — the decrypted plaintext (UTF-8 decoded).

#### Errors

- **Wrong password** or **tampered ciphertext** → throws (`OperationError` from `crypto.subtle.decrypt`), because AES‑GCM authenticates the tag.
- **Malformed Base64** → throws `InvalidCharacterError` from `atob`.
- **Truncated input** (< 28 bytes after decode) → throws a `RangeError`/`OperationError` from the key/IV slicing.

---

## Hashing & Encoding Utilities

### `sha256(message)`

Computes the SHA‑256 hash of a string and returns it as a lowercase hex string.

```js
const digest = await sha256('hello');
// "2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824"
```

| Parameter | Type | Description |
| --- | --- | --- |
| `message` | `string` | Input text (UTF-8 encoded). |

**Returns:** `Promise<string>` — 64-character hex digest.

---

### `base64`

An object with Unicode-safe Base64 helpers, using the classic `encodeURIComponent`/`unescape` round-trip so non-Latin characters don't throw.

#### `base64.encode(str)`

Encodes a JavaScript string to Base64.

```js
base64.encode('héllo 🌍');
// "aMOpbGxvIPCfjI0="
```

#### `base64.decode(b64)`

Decodes a Base64 string back to a JavaScript string.

```js
base64.decode('aMOpbGxvIPCfjI0=');
// "héllo 🌍"
```

#### Notes

- Built on the deprecated `escape`/`unescape` globals but still works in all current browsers.
- Invalid Base64 throws `InvalidCharacterError` from `atob`.
- For binary data, use `Uint8Array` + manual conversion instead (see `encodeBase64` internally used by the Bangwe layer).

---

### `jwt`

#### `jwt.decode(token)`

Decodes the **payload** of a JWT without verifying the signature. Useful for reading `exp`, `sub`, `roles`, etc. from a token you already trust.

```js
const payload = jwt.decode(token);
// { sub: '1234', name: 'Ada', exp: 1712345678 }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `token` | `string` | A three-part JWT. |

**Returns:** `object | null`

| Input | Result |
| --- | --- |
| Valid JWT | Parsed payload object |
| Not a string | Throws `TypeError` |
| Not three dot-separated parts | `null` |
| Invalid Base64 or non-JSON payload | `null` |

#### Behavior

- Handles URL-safe Base64 (`-` → `+`, `_` → `/`) and pads to a multiple of 4.
- Decodes the payload bytes as UTF-8 before `JSON.parse`, so non-ASCII claims work correctly.
- **Does not** validate the signature, `alg`, `exp`, `nbf`, or `iss`. Never use this to authorize requests.

---

## Raw-Key Encryption (Bangwe Compatibility)

These functions mirror a PHP `Bangwe` class that uses a **raw AES‑256‑GCM key** (no password derivation). The encrypted output is split into three Base64 components — `data`, `iv`, and `tag` — matching PHP's `openssl_encrypt` output style.

### Constants (internal)

| Name | Value | Purpose |
| --- | --- | --- |
| `AES_GCM_IV_LENGTH` | `12` bytes | GCM nonce length. |
| `AES_GCM_TAG_LENGTH` | `16` bytes | GCM authentication tag (128 bits). |
| `AES_256_KEY_LENGTH` | `32` bytes | AES‑256 key size. |
| `ENCRYPTION_VERSION` | `'v1'` | Version tag emitted in the payload. |

### Key formats

`importRawKey`, `encryptWithKey`, `decryptWithKey`, `encryptToJson`, and `decryptFromJson` all accept a key as either a `CryptoKey` or a string in one of these forms:

| Format | Example | Notes |
| --- | --- | --- |
| Base64 (32 decoded bytes) | `"q83v…=="` | Standard Base64. |
| `base64:`-prefixed | `"base64:q83v…=="` | Prefix stripped before decoding. |
| Raw 32-byte string | `"0123456789abcdef0123456789abcdef"` | Must be exactly 32 **bytes** after UTF-8 encoding. |

Anything else throws:

```js
'encryptWithKey' → Error: "AES-256 key must be a Base64-encoded 32-byte key or a raw 32-byte string."
```

---

### `importRawKey(key)`

Imports a key string as a `CryptoKey` usable for AES‑GCM encrypt/decrypt. Useful when you want to reuse the key across multiple operations without re-parsing.

```js
const cryptoKey = await importRawKey('base64:q83v…==');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `key` | `string` | Base64, `base64:`-prefixed, or raw 32-byte key. |

**Returns:** `Promise<CryptoKey>` — a non-extractable AES‑GCM key with `['encrypt', 'decrypt']` usages.

**Throws:** `Error` for invalid length or malformed Base64 (when `base64:` is prefixed).

---

### `encryptWithKey(plaintext, key)`

Encrypts a string with a raw AES‑256‑GCM key. Unlike `encryptAES`, the IV and tag are returned separately.

```js
const result = await encryptWithKey('secret payload', 'base64:q83v…==');
// {
//   data: 'k3yQ…',    // Base64 ciphertext
//   iv:   'AAECAwQ…', // Base64 12-byte IV
//   tag:  'q83v…',    // Base64 16-byte auth tag
//   v:    'v1'
// }
```

#### Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `plaintext` | `string` | UTF-8 text to encrypt. |
| `key` | `CryptoKey \| string` | A `CryptoKey`, or a key string in a supported format. |

#### Returns

```ts
Promise<{
  data: string;  // Base64 ciphertext (no tag)
  iv: string;    // Base64 12-byte IV
  tag: string;   // Base64 16-byte GCM tag
  v: string;     // 'v1'
}>
```

#### Notes

- Web Crypto appends the tag to the ciphertext; this function **splits** the last 16 bytes off into `tag`.
- The IV is randomly generated for each call.
- Output is structurally identical to PHP `Bangwe::encrypt()`.

---

### `decryptWithKey(dataBase64, ivBase64, tagBase64, key)`

Decrypts the three components produced by `encryptWithKey`.

```js
const plaintext = await decryptWithKey(result.data, result.iv, result.tag, key);
```

#### Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `dataBase64` | `string` | Base64 ciphertext. |
| `ivBase64` | `string` | Base64 IV (must decode to 12 bytes). |
| `tagBase64` | `string` | Base64 tag (must decode to 16 bytes). |
| `key` | `CryptoKey \| string` | A `CryptoKey` or key string. |

#### Returns

`Promise<string>` — decrypted UTF-8 plaintext.

#### Errors

- **Wrong lengths** (IV ≠ 12 or tag ≠ 16) → `Error: "Invalid encrypted data: AES-256-GCM requires a 12-byte IV and 16-byte tag."`
- **Wrong key** or **tampered data** → `OperationError` from `crypto.subtle.decrypt`.

#### Notes

- Web Crypto expects ciphertext and tag concatenated, so the function re-joins them internally.
- Tag length is passed explicitly as `128` bits.

---

### `encryptToJson(plaintext, key)`

Convenience wrapper: encrypts and returns the payload as a JSON string. Equivalent to `JSON.stringify(await encryptWithKey(plaintext, key))`.

```js
const json = await encryptToJson('hello', key);
// '{"data":"…","iv":"…","tag":"…","v":"v1"}'
```

**Returns:** `Promise<string>`

---

### `decryptFromJson(jsonString, key)`

Convenience wrapper: parses a JSON payload and decrypts it. Equivalent to extracting `{data, iv, tag}` and calling `decryptWithKey`.

```js
const plaintext = await decryptFromJson(json, key);
```

#### Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `jsonString` | `string` | JSON produced by `encryptToJson` (or PHP `Bangwe::encryptToJson`). |
| `key` | `CryptoKey \| string` | A `CryptoKey` or key string. |

**Returns:** `Promise<string>` — decrypted plaintext.

#### Errors

- Invalid JSON → throws `SyntaxError` from `JSON.parse`.
- Missing or non-string `data`/`iv`/`tag` → `Error: "Invalid encrypted data format: missing data, iv, or tag"`.
- The `v` field is **not** validated — any version passes through.

---

## Data Formats

### Password-based output (`encryptAES`)

```
Base64( salt[16] || iv[12] || ciphertext || tag[16] )
```

### Raw-key output (`encryptWithKey`)

```json
{
  "data": "Base64(ciphertext)",
  "iv":   "Base64(iv[12])",
  "tag":  "Base64(tag[16])",
  "v":    "v1"
}
```

| Field | Meaning |
| --- | --- |
| `data` | Ciphertext only — **the tag is not included here**. |
| `iv` | 12-byte GCM nonce, Base64-encoded. |
| `tag` | 16-byte GCM authentication tag, Base64-encoded. |
| `v` | Format version, currently `'v1'`. Emitted but not enforced on decrypt. |

### PHP interop

The payload maps to PHP `openssl_encrypt`/`openssl_decrypt` with `aes-256-gcm` and `OPENSSL_RAW_DATA`:

| JS field | PHP equivalent |
| --- | --- |
| `data` | `base64_encode($ciphertext)` |
| `iv` | `base64_encode($iv)` |
| `tag` | `base64_encode($tag)` |

So a payload encrypted in PHP can be passed to `decryptFromJson` (and vice versa) as long as both sides use the same 32-byte key.

---

## Security Notes

### Use HTTPS

The Web Crypto API (`crypto.subtle`) is only available in **secure contexts**. On `http://` pages, every function that touches `crypto.subtle` will fail. Serve over HTTPS in production.

### AES‑GCM authenticity

Both encryption models use **AES‑GCM**, which is *authenticated encryption*. Tampering with the ciphertext, IV, or tag will cause decryption to throw rather than return corrupted plaintext. Always let the promise reject — never swallow errors and treat them as "empty".

### Password-based model

- **PBKDF2 parameters:** 100,000 iterations, SHA‑256, 16-byte salt. This is a reasonable floor but **not** equivalent to Argon2 or scrypt against GPU attackers. For high-value secrets, prefer a server-side KDF or a library offering Argon2id.
- **No password strength check** — a weak password yields a weak key regardless of iteration count.
- **Salt is random per encryption**, so the same plaintext + password produces different ciphertexts. This is correct and expected.
- There is **no version field** in the password-based output. If you later change the KDF parameters, you cannot decrypt old data without keeping the old parameters around.

### Raw-key model

- The key is used **directly** — there's no derivation, so key quality is entirely your responsibility. A 32-byte key should come from `crypto.getRandomValues(new Uint8Array(32))`, not from a passphrase.
- The module accepts a raw 32-byte **string**, which means non-ASCII passphrases that happen to encode to 32 UTF-8 bytes are accepted. This is convenient but easy to misuse. Prefer Base64-encoded random keys.
- Keys are imported as **non-extractable** (`importKey(..., false, ...)`), so the raw bytes cannot be exported via `crypto.subtle.exportKey`. Good hygiene.
- **The IV is not validated on encrypt** — it's freshly random each call. On decrypt, the IV and tag lengths are validated.

### JWT decoding is **not** verification

`jwt.decode` performs Base64 + JSON parsing only. It does **not**:

- Verify the signature.
- Check `exp`, `nbf`, `iat`, or `aud`.
- Validate the `alg` header (so `alg: none` and algorithm-confusion attacks are irrelevant here — but you must not trust the result).

Never use `jwt.decode` to decide whether a user is authenticated. Verify tokens server-side, or use a client library that performs signature verification with a known public key.

### Base64 helpers and Unicode

`base64.encode`/`decode` use `escape`/`unescape`, which are deprecated but functional. They handle Unicode correctly. However, they are **not** safe for binary data (e.g., raw ciphertext) — the module's internal `encodeBase64` (used by the Bangwe layer) is the correct primitive for byte arrays.

### Randomness

All IVs and salts use `crypto.getRandomValues`, which is cryptographically secure. Do not replace these with `Math.random`.

---

## Type Reference

### Exported API

```ts
// Password-based
encryptAES(plaintext: string, password: string): Promise<string>
decryptAES(ciphertextBase64: string, password: string): Promise<string>

// Utilities
sha256(message: string): Promise<string>

const base64: {
  encode(str: string): string;
  decode(b64: string): string;
};

const jwt: {
  decode(token: string): Record<string, unknown> | null;
};

// Raw-key (Bangwe)
importRawKey(key: string): Promise<CryptoKey>
encryptWithKey(plaintext: string, key: CryptoKey | string): Promise<EncryptedPayload>
decryptWithKey(dataBase64: string, ivBase64: string, tagBase64: string, key: CryptoKey | string): Promise<string>
encryptToJson(plaintext: string, key: CryptoKey | string): Promise<string>
decryptFromJson(jsonString: string, key: CryptoKey | string): Promise<string>
```

### Payload type

```ts
interface EncryptedPayload {
  data: string;  // Base64 ciphertext (no tag)
  iv: string;    // Base64 12-byte IV
  tag: string;   // Base64 16-byte GCM tag
  v: string;     // 'v1'
}
```

### Internal helpers (not exported)

| Helper | Purpose |
| --- | --- |
| `deriveKey(password, salt)` | PBKDF2 → AES‑GCM `CryptoKey`. |
| `decodeBase64(value)` | Base64 → `Uint8Array`. |
| `encodeBase64(bytes)` | `Uint8Array` → Base64, chunked for large inputs. |
| `normalizeRawKey(key)` | Parses/validates the three supported key formats. |

---

## Examples

### Encrypting user notes with a password

```js
import { encryptAES, decryptAES } from './encryption.js';

const ciphertext = await encryptAES('meeting notes: ship on Friday', userPassword);
await saveToServer(ciphertext);

// later
const plain = await decryptAES(ciphertextFromServer, userPassword);
```

### Hashing for cache keys or integrity checks

```js
import { sha256 } from './encryption.js';

const key = await sha256(JSON.stringify(requestPayload));
```

### Reading JWT claims (display only)

```js
import { jwt } from './encryption.js';

const payload = jwt.decode(token);
if (payload) {
  renderUser(payload.name, payload.email);
}
// Do NOT gate access on this. Verify server-side.
```

### Bangwe interop — encrypt in JS, decrypt in PHP

```js
import { encryptToJson, importRawKey } from './encryption.js';

const key = await importRawKey(processEnvKey);   // 'base64:…' or 32-byte string
const payload = await encryptToJson('order:42', key);
await fetch('/api/orders', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ payload }),
});
```

The PHP side would:

```php
$decrypted = Bangwe::decryptFromJson($payload, $key);
```

### Bangwe interop — decrypt a PHP payload in JS

```js
import { decryptFromJson } from './encryption.js';

const response = await fetch('/api/secure-data').then(r => r.json());
const plain = await decryptFromJson(response.payload, key);
const data = JSON.parse(plain);
```

### Reusing an imported key across calls

```js
import { importRawKey, encryptWithKey, decryptWithKey } from './encryption.js';

const key = await importRawKey('base64:' + rawKeyBase64);

const a = await encryptWithKey('one', key);
const b = await encryptWithKey('two', key);

console.log(await decryptWithKey(a.data, a.iv, a.tag, key)); // 'one'
console.log(await decryptWithKey(b.data, b.iv, b.tag, key)); // 'two'
```

### Validating a key format early

```js
import { importRawKey } from './encryption.js';

try {
  const key = await importRawKey(userSuppliedKey);
} catch (err) {
  console.error('Bad key:', err.message);
  // "AES-256 key must be a Base64-encoded 32-byte key or a raw 32-byte string."
}
```

### Detecting wrong-password / tampering

```js
try {
  const plain = await decryptAES(ciphertext, password);
} catch {
  // AES-GCM authentication failed — wrong password or modified data.
  alert('Unable to decrypt. The password may be incorrect.');
}
```