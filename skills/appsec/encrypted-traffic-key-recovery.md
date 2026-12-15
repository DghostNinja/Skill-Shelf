---
name: Encrypted Traffic & Key Recovery
slug: encrypted-traffic-key-recovery
description: Authorized playbook for finding encryption keys and decrypting encrypted mobile, web or API request and response bodies, with proof and false-positive gates.
category: Security
version: 1.0.0
date: 2026-12-15
tags: [crypto, encryption, decryption, mobile, web, api, keys, xor, aes, gcm, reverse-engineering, triage]
related: [mobile-hacking, android-pentesting, flutter-mobile-static-analysis, api-security-testing, web-exploitation-reference, finding-triage]
---
# Encrypted Traffic & Key Recovery

Use this skill when intercepted mobile, web or API traffic still looks encrypted after TLS is decrypted, or when an app has a wrapper such as `{"data":"<base64>"}`, encrypted request bodies, encrypted response bodies or custom crypto code.

**Authorized testing only.** Test your own apps or targets covered by an engagement or bug bounty scope. Do not dump real user data, publish live keys or leak full keystreams in reports. Redact passwords, emails, tokens and personal data in evidence.

Run the `finding-triage` gate before filing anything. The goal is to recover the plaintext or key and prove impact with a repeatable test, not to guess an algorithm name from a string.

---

## 0. Start with the right question

Before touching crypto, separate these layers:

1. **TLS is broken or bypassed already?**
   - If interception shows readable HTTP but the body is `{"data":"..."}`, app-layer encryption or encoding is in use.
   - If interception shows binary TLS and nothing readable, TLS pinning or CA trust is still blocking you. Solve transport first.
2. **Is it encoding or encryption?**
   - Base64, hex, URL encoding and gzip are encoding, not confidentiality.
   - Decode Base64 and check the bytes before claiming encryption.
3. **What is the wire shape?**
   - Record exact wrapper fields: `data`, `payload`, `enc`, `iv`, `nonce`, `salt`, `tag`, `sig`, `key`, version or algorithm fields.
   - Note whether values are Base64, hex, colon-separated parts, JSON, multipart or a binary protobuf.
4. **What do you actually need to prove?**
   - Decrypting one response and showing a real impact, such as reading a token or another user's record, is stronger than naming a cipher.

---

## 1. Quick classification tests

Collect two or more captured requests and responses with similar structure and compare them.

### Deterministic or reused output

- Send the same plaintext twice or capture the same action twice.
- Same ciphertext bytes means no random IV or nonce, or ECB mode, or a fixed keystream.
- Same ciphertext prefix with different trailing values is a strong sign of ECB or a fixed XOR keystream.
- Different ciphertext for identical plaintext means a random IV, nonce or timestamp is likely used.

### Length and block clues

- `len(ciphertext) % 16 == 0` or PKCS style growth suggests AES block mode or CBC/ECB with padding.
- A 12-byte nonce plus a 16-byte tag is the common AES-GCM shape.
- A 16-byte tag appended to AES-CTR or GCM output is common; a trailing 16-byte value that can be tampered to trigger a server error is not automatically an encryption key. Test whether it behaves like a tag, checksum or trailer.
- Stream ciphers, RC4, ChaCha20, custom XOR and gzip-at-rest can produce arbitrary lengths.

### Tamper behavior

Change one byte in a safe local copy and observe only the test server, never production data you do not own.

- Immediate authentication failure or HTTP 400/500 with empty body on a trailer or tag change suggests an authentication or integrity check.
- Garbled plaintext with no authentication failure suggests CBC/CTR/XOR without an integrity check.
- A server telling you "Invalid padding" or "bad decrypt" is useful evidence, but stop before brute-forcing or noisy fuzzing.
- Do not treat every 500 as a padding oracle. You need a measurable, repeatable difference that leaks information.

### Crypto wrapper fingerprint

Decode Base64 and inspect the raw bytes, not only printable text.

- Very high entropy throughout, no repeated structure: real encryption or compressed data.
- XOR of two ciphertexts from the same position revealing readable patterns: reused keystream.
- Readable JSON after Base64 decode: no encryption, only encoding.
- Printable headers or magic bytes at the start: custom binary frame or protobuf, not necessarily AES.

---

## 2. Finding the key: where to look

Look for secrets in all layers before attempting cryptanalysis. Client-side keys are usually extractable.

### Mobile apps: Android

```bash
apktool d app.apk -o out
jadx -d jadx_out app.apk
rg -n -i "AES|DES|RC4|ChaCha|Cipher\.getInstance|SecretKeySpec|GCMParameterSpec|IvParameterSpec|CipherInputStream|encrypt|decrypt" jadx_out out/smali
rg -n -i "BEGIN (RSA|PRIVATE|PUBLIC)|password|secret|api[_-]?key|iv|nonce|salt" out/res out/assets jadx_out
```

Look at:

- `strings.xml`, `res/raw`, `assets/`, JSON configs, `.env`, Firebase files, `google-services.json`.
- `lib/arm64-v8a/*.so` and `lib/armeabi-v7a/*.so` with `strings`. Native crypto often hides keys, IVs or seeds.
- `BuildConfig`, Retrofit interfaces, OkHttp interceptors, custom `Interceptor` classes, `CryptoManager`, `SecurityUtil`, `EncryptUtil` style classes.
- `SharedPreferences` and local databases after running the app in a test account.
- Flutter apps: inspect `libapp.so` strings and use the Flutter static analysis skill or Blutter when symbols are stripped.
- React Native, Cordova and Capacitor apps: inspect bundled JS in `assets/`, `res/raw` or `www/`.

Useful Java patterns for cross-reference in jadx:

- `Cipher.getInstance("AES/CBC/PKCS5Padding")` with a hardcoded IV.
- `Cipher.getInstance("AES/GCM/NoPadding")` with a 12-byte nonce and 16-byte tag.
- `SecretKeySpec` built from a string, byte array or decoded Base64 value.
- `MessageDigest`, `PBKDF2`, `SecretKeyFactory` deriving a key from a constant.
- Custom XOR loops using byte arrays, string keys or repeated buffers.

### Mobile apps: runtime hooking

Frida is useful when static code is obfuscated or keys are generated at runtime. Hook only your authorized test app.

```javascript
Java.perform(function () {
  var Cipher = Java.use('javax.crypto.Cipher');
  var doFinal = Cipher.doFinal;
  doFinal.overload('[B').implementation = function (data) {
    console.log('Cipher.doFinal mode=' + this.getAlgorithm());
    console.log('input=' + Array.from(data).map(function (b) { return ('0' + (b & 0xff).toString(16)).slice(-2); }).join(''));
    var out = doFinal.call(this, data);
    console.log('output=' + Array.from(out).map(function (b) { return ('0' + (b & 0xff).toString(16)).slice(-2); }).join(''));
    return out;
  };

  var SecretKeySpec = Java.use('javax.crypto.spec.SecretKeySpec');
  SecretKeySpec.$init.overload('[B', 'java.lang.String').implementation = function (key, algo) {
    console.log('SecretKeySpec algo=' + algo);
    console.log('key=' + Array.from(key).map(function (b) { return ('0' + (b & 0xff).toString(16)).slice(-2); }).join(''));
    return this.$init(key, algo);
  };
});
```

Also hook:

- `IvParameterSpec` constructor and `GCMParameterSpec` constructor.
- `javax.crypto.spec.SecretKeySpec` and `javax.crypto.Mac`.
- OkHttp interceptors and `ResponseBody.string()` or `Request.body().writeTo(...)` to capture plaintext before encryption or after decryption.
- `javax.crypto.CipherInputStream` or `CipherOutputStream` read and write methods.
- Native libraries with `frida-trace -U -i "EVP_*" -i "AES_*" -i "SSL_write" -i "SSL_read"` if Java hooks miss the cipher.
- For Flutter, hook native crypto or SSL functions. Dart AOT code often calls `libflutter.so` or a bundled BoringSSL copy, so Java hooks can miss it.

### Mobile apps: iOS

- Decompile with class-dump, Hopper, Ghidra or Frida.
- Hook `CCCrypt`, `CCCryptorCreate`, `SecKeyDecrypt` and `SecKeyEncrypt`.
- Look for keys in the keychain, plist files, `NSUserDefaults`, bundled configs and native frameworks.

### Web apps and SPAs

- Open DevTools Sources, pretty print minified bundles and search for:
  - `crypto.subtle`, `SubtleCrypto`, `decrypt`, `encrypt`, `atob`, `btoa`, `TextEncoder`.
  - `CryptoJS`, `AES.encrypt`, `AES.decrypt`, `CryptoJS.enc.Base64`, `HmacSHA256`.
  - `nonce`, `iv`, `salt`, `tag`, `key`, `publicKey`, `privateKey`.
  - `JSON.stringify`, `JSON.parse`, `fetch`, `XMLHttpRequest`, `axios` interceptors.
- Check for source maps. Source maps often expose full source code, comments and hardcoded secrets.
- Use DevTools breakpoints in `encrypt` or `decrypt` functions and inspect local variables, key material and nonce generation.
- Wrap `window.crypto.subtle` methods in the console before the page runs to log key, IV and plaintext arguments in a test session.
- Check localStorage, sessionStorage, IndexedDB, cookies, JS config files and HTML data attributes.
- Hook `window.fetch` and `XMLHttpRequest.prototype.send` to log encoded and decoded bodies around the network boundary.

Example console logger for a test page:

```javascript
(() => {
  const log = (label, args) => console.log('[crypto]', label, ...args);
  for (const name of ['encrypt', 'decrypt', 'importKey', 'deriveKey']) {
    const original = crypto.subtle[name].bind(crypto.subtle);
    crypto.subtle[name] = async (...args) => {
      log('crypto.subtle.' + name + ' args', args);
      const result = await original(...args);
      log('crypto.subtle.' + name + ' result', result);
      return result;
    };
  }
})();
```

### APIs and server behavior

- Check API documentation, OpenAPI and Swagger, Postman collections, SDK source, mobile app config and public GitHub repos.
- Look for key and config endpoints: `/config`, `/api/config`, `/api/v1/config`, `/keys`, `/jwks.json`, `/health`, `/debug`, `/client-config`, `/settings`.
- Inspect request and response headers for client identifiers, device keys, `x-api-key`, `x-signature`, `x-enc-key` or `x-nonce`.
- Compare server errors and status codes with and without encryption. Error messages sometimes reveal the algorithm, expected padding or authentication behavior.
- If the app fetches a per-session key, capture that request and see whether TLS or auth is actually protecting it.

### Source and deployment leaks

- `.env`, `config.js`, `appsettings.json`, backup archives, source maps, CI logs and public Git history.
- Hardcoded keys in docs, Postman environments, mobile assets, test builds and Android/iOS debug endpoints.
- If the client sends an RSA-encrypted AES key, look for the public key in the client and check whether the server key pair is weak, reused, exposed or accepts attacker-supplied keys.

---

## 3. Choosing a decryption path

### Base64, hex, gzip or JSON wrapper only

- Decode and inspect.
- Do not report encoding as encryption unless the requirement is to prove that sensitive data is only encoded. In that case, show how any observer with the captured string can read the PII or token.

### Hardcoded symmetric key: AES-CBC, ECB or GCM

Checklist:

1. Find key, IV, nonce, salt and mode in code or runtime hook.
2. Check key length: 16, 24 or 32 bytes for AES. Keys are often Base64 or hex decoded first. Do not assume a 16-character password string is raw AES-128 material; check whether it is hashed or padded.
3. Determine block mode and padding from the implementation, not from a guessed string.
4. Try common wire layouts:
   - `base64(IV + ciphertext)` with the first 16 bytes as IV.
   - `base64(nonce) + ":" + base64(ciphertext || tag)`.
   - `base64(nonce) + ":" + base64(ciphertext) + ":" + base64(tag)`.
   - `{"iv":"...","data":"...","tag":"..."}` JSON fields.
   - Tag prepended or appended; GCM tag is 16 bytes and nonce is usually 12 bytes.
   - AAD present or absent. If GCM authentication fails with the right key, check AAD and field encoding before assuming a wrong key.
5. Verify with a round trip: decrypt then re-encrypt with the same IV/nonce/key and compare exact ciphertext bytes.

Useful commands:

```bash
# Inspect Base64 length and hex
python3 -c 'import base64,sys; d=base64.b64decode(sys.argv[1]); print(len(d), d.hex())' "$B64"

# OpenSSL AES-CBC example
printf '%s' "$B64" | base64 -d > blob.bin
openssl enc -d -aes-256-cbc -K "$KEY_HEX" -iv "$IV_HEX" -in blob.bin
```

For AES-GCM, use a small Python script with `cryptography` or `cryptography.hazmat`, not the `openssl enc` command, because the tag must be checked.

### Fixed XOR stream or reused keystream

This is common when a client and server share one static XOR pad, a repeating key or a custom stream cipher. It is not real confidentiality when the keystream repeats across messages.

Detection:

- Two ciphertexts XORed together produce readable patterns from two different plaintexts.
- The same plaintext produces identical ciphertext across sessions.
- A known plaintext request, such as a login body whose JSON keys and test credentials you control, recovers keystream bytes.

Recovery from known plaintext:

```python
import base64

ct_b64 = "PASTE_CAPTURED_DATA_FIELD"
known = b'{"email":"test@example.invalid","password":"a-long-known-test-password"}'

blob = base64.b64decode(ct_b64)
trailer = blob[-16:]          # keep the trailer; its meaning may be checksum or tag
ct = blob[:-16]               # adjust if the app does not use a 16 byte trailer

n = min(len(ct), len(known))
keystream = bytes(ct[i] ^ known[i] for i in range(n))

# Save keystream locally with mode 0600. Never put it in a report.
def decrypt(other_b64):
    data = base64.b64decode(other_b64)[:-16]
    usable = min(len(data), len(keystream))
    return bytes(data[i] ^ keystream[i] for i in range(usable))

print(decrypt(ct_b64))
```

Rules:

- Use a long known plaintext to recover many keystream bytes. A long password field in a test account is one way; a captured response whose structure you know is another.
- Maintain a keystream file as a prefix. Refuse to overwrite it if a new pair conflicts at any byte.
- Decrypting with a shorter keystream only reveals the prefix. Do not claim full plaintext if later bytes are unknown.
- Do not call it a named cipher unless you have evidence. "Fixed XOR keystream, reused across requests and responses" is an honest, reportable finding.
- Show impact with a second real response, for example a token or another record, not only a login request whose plaintext you already knew.
- Store the keystream privately. Publishing the full pad lets anyone decrypt captured traffic.

### Repeated nonce or IV in AES-GCM, AES-CTR or ChaCha20

If two messages reuse key and nonce:

- XOR their ciphertexts. The keystream cancels, leaving a relationship between the two plaintexts. Use known JSON structure to recover both.
- For GCM nonce reuse, an attacker can often recover authentication material. Demonstrate with a controlled test pair, but do not use the technique to forge production actions.
- File the finding with proof of reused nonce and two captured messages, not just a code pattern.

### ECB mode

- Identical 16-byte plaintext blocks produce identical ciphertext blocks.
- Show two real requests where changing one field only changes its block, or show repeated blocks leaking record equality.
- ECB is a confidentiality flaw when plaintext structure or secrets are exposed; severity depends on what can be read or replayed.

### Encrypted request and response only, no key found yet

Do not stop at "encrypted". Continue with:

1. Runtime hooks on encrypt and decrypt methods.
2. Native library strings and imports.
3. Source maps and bundled JavaScript.
4. Config, debug and key-fetch endpoints.
5. Known plaintext and reuse tests.
6. Certificate pinning bypass only to inspect the app's own traffic, then hook the payload encryption layer.
7. Report a clear limitation if only the wrapper and algorithm class are known: "fixed keystream reused, key not extracted, plaintext recovery possible from one known request" is valid if proven. "AES likely used" from a string is not a finding.

---

## 4. Proof and reporting

For every finding, record:

- Request and response capture location, timestamp, method, URL and status.
- Exact wrapper shape, ciphertext length, trailer, nonce or tag layout.
- Key source and location, if recovered: file, class, method, native symbol or runtime hook.
- Algorithm or stream type, with evidence. State "not identified" if you only proved reuse.
- Decryption proof: before/after plaintext sample with secrets redacted, and a second record or token to prove impact.
- Round-trip or re-encryption check when relevant.
- What remains unknown, for example trailer purpose, key derivation or server-side enforcement.
- Impact in plain language: who can read what, what access it grants, whether auth or ownership is bypassed.
- Fix: TLS pinning is separate from payload encryption; prefer standard AEAD with unique nonces per message; never reuse fixed keystreams; stop embedding reusable keys in clients without key rotation and server-side authorization.

False-positive filters:

- Readable Base64 or JSON is encoding, not encryption.
- TLS decrypted but body encrypted means transport interception alone does not read data; do not claim data exposure without decrypting.
- Hardcoded key alone may be low or informational if it only protects public data or the server still enforces auth. Prove actual data exposure.
- Do not file missing pinning as a separate high finding unless you also show the concrete read or write it enables.
- On shared test accounts, never include real user passwords, tokens, emails or personal records in the report. Use masked values and keep raw captures local.

---

## 5. Related skills

- `mobile-hacking`
- `android-pentesting`
- `flutter-mobile-static-analysis`
- `api-security-testing`
- `web-exploitation-reference`
- `finding-triage`
- `vulnerability-report-writer`
