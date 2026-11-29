# trajectory-to-benchmark

从真实 agent 使用轨迹中的能力缺口，提取、构建和迭代高价值 benchmark 任务的中文技能。

## 核心流程

找真实缺口 → 切完整任务 → 还原环境 → 设计 oracle 与 verifier → 干净上下文试跑 → 查轨迹迭代。

先做好一道题，再扩展为题集。区分模型能力不足与上下文缺失；用领域价值和评测证据判断质量，不以运行时长或失败率作为唯一目标。

## 文件

- [SKILL.md](SKILL.md)：技能入口，包含候选筛选、任务切片、环境复原、评分设计、试跑诊断和内部 OOD 评测指导。
- [构题工作记录模板](references/task-record.md)：记录来源、规格、评分、试跑与交付判定。

## 使用

将本仓库克隆到 Codex 技能目录中的 `trajectory-to-benchmark` 文件夹，例如：

```sh
git clone https://github.com/Coconut28/trajectory-to-benchmark.git ~/.codex/skills/trajectory-to-benchmark
```

在支持技能发现的客户端中重新加载技能后，可调用：

```text
使用 $trajectory-to-benchmark，分析我指定的 agent 轨迹，先筛选值得构题的能力缺口，并给出证据与任务切片建议。
```

也可仅提供建议文本以提炼方法，或提供现成任务以审查 oracle、verifier 和试跑方案。只有具备实际轨迹、环境与运行结果时，才报告已验证的结论。

## 来源与验证范围

根据用户提供的一位 senior researcher 关于从真实 agent 轨迹构建 benchmark 的建议整理，并补充可操作的记录与评测约束。原建议未提供作者姓名及公开链接，因此不作额外署名推断。

技能已通过 `skill-creator` 的格式检查；尚未使用真实轨迹进行端到端构题验证。
