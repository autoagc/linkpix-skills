---
name: qinghu-material-library
description: "青虎AI 爆款素材库（qhkit material）：覆盖抖音、小红书、视频号电商爆款图文与带货视频，通过 qhkit CLI 支持按两级行业、来源平台、内容类型与关键词筛选，查看作品详情与互动数据、管理账号收藏，并一键创建视频/图文复刻草稿、衔接图文复刻生成（qhkit graphic）、爆款视频拆脚本（qhkit video-inspire）及查询创意/深度复刻成片。当用户要找爆款素材、行业爆款案例、抖音/小红书/视频号带货参考、查看爆款详情文案与互动数据、收藏或取消收藏爆款、把爆款加入视频复刻/图文复刻草稿、按爆款视频拆脚本或查询复刻任务成片时触发。关键词：青虎AI、qhkit、爆款素材库、爆款案例、行业爆款、抖音爆款、小红书爆款、视频号爆款、带货视频、爆款图文、找带货参考、收藏爆款、素材复刻、图文复刻、视频复刻、深度复刻、视频二创。"
user-invocable: true
homepage: https://www.npmjs.com/package/@iqinghu/qhkit
metadata: {"openclaw":{"emoji":"🔥","requires":{"bins":["qhkit"]},"install":[{"kind":"node","package":"@iqinghu/qhkit","bins":["qhkit"]}]}}
---

# 爆款素材库 | 青虎AI

面向电商运营、短视频创作者与投放团队，通过 `qhkit material` 命令完成：**按两级行业与来源平台筛选爆款素材 → 查看图文/视频完整详情与原平台链接 → 管理账号收藏 → 一键创建视频/图文复刻草稿 → 衔接图文复刻生成（`qhkit graphic`）、爆款视频拆脚本（`qhkit video-inspire`）与深度复刻成片查询**。无需额外配置 MCP Server。

## 何时触发

- 「帮我找美妆个护 / 服饰穿搭的抖音爆款带货视频」
- 「看看爆款素材库里小红书热门图文参考」
- 「打开这条爆款素材的详情 / 正文 / 互动数据」
- 「帮我收藏 / 取消收藏这条爆款素材」「看看我收藏的爆款素材」
- 「把这几条爆款素材加入视频复刻 / 图文复刻草稿」「直接帮我复刻这条图文」
- 「按这条爆款视频拆脚本」「看看我的视频复刻 / 深度复刻任务出片没」

## 命令与动作清单（qhkit CLI）

| 命令 | 作用 | 是否扣积分 |
| --- | --- | --- |
| `qhkit material industries` | 查线上两级行业目录（一级行业大类 + 二级行业子类） | 免费（只读，免确认） |
| `qhkit material counts` | 查素材总数、收藏总数与一级行业分类计数（可选 `contentType`） | 免费（只读，免确认） |
| `qhkit material items` | 按内容类型、来源平台、两级行业、关键词分页筛选爆款素材 | 免费（只读，免确认） |
| `qhkit material detail` | 按 `materialId` 查完整标题、正文、作者、多图/封面、点赞/评论/收藏/分享、`source_url` 与收藏状态 | 免费（只读，免确认） |
| `qhkit material favorites` | 查看当前账号收藏夹（支持 `contentType`、`keyword`、`sortBy` 分页） | 免费（只读，免确认） |
| `qhkit material favorite` / `unfavorite` | 幂等收藏或取消收藏单条素材，随时可撤销 | 免费（免确认） |
| `qhkit material draft` | `mode="video" \| "graphic"` 将 1~20 条素材加入复刻草稿箱并返回工作台链接 `workbench_url` | 免费（建草稿不扣分，免确认） |
| `qhkit material tasks` / `task-detail` / `task-delete` | 查询或删除创意复刻 / 深度复刻（Video Agent）任务（`task-detail` 含主成片 `main_video` 与无字幕洁净版 `clean_video`） | 免费 |
| `qhkit graphic ...`（下游衔接） | 图文复刻草稿管理、抓原帖、配商品卖点、精准报价（`quote`）、提交生成（`submit`/`batch-submit`/`retry`）、查进度与改文案 | 查询/配置免费；`submit`/`batch-submit`/`retry` **扣积分（须先 `quote` 报价并经用户确认）** |
| `qhkit video-inspire generate` / `status`（下游衔接） | 对单条视频素材的 `source_url` 提取爆款视频脚本 | **扣积分（无事前精准报价，须先经用户确认）** |

## 调用契约

- 形式：`qhkit material <action> '<json>'`，参数含中文/引号或在 Windows PowerShell 下优先写进文件走 `qhkit material <action> @params.json`。参数字段同时兼容 camelCase（如 `materialId`、`contentType`）与 snake_case（如 `material_id`、`content_type`）。
- **Windows 防乱码**：Windows 上经 PowerShell 调 qhkit 时，stdout 里的中文会按系统代码页 GBK 解码成乱码，看到乱码不要据此判断行业或素材不存在。每条命令在同一行先切 UTF-8 再调用：`[Console]::OutputEncoding=[Text.Encoding]::UTF8; qhkit material items @params.json`；仍有乱码时加全局参数 `--out result.json`，stdout 只回一行纯 ASCII 文件路径，再按 UTF-8 读该文件拿完整结果。PowerShell 5.1 会吞掉命令行 JSON 里的双引号，Windows 上参数一律写进文件走 `@params.json`。macOS / Linux / Git Bash 不受影响。
- stdout 恒为一行 JSON；成功 `{"ok":true,...}`，失败 `{"ok":false,"stage":"...","message":"..."}` 且退出码 1，把 `message` 原样转告用户。stderr 提示行不是错误。

## 标准工作流

### Step 1：确认行业与规模（免费）

```bash
# 不确定精确行业名时先查两级行业树，不要编造行业名
qhkit material industries

# 可选：查全库总数、收藏数与一级行业分布（contentType 可省或填 VIDEO / IMAGE）
qhkit material counts '{"contentType":"VIDEO"}'
```

### Step 2：检索与筛选爆款素材（免费）

```bash
qhkit material items '{"contentType":"VIDEO","platform":"douyin","industryGroup":"服饰鞋包","industry":"女装","keyword":"针织衫","sortBy":"like","page":1,"size":20}'
```

- 参数说明：
  - `contentType`：`"VIDEO"` 或 `"IMAGE"`（缺省为全部）
  - `platform`：`"douyin"`（抖音）、`"xiaohongshu"`（小红书）、`"weixin"`（视频号），缺省为全部
  - `industryGroup`（一级行业大类）、`industry`（二级行业子类）、`keyword`（最长 100 字）
  - `sortBy`：`"like"`（按点赞数，默认）或 `"published"`（按发布时间）
  - `page`（正整数，默认 1）、`size`（1~50，默认 20）
- 根据返回的 `total` 与 `has_more` 判断是否还有下一页；结果较多时先展示精选 Top 条目并注明总数与筛选条件。

### Step 3：查看完整详情（免费）

```bash
qhkit material detail '{"materialId":101}'
```

- 返回完整正文（`body`）、作者、多图（`images`）或封面（`cover_url`）、点赞/评论/收藏/分享互动数、原平台链接（`source_url`）与收藏状态。

### Step 4：管理账号收藏（免费）

```bash
# 收藏 / 取消收藏
qhkit material favorite   '{"materialId":101}'
qhkit material unfavorite '{"materialId":101}'

# 查看我的收藏夹（sortBy 支持 "like" 默认 / "recent_favorite" 最近收藏）
qhkit material favorites  '{"contentType":"IMAGE","sortBy":"recent_favorite","page":1,"size":20}'
```

### Step 5：发起复刻（草稿 / 图文复刻闭环 / 视频拆脚本与成片查询）

#### A. 创建复刻草稿（免费，视频 / 图文通用）

```bash
qhkit material draft '{"mode":"graphic","materialIds":[101,102]}'
# mode="video" 创建视频复刻草稿；每次 1~20 个正整数 ID
```

- 返回新建草稿列表与工作台入口 `workbench_url`（图文模式自动附带 `?tab=graphic`）。

#### B. 图文复刻对话内闭环（也可直接用专项技能 `qinghu-graphic-replication`）

```bash
qhkit graphic list-drafts                                                     # 查草稿 ID（免费）
qhkit graphic acquire-draft '{"draftId":"<draft_id>"}'                        # 抓取原帖图文（免费）
qhkit graphic update-draft  @draft_params.json                                # 配商品/卖点/规格，本地商品图自动上传（免费）
qhkit graphic quote         '{"draftId":"<draft_id>"}'                        # 精准报价（免费）→ 必须等用户确认！
qhkit graphic submit        '{"draftId":"<draft_id>"}'                        # 用户同意后单条提交（扣积分）
qhkit graphic batch-submit  '{"draftIds":["<id1>","<id2>"]}'                  # 用户同意后批量提交（扣积分）
qhkit graphic get-record    '{"recordId":"<record_id>"}'                      # 查进度与成品图/文案（免费）
qhkit graphic retry         '{"recordId":"<record_id>","imageIndex":2}'       # 经确认后局部重绘失败图（扣积分，省 imageIndex 重试全部失败图）
qhkit graphic update-copy   '{"recordId":"<record_id>","copyTitle":"...","copyBody":"..."}' # 改文案（免费）
```

#### C. 视频复刻（拆脚本与查成片）

- **单条视频拆脚本（扣积分）**：从 `detail` 读取 `source_url`，向用户明确说明「爆款拆脚本无事前精准报价接口，以实际扣费为准」并取得用户确认后执行：
  ```bash
  qhkit video-inspire generate '{"resourceUrl":"<source_url>"}'
  qhkit video-inspire status   '{"inspireTaskId":276}'
  ```
- **查询 / 清理创意复刻与深度复刻任务（免费）**：
  ```bash
  # 混排列表：recordType=ALL|CREATIVE|DEEP，status=PROCESSING|SUCCESS|FAILED，pageSize 最大 100
  qhkit material tasks '{"recordType":"ALL","status":"SUCCESS","pageNum":1,"pageSize":20}'
  # 详情（含 deliveries：主成片 main_video 与无字幕洁净版 clean_video）
  qhkit material task-detail '{"taskId":"<task_id>"}'
  # 删除已完成/失败/待确认任务（删除前建议先与用户确认）
  qhkit material task-delete '{"taskId":"<task_id>"}'
  ```

## 输出、计费与合规约束

- **视频不本地播放**：展示视频素材时仅呈现封面图（`cover_url`）、标题、行业/平台标签、时长、互动数据与原平台链接（`source_url`），引导用户跳转原平台观看，不伪造或承诺提供本地视频直链。
- **不编造价格与数据**：`qhkit material` 全部动作均免费；触发 `qhkit graphic submit` / `batch-submit` 前必须先走 `qhkit graphic quote` 精准报价并获用户明确同意；触发 `qhkit graphic retry` 或 `qhkit video-inspire generate` 前也必须明确告知并获用户同意。
- **错误兜底**：
  - `stage="scope"`：当前 OAuth 授权暂未放行该接口，告知可改用 API Key（`qhkit config set --token <密钥> --env prod`）或联系开通，不重复重试。
  - `stage="config"`：提示运行 `qhkit config show` 核对站点与密钥，按下方环境自举重新配置。
  - `detail` 返回 `stage="params"` 且 `status=404`：明确告知该素材不存在或已下架，建议重新筛选。
  - **失败兜底**：未配置密钥、装不上 qhkit 或调用失败时不要空手结束：先说明原因并附密钥获取入口，再把用户需求整理成可直接执行的 `@params.json` 与对应 `qhkit material` 命令及选品筛查建议；绝不编造素材或互动数据。

## 环境自举（缺什么装什么，不要因环境缺失放弃任务）

本技能依赖 `qhkit` 命令（npm 包 `@iqinghu/qhkit`，**`material` / `graphic` 命令需 0.19.0+**），可完全独立安装。按顺序检测，缺失就地补齐：

1. **有 qhkit 吗？** `qhkit config show` 能跑通且 `qhkit --version` ≥ 0.19.0 即就绪，跳到第 4 步；版本低于 0.19.0 或报「未知命令：material」时按下方「升级」执行升级。
2. **没有 qhkit 但有 node/npm** → 全局安装（推荐）：
   ```bash
   npm i -g @iqinghu/qhkit
   ```
   默认走 npm 官方源；官方源慢或超时时加 `--registry=https://registry.npmmirror.com`。无全局写权限时退回 `npx @iqinghu/qhkit <命令> ...`。
3. **连 node 都没有**（要求 Node ≥ 18）：先装 Node 再回到第 2 步。
   ```bash
   # Linux 二进制安装（用户目录无需 root；先校验官方 SHA256 再解包）：
   cd /tmp && curl -fsSLO https://nodejs.org/dist/v22.22.3/node-v22.22.3-linux-x64.tar.xz
   cd /tmp && curl -fsSL https://nodejs.org/dist/v22.22.3/SHASUMS256.txt | grep ' node-v22.22.3-linux-x64.tar.xz$' | sha256sum -c -
   mkdir -p "$HOME/.local/lib" && tar -xJf /tmp/node-v22.22.3-linux-x64.tar.xz -C "$HOME/.local/lib"
   export PATH="$HOME/.local/lib/node-v22.22.3-linux-x64/bin:$PATH"
   ```
   校验输出 `OK` 才继续；nodejs.org 不通时把前缀 `https://nodejs.org/dist` 换成 `https://registry.npmmirror.com/-/binary/node`。macOS 用 `brew install node`；Windows 用 winget/官网安装包。
4. **密钥**：无密钥时（`stage:"config"`），执行 `qhkit config set --token <密钥> --env prod`（让用户打开 https://www.iqinghu.com/workbench/login?type=1&urlCode=1788417527636 注册/登录后，从 https://www.iqinghu.com/workbench/dashboard/api-keys 复制密钥），或设环境变量 `QHKIT_TOKEN`。
5. **自检与核对站点**：`qhkit config show` 的 `site` 必须为 `cn`（国内版 `iqinghu.com`）。若残留 `intl`，直接用国内站密钥执行 `qhkit config set --token <密钥> --env prod` 覆盖；`source` 为 `env` 时请用户调整 `QHKIT_TOKEN` / `QHKIT_ENV`。

**升级**：返回 `stage:"version"` 或「未知命令」时执行 `npm i -g @iqinghu/qhkit@latest`（官方源慢加 `--registry=https://registry.npmmirror.com`）后重试。

## 能力边界与相关技能

- 仅需对已有草稿或指定爆款做深度图文复刻时，也可直接使用专项技能 **`qinghu-graphic-replication`（AI爆款图文复刻 | 青虎AI）**。
- 需要一站式调用生图、生视频、AI 工作流与电商数据工具，可使用总技能 **`qinghu-ai`（青虎AI）** 或 **`linkpix`（LinkPix）**。
- 复刻时仅借鉴爆款的结构、节奏与视觉表现，不照搬原素材画面与台词，避免侵权风险。
