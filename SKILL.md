---
name: hypothesis-generation
description: "把想不清的科研问题变成可检验假设：证据边界内的科学问题、竞争解释、因果/相关主张、判别实验与预注册分析计划。用户说「怎么把这个问题变成假设」时用。"
metadata:
  version: "today.1"
  today:
    category: academic
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# hypothesis-generation（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：把模糊现象收窄成可测假设
- **用**：定 competing hypotheses
- **用**：写预注册的分析计划
- **不用**：已有明确假设只要做统计（用统计工具）
- **不用**：写申请书全文

## 怎么做

1. 写清观察到的现象与已知。
2. 列 2–3 个竞争假设（含零假设/替代解释）。
3. 每个假设写：预测什么、怎么测、什么结果算反驳、判定标准与样本量考虑（定性即可）。

## 规则

- 分清因果与相关；不确定不装确定。
