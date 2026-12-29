# S2 Client-Side Cryptography Specification

**Revision 1 (Draft).**

This specification defines customer-owned-key, client-side end-to-end encryption (E2EE) for S2 records across all SDK languages (Python, TypeScript, Go, Rust, and future implementations), CLI tools, offline export readers, and browser clients.

Rules in this specification—and choices left to individual implementations—follow the same principles as the [SDK specification](../sdk/spec.md): correctness, elegance, idiom, and efficiency. Non-obvious rules, threat-model boundaries, and basin export interactions are explained by rule ID in [rationale.md](rationale.md). The standalone protobuf schema for wire metadata and inner plaintext lives in [`crypto.proto`](crypto.proto).

## Reading this specification

- Every rule is a requirement. Where an implementation has a choice, the rule explicitly uses *may*.
- Each chapter has a letter prefix and numbered rules referenced by ID, such as `F5` or `S2`. While this revision is a draft, rule IDs may still change; once Revision 1 is finalized, rule IDs are permanently stable across future revisions (rules are never renumbered, and removed IDs are never reused). Include the revision (for example, `crypto r1 F5`) when the exact wording matters.
- Names are canonical. Every SDK uses the specification's terminology in its own casing and naming convention (see [Languages](#languages)). In this document, `name()` is a function or method, `Name` is a type, and any other `name` is an accessor, option, setting, value, or wire name.
- Rules that reference SDK concepts (`AppendRecord`, `SequencedRecord`, `is_command_record()`, `metered_bytes()`, `RECORD_BATCH_MAX`, `ValidationError`, `S2Error`, `ReadBatchSession`, etc.) build on the [SDK specification](../sdk/spec.md).

| Chapter | Covers |
|---|---|
| F | Wire format: proto3 `s2-enc` header, passthrough headers, proto3 `PlaintextRecord`, canonical AAD & `encryption_context` |
| S | Encryption suites: registry and `a256gcm-hkdf` (Revision 1 required suite) |
| K | Key management: `KeyProvider`, `Keyring`, envelope wrapping-key authorization & KMS `KeyId` pinning, secret handling |
| W | Packaging, codec, and writing: in-SDK opt-in module, standalone `(headers, body)` codec, internal stream hook, ordering, backpressure, metering |
| R | Reading: strict stream reads, standalone `RecordDecryptor` & `DecryptedRecord`, session invariants & cancellation safety |
| E | Errors: `DecryptionError`, `KeyProviderError`, `ValidationError`, error predicates |

[Terms](#terms) introduces key definitions before the chapters. [Settings and constants](#settings-and-constants), [Languages](#languages), [Conformance](#conformance), and [Revisions](#revisions) follow them.

## Terms

- **CSEK (Client-Supplied Encryption Key).** S2's server-side encryption mode ([SDK spec C4](../sdk/spec.md#c-client)) in which the client sends raw key material to S2 in the `s2-encryption-key` HTTP header. Distinct from client-side end-to-end encryption defined here.
- **Client-side E2EE.** End-to-end authenticated encryption performed strictly on the client so plaintext bodies, encrypted headers, and key material never leave customer-controlled compute; S2 receives and stores only ciphertext and unencrypted framing metadata.
- **Suite (`suite`).** A non-zero identifier (`s2.crypto.v1.Suite`) naming both the envelope framing version and the cryptographic algorithm used to encrypt a record.
- **Key ID (`key_id`).** A non-empty UTF-8 identifier (1–512 UTF-8 bytes) naming the symmetric key or Key Encryption Key (KEK) used to encrypt or wrap a record's key material.
- **DEK (Data Encryption Key).** A 32-byte symmetric key used to encrypt records directly (or to derive per-record subkeys). In envelope encryption, a locally generated DEK is encrypted ("wrapped") under a KEK (such as a cloud KMS key) to produce a **wrapped DEK** (`wrapped_dek`).
- **Encryption context (`encryption_context`).** An optional caller-supplied map of UTF-8 string keys to UTF-8 string values (default empty) bound into AEAD associated data (`F5`) and passed to key providers for KMS encryption-context / AAD enforcement (`K4`).
- **Passthrough header.** A caller-selected record header left plaintext in the wire record's outer `headers` alongside `s2-enc` and authenticated via AEAD associated data (`F3`, `F5`).
- **Key commitment.** Cryptographic binding of a ciphertext to a single decryption key so an attacker cannot craft a ciphertext that decrypts validly under two different keys.
- **Data-intrinsic failure.** A permanent property of a wire record, encryption context, and resolved key state (`KeyNotFound`, `Unencrypted`, `UnsupportedSuite`, `AuthenticationFailed`, or `Malformed`) that will not succeed on retry.
- **Operational key-provider failure.** A runtime failure returned by a `KeyProvider` (such as a KMS network outage, timeout, throttle, or IAM permission error) rather than permanent key absence or invalid wrapped key material (`K2`).

## F. Wire format

Client-side E2EE transforms standard S2 `AppendRecord` and `SequencedRecord` values (and raw `(headers, body)` pairs in offline tools) with no changes to the S2 data-plane API or basin export format.

1. **One-to-one mapping and command-record passthrough.** Each non-command plaintext record encrypts into exactly one wire record, preserving any optional `timestamp` unchanged.
   - **On write:** A record with `headers.len() == 1 && headers[0].name.is_empty()` is passed through unmodified (`+0` metered bytes) **if and only if** it is a valid S2 command record known to this revision:
     - `headers[0].value == b"fence"` and `body` is valid UTF-8 with `body.len() <= 36`, or
     - `headers[0].value == b"trim"` and `body.len() == 8`.
     Any other record containing an empty header name—whether a single empty-named header that is not a valid known command, or a multi-header record where any header has `name.is_empty()`—must fail locally with `ValidationError` before encryption or S2 network I/O.
   - **On read:** Readers recognize any record matching `is_command_record()` (`headers.len() == 1 && headers[0].name.is_empty()`, [SDK spec D2](../sdk/spec.md#d-data)) before checking for `s2-enc`, passing it through unmodified so older readers remain forward-compatible with future S2 command types. Command records are plaintext and unauthenticated, even in strict read mode (`R1`).
2. **Outer `s2-enc` header.** Every client-encrypted record carries exactly one outer header with exact byte name `s2-enc` (`0x73 0x32 0x2d 0x65 0x6e 0x63`), placed at outer `headers[0]`. Its value is the raw proto3 encoding of `s2.crypto.v1.EncryptionHeader` ([`crypto.proto`](crypto.proto)):

   ```protobuf
   message EncryptionHeader {
     Suite suite = 1;
     string key_id = 2;
     optional bytes wrapped_dek = 3;
   }
   ```

   - **Writer serialization:** Writers must omit unset `wrapped_dek`, emit fields in ascending tag order (`suite`, `key_id`, optional `wrapped_dek`), emit each field at most once, and use minimal varints.
   - **Position:** Writers must place `s2-enc` at outer `headers[0]`. Readers must require `s2-enc` at outer `headers[0]`: if `s2-enc` is absent from all outer headers, fail with `Unencrypted`; if `s2-enc` appears at any outer index `> 0` (either missing at index `0` or duplicated), fail with `Malformed`.
   - **Decoding:** Readers decode `headers[0].value` using standard proto3 wire decoding while strictly rejecting invalid UTF-8 in `key_id` (implementations using non-fatal UTF-8 decoders must explicitly verify UTF-8 validity). Any wire decode error or invalid UTF-8 fails with `Malformed`.
   - **`suite` (field 1):** Open proto3 enum `s2.crypto.v1.Suite` (`S1`). If `suite == 0` (`SUITE_UNSPECIFIED` or omitted), fail with `Malformed`. Any unrecognized or unimplemented non-zero enum value fails with `UnsupportedSuite` (preserving `key_id` if 1–512 valid UTF-8 bytes and formatted `suite` as `"unknown(<id>)"`, `R2`) before enforcing Revision 1 field requirements.
   - **`key_id` (field 2):** Non-empty valid UTF-8 string of `1` to `512` UTF-8 bytes. Empty or `> 512` bytes fails with `Malformed` on read (and `ValidationError` on write or provider construction).
   - **`wrapped_dek` (field 3, optional):** Raw wrapped DEK of `1` to `8192` bytes when present. Writers omit field 3 when no wrapped DEK is present. An explicitly present empty `wrapped_dek` (`0` bytes) or one exceeding `8192` bytes fails with `Malformed` on read (and `ValidationError` on write).
   - **Forward compatibility:** When `suite` is recognized, readers ignore unrecognized proto3 fields in `EncryptionHeader` while authenticating the exact raw `s2-enc` header bytes verbatim in AAD (`F5`). Any breaking wire or cryptographic change must assign a new `Suite` enum value.
3. **Plaintext passthrough headers.** By default, all caller headers are encrypted inside `PlaintextRecord` (`F4`). Callers may configure an allowlist of exact header names (byte sequences) to remain plaintext in outer `headers`. Configuring `s2-enc` or `""` (empty name) as a passthrough header fails immediately with `ValidationError`. A caller header named `s2-enc` that is not in the passthrough allowlist is encrypted inside `PlaintextRecord` without colliding with outer `s2-enc`. Writers emit outer headers in exact order `[s2-enc, ...passthrough_headers_in_caller_order]`. Readers authenticate all outer headers (`F5`) and restore decrypted record headers in exact order `[...outer_passthrough_headers_in_wire_order, ...decrypted_inner_headers_in_order]`. Implementations and documentation must note that interleaved order between passthrough headers and encrypted headers is not preserved across roundtrip (relative order within passthrough headers and within encrypted headers is preserved).
4. **Inner plaintext encoding (`PlaintextRecord`).** Before encryption, `(inner_headers, inner_body)` is serialized as `s2.crypto.v1.PlaintextRecord` ([`crypto.proto`](crypto.proto)):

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

   Writers must omit empty `headers` and empty `body`, emit fields in ascending tag order (`headers` entries in caller order, then `body`; within each `Header`, `name` then `value`, omitting empty `value`), and use minimal varints (an empty record with no inner headers encodes to `0` bytes; a non-empty body with no inner headers adds `2`–`4` bytes for bodies up to `1 MiB`). Decoders parse decrypted bytes as standard proto3 `PlaintextRecord` and fail with `Malformed` on any wire decode error or if any decoded inner header has `name.len() == 0`. For Revision 1 suites, unknown proto3 fields inside `PlaintextRecord` are ignored only for additive metadata; any future change that alters the meaning or decoding of `headers` or `body` (such as inner compression) must define a new `Suite` enum value so older readers fail closed with `UnsupportedSuite`.
5. **Canonical AEAD associated data (AAD) and `encryption_context`.** Every suite computes the same length-prefixed AAD using unsigned 32-bit big-endian (`u32be`) lengths:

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
   - **`suite_frame_prefix`:** Unencrypted binary prefix of outer `body` defined by the suite (`S2`).

## S. Encryption suites

1. **Registry.** Revision 1 defines a single required, default suite: `a256gcm-hkdf` (`SUITE_A256GCM_HKDF = 1`). Every conforming implementation must implement `a256gcm-hkdf` and use it as the default suite. All Revision 1 suites require exact 32-byte (256-bit) key material. Future revisions may register additional suites by assigning new non-zero `Suite` enum values; any future suite not natively supported by browser WebCrypto must be clearly labeled as server-only in types and documentation.

   | Proto enum (`Suite`) | Canonical name | Key size | Outer body layout | Body overhead | Key-committing | Browser WebCrypto |
   |---|---|---|---|---|---|---|
   | `SUITE_A256GCM_HKDF` (`1`) | `a256gcm-hkdf` | 32 B | `salt (32B) \|\| commitment (32B) \|\| ct \|\| tag (16B)` | +80 B | Yes (CMT-1, 32 B HKDF) | **Yes (native)** |

2. **`a256gcm-hkdf` (AES-256-GCM + HKDF-SHA256).**
   - **Encrypt:** Generate 32 random bytes for `salt` directly from the operating system's cryptographically secure random number generator (CSPRNG, such as `crypto.getRandomValues`, Go `crypto/rand`, Python `os.urandom`, or Rust `getrandom`/`OsRng`)—never from an unseeded or userspace PRNG whose state can be duplicated across `fork()` or VM snapshot restore. Because the AES-GCM nonce is fixed at zero, any salt reuse under the same key is catastrophic GCM nonce reuse. Derive two independent 32-byte values via RFC 5869 HKDF-SHA256 using two domain-separated `HKDF-Expand` calls:

     ```text
     PRK        = HKDF-Extract(salt = salt, IKM = key_bytes)
     record_key = HKDF-Expand(PRK, info = b"s2-e2ee-v1:key:a256gcm-hkdf",    L = 32)
     commitment = HKDF-Expand(PRK, info = b"s2-e2ee-v1:commit:a256gcm-hkdf", L = 32)
     ```

     Build `aad` (`F5`) with `suite_frame_prefix = salt || commitment` (64 bytes). Encrypt `PlaintextRecord` (`F4`) with AES-256-GCM using `key = record_key`, 12-byte all-zero nonce (`0x00 * 12`), 16-byte tag, and `aad`. Set outer `body = salt || commitment || ciphertext || tag`.
   - **Decrypt:** If `body.len() < 80`, fail with `Malformed`. Split `salt = body[0..32]`, `expected_commitment = body[32..64]`, `ct_and_tag = body[64..]`. Derive `(record_key, commitment)` from `(key_bytes, salt)`. Compare `commitment` and `expected_commitment` in constant time; on mismatch fail with `AuthenticationFailed` without attempting GCM decryption. Build `aad` with `suite_frame_prefix = salt || expected_commitment` and decrypt `ct_and_tag` with AES-256-GCM (`nonce = 0x00 * 12`, `aad`); on failure return `AuthenticationFailed`. Decode `PlaintextRecord` per `F4`.

## K. Key management

1. **Separation from CSEK.** Client-side E2EE key types, providers, and stream entry points must be distinct from CSEK's `EncryptionKey` and `with_encryption_key()` ([SDK spec C4](../sdk/spec.md#c-client)). Implementations must not reuse `EncryptionKey` for client-side E2EE. Callers may still intentionally layer client-side E2EE over a CSEK-configured `S2Stream` using separate keys for defense-in-depth.
2. **`KeyProvider` contract.** Every implementation defines an async (or context-accepting) `KeyProvider` interface with two operations:
   - `get_write_key(encryption_context)` returns `WriteKeyMaterial { key_id, suite, key_bytes, wrapped_dek }` or fails with `KeyProviderError`.
   - `get_read_key(key_id, suite, wrapped_dek, encryption_context)` returns one of:
     - `ReadKeyOutcome::Key(key_bytes)` when the key is resolved;
     - `ReadKeyOutcome::KeyNotFound` when the key is permanently absent or unauthorized (for example, unknown `key_id`, deleted key, or rejected by wrapping-key authorization policy), which maps to `NotDecryptedReason::KeyNotFound` (`R2`);
     - `ReadKeyOutcome::InvalidWrappedKey` when `key_id` is recognized/authorized, but `wrapped_dek` is unexpectedly absent, unexpectedly present for a raw key provider, or rejected cryptographically during unwrap (for example, corrupt ciphertext, KMS `KeyId` mismatch, or KMS encryption-context mismatch), which maps to `NotDecryptedReason::AuthenticationFailed` (`R2`);
     - `KeyProviderError` on an operational or transient failure (for example, KMS unavailable, throttled, timeout, or IAM permission error), which must propagate as an operation or session error and must never be classified as `NotDecrypted`.

   If a custom `KeyProvider` returns key material whose length does not match the suite's required 32 bytes, or an invalid `key_id` or `wrapped_dek` (`F2`), the call fails with `KeyProviderError` (on read) or `ValidationError` (on write).
3. **`Keyring`.** Every implementation provides `Keyring`, holding an active `primary_key_id`, a map of `key_id -> key_bytes` (raw 32-byte keys), and a suite (default `a256gcm-hkdf`), along with a single-key constructor (e.g., `Keyring::single(key_id, key_bytes)`). Construction rejects empty or >512-byte `key_id`, non-32-byte key material, or a `primary_key_id` absent from the map with `ValidationError`. Encrypts with `primary_key_id` (omitting `wrapped_dek`). On `get_read_key()`, returns `KeyNotFound` for unknown `key_id`, `InvalidWrappedKey` if `key_id` exists and `wrapped_dek` is present, and `Key(key_bytes)` otherwise.
4. **Envelope encryption and KMS `KeyId` pinning.** The wire format (`F2`) and `KeyProvider` (`K2`) support inline `wrapped_dek` (1–8192 bytes) in Revision 1, while built-in KMS clients and concurrent DEK caches are optional and deferred from Revision 1 conformance. Any envelope `KeyProvider` (whether caller-supplied or SDK-provided) that unwraps wire `wrapped_dek` values must enforce both of the following security invariants:
   - **Wrapping-key authorization:** Because wire `key_id` and `wrapped_dek` are unauthenticated prior to unwrap, the provider must check `key_id` against an explicit caller-configured authorization policy (allowlist, predicate, or explicit opt-in unrestricted mode) before calling KMS; an unauthorized `key_id` returns `ReadKeyOutcome::KeyNotFound` without calling KMS. An authorized `key_id` with `wrapped_dek == None` returns `ReadKeyOutcome::InvalidWrappedKey`.
   - **KMS `KeyId` pinning:** When unwrapping `wrapped_dek` via a KMS whose decrypt API can otherwise resolve the key from ciphertext metadata alone (such as AWS KMS `Decrypt`), the provider must explicitly pass and pin the authorized `key_id` in the unwrap request so an attacker cannot pair an allowed wire `key_id` with a `wrapped_dek` encrypted under a different KMS key accessible to the same IAM role.
   - **Caching (if implemented):** Cache only `ReadKeyOutcome::Key` (never negative outcomes or errors), keyed by `(key_id, sha256(canonical_encryption_context), sha256(wrapped_dek))`.
5. **Secret handling and logging.** Following [SDK spec L3](../sdk/spec.md#l-logging), raw keys, DEKs, key providers, and plaintext record contents must be redacted in debug/display formatting, must never appear in logs or error messages, and should be zeroized on drop where the language permits.

## W. Packaging, codec, and writing

1. **In-SDK opt-in packaging, standalone codec core, and internal stream integration.** Client-side E2EE ships inside each main SDK as an opt-in module, subpath, feature, or extra (see [Languages](#languages)):
   - **Standalone codec (`RecordEncryptor`, `RecordDecryptor`):** Constructed from `CryptoConfig` alone, with **no imports or dependency** on client, HTTP, transport, or auth internals, and usable without constructing an `S2` client (for offline Parquet export readers, CLI tools, and migration pipelines). Exposes pure record transformations over raw `(ordered headers, body)` pairs as well as SDK `AppendRecord` / `SequencedRecord` adapters (preserving `timestamp` and `seq_num`), plus order-preserving batch helpers (`encrypt_batch()`, `decrypt_batch()`).
   - **Stream integration (`S2Stream::with_client_encryption(config)`):** Attaches client-side E2EE to an `S2Stream` via an **internal** record-transform hook rather than mirroring `S2Stream` in an external wrapper type. All existing `S2Stream` operations (`with_stream_config()`, `with_retry()`, `with_access_token()`, `check_tail()`, `append()`, `producer()`, `append_session()`, `read()`, `read_session()`, `read_batch_session()`, `state()`, timing callbacks, heartbeats, cancellation) continue to work with the same types and semantics.
2. **Pre-batch encryption, ordering, backpressure, and metered-size limits.** Because S2 meters encrypted wire records ([SDK spec D3](../sdk/spec.md#d-data)):
   - **`Producer` and `Batcher`:** Must encrypt each non-command `AppendRecord` **before** measuring `metered_bytes`, enforcing `max_batch_bytes` (≤ 1 MiB), and reserving `max_unacked_bytes`. An encrypted record exceeding `max_batch_bytes` fails `submit()` immediately with `ValidationError` without accepting the record or closing the session.
   - **Async ordering and bounded pre-encryption buffering:** When `KeyProvider` or crypto primitives are asynchronous (such as WebCrypto or KMS), `Producer` and `AppendSession` must preserve caller submission order ([SDK spec A4b](../sdk/spec.md#a-appending)) and bound in-flight pre-encryption records/bytes so pending plaintext cannot accumulate unbounded outside `max_unacked_bytes`.
   - **Unary `append()` and `AppendSession::submit()`:** Encrypt every non-command record in the batch before sending and validate that the encrypted batch satisfies `RECORD_BATCH_MAX` (≤ 1000 records, ≤ 1 MiB metered bytes); overflow fails with `ValidationError` before any S2 network I/O (key-provider resolution itself may perform network I/O).
3. **Immutability and retry stability.** Callers' inputs are snapshotted on acceptance ([SDK spec C10](../sdk/spec.md#c-client)). Each record or batch is encrypted once upon acceptance; transport retries and session reconnects must resend the exact encrypted ciphertext without re-encrypting.
4. **Compression.** Pre-encryption compression is not performed in Revision 1. Transport-level compression ([SDK spec C6](../sdk/spec.md#c-client)) remains governed by the underlying client configuration.

## R. Reading

Client-side E2EE reads never silently skip records; every record on the stream preserves its `seq_num`, `timestamp`, and session continuity invariants ([SDK spec R3, R6, R7](../sdk/spec.md#r-reading)).

1. **Strict reads on client-encrypted streams.** Calling `read()`, `read_session()`, or `read_batch_session()` on an `S2Stream` configured with `with_client_encryption()` is fail-closed and returns standard `ReadBatch` and `SequencedRecord` types:
   - Valid encrypted records are returned decrypted (`s2-enc` stripped, passthrough + inner headers restored per `F3`, decrypted body). `SequencedRecord::metered_bytes()` on a decrypted record reflects the decrypted record's size, not the wire/billed encrypted size.
   - Command records pass through unmodified and remain identifiable via `is_command_record()` (`F1`); they are plaintext and unauthenticated.
   - Any data-intrinsic failure (`R2`) fails the unary call or closes the read session with `DecryptionError` (`E1`), carrying the failing record's `seq_num`.
   - **Recovery without record loss:** Do not blindly resume at `DecryptionError.seq_num + 1` after a batch-session or unary-read failure. Because batch delivery is atomic (`R3`), if batch `[10, 11]` fails on record `11`, record `10` was **not** delivered (`next_seq_num` remains `10`, while `DecryptionError.seq_num` is `11`); resuming at `12` would silently skip valid record `10`. To recover without losing records, resume from the first undelivered position (`next_seq_num` for sessions, or the original read start for unary `read()`) using an unencrypted `S2Stream` with `RecordDecryptor` (`R2`), or read the valid prefix up to `DecryptionError.seq_num` first.
2. **Standalone `RecordDecryptor` and `DecryptedRecord`.** Callers needing per-record inspection (crypto-shredding, dead-lettering, migration, or offline reading of exported Parquet files) use `RecordDecryptor` directly over raw `(headers, body)` pairs or records read from an unencrypted `S2Stream`:
   - `RecordDecryptor::decrypt()` always returns `Result<DecryptedRecord, KeyProviderError>` directly without closing any stream.
   - `RecordDecryptor::decrypt_batch()` processes a sequence of records in order, prefetching distinct keys concurrently when beneficial and returning per-record `DecryptedRecord` outcomes (or, in strict batch helper form, the valid decrypted prefix alongside the first `DecryptionError` or `KeyProviderError`).
   - `DecryptedRecord` is a tagged union with three variants:
     - **`Record`:** `{ record, key_id: String, suite: Suite }` — authenticated and decrypted data record.
     - **`Command`:** `{ record }` — unencrypted, unauthenticated S2 command record (`F1`).
     - **`NotDecrypted`:** `{ seq_num?: SeqNum, timestamp?: Timestamp, key_id: Option<String>, suite: Option<String>, unverified_headers, ciphertext, reason: NotDecryptedReason }` — record that could not be decrypted for a data-intrinsic reason (`seq_num` and `timestamp` are populated when decrypting a `SequencedRecord` and omitted for raw `(headers, body)` inputs). `NotDecrypted` must not expose a `record` or plaintext `body` field; its raw outer body is named `ciphertext` and its raw outer headers are named `unverified_headers` (because outer headers are unauthenticated whenever decryption fails). When a non-zero `suite` enum value was parsed from `s2-enc`, `suite` is set to its canonical string name (`"a256gcm-hkdf"` for `1`) if recognized, or `"unknown(<id>)"` (decimal signed 32-bit value) otherwise.

   `NotDecryptedReason` has five variants:
   - `KeyNotFound` — `KeyProvider::get_read_key()` returned `ReadKeyOutcome::KeyNotFound` (`K2`).
   - `Unencrypted` — non-command record with no `s2-enc` outer header.
   - `UnsupportedSuite` — `s2-enc` carries an unrecognized or unsupported non-zero `suite` enum value.
   - `AuthenticationFailed` — key commitment mismatch, AEAD tag failure, wrong key, tampered outer headers, mismatched `encryption_context`, or `ReadKeyOutcome::InvalidWrappedKey` (`K2`).
   - `Malformed` — `s2-enc` at non-zero index or duplicated, invalid protobuf or invalid UTF-8 in `s2-enc`, missing/zero `suite`, invalid `key_id` or `wrapped_dek` length, truncated suite body, or malformed `PlaintextRecord` (`F4`).

   Every `DecryptedRecord` variant exposes `into_record()` (returning `record` for `Record` and `Command`, or `DecryptionError` for `NotDecrypted`).
3. **Read-session state invariants, cancellation safety, and batch key resolution.**
   - **Record sessions (`read_session()`):** Preserve [SDK spec R7](../sdk/spec.md#r-reading) per delivered record: `next_seq_num` advances to `r.seq_num + 1` only when record `r` is delivered to the caller. If a fetched batch `[10, 11]` has valid record `10` and failing record `11`, record `10` is delivered (`next_seq_num` becomes `11`) and the subsequent pull fails with `DecryptionError { seq_num: 11 }`, leaving `next_seq_num == 11`. If record `10` itself fails (or key prefetch fails with `KeyProviderError` before delivering `10`), neither record is delivered and `last_observed_tail` and `is_caught_up` remain unchanged.
   - **Batch sessions (`read_batch_session()`):** Deliver batches atomically per [SDK spec R6a](../sdk/spec.md#r-reading). If batch `[10, 11]` fails on record `11` (with `DecryptionError { seq_num: 11 }`) or fails key lookup with `KeyProviderError`, the entire batch is undelivered: `next_seq_num` remains at `10` (the start of the undelivered batch, never advancing to `11`), `DecryptionError.seq_num` reports `11`, and `last_observed_tail` and `is_caught_up` remain unchanged.
   - **Cancellation safety:** If the caller cancels a pending pull while key resolution or decryption is awaiting, the fetched raw `ReadBatch` must be retained inside the session (never discarded) and `next_seq_num`, `last_observed_tail`, and `is_caught_up` must remain unchanged until delivery or terminal failure.
   - **Batch key resolution:** Sessions may collect distinct `(key_id, suite, wrapped_dek)` keys across each fetched `ReadBatch` to resolve `KeyProvider` cache misses concurrently before decrypting records in sequence order.
   - **Operational errors:** `KeyProviderError` must never be mapped to `NotDecrypted` and must never advance `next_seq_num` past an undelivered record or batch.

## E. Errors

1. **Error types and predicates.** Extending [SDK spec E1, E3, E4](../sdk/spec.md#e-errors):

   | Error | When raised | `has_no_side_effects` | `is_retryable` |
   |---|---|---|---|
   | `DecryptionError` | A record fails decryption under strict reads (`R1`) or `DecryptedRecord::into_record()` (`R2`). Exposes `seq_num` (optional for raw codec inputs), `timestamp` (optional), `key_id`, `suite`, and `reason: NotDecryptedReason`. | `true` | `false` |
   | `KeyProviderError` | `KeyProvider` fails operationally (`K2`). Carries a provider-set `is_retryable` flag (default `false`, e.g., `true` for KMS `503`/throttling) and underlying cause. | `true` (on reads and pre-send writes) | provider flag (default `false`) |
   | `ValidationError` | Invalid key material, `key_id`, passthrough header (`F3`), invalid command or empty header name on write (`F1`), or post-encryption record/batch exceeding `RECORD_BATCH_MAX` (`W2`). | `true` | `false` |

   Error messages must include `seq_num` (when present on `DecryptionError`) and `key_id` (when known), and must never include key bytes or plaintext payloads (`K5`).

## Settings and constants

| Name | Default | Valid range | Reference |
|---|---|---|---|
| `suite` | `a256gcm-hkdf` (`1`) | Supported `Suite` enum value | `S1` |
| `encryption_context` | `{}` (empty map) | `map<string, string>` (valid UTF-8) | `F5` |
| `passthrough_headers` | `[]` (empty) | exact byte names excluding `b"s2-enc"` and `b""` | `F3` |
| `key_id` length | — | `1`–`512` UTF-8 bytes | `F2` |
| `wrapped_dek` length | — | `1`–`8192` bytes | `F2` |

## Languages

| Language | In-SDK opt-in packaging (`W1`) | Stream entry point (`W1`) | Error integration (`E1`) |
|---|---|---|---|
| Rust | `s2-sdk` `crypto` feature (`s2_sdk::crypto`) | `S2Stream::with_client_encryption(config)` | `DecryptionError` / `KeyProviderError` variants on `s2_sdk` read/append error types |
| TypeScript | `@s2-dev/streamstore/crypto` subpath (WebCrypto + `@protobuf-ts/runtime`, zero new deps) | `stream.withClientEncryption(config)` | `DecryptionError` and `KeyProviderError` subclass `S2Error` |
| Go | `s2-sdk-go/crypto` subpackage (Go stdlib `crypto/*`, zero new deps) | `stream.WithClientEncryption(cfg)` | `*DecryptionError` and `*KeyProviderError` implement `S2Error` |
| Python | `s2-sdk[crypto]` optional extra (`s2_sdk.crypto`) | `stream.with_client_encryption(cfg)` | `DecryptionError` and `KeyProviderError` subclass `S2Error` |

In TypeScript, `DecryptedRecord` is a discriminated union keyed by `kind: "record" | "command" | "not_decrypted"`; on `"not_decrypted"`, `record` is absent so TypeScript narrowing prevents accessing plaintext fields without checking `kind`.

## Conformance

An implementation conforms to this revision when it satisfies every rule in chapters `F`, `S`, `K`, `W`, `R`, and `E`, and passes all cases in [`vectors/encryption.json`](vectors/encryption.json):

- Every testable rule has a test tagged with its rule ID (such as `// spec: crypto r1 F5`).
- All Revision 1 vector cases target `a256gcm-hkdf` and wire/validation behavior and are required for conformance.

## Revisions

- **1 (Draft).** Initial draft revision.
