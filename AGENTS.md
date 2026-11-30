## Local Conventions

- PR title + description become the squashed commit message at merge time; use conventional commit format.

## Source-of-Truth Boundaries

Keep server/API contracts and SDK requirements cleanly separated so they cannot drift:

- **`s2/v1/openapi.json`:** Generated from `s2-streamstore/s2` `main` (`cargo run --locked -p s2-lite --features utoipa --bin openapi`); never hand-edit.
- **`s2/v1/s2.proto`, `s2/v1/error-codes.json`:** Authoritative protobuf API and error-code contracts (alongside `openapi.json` and `s2.dev/docs`).
- **`s2/v1/s2s.md`:** Plain-language `s2s` session wire protocol embedded in public Mintlify docs; omit internal spec references, SDK jargon, client retry advice, and semantics owned by `s2.proto`, `openapi.json`, or `s2.dev/docs`.
- **`sdk/spec.md`:** Normative SDK requirements only; avoid restating server behavior or API defaults unless an SDK relies on them, and keep `## Server guarantees` to minimal invariants linked to their source.
- **`sdk/rationale.md`:** Informative design reasoning, trade-offs, cross-SDK notes, and server-rollout context; never normative rules, permissions, or exceptions missing from `sdk/spec.md`.
- **`sdk/vectors/`:** Shared cross-SDK conformance vectors (Python, TypeScript, Go, Rust) aligned with `sdk/spec.md`, covering `2⁵³ − 1` boundaries (`D4`/`D5`) and sleep-free synchronization.

## Cross-Cutting Changes

- Fix server edge cases in the authoritative server/API spec first, and update `sdk/spec.md` `## Server guarantees` only if an SDK-relied invariant changed.
- Keep rule IDs in sync across `sdk/spec.md`, `sdk/rationale.md`, and `sdk/vectors/` (and never renumber or reuse finalized IDs).
