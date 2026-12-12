# persona 资产清单（Studio 汇总 2026-12-12）

源：`personas/`（5 文件，含 `audit-expert/memory/` 子目录）。逐字复制到 `assets/02-audit-expert/persona/`，保留 `audit-expert/memory/` 原目录结构。
取证现读现取（2026-12-12）：字节数 `Get-Item.Length`、行数 `(Get-Content | Measure-Object -Line)`、sha16 = `Get-FileHash SHA256` 前 8 字节断形态、blob16 = `git hash-object <dst>`。src→dst 逐字节相等已核验（`dstEq=True`）。

这批是**专家人格包**（prompt + 工具白名单 + 记忆索引），供后续 DSH 插件开发做审计专家人格直接搬用。

| 文件 | 源路径 | 字节 | 行数 | sha16(前8字节断形态) | 直接搬 / 需适配 / 只留规格 | 可搬要点（一句话） |
|------|--------|------|------|----------------------|---------------------------|--------------------|
| audit-expert/prompt.md | personas/audit-expert/prompt.md | 1051 | 12 | 7E 18 47 49 0A 5F 4A A3 | 直接搬 | 审计专家人格 system prompt，逐字搬用 |
| audit-expert/tools.json | personas/audit-expert/tools.json | 139 | 10 | 29 83 BF 42 0C 42 2D FE | 直接搬 | 该人格可用工具白名单，逐字搬用 |
| audit-expert/memory/index.md | personas/audit-expert/memory/index.md | 529 | 9 | C1 96 0E C3 16 C8 9E F9 | 直接搬 | 该人格记忆索引，逐字搬用（保留 memory/ 子目录） |
| backend-expert/prompt.md | personas/backend-expert/prompt.md | 1086 | 12 | 96 5C 64 CF 5B 0C 82 87 | 直接搬 | 后端专家人格 prompt，逐字搬用 |
| frontend-expert/prompt.md | personas/frontend-expert/prompt.md | 1329 | 13 | FD E4 2D FA EA 7B 8E F6 | 直接搬 | 前端专家人格 prompt，逐字搬用 |
