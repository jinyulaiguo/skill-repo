# 01.prompt — Prompt Designer & Evaluator Skill Suite

本目录包含面向 Prompt 与 Agent System Prompt 工程化设计的双 Skill 体系（`designer` 与 `evaluator`），以及两者共享的方法论与规范基线（`shared/`）。

## 架构概览

```text
┌──────────────────────┐       ┌──────────────────────┐
│  designer/SKILL.md   │       │  evaluator/SKILL.md  │
│  (Prompt 工程化设计) │       │  (Prompt 审计与评估) │
└──────────┬───────────┘       └──────────┬───────────┘
           │                              │
           └──────────────┬───────────────┘
                          ▼
┌─────────────────────────────────────────────────────┐
│               shared/ (共享规范与方法论)            │
└─────────────────────────────────────────────────────┘
```

## 文件职责清单

| 文件路径 | 核心职责（英文文档内容定位） |
| :--- | :--- |
| [designer/SKILL.md](designer/SKILL.md) | Prompt Designer 核心定义：触发条件、6 阶段工作流、动态需求收集、输出规范与运行规则 |
| [evaluator/SKILL.md](evaluator/SKILL.md) | Prompt Evaluator 核心定义：触发条件、6 阶段诊断流、8 类缺陷体系、证据链与评估报告规范 |
| [shared/specification.md](shared/specification.md) | 顶层设计规范：核心公理、能力内化原则、规范条目的元结构与基本边界 |
| [shared/task-modeling.md](shared/task-modeling.md) | 10 维度任务对象模型（Task Object Model）及按需建模规则 |
| [shared/design-decision.md](shared/design-decision.md) | 信息承载位置决策机制（Prompt / Context / RAG / Schema / Code / Runtime） |
| [shared/context-and-constraint.md](shared/context-and-constraint.md) | 上下文组织、结构化分隔、长上下文布局与约束表达原则 |
| [shared/autonomy-and-runtime.md](shared/autonomy-and-runtime.md) | 任务自主权分级（受约束 / 半开放 / 开放）与 Runtime 边界反模式 |
| [shared/model-adaptation.md](shared/model-adaptation.md) | 默认通用原则 + OpenAI / Anthropic / Google 最新模型适配卡片（按代际标注，独立更新） |
| [shared/terminology.md](shared/terminology.md) | 两个 Skill 共享的核心术语与状态定义（如 `Confirmed` / `Potential` / `Untested`） |
