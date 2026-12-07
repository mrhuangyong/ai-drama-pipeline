---
type: query
title: "Research: DeepSeek 正向约束替代 negative prompt 的跨模型影响"
created: 2026-11-20
origin: deep-research
tags: [research]
---

# Research: DeepSeek 正向约束替代 negative prompt 的跨模型影响

# DeepSeek 正向约束替代 Negative Prompt 的跨模型影响

## 概述

"正向约束替代 negative prompt"是指将传统的否定式提示（如"不要出现模糊背景"）改写为肯定式约束（如"背景保持清晰锐利"），从而在不同 AI 模型间获得更一致、更可控的输出效果。这一策略在 [[seedance-2.5]] 等新一代视频生成模型中被明确推荐，其背后的机理与跨模型兼容性差异构成了当前提示工程领域的核心议题。

---

## 机制层面：Negative Prompt 的工作原理与失效模式

### 延迟效应与中和删除

根据 [7]（arXiv 论文 *Understanding the Impact of Negative Prompts*）的研究，negative prompt 的作用机制包含两个关键特征：

1. **延迟效应**（Delayed Effect）：负面提示词的影响在正面提示词渲染对应内容之后才显现，即模型先"生成"被否定的概念，再"抑制"它。
2. **中和删除**（Deletion Through Neutralization）：负面提示词并非直接阻止某概念的出现，而是通过将该概念在语义空间中推向"中性"位置来实现间接抑制。

这一机制解释了为何 negative prompt 在不同模型架构中表现差异极大——如果模型对否定语义的编码方式不同，中和删除的效率就会参差不齐。

### 否定词的反转风险

[12]（GitHub 上的负面提示词框架文档）明确指出一个关键陷阱：

> "有几个工具一旦你写 'no ___' 反而会把那个东西生成出来。"

这揭示了部分模型（尤其是基于扩散模型的图像/视频生成器）对否定语义的编码存在**语义反转**（semantic inversion）问题：模型将 "no" 视为注意力标记而非逻辑否定，导致"不要出现 X"反而增强了 X 的出现概率。

### 正向约束的优势逻辑

[9]（Medium）总结的核心原则：

> "Negative prompting works best when you have a clear positive goal and you are using negative constraints to eliminate the paths the model would take to reach it."

这意味着 negative prompt 的最佳定位是**辅助性排除**，而非**主要约束**。当模型对否定语义的理解不可靠时，将约束逻辑完全前移至正向描述（即"告诉模型要什么"而非"告诉模型不要什么"）是更稳健的策略。

---

## 跨模型差异：不同平台对 Negative Prompt 的响应

### Seedance 系列模型（即梦平台）

[11]（知乎 Seedance 2.0 提示词攻略）给出了明确的实践指导：

> "删掉所有负面提示词，动作全部改慢，加上约束词。"

这表明 Seedance 系列模型（包括 [[seedance-2.5]]）对 negative prompt 的响应质量显著低于正向约束。具体表现为：
- 负面提示词可能触发不期望的注意力聚焦
- 正向约束词（如"慢动作""保持稳定""清晰轮廓"）直接引导生成方向
- 这与 [[结构化输出七字段]] 的设计理念一致——每个字段承载正向约束，而非否定条件

### 可灵（Kling AI）

[1-5] 的对比测试显示，[[即梦AI|即梦]] 与可灵在相同提示词下产出差异明显。[2] 提到可灵的"多模态融合"模块对主体、图片、视频的综合处理能力更强，而 [3] 认为可灵在"真实感"和"电影质感"方面表现优于即梦。这暗示可灵对传统 negative prompt 的依赖度可能高于 Seedance，但具体差异仍需实证验证。

### 文生视频模型的通用趋势

[15]（飞书文档）讨论了一个实践问题："在 AI 文生视频提示词中不运用负面提示词可以吗？" 结论指向：多数文生视频模型（包括 Veo 3 [14]）在提示词结构上更倾向于"正向描述一切"，负面提示词字段在许多平台上并非核心能力。

### 通用 LLM 的负向约束

[10]（PromptQuorum）给出了 negative constraint 的通用定义：

> "A negative constraint — also called a negative prompt — is an explicit 'do not' rule added to an AI prompt that limits content, style, structure..."

[6]（SillyTavernAI 社区讨论）提到最佳实践是"strong negation wording (e.g. 'never') 结合 alternative path"，即否定词必须伴随替代路径，否则模型可能陷入无解约束。

---

## DeepSeek 语境下的正向约束策略

DeepSeek 作为文本生成模型，其 negative prompt 替代策略与视频模型存在以下异同：

### 相同点
- 否定语义在 Transformer 架构中同样面临**编码歧义**问题
- 正向约束（"请输出 A 格式"）比负向约束（"不要输出 B 格式"）更能利用注意力机制

### 不同点
- DeepSeek 没有显式的"负面提示词字段"（不像 SDXL/Flux 有独立的 negative prompt input）
- 对 DeepSeek 而言，negative prompt 本质上就是指令中的否定句，与正向指令在同一注意力窗口中竞争
- [8]（Stratechery DeepSeek FAQ）中提到的"negative → positive"对话修正案例（用户抱怨负面描述，模型回应"你只是把负面画面写成了正面"）恰好说明了模型对否定语义的"翻转倾向"

### 实践建议

在 DeepSeek 及同类 LLM 中，将"不要 X"改写为"只做 Y"（Y 是 X 的语义补集或互斥项）可减少模型误解概率。这与 [[忠实性硬约束]] 的设计理念相通——用正向限定边界，而非否定排除。

---

## 与现有 Wiki 概念的关联

| 关联概念 | 关系说明 |
|---------|---------|
| [[结构化输出七字段]] | 每个字段承载正向约束，无负面字段 |
| [[忠实性硬约束]] | 正向限定替代否定排除的设计原则 |
| [[不崩脸情绪提示词]] | 五维组合法本质是正向约束的穷尽式拆解 |
| [[肌肉细节描写可替代显式防崩约束]] | 正向细节描述替代"不要崩坏"的否定指令 |
| [[动作与台词分离原则]] | 分轨约束（正向限定各自职责）替代"台词中不要有动作描述" |
| [[信息权重排序原则]] | 正向约束按权重排列，避免否定词分散注意力 |
| [[穷尽式拆解]] | 正向约束的完备性要求——穷尽所有期望路径 |

---

## 矛盾与未解问题

1. **Seedance 明确反对 negative prompt，但可灵是否同样如此？** [1-5] 的对比测试未控制 negative prompt 变量，无法确认差异归因。
2. **文本模型与视觉模型的否定语义处理是否同构？** DeepSeek（LLM）与 Seedance（视频扩散模型）的架构差异可能导致负向约束的失效模式完全不同，但目前缺乏统一理论框架。
3. **正向约束的完备性问题**：[9] 指出 negative prompt 在"有明确正向目标时"才能发挥辅助作用——如果正向目标本身不完备，缺少 negative prompt 是否会导致"约束真空"？

---

## 建议进一步检索的方向

- DeepSeek 官方文档或论文中关于 instruction following 与 constraint satisfaction 的技术说明
- Seedance 2.5 与 Seedance 2.0 在 negative prompt 处理上的版本差异 changelog
- 对比实验：同一负面约束分别用 "不要X" 和 "只做Y" 两种写法在不同模型上的输出差异
- 可灵 API 文档中是否保留独立的 negative prompt 字段及其权重参数

---

## 结论

"正向约束替代 negative prompt"并非简单的措辞优化，而是基于模型架构层面的**语义编码差异**所做的策略性调整。Seedance 系列已明确将这一策略写入官方推荐实践 [11]，而 DeepSeek 等 LLM 模型因无显式负面字段而天然依赖正向约束。跨模型推广此策略时，核心风险在于：当正向约束不完备（穷尽式拆解未做到位）时，缺少 negative prompt 可能导致约束真空，产生意料之外的生成路径 [9][12]。

## References

1. [同提示词、不同模型，即梦和可灵横向对比 - Bilibili](https://www.bilibili.com/video/BV1zTxw6iEqj/) — bilibili.com
2. [可灵VS即梦：初探“多模态” - Moomoo](https://www.moomoo.com/hans/news/post/58333330) — moomoo.com
3. [还是那个可灵，这比即梦好用的多，高清视频，电影质感，AI 自动生成](https://zhuanlan.zhihu.com/p/2044898339636909686) — zhuanlan.zhihu.com
4. [即梦AI与可灵AI视频生成功能对比分分析原创 - CSDN博客](https://blog.csdn.net/weixin_68324476/article/details/147373732) — blog.csdn.net
5. [可灵VS即梦：图生视频对比测试 - Bilibili](https://www.bilibili.com/video/BV1yUaTeKEik/) — bilibili.com
6. [Need help with negative prompt for AI roleplay : r/SillyTavernAI](https://www.reddit.com/r/SillyTavernAI/comments/1vklnc7/need_help_with_negative_prompt_for_ai_roleplay/) — reddit.com
7. [Understanding the Impact of Negative Prompts: When and How Do ...](https://arxiv.org/html/2406.02965v1) — arxiv.org
8. [DeepSeek FAQ – Stratechery by Ben Thompson](https://stratechery.com/2025/deepseek-faq/) — stratechery.com
9. [Negative Prompting Is the Most Underused Skill in AI. Here Is How It ...](https://medium.com/@shahadilh18/negative-prompting-is-the-most-underused-skill-in-ai-here-is-how-it-works-a0613103d5c6) — medium.com
10. [Negative Prompting 2026: Guard Against Bad AI Outputs](https://www.promptquorum.com/prompt-engineering/negative-prompting) — promptquorum.com
11. [Seedance 2.0 提示词攻略：掌握这套公式，10 分钟出电影感视频](https://zhuanlan.zhihu.com/p/2005428746417640272) — zhuanlan.zhihu.com
12. [负面提示词（反穿帮骨架） - GitHub](https://github.com/jnMetaCode/ai-shortfilm-prompts/blob/main/templates/negative-prompts.zh.md) — github.com
14. [Veo 3 提示词：10 条技巧+ 可复制模板（2026） | SunoMV 博客](https://suno.bi/zh/blog/veo-3-prompt-guide) — suno.bi
15. [在AI文生视频提示词中不运用负面提示词可以吗？ - 飞书文档](https://docs.feishu.cn/v/wiki/EKKdwGKMDi5TMnkV8ApcZdusnAc/ah) — docs.feishu.cn
