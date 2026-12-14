---
name: qinghu-bilibili-data
description: "青虎AI B站-数据查询：一站查询 B 站关键词搜视频、视频数据与评论，UP 主数据与投稿视频，以及实时热搜榜，共 6 个数据工具。当用户搜 B 站视频，查某个 B 站视频的播放、投币、收藏等数据或采集评论，查 UP 主粉丝数据与投稿视频，看 B 站热搜，或提出同类数据查询需求时必须触发。关键词：青虎AI、qhkit、青虎数据、B站、哔哩哔哩、Bilibili、搜视频、视频数据、播放量、投币、评论采集、UP主、投稿视频、热搜榜。"
user-invocable: true
homepage: https://www.npmjs.com/package/@iqinghu/qhkit
metadata: {"openclaw":{"emoji":"📺","requires":{"bins":["qhkit"]},"install":[{"kind":"node","package":"@iqinghu/qhkit","bins":["qhkit"]}]}}
---

# B站-数据查询 | 青虎AI

一站查询 B 站关键词搜视频、视频数据与评论，UP 主数据与投稿视频，以及实时热搜榜。

本技能把 B站 的 6 个青虎数据工具收在一处：先在「工具一览」里按需求挑工具，再照「取数链路」补齐 ID 和口径，最后按「各工具入参」调用。数据通过 `qhkit mcp` 调用——**不需要、也不要去宿主环境里找或配置 MCP server**。

## 何时触发

- 「在 B 站搜一下××」
- 「这个 B 站视频数据怎么样」
- 「采集这个 B 站视频的评论」
- 「这个 UP 主粉丝多少」
- 「拉一下这个 UP 主的全部投稿」
- 「B 站现在什么最火」

## 工具一览

| 分组 | 工具 | 中文名 | 查什么 | 必填 | 单次基价（青虎积分） |
|---|---|---|---|---|---|
| 视频 | `bilibili_search_video` | B站-关键词搜视频 | 按关键词搜索 B 站视频，返回标题、时长、播放、收藏、弹幕、是否合作视频等 | `keyword` | 约 0.2（按量） |
| 视频 | `bilibili_video_data` | B站-视频数据 | 按视频链接解析 B 站视频的播放、点赞、投币、收藏、分享、评论数等 | `video_url` | 约 0.2（按量） |
| 视频 | `bilibili_video_comments` | B站-视频评论采集 | 按视频链接采集 B 站视频下的全部评论 | `video_url` | 约 0.2（按量） |
| UP 主与热榜 | `bilibili_user_info` | B站-UP主数据 | 按主页链接获取 B 站 UP 主的账号名、签名、关注数、粉丝数、获赞数、播放量 | `user_url` | 约 0.2（按量） |
| UP 主与热榜 | `bilibili_user_videos` | B站-UP主投稿视频 | 按主页链接获取 UP 主的投稿视频列表，含播放、点赞、投币、收藏、转发、评论等 | `user_url`、`page` | 约 0.2（按量） |
| UP 主与热榜 | `hot_bilibili_rank` | B站-热搜榜 | 获取哔哩哔哩实时热搜榜 | 无 | 约 0.2（按量） |

基价是 2026-10 快照，会调整；「按量」表示按返回条数计费，实扣以调用返回的 `credits` 为准。

## 取数链路

- 视频类工具按视频链接查，UP 主类按主页链接查；用户只给了标题或 UP 主名时，先用 `bilibili_search_video` 搜到链接。
- `bilibili_search_video`、`bilibili_user_videos` 的 `page` 是要拉取的总页数，不是页码。
- 用户没说清的**必填项**（站点、时间周期、ID 等）先问清楚或按上面的规则取值，不要猜；拿不到的 ID 从对应工具的返回里取，**不要凭印象编**。

## 调用流程

```bash
qhkit mcp describe '{"names":["bilibili_search_video","bilibili_video_data","bilibili_video_comments"]}'   # ① 本会话首次调用前查最新入参与计费（免费，可一次查多个工具）
qhkit mcp estimate '{"names":["bilibili_search_video","bilibili_video_data","bilibili_video_comments"]}'   # ② 单次基价（青虎积分，免费）
qhkit mcp call     '{"name":"bilibili_search_video","params":{"keyword":"<搜索关键词>"}}'   # ③ 一次调一个工具
```

- `describe` / `estimate` 的 `names` 填本次要用的工具（上面只是示意）；`call` 的 `params` 照 `describe` 返回的 `inputSchema` 填（下文入参表是快照，**以 describe 为准**），示例里的值只是占位，**不要原样提交**。
- 参数复杂或含中文 / 引号时，把 `{"name":...,"params":{...}}` 写进文件，用 `qhkit mcp call @params.json` 调用，避免 shell 转义问题。
- **Windows 防乱码**：Windows 上经 PowerShell 调 qhkit 时，stdout 里的中文会按系统代码页 GBK 解码成乱码（如「专图模型」变成「涓撳浘妯″瀷」），模型名、选项、报错都对不上——**看到乱码不要据此判断模型或选项不存在**。每条 qhkit 命令在同一行先切 UTF-8 再调用：`[Console]::OutputEncoding=[Text.Encoding]::UTF8; qhkit <命令> <action> @params.json`；仍有乱码时先运行 `qhkit --version`，低于 0.15.0 先执行 `npm i -g @iqinghu/qhkit@latest` 升级（官方源慢时加 `--registry=https://registry.npmmirror.com`），再加全局参数 `--out result.json`；stdout 只回一行纯 ASCII 的文件路径，再按 UTF-8 读该文件拿完整结果。PowerShell 5.1 还会吞掉命令行 JSON 里的双引号（报「json_args 解析失败」），Windows 上参数一律写进文件走 `@params.json`。macOS / Linux / Git Bash 不受影响。

## 各工具入参（快照）

### 视频

#### B站-关键词搜视频 · `bilibili_search_video`

按关键词搜索 B 站视频，返回标题、时长、播放、收藏、弹幕、是否合作视频等。单次基价：约 0.2 青虎积分（按量）。

线上说明：获取 B站搜索视频信息，包括视频URL、标题、简介、时长、收藏数、封面、播放量、评论数、发布时间、弹幕量、是否合作视频。page等于总页数，而非页码

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `page` |  | integer | 页数，page=1为20条，page=2为40条 | 例 `1` |
| `keyword` | ✅ | string | 搜索关键词 |  |

其他选填：`cookie`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"bilibili_search_video","params":{"keyword":"<搜索关键词>"}}`

#### B站-视频数据 · `bilibili_video_data`

按视频链接解析 B 站视频的播放、点赞、投币、收藏、分享、评论数等。单次基价：约 0.2 青虎积分（按量）。

线上说明：解析 B站视频详情数据，包括作者名、作者ID、投币数、封面、发布时间、描述、时长、收藏数、点赞数、原始网址、播放量、评论数、分享数、短链接、标题、去水印下载链接

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `video_url` | ✅ | string | B站视频链接 |  |

调用示例（占位值按需求替换）：`{"name":"bilibili_video_data","params":{"video_url":"<B站视频链接>"}}`

#### B站-视频评论采集 · `bilibili_video_comments`

按视频链接采集 B 站视频下的全部评论。单次基价：约 0.2 青虎积分（按量）。

线上说明：获取 B站视频下全部评论

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `video_url` | ✅ | string | B站视频链接 |  |

调用示例（占位值按需求替换）：`{"name":"bilibili_video_comments","params":{"video_url":"<B站视频链接>"}}`

### UP 主与热榜

#### B站-UP主数据 · `bilibili_user_info`

按主页链接获取 B 站 UP 主的账号名、签名、关注数、粉丝数、获赞数、播放量。单次基价：约 0.2 青虎积分（按量）。

线上说明：获取 B站用户公开信息，包括账号名、个性签名、ID号、关注数、粉丝数、获赞数、播放量、头像链接

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `user_url` | ✅ | string | B站用户主页链接 |  |

其他选填：`cookie`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"bilibili_user_info","params":{"user_url":"<B站用户主页链接>"}}`

#### B站-UP主投稿视频 · `bilibili_user_videos`

按主页链接获取 UP 主的投稿视频列表，含播放、点赞、投币、收藏、转发、评论等。单次基价：约 0.2 青虎积分（按量）。

线上说明：获取 B站用户下所有作品信息，包括标题、账号名、发布时间、时长、播放量、点赞量、投币量、收藏量、转发量、评论量、描述、作品ID、封面、下载链接、分享链接。page等于总页数，而非页码

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `user_url` | ✅ | string | B站用户主页链接 |  |
| `page` | ✅ | integer | 页数 |  |
| `sort` |  | string | 排序方式 views：最多播放 pubdate：最新发布 | 可选 `views` / `pubdate` |

调用示例（占位值按需求替换）：`{"name":"bilibili_user_videos","params":{"user_url":"<B站用户主页链接>","page":1}}`

#### B站-热搜榜 · `hot_bilibili_rank`

获取哔哩哔哩实时热搜榜。单次基价：约 0.2 青虎积分（按量）。

线上说明：获取哔哩哔哩热搜榜数据

调用示例（占位值按需求替换）：`{"name":"hot_bilibili_rank","params":{}}`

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

- 本技能负责 B站 上表列出的 6 个数据工具。用户要的数据超出这些工具的返回范围时，用同系列技能补齐，**不要用名字相近的工具凑合，也不要改用浏览器抓网页**。
- 要做完整分析（选品决策、竞品拆解、蓝海挖掘、内容运营等多步编排）时，转交同系列场景技能：「B站-社媒运营专家 | 青虎AI」（`qinghu-bilibili-social`）。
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
