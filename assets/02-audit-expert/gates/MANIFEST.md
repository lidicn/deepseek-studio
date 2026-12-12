# gates 资产清单（Studio 汇总 2026-12-12）

来源：`E:\NAS\deepseek-studio\src\shared\`，逐字复制（Copy-Item），原件未动。
拷贝核验：23 枚资产源 vs 副本 字节数 + SHA256 全部逐字相等（0 差异）。
sha16 列 = 文件 SHA256 前 8 字节（`ToString('x2')` 拼串后 `[regex]::Replace($hex,'(..)','$1 ').Trim()` 机器断形态）；blob16 = `git hash-object` 现算入库锚。

| 文件 | 源路径 | 字节 | 行数 | sha16(前8字节断形态) | blob16 | 直接搬 / 需适配 / 只留规格 | 可搬要点（一句话） |
|---|---|---|---|---|---|---|---|
| memory-write-gate.ts | src\shared\memory-write-gate.ts | 7376 | 181 | a7 a9 ad dd 91 40 11 47 | a35ffbc291538bc4b7cf967143136f60ff089b1f | 直接搬 | 记忆写入硬闸：任务快照（type=project 命中任务句式/工具名）无条件拒；显式指令闸只认用户本轮原话（词表可配、含「不用记住」否定过滤）；拿不到证据同样拒——提示词不是闸，写库前必须有宿主侧闸。 |
| context-budget.ts | src\shared\context-budget.ts | 4055 | 96 | b3 e5 84 c3 5c 77 09 8c | f0fcd39d9e63844896158cba18f97ff0efd2f420 | 直接搬 | 上下文预算裁剪三策略：估算（中文 1 字≈1 token、英文 4 字符≈1）→ 超限保最近 N 轮、中间摘要替代 → 最近一轮始终原文保留。 |
| studio-context-budget.ts | src\shared\studio-context-budget.ts | 3763 | 91 | 63 89 e8 34 46 22 89 bf | 35dfbb65587312a6649da37059417f049c3b5cda | 直接搬 | 会话级预算只做三档可见化（ok/warn/critical，64k 字符经验上限）：粗估只用于提示、绝不用于截断决策——截断另有字符预算负责，两个用途不得混。 |
| studio-trace.ts | src\shared\studio-trace.ts | 14627 | 382 | 49 2b 48 29 94 96 a3 cd | 89ad51e0708a94160f7c22cfdeb09a561014f658 | 直接搬 | 断流取证的事件模型+纯文本报告：turn 事件流渲染成可读报告（prompt 大小、SSE 帧、工具解析、续轮触发、截断位置），只定义+格式化、零 IO 零采集。 |
| studio-execution.ts | src\shared\studio-execution.ts | 12639 | 349 | 33 0f de 54 90 7e 27 a7 | 480fe9267d0f6b2ddd5c5cdfbc2520222e64a65d | 直接搬 | 版本化执行记录（v2）：只在明确边界写事件（用户消息/工具起止/最终答复/系统错误），流式 token 不入持久化；单次工具载荷 16KB、终答 64KB 上限；按字节截断必须做 UTF-8 边界回退（续字节特征向前扫），绝不切半个字符。 |
