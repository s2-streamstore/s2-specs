# S2 Client-Side Cryptography Specification

**Revision 1 (Draft).**

This specification defines customer-owned-key, client-side end-to-end encryption (E2EE) for S2 records across all SDK languages (Python, TypeScript, Go, Rust, and future implementations), CLI tools, and browser clients.

Rules in this specification—and choices left to individual implementations—follow the same principles as the [SDK specification](../sdk/spec.md): correctness, elegance, idiom, and efficiency. Non-obvious rules and threat-model context are explained by rule ID in [rationale.md](rationale.md). The standalone protobuf schema for wire metadata and inner plaintext lives in [`crypto.proto`](crypto.proto).

## Reading this specification

- Every rule is a requirement. Where an implementation has a choice, the rule explicitly uses *may*.
- Each chapter has a letter prefix and numbered rules referenced by ID, such as `F5` or `S2`. While this revision is a draft, rule IDs may still change; once Revision 1 is finalized, rule IDs are permanently stable across future revisions (rules are never renumbered, and removed IDs are never reused). Include the revision (for example, `crypto r1 F5`) when the exact wording matters.
- Names are canonical. Every SDK uses the specification's terminology in its own casing and naming convention (see [Languages](#languages)). In this document, `name()` is a function or method, `Name` is a type, and any other `name` is an accessor, option, setting, value, or wire name.
- Rules that reference SDK concepts (`AppendRecord`, `SequencedRecord`, `is_command_record()`, `metered_bytes()`, `RECORD_BATCH_MAX`, `ValidationError`, `S2Error`, `ReadBatchSession`, etc.) build on the [SDK specification](../sdk/spec.md).

| Chapter | Covers |
|---|---|
| F | Wire format: proto3 `s2-enc` header, passthrough headers, proto3 `PlaintextRecord`, canonical AAD & `encryption_context` |
| S | Algorithm suites: registry and `a256gcm-hkdf` (Revision 1 required suite) |
| K | Key management: `KeyProvider`, `StaticKey`, `Keyring`, `EnvelopeKeyProvider`, wrapping-key authorization, secret handling |
| W | Writing: companion packaging, pre-batch encryption, metering, retries, compression |
| R | Reading: strict reads, inspected reads (`DecryptedRecord` & `DecryptionPolicy`), session continuity & cancellation safety |
| E | Errors: `DecryptionError`, `KeyProviderError`, `ValidationError`, error predicates |

[Terms](#terms) introduces key definitions before the chapters. [Settings and constants](#settings-and-constants), [Languages](#languages), [Conformance](#conformance), and [Revisions](#revisions) follow them.

## Terms

- **CSEK (Client-Supplied Encryption Key).** S2's server-side encryption mode ([SDK spec C4](../sdk/spec.md#c-client)) in which the client sends raw key material to S2 in the `s2-encryption-key` HTTP header. Distinct from client-side end-to-end encryption defined here.
- **Client-side E2EE.** End-to-end authenticated encryption performed strictly on the client so plaintext bodies, encrypted headers, and key material never leave customer-controlled compute; S2 receives and stores only ciphertext and unencrypted framing metadata.
- **Key ID (`key_id`).** A non-empty UTF-8 identifier (1–512 UTF-8 bytes) naming the symmetric key or Key Encryption Key (KEK) used to encrypt or wrap a record's key material.
- **DEK (Data Encryption Key).** A 32-byte symmetric key used to encrypt records directly (or to derive per-record subkeys). In envelope encryption, a locally generated DEK is encrypted ("wrapped") under a KEK (such as a cloud KMS key) to produce a **wrapped DEK** (`wrapped_dek`).
- **Encryption context (`encryption_context`).** An optional caller-supplied map of UTF-8 string keys to UTF-8 string values (default empty) bound into AEAD associated data (`F5`), passed to `KeyWrapper` for KMS encryption-context / AAD enforcement (`K4`), and included in envelope DEK cache keys.
- **Passthrough header.** A caller-selected record header left plaintext in the wire record's outer `headers` alongside `s2-enc` and authenticated via AEAD associated data (`F3`, `F5`).
- **Key commitment.** Cryptographic binding of a ciphertext to a single decryption key so an attacker cannot craft a ciphertext that decrypts validly under two different keys.
- **Data-intrinsic failure.** A permanent property of a wire record, encryption context, and resolved key state (`KeyNotFound`, `Unencrypted`, `UnsupportedAlgorithm`, `UnsupportedVersion`, `AuthenticationFailed`, or `Malformed`) that will not succeed on retry.
- **Operational key-provider failure.** A runtime failure returned by a `KeyProvider` (such as a KMS network outage, timeout, throttle, or IAM permission error) rather than permanent key absence or invalid wrapped key material (`K2`).

## F. Wire format

Client-side E2EE transforms standard S2 `AppendRecord` and `SequencedRecord` values with no changes to the S2 data-plane API.

1. **One-to-one mapping and command-record passthrough.** Each non-command plaintext `AppendRecord` encrypts into exactly one wire `AppendRecord`, preserving the caller's optional `timestamp` unchanged.
   - **On write:** A record with `headers.len() == 1 && headers[0].name.is_empty()` is passed through unmodified (`+0` metered bytes) **if and only if** it is a valid S2 command record known to this revision:
     - `headers[0].value == b"fence"` and `body` is valid UTF-8 with `body.len() <= 36`, or
     - `headers[0].value == b"trim"` and `body.len() == 8`.
     Any other record containing an empty header name—whether a single empty-named header that is not a valid known command, or a multi-header record where any header has `name.is_empty()`—must fail locally with `ValidationError` before encryption or network I/O.
   - **On read:** Readers recognize any record matching `is_command_record()` (`headers.len() == 1 && headers[0].name.is_empty()`, [SDK spec D2](../sdk/spec.md#d-data)) before checking for `s2-enc`, passing it through unmodified so older readers remain forward-compatible with future S2 command types. Command records are plaintext and unauthenticated, even in strict read mode (`R1`).
2. **Outer `s2-enc` header.** Every client-encrypted record carries exactly one outer header with exact byte name `s2-enc` (`0x73 0x32 0x2d 0x65 0x6e 0x63`), placed at outer `headers[0]`. Its value is the raw proto3 encoding of `s2.crypto.v1.EncryptionHeader` ([`crypto.proto`](crypto.proto)):

   ```protobuf
   message EncryptionHeader {
     uint32 version = 1;
     Algorithm algorithm = 2;
     string key_id = 3;
     optional bytes wrapped_dek = 4;
   }
   ```

   - **Position:** Writers must place `s2-enc` at outer `headers[0]`. Readers must require `s2-enc` at outer `headers[0]`: if `s2-enc` is absent from all outer headers, fail with `Unencrypted`; if `s2-enc` appears at any outer index `> 0` (either missing at index `0` or duplicated), fail with `Malformed`.
   - **Decoding:** Readers decode `headers[0].value` using standard proto3 wire decoding while strictly rejecting invalid UTF-8 in `key_id` (implementations using non-fatal UTF-8 decoders must explicitly verify UTF-8 validity). Any wire decode error or invalid UTF-8 fails with `Malformed`.
   - **`version` (field 1):** Equal to `1` for this revision. If `version == 0` (omitted or zero), fail with `Malformed`. If `version != 1`, fail with `UnsupportedVersion` (preserving `key_id` if 1–512 valid UTF-8 bytes and formatted `algorithm` if non-zero) before enforcing Revision 1 field requirements.
   - **`algorithm` (field 2):** Open proto3 enum `s2.crypto.v1.Algorithm` (`S1`). For `version == 1`, `0` (`ALGORITHM_UNSPECIFIED`) fails with `Malformed`; any unrecognized or unimplemented non-zero enum value fails with `UnsupportedAlgorithm` (preserving `key_id` and formatted `algorithm`, `R2`).
   - **`key_id` (field 3):** Non-empty valid UTF-8 string of `1` to `512` UTF-8 bytes. Empty or `> 512` bytes fails with `Malformed` on read (and `ValidationError` on write or provider construction).
   - **`wrapped_dek` (field 4, optional):** Raw wrapped DEK of `1` to `8192` bytes when present. Writers omit field 4 when no wrapped DEK is present. An explicitly present empty `wrapped_dek` (`0` bytes) or one exceeding `8192` bytes fails with `Malformed` on read (and `ValidationError` on write).
   - **Forward compatibility:** When `version == 1` and `algorithm` is recognized, readers ignore unrecognized proto3 fields in `EncryptionHeader` while authenticating the exact raw `s2-enc` header bytes verbatim in AAD (`F5`). Any breaking wire or cryptographic change must define a new `version` or `algorithm`.
3. **Plaintext passthrough headers.** By default, all caller headers are encrypted inside `PlaintextRecord` (`F4`). Callers may configure an allowlist of exact header names (byte sequences) to remain plaintext in outer `headers`. Configuring `s2-enc` or `""` (empty name) as a passthrough header fails immediately with `ValidationError`. A caller header named `s2-enc` that is not in the passthrough allowlist is encrypted inside `PlaintextRecord` without colliding with outer `s2-enc`. Writers emit outer headers in exact order `[s2-enc, ...passthrough_headers_in_caller_order]`. Readers restore decrypted record headers in exact order `[...outer_passthrough_headers_in_wire_order, ...decrypted_inner_headers_in_order]`.
4. **Inner plaintext encoding (`PlaintextRecord`).** Before encryption, `(inner_headers, inner_body)` is serialized as the canonical proto3 encoding of `s2.crypto.v1.PlaintextRecord` ([`crypto.proto`](crypto.proto)):

   ```protobuf
   message Header {
     bytes name = 1;
     bytes value = 2;
   }

   message PlaintextRecord {
     repeated Header headers = 1;
     bytes body = 2;
   }
   ```

   Writers omit empty `headers` and empty `body` per standard proto3 encoding (an empty record with no inner headers encodes to `0` bytes; a non-empty body with no inner headers adds `2`–`4` bytes for bodies up to `1 MiB`). Decoders parse decrypted bytes as standard proto3 `PlaintextRecord` and fail with `Malformed` on any wire decode error or if any decoded inner header has `name.len() == 0`. Unknown proto3 fields inside `PlaintextRecord` are ignored when `version == 1`.
5. **Canonical AEAD associated data (AAD) and `encryption_context`.** Every algorithm suite computes the same length-prefixed AAD using unsigned 32-bit big-endian (`u32be`) lengths:

   ```text
   aad =
       u32be(10) || b"s2-e2ee-v1"
    || u32be(len(encryption_context))
    || concat(
           u32be(len(utf8(k))) || utf8(k)
        || u32be(len(utf8(v))) || utf8(v)
           for (k, v) in sorted_by_utf8_key(encryption_context)
       )
    || u32be(len(outer_headers))
    || concat(
           u32be(len(h.name))  || h.name
        || u32be(len(h.value)) || h.value
           for h in outer_headers
       )
    || u32be(len(suite_frame_prefix)) || suite_frame_prefix
   ```

   - **`encryption_context`:** Optional caller-supplied `map<string, string>` (default empty `{}`). Entries must be sorted in strictly ascending lexicographical order of the UTF-8 byte encoding of each key (`utf8(k)`, not UTF-16 code units).
   - **`outer_headers`:** Exact raw wire bytes of every outer header—including `s2-enc` verbatim (never re-serialized protobuf) and every passthrough header—in exact wire order.
   - **`suite_frame_prefix`:** Unencrypted binary prefix of outer `body` defined by the algorithm suite (`S2`).

## S. Algorithm suites

1. **Registry.** Revision 1 defines a single required, default algorithm suite: `a256gcm-hkdf` (`ALGORITHM_A256GCM_HKDF = 1`). Every conforming implementation must implement `a256gcm-hkdf` and use it as the default suite. All Revision 1 suites require exact 32-byte (256-bit) key material. Future revisions may register additional suites by assigning new non-zero `Algorithm` enum values; any future suite not natively supported by browser WebCrypto must be clearly labeled as server-only in types and documentation.

   | Proto enum (`Algorithm`) | Canonical name | Key size | Outer body layout | Body overhead | Key-committing | Browser WebCrypto |
   |---|---|---|---|---|---|---|
   | `ALGORITHM_A256GCM_HKDF` (`1`) | `a256gcm-hkdf` | 32 B | `salt (32B) \|\| commitment (32B) \|\| ct \|\| tag (16B)` | +80 B | Yes (CMT-1, 32 B HKDF) | **Yes (native)** |

2. **`a256gcm-hkdf` (AES-256-GCM + HKDF-SHA256).**
   - **Encrypt:** Generate 32 cryptographically random bytes for `salt`. Derive two independent 32-byte values via RFC 5869 HKDF-SHA256 using two domain-separated `HKDF-Expand` calls:

     ```text
     PRK        = HKDF-Extract(salt = salt, IKM = key_bytes)
     record_key = HKDF-Expand(PRK, info = b"s2-e2ee-v1:key:a256gcm-hkdf",    L = 32)
     commitment = HKDF-Expand(PRK, info = b"s2-e2ee-v1:commit:a256gcm-hkdf", L = 32)
     ```

     Build `aad` (`F5`) with `suite_frame_prefix = salt || commitment` (64 bytes). Encrypt `PlaintextRecord` (`F4`) with AES-256-GCM using `key = record_key`, 12-byte all-zero nonce (`0x00 * 12`), 16-byte tag, and `aad`. Set outer `body = salt || commitment || ciphertext || tag`.
   - **Decrypt:** If `body.len() < 80`, fail with `Malformed`. Split `salt = body[0..32]`, `expected_commitment = body[32..64]`, `ct_and_tag = body[64..]`. Derive `(record_key, commitment)` from `(key_bytes, salt)`. Compare `commitment` and `expected_commitment` in constant time; on mismatch fail with `AuthenticationFailed` without attempting GCM decryption. Build `aad` with `suite_frame_prefix = salt || expected_commitment` and decrypt `ct_and_tag` with AES-256-GCM (`nonce = 0x00 * 12`, `aad`); on failure return `AuthenticationFailed`. Decode `PlaintextRecord` per `F4`.

## K. Key management

1. **Separation from CSEK.** Client-side E2EE key types, providers, and stream entry points must be distinct from CSEK's `EncryptionKey` and `with_encryption_key()` ([SDK spec C4](../sdk/spec.md#c-client)). Implementations must not reuse `EncryptionKey` for client-side E2EE. Callers may still intentionally layer `EncryptedStream` over a CSEK-configured `S2Stream` using separate keys for defense-in-depth.
2. **`KeyProvider` contract.** Every implementation defines an async (or context-accepting) `KeyProvider` interface with three operations:
   - `describe_write_key(encryption_context)` returns `WriteKeyMetadata { key_id, algorithm, wrapped_dek_len: Option<usize> }` or fails with `KeyProviderError`, **without consuming** any DEK usage quota (used by `overhead_bytes()`, `W2`).
   - `get_write_key(encryption_context, plaintext_bytes)` returns `WriteKeyMaterial { key_id, algorithm, key_bytes, wrapped_dek }` or fails with `KeyProviderError`. `plaintext_bytes` is the exact byte length of the serialized `PlaintextRecord` (`F4`) about to be encrypted; providers that enforce per-DEK usage limits (`K4`) reserve `(1 record, plaintext_bytes)` atomically against the returned DEK.
   - `get_read_key(key_id, algorithm, wrapped_dek, encryption_context)` returns one of:
     - `ReadKeyOutcome::Key(key_bytes)` when the key is resolved;
     - `ReadKeyOutcome::KeyNotFound` when the key is permanently absent or unauthorized (for example, unknown `key_id`, deleted key, or rejected by wrapping-key authorization policy), which maps to `NotDecryptedReason::KeyNotFound` (`R2`);
     - `ReadKeyOutcome::InvalidWrappedKey` when `key_id` is recognized/authorized, but `wrapped_dek` is unexpectedly absent, unexpectedly present for a raw key provider, or rejected cryptographically during unwrap (for example, corrupt ciphertext or KMS encryption-context mismatch), which maps to `NotDecryptedReason::AuthenticationFailed` (`R2`);
     - `KeyProviderError` on an operational or transient failure (for example, KMS unavailable, throttled, timeout, or IAM permission error), which must propagate as an operation or session error and must never be classified as `NotDecrypted`.

   If a custom `KeyProvider` returns key material whose length does not match the suite's required 32 bytes, or an invalid `key_id` or `wrapped_dek` (`F2`), the call fails with `KeyProviderError` (on read) or `ValidationError` (on write).
3. **`StaticKey` and `Keyring`.** Every implementation provides:
   - **`StaticKey`:** holds one `(key_id, key_bytes)` and an algorithm suite (default `a256gcm-hkdf`). Rejects empty or >512-byte `key_id`, non-32-byte key material, or invalid standard padded base64 (ignoring surrounding whitespace; rejecting unpadded, URL-safe, or interior-whitespace text) with `ValidationError` at construction. On `get_read_key()`, returns `KeyNotFound` if `key_id` does not match, `InvalidWrappedKey` if `key_id` matches and `wrapped_dek` is present, and `Key(key_bytes)` otherwise.
   - **`Keyring`:** holds an active `primary_key_id`, a map of `key_id -> key_bytes`, and an algorithm suite (default `a256gcm-hkdf`). Validates every entry per `StaticKey` and requires `primary_key_id` to exist in the map (`ValidationError` otherwise). Encrypts with `primary_key_id` (omitting `wrapped_dek`). On `get_read_key()`, returns `KeyNotFound` for unknown `key_id`, `InvalidWrappedKey` if `key_id` exists and `wrapped_dek` is present, and `Key(key_bytes)` otherwise.
4. **`EnvelopeKeyProvider` and `KeyWrapper`.** Every implementation provides `EnvelopeKeyProvider` wrapping a caller-supplied `KeyWrapper` (`generate_data_key(encryption_context)` or `wrap_dek(dek, encryption_context)`, plus `unwrap_dek(key_id, wrapped_dek, encryption_context) -> Result<ReadKeyOutcome, KeyProviderError>`):
   - **Wrapping-key authorization (required):** Because wire `key_id` and `wrapped_dek` are unauthenticated prior to unwrap, `EnvelopeKeyProvider` must require an explicit wrapping-key authorization policy (`AllowedWrappingKeys`) at construction—supporting at minimum an explicit allowlist of authorized `key_id`s (each validated per `F2`), a caller-supplied predicate (`key_id -> bool`, analogous to a KMS account/region discovery filter), and an explicit opt-in unrestricted mode. Before calling `KeyWrapper::unwrap_dek()`, `EnvelopeKeyProvider` checks the policy; an unauthorized `key_id` returns `ReadKeyOutcome::KeyNotFound` immediately without calling `KeyWrapper`. An authorized `key_id` with `wrapped_dek == None` returns `ReadKeyOutcome::InvalidWrappedKey`.
   - **Write-side DEK cache:** Caches the active `(key_id, plaintext_dek, wrapped_dek, created_at, records_used, bytes_used)` per canonical `encryption_context` (in a bounded cache) and rotates atomically to a fresh 32-byte DEK when any configured threshold is reached: `now - created_at >= max_dek_age`, `records_used >= max_records_per_dek`, or `bytes_used > 0 && bytes_used + plaintext_bytes > max_bytes_per_dek` (a single record exceeding `max_bytes_per_dek` is permitted on a fresh DEK with `bytes_used == 0`, triggering rotation on the next record). Invalid non-positive thresholds fail with `ValidationError` at construction. `describe_write_key(encryption_context)` inspects or initializes the active DEK metadata without incrementing `records_used` or `bytes_used`.
   - **Read-side DEK cache:** Caches successfully unwrapped DEKs (`ReadKeyOutcome::Key` only; never negative outcomes or errors) in a bounded LRU cache keyed by `(key_id, sha256(canonical_encryption_context), sha256(wrapped_dek))` with configurable `read_cache_max_entries` and `read_cache_ttl`, deduplicating concurrent in-flight `unwrap_dek()` calls for the same cache key.
5. **Secret handling and logging.** Following [SDK spec L3](../sdk/spec.md#l-logging), raw keys, DEKs, key providers, and plaintext record contents must be redacted in debug/display formatting, must never appear in logs or error messages, and should be zeroized on drop where the language permits.

## W. Writing

1. **Companion packaging and layered API.** Client-side E2EE is designed to be implemented strictly on top of each SDK's public stream API (`basin_name`, `name`, `with_stream_config()`, `with_retry()`, `append()`, `producer()`, `append_session()`, `read()`, `read_batch_session()`, `check_tail()`), allowing it to ship as a companion package (`s2-crypto`, `@s2-dev/crypto`, etc.) with no private access to core transport internals (and optionally re-exported behind an opt-in feature or subpath). Every implementation exposes:
   - **Core codec:** `RecordEncryptor` and `RecordDecryptor`, constructed from `CryptoConfig` alone, performing pure record transformations (`AppendRecord -> AppendRecord`, `SequencedRecord -> DecryptedRecord`).
   - **Stream handle:** `EncryptedStream`, wrapping an `S2Stream` and exposing `with_stream_config()`, `with_retry()`, `check_tail()`, `append()`, `producer()`, `append_session()`, `read()`, `read_session()`, `read_batch_session()`, and the inspected read methods (`R2`).
2. **Pre-batch encryption and metered-size limits.** Because S2 meters encrypted wire records ([SDK spec D3](../sdk/spec.md#d-data)):
   - **`Producer` and `Batcher`:** must encrypt each non-command `AppendRecord` **before** measuring `metered_bytes`, enforcing `max_batch_bytes` (≤ 1 MiB), and reserving `max_unacked_bytes`. An encrypted record exceeding `max_batch_bytes` fails `submit()` immediately with `ValidationError` without accepting the record or closing the session.
   - **Unary `append()` and `AppendSession::submit()`:** encrypt every non-command record in the batch before sending and validate that the encrypted batch satisfies `RECORD_BATCH_MAX` (≤ 1000 records, ≤ 1 MiB metered bytes); overflow fails with `ValidationError` before any network I/O.
   - **Sizing helpers:** `RecordEncryptor` exposes `overhead_bytes(plaintext_body_len)` returning the exact metered-byte overhead added to a headerless record of `plaintext_body_len` bytes under the current write key metadata (via non-consuming `describe_write_key()`, `K2`).
3. **Immutability and retry stability.** Callers' inputs are snapshotted on acceptance ([SDK spec C10](../sdk/spec.md#c-client)). Each record or batch is encrypted once upon acceptance; transport retries and session reconnects must resend the exact encrypted ciphertext without re-encrypting.
4. **Compression.** Pre-encryption compression is not performed in Revision 1. Transport-level compression ([SDK spec C6](../sdk/spec.md#c-client)) remains governed by the underlying client configuration.

## R. Reading

Client-side E2EE reads never silently skip records; every record on the stream preserves its `seq_num`, `timestamp`, and session continuity invariants ([SDK spec R3, R6, R7](../sdk/spec.md#r-reading)).

1. **Strict reads (default).** `EncryptedStream`'s `read()`, `read_session()`, and `read_batch_session()` are fail-closed and return the same `ReadBatch` and `SequencedRecord` types as `S2Stream`:
   - Valid encrypted records are returned decrypted (`s2-enc` stripped, passthrough + inner headers restored per `F3`, decrypted body).
   - Command records pass through unmodified and remain identifiable via `is_command_record()` (`F1`); they are plaintext and unauthenticated.
   - Any data-intrinsic failure (`R2`) fails the unary call or closes the read session with `DecryptionError` (`E1`). To recover past a permanently undecryptable record in strict mode, callers may inspect or dead-letter `DecryptionError.seq_num` and open a new session starting at `seq_num + 1` (or switch to `read_session_inspected()` for non-stalling handling).
2. **Inspected reads and `DecryptedRecord`.** `EncryptedStream`'s `read_inspected()`, `read_session_inspected()`, and `read_batch_session_inspected()` accept a `DecryptionPolicy` (`R3`) and yield `DecryptedRecord`, a tagged union with three variants:
   - **`Record`:** `{ record: SequencedRecord, key_id: String, algorithm: Algorithm }` — authenticated and decrypted data record.
   - **`Command`:** `{ record: SequencedRecord }` — unencrypted, unauthenticated S2 command record (`F1`).
   - **`NotDecrypted`:** `{ seq_num, timestamp, key_id: Option<String>, algorithm: Option<String>, unverified_headers, ciphertext, reason: NotDecryptedReason }` — record that could not be decrypted for a data-intrinsic reason. `NotDecrypted` must not expose a `record` or plaintext `body` field; its raw outer body is named `ciphertext` and its raw outer headers are named `unverified_headers` (because outer headers are unauthenticated whenever decryption fails). When a non-zero `algorithm` enum value was parsed from `s2-enc`, `algorithm` is set to its canonical string name (`"a256gcm-hkdf"` for `1`) if recognized, or `"unknown(<id>)"` (decimal signed 32-bit value) otherwise.

   `NotDecryptedReason` has six variants:
   - `KeyNotFound` — `KeyProvider::get_read_key()` returned `ReadKeyOutcome::KeyNotFound` (`K2`).
   - `Unencrypted` — non-command record with no `s2-enc` outer header.
   - `UnsupportedAlgorithm` — `s2-enc` carries an unrecognized or unsupported non-zero `algorithm` enum value.
   - `UnsupportedVersion` — `s2-enc` carries a non-zero `version != 1`.
   - `AuthenticationFailed` — key commitment mismatch, AEAD tag failure, wrong key, tampered outer headers, mismatched `encryption_context`, or `ReadKeyOutcome::InvalidWrappedKey` (`K2`).
   - `Malformed` — `s2-enc` at non-zero index or duplicated, invalid protobuf or invalid UTF-8 in `s2-enc`, missing/zero `version` or `algorithm`, invalid `key_id` or `wrapped_dek` length, truncated suite body, or malformed `PlaintextRecord` (`F4`).

   Every `DecryptedRecord` variant exposes `seq_num()`, `timestamp()`, and `into_record()` (returning `record` for `Record` and `Command`, or `DecryptionError` for `NotDecrypted`).
3. **`DecryptionPolicy`.** Governs how inspected reads handle `NotDecryptedReason` variants:
   - `DecryptionPolicy::strict()` (default) fails closed on every `NotDecryptedReason` with `DecryptionError` (useful when callers want `key_id` / `algorithm` metadata while remaining strict).
   - `surface(reason)` opts in to returning `DecryptedRecord::NotDecrypted` inline for the named reason(s) while continuing to fail closed on all other reasons.
   - `surface_all()` returns `DecryptedRecord::NotDecrypted` inline for all six reasons.
   - `RecordDecryptor::decrypt()` always returns `Result<DecryptedRecord, KeyProviderError>` directly without applying a policy.
4. **Read-session state invariants, cancellation safety, and batch key resolution.**
   - **Record sessions (`EncryptedReadSession`, `InspectedReadSession`):** Preserve [SDK spec R7](../sdk/spec.md#r-reading) per delivered record: `next_seq_num` advances to `r.seq_num + 1` only when record `r` is delivered to the caller. If a batch `[10, 11]` has valid record `10` and failing record `11`, record `10` is delivered (`next_seq_num` becomes `11`) and the subsequent pull fails with `DecryptionError { seq_num: 11 }` leaving `next_seq_num == 11`. If record `10` itself fails (or key prefetch fails with `KeyProviderError` before delivering `10`), neither record is delivered and `last_observed_tail` and `is_caught_up` remain unchanged.
   - **Batch sessions (`EncryptedReadBatchSession`, `InspectedReadBatchSession`):** Deliver batches atomically per [SDK spec R6a](../sdk/spec.md#r-reading). If batch `[10, 11]` fails on record `11` (with `DecryptionError { seq_num: 11 }`) or fails key lookup with `KeyProviderError`, the entire batch is undelivered: `next_seq_num` remains at `10` (the start of the undelivered batch, never advancing to `11`), `DecryptionError.seq_num` reports `11`, and `last_observed_tail` and `is_caught_up` remain unchanged.
   - **Cancellation safety:** If the caller cancels a pending pull while key resolution or decryption is awaiting, the fetched raw `ReadBatch` must be retained inside the session (never discarded) and `next_seq_num`, `last_observed_tail`, and `is_caught_up` must remain unchanged until delivery or terminal failure.
   - **Batch key resolution:** Companion-package implementations should wrap `ReadBatchSession` rather than `ReadSession` so they control per-record/per-batch state advancement and may collect distinct `(key_id, algorithm, wrapped_dek)` keys across each fetched `ReadBatch` to resolve `KeyProvider` cache misses concurrently before decrypting records in sequence order.
   - **Operational errors:** `KeyProviderError` must never be mapped to `NotDecrypted` and must never advance `next_seq_num` past an undelivered record or batch.

## E. Errors

1. **Error types and predicates.** Extending [SDK spec E1, E3, E4](../sdk/spec.md#e-errors):

   | Error | When raised | `has_no_side_effects` | `is_retryable` |
   |---|---|---|---|
   | `DecryptionError` | A record fails decryption under strict reads (`R1`) or the active `DecryptionPolicy` (`R3`). Exposes `seq_num`, `timestamp`, `key_id`, `algorithm`, and `reason: NotDecryptedReason`. | `true` | `false` |
   | `KeyProviderError` | `KeyProvider` fails operationally (`K2`). Carries a provider-set `is_retryable` flag (default `false`, e.g., `true` for KMS `503`/throttling) and underlying cause. | `true` (on reads and pre-send writes) | provider flag (default `false`) |
   | `ValidationError` | Invalid key material, `key_id`, wrapping-key allowlist, passthrough header (`F3`), invalid command or empty header name on write (`F1`), cache settings (`K4`), or post-encryption record/batch exceeding `RECORD_BATCH_MAX` (`W2`). | `true` | `false` |

   Error messages must include `seq_num` (for `DecryptionError`) and `key_id` (when known), and must never include key bytes or plaintext payloads (`K5`).

## Settings and constants

| Name | Default | Valid range | Reference |
|---|---|---|---|
| `algorithm` | `a256gcm-hkdf` (`1`) | Supported `Algorithm` enum value | `S1` |
| `encryption_context` | `{}` (empty map) | `map<string, string>` (valid UTF-8) | `F5` |
| `passthrough_headers` | `[]` (empty) | exact byte names excluding `b"s2-enc"` and `b""` | `F3` |
| `key_id` length | — | `1`–`512` UTF-8 bytes | `F2` |
| `wrapped_dek` length | — | `1`–`8192` bytes | `F2` |
| `max_records_per_dek` | `1_000_000` | `≥ 1` | `K4` |
| `max_bytes_per_dek` | `1_073_741_824` (1 GiB) | `≥ 1` | `K4` |
| `max_dek_age` | `900 s` (15 min) | `> 0` | `K4` |
| `write_cache_max_entries` | `64` | `≥ 1` | `K4` |
| `read_cache_max_entries` | `1_024` | `≥ 0` (`0` disables cache) | `K4` |
| `read_cache_ttl` | `900 s` (15 min) | `> 0` | `K4` |

## Languages

| Language | Companion package | Stream entry point (`W1`) | Error integration (`E1`) |
|---|---|---|---|
| Rust | `s2-crypto` (workspace crate) | Extension trait `S2StreamCryptoExt::with_client_encryption(config)` | Flat operation error enums (`EncryptedReadError`, `EncryptedAppendError`) wrapping `s2_sdk` errors + `DecryptionError` / `KeyProviderError` |
| TypeScript | `@s2-dev/crypto` (WebCrypto + `@protobuf-ts/runtime`) | `encryptedStream(stream, config)` | `DecryptionError` and `KeyProviderError` subclass `S2Error` |
| Go | `.../crypto` subpackage / module (`s2crypto`) | `s2crypto.NewStream(stream, cfg)` | `*DecryptionError` and `*KeyProviderError` implement `S2Error` |
| Python | `s2-crypto` | `EncryptedStream(stream, cfg)` | `DecryptionError` and `KeyProviderError` subclass `S2Error` |

In TypeScript, `DecryptedRecord` is a discriminated union keyed by `kind: "record" | "command" | "not_decrypted"`; on `"not_decrypted"`, `record` is absent so TypeScript narrowing prevents accessing plaintext fields without checking `kind`.

## Conformance

An implementation conforms to this revision when it satisfies every rule in chapters `F`, `S`, `K`, `W`, `R`, and `E`, and passes all cases in [`vectors/encryption.json`](vectors/encryption.json):

- Every testable rule has a test tagged with its rule ID (such as `// spec: crypto r1 F5`).
- All Revision 1 vector cases target `a256gcm-hkdf` and wire/validation behavior and are required for conformance.

## Revisions

- **1 (Draft).** Initial draft revision.
