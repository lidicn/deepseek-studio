# skill 资产清单（Studio 汇总 2026-12-12）

源：`docs/skills/visual-report/`（3 文件）。逐字复制到 `assets/01-visualization/skill/`。另加一份 `NOTE.md`（本目录新增，非逐字复制件）。
取证现读现取（2026-12-12）：字节数 `Get-Item.Length`、行数 `(Get-Content | Measure-Object -Line)`、sha16 = `Get-FileHash SHA256` 前 8 字节断形态、blob16 = `git hash-object <dst>`。src→dst 逐字节相等已核验（`dstEq=True`）。

这套 SKILL 文本是**模型可靠性的来源**——它规定 vis-json 可视化「何时用、何时不用」的 11 条硬规则与输出前自检清单。搬进 DSH 时，**规格（模型侧约束）是核心资产**，渲染器实现另写（见 renderer MANIFEST 的需适配分级）。

| 文件 | 源路径 | 字节 | 行数 | sha16(前8字节断形态) | 直接搬 / 需适配 / 只留规格 | 可搬要点（一句话） |
|------|--------|------|------|----------------------|---------------------------|--------------------|
| SKILL.md | docs/skills/visual-report/SKILL.md | 4999 | 75 | 80 34 D6 2E E1 5D C0 30 | 只留规格 | 主规格：何时用/不用、11 条硬规则、自检清单，模型侧约束直接搬 |
| components.md | docs/skills/visual-report/components.md | 5379 | 106 | 27 9D D7 0B A2 09 67 E4 | 只留规格 | 各组件字段的模型侧说明（写给模型看），直接搬 |
| examples.md | docs/skills/visual-report/examples.md | 7913 | 240 | 2D 1C 26 5B 81 09 9D 1C | 只留规格 | 示例 vis-json 片段，喂模型 few-shot，直接搬 |
| NOTE.md | （本目录新增，无源） | — | — | — | 直接搬 | 说明本资产定位：模型可靠性规格 + DSH 生态渲染通道（dsh-genui / dsh-genui-a2ui）分工 |
