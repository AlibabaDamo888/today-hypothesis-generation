# today-hypothesis-generation

```yaml
skill: hypothesis-generation
repo: https://github.com/AlibabaDamo888/today-hypothesis-generation
for: Today (todayai.cn) local skill
category: academic
what: "把想不清的科研问题变成可检验假设：证据边界内的科学问题、竞争解释、因果/相关主张、判别实验与预注册分析计划。"
use_when:
  - "把模糊现象收窄成可测假设"
  - "定 competing hypotheses"
  - "写预注册的分析计划"
not_for:
  - "已有明确假设只要做统计（用统计工具）"
  - "写申请书全文"
triggers:
  - "怎么把这个问题变成假设"
  - "几个竞争解释"
  - "帮我设计判别实验"
skill_path: ~/.today/skills/user/hypothesis-generation/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-hypothesis-generation.git ~/.today/skills/user/hypothesis-generation
commands:
  - "读 references/upstream-skill.md 的完整流程（K-Dense-AI/scientific-agent-skills）"
input: "现象/问题 + 已知证据"
output: "假设表：预测、判别实验、反驳条件"
runtime: "纯提示词（必要的数据查询可联网）"
upstream: https://github.com/K-Dense-AI/scientific-agent-skills
upstream_stars: "61,987"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)（2026-12-28：61,987 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-hypothesis-generation.git ~/.today/skills/user/hypothesis-generation
```

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词，无本地脚本；YAML 摘要已校验可解析。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)

## 许可证

MIT，见 `LICENSE`。
