<p align="center">
  <img src="./docs/public/logo.png" width="128" alt="Swagger 转 API">
</p>

# Swagger 转 API

[![CI](https://github.com/fxri-net/swagger2api/actions/workflows/ci.yml/badge.svg)](https://github.com/fxri-net/swagger2api/actions/workflows/ci.yml)
[![npm version](https://img.shields.io/npm/v/@fxri/swagger2api)](https://www.npmjs.com/package/@fxri/swagger2api)
[![Node](https://img.shields.io/badge/node-%E2%89%A518.12-brightgreen)](./docs/getting-started.md#安装)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](./LICENSE)
[![文档站](https://img.shields.io/badge/docs-fxri--net.github.io%2Fswagger2api-blueviolet)](https://fxri-net.github.io/swagger2api/)

> 国内网络建议优先 [Gitee 镜像](https://gitee.com/fxri/swagger2api)（与 GitHub 同源同步）；问题反馈走 [GitHub Issues](https://github.com/fxri-net/swagger2api/issues) 或 [Gitee Issues](https://gitee.com/fxri/swagger2api/issues)。

基于 [swagger-typescript-api](https://github.com/acacode/swagger-typescript-api) 封装的 CLI 工具：Swagger 文档一键转 TS/JS 格式的 API 文件。

后端给到 Swagger 文档，接口代码还要照着手写；接口一多重名 `_n` 后缀满屏；多个项目的接口配置散落各处，更新要挨个跑命令。本工具把这些沉淀为**一行命令**：配置落盘可复用，生成静默无感，调用即取即用。

- **多文档配置**：每个应用目录一份 `swagger2api.json`，`base` + `docs` 管理多个接口文档，交互勾选或 `--target` / `--all` 更新（[怎么玩？](./docs/guide.md#多文档)）
- **唯一 operationId**：接口地址 + 请求方法拼接，从源头告别 `_n` 重名后缀（[拼接规则](./docs/guide.md#唯一-operationid-拼接规则)）
- **不懂生成的代码也能用**：接口文件含请求方法与类型定义，导入即调；参数全部有默认值，交互引导填写（[30 秒上手](./docs/getting-started.md)）

## 🚀 30 秒上手

```bash
# 1. 首次：交互式写入 swagger2api.json（团队共享，可提交）
pnpm dlx @fxri/swagger2api init

# 2. 之后一行生成：读取配置，无参即可；换人 clone 仓库后同样两条命令
pnpm dlx @fxri/swagger2api

# 提交前可校验产物是否与当前配置一致
pnpm dlx @fxri/swagger2api --check
```

接口规模大时，先 `swagger2api grouping` 选择分组方式，再生成即可输出多文件 + 单一出口，详见[完整攻略 · 分组输出](./docs/guide.md#分组输出)。

首次接入、迁移旧配置、调整产物结构或配置分层与环境变量排障时，可让 AI 读取包内技能：`pnpm exec swagger2api skill --print`；日常生成与 `--check` 不需要加载。

```typescript
import { Api } from "./src/api/index"

/** 请求器 */
export const request = new Api()
request.getUsers().then((res) => console.log(res))
```

完整步骤见 [快速开始](./docs/getting-started.md)。

## 🛠 常用命令

| 命令 | 用途 |
| --- | --- |
| `swagger2api` | 按最近的配置生成接口产物 |
| `swagger2api --dry-run --json` | 只输出分组、桶与分片报表，不写产物 |
| `swagger2api --check --json` | 校验产物是否与配置一致（缺失、不一致或多余） |
| `swagger2api init` | 交互生成配置，或 `--from-script` 从既有脚本迁移 |
| `swagger2api grouping` | 查看分组分布并写入分组配置 |
| `swagger2api config status` | 查看配置分层、环境变量覆盖与生效结果 |
| `swagger2api surface --out` 或 `swagger2api surface --compare` | 记录接口面基线或与基线比对 |
| `swagger2api inspect --dir <目录>` | 只读审计产物布局（模块体量、分片余量与固定产物） |
| `swagger2api prune --dir <目录> --yes` | 清理废弃目录中的生成物（默认只列） |
| `swagger2api skill --json` | 定位包内 AI 技能入口与参考索引 |
| `swagger2api capabilities --json` | 输出命令、配置项、退出码与技能参考 |
| `swagger2api --version` | 输出版本号 |

完整参数与退出码见[能力总览](./docs/capabilities.md)与 [CLI 参考](./docs/cli.md)。

## ✨ 能力矩阵

| 能力 | 适用场景 | 文档 |
| --- | --- | --- |
| 快速生成 | 从 Swagger JSON 生成 TS/JS 接口文件，含请求方法与类型定义 | [快速开始](./docs/getting-started.md) |
| 多文档配置 | 一份 `swagger2api.json` 用 `base` + `docs` 声明多个文档，交互勾选或 `--target` / `--all` 更新 | [配置参考 · 基本结构](./docs/config.md#基本结构) |
| 一键迁移 | 旧配置归一为 `base` + `docs`，直连脚本的个性化参数收敛进配置且保留脚本本身，支持差异预览、备份与回退 | [一键迁移](./docs/upgrade.md) |
| 分层配置与向导 | `swagger2api.json` 项目 / 个人 / 全局三层合并，本地层按文档 `id` 覆盖，`config status` 排障 | [配置参考](./docs/config.md#分层配置) |
| 分组输出 | 大文档按规则 / tag / 路径段拆分为多文件，聚合入口保持单一出口 | [完整攻略](./docs/guide.md#分组输出) |
| 唯一 operationId | 接口地址 + 请求方法拼接唯一 ID，可选 get 转 query 作区分 | [完整攻略](./docs/guide.md#唯一-operationid-拼接规则) |
| 灵活裁剪 | 移除路径参数 / 前缀索引、替换标签、移除空组件定义 | [配置参考](./docs/config.md) |
| 响应提取 | AxiosResponse 转移到 raw 字段，根部字段自行声明 | [完整攻略](./docs/guide.md#提取响应--extract-response-raw-err) |
| 类型检查接管 | 需要项目类型检查覆盖生成物时剥离 `// @ts-nocheck` | [配置参考](./docs/config.md) |
| 接口面基线 | 提取产物的接口与类型，跨工具版本迁移时比对增删 | [CLI 参考](./docs/cli.md) |
| STA 参数透传 | swagger-typescript-api 原生参数全量可用 | [CLI 参考](./docs/cli.md) |

## 📚 文档

| 文档 | 适合谁 |
| --- | --- |
| [快速开始](./docs/getting-started.md) | 第一次接触，想 30 秒跑起来 |
| [完整攻略](./docs/guide.md) | 日常使用：使用模式、响应提取、配置文件 |
| [CLI 参考](./docs/cli.md) | 查命令、参数、默认值 |
| [一键迁移](./docs/upgrade.md) | 旧配置、旧脚本升级到 base + docs |
| [能力总览](./docs/capabilities.md) | 查命令清单、结构化输出与退出码 |
| [常见问题](./docs/faq.md) | 遇到问题先来这里找 |
| [完整文档站](https://fxri-net.github.io/swagger2api/) | 在线阅读体验 |

## 📦 安装

```bash
pnpm add -D @fxri/swagger2api   # 项目依赖（团队推荐，版本随仓库锁定）
pnpm i -g @fxri/swagger2api     # 全局（个人多项目推荐）
pnpm dlx @fxri/swagger2api      # 不安装临时执行
```

npm / yarn 用户、同名工具冲突说明见 [新手指南 · 安装](./docs/getting-started.md#安装)。

## 📁 多文档配置

每个前端应用目录一份 `swagger2api.json`：`base` 写公共口径，`docs` 逐项声明输入与输出。

```json
{
  "base": { "output": { "mode": "grouped" } },
  "docs": [
    { "id": "base", "source": "https://example.com/base/v3/api-docs", "output": "./src/api/base" },
    { "id": "lc", "source": "./swagger/lc.json", "output": "./src/api/lc" }
  ]
}
```

```bash
swagger2api --target base   # 只更新指定文档
swagger2api --all           # 非交互环境更新全部文档
```

交互环境下运行 `swagger2api` 会列出文档供勾选，默认全不选。旧配置与直连 `swagger2api` 的脚本可用 `swagger2api upgrade` 一键迁移：只收敛参数、不增删脚本，详见[一键迁移](./docs/upgrade.md)。

## ⚙️ 环境要求

- Node.js >= 18.12.0

## 🛠️ 开发约定

验收统一执行 `pnpm verify`：步骤清单的唯一真源在 `scripts/verify.mjs`，本地与 CI 共用同一份；构建、调试与提交规则见 [AGENTS.md](./AGENTS.md)。接入方回归用 `scripts/business-validate.mjs`；工具升级的同源双产物比对用 `scripts/product-contrast.mjs`（清单与报告含本机路径，不入库）。

## 📄 版权信息

作者：唐启云 <tqy@fxri.net>

出品：方弦研究所

版权：Copyright © 2025-2026 唐启云. All rights reserved.

网站：[方弦研究信息网](https://fxri.net:444/)

协议：[MIT License](./LICENSE)

商标："方弦®"为第42类注册商标（注册号89648411），本开源许可不授予商标使用权，详见 [TRADEMARK.md](./TRADEMARK.md)

> 方弦研究所为唐启云个人项目品牌与出品方，非独立法人实体；本软件著作权归唐启云所有。
