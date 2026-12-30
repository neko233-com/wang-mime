# wang-mime

[English](README.md) | 简体中文

纯 Wang 文件扩展名 ↔ MIME 类型映射与文本类型判断。

## API

- `TypeOf(ext) -> string`（去前导点、大小写不敏感；未知返回 `application/octet-stream`）
- `ExtOf(mime) -> string`（未知返回 `""`）
- `IsText(mime) -> bool`

## 依赖示例

```toml
[dependencies]
Mime = { git = "https://github.com/neko233-com/wang-mime", branch = "main" }
```

## 测试

```bash
CWANG=0 wang test tests/Mime.test.wang
CWANG=0 wang test --native tests/Mime.test.wang
```

0.2：MediaType(raw) 校验最多4096字节的可打印ASCII媒体类型及简单参数（不支持转义），返回小写基础类型或空串；ExtOf/IsText 使用同一校验，CSV 映射 text/csv。此库不做内容嗅探或安全授权。
