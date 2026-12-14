---
name: qinghu-rednote-data
description: "青虎AI 小红书-数据查询：一站查询小红书关键词搜笔记、笔记数据与评论，博主数据与主页笔记，以及实时热搜榜，共 6 个数据工具。当用户搜小红书笔记，查某篇笔记的正文、点赞收藏评论或采集评论，查博主粉丝数据与主页笔记，看小红书热搜，或提出同类数据查询需求时必须触发。关键词：青虎AI、qhkit、青虎数据、小红书、RedNote、Xiaohongshu、搜笔记、笔记数据、评论采集、博主数据、主页笔记、热搜榜、种草。"
user-invocable: true
homepage: https://www.npmjs.com/package/@iqinghu/qhkit
metadata: {"openclaw":{"emoji":"📕","requires":{"bins":["qhkit"]},"install":[{"kind":"node","package":"@iqinghu/qhkit","bins":["qhkit"]}]}}
---

# 小红书-数据查询 | 青虎AI

一站查询小红书关键词搜笔记、笔记数据与评论，博主数据与主页笔记，以及实时热搜榜。

本技能把 小红书 的 6 个青虎数据工具收在一处：先在「工具一览」里按需求挑工具，再照「取数链路」补齐 ID 和口径，最后按「各工具入参」调用。数据通过 `qhkit mcp` 调用——**不需要、也不要去宿主环境里找或配置 MCP server**。

## 何时触发

- 「在小红书搜一下××」
- 「看看这篇小红书笔记的数据」
- 「采集这篇笔记的评论」
- 「这个小红书博主粉丝多少」
- 「把这个博主的笔记都拉下来」
- 「小红书现在什么最火」

## 工具一览

| 分组 | 工具 | 中文名 | 查什么 | 必填 | 单次基价（青虎积分） |
|---|---|---|---|---|---|
| 笔记 | `rednote_search_notes` | 小红书-关键词搜笔记 | 按关键词搜索小红书笔记，可选笔记类型、发布时间、排序方式 | `keyword` | 约 0.2（按量） |
| 笔记 | `rednote_note_content` | 小红书-笔记数据 | 按笔记链接获取小红书笔记的标题、正文、图片、点赞收藏评论等数据 | `note_url` | 约 0.2（按量） |
| 笔记 | `rednote_note_comments` | 小红书-笔记评论采集 | 按笔记链接采集小红书评论，可选排序、是否带二级回复 | `video_url` | 约 0.2（按量） |
| 博主与热榜 | `rednote_user_info` | 小红书-博主数据 | 按主页链接采集小红书博主的粉丝数、获赞收藏、简介等 | `user_url` | 约 0.2（按量） |
| 博主与热榜 | `rednote_user_notes` | 小红书-博主主页笔记 | 按主页链接采集小红书博主发布的笔记列表 | `user_url` | 约 0.2（按量） |
| 博主与热榜 | `hot_rednote_rank` | 小红书-热搜榜 | 获取小红书实时热搜榜 | 无 | 约 1 |

基价是 2026-10 快照，会调整；「按量」表示按返回条数计费，实扣以调用返回的 `credits` 为准。

## 取数链路

- 笔记类工具按笔记链接查，博主类按主页链接查；用户只给了标题或博主名时，先用 `rednote_search_notes` 搜到链接。
- 评论采集 `rednote_note_comments` 的链接参数名是 `video_url`（图文笔记也填这里），`fetch_replies=true` 带二级回复。
- 用户没说清的**必填项**（站点、时间周期、ID 等）先问清楚或按上面的规则取值，不要猜；拿不到的 ID 从对应工具的返回里取，**不要凭印象编**。

## 调用流程

```bash
qhkit mcp describe '{"names":["rednote_search_notes","rednote_note_content","rednote_note_comments"]}'   # ① 本会话首次调用前查最新入参与计费（免费，可一次查多个工具）
qhkit mcp estimate '{"names":["rednote_search_notes","rednote_note_content","rednote_note_comments"]}'   # ② 单次基价（青虎积分，免费）
qhkit mcp call     '{"name":"rednote_search_notes","params":{"keyword":"<关键词>"}}'   # ③ 一次调一个工具
```

- `describe` / `estimate` 的 `names` 填本次要用的工具（上面只是示意）；`call` 的 `params` 照 `describe` 返回的 `inputSchema` 填（下文入参表是快照，**以 describe 为准**），示例里的值只是占位，**不要原样提交**。
- 参数复杂或含中文 / 引号时，把 `{"name":...,"params":{...}}` 写进文件，用 `qhkit mcp call @params.json` 调用，避免 shell 转义问题。
- **Windows 防乱码**：Windows 上经 PowerShell 调 qhkit 时，stdout 里的中文会按系统代码页 GBK 解码成乱码（如「专图模型」变成「涓撳浘妯″瀷」），模型名、选项、报错都对不上——**看到乱码不要据此判断模型或选项不存在**。每条 qhkit 命令在同一行先切 UTF-8 再调用：`[Console]::OutputEncoding=[Text.Encoding]::UTF8; qhkit <命令> <action> @params.json`；仍有乱码时先运行 `qhkit --version`，低于 0.15.0 先执行 `npm i -g @iqinghu/qhkit@latest` 升级（官方源慢时加 `--registry=https://registry.npmmirror.com`），再加全局参数 `--out result.json`；stdout 只回一行纯 ASCII 的文件路径，再按 UTF-8 读该文件拿完整结果。PowerShell 5.1 还会吞掉命令行 JSON 里的双引号（报「json_args 解析失败」），Windows 上参数一律写进文件走 `@params.json`。macOS / Linux / Git Bash 不受影响。

## 各工具入参（快照）

### 笔记

#### 小红书-关键词搜笔记 · `rednote_search_notes`

按关键词搜索小红书笔记，可选笔记类型、发布时间、排序方式。单次基价：约 0.2 青虎积分（按量）。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `noteTime` |  | string | 发布时间（默认：不限） 不限 一天之内 一周之内 半年之内 | 可选 `不限` / `一天之内` / `一周之内` / `半年之内` |
| `noteType` |  | string | 笔记类型（默认：综合） 综合 视频 图文 | 可选 `综合` / `视频` / `图文` |
| `page` |  | integer | 页码（默认为1），每页20条数据 | 例 `0` |
| `sort` |  | string | 排序方式（默认：综合排序） 综合排序 最热排序 最新排序 最多评论 最多收藏 | 可选 `综合排序` / `最热排序` / `最新排序` / `最多评论` / `最多收藏` |
| `keyword` | ✅ | string | 关键词 |  |

调用示例（占位值按需求替换）：`{"name":"rednote_search_notes","params":{"keyword":"<关键词>"}}`

#### 小红书-笔记数据 · `rednote_note_content`

按笔记链接获取小红书笔记的标题、正文、图片、点赞收藏评论等数据。单次基价：约 0.2 青虎积分（按量）。

线上说明：获取小红书笔记信息

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `note_url` | ✅ | string | 小红书笔记链接 |  |

调用示例（占位值按需求替换）：`{"name":"rednote_note_content","params":{"note_url":"<小红书笔记链接>"}}`

#### 小红书-笔记评论采集 · `rednote_note_comments`

按笔记链接采集小红书评论，可选排序、是否带二级回复。单次基价：约 0.2 青虎积分（按量）。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `sort_strategy` |  | string | 排序类型： 0 :综合 1 :最多点赞 2 :最新发布 | 可选 `0` / `1` / `2` |
| `video_url` | ✅ | string | 视频链接 |  |
| `page` |  | integer | 页数 | 例 `0` |

其他选填：`fetch_replies`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"rednote_note_comments","params":{"video_url":"<视频链接>"}}`

### 博主与热榜

#### 小红书-博主数据 · `rednote_user_info`

按主页链接采集小红书博主的粉丝数、获赞收藏、简介等。单次基价：约 0.2 青虎积分（按量）。

线上说明：采集小红书作者信息

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `user_url` | ✅ | string | 小红书主页链接 |  |

调用示例（占位值按需求替换）：`{"name":"rednote_user_info","params":{"user_url":"<小红书主页链接>"}}`

#### 小红书-博主主页笔记 · `rednote_user_notes`

按主页链接采集小红书博主发布的笔记列表。单次基价：约 0.2 青虎积分（按量）。

线上说明：采集小红书主页作品

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `user_url` | ✅ | string | 小红书主页链接 |  |
| `page` |  | integer | 页数，1页20条作品数据 | 例 `0` |

调用示例（占位值按需求替换）：`{"name":"rednote_user_notes","params":{"user_url":"<小红书主页链接>"}}`

#### 小红书-热搜榜 · `hot_rednote_rank`

获取小红书实时热搜榜。单次基价：约 1 青虎积分。

线上说明：获取小红书热搜榜数据

调用示例（占位值按需求替换）：`{"name":"hot_rednote_rank","params":{}}`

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

- 本技能负责 小红书 上表列出的 6 个数据工具。用户要的数据超出这些工具的返回范围时，用同系列技能补齐，**不要用名字相近的工具凑合，也不要改用浏览器抓网页**。
- 要做完整分析（选品决策、竞品拆解、蓝海挖掘、内容运营等多步编排）时，转交同系列场景技能：「小红书-社媒运营专家 | 青虎AI」（`qinghu-rednote-social`）、「小红书-种草码生成 | 青虎AI」（`qinghu-rednote-publish-code`）。
- 同系列数据技能：「全网热榜 | 青虎AI」（`qinghu-hot-search`）。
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
