# contracts 资产清单（Studio 汇总 2026-12-12）

来源：`E:\NAS\deepseek-studio\src\shared\`，逐字复制（Copy-Item），原件未动。
拷贝核验：23 枚资产源 vs 副本 字节数 + SHA256 全部逐字相等（0 差异）。
sha16 列 = 文件 SHA256 前 8 字节（`ToString('x2')` 拼串后 `[regex]::Replace($hex,'(..)','$1 ').Trim()` 机器断形态）；blob16 = `git hash-object` 现算入库锚。

| 文件 | 源路径 | 字节 | 行数 | sha16(前8字节断形态) | blob16 | 直接搬 / 需适配 / 只留规格 | 可搬要点（一句话） |
|---|---|---|---|---|---|---|---|
| tool-contract.ts | src\shared\tool-contract.ts | 16414 | 319 | ac f8 9e 1b 66 97 e4 64 | c62e938e22d26fa02c0e8eef583f053220d419fc | 直接搬 | 上游 XML 调用名→Studio 工具 id 的唯一映射真相源；模型可调工具白名单显式声明（G-01），判定入口只查白名单、不含改宿主配置/安全档位的 RPC。 |
| tool-result-format.ts | src\shared\tool-result-format.ts | 10718 | 277 | c6 d7 5a 01 88 f4 fa c9 | 4de02798d7cfeaf8f4009f38974cf26f9faf0af8 | 直接搬 | 工具结果统一格式（content/details/isError/terminate）；旧字段 ok/data/error 一律保留永不删除，新字段全可选缺省回退，只构造不改写。 |
| tool-error-envelope.ts | src\shared\tool-error-envelope.ts | 2270 | 63 | f6 39 94 aa 26 3e 29 65 | 02be7f0d00187e16b5e79476ff387810703a5e69 | 直接搬 | 工具失败统一信封，四分类 permanent/retryable/user_action/internal，让模型能区分「该不该重试、要不要人介入」。 |
| tool-call-dedupe.ts | src\shared\tool-call-dedupe.ts | 3270 | 81 | f8 fe 5b da 83 c8 42 44 | 5942f06250e4ae4f8c04b2ba1ff761e737924ddf | 直接搬 | 单回合内 callId+参数签名去重；跨流重跑是用户的真实第二次请求必须放行——「按流清空」是判据边界不是缺陷（N2-03 口径唯一出处）。 |
| tool-hooks.ts | src\shared\tool-hooks.ts | 10580 | 311 | b9 7c 46 b9 91 ad ce f7 | 62f4f07d198e46c3951c748c4ae14921d53425da | 直接搬 | before/after 钩子链：before fail-closed（抛错=拦截闸门默认关），after fail-open（抛错=保持结果继续），异常一律上报绝不静默。 |
| tool-event-bus.ts | src\shared\tool-event-bus.ts | 9158 | 265 | 2a 68 43 dd 7c e9 50 7b | c9d05462aa048df9e59c5e75563430399dd0ffee | 直接搬 | 工具事件总线：payload 五键恒在（'*' 通配可用同段代码处理全部事件），handler 抛错互不影响，同步派发与异步串行（emitAsync）双口径。 |
| tool-loop.ts | src\shared\tool-loop.ts | 3851 | 126 | 1e 39 6f 05 52 4d 3d a0 | bcf9ea1ef068c4ca16ed3b36cd6cd6e4ab0af24e | 直接搬 | 单次工具调用完整流水线 runBefore→emit('before-call')→execute→runAfter→emit('after-call')；拦截与异常分别落 call-skip / call-error。 |
| tool-record.ts | src\shared\tool-record.ts | 3504 | 111 | cc 3a ab 41 90 31 75 d0 | e3f9199b947d4ee5e78c6c15432238b71b8fde70 | 直接搬 | 拦截器/宿主/面板/API 之间统一的调用记录类型（对齐 deepseek++ codec），四来源 manual_chat/agent_run/automation/api。 |
| tool-run-event.ts | src\shared\tool-run-event.ts | 1097 | 37 | 4c 25 f6 f5 2b 5b 0b 28 | 33ec0aae7efb383fc34f6c3d218c5ccca8ea24aa | 需适配 | 脱敏 UI 投影事件：不广播完整 params/stdout，审计要全量去 tool-record；搬运需内联 `../ui/ui-contract` 的 ToolRunPhase 类型。 |
| agent-loop-event.ts | src\shared\agent-loop-event.ts | 1062 | 24 | 0b 78 e3 e0 20 7c 60 91 | 9bc5a732d5d28e70806071713e7910acea122a23 | 直接搬 | agent loop 结构化事件类型下沉 shared（边界规则 R3：shared 不许反向 import host），botId/roomId 可选向后兼容。 |
| retry-policy.ts | src\shared\retry-policy.ts | 949 | 36 | 84 72 03 09 7a 93 67 06 | 0c037c3df978b9a98df89899090b977178db0f6e | 直接搬 | 只对 retryable 错误做有限重试（默认 2 次、指数退避 500ms 起、3s 封顶），永久失败不重试。 |
| command-tokens.ts | src\shared\command-tokens.ts | 9996 | 249 | e7 0b 3e 56 b3 35 52 e2 | d48bb00de44079ea776c79ba248d9a9902069383 | 直接搬 | 命令串/argv 同源取词：判定侧与执行侧必须看到同一 argv（TD-03 教训：硬拒地板只看 command 会被 argv 绕穿）；纯字符串处理、不碰 fs/env，可单测穷举。 |
