# S2 SDK Specification

**Revision 1 (Draft).**

This specification defines the common target behavior of S2 SDKs, not the current state of any individual implementation. S2 maintains two tiers: **supported SDKs** (Python, TypeScript, Go, and Rust), which target full conformance, and an open, non-enumerated class of **experimental SDKs**, which may target a subset of this specification (see [Conformance](#conformance)).

Rules in this specification—and choices left to individual SDKs—are guided by four principles: correctness, elegance, idiom, and efficiency. Non-obvious rules are explained by rule ID in [rationale.md](rationale.md).

## Reading this specification

- Every rule is a requirement. Where an SDK has a choice, the rule explicitly uses *may*.
- Each chapter has a letter prefix and numbered rules referenced by ID, such as `A6b`. While this revision is a draft, rule IDs may still change; once Revision 1 is finalized, rule IDs are permanently stable across future revisions (rules are never renumbered, and removed IDs are never reused). Include the revision (for example, `r1 A6b`) when the exact wording matters.
- Names are canonical. Every SDK uses the specification's terminology in its own casing and naming convention (see [Languages](#errors) for error types), and may add unit suffixes where a duration is represented as a number (for example, where the language lacks a duration type, or for whole-second API fields represented as integer seconds). In this document, `name()` is a function or method, `Name` is a type, and any other `name` is an accessor, option, setting, value, or wire name.

| Chapter | Covers |
|---|---|
| C | Client |
| D | Data: records, numbers, and timestamps |
| E | Errors |
| T | Retries, timeouts, and canceling |
| A | Appending: `append()`, `AppendSession`, `Producer`, `Batcher`, `BatchAccumulator` |
| R | Reading: `read()`, `check_tail()`, `ReadSession` |
| M | Managing basins, streams, access tokens, and network policies |
| F | Forward compatibility |
| L | Logging |

[Terms](#terms) and [Error model](#error-model) introduce the core concepts before the chapters. [Settings and constants](#settings-and-constants), [Server guarantees](#server-guarantees), [Languages](#languages), [Conformance](#conformance), and [Revisions](#revisions) follow them.

## Terms

- **Unary call, session.** A unary call is a single request and response. A session is a long-running append or read stream on a single S2 stream, which the SDK maintains across attempts.
- **Connection.** A TCP connection (with TLS for HTTPS) over which requests travel. The client owns connections and pools them across requests (C12, C13).
- **Attempt.** One try at an operation: a single request and its response. A session has at most one attempt at a time; on an append session, it sends pending batches including any sent on earlier attempts.
- **Sent.** An append batch or unary request is considered **sent** in an attempt once any of its bytes may have left the SDK during that attempt (fixed atomically when the attempt ends, T10).
- **Pending, lingering, in flight, idle (append session).** An accepted batch or record is **pending** until it has an outcome (including records **lingering** in a `Producer`'s partial batch); a pending batch is **in flight** while sent in the current attempt. An `AppendSession` (or a `Producer`'s owned `AppendSession`) is **idle** when it has no pending batch.
- **May have been appended.** A batch **may have been appended** if it was sent during an attempt that ended with an indefinite error (including an attempt ended by an abort).
- **Ack.** The server's confirmation that an appended batch of records is durable.
- **Ticket.** The handle returned by `submit()` once a record or batch is accepted. Awaiting a ticket resolves to that record's or batch's outcome (A6).
- **Position.** A sequence number and a timestamp.
- **Definite.** An error is **definite** exactly when it is one of the following, guaranteeing that the failed attempt had no side effect—no records were appended and no caller-requested mutation took effect (evaluated against batches pending when the error arrived on an append session; idempotent stream auto-creation is not a data mutation). For a definite error, `has_no_side_effects` (E4) is true:
  - any error from an operation without side effects (such as a read, `Batcher`, or synchronous batching, A5c) or from `submit()`, which atomically accepts nothing on failure (A4c);
  - any `412` response, whether typed or plain (E4e);
  - any server error whose code is listed with no side effects in [`error-codes.json`](../s2/v1/error-codes.json) (E4a);
  - `ValidationError`, `ClientClosedError`, `ConnectError`, and any `ConnectionLostError` that occurs before the request was sent (or, on an append session, while no batch was in flight) or that the server reports as unprocessed (when the transport exposes that guarantee: `REFUSED_STREAM`, or an HTTP/2 stream above a `GOAWAY` `last_stream_id`);
  - `SessionClosedError` (E6).

  Every other error is **indefinite**: it may have had a side effect. Indefinite errors include unrecognized error codes, timeouts, failed SDK checks, and every `AbortedError` on an operation with side effects other than `submit()`.
- **Final error.** The error that ends an operation or session: the last attempt's error, which was not retried.
- **Closing, closed.** A session closes once, for one of the reasons listed in A8 or R9. An append session is **closing** from the moment `close()` is called until it finishes closing. A closing or closed session accepts no new work; work already accepted finishes according to A8 or R9, and a closed session opens no new request.
- **Failure.** The error a session reports as the reason it closed: its final error (wrapped per A8) or `AbortedError`. A cleanly closed session has no failure.
- **Tail.** The end-of-stream position reported by the server: the sequence number the next record will receive, and the timestamp of the last record. The server reports the tail alongside records near the end of the stream, and on its own as a **heartbeat** (an empty `ReadBatch` on `s2s`, or a `ping` event on SSE).
- **Received, fetched, delivered.** On an append session, a server message or response ending is **received** when the session observes it before ending the attempt (T10). On a read session, a server message or response ending is **received** when iteration decodes or observes it (R6b); a record is **fetched** once its batch is received, and **delivered** once iteration hands it to the caller. Records fetched in the current batch but not yet handed to the caller are buffered, not yet delivered.

## Error model

This section summarizes how the SDK handles errors across attempts, unary calls, and sessions. It is informative and adds no rules; each step cites its governing rule.

An operation makes one or more attempts. A failed attempt produces an error that is definite if it certainly had no side effects, and indefinite otherwise (Terms). The SDK retries an attempt only when its error is retryable, repeating it is safe, and retry budget remains (T1). The error the operation stops on is its final error. A planned handover from an attempt that made progress is not a retry and consumes no budget (T6).

A unary call returns its result or fails with its final error. Because a definite final error guarantees no side effects only for the last attempt, an append whose batch may have been appended in an earlier attempt fails instead with `IndefiniteAppendError` wrapping that final error (E5).

Sessions retry in the same way across attempts. An append session assigns every batch a single outcome—an ack or an error—which all records in the batch share (A6). Both append and read sessions close once and report a failure if they ended on an error (A8, R9).

Every error surfaced to the caller exposes two predicates indicating what is safe to do next: `has_no_side_effects` is true when the failed attempt—and, for appends (E5), the whole append—certainly had no side effects, and `is_retryable` is true when retrying may succeed (E4).

## C. Client

1. **Construction.** A client is constructed from an access token and optional settings, and never reads environment variables implicitly. Requests authenticate with `Authorization: Bearer <token>`. An empty token, or one containing characters invalid in an HTTP header value (such as newlines or NUL bytes), fails with `ValidationError` when the client is constructed. `from_env()` constructs a client from `S2_ACCESS_TOKEN`, `S2_ACCOUNT_ENDPOINT`, and `S2_BASIN_ENDPOINT`, treating empty endpoint variables as unset and failing with `ValidationError` if `S2_ACCESS_TOKEN` is unset or empty, or if only one of the endpoint variables is set.
2. **Settings.** Every setting has the name, default, and valid range listed in [Settings and constants](#settings-and-constants). A setting outside its valid range (D5) or violating a cross-field constraint (such as `min_base_delay ≤ max_base_delay` or `Producer`'s `max_unacked_bytes ≥ 2 × max_batch_bytes`) fails with `ValidationError` when the client, stream handle (C4), derived handle (C13, C14), session, `Producer`, `Batcher`, `BatchAccumulator`, or synchronous batch splitting (A5c) is constructed or opened, never deferred to a later call; a per-call setting (`retry_policy` on `read()`) fails when the call is made, before any request is sent. An SDK may also validate individual settings earlier, when configured.
3. **Endpoints.** The `endpoints` setting pairs an account endpoint and a basin endpoint, which must be provided together. Each endpoint consists of a host, optionally preceded by `http://` or `https://` and optionally followed by a port (`1`–`65535`) and a trailing `/`. Without a scheme, the default is `https`, and both endpoints must use the same scheme. The host must be a DNS name or an IP address (with IPv6 addresses enclosed in brackets). A basin endpoint's host may begin with `{basin}.`, which the SDK replaces with the basin name; when it does, the host must be a DNS name. A basin endpoint without `{basin}.` serves all basins, so the SDK sends the basin name in the `s2-basin` header (and only then). An SDK may also offer a single-endpoint helper that sets both to one direct endpoint (without `{basin}.`). Any other form—such as providing only an account or only a basin endpoint, or including a path, query, fragment, or user info—fails with `ValidationError` when the client is constructed.
4. **Encryption key and stream config.** Both `encryption_key` and `stream_config` (for create-on-first-use) are configured on the stream handle. `encryption_key` is sent in `s2-encryption-key` on every append and read (unary and session requests, not `check_tail()`); it represents non-empty raw bytes and may be supplied as bytes or as standard base64 text (ignoring surrounding whitespace). An empty key or non-base64 text fails with `ValidationError` when the key is constructed; key length validation is otherwise left to the server, since the required length depends on the stream's cipher. `stream_config` is sent as compact JSON in `s2-stream-config` (omitted when unset) on every append and read (unary and session requests) and on `check_tail()`; an invalid one (D5, F2) fails with `ValidationError` when the stream handle is constructed or configured (C2).
5. **Transports.** An SDK may support multiple transports and choose between them automatically. Every rule in this specification holds on every transport—except where [TypeScript over `fetch`](#typescript-over-fetch) scopes a rule to what the runtime exposes—and transports may differ only in performance and in `Producer` batch boundaries under A5d.
6. **Compression.** `compression` is `none`, `gzip`, or `zstd`. Every unary call and session advertises only the configured encoding in `Accept-Encoding`: `identity` for `none`, `gzip` for `gzip`, and `zstd` for `zstd`. With `none`, requests are sent uncompressed. With `gzip` or `zstd`, the SDK compresses every unary request body and session frame payload of at least 1 KiB with that algorithm and leaves smaller payloads uncompressed (omitting `Content-Encoding` on unary requests and using `none` on session frames). A unary request body may also stay uncompressed (omitting `Content-Encoding`) when compression does not reduce its size, and a session frame falls back to uncompressed (`none`) if compression would exceed the wire frame limit in [`s2s.md`](../s2/v1/s2s.md) (and may also fall back if it does not reduce the payload size). On responses and session frames (including error responses), the SDK accepts only `identity` (uncompressed) and the configured encoding; any other encoding fails with `ProtocolError` on `2xx` responses and session frames (T9) and falls back to a plain `ServerError` on non-`2xx` responses (E2). An SDK may allow compiling out `gzip` or `zstd` support at build time; selecting a disabled algorithm is either rejected at compile time or fails with `ValidationError` at client construction (C2). A session frame whose wire length or decompressed size exceeds the limits in [`s2s.md`](../s2/v1/s2s.md) fails with `ProtocolError`.
7. **User agent.** Requests send a `User-Agent` that starts with `s2-sdk-<language>/<version>`, where `<language>` is `python`, `typescript`, `go`, or `rust` for supported SDKs, or the SDK's lowercase ASCII language slug matching `[a-z][a-z0-9]*(-[a-z0-9]+)*` for experimental SDKs. The SDK may follow it with a single space and one parenthesized comment ([RFC 9110 §10.1.5](https://www.rfc-editor.org/rfc/rfc9110#section-10.1.5)) naming the language runtime or compiler and its version, such as `(go1.26.0)`, `(node/22.11.0)`, or `(cpython/3.13.1)`. By default, the header contains only printable ASCII and never identifies the host, user, or caller's application.

   A client accepts an optional caller-supplied `user_agent_suffix` setting (unset by default), which may also be overridden on derived handles (C13; see [Languages](#response-observer-and-client-options)). It is validated synchronously at client construction or handle derivation (C2, C10): the suffix must be non-empty printable ASCII (`0x21`–`0x7E`, plus internal spaces `0x20`), with no leading or trailing whitespace and no control characters (`CR`, `LF`, `HTAB`, `NUL`, `DEL`, etc.); any invalid value fails with `ValidationError` (in Go, where `""` is the zero value of `string`, an empty `UserAgentSuffix` field means unset/inherit rather than invalid). When configured on runtimes that allow setting `User-Agent` (ignored where browsers forbid setting `User-Agent`), the SDK appends a single space followed by the suffix after the SDK product token and any runtime comment (for example, `s2-sdk-typescript/0.37.1 s2-mcp/0.1.0 (claude-code/2.0)`). Derived handles inherit `user_agent_suffix` when left unset (C13); setting a new suffix on a derived handle replaces the inherited suffix rather than chaining, and explicitly clearing it suppresses inheritance back to the default SDK `User-Agent`. The effective `User-Agent` is snapshotted per C10 across retries and reconnects and remains fixed for the lifetime of a session.
8. **Redirects.** The SDK never follows HTTP redirects. A `3xx` response fails with a `ServerError` carrying its HTTP status (E2).
9. **Names.** Any basin name that violates `BasinNameStr` in [`openapi.json`](../s2/v1/openapi.json) fails with `ValidationError` wherever the SDK accepts a basin name. Other resource names are not required to be validated by the SDK, though an SDK may expose typed wrappers that validate against the documented grammar in [`openapi.json`](../s2/v1/openapi.json) (failing with `ProtocolError` if a response violates that grammar, as in D4). Every name interpolated into a URL path is percent-encoded.
10. **Inputs.** The SDK snapshots caller inputs when passed—so validation, capacity reservation, and sending observe the same immutable snapshot—and never mutates them: settings when the client is constructed, options and configs when a call is made or a handle, session, `Batcher`, `BatchAccumulator`, or batch splitting is constructed or opened, and records or batches when passed to `append()`, `submit()`, pushed to a `BatchAccumulator`, or read by a `Batcher` or batch splitting. Subsequent mutations by the caller have no effect, including while waiting for capacity or across retries and reconnected requests (see [Languages](#numbers-and-byte-inputs)).
11. **Concurrency.** Clients, basin handles, stream handles, and append sessions (`AppendSession` and `Producer`) are safe to use concurrently across tasks or threads. `ReadSession` (R6c), `Batcher` (A5b), and `BatchAccumulator` (A5c) are single-consumer, except for closing or aborting a `ReadSession` from outside its consumer loop (R9b, R9d).
12. **Closing.** The client owns its connections; basin and stream handles merely reference the client. Every client provides `close()`. Calling `close()` aborts all open and closing sessions opened from the client (A8c, R9d) and fails all in-flight unary calls with `AbortedError`, since they may already have taken effect. It evicts and closes pooled connections and cancels in-progress connects so none are reused or retained afterward, returning without waiting on network, DNS, or I/O in progress on other tasks or threads. Repeated calls to `close()` are idempotent and return the same result. After `close()`, any operation or session open on the client or its handles fails immediately with `ClientClosedError` (or `ValidationError` if input or option validation fails first). Lazy `list_all_*` iterators fail on their next page fetch (M7), handle accessors merely bind references, and calls on sessions aborted by `close()` follow A4c and R9. Dropping a client without calling `close()` keeps it alive while any session opened from it remains open.
13. **Connection pooling.** Each client owns its HTTP/2 connection pool(s) (C12), pooling connections per origin (scheme, host, and port) and reusing live connections across requests. An SDK may share one pool across unary calls and sessions, or keep separate pools for them; every SDK-managed HTTP/2 pool obeys the rules below. Derived handles—whether from access token overrides (C14) or optional per-handle setting overrides such as retry configuration (T11), `user_agent_suffix` (C7), `on_response` (T12), or timing callbacks (A10, R11)—share the parent client's connection pool(s) and `close()` lifecycle (C12). Settings left unset by an override are inherited from the parent handle, not reset to their defaults, while explicitly clearing an optional override (such as `user_agent_suffix`, `on_response`, `on_append`, or `on_read`) suppresses inheritance. Retiring a connection (T6) or closing a dead connection removes only that connection from its pool, leaving healthy sibling connections to the same origin in use. If a reused pooled connection is dead or unusable when acquired or checked for readiness before sending, the pool evicts it and tries another pooled connection or dials a fresh one transparently within the same attempt (without consuming retry budget or incrementing `s2-attempt`, T1, T4). A concurrent disconnect detected after readiness while opening the stream before sending still evicts the connection, and may either transparently recover within the same attempt or fail the attempt with a definite `ConnectionLostError` (E3, T9).
    - **a. Concurrent stream limit.** Each pooled HTTP/2 connection carries up to 50 concurrent requests by default (an SDK may expose a transport setting up to `SETTINGS_MAX_CONCURRENT_STREAMS`, 100 on S2), clamped to the server's observed `SETTINGS_MAX_CONCURRENT_STREAMS` when lower and exposed by the transport (an SDK may assume a peer allows at least 1 concurrent stream, and may wait for initial peer `SETTINGS` before reusing a new connection). New requests reuse connections with spare capacity before opening another. When every existing connection to an origin is at capacity or retiring (T6), a request opens a new connection rather than waiting on an active stream.
    - **b. Keep-alive.** While an established pooled HTTP/2 connection has active requests, the SDK sends an HTTP/2 `PING` after at most 20 s without inbound connection activity (measured from connection establishment or the last received frame or bytes from the peer). If no `PING` acknowledgment arrives within 10 s, the SDK closes the connection and removes it from the pool, handling active requests as a broken connection (T9).
    - **c. Idle reaping.** A pooled connection with no active requests is closed and removed from the pool once it has been idle for 90 s. Retired connections still close as soon as their active requests finish (T6), without waiting for the idle timeout.
    - **d. Flow-control isolation.** Paused or slow read sessions exerting backpressure (R6b) must not exhaust connection-level receive flow control and stall other concurrent requests or sessions sharing the connection—for example, by sizing the connection receive window to at least the connection's concurrent stream limit multiplied by its per-stream receive window, or by isolating each read session onto its own connection.
14. **Access token overrides.** Every SDK supports deriving a new handle with a different access token from an existing client, basin, or stream handle via `with_access_token()` (an SDK may also accept `access_token` when obtaining a basin or stream handle). The overridden token is validated when the handle is derived under C1 (failing immediately with `ValidationError`, C2), snapshotted (C10), and treated as a secret (L3). Derived handles share the parent client's connection pool(s) (C13) and `close()` lifecycle (C12): calling `close()` on a derived client closes the shared client and pool. After `close()`, operations and session opens on any derived handle fail with `ClientClosedError`; deriving from a closed handle may either bind to the closed lifecycle or fail with `ClientClosedError` (or `ValidationError` if token validation fails first, C12). All other settings on the parent handle—including endpoints, timeouts, retry configuration, compression, `user_agent_suffix` (C7), observers (T11, T12, A10, R11), `max_response_bytes` (C15), and (on stream handles) `encryption_key` and `stream_config` (C4)—are inherited. Subsequent operations and sessions opened from the derived handle—or from child handles derived from it—authenticate with `Authorization: Bearer <token>` using the overridden token, while parent and sibling handles, in-flight calls, and already-opened sessions keep their own tokens.
15. **Unary response size limit (optional).** An SDK may expose an optional client-level `max_response_bytes` setting (default `8 MiB`, valid range integer `1` to `8 MiB`, validated eagerly at client construction per C2 and D5 and inherited by derived handles per C13; see [Languages](#response-observer-and-client-options)) that caps buffered unary response bodies before decoding, enforced on both buffered wire bytes and decompressed bytes where observable. When a `2xx` buffered unary response exceeds `max_response_bytes`, the attempt fails with `ProtocolError` (E3, T9). An SDK may apply a lower fixed limit to non-`2xx` error bodies; the effective error-body limit is the smaller of that fixed limit and `max_response_bytes`. When a non-`2xx` buffered response body exceeds the effective error-body limit, the SDK falls back to a plain `ServerError` preserving its HTTP `status` and `request_id` (E2) rather than dropping the status or failing with `ProtocolError`. This limit applies to buffered unary responses (and non-`2xx` error bodies, including non-`2xx` session-opening responses) and never caps cumulative bytes across long-lived `200` streaming sessions (`ReadSession` or `AppendSession`, whose per-frame limits are governed by C6 and [`s2s.md`](../s2/v1/s2s.md)).

## D. Data

1. **Records.** An `AppendRecord` consists of a body, headers, and an optional timestamp; the server determines the stored timestamp according to the stream's timestamping config. A `SequencedRecord` returned by reads consists of a body, headers, `seq_num`, and `timestamp`. A body is bytes, and headers are an ordered list of `(name, value)` byte pairs. SDKs may provide string convenience APIs on top. Transports that carry records over JSON use `s2-format: base64` whenever needed to preserve arbitrary byte sequences losslessly.
2. **Command records.** `fence(token, [timestamp])` and `trim(seq_num, [timestamp])` construct command records, and `is_command_record()` (or `record.is_command()` on method-based record types) identifies command records returned by reads. All three are public. `fence()` sets a single header `("", "fence")` and a body containing the UTF-8 bytes of `token` (an empty string clears the fencing token). `trim()` sets a single header `("", "trim")` and an 8-byte big-endian unsigned integer body encoding `seq_num`. Both accept an optional `timestamp` (validated per D5). The command-record predicate returns true if and only if a record has exactly one header and that header's name is empty (`b""`). Reads return command records like any other record.
3. **Metered bytes and batch limits.** A record's metered size in bytes is `8 + 2 × len(headers) + sum(len(name) + len(value)) + len(body)`, and a batch's metered size is the sum of its records' metered sizes. `metered_bytes()` is public for both records and append batches, and every record or batch size limit (A2, A4, A5, R2) is measured in metered bytes. Every SDK also exposes public constants (named in each language's idiom) for the fixed record, batch, and fencing-token limits marked D3 in [Settings and constants](#settings-and-constants) (where record and batch maximum metered bytes share the single `1 MiB` ceiling).
4. **Numbers and timestamps.** Sequence numbers are integers. Record timestamps—and therefore position timestamps—are integer milliseconds (by convention since the Unix epoch) and are never accepted or exposed as a date type. Wall-clock timestamps in the API use the language's native date type: both RFC 3339 date-times (such as `created_at` and `expires_at`) and metrics timestamps (`start`, `end`, and datapoint or record timestamps, which the API represents as Unix epoch seconds). Languages with union types (Python, TypeScript) may also accept integer Unix epoch seconds as input for metrics `start` and `end`. For all wall-clock date inputs, invalid dates (such as `Invalid Date`), timezone-naive Python `datetime` values, and RFC 3339 inputs outside years `0000`–`9999`—or outside the language's native date type's representable range if narrower (such as Python's `datetime.MINYEAR == 1` or Rust's `jiff::Timestamp::MAX`)—fail with `ValidationError`. For metrics timestamp inputs, date inputs have sub-second components floored to whole Unix seconds, and any date or integer value outside `0` to `2³² − 1` fails with `ValidationError`. The SDK must preserve every number returned by the server exactly. If a numeric value is outside its API integer range (D5) or what the language's type can represent accurately (see [Languages](#numbers-and-byte-inputs)), or a wall-clock timestamp exceeds what the language's date type can represent accurately, the response or session message fails with `ProtocolError`; for a `412` or `416` response whose value cannot be represented, the SDK falls back to a plain `ServerError` (E2).
5. **Numeric validation.** Caller-supplied numbers and durations are validated when accepted (C10). Any non-finite value (`NaN`, infinities), negative value, or value outside its valid range fails with `ValidationError`, as does any fractional value where an integer or whole number of seconds is required. Sequence numbers, timestamps, counts, and byte limits are integers from `0` to `2⁶⁴ − 1`, or to the maximum exact integer of the language's type if lower (see [Languages](#numbers-and-byte-inputs); see R2 for read `count` and `bytes` bounds). Durations that the API counts in whole seconds must be whole numbers of seconds within their API range: `0` to `2³² − 1` seconds for `wait`, and `0` to `2⁶⁴ − 1` seconds (or the language's maximum exact integer if lower) for retention age and delete-on-empty `min_age`. Client and batching durations (`connection_timeout`, `request_timeout`, `min_base_delay`, `max_base_delay`, `linger`) may be fractional where the language represents durations as floating-point seconds, subject to their valid ranges in [Settings and constants](#settings-and-constants). Apart from flooring sub-second precision on wall-clock date inputs for whole-second metrics parameters (D4), the SDK never rounds, truncates, wraps, or clamps a caller-supplied number.

## E. Errors

1. **Base type.** Every error raised by the SDK, including `ServerError`, implements or extends a single base type `S2Error` (see [Languages](#errors)), allowing callers to catch all SDK errors with one type.
2. **Server errors.** Every non-2xx HTTP response—including a session's terminal frame or SSE `error` event—fails with a `ServerError` carrying that status code, regardless of its body; a terminal frame or SSE `error` event carrying a status outside `300`–`599` fails with `ProtocolError`. When the body matches the API's error JSON object, the `ServerError` exposes `code` and `message` verbatim. Otherwise it has no code, and `message` is the body text—or the decimal HTTP status if the body is empty, not valid UTF-8, or unreadable (including when it exceeds `max_response_bytes`, C15). Status and code are the programmatic contract; `message` is for humans and must never be parsed. Every `ServerError`—including its dedicated types below and plain fallback `ServerError`s (for empty, non-UTF-8, truncated, unreadable, timed-out, unexpected-encoding, or oversized bodies; C6, C15, T7)—also exposes an optional `request_id` (see [Languages](#errors)), populated from the trimmed non-empty `x-request-id` response header when present on the attempt's HTTP response (and absent when the header is missing or whitespace-only). `request_id` is populated across both HTTP/1.1 (`fetch`) and HTTP/2 (`s2s`) / SSE error paths wherever response headers are available (including terminal frames and SSE `error` events on a `200` streaming response whose initial HTTP headers carried `x-request-id`), and is preserved whenever operation context is attached or an error is cloned (E7). Two response kinds have dedicated error types named for the condition rather than the HTTP status, used whenever the body contains the expected payload (otherwise a plain `ServerError` is returned). Each dedicated type is also a `ServerError` in each language's idiom (see [Languages](#errors)):
   - **a.** A `412` whose body contains `seq_num_mismatch` produces a `SeqNumMismatchError` exposing `assignable_seq_num` (the sequence number the stream will assign next); one whose body contains `fencing_token_mismatch` produces a `FencingTokenMismatchError` exposing `current_fencing_token` (the stream's current fencing token).
   - **b.** A `416` whose body contains `tail` produces a `ReadUnwrittenError` exposing `tail`.
3. **SDK errors.** Only `ServerError` carries an HTTP status, server error code, or `request_id`. SDK-originated errors are distinguished solely by type, chosen based on the operation that failed—never by inspecting error message text:

   | Error | When raised | Definite (on a call with side effects) | Retryable |
   |---|---|---|---|
   | `ValidationError` | Input fails validation (A2, A5, C1, C2, C3, C4, C6, C7, C9, C14, C15, D4, D5, F2, R2) | yes | no |
   | `ConnectError` | A connection cannot be established, or `connection_timeout` elapses (T7a) | yes | yes |
   | `ConnectionLostError` | A request or connection breaks, or a response ends prematurely (T9) | if the request was not sent (or no batch was in flight) or the server reports it unprocessed | yes |
   | `TimeoutError` | `request_timeout` elapses for a response or ack (T7b, T7c), or a read session's heartbeat timeout elapses (T7d) | no | yes |
   | `ProtocolError` | A response or session message cannot be decoded, is malformed (such as a terminal frame with an invalid status, E2), exceeds a response or frame size limit (C6, C15), or violates an SDK check | no | no |
   | `ClientClosedError` | A call is made on a closed client (C12) | yes | no |
   | `SessionClosedError` | The session closed or began closing before handling the call (E6) | yes | no |
   | `AbortedError` | A session is aborted (A8c, R9d), a call is canceled (T8), or a unary call is in flight when the client closes (C12) | no | no |
   | `IndefiniteAppendError` | A definite final error on an append whose batch may have been appended in an earlier attempt (E5) | no | same as its inner error |

   On read-only operations, `Batcher`, synchronous batching (A5c), and `submit()`, every error is definite (Terms).
4. **Classification.** Every error exposes two public predicates: `has_no_side_effects`, which is true when the error is definite (Terms), and `is_retryable`, which is true when the underlying cause may be transient so repeating the request might succeed (whether repeating is safe is governed by `has_no_side_effects` and T2).
   - **a.** For `ServerError`, both predicates come from [`error-codes.json`](../s2/v1/error-codes.json). Each SDK maintains a complete copy verified against that file through its `s2-specs` submodule.
   - **b.** A server error code applies only when it arrives with the HTTP status listed for it in `error-codes.json`. Otherwise the SDK still exposes `code` (E2), but treats the error as having no code for all SDK behavior.
   - **c.** A `ServerError` with no code or an unrecognized code is retryable based on status alone: `408`, `429`, `500`, `502`, `503`, and `504`.
   - **d.** For SDK errors, both predicates come from the table in E3.
   - **e.** Every `412` response is definite and non-retryable, regardless of its body, because the server validates append conditions before mutating the stream.
5. **Wrapping.** A definite final error guarantees no side effects only for the last attempt. If the batch may have been appended (Terms) in an earlier attempt, the append fails instead with `IndefiniteAppendError` (which is indefinite) wrapping that definite final error. This applies to unary `append()` and to every pending batch in an append session (A6a); `SessionClosedError` is never wrapped in `IndefiniteAppendError`.
   - **a.** Wrapper errors (`IndefiniteAppendError` and `SessionClosedError`) are distinct from their inner error: they do not copy its status, code, or `request_id` (callers inspect `root_cause()`, E5c), and they do not match as its type.
   - **b.** The inner error is exposed through a typed accessor: `final_attempt_error` on `IndefiniteAppendError`, and `failure` on `SessionClosedError`. In languages where type matching does not traverse error causes (Python, TypeScript, Rust), the inner error is also set as the wrapper's cause; in Go, where `errors.As` traverses `Unwrap`, it is not (see [Languages](#errors)).
   - **c.** `root_cause()` on `S2Error` (and, in Rust, on `AppendError`; see [Languages](#errors)) recursively unwraps `SessionClosedError` (via `failure`, when present) and `IndefiniteAppendError` (via `final_attempt_error`), returning the innermost error. It stops at a clean `SessionClosedError` (empty `failure`) or any non-wrapper error—including `AbortedError`, without traversing its cause. Side-effect and retry predicates (E4) remain properties of the outer error.
6. **`SessionClosedError`.** Indicates that a session closed or started closing without performing the requested operation, and never will: an append session will not append the record or batch, and a read session will not deliver another record. It is definite. Its message includes the session failure's message, if any. Its `failure` accessor returns the session's failure (A8, R9) if one existed when the error was produced (empty on a clean close or while closing cleanly); once returned to the caller, the error's `failure` never mutates.
7. **Messages.** Every error message identifies the operation that failed, the basin and stream names (when applicable), and—for attempt failures—the number of attempts made in the current retry budget (T3, T5a) if more than one.
8. **Unobserved errors.** Unawaited tickets and SDK background errors must not produce unhandled-rejection or unretrieved-exception warnings, and must not be logged above debug level.

## T. Retries, timeouts, and canceling

1. **Retry policy.** Aside from planned handovers (T6), an attempt is retried if and only if its error is retryable (E4), repeating it is safe (T2), and retry budget remains (T3, unless `unbounded` per T5b). Otherwise that error becomes the final error: a unary call fails with it, and a session closes (A8b, R9c). The final error is the last attempt's own error, wrapped only as required by E5; the SDK never replaces it with a "retries exhausted" error.
2. **Safety of retrying.**
   - **a.** Reads and state-setting operations (ensure, reconfigure, delete, revoke, `set_default_location()`) are always safe to repeat.
   - **b.** Creating a basin or stream sends a request token in `s2-request-token`, generated once per call and reused across all attempts, so it is always safe to repeat.
   - **c.** Appends are retried according to `append_retry_policy`: under `all`, always; under `no_side_effects`, only after a definite error or when the failed attempt had no batch in flight (or, for unary `append()`, before the request was sent).
   - **d.** Any other non-idempotent operation without a request token, such as issuing an access token or creating a network policy, is safe to repeat only after a definite error.
3. **Budget and backoff.** The retry budget is `max_attempts`, including the initial attempt. The delay before retry *n* (counting from 0) is `base + random(0, base)`, where `base = min(min_base_delay × 2ⁿ, max_base_delay)`. When a failed attempt's HTTP response includes a single `retry-after-ms` header whose value, after trimming leading and trailing ASCII spaces and tabs, is one or more ASCII digits, it raises the delay to at least `min(retry-after-ms, 60 s)`, not capped by `max_base_delay`, saturating at `60 s` regardless of digit count or the language's numeric range. Otherwise, including when the header is repeated, it is ignored.
4. **Attempt header.** Every request sends `s2-attempt`, set to one more than the number of retries consumed from the current budget (as counted by T3 and T5a): `1` on a first try, `2` on retry 0, and so on.
5. **Session budgets and read retry policy.**
   - **a. Restoring the budget.** Each ack on an append session, and each non-empty batch or heartbeat on a read session, resets the retry budget: the current attempt counts as attempt 1 again, and the next retry is retry 0 (T3). An attempt has **made progress** once it resets the budget at least once.
   - **b. Read retry policy.** Both unary `read()` and `ReadSession` accept `retry_policy`. Under `unbounded`, the read ignores `max_attempts` and retries every retryable error (T1) with T3's backoff.
6. **Connection retirement and handover.** When the server signals a planned disconnect, a session moves to a new request on a different connection without consuming retry budget or backing off, provided the previous request made progress (T5a). Otherwise the move counts as a retry (T1), so a sequence of requests that fail immediately backs off and, unless `unbounded` (T5b), gives up (T3). An idle append session does not open a new request until the next batch is ready (A3); a read session does not open a new request until iteration next pulls from the transport (R5, R6b). Upon receiving reconnect advice, `server_draining`, or `hot_server`, the SDK immediately retires that connection—assigning no new requests to it (for any session or call), letting requests already on it finish, and then closing it.
   - **a. Reconnect advice.** A read session ends the advised attempt immediately (T10) and opens a new request on a different connection on the next pull (T6). An append session stops starting new batches on the advised request—so no queued batch or batch submitted after settling the advice-carrying ack's tickets is sent on it—finishes any partially written frame, half-closes its request stream, and hands over once every in-flight batch is acknowledged, without waiting for a trailing end-of-stream ([`s2s.md`](../s2/v1/s2s.md)). If the advised attempt ends before handover, that ending is handled normally (T1, T6b, T9). A session acts on reconnect advice at most once per 60 s; during the cooldown, the connection is still retired for new requests (T6) while the current attempt continues.
   - **b. Draining.** On `server_draining`, a session moves to a new request as described in T6. An append session resends every batch the old request did not acknowledge.
   - **c. Unary calls and `hot_server`.** On a unary call, `server_draining`—and on both unary calls and sessions, `hot_server`—retires the connection as T6 describes, but is otherwise handled as an ordinary retryable error (consuming retry budget and backing off, unless dropped under T9).
7. **Timeouts.** Each timeout applies within a single attempt—not across the overall call—and fails that attempt: `connection_timeout` fails with `ConnectError`, and the others fail with `TimeoutError` (except when T7b expires while reading a received non-2xx response's body, which fails with a plain `ServerError` per E2). On T7b, T7c, or T7d, an SDK may also retire the attempt's pooled connection (T6), leaving sibling requests on it unaffected.
   - **a. Connection.** `connection_timeout` bounds establishing a connection, including TLS.
   - **b. Request.** `request_timeout` bounds how long the server takes to respond: on a unary call, from sending the request until the entire response is received; on a session, until a `200` response begins, or until the entire response is received if non-2xx. A unary read with `wait` has a timeout of `request_timeout + wait` and resends `wait` unchanged on each retry.
   - **c. Ack.** Once an append session's `200` response begins, a `request_timeout` timer times the oldest pending `AppendSession` batch: it starts when a batch becomes oldest (or when the `200` response begins, if one is already pending; A3), stops when none is pending, and fails the attempt if it expires before that batch is acknowledged. When `on_append` is configured (A10), an SDK may start or restart the successor batch's timer after the preceding batch's inline `on_append` callback returns.
   - **d. Heartbeat.** Once a read session's `200` response begins, a 20 s timer starts when iteration begins waiting on the transport (not while delivering buffered records or parked between pulls, R6b), stops when a message is received (an SDK may also restart it on forward response byte progress), and fails the attempt if it expires first. Once started, canceling a wait (T8) neither stops nor restarts the timer, and each pull consumes any already-buffered bytes, messages, or response ending before checking whether the deadline has expired.
8. **Canceling.** Canceling a unary call stops it immediately—including while waiting to retry—and does not retry it; a canceled `append()` may have taken effect. Canceling a wait on a session (in `submit()`, `flush()`, `close()`, awaiting a ticket, or reading the next record) cancels only that wait: no outcome changes, the session continues, and re-awaiting the same ticket, `close()`, or next record produces the same outcome (a canceled `submit()` accepts nothing per A4c, and a new `flush()` takes a new cut point per A7). Firing a session's abort trigger aborts the session instead (A8c, R9d). How cancellation is triggered and surfaced depends on the language (see [Languages](#canceling-a-call)).
9. **How a response ends.** A response ends cleanly when it finishes at a message boundary without a terminal frame (on `s2s`) or with a `[DONE]` event (on SSE). When an attempt's response ends, the SDK applies the first matching row:

   | Response ending | Append session | Read session | Unary call |
   |---|---|---|---|
   | Non-2xx status, or well-formed terminal frame or SSE `error` event with status `300`–`599` | `ServerError` (E2) | `ServerError` (E2) | `ServerError` (E2) |
   | Non-`200` `2xx` status | `ProtocolError` | `ProtocolError` | — |
   | Clean end | `ConnectionLostError` | with any stop option (`count`, `bytes`, `until`, or `wait`) set: continue with full `wait` if required by R10d, else finish (R9a); otherwise `ConnectionLostError` | — |
   | Truncated inside a message or body, SSE EOF without `[DONE]`, or connection breaks | `ConnectionLostError` | `ConnectionLostError` | `ConnectionLostError` |
   | Complete message or body failing to decode, unexpected encoding (C6), framing or frame-size violation (C6), invalid terminal or SSE `error` status (E2), or failed validation (A1, M6, M7, R3, R6) | `ProtocolError` | `ProtocolError` | `ProtocolError` (also C15 unary body size limit) |

   However, on an append session, any response ending in the table above other than `ProtocolError` on an attempt that made progress (T5a) with no batch in flight ends the attempt without error and without consuming retry budget (T10), retiring the connection on `server_draining`/`hot_server` (T6); timeouts (T7) are never dropped under this rule.

10. **Ending an attempt.** An attempt ends when its response ends or fails (T9), on handover (T6), on idle close (A3), when a read session's remaining `count` or `bytes` reaches `0` (R10c), or when its session observes a close or abort (A8, R9). Ending an attempt aborts or resets its underlying request unless both directions have already closed with all request bytes transmitted (half-closing alone is not enough), so the session never waits on a trailing end-of-stream or holds a pooled stream slot open (C13). Afterward, it sends no further bytes, ignores anything received, and stops all its timers and waits; whether the attempt sent each batch is fixed atomically with ending and error classification (so any batch whose bytes reached the transport before the session ends the attempt on abort counts as sent under A6a, never definite `SessionClosedError`). Events received before it ended take effect first, in order: acks settle their batches (A6), and fetched records are delivered unless discarded by close or abort (R9). Only the first error on an attempt takes effect; later errors are ignored.
11. **Retry callback.** An SDK may expose an optional synchronous `on_retry` callback on its retry configuration (inherited by derived handles when left unset, and replaced—not chained—when set on a derived handle, C13). When exposed and configured, whenever a failed attempt is about to back off and retry (T1)—and, when observed, the call has not been canceled, the client closed (C12), nor the session aborted (A8c, R9d) or, for a read session, closed (R9b); an append session that is closing (A8a) keeps retrying and notifying—the SDK invokes `on_retry` inline before waiting for the backoff delay, with no internal locks held so the callback may inspect session state or initiate close or abort without waiting for completion (callbacks should remain fast, non-blocking, and thread-safe, as concurrent calls or sessions sharing a configuration may invoke them concurrently). It passes a `RetryEvent` with:
    - `error`: the failed attempt's `S2Error` (E1, E4);
    - `attempt`: the 1-based attempt number that failed in the current retry budget (T4, E7; `1` if the attempt made progress per T5a);
    - `max_attempts`: the retry budget (`max_attempts`), or absent under `unbounded` (T5b);
    - `delay`: the computed backoff delay about to be waited (T3);
    - `operation`, and `basin` and `stream` when applicable (matching E7).

    `on_retry` is never invoked for final errors (when no retry will follow), planned handovers that consume no retry budget (T6, T6a, T6b after progress), dropped idle append endings (T9), transparent pooled-connection replacement (C13), or `wait` continuations (R10d); T6c errors and handovers without prior progress count as retries (T6) and do invoke `on_retry`. Any return value is ignored (in TypeScript, attaching a no-op rejection handler to any returned thenable per E8; in Python, rejecting coroutine functions with `ValidationError` per C2 or closing a returned coroutine and logging at debug level). If the callback throws an exception or panics, the SDK catches and ignores it (logging at debug level per L2) so a failing observer never aborts retries or crashes a session.
12. **Response callback (optional).** An SDK may expose an optional synchronous `on_response` callback on client and handle configuration (inherited by derived handles when left unset, replaced—not chained—when set on a derived handle, and suppressed when explicitly cleared, C13; snapshotted per C10; see [Languages](#response-observer-and-client-options)). When exposed and configured, `on_response` fires inline **once per actual HTTP response** when response status and headers arrive (before reading or decoding the response body), across unary calls (including retries and each `list_all_*` page fetch, M7), session-opening responses (including retries, planned handovers per T6, and `wait` continuations per R10d), and both `2xx` and non-`2xx` responses. It is never synthesized per session frame, ack, batch, heartbeat, terminal frame, or SSE event, and never fires for local errors or pre-response transport failures where no HTTP response headers arrived (such as `ValidationError`, `ClientClosedError`, `SessionClosedError`, `ConnectError`, or pre-response `ConnectionLostError`, `TimeoutError`, or `AbortedError`). It is invoked with no internal locks held so the callback may inspect session state or initiate close or abort without waiting for completion (callbacks should remain fast, non-blocking, and thread-safe, as concurrent calls or sessions sharing a configuration may invoke them concurrently). It passes a `ResponseEvent` with:
    - `operation`, and optional `basin` and `stream` when applicable (matching E7 and T11);
    - `attempt`: the 1-based attempt number sent on the request in the current retry budget (matching T4, E7, and T11);
    - `status`: the HTTP status code (integer);
    - `request_id`: optional trimmed non-empty `x-request-id` response header when present (matching E2; absent when missing or whitespace-only).

    A `ResponseEvent` never exposes raw response bodies, credentials (L3), other raw headers, or mutable request or response objects. Return-value ignoring and catching/ignoring callback exceptions or panics follow T11 identically.

**Example.** An append session using the default `max_attempts` of 3, showing the `s2-attempt` header sent on each request:

| Event | `s2-attempt` |
|---|---|
| A batch is submitted; the session opens its first request | 1 |
| The batch is acked; the budget resets, and this request counts as attempt 1 | — |
| Another batch is submitted and sent | — |
| Connection is lost; the session opens a new request after retry 0's delay | 2 |
| That request breaks before any ack; the session opens a new request after retry 1's delay | 3 |
| An ack arrives; the budget resets, and this request counts as attempt 1 | — |
| Server advises a reconnect while another batch is pending; the handover opens a new request without using budget | 1 |
| That request ends immediately with `server_draining` before any ack; the move counts as retry 0 | 2 |
| That request breaks before any ack; retry 1 | 3 |
| That request breaks before any ack; all 3 attempts have failed, so the session fails with `ConnectionLostError` | — |

## A. Appending

This chapter covers unary `append()`, `AppendSession` (batch-oriented), `Producer` (record-oriented, owning an `AppendSession`, A3b), `Batcher`, and synchronous batching (`BatchAccumulator` and sync batch splitting, A5c). Rules A3 through A9 apply to both `AppendSession` and `Producer` (referred to as sessions), except where a rule names one specifically.

1. **Unary append and ack validation.** `append()` sends one batch and returns its `AppendAck`, retrying per `append_retry_policy` (T2c). On a session, each `AppendAck` is validated against, and settles, the oldest in-flight batch. Every unary or session ack must satisfy:
   - all three positions (`start`, `end`, `tail`) are present and all six numeric fields are representable (D4, D5);
   - `end.seq_num == start.seq_num + len(records)` in exact arithmetic, `start.seq_num == match_seq_num` when set, `start.timestamp ≤ end.timestamp` (equal when `len(records) == 1`), `tail.seq_num ≥ end.seq_num`, and `tail.timestamp ≥ end.timestamp` (equal when `tail.seq_num == end.seq_num`);
   - on unary `append()` over transports that write request bodies incrementally, an SDK may also require at least part of the request body to have been handed to the transport before accepting an ack;
   - on a session: a batch is in flight (transports that write frames incrementally may also require its complete frame to have been handed to the transport), and (after a prior ack, including across attempts) `start.seq_num ≥ previous end.seq_num`, `start.timestamp ≥ previous end.timestamp`, `tail.seq_num ≥ previous tail.seq_num`, and `tail.timestamp ≥ previous tail.timestamp`.

   Any invalid ack is rejected atomically—leaving `acked_*` and `last_ack` unchanged (A9)—and fails the call or session with `ProtocolError`.
2. **Validation.** `append()`, `submit()`, `Batcher`, and synchronous batching (A5c) validate inputs before waiting for capacity or sending. Invalid input on an open client or session fails with `ValidationError`, accepts nothing, and leaves an open session or `BatchAccumulator` untouched (when a session is already closing or closed, an SDK may fail with `ValidationError`, `ClientClosedError`, or `SessionClosedError`). An input is invalid if it contains:
   - **a.** a record exceeding 1 MiB, or exceeding `max_batch_bytes` on a `Producer`, `Batcher`, or synchronous batching (A5c);
   - **b.** an empty batch, a batch with more than 1000 records, or a batch exceeding 1 MiB;
   - **c.** a fencing token exceeding 36 bytes (on a batch, in `fence()`, or in `Producer`, `Batcher`, or synchronous batching options, A5c);
   - **d.** a record timestamp or a batch, `Producer`, `Batcher`, or synchronous batching `match_seq_num` violating D5;
   - **e.** a batch whose `end` (`match_seq_num + len(records)`) exceeds the maximum representable integer (D5).
3. **Opening, execution, and idle lifetime.** Opening a session validates its options (C2, A2c, A2d) and starts no request or background task; the first request opens when a batch is ready to send. Sessions run independently of caller waits: sending batches, processing acks, running T7c timers, performing handovers (T6a), and retrying without any caller awaiting a ticket, `flush()`, or `close()`. On session transports (`s2s`), an attempt pipelines accepted batches in acceptance order without waiting for earlier acks (bounded by A4a capacity); on non-session transports, see A6b. An append session's request closes once the session has been idle for 90 s (T10, C13c), and the next batch reopens lazily; session timers (A3, A5, T7c) may measure from when the session observes each transition rather than when the caller made the call. Any attempt error not dropped under T9—including on the first attempt—is handled under T1 and surfaces through tickets, `flush()`, and `close()`.
   - **a.** `AppendSession` options: `max_unacked_bytes`.
   - **b.** `Producer` options: `linger`, `max_batch_records`, `max_batch_bytes`, optional `fencing_token`, optional starting `match_seq_num`, and `max_unacked_bytes`. The `Producer` opens and owns its `AppendSession`, closing or aborting it together and observing its terminal failure immediately (A8b).
4. **Acceptance.** `submit()` waits for capacity, accepts the record or batch, and returns a ticket. Rust also exposes split acceptance (see [Languages](#accepting-a-record-or-batch)), where rules about `submit()` apply to the pair.
   - **a.** Capacity is bounded by `max_unacked_bytes` (including lingering `Producer` records) and granted FIFO. Canceling a waiter (T8), failing an A5 sequence-number overflow at acceptance, or releasing capacity immediately re-evaluates subsequent waiters.
   - **b.** Records and batches are ordered by acceptance.
   - **c.** `submit()` is atomic and never partially accepts; a canceled `submit()` accepts nothing. Any `submit()` waiting when the session enters `closing` or `closed`—or called afterward—fails immediately with `SessionClosedError`. `flush()` and `close()` never fail with `SessionClosedError`.
5. **Batching.** `Producer`, `Batcher`, and synchronous batching (A5c) group records into batches within `max_batch_records` and `max_batch_bytes`, stamping `fencing_token` (when set) on every batch and chaining `match_seq_num` (when set) by each batch's record count. When chaining `match_seq_num`, if adding a record to its batch would make `end` (`match_seq_num + len(records)`)—equivalently, the chained `match_seq_num` after that record—exceed the maximum representable integer (D5), it fails with `ValidationError`: on `Producer`, at acceptance (accepting nothing, leaving an open producer and any lingering batch untouched); on `BatchAccumulator`, when pushed after A2 validation and remaining-capacity checks (A5c); on `Batcher` and synchronous batch splitting, terminating per A5b/A5c after emitting any preceding partial batch the record could not fit in.

   A partial batch completes when `linger` elapses after its first record arrives (for `Producer` and `Batcher`; see A5d when `Producer` dispatch is blocked), or as soon as either no further record could fit (it reaches `max_batch_records` or has fewer than 8 bytes remaining in `max_batch_bytes` per D3) or the next arriving record cannot fit.
   - **a. `Producer`.** A record arrives when accepted (A4), and each completed batch is submitted to the owned `AppendSession` immediately.
   - **b. `Batcher`.** Single-consumer stream transform (C11; see [Languages](#batching)) using `Producer`'s batching options (all A3b options except `max_unacked_bytes`). While a completed batch awaits consumption, the `Batcher` starts no further input reads and does not fire `linger` to enqueue another batch. An overflow record's `linger` starts once the emitted batch is consumed.

     A pending receive is *withdrawable* if the input contract lets the batcher cancel it so it cannot claim records offered after withdrawal completes. An input is *resumable after withdrawal* if its receives are withdrawable and the batcher can then continue reading the same input without losing records.

     After yielding a batch, a batcher that pulls its input starts no new receive until the consumer requests the next batch. If the input is resumable after withdrawal, the batcher must leave records first offered during this pause unclaimed. Otherwise, at most one receive already in progress when `linger` expired may take a record during the pause. If it does, the batcher retains that record as the first input for the next batch when iteration resumes.

     Clean input end emits any partial batch immediately. Input error, A2 or A5 validation error, or consumer stop terminates immediately and drops any partial batch. On stop the batcher may also discard a held overflow record or a record already taken by the pending receive. It never drops records otherwise.

     Once consumer stop completes, the batcher starts no further input reads, and no withdrawable receive it owns may claim a later offer. This applies even if withdrawal ends the input iterator. If the batcher exposes a writable side, it rejects writes started after stop completes.

   - **c. Synchronous batching.** Timer-free, single-consumer (C11; see [Languages](#batching)) batching configured with `max_batch_records`, `max_batch_bytes`, optional `fencing_token`, and optional starting `match_seq_num` (validated eagerly per C2, A2c, A2d). Operation names follow each language's idiom.
     - **`BatchAccumulator`.** Imperative, reusable batch builder. Pushing a record runs three steps in order, leaving any buffered batch untouched on error or full: (1) validate the record per A2 (including `max_batch_bytes`, A2a, A2c, and A2d); (2) if the buffered batch is non-empty and the record cannot fit, signal full (not an error) without consuming the record so the caller can take the buffered batch and retry pushing the record; (3) if adding the record would overflow `match_seq_num` (A5), fail with `ValidationError`, else add it. Taking the buffered batch returns the batch (or empty/none when empty), stamps `fencing_token` and `match_seq_num` (advancing `match_seq_num` by the taken batch's record count), and resets the accumulator for reuse. It also exposes non-mutating inspection of the buffered batch (buffered record count, `metered_bytes`, and whether no further record could fit per A5) and clearing buffered records without advancing `match_seq_num`.
     - **Synchronous batch splitting.** Lazily groups a synchronous iterable, slice, or iterator of records into batches following A5 without `linger`, validating options before consuming any input (C2), emitting each batch as soon as it is full or before an overflowing valid record, emitting any partial batch on clean input end, and dropping any partial batch and terminating immediately on an A2/A5 validation error (or input error, where supported).
   - **d. Blocked dispatch (`Producer`).** On a transport that cannot begin sending a new batch while earlier batches await acknowledgment (A6b), a partial batch whose `linger` (including `0`) has elapsed keeps lingering while dispatch is blocked, including across retries and backoff. It completes as soon as the transport could begin sending it; with at most one batch in flight (A6b), that is when the owned `AppendSession` becomes idle (no earlier queued or in-flight batch), rechecking immediately upon acknowledgment even if no further record arrives. `linger` does not restart. All other completion conditions (A5, A7, A8a) still apply immediately.
6. **Outcomes.** Each batch has one atomic outcome shared by its records: `AppendAck` on `AppendSession`, or `RecordAck` (the record's own `seq_num` and its batch's `AppendAck` as `batch`) on `Producer`. A `Producer` never overrides an outcome reported by its `AppendSession`. Settled outcomes never change; repeated awaits return the same outcome.
   - **a.** With `E` as the final attempt's error (or `AbortedError` on abort), each batch receives the first matching row:

     | Batch state | Outcome |
     |---|---|
     | Acked | the ack |
     | May have been appended (Terms) | `IndefiniteAppendError` wrapping `E` if `E` is definite (E5); else `E` |
     | Oldest pending batch in `AppendSession`, when `E` is definite | `E` |
     | Any other (not sent in the final attempt, behind a definite error, or lingering in `Producer`) | `SessionClosedError` |

   - **b.** On a non-session transport (C5), the SDK keeps at most one batch in flight, so no batch behind a definite rejection can become durable.
7. **Flushing.** `flush()` (on both `AppendSession` and `Producer`) takes a single cut point in acceptance order (A4b): all prior accepted work is covered (on `Producer`, immediately submitting any partial batch containing it without co-batching later records). `flush()` returns once all covered work is acknowledged and its tickets have settled—even if the session closed or failed afterward—and otherwise fails with the session's failure. `submit()` calls completed before `flush()` began are covered; concurrent `submit()` calls fall consistently on either side.
8. **Closing.** A session closes once, atomically with respect to concurrent close, failure, or abort; once closed, later closes or aborts have no effect. Its failure is: on terminal failure (A8b), the final attempt's error (wrapped in `IndefiniteAppendError` if definite and any pending batch may have been appended, A6a); on abort (A8c), `AbortedError` if anything accepted (including lingering `Producer` records) was pending, else none; on clean close (A8a), none.
   - **a. Caller-initiated close (`close()`).** Transitions `open` → `closing`, stops accepting new work (A4c), immediately submits any `Producer` partial batch, and waits for all accepted work to settle. If nothing is pending when `close()` is called, it closes cleanly immediately; otherwise, the final ack's A9 update, its ticket settlement, and the clean close apply atomically with respect to concurrent abort. The session ends its current attempt (T10) and `close()` returns—or fails with the session's failure; every completing `close()` returns the same result.
   - **b. Terminal failure.** A final error closes the session immediately (even during `closing`), settles pending batches per A6, and propagates immediately from a `Producer`'s owned `AppendSession` (canceling `linger` and settling lingering records with `SessionClosedError`).
   - **c. Abort.** Client `close()` (C12) or a language abort trigger (see [Languages](#ending-a-session)) closes the session immediately (even during `closing`) and settles pending batches per A6 before `close()` completes; when it fails with `AbortedError`, the error carries the trigger as cause where supported.
9. **State.** Sessions expose a single non-blocking, concurrently safe (C11) atomic snapshot `state()` (see [Languages](#append-session-state), and [Accepting a record or batch](#accepting-a-record-or-batch) for Rust permits). Every field in a returned snapshot reflects one consistent point in the session's lifecycle—so callers never observe torn combinations across status, failure, and queue counters. Each event is reflected in `state()` before that event's `submit()` returns or rejects, or before affected tickets, `flush()`, or `close()` settle—with `status` becoming `closing` when `close()` enters `closing`, and `status` becoming `closed` or `failed` (with `unacked_*` reaching `0`) before pending tickets, `flush()`, and `close()` settle on close, failure, or abort (A8):

   | Event | `status` | `unacked_bytes` | `unacked_batches` / `unacked_records` | `acked_batches` / `acked_records` | `last_ack` |
   |---|---|---|---|---|---|
   | Opened | `open` | `0` | `0` | `0` | unknown |
   | Accepted (`submit()`) | unchanged | `+bytes` | `+1` / `+1` | unchanged | unchanged |
   | Valid ack (A1) | unchanged (`closed` on final ack during `closing`, A8a) | `−batch_bytes` | `−1` / `−batch_records` | `+1` / `+batch_records` | this ack |
   | `close()` called with pending work (A8a) | `closing` | unchanged | unchanged | unchanged | unchanged |
   | Closed cleanly or clean abort (A8a, A8c) | `closed` | `0` | `0` | unchanged | unchanged |
   | Closed with failure (A8b, A8c) | `failed` (carrying failure, A8) | `0` | `0` | unchanged | unchanged |

   - **a. `unacked_bytes`.** Metered bytes held against `max_unacked_bytes` (A4a), including lingering `Producer` records until the session enters `closed` or `failed`.
   - **b. `unacked_batches` (`AppendSession`) and `unacked_records` (`Producer`).** Accepted batches or records currently pending (`0` once `closed` or `failed`).
   - **c. `acked_batches` (`AppendSession`) and `acked_records` (`Producer`).** Cumulative durably acknowledged batches or records, retained after close.
   - **d. `last_ack`.** Most recent durably acknowledged `AppendAck` (unknown before the first ack), retained after close.
   - **e. `status` (and `failure`).** One of `open` (accepting new work), `closing` (`close()` called with pending work still draining, A8a), `closed` (cleanly closed or cleanly aborted, A8a/A8c), or `failed` (closed due to a terminal failure or non-idle abort, A8b/A8c), carrying the session's failure (A8)—matching what `close()` fails with and what `SessionClosedError.failure` exposes (E6)—if and only if `status` is `failed`. Retained after close.
10. **Timing callback (optional).** An SDK may expose an optional synchronous `on_append` callback on client and handle configuration (inherited by derived handles when left unset, replaced—not chained—when set on a derived handle, and suppressed without timing overhead when explicitly disabled, C13; see [Languages](#timing)). When unset or disabled, no timing clocks are read or allocated. When configured, whenever a valid `AppendAck` settles a logical batch (`append()`, `AppendSession`, or `Producer`), the SDK invokes `on_append` **exactly once** for that batch (a `Producer` invokes `on_append` once with `operation = producer` and per-record `records`, never a second time for its owned `AppendSession`). Within a session, callbacks run inline and serially in ack order after committing the ack outcome and updating A9 state, with no internal locks held so the callback may inspect `state()` (which reflects at least this ack) or initiate `close()` or `abort()` without waiting for completion (callbacks should remain fast, non-blocking, and thread-safe); closing or aborting from the callback cannot undo the committed ack. Every covered batch's `on_append` callback returns before affected tickets, `flush()`, or `close()` settle (including concurrent `close()` calls observing an already-closed state). It passes an `AppendTimingEvent` recorded from one process-wide monotonic clock shared with read timing (R11):
    - `operation` (`append`, `append_session`, or `producer`), `basin`, and `stream` (matching E7);
    - `ack`: the validated `AppendAck` (carrying `start`, `end`, and `tail`);
    - `metered_bytes` and `num_records` for the batch (D3);
    - `submitted_at`: monotonic instant when `append()` or `AppendSession.submit()` took effect (A4, when first polled in Rust async `submit()`, before waiting for A4a capacity; for Rust split `permit.submit()`, when `permit.submit()` was called, excluding `reserve()` wait and caller permit hold time; for a `Producer`, when the batch completed under A5, including A5d, and was handed to its owned `AppendSession`);
    - `accepted_at`: monotonic instant when the batch was accepted after A4a capacity was granted (`submitted_at == accepted_at` on `append()`, Rust `permit.submit()`, and `Producer` batches);
    - `first_sent_at`: monotonic instant captured immediately before the SDK first handed any of the batch's bytes to the transport on any attempt (on transports that do not expose body handoff separately, such as `fetch` or high-level unary HTTP clients, when the request is handed to the HTTP stack, which may precede connection establishment and upload);
    - `sent_at`: monotonic instant captured immediately before the SDK first handed any of the batch's bytes to the transport on the winning attempt whose ack settled it (`sent_at == first_sent_at` when settled on its first sent attempt);
    - `acked_at`: monotonic instant when the valid `AppendAck` was received and passed A1 validation;
    - `send_attempts`: count of attempts on which the batch was handed to the transport (`≥ 1`; `1` when settled on its first sent attempt, unaffected by T5a budget resets or planned T6 handovers that did not re-send the batch; counts resends from both retries and T6b handovers);
    - `records` *(on `Producer` only)*: per-record `RecordTiming` entries in batch order, each with `seq_num`, `submitted_at` (when `Producer.submit()` took effect, or `permit.submit()` in Rust), and `accepted_at` (after A4a capacity was granted; equal to `submitted_at` for Rust `permit.submit()`), satisfying `submitted_at ≤ accepted_at ≤ event.submitted_at`.

    Batch instants must satisfy `submitted_at ≤ accepted_at ≤ first_sent_at ≤ sent_at ≤ acked_at`, letting callers isolate backpressure (`accepted_at − submitted_at`, or `record.accepted_at − record.submitted_at` on `Producer`), lingering and blocked-dispatch packing (`event.submitted_at − record.accepted_at`, A5, A5d), pre-send delay including queueing, connection setup, and pre-send retries (`first_sent_at − event.accepted_at`), resend overhead from post-send retries and T6b handovers (`sent_at − first_sent_at`), and the winning transport attempt including upload and server durability (`acked_at − sent_at`). Timing observation never adds fields to `AppendAck` or `RecordAck` and never mutates record bodies, headers, `timestamp`, or `metered_bytes` (C10, A2). `on_append` is never invoked for failed or aborted appends (it is ack-only; retry visibility is covered by T11 and terminal failures by tickets, `close()`, and `state()`). Return-value ignoring and catching/ignoring callback exceptions or panics follow T11 identically.

**Example.** Batches A, B, and C are accepted in order; unless noted, A and B were sent and C was not. The last error is final. "closed" is `SessionClosedError`, `412` is from E2a, "aborted" is `AbortedError`, and `Indefinite(x)` is `IndefiniteAppendError` wrapping `x`:

| Scenario | A | B | C | `close()` |
|---|---|---|---|---|
| Attempt 1 fails pre-send with definite `401 authn` | `401 authn` | closed | closed | `401 authn` |
| Attempt 1 fails pre-send with `ConnectError` | `ConnectError` | closed | closed | `ConnectError` |
| Attempt 1 fails pre-send with indefinite `TimeoutError` | closed | closed | closed | `TimeoutError` |
| Server rejects A with `412` | `412` | closed | closed | `412` |
| Server fails A with `storage` (indefinite) | `storage` | `storage` | closed | `storage` |
| Connection lost | `ConnectionLostError` | `ConnectionLostError` | closed | `ConnectionLostError` |
| Connection lost and retried; A and B resent; server rejects A with `412` | `Indefinite(412)` | `Indefinite(412)` | closed | `Indefinite(412)` |
| Client closed while A and B await acks | aborted | aborted | closed | aborted |
| Attempt 1 fails with `server_draining` (definite); aborted during backoff before attempt 2 | closed | closed | closed | aborted |

## R. Reading

This chapter covers `read()`, `check_tail()`, and `ReadSession`. Rules R1, R2, and T5b define read options shared by `read()` and `ReadSession`; rules R5 through R10 apply to `ReadSession`.

1. **Read start.** At most one of `seq_num`, `timestamp`, or `tail_offset`—represented in a type that cannot hold more than one—together with `clamp`. Their semantics are defined by the API. Omitting a start sends no start parameter, causing the API to begin at the tail (equivalent to `tail_offset` of `0`). An SDK may require specifying a start explicitly rather than permitting omission, and may omit the `tail_offset` query parameter when it is `0`.
2. **Read stop.** Any combination of `count` and `bytes` limits, an exclusive `until` timestamp, and `wait` (how long to wait for new records). Their semantics and defaults are defined by the API, and the SDK leaves omitted options unset for the server. `count` and `bytes` must each be `≥ 1` when set—failing with `ValidationError` when `read()` is called (before any request is sent) or when a `ReadSession` is opened (C2, R5, D5). On a `ReadSession`, `wait` bounds the idle time between records.
3. **Unary read.** `read()` returns a single batch exactly as sent by the server—its records, and the tail if reported—including an empty batch. An SDK may reject a batch containing a record whose successor `seq_num + 1` exceeds the maximum representable integer (D4, D5) with `ProtocolError` (matching R6).
4. **Tail.** `check_tail()` returns the stream's tail position.
5. **Opening.** Opening a read session validates its options (C2, D5, R2) and sends no request; the session initiates its first request when iteration first pulls (mirroring A3). An error on any attempt—including the first—is handled under T1 and surfaces through iteration (R9c).
6. **Iteration.** Iterating a read session yields records one at a time, in sequence-number order, delivering each record once. Every decoded batch must be non-empty or carry a `tail`. When non-empty, its records must have strictly increasing `seq_num` (`>`) and non-decreasing `timestamp` (`≥`), start at `seq_num ≥ next_seq_num` (R7a) and `timestamp ≥` the latest earlier record's or heartbeat's timestamp (each once known), and end at a `seq_num` whose successor `seq_num + 1` is within the valid representable integer range (D4, D5). When carrying a `tail`, neither `tail.seq_num` nor `tail.timestamp` may regress below `last_observed_tail` (R7b, once known) or below the cursor after the batch's records—`(last_record.seq_num + 1, last_record.timestamp)` on a non-empty batch, or `(next_seq_num, latest earlier record's timestamp)` on a heartbeat (checking each component once known). Any invalid batch is rejected atomically—delivering no records, leaving `next_seq_num`, `last_observed_tail`, and `is_caught_up` unchanged (R7), and failing the session with `ProtocolError` (R9c).
   - **a.** Server batching is a transport framing detail, not an application boundary (unlike atomic append batches, A6). An SDK may also provide a batch view; it delivers each batch whole, never delivers an empty batch, and follows every rule in this chapter per batch. Heartbeats update session state (R7) without yielding records or batches (for opt-in heartbeat visibility, see R6d).
   - **b.** Reading is on-demand with no session-level read-ahead (0 batches decoded ahead) and no background driver task: opening requests, reading and decoding a `200` response body, processing heartbeats, and starting retries or reconnects occur only while iteration is actively requesting the next item. Once iteration starts an attempt, establishing that attempt (connection, request headers, T7a/T7b deadlines, and reading a non-2xx error body) may continue while iteration is not waiting so canceling a wait does not abort the attempt (T8). Byte-level network read-ahead is handled by the transport's flow control (C13d), which must return receive credit only as iteration consumes bytes, and incremental frame decoding must preserve partial-frame state across canceled waits (T8); where a transport read cannot be canceled independently of its underlying stream (see [Languages](#canceling-a-call)), a single read already in flight when a wait is canceled may finish into the session's byte buffer without decoding.
   - **c.** A read session is single-consumer: iterating the session, event iteration (R6d), iterating `until_caught_up()` (R8), and reading its R7 state accessors are not required to support concurrent use with each other (only closing or aborting the session from outside the consumer loop is concurrent, R9b, R9d; see [Languages](#catching-up)).
   - **d.** An SDK may also expose event iteration on a `ReadSession` (and batch view, R6a) that yields each delivered record (or non-empty batch) and each valid heartbeat—carrying the heartbeat's `tail`—in order as distinct event variants (`Record` / `Batch` and `Heartbeat`; see [Languages](#event-iteration)). Event iteration obeys every rule in this chapter—including validation (R6), on-demand reading (R6b), single-consumer semantics (R6c), state updates (R7, applied atomically before yielding the heartbeat, just as for records), cancellation (T8), closing and failure semantics (R9), and resuming across attempts (R10). Callers can interleave event iteration with normal iteration and `until_caught_up()` (R8) on the same session within each language's R6c guard; switching never discards buffered records. A non-empty batch carrying a `tail` yields only its records (or batch), never also a `Heartbeat` event. Heartbeats do not consume `count` or `bytes` stop budgets (R10c).
7. **State.** A read session exposes four non-blocking accessors (`next_seq_num`, `last_observed_tail`, `is_caught_up`, `is_open`), updated before each record is handed to the caller; receiving a valid record batch and delivering its first record `r₀` (or the whole batch in batch view, R6a) apply atomically so no intermediate state is observable. `next_seq_num`, `last_observed_tail`, and `is_caught_up` depend only on valid messages received and records delivered by iteration (R6b), never change on error responses (including a `416` carrying a `tail`), and retain their final values after the session closes:

   | Event | `is_open` | `next_seq_num` | `last_observed_tail` | `is_caught_up` | Iteration |
   |---|---|---|---|---|---|
   | Opened | `true` | `seq_num` if unclamped `seq_num` start; else unknown | unknown | `false` | — |
   | Valid record batch received (`r₀…rₙ₋₁`, optional `tail`; atomic with `r₀`) | unchanged | unchanged | `tail` if present; else unchanged | per R7c | buffers `r₀…rₙ₋₁` |
   | Record `rᵢ` delivered | unchanged (`false` if `count`/`bytes` reached `0` on the final record, R9a/R10c) | `rᵢ.seq_num + 1` | unchanged | `true` iff this batch carried `tail` and `next_seq_num == tail.seq_num` | yields `rᵢ` |
   | Heartbeat received (`tail`) | unchanged | `tail.seq_num` | `tail` | `true` | yields nothing and keeps pulling (or yields heartbeat in event iteration, R6d; or ends `until_caught_up()`, R8) |
   | Invalid batch rejected (R6) | `false` | unchanged | unchanged | unchanged | closes with `ProtocolError` (R9c) |
   | Disconnect, retry, handover (T6a), or `wait` continuation (R10d) | unchanged | unchanged | unchanged | unchanged | continues when iteration pulls from transport |
   | Session closes (R9a–R9d) | `false` | unchanged | unchanged | unchanged | ends per R9 |

   - **a. `next_seq_num`.** One past the last delivered record's sequence number, or the session's cursor before any record is delivered. Opening a new session at `next_seq_num` delivers what this session would have delivered next.
   - **b. `last_observed_tail`.** The tail reported by the latest valid received message that carried one, persisting across attempts (with neither `seq_num` nor `timestamp` decreasing per R6). `max(0, last_observed_tail.seq_num - next_seq_num)` is a lower bound on how far behind the caller is.
   - **c. `is_caught_up`.** True if and only if the latest valid received message reported a `tail` with `next_seq_num == tail.seq_num`.
   - **d. `is_open`.** True while the session is open; false once it closes (R9a–R9d), before iteration observes the clean end or terminal error—and immediately upon caller close or abort while open, even while parked.
8. **Catching up.** `until_caught_up()` returns a pull-driven iterator (or stream view; see [Languages](#catching-up)) over the same session that behaves identically to normal iteration—applying the same decoding, validation (R6), state updates (R7), retries, handovers, continuations (R10), cancellation (T8), and closing behavior (R9)—except that before pulling from the session (and after processing a heartbeat, R7), if `is_caught_up` is `true` it ends cleanly without pulling further, leaving the session's open or closed state unchanged (R8a, R8b). Applies identically to the batch view (R6a).
   - **a. Immediate stop when already caught up.** Checking `is_caught_up` takes precedence over pulling: if `is_caught_up` is already `true` when `until_caught_up()` is polled—including on repeated calls, after a prior caught-up message, or even if an unobserved close, abort, or terminal error is pending for the next normal pull—it ends cleanly immediately with no items and no network I/O (it is not a network probe; callers needing a live tail check use `check_tail()`).
   - **b. Session stays open.** Ending `until_caught_up()` because `is_caught_up` became `true`—or stopping early (such as breaking out of its loop or dropping the view)—never closes or cancels the session, so subsequent normal iteration continues from `next_seq_num` on the same active attempt without discarding buffered records. Once `is_caught_up` becomes `false` again (for example, after receiving a non-tailing batch during live iteration), calling `until_caught_up()` again pulls until `is_caught_up` returns to `true`.
   - **c. Stop conditions and errors.** If a stop condition ends the session cleanly before `is_caught_up` becomes `true` (R9a), `until_caught_up()` ends cleanly and `is_caught_up` remains `false`. If the session fails terminally (R9c), is aborted (R9d), or is closed by the caller (R9b) while `is_caught_up` is `false`, `until_caught_up()` surfaces that ending identically to normal iteration (R9).
9. **Closing.** A read session closes once, at the first of: (a) its outcome settles—iteration observes a stop condition (R9a) or terminal failure (R9c), or delivers the final record of a `count`- or `bytes`-exhausting batch (applying R7 before closing, R10c); or (b) the session is closed (R9b) or aborted (R9d) while open, even while parked. Settling is atomic with respect to concurrent close or abort. Because reading is on-demand (R6b), iteration reaches a clean end or terminal error only after delivering all previously fetched records; closing or aborting an open session discards any fetched but undelivered records. Once closed, a later close or abort has no effect (as in A8). The session's failure is its final error (R9c) or `AbortedError` (R9d); reads have no side effects, so nothing is wrapped, and R9a and R9b have no failure. Closing a read session never reports that failure: only iteration does (see [Languages](#ending-a-session)).
   - **a. Stop condition.** `count`, `bytes`, or `until` was reached, or `wait` expired, signaled by remaining `count` or `bytes` reaching `0` (R10c) or by the server ending the response cleanly (T9, except as continued by R10d). Iteration finishes without error.
   - **b. Caller-initiated close.** The caller closes the session (see [Languages](#ending-a-session)). Any wait for the next record that is pending then, or started afterward, fails with `SessionClosedError` (E6): only a stop condition ends iteration cleanly. (In TypeScript, pending and subsequent reads on a canceled `ReadableStream` resolve as done per the Streams standard.) Canceling a wait for the next record stops only that wait: no records are lost and the session stays open.
   - **c. Terminal failure.** Iteration fails with the session's failure and terminates. Every later pull fails with that same failure, since finishing cleanly would look like a stop condition (see [Languages](#ending-a-session)).
   - **d. Abort.** Code outside the iteration loop aborts the session—by closing the client (C12), or via the session's own abort trigger where the language provides one (see [Languages](#ending-a-session)). Pending or subsequent iteration fails with a definite `AbortedError` (Terms, E3), even when nothing was fetched, and every later pull fails with that same error, since finishing cleanly would look like a stop condition.
10. **Resuming across attempts.** Subsequent requests after a retry, handover, or continuation (T1, T5, T6, T9, R10d) are transparent to iteration.
    - **a.** Each request resumes at `seq_num = next_seq_num` without `clamp` once `next_seq_num` is known (R7a), so no record is duplicated or skipped and caller checkpoints match SDK resume points.
    - **b.** Until the first valid record batch or heartbeat resolves `next_seq_num`, retries resend the original start (`timestamp`, `tail_offset`, omitted start, or clamped `seq_num`) and `clamp` unchanged; afterward, `clamp` and the original start are never re-evaluated.
    - **c.** `count` and `bytes` apply across the entire session, not per request, so each new request asks only for the remaining budget. As records are fetched, remaining `count` and `bytes` saturate at `0` (any extra records in a batch that crosses `0` are still delivered); when remaining `count` or `bytes` reaches `0` on a received batch, the current attempt ends immediately (T10) and the stop condition is met once that batch's records are delivered (R9a).
    - **d.** When `wait` is set, the SDK tracks a monotonic idle clock—measured since the session last fetched a record, or, if none has been fetched yet, since it received its first heartbeat (`0` if neither has happened yet; heartbeats do not restart this clock). Each new request sends `remaining_wait = max(0, wait - elapsed)` rounded up to whole seconds. Only the server ends a session for `wait`: a clean end finishes the session (R9a), except when a request sent a reduced `remaining_wait < wait`, fetched at least one record, and ends cleanly while caught up (`is_caught_up`, R7c) with the recomputed `remaining_wait > 0`—in which case the session restarts the idle clock and continues on a new request with the full configured `wait` without consuming retry budget or backing off (T9).
11. **Timing callback (optional).** An SDK may expose an optional synchronous `on_read` callback on client and handle configuration (inherited by derived handles when left unset, replaced—not chained—when set on a derived handle, and suppressed without timing overhead when explicitly disabled, C13; see [Languages](#timing)). When unset or disabled, no timing clocks are read. When configured, `received_at` is captured immediately once a non-empty batch is decoded successfully on unary `read()` (R3) or decoded and validated under R6 on `ReadSession` and batch views (R6, R6a). On unary `read()`, `on_read` runs inline before returning the batch; on a session, `on_read` runs inline once per batch after the atomic R7 state update for that batch (or its first record) and before delivering the item to iteration, with no internal locks held—never forcing another pull or firing again for later buffered records of the same batch (heartbeats carrying no records do not invoke `on_read`; if the caller later stops, closes, or aborts the session before consuming the remaining buffered records, those records may be discarded per R9 after `on_read` has fired). It passes a `ReadTimingEvent` recorded from the same process-wide monotonic clock as append timing (A10):
    - `operation` (`read`, `read_session`, or `read_batch_session` where a distinct batch-view operation name is used, matching E7 and T11), `basin`, and `stream`;
    - `seq_num_ranges`: ordered, maximal contiguous half-open `[start, end)` ranges of the batch's delivered sequence numbers (normally a single range `[first.seq_num, last.seq_num + 1)`, exact even if a valid R6 batch contains sequence-number gaps);
    - `num_records`: count of records in the batch (`≥ 1`);
    - `metered_bytes`: total metered bytes of the batch (D3);
    - `attempt`: the 1-based attempt number (T4, E7) that delivered the batch, captured before T5a resets the session budget (`1` during steady state or after an earlier recovery batch or heartbeat reset the budget; `> 1` on the first batch delivered after one or more retries);
    - `received_at`: monotonic instant when the batch finished decoding (and passed R6 validation on sessions).

    Timing observation never adds fields to `ReadBatch` or `SequencedRecord`. Return-value ignoring and catching/ignoring callback exceptions or panics follow T11 identically. Joining A10 and R11 events in memory on exact delivered `seq_num`s within one process measures clock-skew-free end-to-end latency from any append boundary (`received_at − sent_at`, `received_at − accepted_at`, or `received_at − submitted_at`) without modifying record payloads or timestamps; because a read session may receive a batch before the writer receives its `AppendAck`, `received_at` may precede `acked_at`.

**Example.** A stream holds records 0–4 (tail is 5). A read session starts at sequence number 0 with `wait` set:

| Step | `next_seq_num` | `last_observed_tail` | `is_caught_up` |
|---|---|---|---|
| Opened; nothing fetched yet | 0 | unknown | false |
| Records 0–4 fetched with tail 5; record 0 delivered | 1 | 5 | false |
| Records 1–4 delivered | 5 | 5 | true |
| Heartbeat received with tail 5 | 5 | 5 | true |
| Writer appends records 5–6; batch fetched with tail 7 and record 5 delivered | 6 | 7 | false |
| Record 6 delivered | 7 | 7 | true |
| Active request breaks; session reconnects | 7 | 7 | true |
| Writer appends 7–8; reconnected request serves them without a `tail`; records 7–8 delivered | 9 | 7 | false |
| Heartbeat received with tail 9 | 9 | 9 | true |
| `wait` expires; response ends cleanly (R9a) | 9 | 9 | true |

## M. Managing basins, streams, access tokens, and network policies

All operations in this chapter are unary calls named by verb and resource:

| Operation | Basins | Streams | Access tokens | Network policies |
|---|---|---|---|---|
| Create (M1) | `create_basin()` | `create_stream()` | — | `create_network_policy()` |
| Ensure (M2) | `ensure_basin()` | `ensure_stream()` | — | — |
| Reconfigure (M3) | `reconfigure_basin()` | `reconfigure_stream()` | — | — |
| Delete (M4) | `delete_basin()` | `delete_stream()` | `revoke_access_token()` | `delete_network_policy()` |
| Issue (M5) | — | — | `issue_access_token()` | — |
| List a page (M6) | `list_basins()` | `list_streams()` | `list_access_tokens()` | `list_network_policies()` |
| List all (M7) | `list_all_basins()` | `list_all_streams()` | `list_all_access_tokens()` | `list_all_network_policies()` |

An SDK that groups methods by resource may omit the resource name from the method (for example, Go's `Basins.Ensure()`). Any API call not explicitly covered here, such as `get_basin_config()`, `get_network_policy()`, or `set_default_location()`, is an ordinary unary call retried according to T2.

1. **Create.** Creates a new basin, stream, or network policy, failing with a conflict error if the name or slug is already taken. `create_basin()` and `create_stream()` send a request token (T2b) so a retry does not conflict with an earlier attempt from the same call. `create_network_policy()` carries no request token and retries only definite errors (T2d).
2. **Ensure.** Creates a basin or stream if it does not exist, or updates its config to match the provided config—omitted fields take their defaults (as on create), unlike reconfigure (M3). Returns the resource together with the outcome of the last attempt, read from the `s2-provision-result` header: `created`, `updated`, or `noop`. If the header is missing or has an unrecognized value, a `201` response is interpreted as `created` and any other 2xx status as `updated`. After a retry, a resource created by this call may be reported as `updated` or `noop`.
3. **Reconfigure.** Modifies only the specified fields and returns the resulting config. Each field supports three states: unchanged (the default), set to a new value, or reset to the server's default.
4. **Delete.** Ensures a resource is gone. On any attempt, deletion succeeds if the resource is already being deleted, or if the server returns that resource's own not-found code: `basin_not_found` for `delete_basin()`, `stream_not_found` for `delete_stream()`, `access_token_not_found` for `revoke_access_token()`, and `network_policy_not_found` for `delete_network_policy()`. Any other error—including `409 network_policy_in_use` or a `404` with another or missing code—fails as usual. Revoking an access token is its delete operation. Deleting a basin or stream starts asynchronous deletion; until it completes, the resource is marked as being deleted (M8).
5. **Issue.** Issues an access token and returns it; the server reveals the secret only in this response. The SDK never retains or logs it (L3), and retries only definite errors (T2d).
6. **List a page.** Makes a single request returning one page as sent by the server: the items and `has_more` indicating whether more pages remain. Accepts `prefix`, `start_after`, and `limit`. An empty page with `has_more` set fails with `ProtocolError`.
7. **List all.** Lazily iterates over all matching resources, fetching the next page only when needed. Accepts `prefix` and `start_after`. Each page fetch is an independently retried unary call, and a failed page terminates iteration with that error. Because creating the iterator is lazy, closing the client (C12) before the first iteration or between pages causes the next page fetch to fail with `ClientClosedError`, while an in-flight page fetch fails with `AbortedError`. When advancing to the next page, `start_after` is set to the key of the last item on the unfiltered server page (`name` for basins and streams, `id` for access tokens, `slug` for network policies), even if all items on that page were filtered out by M8. A page with `has_more` set must contain at least one item (M6) and end with a non-empty key. If `start_after` is non-empty, the last key of each non-empty page must be strictly greater than `start_after` in UTF-8 byte (Unicode code-point) order. Either violation fails iteration with `ProtocolError` before yielding any item from that page.
8. **Resources being deleted.** Pages from M6 include basins and streams that are currently being deleted, each marked accordingly. Iteration under M7 excludes them unless `include_deleted` is set.

## F. Forward compatibility

A released SDK continues working against newer server versions.

1. **Parsing.** A response never fails to parse because it contains an unknown field or an unknown enum or union value.
2. **Open enums and tagged unions.** Every enum and externally tagged union (`oneOf`, such as `Metric`, `RetentionPolicy`, `PrivateNet`, and `ResourceSet`) returned by the server is open: an unrecognized value or variant is exposed by its wire name or tag in the language's idiom (such as an `Unknown` variant/type, an open string type, or a dedicated unknown-tag field on a Go struct). A closed type that can merely hold an unlisted value at runtime—such as a TypeScript string or object union without an unknown branch, or a Go struct that silently unmarshals an unknown tag as all-`nil`—does not satisfy this rule. Ensure's result is the sole exception; M2 defines how unknown values are interpreted. An input holding an unrecognized tagged-union variant fails with `ValidationError` when snapshotted (C10), before any request is sent; an unrecognized open string-enum value is sent by its wire name.
3. **Closed enums.** Every enum sent only by the SDK is closed.
4. **Error codes.** Unrecognized server error codes follow E4c.

## L. Logging

1. **Off by default.** The SDK logs through the language's standard logging facility and emits nothing unless enabled by the application.
2. **Debug or finer.** The SDK logs only at debug level or finer, including for retries, reconnects, and errors. Errors are delivered to the caller as errors, not as log messages.
3. **Secrets.** Record bodies, access tokens, and encryption keys never appear in log output or SDK-generated error messages (distinct from verbatim server or proxy error bodies surfaced per E2). Tokens and keys are also redacted when a client, handle, or settings object is formatted or printed.

## Settings and constants

Every SDK exposes these settings with these canonical names, defaults, and valid ranges (C2):

| Setting | Configured on | Default | Valid range |
|---|---|---|---|
| `endpoints` | client | `a.s2.dev` and `{basin}.b.s2.dev` | valid endpoint pair (C3) |
| `connection_timeout` | client | 3 s | `> 0` |
| `request_timeout` | client | 5 s | `> 0` |
| `max_attempts` | client | 3 | `≥ 1` |
| `min_base_delay`, `max_base_delay` | client | 100 ms, 1 s | `≥ 0`, with `min_base_delay ≤ max_base_delay` |
| `append_retry_policy` | client | `all` | `all`, `no_side_effects` |
| `compression` | client | `none` | `none`, `gzip`, `zstd` |
| `user_agent_suffix` | client (and derived handles, C13) | unset | non-empty printable ASCII without leading/trailing whitespace or control characters (C7) |
| `retry_policy` | `read()`, `ReadSession` | `budgeted` | `budgeted`, `unbounded` |
| `max_unacked_bytes` | `AppendSession`, `Producer` | 5 MiB | `≥ 1 MiB` (and `≥ 2 × max_batch_bytes` on `Producer`) |
| `linger` | `Producer`, `Batcher` | 5 ms | `≥ 0` |
| `max_batch_records` | `Producer`, `Batcher`, synchronous batching (A5c) | 1000 records | `1` to `1000` |
| `max_batch_bytes` | `Producer`, `Batcher`, synchronous batching (A5c) | 1 MiB | `8` bytes to `1 MiB` |

SDKs may also expose these optional settings and observers with these canonical names, defaults, and valid ranges (C2):

| Setting | Configured on | Default | Valid range / rule |
|---|---|---|---|
| `max_response_bytes` | client | 8 MiB | integer `1` to `8 MiB` (C15) |
| `on_retry` | client, derived handles (retry config) | unset | synchronous callback receiving `RetryEvent` (T11) |
| `on_response` | client, derived handles | unset | synchronous callback receiving `ResponseEvent` (T12) |
| `on_append`, `on_read` | client, derived handles | unset | synchronous callbacks receiving `AppendTimingEvent` / `ReadTimingEvent` (A10, R11) |

The following constants are fixed and defined by the cited rules (rows citing D3 are exposed as public constants):

| Constant | Value | Rule |
|---|---|---|
| Minimum record size | 8 bytes | D3 |
| Maximum record size | 1 MiB | A2a, D3 |
| Maximum batch size | 1000 records, 1 MiB | A2b, D3 |
| Maximum fencing token length | 36 bytes | A2c, D3 |
| Minimum request body or session frame payload compressed | 1 KiB | C6 |
| Default concurrent requests per HTTP/2 connection | 50 | C13a |
| HTTP/2 keep-alive ping interval | 20 s | C13b |
| HTTP/2 keep-alive ping timeout | 10 s | C13b |
| Idle pooled connection timeout | 90 s | C13c |
| Idle append request timeout | 90 s | A3 |
| Maximum `retry-after-ms` delay applied | 60 s | T3 |
| Minimum interval between acting on reconnect advice | 60 s | T6a |
| Read session heartbeat timeout | 20 s | T7d |

## Server guarantees

Several SDK rules rely on specific server behavior. Each row below states only the minimal invariant those rules depend on and links to its authoritative source for full API and wire semantics.

| Guarantee | Relied on by | Source |
|---|---|---|
| The server appends each batch atomically (whole or not at all), processing inputs in order within a session and acknowledging each once durable so the *n*-th `AppendAck` confirms the *n*-th input and spans exactly its batch (starting at `match_seq_num` when set). | A1, A6, A6a, T6a | [Appends](https://s2.dev/docs/concepts/appends), [`s2.proto`](../s2/v1/s2.proto), [`s2s.md`](../s2/v1/s2s.md), [Streams](https://s2.dev/docs/concepts/streams#positions) |
| A `412` response means an append condition was not met and nothing was appended. | Terms, E4e | [Concurrency control](https://s2.dev/docs/concepts/concurrency-control) |
| Each HTTP/2 connection supports up to 100 concurrent streams (`SETTINGS_MAX_CONCURRENT_STREAMS = 100`). | C13a | [Limits](https://s2.dev/docs/platform/limits) |
| Authentication is evaluated per request (including per HTTP/2 stream) via `Authorization`, not per connection. | C14 | [Access tokens](https://s2.dev/docs/concepts/access-tokens), [`openapi.json`](../s2/v1/openapi.json) |
| Every session frame sent by the server stays within the size limits in `s2s.md`, and any valid batch fits within them. | A2, C6, T9 | [`s2s.md`](../s2/v1/s2s.md) |
| The server compresses responses and session frames only with an encoding advertised in `Accept-Encoding` (sending uncompressed payloads for `Accept-Encoding: identity`). | C6 | [`s2s.md`](../s2/v1/s2s.md), [RFC 9110 §12.5.3](https://www.rfc-editor.org/rfc/rfc9110#section-12.5.3) |
| A read session's response ends cleanly (or emits `[DONE]` on SSE) only on a stop condition. | T9, R9a | [`s2s.md`](../s2/v1/s2s.md), [Read](https://s2.dev/docs/api/records/read) |
| After reconnect advice and a client half-close, an append session receives an ack for every received input before the response ends cleanly. | T6a | [`s2s.md`](../s2/v1/s2s.md) |
| Before emitting any definite terminal error (a `412` or an error with `side_effects: "none"` in `error-codes.json`), the server emits acks for every earlier durable input on that session and guarantees that no remaining unacknowledged input on it can become durable. | A6a, T2c, T6b, T6c | [`s2s.md`](../s2/v1/s2s.md), [`error-codes.json`](../s2/v1/error-codes.json) |
| A `502` response or terminal frame with code `hot_server` indicates the server is closing the connection. | T6, T6c, T9 | [`s2s.md`](../s2/v1/s2s.md), [`error-codes.json`](../s2/v1/error-codes.json) |
| A read session waiting at the tail receives a heartbeat at least every 15 s. | T7d | [`s2s.md`](../s2/v1/s2s.md), [`openapi.json`](../s2/v1/openapi.json) |
| Every `ReadBatch` on a read session is either a non-empty record batch or a heartbeat carrying the tail (sent only when the server has nothing earlier to send). | R6, R7a, R7c, R8 | [`s2.proto`](../s2/v1/s2.proto), [`s2s.md`](../s2/v1/s2s.md) |
| On a given stream, record sequence numbers strictly increase (`>`), record timestamps never decrease (`≥`), and neither `tail.seq_num` nor `tail.timestamp` ever decreases. | A1, R6, R7a, R7b | [Streams](https://s2.dev/docs/concepts/streams#positions), [Read](https://s2.dev/docs/api/records/read), [`s2.proto`](../s2/v1/s2.proto) |
| Every reported `tail` is at or past the position after the message's records: `tail.seq_num > last_record.seq_num` and `tail.timestamp ≥ last_record.timestamp` on `ReadBatch`; `tail.seq_num ≥ end.seq_num` and `tail.timestamp ≥ end.timestamp` (equal when `tail.seq_num == end.seq_num`) on `AppendAck`. | A1, R6, R7b, R7c | [Streams](https://s2.dev/docs/concepts/streams#positions), [Read](https://s2.dev/docs/api/records/read), [`s2.proto`](../s2/v1/s2.proto) |
| A read returns `416` only when starting beyond the tail without `clamp`. | T9, R7, R10d | [Read](https://s2.dev/docs/api/records/read), [`openapi.json`](../s2/v1/openapi.json) |
| When a streaming read reaches the tail without exhausting `count` or `bytes`—whether switching to live following or before ending cleanly at the tail—it emits either a record batch with `tail.seq_num` one past its last record or an immediate heartbeat carrying `tail`. | R7, R8, R9a, R10d | [Read](https://s2.dev/docs/api/records/read), [`openapi.json`](../s2/v1/openapi.json), [`s2.proto`](../s2/v1/s2.proto), [`s2s.md`](../s2/v1/s2s.md) |
| A read with no start parameter begins at the tail (equivalent to `tail_offset` of `0`). | R1 | [`openapi.json`](../s2/v1/openapi.json) |
| Errors listed with no side effects in `error-codes.json` had none. | Terms, E4a | [`error-codes.json`](../s2/v1/error-codes.json) |
| An HTTP request rejected for rate limiting includes `retry-after-ms`. | T3 | [`openapi.json`](../s2/v1/openapi.json) |
| Retrying a create request with the same `s2-request-token` does not conflict with the earlier attempt. | T2b, M1 | [`openapi.json`](../s2/v1/openapi.json) |
| Ensuring an existing basin or stream sets its config to the provided one, with omitted fields reset to their defaults. | M2 | [`openapi.json`](../s2/v1/openapi.json) |
| Ensure reports its outcome in the `s2-provision-result` header: `created`, `updated`, or `noop`. | M2 | [`openapi.json`](../s2/v1/openapi.json) |
| Deleting a basin or stream that is already being deleted succeeds. | M4 | [`openapi.json`](../s2/v1/openapi.json) |
| Deleting a non-existent basin or stream returns `404` with code `basin_not_found` or `stream_not_found`. | M4 | [`error-codes.json`](../s2/v1/error-codes.json) |
| Revoking a non-existent access token returns `404` with code `access_token_not_found`. | M4 | [`openapi.json`](../s2/v1/openapi.json), [`error-codes.json`](../s2/v1/error-codes.json) |
| Deleting a non-existent network policy returns `404` with code `network_policy_not_found`. | M4 | [`error-codes.json`](../s2/v1/error-codes.json) |
| List endpoints return items in ascending UTF-8 byte (Unicode code-point) order of their non-empty key, each strictly greater than `start_after`, and never return an empty page with `has_more` set. | M6, M7 | [`openapi.json`](../s2/v1/openapi.json) |

## Languages

This section specifies how language-dependent rules map onto the four supported SDKs (Python, TypeScript, Go, and Rust). Each entry is tested under the rule ID it cites. Experimental SDKs map language-dependent rules idiomatically using these four as precedent and document their mapping in their own repository, without spec-side rows or carve-outs.

### Numbers and byte inputs

| Language | Sequence number, timestamp, count, or byte limit (D4, D5) | Mutable caller inputs (C10) |
|---|---|---|
| Python | `int` | `bytearray` inputs are copied when passed |
| TypeScript | `number`, so the exact integer range ends at `2⁵³ − 1` (`Number.MAX_SAFE_INTEGER`) | `Uint8Array` inputs are copied when passed |
| Go | `uint64` | `[]byte` and any reference-held config or option fields are copied when passed |
| Rust | `u64` | None: inputs are moved in or borrowed only for the duration of the call |

Whole-second API duration fields (`wait`, retention age, and delete-on-empty `min_age`, D5) may be represented either as a duration type (validated at runtime for whole-second precision and range) or as an integer count of seconds with a unit suffix where appropriate (such as Rust's `wait_secs: u32`, `RetentionPolicy::AgeSecs(u64)`, and `min_age_secs: u64`, which enforce those constraints statically).

### Accepting a record or batch

| Language | Acceptance API (A4) | When `submit()`, `flush()`, and `close()` take effect (A4a, A7, A8a, C10) |
|---|---|---|
| Python | `submit()` | On call or when first stepped (before suspending) |
| TypeScript | `submit()` | Before the first `await` |
| Go | `Submit(ctx, input) (*Ticket, error)` | On call |
| Rust | `submit()`, plus split `reserve(bytes)` + `permit.submit()` | On call or first poll (before suspending) |

In TypeScript, a ticket is not thenable (so `await submit()` resolves on acceptance rather than waiting for the ack); `ticket.ack()` returns a `Promise` for its outcome.

In Rust, when using the split `reserve(bytes)` + `permit.submit()` API:

- **Reservation validation.** `reserve(bytes)` validates `bytes` (`8` to `1 MiB` on `AppendSession`, `8` to `max_batch_bytes` on `Producer`) and fails with `SessionClosedError` if `closing`, `closed`, or `failed` (when both apply, either `ValidationError` or `SessionClosedError` is valid).
- **FIFO capacity.** `reserve(bytes)` waits in A4a FIFO order for `bytes` of `max_unacked_bytes`.
- **Accounting and drop.** Held permits count toward `unacked_bytes` (`+reserved` on reserve, `−reserved` on drop, `−excess` on `permit.submit()`) until the session closes, and do not count toward `unacked_batches`/`unacked_records` until submitted. Dropping an unused permit releases its reserved bytes and immediately re-evaluates waiters (A4a).
- **Closing.** Entering `closed` or `failed` (A8a, A8b, or A8c) zeroes `unacked_bytes` and releases all held permits; subsequent permit drops are no-ops, and `close()` and `flush()` never wait on unsubmitted permits.
- **`permit.submit()`.** `permit.submit()` validates the payload against A2, the reservation bound, and (on `Producer`) A5 sequence-number overflow, and fails with `SessionClosedError` if the session entered `closing`, `closed`, or `failed` after reservation (in any order when multiple apply). On success it accepts immediately in A4b order and releases any excess bytes; on error it releases the full reservation, in either case re-evaluating waiters immediately (A4a).

### Append session state

`state()` (A9) returns an atomic snapshot of `AppendSession` or `Producer` state in each language's idiom (`ReadSession`, R7, keeps flat accessors because it is single-consumer per R6c):

| Language | `state()` snapshot (A9) |
|---|---|
| Python | `state()` returning a frozen dataclass (`AppendSessionState` / `ProducerState`) with `status` (`"open" \| "closing" \| "closed" \| "failed"`), `failure: S2Error \| None` (present iff `status == "failed"`), `unacked_bytes`, `unacked_batches` / `unacked_records`, `acked_batches` / `acked_records`, and `last_ack` |
| TypeScript | `state()` returning an object combining `{ unackedBytes, unackedBatches / unackedRecords, ackedBatches / ackedRecords, lastAck }` with a discriminated union `({ status: "open" \| "closing" \| "closed"; failure: undefined } \| { status: "failed"; failure: S2Error })` |
| Go | `State()` returning a value struct (`AppendSessionState` / `ProducerState`) with `Status` (`AppendSessionStatus`: open, closing, closed, failed), `Failure error` (non-nil iff `Status` is failed), `UnackedBytes`, `UnackedBatches` / `UnackedRecords`, `AckedBatches` / `AckedRecords`, and `LastAck` |
| Rust | `state(&self)` returning `AppendSessionState` / `ProducerState` (`#[non_exhaustive]`) with `status: AppendSessionStatus` (`Open`, `Closing`, `Closed`, `Failed(AppendError)`), `unacked_bytes`, `unacked_batches` / `unacked_records`, `acked_batches` / `acked_records`, and `last_ack` |

### Batching

`Batcher` (A5b) is a stream transform. Synchronous batching (A5c) pairs an imperative `BatchAccumulator` with a lazy sync splitter in each language's idiom. Go exposes stream and sync splitting as functions named for the operation, like `slices.Chunk`.

| Language | `Batcher` (A5b) | `BatchAccumulator` and sync batch splitting (A5c) |
|---|---|---|
| Python | `Batcher(records, ...)`: an async iterable of batches over an async iterable of records. Stop with `await batcher.aclose()`. A bare `break` can leave the iterator open. Use `async with contextlib.aclosing(batcher)` around loops that may exit early. | `BatchAccumulator(...)` + `batch_records(records, ...)`: a sync iterator over an `Iterable` |
| TypeScript | `Batcher`: a `TransformStream` from records to batches. Stop by awaiting `reader.cancel()` on the readable side (or `batcher.readable.cancel()` when unlocked). | `BatchAccumulator` + `batchRecords(records, ...)`: a sync generator over an `Iterable` |
| Go | `Batch(ctx, records <-chan AppendRecord, opts) (iter.Seq2[*AppendInput, error], error)`: returns an error for invalid `opts` (C2). Close `records` at input end. Breaking out of `range` stops the iterator. Canceling `ctx` yields an `*AbortedError` wrapping `ctx.Err()` (T8). In both cases stop completes when iteration returns. | `BatchAccumulator` (`NewBatchAccumulator(opts)`) + `BatchIter` returning `(iter.Seq2[*AppendInput, error], error)` |
| Rust | `Batcher` / `TryBatcher`: a `Stream` of batches over a `Stream` of records (or `Result<AppendRecord, E>`). Drop the adapter to stop. An adapter kept alive between polls can resume. | `BatchAccumulator` + `BatchIter` / `TryBatchIter`: lazy `Iterator` adapters over sync record iterators |

### Ending a session

| Language | Close append session / `Producer` (A8a) | Abort append session / `Producer`, other than client `close()` (A8c) | Close read session (R9b) | Abort read session, other than client `close()` (R9d) |
|---|---|---|---|---|
| Python | `close()`, or exit `async with` normally / on `Exception` | `abort()`, exit `async with` on non-`Exception` `BaseException`, or cancel `__aexit__` during `close()` | `close()`, or exit `async with` | None |
| TypeScript | `close()`, `writable.close()`, `readable.cancel()`, or `await using` | Opening `AbortSignal`, or `writable.abort()` / `writer.abort()` (while `writable` is not errored) | `cancel()` on the session or its reader, exiting `for await` on the session early, or `await using` (when unlocked) | Opening `AbortSignal`, or `await using` while locked |
| Go | `Close()` | Cancel opening `context.Context` | `Close()` | Cancel opening `context.Context` |
| Rust | `close(&self)` | `abort(&self)`, or drop last session handle (tickets and permits do not keep it open) | Drop it | None |

In Python, if `close()` fails while exiting `async with` on an `Exception`, the original exception propagates while the session failure remains observable via tickets and `close()`.

After a read session fails or is aborted (R9c, R9d), later pulls keep reporting the failure in each language's idiom: in Python, every later `anext()` raises the same error; in Go, `Next()` keeps returning `false` and `Err()` keeps returning the error; in TypeScript, an errored stream rejects every later read (below). In Rust, the `Stream` yields the error once and then ends with `None`, since a `Stream` that kept yielding the error would never end a `while let Some(..)` loop.

In TypeScript, a `ReadSession` is a `ReadableStream` with `highWaterMark: 0` that enqueues at most one record (or batch) per `pull()` (R6b, R7) and has no per-read `AbortSignal` (T8); reads on a canceled stream resolve as done (R9b), and an errored stream rejects subsequent direct `reader.read()` calls with the same error while `for await` exits on the first rejection (R9c, R9d). Disposing an open locked session via `await using` aborts it with `AbortedError` (R9d) and resolves; on a failed or aborted session, `session.cancel()` (when unlocked), `reader.cancel()` (while attached, for a reader from `session.getReader()`), `await using`, and async-iterator `return()` (for `session` and `session.values()`, including early `for await` exit) resolve instead of rejecting with the session's failure (R9), and later reads still reject with it. Because `ReadableStream` has no dequeue hook, R7 state updates when `pull()` enqueues the record for the pending read (so detaching a reader via `reader.releaseLock()` while a `pull()` is in flight and then canceling without reading again treats that enqueued record as delivered for R7 and R9).

### Catching up

`until_caught_up()` (R8) is a pull-driven view over the same `ReadSession` (or batch view, R6a) in each language's iteration idiom:

| Language | Shape (R8) |
|---|---|
| Python | `until_caught_up()`: an async iterable over the session |
| TypeScript | `untilCaughtUp()`: an `AsyncIterable` pulling directly from the session's internal pull engine |
| Go | `UntilCaughtUp()`: an `iter.Seq2` over the session's records (or batches, R6a) |
| Rust | `until_caught_up(&mut self)`: a borrowing `Stream` (with inherent `next(&mut self)`) |

In TypeScript, `untilCaughtUp()` does not wrap `getReader()` or close/cancel the `ReadableStream`: attempting to iterate `untilCaughtUp()` while `session.locked` is `true` or another `untilCaughtUp()` iterator is active fails with `TypeError` (R6c), and ending or breaking out of `untilCaughtUp()` early (`break`, `return`, or `throw`) releases its active-iterator guard without canceling or closing the session (R8b).

In Python, the batch view (R6a) is a separate `ReadBatchSession` opened with `read_batch_session()`: it takes the same options as `read_session()`, yields each non-empty `ReadBatch` whole, and has the same accessors, `until_caught_up()`, `next_event()`, and `close()`. A session yields either records or batches, never both, so a batch is never split.

In Rust, `ReadSession` and `ReadBatchSession` are single-consumer (`&mut self` for iteration, `&self` for R7 accessors) with no separate state handle (R6c) and no `close()` method (only `Drop`, R9b).

### Event iteration

Optional event iteration (R6d) exposes records (or non-empty batches, R6a) alongside heartbeats on the same `ReadSession` in each language's idiom:

| Language | Shape (R6d, optional) |
|---|---|
| Python | `next_event()`: returns `ReadEvent` (`Record` / `Batch` or `Heartbeat` carrying `tail`), or `None` on clean end |
| TypeScript | `nextEvent()`: pulls from the session's internal pull engine, returning `{ type: "record", record }` / `{ type: "batch", batch }` or `{ type: "heartbeat", tail }`, or `null` on clean end |
| Go | `NextEvent()` (or event iterator): returns the next record (or batch) or heartbeat `tail` |
| Rust | `next_event(&mut self)`: returns `Option<Result<ReadEvent, ReadError>>` (`ReadEvent::Record` / `ReadEvent::Heartbeat`) or `Option<Result<ReadBatchEvent, ReadError>>` (`ReadBatchEvent::Batch` / `ReadBatchEvent::Heartbeat`) |

In TypeScript, `nextEvent()` shares `untilCaughtUp()`'s single-consumer guard—failing with `TypeError` if used concurrently with a locked stream (`session.locked`), `untilCaughtUp()`, or another `nextEvent()` call (R6c)—and drains any item already enqueued in the `ReadableStream` queue (for example, after `reader.releaseLock()` mid-`pull()`) before pulling from the internal engine so interleaving never delivers out of order.

### Response observer and client options

`user_agent_suffix` (C7), optional `on_response` (T12), and optional `max_response_bytes` (C15) map onto each language's client and derived-handle configuration idiom:

| Language | `user_agent_suffix` (C7) | `on_response` (T12, optional) | `max_response_bytes` (C15, optional) |
|---|---|---|---|
| Python | `user_agent_suffix: str \| None` (omit inherits on derived handles; explicit `None` or `without_user_agent_suffix()` clears) | `on_response: Callable[[ResponseEvent], None] \| None` (omit inherits; explicit `None` or `without_on_response()` clears) | `max_response_bytes: int` |
| TypeScript | `userAgentSuffix` / `withUserAgentSuffix()` (`null` clears inherited suffix) | `onResponse` / `withOnResponse()` (`null` clears inherited callback) | `maxResponseBytes` |
| Go | `UserAgentSuffix string` (`""` means unset/inherit; `WithoutUserAgentSuffix()` clears on derived handles) | `OnResponse func(ResponseEvent)` (`nil` means unset/inherit; `WithoutOnResponse()` clears on derived handles) | `MaxResponseBytes int` |
| Rust | `with_user_agent_suffix` / `without_user_agent_suffix` | `with_on_response` / `without_on_response` | `max_response_bytes` |

### Timing

Optional monotonic timing callbacks (A10, R11) are opt-in observers configured on clients and derived handles (unset by default, leaving `AppendAck`, `RecordAck`, `ReadBatch`, and `SequencedRecord` unchanged) using each language's high-resolution monotonic clock so instants captured across appends and reads in the same process (and JS realm/worker in TypeScript) can be subtracted directly:

| Language | Monotonic instant type (A10, R11) | Opt-in observer shape (optional) |
|---|---|---|
| Python | `float` seconds from `time.perf_counter()` | `on_append: Callable[[AppendTimingEvent], None] \| None`, `on_read: Callable[[ReadTimingEvent], None] \| None` |
| TypeScript | `number` milliseconds from `performance.now()` (comparable within one JS realm/worker) | `onAppend?: (event: AppendTimingEvent) => void`, `onRead?: (event: ReadTimingEvent) => void` |
| Go | `time.Time` from `time.Now()` (subtracted via `Sub`, using its monotonic reading) | `OnAppend func(AppendTimingEvent)`, `OnRead func(ReadTimingEvent)` |
| Rust | `tokio::time::Instant` | `TimingConfig` with `with_on_append` / `with_on_read` (and `without_on_append` / `without_on_read` to suppress inheritance), mirroring `RetryConfig::with_on_retry`; `AppendTimingEvent` and `ReadTimingEvent` are `Clone + Send + Sync + 'static`, with `records()` backed by `Arc<[RecordTiming]>` |

### Canceling a call

Applies to unary calls and waits on a session (T8). Go `Close()` and TypeScript `close()` take no cancellation trigger.

| Language | Trigger (T8) | Effect seen by caller (T8) |
|---|---|---|
| Python | Cancel the task | Task cancellation (`CancelledError`) |
| TypeScript | The call's `AbortSignal` | `AbortedError` |
| Go | Cancel the call's `context.Context` | `AbortedError` |
| Rust | Drop the future | None (the future is dropped) |

In Go, `net/http`'s `Response.Body.Read` cannot be canceled independently without closing the response body: a Go `ReadSession` may offer no per-read cancellation (a blocked read is interrupted only by ending the session via R9d or R9b), or—if per-read cancellation is offered—allow a single in-flight transport read to complete into the session's byte buffer without decoding (R6b). In either case, Go must check buffered data before checking the T7d heartbeat deadline rather than relying on an unprioritized `select`.

### Errors

| Language | Error named `XError` (E3) | Base type (E1) | Typed server error (E2) | Wrapper cause, in addition to accessor (E5b) | Cause carried by `AbortedError` (A8c, R9d, T8; none for `client.close()`, C12) |
|---|---|---|---|---|---|
| Python | Class `XError`; `TimeoutError` does not subclass the built-in `TimeoutError` | Class `S2Error`, subclassed by every error | Subclass of `ServerError` | `__cause__` | The triggering exception (none for `abort()`) |
| TypeScript | Class `XError`, with `name === "XError"` | Class `S2Error`, subclassed by every error | Subclass of `ServerError` | `cause` | `signal.reason`, or the reason passed to `writable.abort()` / `writer.abort()` (none for `await using`) |
| Go | Struct pointer `*XError`, matched with `errors.As` | Interface `S2Error`, implemented by every error | Type that `errors.As` also matches as `*ServerError` | None (kept out of the `Unwrap` chain) | The context error, in the `Unwrap` chain so `errors.Is(err, context.Canceled)` holds |
| Rust | Variant `X` of the operation's error enum | `S2Error`, which every operation's error enum converts into | Variant of the operation's error enum carrying `ServerError` | `source()` | None |

`ServerError` exposes its optional `request_id` (E2) idiomatically: `request_id: str | None` in Python, `ServerError.requestId` (`string | undefined`) in TypeScript, `ServerError.RequestID` (`string`, empty when absent) in Go, and `ServerError.request_id` (`Option<String>`) in Rust.

In Rust, the E4 predicates are exposed on `S2Error` and the operation error enums, and `root_cause()` (E5c) is exposed on `S2Error` and `AppendError`, returning `&Self` on each; standalone single-kind errors (such as `ValidationError` and `ClientClosedError`) convert into them rather than repeating constant predicates.

### TypeScript stream adapters

`AppendSession` and `Producer` also expose `writable` (accepting `submit()` inputs) and `readable` (yielding `AppendAck` or `RecordAck`):

- **Writes.** Each write performs `submit()` (A4) in order on sink dispatch: an invalid write (A2, A5) rejects with `ValidationError` and errors `writable` while leaving the session open; a valid write reaching the sink once `closing` or `closed` fails with `SessionClosedError` (A4c), while rejections before sink dispatch retain their native Web Streams error.
- **Close and flush.** Direct `close()` and `flush()` cover completed `submit()` acceptances without inspecting `WritableStream`'s internal queue (`writer.close()` and `pipeTo()` drain queued writes natively).
- **Abort.** While `writable` is not already errored, aborting the stream (`writable.abort()` when unlocked, or `writer.abort()` through its owning writer) aborts immediately—even during a backpressured write or in-flight `writer.close()`—and resolves once teardown completes (except when racing an in-flight `writer.close()` whose sink close rejects, where Web Streams rejects the abort promise with that error).
- **Readable.** `readable` is lazy-on-access (buffering nothing until accessed, so `submit()` and `pipeTo(writable)` never leak or stall); once accessed, it yields subsequent acks in order without stalling A9 updates or capacity release, emits remaining acks before closing cleanly on a clean close or clean abort, and errors with the session's failure otherwise.

### TypeScript over `fetch`

When TypeScript uses `fetch` (C5)—including unary calls alongside `s2s` sessions:

- **Runtime-owned transport.** The runtime controls connection pooling, keep-alive, idle lifetimes, and (in browsers) `Accept-Encoding`, `User-Agent` (C7), and any transport-level HTTP retries; because browser retries are invisible to the SDK, `has_no_side_effects` and `no_side_effects` reflect SDK-initiated attempts. Accordingly, C6 response-encoding advertisement and rejection, C12 physical socket teardown, C13, R6b wire-level receive credit, and moving connections on handover (T6) hold only as far as the runtime exposes, though `client.close()` still aborts all in-flight requests and sessions and releases SDK resources. Opaque browser redirects fail with `ProtocolError` (C8).
- **Opaque network failures and `T7a`.** Where the `fetch` runtime does not expose connection-establishment boundaries or distinguish pre-send connection failures from mid-request network breaks (such as browser `fetch`'s opaque `TypeError`), `connection_timeout` (T7a) cannot be separated from `request_timeout` (T7b)—so the T7b request timeout, measured from invoking `fetch()`, bounds the entire attempt (failing per T7)—and opaque network failures are classified as `ConnectionLostError` (indefinite on side-effecting calls, never definite `ConnectError`) so the SDK does not retry them under `no_side_effects` (T2c).
- **Append sessions over `POST`.** Append sessions over `fetch` send one `POST` attempt per batch (single-in-flight per A6b), using the unary T7b `request_timeout` (through the entire response body), the unary column of T9, and T5a budget reset on each ack; `Producer` keeps packing lingering partial batches while dispatch is blocked (A5d).

## Conformance

An SDK conforms to a revision when it satisfies every rule in that revision. Each SDK's README declares the revision it targets.

- **Supported SDKs** (Python, TypeScript, Go, and Rust) target full conformance and gate revision finalization. To keep conformance verifiable:
  - Every testable rule applicable to the SDK's transports and language (excluding rules scoped solely to transports or languages the SDK does not implement, such as `A5d` and `A6b` on an `s2s`-only SDK, and optional rules the SDK chooses not to expose, such as `C15`, `T11`, `T12`, `A10`, `R6d`, and `R11`) has a test in that SDK tagged with its rule ID (such as `A6a`). When a rule has lettered sub-rules, each sub-rule is tagged individually; if the parent rule also states requirements beyond its sub-rules (such as `E2` or `T6`), the parent ID is tagged as well.
  - Any applicable testable rule lacking a tagged test counts as unmet.
  - Rules whose test cases are data-driven are defined in [`vectors/`](vectors/), and every supported SDK runs all applicable vectors through its `s2-specs` submodule. Failing any vector counts as its rule being unmet.
- **Experimental SDKs** form an open, non-enumerated tier. Each experimental SDK owns its idiomatic mapping, scope, and omissions in its own repository, may target a subset of rules and run the matching subset of [`vectors/`](vectors/) on a best-effort basis, and never blocks spec changes, vector additions, or revision finalization.
- Once a revision is finalized, any later revision lists its changed rule IDs in [Revisions](#revisions) so every SDK knows which tests to revisit.

## Revisions

- **1 (Draft).** Initial revision, in draft until validated across the supported SDK implementations.
