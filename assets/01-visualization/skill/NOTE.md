# NOTE — visual-report skill 资产定位

本目录搬入的是 `docs/skills/visual-report/` 的三份规格文本：`SKILL.md`、`components.md`、`examples.md`。

## 为什么搬这套
这套 SKILL 文本是**模型可靠性的来源**，规定了：
- **何时用 / 何时不用** vis-json 可视化（单条事实、纯解释、代码问答不用；多条目/多图文榜单用）；
- **11 条硬规则**（输出前必须逐条自检）；
- **输出前自检清单**。

它是搬进 DSH 的**核心资产**：把 Studio 侧「让模型稳定产出合规格 vis-json」的约束整体迁移，保证 DSH 插件里模型侧行为一致。

## 与 DSH 渲染通道的分工
DSH 生态已有渲染通道插件：**`dsh-genui` / `dsh-genui-a2ui`**。
- 本资产（skill 三份文本）管的是**模型侧规格**——模型该输出什么样的 vis-json、守哪些规则。
- **渲染器实现另写**：把 vis-json 落到 DSH 的 genui / a2ui 渲染目标（参见 `renderer/MANIFEST.md` 的「需适配」分级）。

即：**规格（本文）直接搬，渲染（renderer 的 components/*）接 DSH 通道另写。**
