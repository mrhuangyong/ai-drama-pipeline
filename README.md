# ai-drama-pipeline — 漫剧创作全流程技能包

> 建立时间：2026-12-07 ｜ 版本：2026.12.7-r3（路径统一版）
> 定位：**全流程编排层**——把 `~/.agents/skills/ai-drama-pipeline/knowledge/` 知识库组织成可执行的漫剧创作流水线
> 与 ai-drama-creator 的关系：**不覆盖、不重复**。ai-drama-creator（ad- 系）是「生成引擎」；本包是「流程调度 + 知识路由」——按创作阶段告诉你：现在该做什么、读知识库哪些文档、调用哪个 ad- 技能、产出什么、怎么质检

## 结构

| 调用名 | 阶段 | 职责 |
| --- | --- | --- |
| drama-pipeline | 总控 | 七阶段全流程路由，任何入口自动定位 |
| stage1-script | 剧本 | 合规审查→原创/改编/出海剧本 |
| stage2-character | 角色资产 | 人物提取→角色设计→表情库 |
| stage3-scene | 场景资产 | 场景库→世界观/法术体系 |
| stage4-storyboard | 分镜 | 44列表/连续分镜/镜头语言 |
| stage5-shot | 镜头生成 | Seedance/架构提示词/运镜50条 |
| stage6-action | 打戏法术 | 武打设计+法术特效专项 |
| stage7-review | 质检交付 | 连贯性/审片/质量门 |

## 知识源（自包含）

**本包自带完整知识库**：`~/.agents/skills/ai-drama-pipeline/knowledge/`（12 类 93 篇文档 + 方法论总纲，17MB 含角色实例图）。文档内路径均相对知识库根，零外部依赖，clone 即用。

## 使用

- 说「走全流程做一部漫剧，概念是XXX」→ drama-pipeline 从阶段1开始
- 说「现在到分镜了」/「给这场戏出分镜」→ drama-pipeline 路由 stage4
- 各 stage 技能可单独使用；生成引擎（ad- 系）按 stage 内指引调用
