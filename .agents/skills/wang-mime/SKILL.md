---
name: wang-mime
description: "Map file extensions to MIME types and classify text safely."
---

<!-- wang-library-agent-skill:v1 -->
# wang-mime

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-mime`, manifest version `0.2.0`, entry `src/Mime.wang`.
- Source revision: `3633bc383cfd54f868f1a57a00f727756013a42d` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Mime.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `Mime = { git = "https://github.com/neko233-com/wang-mime", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import Mime;`. Do not silently update an existing lock.

## Choose the API

`TypeOf`, `ExtOf`, `IsText`

- Use TypeOf with extension only and handle unknown octet-stream; compare ExtOf fallback and actual content separately.

## Boundaries

- Extension is not content sniffing, authorization, or upload safety validation.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Mime.test.wang`.
- Example from repo root: `CWANG=0 wang test tests/Mime.test.wang --strict -j 1` and `CWANG=0 wang test tests/Mime.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

## Current scope

0.2 uses PascalCase `Mime`; `MediaType` validates printable ASCII token/type and simple token or quoted parameters, max4096 raw bytes. Escapes/extended parameter grammar outside subset refuse. `IsText` includes +json/+xml; CSV maps text/csv. Extension mapping is not sniffing. Mac CWANG=0 f8303 primary check and 2/2 tests; no new native proof.
