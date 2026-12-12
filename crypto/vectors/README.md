# Client-Side Cryptography Conformance Vectors

Shared data-driven test cases for the [Client-Side Cryptography specification](../spec.md). Every conforming implementation runs these vectors through its `s2-specs` submodule; failing any required case means the corresponding rule is not satisfied (see [Conformance](../spec.md#conformance)).

Each file contains `{"cases": [...]}`. Every case specifies the `rule` ID(s) it tests and a descriptive `name`.

Values follow the same lossless encoding conventions as [`sdk/vectors/`](../../sdk/vectors/README.md):

- Byte sequences are lowercase hex-encoded (`body_hex`, `key_hex`, `salt_hex`, `nonce_hex`, `app_aad_hex`, `wrapped_dek_hex`, and `[name_hex, value_hex]` pairs inside `headers`).
- Integer sequence numbers and timestamps are decimal strings when needed.
- Large zero-filled bodies use `body_len` (a body of `n` zero bytes).

A test runner may skip cases for optional suites it does not implement (such as `aegis256` or `xchacha20-hkdf` in a browser WebCrypto runner) and reports any skips.

| File | Rules | Case modes | Description |
|---|---|---|---|
| `encryption.json` | `F1`–`F5`, `S1`–`S2`, `K2`–`K3`, `W2`, `R1`–`R3` | `roundtrip`, `decrypt_only`, `encrypt_error`, `config_error` | Deterministic encryption/decryption roundtrips (including passthrough headers, `s2-enc` inner header collision check, `aad_scope` variants, `app_aad`, inline `wrapped_dek`, command-record passthrough), tamper/malformed/downgrade negative vectors, and write/config validation errors. |

## Case schemas in `encryption.json`

- **`mode: "roundtrip"`**: Encrypt `plaintext` using the supplied `algorithm`, `basin`, `stream`, `aad_scope` (default `"stream"`), `app_aad_hex` (default `""`), `key_id`, `key_hex`, optional `wrapped_dek_hex`, `passthrough_headers` (list of hex-encoded header names, default `[]`), and deterministic `salt_hex` (or `nonce_hex`). Verify the encrypted wire record equals `expect.wire` byte-for-byte (and its metered size equals `expect.metered_bytes`). Then decrypt `expect.wire` and verify it produces `expect.decrypted` (`kind: "record"` with `record`, `key_id`, `algorithm`; or `kind: "command"` with `record`).
- **`mode: "decrypt_only"`**: Decrypt `wire` with the supplied `keys` (`key_id -> key_hex`, optional `wrapped_deks` map `wrapped_dek_hex -> key_hex`), `basin`, `stream`, `aad_scope` (default `"stream"`), and `app_aad_hex` (default `""`). Verify `RecordDecryptor::decrypt()` returns `expect.decrypted` (typically `kind: "not_decrypted"` with `reason` and metadata, or `kind: "record"` for forward-compatible unknown `s2-enc` fields / non-zero `s2-enc` index).
- **`mode: "encrypt_error"`**: Attempt to encrypt `plaintext` (or a record of `body_len` zero bytes) with the given settings and verify it fails with `expect.error` (`"ValidationError"`).
- **`mode: "config_error"`**: Attempt to construct the specified key/provider/config input and verify it fails with `expect.error` (`"ValidationError"`).
