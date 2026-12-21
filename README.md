# rattle-json

Strict **RFC 8259 JSON** parser, escape-safe serializer, and **RFC 8785 Canonical JSON (JCS)** library for the [Rattle](https://github.com/anthropics/rattle) programming language (`x86_64-linux`).

## Features

- **Exact 64-bit Integer Preservation (`JsonNumber`)** — Preserves full `u64` / `i64` precision for financial ledger amounts and order IDs without IEEE-754 53-bit truncation.
- **Full Unicode & Escape Safety (`parser` / `writer`)** — Decodes `\uXXXX` and UTF-16 surrogate pairs (`\uD83D\uDE80`), rejects unescaped control characters and leading-zero numbers, and enforces `MAX_NESTING_DEPTH = 128`.
- **RFC 8785 Canonical JSON (`to_canonical_string`)** — UTF-16 code-unit lexicographic property ordering for deterministic cryptographic payload signing.

## Bazel Usage

```python
bazel_dep(name = "rattle_json", version = "0.1.0")
git_override(
    module_name = "rattle_json",
    remote = "https://github.com/PraxisGrove/rattle-json.git",
    commit = "<COMMIT_SHA>",
)
```

## License

Apache-2.0
