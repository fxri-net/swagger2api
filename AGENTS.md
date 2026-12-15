# AGENTS.md — 本仓库 AI 协作规则

适用于任何 AI 编码工具在本仓库内开发。本文件随 git 分发，换人、换电脑、换工具均生效；本规则只约束本仓库的开发过程，不适用于发布后使用该工具的用户项目。

## 能力变更三方真实一致（实现 / 文档 / 技能，强制质量门）

任何影响对外行为的变更——新增 / 修改 / 删除命令、参数、生成结果、错误口径与文档中对其的结构性描述——在任务归档前必须完成三方复核，与 `toolkit task check` 同为不可绕过的质量门：

1. **实现**：代码实际行为、单元测试与 CLI 帮助三者一致；测试不得复刻被测实现的逻辑。
2. **文档**：`README.md` 与 `docs/` 手写页逐篇过触达面（生成物只核对镜像结果与源一致）；确认无触达的内容须在对话中明确说明，不得静默跳过。
3. **技能**：`skills/fxri-swagger2api/` 的 SKILL.md 与 references 同步新能力 / 新流程；版本写在 frontmatter `metadata.version` 与正文首部两处且一致，内容变更时同步递增，机械真源为全局 `@fxri/toolkit` 的 `skill lint` / `skill bump`。
4. **变更集**：影响对外行为的改动必须在 `.changeset/` 新建变更集，标注 patch / minor / major，条目逐条以 `- 类型：描述` 书写。

机械校验只做可稳定检出的部分：文档相对链接可达；触及 `src/` 或 `docs/`（`docs/changelog.md` 除外）的改动必须存在新增变更集。语义一致性靠任务走查清单，不写脆弱的正则断言。

## 验收方式

- 跑 `pnpm verify`——聚合门禁，步骤定义在 `scripts/verify.mjs`，本地与 CI 共用同一份清单，禁止在本文或 CI 配置里另写步骤枚举；任一步失败即不得交付。
- 验收与提交须串联失败即止：`pnpm verify` 与 `git commit` 之间用 `&&` 串联或分步执行，禁止用 `;`；门禁失败后不得提交。
- 验证有上限：同一改动提交前跑一次 `pnpm verify` 即可，失败则修复后重跑全量、通过后不再重复；已确认通过的检查不因再次被询问而重跑。
- 接入方仓库验证：`node scripts/business-validate.mjs --manifest <清单> --generate --build --smoke`；脚本用本仓 `dist/cli.js` 代替已发布 CLI，在临时 worktree 内执行，清单与报告不入库（`scripts/business-*.local.json`）。
- 工具升级的同源双产物比对：`node scripts/product-contrast.mjs --manifest scripts/business-contrast.local.json`；同一份 swagger 快照分别用旧版与当前 CLI 生成，比对导出契约与业务调用点，P0 非 0 即失败。旧 CLI 与两份产物都落在系统临时目录，不修改接入方仓库；清单与报告按 `scripts/business-*.local*.json` 忽略。
- `toolkit task check` 的 error 与 warn 均为 0。
- 开发与 CI 工具链保持 node 20（`.node-version` / `.ci/toolchain.json`），发布产物的运行时下限为 node 18.12，由 `engines`、构建 target 与 node18 运行时作业保证；构建工具 `tsup` 选用声明支持 node 18 及以上的 8.x 线，与开发版本保持一致。
- CI 脚本只使用 Node 内置能力或 `.ci/toolchain.json` 已声明的 `system` 命令：GitHub runner 工具齐全、GitLab 镜像按声明精简，未声明的系统命令只会在 GitLab 侧暴露；新增系统命令须在两侧都验证。
- 复核发现遗漏必须当场回补，不允许「下次再说」。

## 协作流程约束

- 涉及代码 / 文件改动时先输出结构化实施方案（目标 / 实施步骤 / 影响范围 / 验证与回滚）；方案定稿并命中开工词后才执行，「可以 / 定稿 / 落档 / 继续评估」不等于开工；明确指向单个文件或单条命令的微操作属对象级授权。
- 任务管理走 `@fxri/toolkit` 的 fxri-* 技能；任务收尾按「归档 → 验收 → 提交」执行，验收晚于归档。
- 代码注释只保留描述最终逻辑的必要注释，不留过程性解释。
- 仓库内引用用仓库根相对路径，不写本机绝对路径；归档时归一为占位形式。
- 任务档与归档做隐私归一：接入方仓库名统一写作「接入方 A~E」，不写本机绝对路径、凭据与内网地址；内部工具仓名（如 playbook、moire、toolkit）保留原文。含凭据的 source 属于接入方项目层，本仓文档、日志与报告都不记录其地址与账号。
- 生成与校验一律取线上真源（配置里的 `source`）；源站偶发失败时重试，不以临时快照代替真源结果。确需离线验证时先说明原因并取得用户同意，不得把快照结论当成真源结论。
- 提交信息遵循 `.trae/rules/git-commit-message.md`：全中文标题、`类型：描述` 全角冒号、祈使句、30 汉字内。
- 降级不静默：用户显式传入的值无法采纳时，可继续则 stderr 告警说明「忽略了什么、回落到什么」，不可继续则报错并以非 0 退出码终止。

## 本仓发版入口与派生

本节是本仓发版流程的唯一声明面：通用技能与外部工具按此读取入口，不在别处写死命令。

- 发版入口：`pnpm changelog:version`（聚合脚本，内部完成版本递增与变更集消费）。
- 派生同步：`pnpm sync:changelog-doc` 同步更新日志镜像页，须与 `CHANGELOG.md` 同批提交。
- 发布：`pnpm release` 仅含 `build && publish`，不得跳过门禁直接执行。

## 本仓库能力自举

- 开发时直接读仓库内 `skills/fxri-swagger2api/`，不依赖全局技能安装；首次接入、迁移配置或调整产物结构时按该技能执行。
- CLI 用 `node dist/cli.js ...` 直调本仓产物；改 `src/` 后先 `pnpm build:debug` 再验证。
- 技能规范与版本递增的机械真源是全局 `@fxri/toolkit` 的 `skill lint` / `skill bump`；
  本仓门禁只做「打包带上技能、入口能被定位」的硬断言，不复制命名、篇幅与版本规则。
