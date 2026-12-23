---
"@fxri/swagger2api": patch
---

- 修复：二进制下载等 `OTHER` 类响应补齐 `format: "blob"`，避免 axios 按默认 JSON 解析破坏文件内容
