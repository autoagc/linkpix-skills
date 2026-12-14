---
name: qinghu-shipinhao-data
description: "青虎AI 视频号-数据查询：一站查询微信视频号账号主页资料与认证信息、账号作品列表与账号内搜索、作品详情与评论、作品分享链接、合集与合集内视频、直播回放与直播间详情，以及视频号 ID 转 username，共 12 个数据工具。当用户查视频号账号资料、认证主体、作品列表，在某个视频号里搜视频，查作品详情与评论、生成分享链接，看合集、直播回放或直播间详情，或提出同类数据查询需求时必须触发。关键词：青虎AI、qhkit、青虎数据、视频号、微信视频号、账号资料、认证信息、作品列表、作品详情、作品评论、分享链接、合集、直播回放、直播间、finder username。"
user-invocable: true
homepage: https://www.npmjs.com/package/@iqinghu/qhkit
metadata: {"openclaw":{"emoji":"📹","requires":{"bins":["qhkit"]},"install":[{"kind":"node","package":"@iqinghu/qhkit","bins":["qhkit"]}]}}
---

# 视频号-数据查询 | 青虎AI

一站查询微信视频号账号主页资料与认证信息、账号作品列表与账号内搜索、作品详情与评论、作品分享链接、合集与合集内视频、直播回放与直播间详情，以及视频号 ID 转 username。

本技能把 视频号 的 12 个青虎数据工具收在一处：先在「工具一览」里按需求挑工具，再照「取数链路」补齐 ID 和口径，最后按「各工具入参」调用。数据通过 `qhkit mcp` 调用——**不需要、也不要去宿主环境里找或配置 MCP server**。

## 何时触发

- 「把视频号 ID 转成 username」
- 「查一下这个视频号的数据」
- 「这个视频号是谁在运营」
- 「把这个视频号的作品拉下来」
- 「在这个视频号里找讲××的视频」
- 「这条视频号视频的数据」
- 「采集这条视频号视频的评论」
- 「给这条视频号作品生成分享链接」
- 「这个视频号有哪些合集」
- 「把这个合集里的视频都拉下来」
- 「这个视频号多久直播一次」
- 「查一下这个视频号直播间」

## 工具一览

| 分组 | 工具 | 中文名 | 查什么 | 必填 | 单次基价（青虎积分） |
|---|---|---|---|---|---|
| 账号 | `fetch_channel_id_to_username` | 视频号-ID转username | 把 sph 开头的视频号 ID 转成后续接口需要的 finder username（v2_...@finder） | `channel_id` | 以实际扣费为准 |
| 账号 | `fetch_user_profile` | 视频号-账号主页资料 | 查询视频号账号主页资料与统计信息，用于账号画像与运营分析 | `username` | 约 1 |
| 账号 | `fetch_channel_info` | 视频号-账号认证信息 | 查询视频号账号的 IP 属地、认证主体、主体类型、服务类别、认证时间等 | `username` | 约 1 |
| 账号 | `fetch_user_videos` | 视频号-账号作品列表 | 查询视频号账号发布的作品列表，支持游标翻页 | `username` | 约 1 |
| 账号 | `fetch_search_channel_videos` | 视频号-账号内搜视频 | 在指定视频号账号内按关键词搜索视频 | `keyword`、`username` | 约 1 |
| 作品 | `fetch_video_detail` | 视频号-作品详情 | 按 object_id、export_id 或分享短链查询视频号作品详情 | 无 | 约 1 |
| 作品 | `fetch_video_comments` | 视频号-作品评论 | 查询视频号作品评论，支持翻页与展开二级回复 | `object_id` | 约 1 |
| 作品 | `fetch_video_share_url` | 视频号-生成作品分享链接 | 按作品 object_id 生成视频号作品分享短链 | `object_id` | 以实际扣费为准 |
| 合集与直播 | `fetch_user_collections` | 视频号-合集列表 | 查询视频号账号发布的合集列表，返回合集 topic_id / topic_type | `username` | 约 1 |
| 合集与直播 | `fetch_collection_videos` | 视频号-合集内视频 | 按合集 topic_id 查询合集内的视频列表，支持游标翻页 | `topic_id` | 约 1 |
| 合集与直播 | `fetch_live_history` | 视频号-直播回放列表 | 查询视频号账号的直播回放列表，用于直播频次与回放素材分析 | `username` | 约 1 |
| 合集与直播 | `fetch_live_detail` | 视频号-直播间详情 | 按 live_id 查询视频号直播间详情 | `live_id` | 约 1 |

基价是 2026-10 快照，会调整；「按量」表示按返回条数计费，实扣以调用返回的 `credits` 为准。

## 取数链路

- 账号类工具的 `username` 是 `v2_...@finder` 格式。用户只给了 `sph` 开头的视频号 ID 时，先用 `fetch_channel_id_to_username` 转换；也可从作品详情、作品列表的返回里取。
- 作品 `object_id` 从作品列表 / 账号内搜索的返回里取；作品详情也收 `export_id` 或分享短链 `share_url`。
- 合集内视频的 `topic_id` / `topic_type` 来自合集列表；直播间详情的 `live_id` 来自直播回放列表。
- 列表类工具用 `last_buffer` 游标翻页；作品评论传 `comment_id` 可展开二级回复。
- 用户没说清的**必填项**（站点、时间周期、ID 等）先问清楚或按上面的规则取值，不要猜；拿不到的 ID 从对应工具的返回里取，**不要凭印象编**。

## 调用流程

```bash
qhkit mcp describe '{"names":["fetch_channel_id_to_username","fetch_user_profile","fetch_channel_info"]}'   # ① 本会话首次调用前查最新入参与计费（免费，可一次查多个工具）
qhkit mcp estimate '{"names":["fetch_channel_id_to_username","fetch_user_profile","fetch_channel_info"]}'   # ② 单次基价（青虎积分，免费）
qhkit mcp call     '{"name":"fetch_channel_id_to_username","params":{"channel_id":"sphi9BjV8GK0Zsl"}}'   # ③ 一次调一个工具
```

- `describe` / `estimate` 的 `names` 填本次要用的工具（上面只是示意）；`call` 的 `params` 照 `describe` 返回的 `inputSchema` 填（下文入参表是快照，**以 describe 为准**），示例里的值只是占位，**不要原样提交**。
- 参数复杂或含中文 / 引号时，把 `{"name":...,"params":{...}}` 写进文件，用 `qhkit mcp call @params.json` 调用，避免 shell 转义问题。
- **Windows 防乱码**：Windows 上经 PowerShell 调 qhkit 时，stdout 里的中文会按系统代码页 GBK 解码成乱码（如「专图模型」变成「涓撳浘妯″瀷」），模型名、选项、报错都对不上——**看到乱码不要据此判断模型或选项不存在**。每条 qhkit 命令在同一行先切 UTF-8 再调用：`[Console]::OutputEncoding=[Text.Encoding]::UTF8; qhkit <命令> <action> @params.json`；仍有乱码时先运行 `qhkit --version`，低于 0.15.0 先执行 `npm i -g @iqinghu/qhkit@latest` 升级（官方源慢时加 `--registry=https://registry.npmmirror.com`），再加全局参数 `--out result.json`；stdout 只回一行纯 ASCII 的文件路径，再按 UTF-8 读该文件拿完整结果。PowerShell 5.1 还会吞掉命令行 JSON 里的双引号（报「json_args 解析失败」），Windows 上参数一律写进文件走 `@params.json`。macOS / Linux / Git Bash 不受影响。

## 各工具入参（快照）

### 账号

#### 视频号-ID转username · `fetch_channel_id_to_username`

把 sph 开头的视频号 ID 转成后续接口需要的 finder username（v2_...@finder）。单次基价：以实际扣费为准。

线上说明：将 sph 开头的视频号 ID 转换为视频号 finder username。适用于用户只提供公开视频号短号、后续接口又需要 v2_...@finder username 的场景。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `channel_id` | ✅ | string | 视频号 ID，sph 开头的短号 | 例 `sphi9BjV8GK0Zsl` |

其他选填：`raw`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"fetch_channel_id_to_username","params":{"channel_id":"sphi9BjV8GK0Zsl"}}`

#### 视频号-账号主页资料 · `fetch_user_profile`

查询视频号账号主页资料与统计信息，用于账号画像与运营分析。单次基价：约 1 青虎积分。

线上说明：获取视频号账号主页资料和统计信息，用于账号画像、主页基础信息读取和账号运营分析。入参 username 使用 v2_...@finder 格式。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `username` | ✅ | string | 视频号 finder username，v2_...@finder 格式 | 例 `v2_060000231003b20faec8c6e4811dc1d4c602ee30b0771bbcf220c67926bb76ab7702ac335a53@finder` |

其他选填：`raw`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"fetch_user_profile","params":{"username":"v2_060000231003b20faec8c6e4811dc1d4c602ee30b0771bbcf220c67926bb76ab7702ac335a53@finder"}}`

#### 视频号-账号认证信息 · `fetch_channel_info`

查询视频号账号的 IP 属地、认证主体、主体类型、服务类别、认证时间等。单次基价：约 1 青虎积分。

线上说明：获取指定视频号账号的更多信息，包括 IP 归属地、资料所在地、视频号 ID、认证服务单位、主体类型、新闻信息服务许可证、服务类别和认证时间等。入参 username 使用 v2_...@finder 格式，可通过作品详情、用户作品列表或视频号 ID 转 username 工具获取。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `username` | ✅ | string | 视频号 finder username，v2_...@finder 格式 | 例 `v2_060000231003b20faec8c6e4811dc1d4c602ee30b0771bbcf220c67926bb76ab7702ac335a53@finder` |

其他选填：`raw`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"fetch_channel_info","params":{"username":"v2_060000231003b20faec8c6e4811dc1d4c602ee30b0771bbcf220c67926bb76ab7702ac335a53@finder"}}`

#### 视频号-账号作品列表 · `fetch_user_videos`

查询视频号账号发布的作品列表，支持游标翻页。单次基价：约 1 青虎积分。

线上说明：获取指定视频号用户的作品列表，支持 last_buffer 游标翻页。raw=false 时返回精简解析结构，更适合后续媒体下载、作品详情和评论分析链路。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `username` | ✅ | string | 视频号 finder username，v2_...@finder 格式 | 例 `v2_060000231003b20faec8c6e4811dc1d4c602ee30b0771bbcf220c67926bb76ab7702ac335a53@finder` |

其他选填：`last_buffer`、`raw`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"fetch_user_videos","params":{"username":"v2_060000231003b20faec8c6e4811dc1d4c602ee30b0771bbcf220c67926bb76ab7702ac335a53@finder"}}`

#### 视频号-账号内搜视频 · `fetch_search_channel_videos`

在指定视频号账号内按关键词搜索视频。单次基价：约 1 青虎积分。

线上说明：在指定视频号账号内按关键词搜索视频。入参 username 为创作者 finder username，keyword 为 1 到 100 字的搜索关键词。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `keyword` | ✅ | string | 在该号内搜索的关键词，1-100 字 | 例 `新闻` |
| `username` | ✅ | string | 创作者 finder username，v2_...@finder 格式 | 例 `v2_060000231003b20faec8c6e4811dc1d4c602ee30b0771bbcf220c67926bb76ab7702ac335a53@finder` |

其他选填：`raw`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"fetch_search_channel_videos","params":{"username":"v2_060000231003b20faec8c6e4811dc1d4c602ee30b0771bbcf220c67926bb76ab7702ac335a53@finder","keyword":"新闻"}}`

### 作品

#### 视频号-作品详情 · `fetch_video_detail`

按 object_id、export_id 或分享短链查询视频号作品详情。单次基价：约 1 青虎积分。

线上说明：获取视频号作品详情。优先传 object_id；也支持传搜索结果中的 export_id，或在 object_id 与 export_id 都为空时传视频号分享短链 share_url。可选 object_nonce_id 用于提高命中率。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `object_id` |  | ['string', 'null'] | 作品 objectId，纯数字，优先级最高 | 例 `14941130915890399732` |

其他选填：`object_nonce_id`、`share_url`、`raw`、`export_id`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"fetch_video_detail","params":{}}`

#### 视频号-作品评论 · `fetch_video_comments`

查询视频号作品评论，支持翻页与展开二级回复。单次基价：约 1 青虎积分。

线上说明：获取指定视频号作品的评论列表，支持 last_buffer 游标翻页。传 comment_id 时可展开某条评论的二级回复，不传则查询一级评论。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `object_id` | ✅ | string | 作品 objectId，纯数字 | 例 `14941130915890399732` |

其他选填：`last_buffer`、`raw`、`comment_id`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"fetch_video_comments","params":{"object_id":"14941130915890399732"}}`

#### 视频号-生成作品分享链接 · `fetch_video_share_url`

按作品 object_id 生成视频号作品分享短链。单次基价：以实际扣费为准。

线上说明：根据视频号作品 object_id 生成作品分享链接，适合将详情页识别出的作品 ID 转换为可分享短链。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `object_id` | ✅ | string | 作品 objectId，纯数字 | 例 `14941130915890399732` |

其他选填：`raw`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"fetch_video_share_url","params":{"object_id":"14941130915890399732"}}`

### 合集与直播

#### 视频号-合集列表 · `fetch_user_collections`

查询视频号账号发布的合集列表，返回合集 topic_id / topic_type。单次基价：约 1 青虎积分。

线上说明：获取指定视频号账号发布的合集列表。返回的 topic_id、topic_type 可作为获取合集内视频工具的入参。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `username` | ✅ | string | 视频号 finder username，v2_...@finder 格式 | 例 `v2_060000231003b20faec8c6e4811dc1d4c602ee30b0771bbcf220c67926bb76ab7702ac335a53@finder` |

其他选填：`raw`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"fetch_user_collections","params":{"username":"v2_060000231003b20faec8c6e4811dc1d4c602ee30b0771bbcf220c67926bb76ab7702ac335a53@finder"}}`

#### 视频号-合集内视频 · `fetch_collection_videos`

按合集 topic_id 查询合集内的视频列表，支持游标翻页。单次基价：约 1 青虎积分。

线上说明：获取视频号指定合集内的视频列表，支持 last_buffer 游标翻页。topic_id 来自用户合集列表返回值，topic 与 username 可选但可提高命中率。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `topic` |  | ['string', 'null'] | 合集名，可选，提高命中 | 例 `早安中国` |
| `topic_id` | ✅ | string | 合集 ID，纯数字，来自 fetch_user_collections 的 topic_id | 例 `14616794565351966924` |
| `topic_type` |  | integer | 合集类型，默认 16，与 fetch_user_collections 返回的 topic_type 对齐 | 范围 0–1000 |
| `username` |  | ['string', 'null'] | 创作者 finder username，可选，提高命中 | 例 `v2_060000231003b20faec8c6e4811dc1d4c602ee30b0771bbcf220c67926bb76ab7702ac335a53@finder` |

其他选填：`last_buffer`、`raw`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"fetch_collection_videos","params":{"topic_id":"14616794565351966924"}}`

#### 视频号-直播回放列表 · `fetch_live_history`

查询视频号账号的直播回放列表，用于直播频次与回放素材分析。单次基价：约 1 青虎积分。

线上说明：获取指定视频号账号的直播回放列表，支持 last_buffer 游标翻页。适用于直播历史、回放素材和账号直播频次分析。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `flag` |  | integer | 拉取标志，默认 12 | 范围 0–1000 |
| `username` | ✅ | string | 视频号 finder username，v2_...@finder 格式 | 例 `v2_060000231003b20faec8cae1811ac4d5c702ea32b0771737aa785454f7f8177114cc4d248d66@finder` |

其他选填：`last_buffer`、`raw`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"fetch_live_history","params":{"username":"v2_060000231003b20faec8cae1811ac4d5c702ea32b0771737aa785454f7f8177114cc4d248d66@finder"}}`

#### 视频号-直播间详情 · `fetch_live_detail`

按 live_id 查询视频号直播间详情。单次基价：约 1 青虎积分。

线上说明：获取指定视频号直播间详情。必填 live_id，scene 默认 5；finder_username 可选，用于提高命中率。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `live_id` | ✅ | string | 直播 ID，纯数字 | 例 `2078950291205875194` |
| `finder_username` |  | ['string', 'null'] | 主播 finder username，可选，提高命中 | 例 `v2_060000231003b20faec8cae1811ac4d5c702ea32b0771737aa785454f7f8177114cc4d248d66@finder` |
| `scene` |  | integer | 进入场景，默认 5 | 范围 0–1000 |

其他选填：`raw`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"fetch_live_detail","params":{"live_id":"2078950291205875194"}}`

## 计费与授权

- 各工具的单次基价见「工具一览」；报价前先跑 `qhkit mcp estimate`（`names` 填本次要用的全部工具），以返回的 `baseCredits` 为准。标「按量」的按返回条数计费，报价说「约 X 积分起，以实际扣费为准」，大批量拉取前先说明。标「以实际扣费为准」的线上未收录基价，如实这样说，不要编数字。
- **本会话首次调用前**：把要调用的工具（中文名 + 用途）和预计积分一次性告诉用户，征得同意后本会话内不再重复询问；同一需求要连调上下游工具时，一起列出、一次授权。用户拒绝或只同意一部分时，未同意的不调用。
- 实扣以 `call` 返回的 `credits` 为准（**已经是青虎积分，不要再换算**）；业务数据里自带的「积分 / points」字段是数据源自己的口径，**不要引用**。
- 同一轮回复内付费调用不超过 10 次；还要更多数据时，先说明还差什么、要再调几次，征得同意后下一轮继续。
- 有付费调用的那一轮，在回复最末尾另起一行、单独一行写：`本次共消耗 X 青虎积分`（X 为本轮全部 `credits` 之和，小数按实际写）。

## 结果处理

- stdout 恒为一行 JSON。成功为 `{"ok":true,"stage":"done","name":...,"credits":...,"data":...}`；失败为 `{"ok":false,"stage":"...","message":"..."}`，把 `message` 原样转告用户。stderr 的提示行不是错误。
- **小结果**直接在 `data` 里。**大结果**返回 `large:true` + `file`（完整 JSON 的本地路径）+ `records`（记录数）/ `fields`（字段）/ `preview`（前几条）——后续筛选、统计、导出一律读 `file`，**不要逐行抄写，也不要凭预览推断全量**。
- 记录 ≥ 10 条时整理成表格文件交付（装了 `qinghu-excel-export` 技能就用它），不要把大数据集铺成聊天里的 markdown 表格；回复保持精简：结论 + 文件 + 不超过 5 行关键预览。
- **结论先行**：先回答用户真正关心的问题（值不值得做、谁最强、趋势向上还是向下），再给支撑数据；数字标明平台、站点、周期与样本量，不同站点或周期的数字不要混在一张表里比。
- `stage:"validate"`：本地校验没过，**未发起、未扣费**——按 `details.inputSchema` 改参数后重试。
- `stage:"call"` / `stage:"mcp"`：服务端失败（401/50x CLI 已自动重试过）。先 `qhkit config show` 确认密钥，再转述 message；参数问题先想清楚再改，**不要连环试错**——失败也可能扣费。
- **失败兜底**：未配置密钥、装不上 qhkit 或调用失败时不要空手结束：先一句话说明数据没拿到及原因（附密钥获取方式），再把用户的需求整理成可直接运行的调用方案——要用的工具、从链接里解析出的 ID、站点与周期等参数（写成 `params.json` 和对应命令），并说明拿到数据后怎么判断；**不要编造任何数据**，配置好密钥后照方案一条命令即可拿到。

## 能力边界

- 本技能负责 视频号 上表列出的 12 个数据工具。用户要的数据超出这些工具的返回范围时，用同系列技能补齐，**不要用名字相近的工具凑合，也不要改用浏览器抓网页**。
- 要做完整分析（选品决策、竞品拆解、蓝海挖掘、内容运营等多步编排）时，转交同系列场景技能：「视频号-社媒运营专家 | 青虎AI」（`qinghu-shipinhao-social`）。
- 其他平台 / 其他数据类型，或想按需求检索全部 200+ 个青虎数据工具，用总技能「青虎AI」（`qinghu-ai`，`qhkit mcp search`）。

## 环境自举（缺什么装什么，不要因环境缺失放弃任务）

本技能依赖 `qhkit` 命令（npm 包 `@iqinghu/qhkit`，**`mcp` 命令需 0.14.0+**），可完全独立安装。按顺序检测，缺失就地补齐：

1. **有 qhkit 吗？** `qhkit config show` 能跑通即就绪，跳到第 4 步。
2. **没有 qhkit 但有 node/npm** → 全局安装（推荐）：

   ```bash
   npm i -g @iqinghu/qhkit
   ```

   默认走 npm 官方源；官方源访问慢或超时（国内网络常见）时，再加镜像参数 `--registry=https://registry.npmmirror.com`（阿里维护的 npm 官方镜像，仅作网络兜底）。仅当全局安装因权限失败且无法提权时，才退而用 `npx @iqinghu/qhkit <命令> ...`（npx 必须写包全名）。
3. **连 node 都没有**（要求 Node ≥ 18）：先装 Node 再回到第 2 步。

   ```bash
   # Linux 二进制安装（装到用户目录，无需 root；先校验官方 SHA256 再解包）：
   cd /tmp && curl -fsSLO https://nodejs.org/dist/v22.22.3/node-v22.22.3-linux-x64.tar.xz
   cd /tmp && curl -fsSL https://nodejs.org/dist/v22.22.3/SHASUMS256.txt | grep ' node-v22.22.3-linux-x64.tar.xz$' | sha256sum -c -
   mkdir -p "$HOME/.local/lib" && tar -xJf /tmp/node-v22.22.3-linux-x64.tar.xz -C "$HOME/.local/lib"
   export PATH="$HOME/.local/lib/node-v22.22.3-linux-x64/bin:$PATH"
   ```

   校验行输出 `OK` 才继续；校验失败就删掉重下，**绝不解包未通过校验的文件**。nodejs.org 访问不通时，把两个下载 URL 的前缀 `https://nodejs.org/dist` 整体换成镜像 `https://registry.npmmirror.com/-/binary/node`（目录结构相同，SHASUMS256.txt 也有镜像，校验步骤不变）。`export PATH` 只对当前 shell 生效，跨命令调用时每个新 shell 都要先执行这行（或追加进 `~/.bashrc`）。macOS 用 `brew install node`；Windows 用 winget/官网安装包。arm64 机器把 `x64` 换成 `arm64`。
4. **密钥**：无密钥时（命令返回 `stage:"config"`），执行 `qhkit config set --token <密钥> --env prod`（密钥让用户打开 https://www.iqinghu.com/workbench/login?type=1&urlCode=1788417527636 注册/登录后，从 https://www.iqinghu.com/workbench/dashboard/api-keys 获取），或设环境变量 `QHKIT_TOKEN`。
5. **自检**：`qhkit config show` 输出脱敏配置即全部就绪。
   **核对站点（本技能对接国内版 iqinghu.com）**：`config show` 返回的 `site` 必须是 `cn`。是 `intl`（`baseHost` 为 autoagc.com）说明本机残留了国际版配置——**不要按国际站引导用户取密钥，也不要拿国际站的模型清单答复**（那边是 `gpt-image-2` / `gemini-3.1-flash` 这类底层模型名，和本技能对不上）；直接把第 4 步的国内站取密钥文案发给用户，拿到密钥后执行 `qhkit config set --token <密钥> --env prod` 覆盖。`source` 为 `env` 时配置来自环境变量，要请用户删掉 `QHKIT_TOKEN` / `QHKIT_ENV` 或把 `QHKIT_ENV` 改成 `prod`。只有用户明确说自己用的是国际版（AutoAGC）账号时才保留 intl。调用报 401 / 未登录时同样先跑 `config show` 核对站点：国内版密钥配在国际站必然 401。

**升级**：命令返回 `{"ok":false,"stage":"version",...}`（版本门禁，message 里就是升级命令），或返回 `stage:"runtime"` 且 message 为「未知命令：mcp」（本机 qhkit 太老），都先升级再重试原命令：

```bash
npm i -g @iqinghu/qhkit@latest
```

官方源慢或超时时同样加 `--registry=https://registry.npmmirror.com`。安装/配置失败时把具体报错告诉用户（常见：无写权限 → 提示用户提权或改用 npx；无网络 → 让用户处理网络）。
