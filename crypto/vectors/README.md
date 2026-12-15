# Client-Side Cryptography Conformance Vectors

Shared data-driven test cases for the [Client-Side Cryptography specification](../spec.md). Every conforming implementation runs these vectors through its `s2-specs` submodule; failing any case means the corresponding rule is not satisfied (see [Conformance](../spec.md#conformance)).

Each file contains `{"cases": [...]}`. Every case specifies the `rule` ID(s) it tests and a descriptive `name`.

Values follow the same lossless encoding conventions as [`sdk/vectors/`](../../sdk/vectors/README.md):

- Byte sequences are lowercase hex-encoded (`body_hex`, `key_hex`, `salt_hex`, `wrapped_dek_hex`, and `[name_hex, value_hex]` pairs inside `headers`).
- `encryption_context` is a JSON object mapping UTF-8 string keys to UTF-8 string values (omitted or `{}` when empty).
- Integer sequence numbers and timestamps are decimal strings when needed.
- Large zero-filled bodies use `body_len` (a body of `n` zero bytes).

| File | Rules | Case modes | Description |
|---|---|---|---|
| `encryption.json` | `F1`–`F5`, `S1`–`S2`, `K2`–`K4`, `W2`, `R1`–`R3` | `roundtrip`, `decrypt_only`, `encrypt_error`, `config_error` | Deterministic encryption/decryption roundtrips (proto3 `s2-enc` & `PlaintextRecord`, passthrough headers, `s2-enc` inner header collision check, `encryption_context` UTF-8 key sorting, inline `wrapped_dek`, validated command-record passthrough), tamper/malformed/downgrade/UTF-8/position/unwrap negative vectors, and write/config validation errors. |

## Case schemas in `encryption.json`

- **`mode: "roundtrip"`**: Encrypt `plaintext` using the supplied `algorithm` (`"a256gcm-hkdf"`), optional `encryption_context` (default `{}`), `key_id`, `key_hex`, optional `wrapped_dek_hex`, `passthrough_headers` (list of hex-encoded header names, default `[]`), and deterministic `salt_hex`. Verify the encrypted wire record equals `expect.wire` byte-for-byte (and its metered size equals `expect.metered_bytes`). Then decrypt `expect.wire` and verify it produces `expect.decrypted` (`kind: "record"` with `record`, `key_id`, `algorithm`; or `kind: "command"` with `record`).
- **`mode: "decrypt_only"`**: Decrypt `wire` with the supplied `keys` (`key_id -> key_hex`), optional `wrapped_deks` (`key_id -> { wrapped_dek_hex -> key_hex }`), optional `invalid_wrapped_deks` (list of `[key_id, wrapped_dek_hex]` pairs for which the provider returns `InvalidWrappedKey`), and optional `encryption_context` (default `{}`). Verify `RecordDecryptor::decrypt()` returns `expect.decrypted` (`kind: "not_decrypted"` with `reason` and metadata, `kind: "record"` for forward-compatible unknown proto3 fields, or `kind: "command"` for unrecognized future command records).
- **`mode: "encrypt_error"`**: Attempt to encrypt `plaintext` (or a record of `body_len` zero bytes) with the given settings and verify it fails with `expect.error` (`"ValidationError"`).
- **`mode: "config_error"`**: Attempt to construct the specified key/provider/config input and verify it fails with `expect.error` (`"ValidationError"`).
