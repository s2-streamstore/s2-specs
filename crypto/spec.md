# S2 Client-Side Cryptography Specification

**Revision 1 (Draft).**

This specification defines customer-owned-key, client-side end-to-end encryption (E2EE) for S2 records across all SDK languages (Python, TypeScript, Go, Rust, and future implementations), CLI tools, and browser clients.

Rules in this specification—and choices left to individual implementations—follow the same principles as the [SDK specification](../sdk/spec.md): correctness, elegance, idiom, and efficiency. Non-obvious rules and threat-model context are explained by rule ID in [rationale.md](rationale.md).

## Reading this specification

- Every rule is a requirement. Where an implementation has a choice, the rule explicitly uses *may*.
- Each chapter has a letter prefix and numbered rules referenced by ID, such as `F5` or `S2`. While this revision is a draft, rule IDs may still change; once Revision 1 is finalized, rule IDs are permanently stable across future revisions (rules are never renumbered, and removed IDs are never reused). Include the revision (for example, `crypto r1 F5`) when the exact wording matters.
- Names are canonical. Every SDK uses the specification's terminology in its own casing and naming convention (see [Languages](#languages)). In this document, `name()` is a function or method, `Name` is a type, and any other `name` is an accessor, option, setting, value, or wire name.
- Rules that reference SDK concepts (`AppendRecord`, `SequencedRecord`, `is_command_record()`, `metered_bytes()`, `RECORD_BATCH_MAX`, `ValidationError`, `S2Error`, `ReadBatchSession`, etc.) build on the [SDK specification](../sdk/spec.md).

| Chapter | Covers |
|---|---|
| F | Wire format: `s2-enc` header, passthrough headers, inner plaintext framing, canonical AAD |
| S | Algorithm suites: registry, `a256gcm-hkdf` (required), `aegis256` & `xchacha20-hkdf` (optional) |
| K | Key management: `KeyProvider`, `StaticKey`, `Keyring`, `EnvelopeKeyProvider`, secret handling |
| W | Writing: companion packaging, pre-batch encryption, metering, retries, compression |
| R | Reading: strict reads, inspected reads (`DecryptedRecord` & `DecryptionPolicy`), session continuity |
| E | Errors: `DecryptionError`, `KeyProviderError`, `ValidationError`, error predicates |

[Terms](#terms) introduces key definitions before the chapters. [Settings and constants](#settings-and-constants), [Languages](#languages), [Conformance](#conformance), and [Revisions](#revisions) follow them.

## Terms

- **CSEK (Client-Supplied Encryption Key).** S2's server-side encryption mode ([SDK spec C4](../sdk/spec.md#c-client)) in which the client sends raw key material to S2 in the `s2-encryption-key` HTTP header. Distinct from client-side end-to-end encryption defined here.
- **Client-side E2EE.** End-to-end authenticated encryption performed strictly on the client so plaintext bodies, encrypted headers, and key material never leave customer-controlled compute; S2 receives and stores only ciphertext and unencrypted framing metadata.
- **Key ID (`key_id`, wire field `k`).** A non-empty UTF-8 identifier (1–512 bytes) naming the key or Key Encryption Key (KEK) used to encrypt or wrap a record's key material.
- **DEK (Data Encryption Key).** A 32-byte symmetric key used to encrypt records directly (or to derive per-record subkeys). In envelope encryption, a locally generated DEK is encrypted ("wrapped") under a KEK (such as a cloud KMS key) to produce a **wrapped DEK** (`wrapped_dek`, wire field `w`).
- **Passthrough header.** A caller-selected record header left plaintext in the wire record's outer `headers` alongside `s2-enc` and authenticated via AEAD associated data (`F3`, `F5`).
- **Key commitment.** Cryptographic binding of a ciphertext to a single decryption key so an attacker cannot craft a ciphertext that decrypts validly under two different keys.
- **Data-intrinsic failure.** A permanent property of a wire record and resolved key state (`KeyNotFound`, `Unencrypted`, `UnsupportedAlgorithm`, `UnsupportedVersion`, `AuthenticationFailed`, or `Malformed`) that will not succeed on retry.
- **Operational key-provider failure.** A runtime failure returned by a `KeyProvider` (such as a KMS network outage, timeout, throttle, or IAM error) rather than permanent key absence (`K2`).

## F. Wire format

Client-side E2EE transforms standard S2 `AppendRecord` and `SequencedRecord` values with no changes to the S2 data-plane API.

1. **One-to-one mapping and command-record passthrough.** Each non-command plaintext `AppendRecord` encrypts into exactly one wire `AppendRecord`, preserving the caller's optional `timestamp` unchanged. Command records—identified by `is_command_record()` (`headers.len() == 1 && headers[0].name.is_empty()`, [SDK spec D2](../sdk/spec.md#d-data))—must never be encrypted: writers pass command records through unmodified (`+0` metered bytes), and readers recognize command records before checking for `s2-enc`.
2. **Outer `s2-enc` header.** Every client-encrypted record carries exactly one outer header with exact byte name `s2-enc` (`0x73 0x32 0x2d 0x65 0x6e 0x63`). Its value is a compact UTF-8 JSON object:

   ```json
   {"v":1,"a":"a256gcm-hkdf","k":"key-2026-q4","w":"<optional-base64-wrapped-dek>"}
   ```

   - **`v`** (required integer): envelope format version, equal to `1` for this revision. A missing or non-integer `v` fails with `Malformed`; an integer `v != 1` fails with `UnsupportedVersion`.
   - **`a`** (required string): algorithm suite wire identifier (`S1`). A missing or non-string `a` fails with `Malformed`; an unrecognized or unimplemented string fails with `UnsupportedAlgorithm`.
   - **`k`** (required string): non-empty UTF-8 key ID of `1` to `512` UTF-8 bytes. Missing, non-string, empty, or over-length `k` fails with `Malformed` on decode (and `ValidationError` on write or provider construction).
   - **`w`** (optional string): standard padded base64 ([RFC 4648 §4](https://www.rfc-editor.org/rfc/rfc4648#section-4), no whitespace) encoding a non-empty wrapped DEK of `1` to `8192` decoded bytes. Writers omit `w` when no wrapped DEK is present. A `null`, non-string, empty, invalid-base64, or over-length `w` fails with `Malformed`.

   Writers must place `s2-enc` at outer `headers[0]`. Readers must locate `s2-enc` at any outer index and reject duplicate `s2-enc` headers or invalid JSON with `Malformed`. For forward compatibility, when `v == 1` and `a` is recognized, readers must ignore unrecognized JSON fields in `s2-enc` while authenticating the exact raw `s2-enc` header bytes in AAD (`F5`); any breaking wire or cryptographic change must define a new `v` or `a`.
3. **Plaintext passthrough headers.** By default, all caller headers are encrypted inside the inner plaintext (`F4`). Callers may configure an allowlist of exact header names (byte sequences) to remain plaintext in outer `headers`. Configuring `s2-enc` or `""` (empty name) as a passthrough header fails immediately with `ValidationError`. A caller header named `s2-enc` that is not in the passthrough allowlist is encrypted inside `inner_headers` without colliding with outer `s2-enc`. Writers emit outer headers in exact order `[s2-enc, ...passthrough_headers_in_caller_order]`. Readers restore decrypted record headers in exact order `[...outer_passthrough_headers_in_wire_order, ...decrypted_inner_headers_in_order]`.
4. **Inner plaintext encoding.** Before encryption, `(inner_headers, inner_body)` is serialized canonically using unsigned LEB128 varints in the `u32` domain (`0` to `2³² − 1`, at most 5 bytes):

   ```text
   inner_plaintext =
       varint(len(inner_headers))
    || concat(
           varint(len(h.name))  || h.name
        || varint(len(h.value)) || h.value
           for h in inner_headers
       )
    || inner_body
   ```

   When `inner_headers` is empty, the encoding is `0x00 || inner_body` (1 byte overhead). Decoders must reject overlong (non-canonical) varints, varints exceeding `2³² − 1`, truncated slices, or any inner header with `name.len() == 0` with `Malformed`. All bytes remaining after the last header value form `inner_body`.
5. **Canonical AEAD associated data (AAD).** Every algorithm suite computes the same length-prefixed AAD using unsigned 32-bit big-endian (`u32be`) lengths:

   ```text
   aad =
       u32be(10)                 || b"s2-e2ee-v1"
    || u32be(len(scope_basin))   || utf8(scope_basin)
    || u32be(len(scope_stream))  || utf8(scope_stream)
    || u32be(len(app_aad))       || app_aad
    || u32be(len(outer_headers))
    || concat(
           u32be(len(h.name))  || h.name
        || u32be(len(h.value)) || h.value
           for h in outer_headers
       )
    || u32be(len(suite_frame_prefix)) || suite_frame_prefix
   ```

   - **`aad_scope`:** `stream` (default) sets `scope_basin = basin_name` and `scope_stream = stream_name`; `basin` sets `scope_basin = basin_name` and `scope_stream = ""`; `global` sets both to `""`.
   - **`app_aad`:** optional caller-supplied bytes (default empty).
   - **`outer_headers`:** the exact raw wire bytes of every outer header—including `s2-enc` verbatim (never re-serialized JSON) and every passthrough header—in exact wire order.
   - **`suite_frame_prefix`:** the unencrypted binary prefix of outer `body` defined by the algorithm suite (`S2`–`S4`).

## S. Algorithm suites

1. **Registry and browser-support labeling.** Every conforming implementation must implement `a256gcm-hkdf` and use it as the default suite. Optional suites (`aegis256`, `xchacha20-hkdf`) are not natively supported by browser WebCrypto; implementations exposing them must clearly label them as server-only / non-browser in their types and documentation. All v1 suites require exact 32-byte (256-bit) key material.

   | Suite ID (`a`) | Key size | Outer body layout | Body overhead | Key-committing | Requirement | Browser WebCrypto |
   |---|---|---|---|---|---|---|
   | `a256gcm-hkdf` | 32 B | `salt (32B) \|\| commitment (32B) \|\| ct \|\| tag (16B)` | +80 B | Yes (32 B HKDF) | **Required (default)** | **Yes (native)** |
   | `aegis256` | 32 B | `nonce (32B) \|\| ct \|\| tag (32B)` | +64 B | Yes (native 256-bit tag) | Optional | No |
   | `xchacha20-hkdf` | 32 B | `salt (32B) \|\| commitment (32B) \|\| ct \|\| tag (16B)` | +80 B | Yes (32 B HKDF) | Optional | No |

2. **`a256gcm-hkdf` (AES-256-GCM + HKDF-SHA256).**
   - **Encrypt:** Generate 32 cryptographically random bytes for `salt`. Derive two independent 32-byte values via RFC 5869 HKDF-SHA256 using two domain-separated `HKDF-Expand` calls:

     ```text
     PRK        = HKDF-Extract(salt = salt, IKM = key_bytes)
     record_key = HKDF-Expand(PRK, info = b"s2-e2ee-v1:key:a256gcm-hkdf",    L = 32)
     commitment = HKDF-Expand(PRK, info = b"s2-e2ee-v1:commit:a256gcm-hkdf", L = 32)
     ```

     Build `aad` (`F5`) with `suite_frame_prefix = salt || commitment` (64 bytes). Encrypt `inner_plaintext` (`F4`) with AES-256-GCM using `key = record_key`, 12-byte all-zero nonce (`0x00 * 12`), 16-byte tag, and `aad`. Set outer `body = salt || commitment || ciphertext || tag`.
   - **Decrypt:** If `body.len() < 80`, fail with `Malformed`. Split `salt = body[0..32]`, `expected_commitment = body[32..64]`, `ct_and_tag = body[64..]`. Derive `(record_key, commitment)` from `(key_bytes, salt)`. Compare `commitment` and `expected_commitment` in constant time; on mismatch fail with `AuthenticationFailed` without attempting GCM decryption. Build `aad` with `suite_frame_prefix = salt || expected_commitment` and decrypt `ct_and_tag` with AES-256-GCM (`nonce = 0x00 * 12`, `aad`); on failure return `AuthenticationFailed`. Decode `inner_plaintext` per `F4`.
3. **`aegis256` (AEGIS-256-256, optional server-only).**
   - **Encrypt:** Generate 32 cryptographically random bytes for `nonce`. Build `aad` (`F5`) with `suite_frame_prefix = nonce` (32 bytes). Encrypt `inner_plaintext` (`F4`) using AEGIS-256 with a 32-byte (256-bit) authentication tag (`AEGIS-256-256`) and `aad`. Set outer `body = nonce || ciphertext || tag`.
   - **Decrypt:** If `body.len() < 64`, fail with `Malformed`. Split `nonce = body[0..32]`, `ciphertext = body[32..len-32]`, `tag = body[len-32..]`. Build `aad` with `suite_frame_prefix = nonce` and decrypt; on failure return `AuthenticationFailed`. Decode `inner_plaintext` per `F4`.
4. **`xchacha20-hkdf` (XChaCha20-Poly1305 + HKDF-SHA256, optional server-only).**
   - Identical to `S2` except HKDF `info` labels are `b"s2-e2ee-v1:key:xchacha20-hkdf"` and `b"s2-e2ee-v1:commit:xchacha20-hkdf"`, and the AEAD cipher is XChaCha20-Poly1305 with a 24-byte all-zero nonce (`0x00 * 24`) and 16-byte Poly1305 tag.

## K. Key management

1. **Separation from CSEK.** Client-side E2EE key types, providers, and stream entry points must be distinct from CSEK's `EncryptionKey` and `with_encryption_key()` ([SDK spec C4](../sdk/spec.md#c-client)). Implementations must not reuse `EncryptionKey` for client-side E2EE.
2. **`KeyProvider` contract.** Every implementation defines an async (or context-accepting) `KeyProvider` interface with two operations:
   - `get_write_key()` returns `WriteKeyMaterial { key_id, algorithm, key_bytes, wrapped_dek }` or fails with `KeyProviderError`.
   - `get_read_key(key_id, algorithm, wrapped_dek)` returns:
     - `Some(key_bytes)` when the key is resolved;
     - `None` when the key is permanently absent (for example, deleted for crypto-shredding or unknown `key_id`), which maps to `NotDecryptedReason::KeyNotFound` (`R2`);
     - `KeyProviderError` on an operational or transient failure (for example, KMS unavailable, throttled, or unauthorized), which must propagate as an operation or session error and must never be classified as `NotDecrypted`.

   If a custom `KeyProvider` returns key material whose length does not match the suite's required 32 bytes, or an invalid `key_id` or `wrapped_dek` (`F2`), the call fails with `KeyProviderError` (on read) or `ValidationError` (on write).
3. **`StaticKey` and `Keyring`.** Every implementation provides:
   - **`StaticKey`:** holds one `(key_id, key_bytes)` and an algorithm suite (default `a256gcm-hkdf`). Rejects empty or >512-byte `key_id`, non-32-byte key material, or invalid standard padded base64 (ignoring surrounding whitespace; rejecting unpadded, URL-safe, or interior-whitespace text) with `ValidationError` at construction.
   - **`Keyring`:** holds an active `primary_key_id`, a map of `key_id -> key_bytes`, and an algorithm suite (default `a256gcm-hkdf`). Validates every entry per `StaticKey` and requires `primary_key_id` to exist in the map (`ValidationError` otherwise). Encrypts with `primary_key_id` (omitting `w`) and resolves any stored `key_id` on read (returning `None` for unknown `key_id` or if `wrapped_dek` is present).
4. **`EnvelopeKeyProvider` and `KeyWrapper`.** Every implementation provides `EnvelopeKeyProvider` wrapping a caller-supplied `KeyWrapper` (`generate_data_key()` or `wrap_dek()`, plus `unwrap_dek(key_id, wrapped_dek) -> Option<key_bytes>`):
   - **Write-side DEK cache:** caches the active `(key_id, plaintext_dek, wrapped_dek)` across records and rotates to a fresh 32-byte DEK once any configured threshold is reached (`max_records_per_dek`, `max_bytes_per_dek`, or `max_dek_age`; defaults in [Settings and constants](#settings-and-constants)). Invalid non-positive thresholds fail with `ValidationError` at construction.
   - **Read-side DEK cache:** caches unwrapped DEKs in a bounded LRU cache keyed by `(key_id, sha256(wrapped_dek))` with configurable `read_cache_max_entries` and `read_cache_ttl`, deduplicating concurrent in-flight `unwrap_dek()` calls for the same cache key.
5. **Secret handling and logging.** Following [SDK spec L3](../sdk/spec.md#l-logging), raw keys, DEKs, key providers, and plaintext record contents must be redacted in debug/display formatting, must never appear in logs or error messages, and should be zeroized on drop where the language permits.

## W. Writing

1. **Companion packaging and layered API.** Client-side E2EE is designed to be implemented strictly on top of each SDK's public stream API (`basin_name`, `name`, `with_stream_config()`, `with_retry()`, `append()`, `producer()`, `append_session()`, `read()`, `read_batch_session()`, `check_tail()`), allowing it to ship as a companion package (`s2-crypto`, `@s2-dev/crypto`, etc.) with no private access to core transport internals (and optionally re-exported behind an opt-in feature or subpath). Every implementation exposes:
   - **Core codec:** `RecordEncryptor` and `RecordDecryptor`, performing pure record transformations (`AppendRecord -> AppendRecord`, `SequencedRecord -> DecryptedRecord`).
   - **Stream handle:** `EncryptedStream`, wrapping an `S2Stream`, automatically populating `(basin_name, stream_name)` for `aad_scope = stream` (`F5`), and exposing `with_stream_config()`, `with_retry()`, `check_tail()`, `append()`, `producer()`, `append_session()`, `read()`, `read_session()`, `read_batch_session()`, and the inspected read methods (`R2`).
2. **Pre-batch encryption and metered-size limits.** Because S2 meters encrypted wire records ([SDK spec D3](../sdk/spec.md#d-data)):
   - **`Producer` and `Batcher`:** must encrypt each non-command `AppendRecord` **before** measuring `metered_bytes`, enforcing `max_batch_bytes` (≤ 1 MiB), and reserving `max_unacked_bytes`. An encrypted record exceeding `max_batch_bytes` fails `submit()` immediately with `ValidationError` without accepting the record or closing the session.
   - **Unary `append()` and `AppendSession::submit()`:** encrypt every non-command record in the batch before sending and validate that the encrypted batch satisfies `RECORD_BATCH_MAX` (≤ 1000 records, ≤ 1 MiB metered bytes); overflow fails with `ValidationError` before any network I/O.
   - **Sizing helpers:** `RecordEncryptor` exposes `overhead_bytes()` (the deterministic metered-byte overhead for a record with no inner headers under the current key metadata) so callers building manual batches can size plaintext headroom accurately.
3. **Immutability and retry stability.** Callers' inputs are snapshotted on acceptance ([SDK spec C10](../sdk/spec.md#c-client)). Each record or batch is encrypted once upon acceptance; transport retries and session reconnects must resend the exact encrypted ciphertext without re-encrypting.
4. **Compression.** Pre-encryption compression is not performed in Revision 1. Transport-level compression ([SDK spec C6](../sdk/spec.md#c-client)) remains governed by the underlying client configuration.

## R. Reading

Client-side E2EE reads never silently skip records; every record on the stream preserves its `seq_num`, `timestamp`, and session continuity invariants ([SDK spec R3, R6, R7](../sdk/spec.md#r-reading)).

1. **Strict reads (default).** `EncryptedStream`'s `read()`, `read_session()`, and `read_batch_session()` are fail-closed and return the same `ReadBatch` and `SequencedRecord` types as `S2Stream`:
   - Valid encrypted records are returned decrypted (`s2-enc` stripped, passthrough + inner headers restored per `F3`, decrypted body).
   - Command records pass through unmodified and remain identifiable via `is_command_record()` (`F1`).
   - Any data-intrinsic failure (`R2`) fails the unary call or terminates the read session with `DecryptionError` (`E1`).
2. **Inspected reads and `DecryptedRecord`.** `EncryptedStream`'s `read_inspected()`, `read_session_inspected()`, and `read_batch_session_inspected()` accept a `DecryptionPolicy` (`R3`) and yield `DecryptedRecord`, a tagged union with three variants:
   - **`Record`:** `{ record: SequencedRecord, key_id: String, algorithm: Algorithm }` — authenticated and decrypted data record.
   - **`Command`:** `{ record: SequencedRecord }` — unencrypted S2 command record (`F1`).
   - **`NotDecrypted`:** `{ seq_num, timestamp, key_id: Option<String>, algorithm: Option<String>, unverified_headers, ciphertext, reason: NotDecryptedReason }` — record that could not be decrypted for a data-intrinsic reason. `NotDecrypted` must not expose a `record` or plaintext `body` field; its raw outer body is named `ciphertext` and its raw outer headers are named `unverified_headers` (because outer headers are unauthenticated when `reason` is `AuthenticationFailed`, `Malformed`, `Unencrypted`, `UnsupportedVersion`, or `UnsupportedAlgorithm`).

   `NotDecryptedReason` has six variants:
   - `KeyNotFound` — `KeyProvider::get_read_key()` returned `None` (`K2`).
   - `Unencrypted` — non-command record missing an `s2-enc` header.
   - `UnsupportedAlgorithm` — `s2-enc.a` is unrecognized or unsupported by this implementation.
   - `UnsupportedVersion` — `s2-enc.v` is an integer other than `1`.
   - `AuthenticationFailed` — key commitment mismatch, AEAD tag failure, wrong key, tampered outer headers, or mismatched AAD.
   - `Malformed` — invalid or duplicate `s2-enc` header, invalid base64 `w`, truncated suite body, or malformed inner plaintext framing (`F4`).

   Every `DecryptedRecord` variant exposes `seq_num()`, `timestamp()`, and `into_record()` (returning `record` for `Record` and `Command`, or `DecryptionError` for `NotDecrypted`).
3. **`DecryptionPolicy`.** Governs how inspected reads handle `NotDecryptedReason` variants:
   - `DecryptionPolicy::strict()` (default) fails closed on every `NotDecryptedReason` with `DecryptionError` (useful when callers want `key_id` / `algorithm` metadata while remaining strict).
   - `surface(reason)` opts in to returning `DecryptedRecord::NotDecrypted` inline for the named reason(s) while continuing to fail closed on all other reasons.
   - `surface_all()` returns `DecryptedRecord::NotDecrypted` inline for all six reasons.
   - `RecordDecryptor::decrypt()` always returns `Result<DecryptedRecord, KeyProviderError>` directly without applying a policy.
4. **Read-session state invariants and batch key resolution.**
   - Both strict and inspected `EncryptedReadSession` implementations must preserve [SDK spec R7](../sdk/spec.md#r-reading): `next_seq_num` advances only when a record is delivered to the caller. On a `DecryptionError` or `KeyProviderError` while processing the record at `seq_num = N`, `next_seq_num` must remain `N` (never advancing to `N + 1`).
   - An implementation built as a companion package should wrap `ReadBatchSession` rather than `ReadSession` so it controls per-record delivery advancement of `next_seq_num`, `last_observed_tail`, and `is_caught_up`, and may collect distinct `(key_id, wrapped_dek)` pairs across each `ReadBatch` to resolve `KeyProvider` cache misses concurrently before decrypting records in sequence order.
   - Operational `KeyProviderError`s must never be mapped to `NotDecrypted` and must never advance `next_seq_num`.

## E. Errors

1. **Error types and predicates.** Extending [SDK spec E1, E3, E4](../sdk/spec.md#e-errors):

   | Error | When raised | `has_no_side_effects` | `is_retryable` |
   |---|---|---|---|
   | `DecryptionError` | A record fails decryption under strict reads (`R1`) or the active `DecryptionPolicy` (`R3`). Exposes `seq_num`, `timestamp`, `key_id`, `algorithm`, and `reason: NotDecryptedReason`. | `true` | `false` |
   | `KeyProviderError` | `KeyProvider` fails operationally (`K2`). Carries a provider-set `is_retryable` flag (default `false`, e.g., `true` for KMS `503`/throttling) and underlying cause. | `true` (on reads and pre-send writes) | provider flag (default `false`) |
   | `ValidationError` | Invalid key material, `key_id`, passthrough header (`F3`), cache settings (`K4`), or post-encryption record/batch exceeding `RECORD_BATCH_MAX` (`W2`). | `true` | `false` |

   Error messages must include the basin and stream names (when applicable), `seq_num` (for `DecryptionError`), and `key_id` (when known), and must never include key bytes or plaintext payloads (`K5`).

## Settings and constants

| Name | Default | Valid range | Reference |
|---|---|---|---|
| `algorithm` | `a256gcm-hkdf` | Supported suite ID | `S1` |
| `aad_scope` | `stream` | `stream`, `basin`, `global` | `F5` |
| `app_aad` | `b""` (empty) | any byte slice | `F5` |
| `passthrough_headers` | `[]` (empty) | exact byte names excluding `b"s2-enc"` and `b""` | `F3` |
| `key_id` length | — | `1`–`512` UTF-8 bytes | `F2` |
| `wrapped_dek` decoded length | — | `1`–`8192` bytes | `F2` |
| `max_records_per_dek` | `10_000` | `≥ 1` | `K4` |
| `max_bytes_per_dek` | `104_857_600` (100 MiB) | `≥ 1` | `K4` |
| `max_dek_age` | `900 s` (15 min) | `> 0` | `K4` |
| `read_cache_max_entries` | `1_024` | `≥ 0` (`0` disables cache) | `K4` |
| `read_cache_ttl` | `900 s` (15 min) | `> 0` | `K4` |

## Languages

| Language | Companion package | Stream entry point (`W1`) | Error integration (`E1`) |
|---|---|---|---|
| Rust | `s2-crypto` (workspace crate) | Extension trait `S2StreamCryptoExt::with_client_encryption(config)` | Flat operation error enums (`EncryptedReadError`, `EncryptedAppendError`, `EncryptedReadSessionError`, `EncryptedAppendSessionError`) wrapping `s2_sdk` errors + `DecryptionError` / `KeyProviderError` |
| TypeScript | `@s2-dev/crypto` (WebCrypto, zero runtime deps) | `encryptedStream(stream, config)` | `DecryptionError` and `KeyProviderError` subclass `S2Error` |
| Go | `.../crypto` subpackage / module (`s2crypto`) | `s2crypto.NewStream(stream, cfg)` | `*DecryptionError` and `*KeyProviderError` implement `S2Error` |
| Python | `s2-crypto` | `EncryptedStream(stream, cfg)` | `DecryptionError` and `KeyProviderError` subclass `S2Error` |

In TypeScript, `DecryptedRecord` is a discriminated union keyed by `kind: "record" | "command" | "not_decrypted"`; on `"not_decrypted"`, `record` is absent so TypeScript narrowing prevents accessing plaintext fields without checking `kind`.

## Conformance

An implementation conforms to this revision when it satisfies every rule in chapters `F`, `S` (at least `S1` and `S2`), `K`, `W`, `R`, and `E`, and passes all applicable cases in [`vectors/encryption.json`](vectors/encryption.json):

- Every testable rule has a test tagged with its rule ID (such as `// spec: crypto r1 F5`).
- Test runners must execute all cases for `a256gcm-hkdf`, validation, and wire/tamper checks, and may skip cases for unimplemented optional suites (`aegis256`, `xchacha20-hkdf`), reporting any skipped cases.

## Revisions

- **1 (Draft).** Initial draft revision.
