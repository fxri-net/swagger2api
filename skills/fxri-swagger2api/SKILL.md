---
name: fxri-swagger2api
description: swagger2api 接入与产物治理：把 Swagger 文档转成可提交的 TS 与 JS 接口产物，并负责校验、审计与清理同源产物（由同一份配置生成的产物）。只在首次接入、迁移旧配置、调整产物结构，以及配置分层与环境变量排障时加载；日常生成与 `--check` 直接执行命令即可，不需要加载。进入后按首屏分诊取用，读完入口拿到命令与下一步即可退出，不要求通读 references。不适用于：一般 TypeScript 写法、axios 用法与接口文档写作等不涉及本工具的周边主题。
license: MIT
metadata:
  version: "1.3.12"
  tier: optional
  author: fxri
  source: https://github.com/fxri-net/swagger2api
---

# swagger2api

> 本技能版本 1.3.12（随 @fxri/swagger2api 分发）。被问版本时即报此值（不读磁盘、不跑 CLI）；与已安装依赖的技能版本不一致时，先跑 `toolkit skill status --session`，重读落后技能即可继续；用户仍选择开新会话时再开。

一句话：把 Swagger 文档转成可提交的 TS 与 JS 接口产物，并负责校验、审计与清理同源产物（由同一份配置生成的产物）。日常生成与 `--check` 直接执行命令，不需要加载本技能。

## 分诊

| 我在做什么 | 读哪节 |
| --- | --- |
| 首次接入、写最小配置 | 本页「最短路径」，细节见 `references/recipes.md` |
| 旧配置或旧脚本迁移 | `references/migration.md` |
| 调整产物结构、分组布局与阈值 | `references/output.md` 与 `references/config.md` |
| 生成或校验报错、配置不生效 | `references/troubleshooting.md` |
| 查 CLI 参数、JSON 契约与退出码 | `references/cli.md` |
| 查某条命令的用途与示例 | `references/capabilities.md` |

读完本页拿到命令与下一步即可退出，不要求通读 references。

## 能力地图

| 场景 | 命令（能力 ID） | 下一步 |
| --- | --- | --- |
| 按配置生成接口产物 | `swagger2api`（`generate`） | `check` |
| 只看分组规划 | `swagger2api --dry-run --json`（`preview`） | `generate` |
| 提交前校验产物 | `swagger2api --check --json`（`check`） | `prune` 或重新生成 |
| 清理废弃目录 | `swagger2api prune --dir <目录> --json`（`prune`） | `check` |
| 审计产物布局 | `swagger2api inspect --dir <目录> --json`（`inspect`） | `preview` |
| 首次接入 | `swagger2api init`（`init`） | `generate` |
| 旧配置或旧脚本迁移 | `swagger2api upgrade --dry-run`（`upgrade`） | `generate` |
| 分组向导 | `swagger2api grouping --target <id>`（`grouping`） | `preview` |
| 配置分层与环境变量排障 | `swagger2api config status --json`（`config-status`） | `generate` |
| 记录接口面基线（从产物提取的接口与类型清单快照） | `swagger2api surface --out <文件>` 或 `swagger2api surface --compare <文件>`（`surface`） | `check` |
| 能力自描述 | `swagger2api capabilities --json`（`capabilities`） | `generate` |
| 技能定位 | `swagger2api skill --json`（`skill`） | `capabilities` |
| 版本记录 | `swagger2api --version`（`version`） | `capabilities` |

逐命令的参数、输出形态与模式见 `references/capabilities.md`。

## 不要用

- 不要用 `output.clean` 清理混放手写文件的目录；用 `prune --dir` 只删生成物。
- 不要手改生成物或复用生成横幅；需要去掉 `@ts-nocheck` 时用 `typeCheck: "enforce"`。
- 每个应用目录只维护一份 `swagger2api.json`；同一配置内文档输出目录不得重叠，违反时以退出码 2 结束且不落盘。
- 不要在 AI 与 CI 环境里依赖交互选择：显式传 `--target <id[,id]>` 或 `--all`，否则多文档以退出码 2 结束。

## 最短路径

1. **生成**：写最小 `swagger2api.json`（含 `base` 与 `docs`，其中 `docs[].source` 与 `docs[].output` 必填），执行 `swagger2api --config swagger2api.json`；多文档用 `--target` 或 `--all`，产物结构要变时先 `--dry-run --json`。
2. **校验**：生成后必须跑 `swagger2api --check --json`，要求 `ok: true`；失败不改产物，按 `actions` 处理。
3. **清理**：产物多余或目录废弃时先 `prune --json` 预览，经用户确认后加 `--yes`。

## 安全约束

- 手写文件不含生成横幅，不会被清理；同名冲突会终止生成并提示。
- 破坏性命令默认只列：`prune` 必须用户确认后才加 `--yes`，AI 不自行追加。
- 输出目录为仓库根、配置目录或其祖先时拒绝清理。
- 配置与示例不写本机绝对路径、令牌或私网地址。
