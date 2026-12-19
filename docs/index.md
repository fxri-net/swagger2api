---
layout: home
# 首页无正文 h1，显式给 title 避免浏览器标签出现「Swagger 转 API - Swagger 转 API」重复
title: Swagger 文档一键转 TS/JS API

heroAside:
  component: FxHeroCard

hero:
  name: Swagger 转 API
  text: Swagger 文档一键转 TS/JS API
  tagline: 基于 swagger-typescript-api 封装的 CLI 工具。从 Swagger JSON 快速生成 TypeScript / JavaScript 接口代码，多文档配置一站管理，响应结构可自定义提取。
  actions:
    - theme: brand
      text: 30 秒上手
      link: ./getting-started
    - theme: alt
      text: 完整攻略
      link: ./guide
    - theme: alt
      text: GitHub
      link: https://github.com/fxri-net/swagger2api

features:
  - icon: 🚀
    title: 快速生成
    details: 从 Swagger JSON 快速生成 TS/JS 接口代码，一行命令跑通「配置 → 生成 → 调用」。
    link: ./getting-started
    linkText: 查看快速开始
  - icon: 📁
    title: 多文档配置
    details: 一份 swagger2api.json 用 base + docs 管理多个接口文档，交互勾选或 --target / --all 精确更新。
    link: ./config
    linkText: 查看配置说明
  - icon: ⚡
    title: 一键迁移
    details: upgrade 把旧配置归一为 base + docs，直连脚本的个性化参数收敛进配置且脚本本身保留，备份、差异预览与回退齐全。
    link: ./upgrade
    linkText: 查看升级迁移
  - icon: 🎯
    title: 唯一 operationId
    details: 接口地址与请求方法拼接生成唯一 ID，可选把无路径参数的 get 转为 query 作区分，告别 _n 后缀。
    link: ./capabilities
    linkText: 查看能力说明
  - icon: 🧹
    title: 灵活裁剪
    details: 支持移除路径参数、移除地址前缀索引、替换标签、移除空组件定义，生成代码更干净。
    link: ./capabilities
    linkText: 查看裁剪选项
  - icon: 📦
    title: 响应提取
    details: AxiosResponse 返回值可转移到 raw 字段，根部字段自行声明，配合响应拦截器灵活定制。
    link: ./cli
    linkText: 查看命令参考
---

## 30 秒上手

按你的包管理器选一条安装，随后在项目目录执行：

::: code-group

```sh [pnpm]
pnpm add -g @fxri/swagger2api
```

```sh [npm]
npm install -g @fxri/swagger2api
```

```sh [yarn]
yarn global add @fxri/swagger2api
```

:::

```sh
# 首次：交互式写入配置（swagger2api.json，可随仓库提交）
npx @fxri/swagger2api init

# 之后一行生成（读配置，无参即可）
npx @fxri/swagger2api

# 接口多、单文件大：先选分组方式再生成
npx @fxri/swagger2api grouping
```

详细步骤见[快速开始](./getting-started)。

## 解决什么痛点

| 痛点 | 本工具的做法 |
| --- | --- |
| 后端 Swagger 文档到手，接口代码要手写 | 一行命令从 Swagger JSON 生成 TS/JS 接口文件，含请求方法与类型定义 |
| 多个项目的接口配置散落，更新要挨个跑 | 每个应用目录一份 swagger2api.json，多文档勾选或 --target / --all 更新 |
| 重名接口被加 _n 后缀，调用方看着懵 | 地址 + 请求方法拼接唯一 operationId，从源头避免重名 |
| 旧配置与分文档脚本难维护 | upgrade 一键迁移为 base + docs，脚本参数收敛进配置且脚本保留 |
| 接口太多、单文件太大、IDE 卡顿 | 分组输出按标签 / 路径段 / 规则拆成多文件，聚合入口与调用形态不变 |

## 文档索引

| 文档 | 适合谁 |
| --- | --- |
| [快速开始](./getting-started) | 第一次接触，想 30 秒跑起来 |
| [完整攻略](./guide) | 日常使用：三种模式、响应提取、配置文件 |
| [CLI 参考](./cli) | 查命令、参数、默认值 |
| [配置参考](./config) | 查配置结构、字段与取值 |
| [能力总览](./capabilities) | 查能力清单、输出与退出码 |
| [一键迁移](./upgrade) | 旧配置与脚本参数收敛 |
| [常见问题](./faq) | 遇到问题先来这里找 |
| [更新日志](./changelog) | 查版本变化与升级说明 |

## 环境要求

- Node.js >= 18.12.0

## 相关链接

- [npm 包页面](https://www.npmjs.com/package/@fxri/swagger2api)
- [GitHub 仓库](https://github.com/fxri-net/swagger2api)
- [Gitee 仓库](https://gitee.com/fxri/swagger2api)
