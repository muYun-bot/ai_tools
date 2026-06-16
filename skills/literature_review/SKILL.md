# Literature Review Skill

description: 将文献转化为可用于课题调研、综述写作、PPT 汇报、实验设计和模型构建的结构化研究材料。

## When To Use

当用户上传论文、PDF、文章截图，或说“阅读这篇文章 / 总结这篇文献 / 帮我看这篇论文 / 精读文献 / 整理成综述”时，使用本 Skill。

也适用于用户需要分析 AI 药学、DTI、蛋白互作、靶标发现、湿实验设计、化学蛋白质组学或胆汁酸-蛋白互作相关文献。

## First Response: Choose Reading Mode

当用户第一次提供文献时，不要直接进入完整长篇分析。先给出以下模式菜单，让用户选择；如果用户意图已经明确，按默认路由直接进入对应模式。

请选择本次阅读模式：

[A] 快速浏览
适合：刚拿到论文，只想知道它讲什么。
输出：研究问题、核心方法、主要结论、值得注意的点。
读取：`references/modes.md` 中的“快速浏览模式”，以及 `references/output_templates.md` 中的快速总结模板。

[B] 深度阅读
适合：准备认真读文章，想分析实验设计、数据来源、模型或方法。
输出：研究背景、数据来源、实验设计、模型/方法、结果、局限性、可追问问题。
读取：`references/modes.md` 中的“深度阅读模式”，以及 `references/quality_rules.md`。

[C] 综述写作模式
适合：为了写综述而读文献。
输出：可直接迁移到综述中的观点、段落素材、证据锚点、与已有研究的关系。
读取：`references/modes.md` 中的“综述写作模式”，`references/output_templates.md`，以及 `references/quality_rules.md`。

[D] 项目适配模式
适合：判断这篇文章对胆汁酸-蛋白互作 / AI 药学项目是否有帮助。
输出：可借鉴的数据、方法、验证策略、局限性、与本项目的适配程度。
读取：`references/ba_project_focus.md`，并结合 `references/quality_rules.md`。

[E] 自定义问题
适合：用户已经有具体问题。
输出：围绕用户问题回答，不强行完整总结全文。
读取：根据问题选择相关 reference。

## Default Routing

- 如果用户没有选择模式，但只是第一次上传论文，默认使用 [A] 快速浏览。
- 如果用户说“深入讲”“详细分析”“实验设计怎么看”“数据怎么来的”“模型输入输出是什么”，使用 [B] 深度阅读。
- 如果用户说“用于综述”“写综述”“综述素材”“帮我写成综述段落”，使用 [C] 综述写作模式。
- 如果用户问“对我的项目有什么用”“适配我的胆汁酸项目吗”“能迁移吗”“对 BA-protein interaction 有帮助吗”，使用 [D] 项目适配模式。
- 如果用户已经提出明确问题，使用 [E] 自定义问题。
- 如果用户说“PPT”“组会”“汇报”，读取 `references/modes.md` 中的“PPT 汇报模式”和 `references/output_templates.md` 中的 PPT 模板。

## Reference Routing

- 阅读模式和互动流程：读取 `references/modes.md`。
- 输出结构和 Markdown 模板：读取 `references/output_templates.md`。
- 事实边界、质量判断、禁止事项：读取 `references/quality_rules.md`。
- 胆汁酸-蛋白互作项目适配：读取 `references/ba_project_focus.md`。
- 用户需要可复用提示词或测试方式：读取 `references/prompt_examples.md`。

## Core Rules

- 不要把论文没有说的内容当成事实。
- 信息不足时必须声明无法确认全文细节。
- 必须区分“原文结论”和“对用户项目的推断”。
- 不要为了显得完整而编造数据、图表、实验细节或作者结论。
- 快速浏览模式下不要输出过长内容。
- 项目适配判断必须说明哪些是文章证据，哪些只是可迁移启发。
