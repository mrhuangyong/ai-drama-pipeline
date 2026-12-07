---
type: query
title: "Research: 站位图实际生成与引用操作闭环"
created: 2026-11-19
origin: deep-research
tags: [research]
---

# Research: 站位图实际生成与引用操作闭环

# 站位图实际生成与引用操作闭环

## 概述

[[站位图]] 的分镜规范定义了"生成什么"，但实际工作流中还需要解决"如何生成站位图"以及"如何将站位图作为参考素材注入模型"这一操作闭环。本页面综合多模态参考技术、3D 预演工具和资产锁定工作流，梳理站位图从制作到引用的完整链路。

## 站位图的生成路径

### 路径一：3D 场景预演（Blocking）

来源 [13][14] 揭示了一种与文字分镜规范互补的生成方式：先在 3D 软件（如 Blender）中搭建场景并完成角色站位"blocking"（预演排布），再将渲染画面作为参考图输入视频生成模型。

具体操作流程：

1. 在 Blender 中搭建场景几何体（白模即可）
2. 放置角色占位体，确定站位关系
3. 设置镜头机位与景别
4. 渲染或截图导出为参考图
5. 将导出图作为 `Subject` 参考传入视频生成模型

[14] 强调"先 blocking 再生成"可节省 AI 视频额度——因为站位图一旦确定，模型生成的构图偏差会显著降低，减少重拍次数。

### 路径二：角色定妆照 + 全景参考

来源 [9] 描述了 Genra AI 的"参考为先"工作流：

- 为每个角色生成完整的 180 度全景参考镜头
- 这些全景参考作为后续每个场景的图生图锚点
- 站位关系通过"角色在画面中的相对位置"隐式传达，而非单独绘制站位图

这种方式将站位信息分散到角色参考中，降低了独立制作站位图的必要性。

### 路径三：文字描述 + 参考图组合

[[站位图]] 规范中要求"每段开头必须重复站位描述"，[[站位重复描述必要性]] 指出这是因为模型对连续段落的站位记忆不稳定。实际操作中，文字描述与参考图构成互补：

- 参考图提供视觉锚定（角色外观、空间关系）
- 文字描述补充动态信息（谁向左走、谁转身面向谁）

## 站位图的引用机制

### Seedance 2.5 多参考素材编排

[2] 表明 Seedance 2.5 单次输入支持最多 30 张图片、10 段视频、10 段音频。站位图作为图片参考进入模型时，需遵循 [1] 提出的编排原则：

- **避免冲突**：多张参考图若包含矛盾信息（如两张站位图显示不同角色位置），模型会"打架"
- **白模参考**：[2] 明确提升"白模参考"能力，这意味着低精细度的 3D blocking 截图即可作为站位参考，无需完整渲染
- **运动参考**：站位图中的箭头、动态指示线可被模型解读为运动方向

### 任务类型选择

[4] 指出在 Morphic 等平台上，使用参考图生成视频需选择 `Reference to Video` 任务类型。站位图的引用属于此类型，区别于纯文字描述的 `Text to Video`。

### 参考素材数量分配

在 [[结构化输出七字段]] 的工作流中，一段 30 秒视频的参考素材分配通常如下：

| 素材类型 | 数量 | 用途 |
|---------|------|------|
| 角色定妆照 | 1-2 张 | 锁定面部一致性 |
| 站位图 / blocking 截图 | 1 张 | 锚定空间关系 |
| 场景参考图 | 1 张 | 环境氛围 |
| 运动参考视频 | 0-1 段 | 动态节奏 |

总计不超过 30 张图片的限制，但需合理分配优先级。

## 资产锁定：站位图的不可变性

[11] 提出"Four-Options Asset Locking Workflow"：

- 站位图一旦选定，在后续所有镜头生成中作为固定参考使用
- 不得中途更换站位图版本（除非剧情要求角色移动）
- 每次生成调用时，站位图必须出现在参考素材列表中

这与 [[站位图]] 规范中"每段重复描述"的要求形成呼应：文字层面的重复 + 图像层面的锁定，构成双重保险。

## 操作闭环总结

```
┌─────────────────────────────────────────────────┐
│  分镜规范输出站位描述（文字）                      │
│         ↓                                        │
│  制作站位图（3D blocking / 手绘 / AI 生成）        │
│         ↓                                        │
│  资产锁定：确认站位图不可更改                      │
│         ↓                                        │
│  上传为参考素材（Reference to Video 模式）          │
│         ↓                                        │
│  生成视频，模型以站位图为空间锚点                   │
│         ↓                                        │
│  检验输出是否符合站位 → 不符则调整文字/重新生成     │
│         ↓                                        │
│  进入下一段（重复站位描述 + 复用同一站位图）        │
└─────────────────────────────────────────────────┘
```

## 工具链对比

| 平台/工具 | 站位图引用方式 | 参考上限 | 关键特性 |
|----------|--------------|---------|---------|
| [[entities/seedance-2.5]] | 图片参考 + 白模支持 | 30 图/段 | 原生支持 blocking 截图 |
| Vidu [8] | 最多 7 张参考图 | 7 图 | 无白模专项 |
| 可灵 [7] | 多图参考 | 未明示 | 强调角色一致性 |
| Genra [9] | 180° 全景锚定 | 未明示 | 站位隐含在角色参考中 |
| ComfyUI [12] | 节点式图生图 | 无限制 | 需自行搭建流程 |
| Higgsfield + Blender [14] | 3D blocking → 视频 | 按插件 | 专业预演工具 |

## 矛盾与缺口

- [9] 的 Genra 工作流暗示站位图可能不再需要独立存在（全景参考已承载空间信息），这与 [[站位图]] 和 [[站位重复描述必要性]] 的要求存在张力。需验证 Seedance 2.5 是否能在无独立站位图时仅凭角色参考正确还原空间关系。
- [1] 提到的"多参考打架"问题在站位图场景下具体表现尚不明：若同一画面中两张站位图给出不同角色位置，模型是否真的会混淆，还是取其一？
- 当前来源未涉及"站位图动态更新"的操作——例如角色在 30 秒内从 A 走到 B，是否需要多张站位图按时间顺序引用。

## 建议补充来源

- Seedance 2.5 官方文档中关于 `white model reference` 的具体输入格式与权重设置
- 实际测试案例：同一分镜段落中，有站位图 vs 无站位图的一致性对比
- 动态站位图（含时间轴的角色路径图）是否被模型识别

## 关联页面

- [[站位图]]
- [[站位重复描述必要性]]
- [[entities/seedance-2.5]]
- [[结构化输出七字段]]
- [[seedance分镜大师]]
- [[sources/seedance2.5分镜提示词]]

## References

1. [从Seedance 2.5 看AI 视频的新变化：多参考素材怎么编排才不打架？](https://zhuanlan.zhihu.com/p/2084974630159267579) — zhuanlan.zhihu.com
2. [一镜成片，随心参考｜Seedance 2.5 正式发布 - ByteDance Seed](https://seed.bytedance.com/zh/blog/one-take-creation-flexible-referencing-introducing-seedance-2-5) — seed.bytedance.com
4. [Seedance 2.5用法：提示词、1080p、延长](https://morphic.com/zh/resources/how-to/seedance-2-5-guide) — morphic.com
7. [免费实现可灵多图参考功能！7种酷炫玩法教你轻松保持AI角色一致性！](https://www.youtube.com/watch?v=RDg3sgS7tR8) — youtube.com
8. [参考生视频AI — 保持角色一致性 - Vidu AI](https://www.vidu.com/zh/ai-reference-to-video) — vidu.com
9. [AI 角色剧本转视频— 角色一致性 - Genra AI](https://genra.ai/zh/cast-script-to-video-generator) — genra.ai
11. [Four-Options Asset Locking Workflow for AI Film Consistency](https://invideo.io/faq/what-is-the-four-options-asset-locking-workflow-and-how/) — invideo.io
12. [Simple image-to-video workflows without NSFW censoring. : r/comfyui](https://www.reddit.com/r/comfyui/comments/1sgh85z/simple_imagetovideo_workflows_without_nsfw/) — reddit.com
13. [[AI Workflow] Block a scene in Blender, let MiniMax-H3 film it](https://ai-muninn.com/en/blog/blender-blocking-h3-ref2va-rtx5090) — ai-muninn.com
14. [Save AI Video Credits Blocking Scene First - YouTube](https://www.youtube.com/watch?v=xXMszOI9chE) — youtube.com
