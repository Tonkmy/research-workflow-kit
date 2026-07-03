# Research Workflow Kit

一套从 `rdbp_face` 项目中提炼出来的个人科研推进 agent 工作流。它适合已经有工程基础和初步实验、但还没有完成文献定位、novelty 裁决、评估协议升级和投稿规划的项目。

这个仓库不是自动化框架，而是一组可直接复制给 Codex/agent 的工作方法、启动 prompt 和验收纪律。核心思路是：由 **planner / director agent** 负责项目分析、拆分调研任务、验收报告和整合沉淀；每个具体调研任务交给新的 **content agent** 执行；用户负责转发 prompt、确认方向和拍板关键选择。

## 文件说明

- `planner_startprompt.md`：给 planner agent 的启动 prompt。新项目开始时先填两个占位符，再在项目目录里开新 agent 粘贴。
- `workflow.md`：完整科研推进流程，包括角色分工、T0 项目分析、T1-T4 调研序列、验收机制和实验联动方式。
- `task_brief_template.md`：content agent 的调研任务书模板，以及 planner agent 验收每份报告时必须执行的 checklist。

## 使用顺序

1. 打开 `planner_startprompt.md`，填好顶部两个占位符：
   - `<项目名称或一句话目标>`
   - `<项目绝对路径>`
2. 在目标项目目录里开一个新 agent，把填好的 `planner_startprompt.md` 全文粘贴进去。
3. 新 agent 会先读取本仓库的 `workflow.md` 和 `task_brief_template.md`，再按需阅读目标项目的 README、文档、代码入口和已有实验。
4. 它会先复述对项目的理解、证据分级和目标，停下来等你确认。
5. 你确认后，它再写 `research/T0_project_analysis.md`，并按 T1-T4 的节奏生成调研任务书。

后续节奏和 rdbp 项目一致：planner agent 不亲自做全量文献调研，而是把任务拆给多个 content agent；每个 content agent 只读指定文件、按任务书调研、写报告并给不超过 10 行的执行总结；planner agent 再负责验收、回填更正、更新 `research/README.md` 和汇总页。

## 推荐项目目录

目标项目里建议至少有这些文档，缺失也可以由 planner agent 在 T0 阶段补齐：

```text
README.md
concept_notes.md
<implementation_or_migration>_notes.md
<experiment_report>.md
research/
CLAUDE.md
```

其中 `research/` 是本工作流的主战场，通常会逐步产生：

```text
research/T0_project_analysis.md
research/T1_startprompt.md
research/T1_<topic>.md
research/T2_startprompt.md
research/T2_<topic>.md
research/T3_startprompt.md
research/T3_<topic>.md
research/T4_startprompt.md
research/T4_<topic>.md
research/README.md
research/summary_for_<milestone>.md
```

## 工作纪律

- 训练健康指标不等于最终收益指标；loss 下降只能证明链路健康，收益必须看验证集或目标任务指标。
- novelty 必须三分：已有工作已做过、类似但不完全一样、可能存在空白。不要直接写“首个”。
- “没有先例”类结论必须带检索词组合和覆盖范围。
- 近两年论文、会议日期和竞品状态必须实时检索。
- 每份调研报告都要验收后再进入下一步，前序任务的锚点和更正要注入后续任务书。
- 重要结论写进目标项目文档，不只留在对话里。

## 最小启动示例

```markdown
**项目**：视频生成蒸馏加速方法调研与投稿规划
**项目路径**：/absolute/path/to/video-project
```

把这两行替换到 `planner_startprompt.md` 顶部后，在视频项目目录开新 agent 并粘贴完整 prompt。它会先做理解复述，不会直接开始改代码或跑训练。
