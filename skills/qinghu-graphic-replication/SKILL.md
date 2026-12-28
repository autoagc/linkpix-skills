---
name: qinghu-graphic-replication
description: "青虎AI 爆款图文复刻（qhkit graphic）：通过 qhkit CLI 支持从爆款素材库导入草稿、抓取原帖图文、配置商品图（支持本地图片自动上传）与核心卖点、精准报价、单条或批量提交生成、失败配图局部重试与修改成片文案，一站式复刻抖音/小红书/视频号电商爆款图文。当用户要做图文复刻、复刻小红书/抖音爆款图文、编辑图文复刻草稿、查图文复刻报价、批量提交图文复刻、重试失败配图或修改图文复刻成片文案时触发。关键词：青虎AI、qhkit、图文复刻、爆款图文复刻、小红书图文复刻、抖音图文复刻、图文二创、图文草稿、配图重绘、种草图文复刻。"
user-invocable: true
homepage: https://www.npmjs.com/package/@iqinghu/qhkit
metadata: {"openclaw":{"emoji":"🖼️","requires":{"bins":["qhkit"]},"install":[{"kind":"node","package":"@iqinghu/qhkit","bins":["qhkit"]}]}}
---

# AI爆款图文复刻 | 青虎AI

面向电商运营、小红书/抖音种草团队与投放人员，通过 `qhkit graphic` 命令完成爆款图文全链路复刻：**导入草稿 → 抓取原帖与配置商品卖点（本地商品图自动上传） → 精准报价 → 确认提交生成 → 查进度、局部重绘与文案精修**。无需额外配置 MCP Server。

## 何时触发

- 「帮我把这条小红书/抖音爆款图文复刻成我们自己商品的版本」
- 「看看我的图文复刻草稿箱」「帮我改一下这条图文复刻草稿的商品名、卖点和画幅」
- 「算一下这条图文复刻草稿要多少积分」「确认提交这条/这批图文复刻草稿」
- 「查一下我的图文复刻记录出图没」「第 2 张配图生成失败了帮我重试一下」
- 「帮我把这条图文复刻成片的标题和正文改一下」

## 命令与动作清单（qhkit CLI）

| 命令 | 作用 | 是否扣积分 |
| --- | --- | --- |
| `qhkit graphic list-drafts` | 查询当前账号图文复刻草稿箱列表 | 免费 |
| `qhkit graphic acquire-draft` | 抓取草稿对应原帖图文内容作为复刻基准 | 免费 |
| `qhkit graphic update-draft` | 配置商品名、核心卖点、商品图（本地路径自动上传）、文案风格、模型与画质/画幅 | 免费 |
| `qhkit graphic delete-draft` | 删除废弃草稿（删除前建议先确认） | 免费 |
| `qhkit graphic quote` | 获取草稿实时精准报价（预计积分与余额是否充足） | 免费 |
| `qhkit graphic submit` | 单条提交图文复刻生成，立即返回 `recordId` | **扣积分（须先 `quote` 并经用户确认）** |
| `qhkit graphic batch-submit` | 批量提交多条草稿生成（传 `draftIds` 列表） | **扣积分（须先逐条 `quote` 并经用户确认）** |
| `qhkit graphic list-records` | 查询历史图文复刻记录列表（按状态/平台/天数分页） | 免费 |
| `qhkit graphic get-record` | 查询单条记录的生成状态、成品配图与文案 | 免费 |
| `qhkit graphic retry` | 局部重绘单张失败配图（`imageIndex` 从 1 开始；省去则重试全部失败图） | **扣积分（须经用户确认）** |
| `qhkit graphic update-copy` | 修改已生成记录的标题与正文文案 | 免费 |
| `qhkit material items` / `draft`（可选前置） | 尚未建草稿时，先在爆款素材库筛选图文并执行 `qhkit material draft '{"mode":"graphic","materialIds":[...]}'` | 免费 |

## 调用契约

- 形式：`qhkit graphic <action> '<json>'`，参数含中文/多字段或在 Windows PowerShell 下优先写进文件走 `qhkit graphic <action> @params.json`。参数字段同时兼容 camelCase（如 `draftId`、`productPhotos`）与 snake_case（如 `draft_id`、`product_photos`）。
- **Windows 防乱码**：Windows 上经 PowerShell 调 qhkit 时，stdout 里的中文会按系统代码页 GBK 解码成乱码。每条命令在同一行先切 UTF-8 再调用：`[Console]::OutputEncoding=[Text.Encoding]::UTF8; qhkit graphic list-drafts`；仍有乱码时加全局参数 `--out result.json`，stdout 只回一行纯 ASCII 文件路径，再按 UTF-8 读该文件。PowerShell 5.1 会吞掉命令行 JSON 里的双引号，Windows 上参数一律写进文件走 `@params.json`。macOS / Linux / Git Bash 不受影响。
- stdout 恒为一行 JSON；成功 `{"ok":true,...}`，失败 `{"ok":false,"stage":"...","message":"..."}` 且退出码 1，把 `message` 原样转告用户。stderr 提示行不是错误。

## 标准工作流

### Step 1：定位或创建图文复刻草稿（免费）

```bash
# 查看已有草稿箱
qhkit graphic list-drafts

# 若用户给了爆款素材库 ID 但尚未建草稿，先建图文草稿（1~20 个正整数 ID）
qhkit material draft '{"mode":"graphic","materialIds":[101]}'

# 抓取原帖图文作为复刻基准
qhkit graphic acquire-draft '{"draftId":"<draft_id>"}'
```

- 若用户还没选定对标爆款，可先用 `qhkit material items '{"contentType":"IMAGE","platform":"xiaohongshu","page":1,"size":20}'` 协助挑选。

### Step 2：配置商品信息与生成参数（免费）

将待更新字段写入 `update.json` 后执行 `qhkit graphic update-draft @update.json`：

```json
{
  "draftId": "<draft_id>",
  "scene": "小红书种草测评",
  "product": "神经酰胺修护面霜",
  "benefit": "7天舒缓泛红、换季维稳保湿",
  "tone": "真实细腻种草风",
  "productPhotos": ["./商品主图.jpg", "./质地特写.jpg"],
  "merchantCopyTitle": "可选自定义标题",
  "merchantCopyBody": "可选自定义正文",
  "resolution": "2K",
  "ratio": "3:4"
}
```

- 支持字段：`scene`、`product`、`benefit`、`tone`、`productPhotos`（支持本地图片路径或 `http(s)://` URL，也支持对象列表 `[{"url":"./a.jpg"}]`，CLI 自动上传本地图片并校验 ≤ 10MB）、`merchantCopyTitle`、`merchantCopyBody`、`merchantPatches`、`modelSkuId`、`model`、`resolution`（`1K`/`2K`/`4K`）、`ratio`（如 `3:4`）。
- 废弃不需要的草稿时，经用户确认后执行 `qhkit graphic delete-draft '{"draftId":"<draft_id>"}'`.

### Step 3：精准报价并征求用户确认（硬门禁）

```bash
qhkit graphic quote '{"draftId":"<draft_id>"}'
```

- 一次性向用户列清：**草稿 ID / 数量、目标商品、模型与画质/画幅、预计消耗积分**（若余额不足提前告知），明确提示「提交后立即扣费且不可取消」，**结束本轮等待用户明确同意**（严禁未获同意直接调用 `submit` / `batch-submit`）。

### Step 4：提交图文复刻生成（扣积分）

用户明确同意后再调用：

```bash
# 单条提交（可选传 requestId 做幂等键，未传时 CLI 自动生成 UUID）
qhkit graphic submit '{"draftId":"<draft_id>"}'

# 批量提交
qhkit graphic batch-submit '{"draftIds":["<draft_id_1>","<draft_id_2>"]}'
```

- 提交后立即返回生成记录 ID（`recordId`），第一时间告知用户记录 ID 以便追踪。

### Step 5：查进度、局部重试与精修文案

```bash
# 查单条进度、成品配图与文案（免费）
qhkit graphic get-record '{"recordId":"<record_id>"}'

# 查历史记录列表（status / platform / days 默认 7 / page / pageSize 1~50，免费）
qhkit graphic list-records '{"days":"7","page":1,"pageSize":20}'

# 失败配图局部重绘（扣积分，须先说明并获用户确认；imageIndex 从 1 开始，省去则重试全部失败图）
qhkit graphic retry '{"recordId":"<record_id>","imageIndex":2}'

# 修改成片标题与正文（免费）
qhkit graphic update-copy '{"recordId":"<record_id>","copyTitle":"新标题","copyBody":"新正文"}'
```

## 输出、计费与合规约束

- **先报价后提交**：所有扣积分动作（`submit`、`batch-submit`、`retry`）必须经用户明确确认后再调用，绝不绕过门禁或编造积分数字。
- **完整同轮交付**：生成完成后在同一轮清晰呈现成片标题、正文文案、记录 ID 与各张成品配图（青虎工作台 web 会话按 `<qinghu-artifact type="image" title="简短中文名" url="https://..." />` 单独成行输出；IM 环境按宿主附件约定发送；不只甩裸链接）。
- **错误兜底**：
  - `stage="scope"`：当前 OAuth 授权暂未放行图文复刻接口，提示改用 API Key（`qhkit config set --token <密钥> --env prod`）或联系开通，不重复重试。
  - `stage="config"`：运行 `qhkit config show` 核对站点与密钥，按下方环境自举重新配置。
  - `stage="params"`：核对 `draftId`、`recordId`、`imageIndex`（从 1 开始）等参数。
  - `stage="submit"`（积分不足/内容审核未通过等）：如实转述报错，不重试轰炸。
  - 合规协议拦截（`stage="compliance"` 或 `details.code` / `details.data.errorCode` / `details.failureCode` 为 `1012` / `1011`）：立即停止提交/轮询，严禁自动重试、严禁当 401 引导重登、严禁代用户签署；原样输出 `message` 中的提示与完整可点击签署链接（不放代码块、不修改域名），保留当前参数，引导用户用同账号勾选确认后回复「已签署/继续」续跑（`1012` 也可更换无人物图）。
  - **失败兜底**：未配置密钥、装不上 qhkit 或调用失败时不要空手结束：先说明原因并附密钥获取入口，再帮用户把复刻方案（推荐标题、卖点文案、配图分镜建议）和可直接运行的 `update.json` + `qhkit graphic` 命令整理好交付。

## 环境自举（缺什么装什么，不要因环境缺失放弃任务）

本技能依赖 `qhkit` 命令（npm 包 `@iqinghu/qhkit`，**`graphic` / `material` 命令需 0.19.0+**），可完全独立安装。按顺序检测，缺失就地补齐：

1. **有 qhkit 吗？** `qhkit config show` 能跑通且 `qhkit --version` ≥ 0.19.0 即就绪，跳到第 4 步；版本低于 0.19.0 或报「未知命令：graphic」时按下方「升级」执行升级。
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

- 需要先按行业/平台逛爆款素材、管理收藏或建视频复刻草稿，请使用 **`qinghu-material-library`（爆款素材库 | 青虎AI）**。
- 需要一站式调用生图、生视频、AI 工作流与电商数据工具，可使用总技能 **`qinghu-ai`（青虎AI）** 或 **`linkpix`（LinkPix）**。
- 复刻时仅借鉴爆款排版、结构与创意表现，不照搬原帖素材与文字，避免侵权风险。
