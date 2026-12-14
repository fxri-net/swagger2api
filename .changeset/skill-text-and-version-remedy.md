---
"@fxri/swagger2api": patch
---

- 修改：技能 references 中的源码文件名改为角色表述，避免安装后无法解析的源码仓引用
- 修改：技能版本口径改为先跑 `toolkit skill status --session`，重读落后技能即可继续
