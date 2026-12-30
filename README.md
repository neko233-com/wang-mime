# wang-mime

English | [简体中文](README-CN.md)

File extension ↔ MIME type mapping and text classification in pure Wang.

## API

- `TypeOf(ext) -> string` (strips leading dot, case-insensitive; unknown → `application/octet-stream`)
- `ExtOf(mime) -> string` (unknown → `""`)
- `IsText(mime) -> bool`

## Dependency example

```toml
[dependencies]
Mime = { git = "https://github.com/neko233-com/wang-mime", branch = "main" }
```

## Test

```bash
CWANG=0 wang test tests/Mime.test.wang
CWANG=0 wang test --native tests/Mime.test.wang
```

0.2: `MediaType(raw)` returns lowercase base type, or empty on invalid/unsupported printable-ASCII media type (max4096 bytes; simple token or quoted parameters, no escapes). `ExtOf` and `IsText` use this check; `+json`/`+xml` are textual classifications. CSV maps to text/csv. Extension lookup is not content validation. Use exact reviewed main commit lock.
