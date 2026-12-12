# renderer 资产清单（Studio 汇总 2026-12-12）

源：`src/inject/vis/`（14 文件，含 `components/` 子目录）。逐字复制到 `assets/01-visualization/renderer/`，保留 `components/` 子目录结构。
取证现读现取（2026-12-12）：字节数 `Get-Item.Length`、行数 `(Get-Content | Measure-Object -Line)`、sha16 = `Get-FileHash SHA256` 前 8 字节断形态、blob16 = `git hash-object <dst>`。src→dst 逐字节相等已核验（22/22 `dstEq=True`）。

**搬运分级**
- **直接搬（协议层，渲染器无关）**：`text-detect`、`catalog`、`escape`、`legacy`、`image-resolver`，以及 `types`、`registry`、`render` 中的纯数据结构/协议定义部分。这些不含宿主 DOM 渲染目标，可整文件搬到 DSH。
- **需适配（渲染器实现）**：`components/*`（text / column / row / image 的 `render` 函数）与 `render.ts`/`theme.ts` 里落到 Studio webview DOM/ShadowRoot 的实现，需改接到 DSH 的渲染通道（dsh-genui / dsh-genui-a2ui 等），规格不变、实现另写。

| 文件 | 源路径 | 字节 | 行数 | sha16(前8字节断形态) | 直接搬 / 需适配 / 只留规格 | 可搬要点（一句话） |
|------|--------|------|------|----------------------|---------------------------|--------------------|
| types.ts | src/inject/vis/types.ts | 2136 | 60 | 3F 3E 9E 50 4D 8A 34 05 | 直接搬 | vis-json 组件的完整类型协议（节点/字段/枚举），DSH 规格的真源 |
| escape.ts | src/inject/vis/escape.ts | 1406 | 38 | 32 A6 AB 6D 63 3E D7 83 | 直接搬 | 文本/属性转义，防注入，与渲染目标无关，整文件可搬 |
| catalog.ts | src/inject/vis/catalog.ts | 1189 | 33 | 15 81 FB BE 5E 1C AA 77 | 直接搬 | 组件目录/注册表元数据，纯数据，直接搬 |
| registry.ts | src/inject/vis/registry.ts | 5330 | 125 | 0E F1 2E 6E 9B 27 0A E8 | 需适配 | 组件注册表，含把组件绑到渲染函数的钩子；规格可搬、render 绑定需接 DSH |
| render.ts | src/inject/vis/render.ts | 4021 | 99 | F1 EB FE 19 50 01 3E 3A | 需适配 | 顶层渲染入口，落到 Studio DOM；入口协议可搬、DOM 目标要改接 |
| theme.ts | src/inject/vis/theme.ts | 6765 | 192 | C6 20 3F 6C 31 BF 18 4D | 需适配 | 主题/配色常量与取色逻辑；色值可搬，取色若依赖宿主 CSS 变量需适配 |
| legacy.ts | src/inject/vis/legacy.ts | 6205 | 151 | DE A9 30 47 C9 31 11 F3 | 直接搬 | 旧版 vis 语法兼容解析层，纯解析，直接搬 |
| text-detect.ts | src/inject/vis/text-detect.ts | 6268 | 176 | D0 23 0B 6A 66 19 7A 60 | 直接搬 | 文本/代码块/表格识别启发式，纯逻辑，直接搬 |
| image-resolver.ts | src/inject/vis/image-resolver.ts | 1074 | 26 | 3F 3D DD A5 BE 40 A0 46 | 直接搬 | 图片源解析协议；若引用宿主可访问 URL，取图目标需按 DSH 可达性适配 |
| components/index.ts | src/inject/vis/components/index.ts | 586 | 13 | 93 51 D6 04 B3 99 41 05 | 需适配 | 组件聚合导出，随各组件实现一起接 DSH |
| components/text.ts | src/inject/vis/components/text.ts | 680 | 18 | 34 23 2D 43 EE 71 43 D6 | 需适配 | 文本组件渲染器，实现另写接 DSH 渲染目标 |
| components/column.ts | src/inject/vis/components/column.ts | 390 | 10 | B8 94 FD 58 E6 61 D2 88 | 需适配 | 列布局组件渲染器，实现另写 |
| components/row.ts | src/inject/vis/components/row.ts | 772 | 17 | 9C 2D 07 BC AD 46 6C D6 | 需适配 | 行布局组件渲染器，实现另写 |
| components/image.ts | src/inject/vis/components/image.ts | 2482 | 44 | A9 33 24 BB F9 8A 62 DB | 需适配 | 图片组件渲染器，取图与渲染目标接 DSH |
