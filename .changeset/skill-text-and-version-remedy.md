---
"@fxri/swagger2api": patch
---

- 修改：技能 references 中的源码文件名改为角色表述，避免安装后无法解析的源码仓引用
- 修改：技能版本口径改为先跑 `toolkit skill status --session`，重读落后技能即可继续
- 修改：技能描述的边界改为「不适用于：」列表式写法，与技能写作规范一致
