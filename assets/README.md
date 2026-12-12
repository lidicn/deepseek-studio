# Studio 资产汇总（2026-12-12）

> **背景**：因 DeepSeek 官方风控，Studio 项目（网页注入线）终止，不再沿注入线救 Studio。本目录汇总 Studio 可复用资产，作为后续 **DSH 插件开发**（方向：可视化 skill、专家审计）的输入。由 Studio-PM 整理交付，后续开发由新团队承担。

## 目录结构

| 目录 | 内容 | 行数/枚数 | 索引 |
|------|------|-----------|------|
| `01-visualization/renderer/` | `src/inject/vis/` 全量 14 文件（含 `components/`），vis-json 渲染协议层 | 14 + MANIFEST | [MANIFEST.md](01-visualization/renderer/MANIFEST.md) |
| `01-visualization/skill/` | 可视化 skill 三份规格（SKILL/components/examples）＋定位说明 | 3 + NOTE + MANIFEST | [MANIFEST.md](01-visualization/skill/MANIFEST.md) |
| `02-audit-expert/` | 专家审计方向：契约（12）/闸门（5）/审批（2）/基元（4）＋人设（5） | 23 + 5 + 各 MANIFEST | 各子目录 MANIFEST |
| `03-forensics/` | 验收报告 59 份＋取证摘要 4 份＋台账关键行＋新团队须知 8 条 | 1 份清单 | [MANIFEST.md](03-forensics/MANIFEST.md) |
| `04-ecosystem/` | 生态对照表（同类开源项目对照） | 1 份 | [生态对照表.md](04-ecosystem/生态对照表.md) |

**总计 55 枚文件。**

## 搬运分级口径

- **直接搬**：协议层／纯数据／纯逻辑，整文件可搬，与渲染目标无关（如 `vis/types`、`escape`、`text-detect`、`catalog`、契约 `tool-contract` 等）。
- **需适配**：含宿主实现锚点，规格可搬、实现需按 DSH 渲染/执行目标另写（如 `components/*` 的 DOM 渲染、`render.ts`/`theme.ts` 取色）。
- **只留规格**：能力规格保留、实现另写（如 `web-search.ts` 的 fixture 通道）。

每份 MANIFEST 的「可搬要点」列给出每枚的一句话搬运结论与依据。

## 给新团队的三句话

1. **先看 `03-forensics/MANIFEST.md` §四「新团队须知」**——8 条技术教训（风控终局码不可重试、检索须带边界+预算+取消、记忆写入显式指令闸、审批 fail-closed 等），都是拿真机代价换的。
2. **`01-visualization/skill/` 是规格层**，渲染器实现另写（DSH 已有 dsh-genui / dsh-genui-a2ui 通道），`NOTE.md` 写了分工。
3. **`02-audit-expert/` 的契约面（`contracts/`）是最可复用的**——协议定义与宿主无关，是专家审计插件的骨架。

## 取证口径

- 全部逐字节复制自 `src/`／`docs/`／`logs/`，源文件零改动（`git status` 仅 `?? assets/`）。
- 每枚资产的字节数／行数／sha16（SHA256 前 8 字节断形态）／blob16（`git hash-object` 现算）四读数落在对应 MANIFEST，机器生成、非手抄。
- 本目录为纯资产搬运，无业务代码改动，不触发全量闸；`src/`、`tests/`、`src-tauri/` 零改动。
