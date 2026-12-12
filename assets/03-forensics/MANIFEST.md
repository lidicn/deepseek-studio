# Studio 验收与取证资产清单（汇总 2026-12-12）

- 汇总人：Verify（独立验收席）
- 根目录：`E:\NAS\deepseek-studio`
- 用途：供后续新团队开发 DSH 插件时了解「这套项目曾经怎么被验、踩过什么坑」。
- 取证口径：所有字节／行数／blob16 均为 2026-12-12 现读现取（`Get-Item`、`Get-Content`、`git hash-object`），不接受口头声明；取数命令原文见本节末「取数命令与输出」。
- 约束：本清单只写索引，不写新验收报告、不改 src、不跑 gate、不跑测试、不做 git 写操作、不碰 Core/UI 域。

## 一、验收报告（docs\验收\，59 份）

| 文件 | 字节 | 行数 | blob16 | 验证了什么 |
|---|---:|---:|---|---|
| 0.14.10-装版现场判据读数清单.md | 34388 | 100 | 68e4f82bc54500db | 0.14.10 装版现场逐项判据读数（bundle 指纹、页面行为、端口/进程基线） |
| 20261031-C1-真机取证.md | 24289 | 300 | fba884083231a342 | C1 批次真机取证：pinned agent 路径（memory.save pinned=1）、memory.select 预取时序与 120ms 预算、多轮工具链 trace、清理后 DB 只读复核 |
| 20261031-C1-F1F2-真机复现.md | 24149 | 256 | 22988110c93621dc | F1/F2 缺陷真机复现：读库口径（memories.db 双根）与 FTS/记忆注入行为 |
| 20261031-DOM普查-选择器配方.md | 6749 | 83 | c4397e222f43cabe | DeepSeek 聊天页 DOM 普查与选择器配方（注入层定位输入框/消息区的真机配方） |
| 20261031-F1-复验报告.md | 33425 | 350 | 09fa682ace4ed743 | F1 修复后的复验报告（注入行为、读库与注入一致性） |
| 20261031-F1-复验判据.md | 6550 | 67 | 4caac205d4e62917 | F1 复验判据定义（判过/判不过/失败归口） |
| 20261101-两域真机验收-sidecar-F3-F6-UI.md | 17576 | 198 | 0fe3d1f1428b0a19 | sidecar 域 F3/F6 与 UI 域的真机验收（两域并行取证） |
| 20261102-附件通道可行性实验.md | 12129 | 172 | 90dbe8e7838fb455 | 附件通道（文件经注入页面上行）可行性实验读数 |
| 20261102-M1-D-真机登记表-同提示词5次.md | 3653 | 84 | 3b1cab9a66f09197 | 同一提示词 5 次真机登记表（行为一致性基线） |
| 20261102-M1-D-真机验收.md | 21204 | 261 | 5b92e1fd0eaab885 | M1-D 真机验收（agent 行为、工具面） |
| 20261102-M1-M1C-M1D-准备.md | 24023 | 327 | f7b3101b5f359e47 | M1/M1C/M1D 批次准备工作记录 |
| 20261102-M1.5-真机基线读数.md | 21822 | 248 | 23346f7baeb3cea9 | M1.5 真机基线：工具目录段实测字节（口径B）、续跑轮 head 稳定性（前 N 字节哈希）、工具/技能数量基线、退出耗时 |
| 20261102-M15P1-记忆注入真机复验.md | 51550 | 662 | f9279e862368497b | 记忆注入 P1 真机复验（打字预热、迟到结果落地、head 归因、残余风险、F1–F9 发现） |
| 20261103-安装包用户视角验收-步骤.md | 18283 | 339 | 59076d662b92128d | 安装包用户视角 8 步验收分步脚本/清单（装→起→注入→发消息→记忆→工具→收→卸，逐步独立判死活） |
| 20261103-安装包用户视角验收.md | 12351 | 121 | b1ad7d4196f2ec4f | 安装包 NSIS 用户视角端到端验收（8 步；step7 关窗退出挂起 P1 缺陷，后由 26e75ab 修复） |
| 20261103-R3-03-finish-sentinel-真机验收.md | 5325 | 59 | ec313818ff78c551 | R3-03 页端 finish-sentinel 三态真机验收（正常/真断流/空流） |
| 20261104-在线升级链端到验收-终稿.md | 11681 | 89 | edf04c7de01575a4 | 在线升级链（updater_check→下载→安装）端到验收终稿 |
| 20261104-R2-01-手势落信-安装包八步真机验收.md | 14582 | 90 | f2ab863b439fc545 | R2-01 手势落信场景下安装包八步真机验收 |
| 20261104-v0.14.0-发布后验证.md | 4271 | 28 | 47c0f0e40d1ef742 | v0.14.0 发布后验证（tag/包体/行为） |
| 20261104-v0.14.2-在线升级链端到端验收.md | 9361 | 97 | 7807171d1eacf118 | v0.14.2 在线升级链端到端验收 |
| 20261105-C1-人工项操作清单.md | 5309 | 91 | 7a3480b547cc7749 | C1 批次中需人工（登录/面板交互）操作项清单 |
| 20261105-step7-关窗退出复验-0.14.6.md | 2229 | 32 | 57be166c111ef1bb | step7 关窗退出复验（0.14.6 安装版，exitMs 实测） |
| 20261105-v0.14.6-在线升级与蓝窗复验.md | 4968 | 67 | 317f6a10954f24c2 | v0.14.6 在线升级与蓝窗（蓝屏/白屏）复验 |
| 20261106-硬化卡-非原子写-只读清单.md | 697023 | 895 | 233477beedf4d4e3 | 硬化卡：非原子写缺陷只读清单（大体量取证，895 行） |
| 20261107-装版残留现场取证.md | 15641 | 78 | dab9f4748d0e4b2b | 装版残留（注册表/快捷方式/目录/数据目录）现场取证 |
| 20261107-v01412-发版判据.md | 8768 | 79 | 66f4873cceb2ea66 | v0.14.12 发版判据核对 |
| 20261109-T1-工具桥静默吞定形.md | 15662 | 53 | 98cdb34ccd435ccd | T1 工具桥静默吞（工具调用被吞/不回填）定形取证 |
| 20261113-登录修复独立复核.md | 9055 | 77 | d7ecf7ee8f2767ba | 登录修复独立复核（422 登录态丢失复发根因） |
| 20261113-活跃缺陷复核.md | 4058 | 41 | 64733ee678dca5e0 | 活跃缺陷台账复核 |
| 20261114-记忆写入落库成因取证.md | 5909 | 73 | 06a3fbb704f73d53 | 记忆写入落库成因取证（memory.save 落库路径与闸门） |
| 20261114-记忆治理真机只读核对.md | 10411 | 86 | ee824a777d0b05b8 | 记忆治理真机只读核对（双根 memories.db、行数/孤儿/完整性） |
| 20261116-发布前判据核对表.md | 9641 | 81 | b19c129bc346c480 | 发布前判据核对表（三向版本一致、make_latest、CI 全绿等硬判据） |
| 20261116-取证面端到端判据表.md | 9797 | 59 | 43d6d21a922adcde | 取证面（forensics surface）端到端判据表 |
| 20261117-0.14.24装版实跑执行单.md | 6934 | 45 | 8ca9145b4df1f0c3 | 0.14.24 装版实跑执行单 |
| 20261117-发版闸tag绑定空格定性.md | 5212 | 47 | 1251234967dd290c | 发版闸 tag 绑定空格问题定性 |
| 20261117-三格取证执行单.md | 9970 | 55 | 080deee711d1fc7e | 三格取证执行单 |
| 20261119-卡16现场验收-dev装版档案隔离.md | 8421 | 85 | 225b6a7abaf55cb2 | 卡16 现场验收：dev 与装版档案隔离（identifier/锁/端口） |
| 20261119-验收报告-fa42127-条目级授权面收紧全链.md | 7369 | 86 | cb4dea1c562d2302 | 条目级授权面收紧全链验收 |
| 20261119-C1-审批窗人工取证-0.14.25单页纸.md | 3046 | 57 | 085c3df51ef88c71 | C1 审批窗人工取证（0.14.25 单页纸） |
| 20261119-C1-审批窗真机复验-0.14.25-PM自验.md | 15091 | 198 | 7755a7dfeafc08f6 | C1 审批窗真机复验（PM 自验，fail-closed 口径） |
| 20261120-验收报告-b50b-整卡三格.md | 12728 | 96 | fc6082508b1e0bcf | b50b 整卡三格验收 |
| 20261120-验收报告-b50b补-P2a-P3b-delta.md | 5365 | 54 | f813477575ef9233 | b50b 补验 delta（P2a/P3b） |
| 20261120-验收报告-b50b补2-late-cancel.md | 4224 | 41 | 086f6f9fb0df6669 | b50b 补验：late-cancel（迟到的取消） |
| 20261120-验收报告-b50b补3-格1机器速度无关.md | 4107 | 40 | 53ae83c1798e470a | b50b 补验：格1 机器速度无关性 |
| 20261120-验收报告-b50c-delta.md | 14439 | 93 | cd440267ee75623c | b50c delta 验收 |
| 20261121-验收报告-b50cbu-delta.md | 11256 | 59 | aede56f048731341 | b50c-bu delta 验收 |
| 20261123-验收报告-㊿c补5-mcp-tools-refresh.md | 9366 | 58 | 5d7b035ee53e66f0 | ㊿-c 补5：MCP tools refresh 验收 |
| 20261123-验收报告-v01429-1b.md | 7887 | 56 | b243dbed2a5813ca | v0.14.29-1b 发版验收 |
| 20261124-验收报告-㊿c补6-terminate-fuse-wiring.md | 8437 | 48 | 4f1fe6696dc84dc2 | ㊿-c 补6：terminate 熔断接线验收 |
| 20261125-验收报告-㊿c补7-available-skills-block.md | 7753 | 49 | 5c66bf4eb4aec674 | ㊿-c 补7：available-skills 块验收 |
| 20261125-验收报告-㊿c补8-memory-firstshot-prompt.md | 10502 | 69 | 0174bc5e2ab3fb13 | ㊿-c 补8：memory first-shot prompt 验收 |
| 20261125-验收报告-㊿c补9-mcp-call-catalog.md | 9644 | 64 | 8f37798cfd3eb995 | ㊿-c 补9：MCP call 目录验收 |
| 20261126-验收报告-㊿c补10-challenge-required-40303.md | 8915 | 56 | 40fe0e8e884b78f6 | ㊿-c 补10：40303 CHALLENGE_REQUIRED 挑战识别验收（装版 0.14.35 在位锚） |
| 20261127-验收报告-㊿c补11-auth-invalid-40003.md | 9144 | 58 | 3d7f505bb054e36a | ㊿-c 补11：40003 鉴权失效（invalid token）终局识别验收 |
| 20261127-验收报告-㊿c补12-ban-hardening-4piece.md | 9846 | 66 | 9d00751b7a5bf2e6 | ㊿-c 补12：风控四件套（节流/熔断件）验收 |
| 20261128-验收报告-㊿c补13-risk-safe-mode.md | 9271 | 82 | ac71d8447fd08936 | ㊿-c 补13：RISK_SAFE_MODE 风控安全模式验收（GATE#140 红→#141 绿） |
| 验收报告-0.14.24装版实跑.md | 7904 | 86 | a798938039992263 | 0.14.24 装版实跑验收报告 |
| 验收报告-批1-995b185.md | 9957 | 70 | 84e8c8e3bb2dbcfa | 批1（995b185）验收报告 |
| 验收报告-P0卡-bbb00dd.md | 8308 | 62 | 5cdd21d7b21cac8f | P0 卡（bbb00dd）验收报告 |

> 另：`docs\验收\_probe\`（34 个探针脚本/普查 JSON）为取证工具与中间产物，不入上表；其中 `sidecar-*.pre-0.14.9-023116.log`（3,221 B）是 0.14.9 前的 sidecar 对照日志。

## 二、取证摘要（logs\，4 份）

| 文件 | 字节 | 行数 | 覆盖的取证内容 |
|---|---:|---:|---|
| pm-ban-forensics-digest.txt | 29365 | 228 | 「ban 案」#1：对 1,159,585 B／10,737 行 sidecar 日志（page 9195ead1）逐 API 计数（users/login 15、pow_challenge 18、trusted_device 30、chat/completion 20 等）＋逐行摘录：登录全走 `MFA_VERIFICATION_CODE_REQUIRED`（biz_code 14）、`set-cookie unavailable`、`40303/40003/banned/muted/forbidden/violation` 枚数（0/2/0/0/0/0）⇒ 证明该时段登录被 MFA 卡死、封号关键词零命中，封号定性不成立 |
| pm-ban-forensics-digest2.txt | 12346 | 115 | 「ban 案」#1 时间线细化：updated_at 阶梯（L9781–L10418 共 27 枚）、quasi_status 尾段（INCOMPLETE 与 token usage）、completion 响应 14 枚、GENERATION_ERR 6 枚、尾部 10684–10737 行流量（telemetry/gator 后台流）⇒ 还原「模型流中断＋后台流量正常」的现场 |
| pm-ban-forensics-digest3.txt | 33192 | 256 | 「ban 案」#1 间隙取证：L10419–10610（上一轮 auto-continue loop=3 收口 → 第三次 login 前）全行摘录，含 login 三连（L9666/9966/10606 均 MFA 14）与 check_device 节奏 ⇒ 证明用户反复尝试登录、服务端始终要求 MFA 二次验证 |
| pm-test-1130-digest.txt | 76019 | 472 | 「11-30 测试」：新页面 846250cb 侧 sidecar 摘要（134 行原文摘录）——chat/completion 注入（memory.bytes=0 rows=0）、`ws upgrade rejected: invalid bootstrap grant (fail-closed)` 连排（审批面 fail-closed 在位）、guest challenge + 短信验证码登录链（login_by_mobile_sms → LOGIN_TO_EXISTING_ACCOUNT → check_device rotate=null）⇒ 证明该日登录走短信二次验证并回到既有账号，且 fail-closed 拒升级行为正常 |

## 三、台账关键行（PM-LOG.md，仓根，gitignore，6,244 行 / 2,692,902 B / mtime 2026-11-28 21:43:21）

| 条目（行号） | 证明什么 |
|---|---|
| L35–L36（11-05 18:2x–18:4x）R3-03 V2 真机复验 | 三态判据（sawFinishSentinel/completion 成对读数）的派单与收口口径：指纹零漂移（exe 98E38FA4…/entry.js D848A25A…/main.mjs BD209D90…）＋三态 6/6 true ⇒ 页端 finish-sentinel 上报机制在装版上成立 |
| L40（11-05 22:05）step7 关窗退出复验收口 PASS | 0.14.6 安装版关窗 exitMs=2053ms、stderr 31 行完整序列（queued ok=true→teardown→process::exit(0)）⇒ 退出挂起缺陷（P1）在 0.14.6 装版上收口 |
| L346（11-06 06:4x）④ PM 侧机制化保险 | 验收脚本只验已安装实例、不碰构建；PM 实测 v0.14.7 包内 entry.js 与仓内 blob 逐字节相同（e546148b…）⇒「装版指纹自证」口径的机制化起点 |
| L6125–L6137（11-25）40303 CHALLENGE_REQUIRED 定性 | Studio 侧真缺陷（分类器误判 40303 为可重试 body-error，烧 2 次重试预算后误报「服务器暂时无法访问」），非上游故障 ⇒ 风控挑战必须识别为「需人机验证」且不可重试 |
| L6149–L6151（11-26 00:26）GATE#132 40303 挑战识别闸绿＋RELEASE be9028d | ㊿-c 补⑩ 修复入库（终局识别 challenge-required、不重试）⇒ 风控挑战识别修复的闸与 CI 收口 |
| L6165–L6172（11-26 21:21）「自动登出」三件事定性 | ① 昨晚 40303 走旧代码（时间差非修复失效，装版 entry.js 锚 17/1/5/1 枚）；② 自动登出＝服务端 40003 invalid token（非本地清除）；③ Studio 真缺陷：boot-check 只数 cookie 不校验 token，误报「user=存在」⇒ 三案取证时间线（封号/MFA/token 失效）全链 |
| L6175–L6181（11-26 22:11–23:06）㊿-c 补⑪ 40003 终局识别 | 4 枚锚现算全对上＋entry.js 重建（auth-invalid 18 枚）＋GATE#134 exit=0＋RELEASE 40fbb73 CI 全绿 ⇒ 40003 鉴权失效终局修复入库 |
| L6206–L6237（11-27/11-28）GATE#138–#142 | 风控四件套（#138）→ v0.14.37 抬号（#139 绿 1625.4s）→ ㊿-c 补⑬ 安全模式（#140 红 1960.3s → 回归桩补全 #141 绿 1926.6s）→ v0.14.38 抬号（#142 绿 1829.6s）⇒ 闸号段与红/绿处置链的完整台账 |
| L6244（11-28 21:43）㊿-c 补⑬ Verify 复验交卷采信 | 分层口径 PASS：报告 9,271 B/82 行/blob16 ac71d8447fd08936（PM 现算与 Verify 报数一致）⇒ 台账与验收报告互证的收口形态 |

## 四、新团队须知（DSH 插件开发避坑）

> 每条注明依据证据；「证据」列指上文清单内的文件或台账行。

1. **网页注入线会被平台风控封死，注入层必须识别风控终局码且不可重试**
   40303 CHALLENGE_REQUIRED 曾被误判为可重试 body-error，烧完重试预算后误报「服务器暂时无法访问」；40003 invalid token 是服务端风控/多端互踢，不是本地清登录。⇒ 新插件凡在浏览器页内做注入/代理，响应分类器必须把挑战（40303）与鉴权失效（40003）识别为**终局 verdict**（不重试、给明确文案），且挑战类不得回退到 agent 可控的页内弹窗。
   证据：PM-LOG L6125–L6145、L6165–L6172；`docs\验收\20261126-验收报告-㊿c补10-challenge-required-40303.md`、`20261127-验收报告-㊿c补11-auth-invalid-40003.md`；`logs\pm-ban-forensics-digest*.txt`（封号三案取证）。

2. **检索/注入类能力必须带工作区边界＋预算＋取消（late-cancel）**
   工具目录段随轮次膨胀（M1.5 基线：回滚态 13,561 B/轮 vs 预算态 2,447 B/轮）；检索类调用（search_files/python_exec）在真实会话里曾空转（一轮 135 次 memory_save 全被拒、约 3 分钟）；迟到的取消（late-cancel）必须仍生效。⇒ 新插件的检索/工具面必须有：工作区边界（区外按策略）、token/行预算、取消传播到子进程。
   证据：`docs\验收\20261102-M1.5-真机基线读数.md`；AGENTS.md「拒绝即止损」（terminate:true 与同轮同工具同拒绝码 ≥3 熔断）；`docs\验收\20261120-验收报告-b50b补2-late-cancel.md`。

3. **记忆写入必须有显式指令闸（记忆落库＝用户显式要求，不是 agent 自决）**
   记忆写入（memory.save）曾被 agent 在无显式指令时落库（含探针消息污染会话），验收侧必须用「写前备份 DB＋只读 SQL 断言＋清理后行数回到基线」三步取证。⇒ 新插件记忆面：显式指令闸（用户明确要求才写）、写前备份、写后行数/完整性只读复核。
   证据：`docs\验收\20261103-安装包用户视角验收.md`（C1 pinned 探针）、`docs\验收\20261114-记忆写入落库成因取证.md`、`20261114-记忆治理真机只读核对.md`。

4. **审批必须 fail-closed（审批窗口不可用时拒绝，不得回退到 agent 可控的页内弹窗）**
   页运行时对无效 bootstrap grant 一律 `ws upgrade rejected ... (fail-closed)`；审批界面必须独立于当前页面 DOM，agent 不得控制其内容。⇒ 新插件的审批/授权面：缺信任凭据即拒绝升级、审批 UI 不可被注入层触碰。
   证据：`logs\pm-test-1130-digest.txt`（ws upgrade rejected fail-closed 连排）；AGENTS.md「权限审批」；`docs\验收\20261119-C1-审批窗真机复验-0.14.25-PM自验.md`。

5. **关窗/退出挂起是长会话专属缺陷，短会话测试测不出**
   84 分钟长会话后 WM_CLOSE，`run_on_main_thread queued ok=false` → 退出闭包永不执行 → 主进程 >34 分钟不死（资源全释放、只有进程挂）；短会话（1.9–3.7s）排队成功故恒绿。修复＝queue 失败即强退＋5s watchdog。⇒ 新插件/宿主凡有「主线程排队执行退出闭包」的形态，必须加失败强退兜底与看门狗，且验收必须含长会话关窗负控。
   证据：`docs\验收\20261103-安装包用户视角验收.md` step7；`logs\verify-exit\exit-fix-negative-control.md`、`exitfix-p0.log`、`multiclose-p0.log`；PM-LOG L40（0.14.6 收口）。

6. **产物指纹必须现读现取，旧锚恒作废；装版实测必须报 bundle mtime＋sha16 自证未被覆盖**
   并行会话一天内三次重建产物（15:38/15:39/15:50:55 等），历史指纹（C5C97F64…/198C5E3F…）全部过期；装版资源目录曾被开发树产物覆盖成「混血版」导致两天掉两次登录态。⇒ 凡报「装版实测」必须附 entry.js/main.mjs 的 mtime＋sha16；引用锚点必须同批现算。
   证据：PM-LOG L346、L6167（装版 entry.js 锚 17/1/5/1 枚）；AGENTS.md「读数现算」「真机取证环境」；`docs\验收\20261107-装版残留现场取证.md`。

7. **取数口径本身会造假读数：枚数≠行数、SimpleMatch 的 .Matches 恒空、字面锚 0 枚多为形态不符**
   压缩产物里同一锚多枚常落同一行（[regex]::Matches 读 2 枚 / Select-String 读 1 行）；`Select-String -SimpleMatch` 的 `.Matches.Count` 恒 0；git 中文路径默认八进制转义＋引号（需 `-c core.quotepath=false`）；字面串 0 命中第一反应应是「匹配式与真件形态不符」而非「缺件」。⇒ 新团队写判据：先现读一枚真件形态，再写匹配式；「0 枚」结论必须附真件对照证据。
   证据：AGENTS.md「读数现算」族（2026-11-16 ㉛ / 11-17 / 11-19 / 11-20 各款）；`docs\验收\20261119-卡16现场验收-dev装版档案隔离.md`。

8. **dev 与装版共用 8760 端口与 EBWebView 档案，identifier 分档解不开端口**
   裸 `cargo build` 会把 dev 壳静默换回默认壳（identifier 烘进二进制）；dev 与装版各一套锁/档案但 8760 单一归属，谁先起谁占。⇒ 新插件真机取证前必须现读 exe 五值（bytes/mtime/FileVersion/blob16/sha16）＋正向判据（devStringHit）确认壳型。
   证据：AGENTS.md「真机取证环境」「钩与 CLI 判定」；`docs\验收\20261119-卡16现场验收-dev装版档案隔离.md`。

## 五、取数命令与输出（本次清单读数原样）

```powershell
# 验收报告 59 份：字节/行数/blob16（git hash-object 现读）
cd E:\NAS\deepseek-studio
Get-ChildItem "docs\验收" -File | ForEach-Object {
  $lines = (Get-Content $_.FullName).Count
  $blob  = git hash-object $_.FullName
  "{0}  {1}  {2}  {3}" -f $_.Name, $_.Length, $lines, $blob.Substring(0,16)
}

# 取证摘要 4 份：字节/行数/blob16
foreach ($f in @("pm-ban-forensics-digest.txt","pm-ban-forensics-digest2.txt","pm-ban-forensics-digest3.txt","pm-test-1130-digest.txt")) {
  $p = "logs\$f"
  $lines = (Get-Content $p).Count
  $blob  = git hash-object $p
  "{0}  {1}  {2}  {3}" -f $f, (Get-Item $p).Length, $lines, $blob.Substring(0,16)
}

# PM-LOG.md 台账规模与锚
Get-Item PM-LOG.md | Select-Object Length, LastWriteTime   # 2,692,902 B / 2026-11-28 21:43:21
(Get-Content PM-LOG.md).Count                                # 6244
Select-String -Path PM-LOG.md -Pattern 'GATE\s*#?\d{3}' | Select-Object -Last 25   # GATE#138–#142 位于 L6206–L6237
Select-String -Path PM-LOG.md -Pattern '40303|40003' | Select-Object -First 20     # L6125–L6181 风控三案
```

完整逐行输出已存 `E:\NAS\deepseek-studio\logs\asset-index-table.txt`（59 行验收报告表）。

## 六、未覆盖／说明

- 本清单未复跑任何 gate／测试／真机实例，全部读数为文件字节级现读。
- `docs\验收\_probe\`（34 个探针脚本与 DOM 普查 JSON）未逐件列表，属取证工具与中间产物，需要时按上表同一口径现取。
- PM-LOG.md 为 gitignore 协调台账（6,244 行），上表只摘与验收/封号取证相关的 9 组行；全量时间线以该文件为准。
- 本清单交付后，`assets\03-forensics\` 内新增文件时请沿用「字节＋行数＋blob16 现读现取」口径。
