---
owner: 唐启云
status: 搁置
created: 20261203
updated: 20261203
completed: ''
depends_on: []
scope: common
---

# 补齐 task verify 依赖的检查脚本与测试

> 计划位置：待排期；前置：无；后继：无
> 计划：20261203-1f51d22ba6cb
> 需求来源：用户要求先记录本仓任务级验收的已知缺口，供以后处理
> 用户原话：未开工（搁置，待排期）
> 意图判定：执行

## 搁置

- 搁置原因：用户要求先记录、迟点再做
- 重启条件：下次整理本仓任务区或补齐任务级验收时
- 进度锚点：尚未开始
- 搁置日期：2026-12-03

## 背景

本仓 `task verify` 依赖 toolkit 的 `scripts/check-consistency.mjs` 与 `vitest`，本仓缺少前者（`vitest` 已有），任务级验收部分步骤无法运行；当前用项目 `verify` + 手工提交兜底。

证据：本仓 `scripts/` 下无 `check-consistency.mjs`；`package.json` 已声明 `vitest`；基线 `task check` 为 0 error（既有 187 项归档告警与本任务无关）。

## 实施方案

待排期。

## 影响范围

- 验收脚本：`scripts/check-consistency.mjs` 待补齐，暂不涉及业务代码
- 文档触达：无
- 规范面：能力自身 无触达（仅记录任务档）；文档 无触达；技能 无触达；变更集 无触达；规则锚点 无触达；概念 无触达；载体 无触达

## 验证方式

- 补齐后运行 `task verify <任务键>`，任务级验收各步骤可完整运行
- 项目自身 `node scripts/verify.mjs` 保持通过

## 回滚

单提交回退。

## 完成情况

- 未开工，转出搁置后再补
