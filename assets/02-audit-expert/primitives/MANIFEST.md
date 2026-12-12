# primitives 资产清单（Studio 汇总 2026-12-12）

来源：`E:\NAS\deepseek-studio\src\capabilities\`，逐字复制（Copy-Item），原件未动。
拷贝核验：23 枚资产源 vs 副本 字节数 + SHA256 全部逐字相等（0 差异）。
sha16 列 = 文件 SHA256 前 8 字节（`ToString('x2')` 拼串后 `[regex]::Replace($hex,'(..)','$1 ').Trim()` 机器断形态）；blob16 = `git hash-object` 现算入库锚。

| 文件 | 源路径 | 字节 | 行数 | sha16(前8字节断形态) | blob16 | 直接搬 / 需适配 / 只留规格 | 可搬要点（一句话） |
|---|---|---|---|---|---|---|---|
| search-files.ts | src\capabilities\search-files.ts | 23155 | 578 | aa 41 65 32 54 0b db 6c | a16104979c61eb71c0353f7886b50616411f43c9 | 需适配 | 离线文件检索：root 由调用方注入、只在注入 root 内遍历、不跟随符号链接、越界路径一律丢弃（不依赖调用方授权）；失败一律 {ok:false,error:码} 不抛异常。搬运需带 `host/workspace` 的 WorkspaceContext 类型与 `capabilities/types`。 |
| web-fetch.ts | src\capabilities\web-fetch.ts | 5472 | 174 | ed d6 ba fd 2b 0e 9c 64 | 97b4ba097823ed05fe0076ddad57592980156dad | 直接搬 | URL 抓取纯逻辑（校验/超时竞态/大小上限/重定向上限/正文抽取），transport 注入、缺省 fail-closed 返 io-error，不真连网络。 |
| web-search.ts | src\capabilities\web-search.ts | 3081 | 88 | 8a c4 66 a1 f0 23 2c ee | 073c906da8047516cb3a09f20915478db1bbf373 | 直接搬 | 搜索查询构造+fixture 稳健映射：解析坏数据不崩、返回空 items 不抛异常；原始结果由调用方注入，缺省=通道未配置。 |
| types.ts | src\capabilities\types.ts | 2842 | 60 | e8 aa 6b 3e e1 a6 a6 b6 | b0b9b9d5e121d560d5c141ec081bbe6adfaa30cf | 直接搬 | 能力执行契约：ExecuteResult（ok+data/error+content/details/isError/terminate），失败用错误码不用异常= fail-closed 可呈现；CapabilityContext 的 allowOutsideWorkspace 只能由宿主填、绝不从调用方 params 读。 |
