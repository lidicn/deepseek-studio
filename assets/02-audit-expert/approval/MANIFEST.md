# approval 资产清单（Studio 汇总 2026-12-12）

来源：`E:\NAS\deepseek-studio\src\shared\`，逐字复制（Copy-Item），原件未动。
拷贝核验：23 枚资产源 vs 副本 字节数 + SHA256 全部逐字相等（0 差异）。
sha16 列 = 文件 SHA256 前 8 字节（`ToString('x2')` 拼串后 `[regex]::Replace($hex,'(..)','$1 ').Trim()` 机器断形态）；blob16 = `git hash-object` 现算入库锚。

| 文件 | 源路径 | 字节 | 行数 | sha16(前8字节断形态) | blob16 | 直接搬 / 需适配 / 只留规格 | 可搬要点（一句话） |
|---|---|---|---|---|---|---|---|
| consent-contract.ts | src\shared\consent-contract.ts | 4960 | 111 | 62 91 a6 a8 4f a2 9c 0e | f6063c43c6ab727023304b483b4f3ff7243f6e76 | 直接搬 | 审批契约唯一真源：四种决策（allow-once/deny/allow-session/allow-conversation），「是否审批」(approvalClass) 与「批准后作用域」(grantScope) 是两根独立轴不得互相顶替；allow-session 生命周期=会话+工作区+工具+动作类+规范目标。 |
| policy-contract.ts | src\shared\policy-contract.ts | 3560 | 67 | 90 6f ea 01 7c a2 d4 1a | 8e9ebd59747b9f98e823c9306023003ad26b429b | 直接搬 | 策略档位唯一真源（workspace/ask/auto/full）；full 档下 always 类显式例外清单（当前仅 memory.purge——唯一不可恢复入口）仍逐次人工确认，新增例外必须同时补测试。 |
