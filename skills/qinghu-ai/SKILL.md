---
name: qinghu-ai
description: "调用青虎 AI（qinghu-ai / qhkit）全栈电商内容与数据能力：AI 生图（商品主图/套图/详情图/自定义生图，含智慧模型2.6 / GPT Image 2.6 与提示词润色）、批量生图（批量生图/改图/替换、主图复刻、姿势套图、批量译图）、AI 带货/广告视频（Seedance2.5、Wanx3.0、MiniMax H3、可灵、Vidu 等实时多模型，自带声音）、一键成片、换脸/角色替换、视频翻译、去水印/去字幕/画质超分、爆款复刻脚本、视频转图文、分镜脚本与分镜图、广告素材模板、POD 印花（提取/贴合/裂变）、AI 工作流（TVC 广告大片、爆款仿拍、模特换装、超清去 AI 感、达人/短视频数据引擎）、爆款素材库（抖音/小红书/视频号爆款筛选、详情、收藏、视频/图文复刻草稿与深度复刻成片查询）、爆款图文复刻（草稿配置、精准报价、批量提交生成、局部重试与文案修改），以及青虎 MCP 电商数据工具（抖音/TikTok/亚马逊/Shopee/Ozon/小红书/B站/视频号选品、榜单、关键词、竞品、类目、评论、热搜与 1688 货源）。制作电商图文/视频素材、使用青虎AI/qhkit/青虎MCP、逛爆款素材库、做图文复刻或查询电商选品与社媒数据时触发。"
user-invocable: true
homepage: https://www.npmjs.com/package/@iqinghu/qhkit
metadata: {"openclaw":{"emoji":"🎬","requires":{"bins":["qhkit"]},"install":[{"kind":"node","package":"@iqinghu/qhkit","bins":["qhkit"]}]}}
---

# 青虎AI

青虎AI（`qhkit`）是青虎工作台的全栈电商内容与数据工作流入口，覆盖商品生图、批量修图、多模型 AI 带货视频、视频编辑与复刻、广告模板、POD 印花、AI 工作流应用及跨平台电商数据查询。生图与生视频模型按线上实时目录读取，支持 GPT Image 2.6（`智慧模型2.6`）、Seedream、Seedance、Wanx、MiniMax H3、可灵、HappyHorse、Vidu 等模型。

> 详细细则按需查阅：`references/env-and-rules.md`（无 Node 安装、Windows 防乱码、超 10MB 压缩、报价与交付细则）、`references/media-commands.md`（生图/批量/视频/工具/广告/POD 完整参数与模型规则）、`references/workflow-and-mcp.md`（AI 工作流、电商数据工具与爆款素材库/图文复刻详细用法）。

## 0. 意图路由

| 用户意图 | 命令 | 产物 |
|---|---|---|
| 用 GPT Image 2.6 / 智慧模型2.6 做图、自定义生图、套图、详情图、写提示词 | `image`（自定义/`套图模式`/`电商详情图`/`polish`） | 图片 / 提示词 |
| 批量生图、批量改图/白底图、批量替换、主图复刻、服装姿势套图、批量译图 | `image-batch`（六选一 `mode`） | 图片 |
| 做广告视频/带货视频（多模型 4–30 秒自选，自带声音） | `video` | 视频 |
| 多图一键成片 | `video-quick` | 视频 |
| 已有视频换人/换模特/换脸 | `video-replace` | 视频 |
| 视频翻译、配外语音、压字幕 | `video-translate` | 视频 |
| 去水印 / 去字幕 / 画质超分 | `video-edit` | 视频 |
| 拆解爆款视频出复刻脚本（分享链接） | `video-inspire` | 脚本文本 |
| 视频转图文笔记 | `video-to-text` | 图文正文 |
| 分镜脚本 + 分镜图 | `storyboard` | 脚本 + 分镜图 |
| 按官方模板批量出投放素材 | `ad` | 视频或图片 |
| POD 印花提取 / 贴合 / 裂变 / 查底图库 | `pod` | 图片 |
| 青虎「AI 应用」工作流（TVC 大片、爆款仿拍、模特换装、超清去 AI 感、数据引擎） | `workflow` | 视频/图片/数据表 |
| 选品、榜单、达人、关键词、竞品、类目、评论、热搜、1688 货源；或「青虎 MCP」 | `mcp` | 数据（JSON/文件） |
| 爆款素材库（按两级行业/平台查抖音/小红书/视频号爆款、看详情、收藏、建复刻草稿、查深度复刻成片） | `material` | 爆款素材 / 复刻草稿 / 成片 |
| 爆款图文复刻（管草稿、抓原帖、配商品卖点、精准报价、提交/批量生成、失败图重试、改文案） | `graphic` | 图文复刻成片与文案 |

**能力边界**：上表之外的媒体需求（如音乐/MV、直播切片、长视频剪辑）不支持，明确告知用户到 https://www.iqinghu.com 确认，不要硬套命令。

## 1. 环境自举与密钥

1. **检查 CLI**：运行 `qhkit config show`，能跑通跳第 3 步。
2. **安装 / 升级**：全局安装 `npm i -g @iqinghu/qhkit`（官方源慢加 `--registry=https://registry.npmmirror.com`；无权限再退回 `npx @iqinghu/qhkit`）。若无 Node（需 ≥ 18）或触发版本升级信号（`stage:"version"` / `stage:"runtime"` 未知命令 / 新版提示），按 `references/env-and-rules.md` 补齐或执行 `npm i -g @iqinghu/qhkit@latest`。
3. **国内站核对与密钥**：本技能对接国内站 `iqinghu.com`，`config show` 的 `site` 必须为 `cn`（若残留 `intl` 切勿按国际站答复，直接用国内站密钥覆盖）。无密钥（`stage:"config"`）时将以下引导发给用户，拿到后执行 `qhkit config set --token <密钥> --env prod`：
   > 1. 打开 https://www.iqinghu.com/workbench/login?type=1&urlCode=1788417527636 注册/登录
   > 2. 进入控制台 → 工作台 APIKeys：https://www.iqinghu.com/workbench/dashboard/api-keys
   > 3. 点「创建/复制」生成密钥并发我（图文教程：https://xcnzsfe4uxrw.feishu.cn/wiki/KJ0Ywsyw8iAXmRkz5l4cddDbn6g）

## 2. 统一调用契约与硬规则

```bash
qhkit <命令> <action> '<json>'
qhkit <命令> <action> @params.json     # 含中文/多参数/Windows 环境优先用文件传参
```

- **标准流程**：`options`（实时查候选/模型）→ `estimate`（同参数报价）→ **用户确认** → `generate`（提交）→ `status`（轮询）。`mcp` 走 `search/list` → `describe` → `estimate` → `call`；`graphic` 走 `list-drafts/update-draft` → `quote` → **用户确认** → `submit/batch-submit` → `get-record`。
- **stdout 恒为一行 JSON**：失败返回 `{"ok":false,"stage":"...","message":"..."}` 且退出码 1，将 `message` 原样转告用户；stderr 的版本/缩略告警不是错误。命中合规协议拦截（`stage:"compliance"` 或 `1012`/`1011`）时立即停止，严禁重试/当 401 重登/代签，原样输出含可点击签署链接的提示并保留参数，用户签署后回复「已签署/继续」沿用原参数续跑（`1012` 也可改用无人物图或纯文生视频）；细则及 Windows 乱码/超 10MB 压缩见 `references/env-and-rules.md`。
- **实时模型与逐字匹配**：`image`、`video`、`image-batch` 均无默认模型，`modelLabel` 必填且须与 `options` 返回逐字一致；**不要凭记忆报模型名或拿 `options` 快照价报价**。本地文件路径直接传入（CLI 自动上传；仅 `video-inspire` 的 `resourceUrl` 须 http(s) 链接）。
- **⛔ 提交前必须报价并经用户确认（硬规则）**：所有扣积分提交（`generate`、`storyboard script`、付费 `mcp call`、`graphic submit`/`batch-submit`/`retry`）前，必须先跑同参数 `estimate` / `quote`（`workflow` 若只回 `creditsNotice` 则照转），把模型/模板、张数或**视频时长（秒）**、尺寸/画质、语言、参考图及预计积分一次列给用户，**获明确同意后再提交**。只读与免费 action（`material` 全量、`graphic` 草稿/查询/改文案）可直接调用。
- **轮询规则**：`image`、`image-batch`、`pod`、`ad`（图片线）的 `generate` 自带轮询（最长约 14 分钟）。其余视频类、`ad`（视频线）、`workflow` 异步返回任务 ID，按 15–60 秒轮询 `status` 至 `stage:"done"`（视频/工作流最长 40 分钟；`video-inspire` 超 10 分钟 pending 判定超时直接重提）。
- **同轮交付（硬规则）**：产物须与「生成完成」及实扣 `credits` 写在**同一轮回复**，严禁只甩裸 URL。青虎工作台 web 会话每个媒体单独一行输出 `<qinghu-artifact type="image" title="简短中文名" url="https://..." />`（视频 `type="video"`，不放代码块、不写 markdown 内联）；IM 环境按宿主附件发送；不确定环境默认用 artifact 标记行。

## 3. 命令速查

> 复杂选型、参考素材限制、字段细节请先读对应 `references/` 文档。

### `image` / `image-batch` — AI 生图与批量生图（详见 `references/media-commands.md`）

```bash
qhkit image options  '{"queryParams":["models"]}'
qhkit image options  '{"queryParams":["sizePreset","imageCount"],"modelLabel":"智慧模型2.6"}'
qhkit image estimate '{"modelLabel":"套图模式","uploadedImages":["./商品图.jpg"],"imageCount":6}'
qhkit image generate '{"modelLabel":"套图模式","uploadedImages":["./商品图.jpg"],"platform":"抖音","imageCount":6}'
qhkit image generate '{"modelLabel":"智慧模型2.6","prompt":"化妆品高端场景图","uploadedImages":["./商品图.jpg"],"imageCount":1}'
qhkit image generate '{"modelLabel":"电商详情图","uploadedImages":["./商品图.jpg"],"themeLabel":"海洋蓝"}'
qhkit image polish   '{"uploadedImages":["./商品图.jpg"],"productName":"保温杯","pointDescription":"24h保温"}'
qhkit image-batch options  '{}'
qhkit image-batch generate '{"mode":"批量改图","modelLabel":"专图模型","prompt":"统一换纯白背景","uploadedImages":["./a.jpg","./b.jpg"]}'
```

- 用户点名 GPT Image 2.6 / 智慧模型2.6 时，走自定义生图传 `modelLabel:"智慧模型2.6"`；全部模式支持 `uploadedImages`，有商品图必传。`sizePreset` 逐模型不同，须带 `modelLabel` 查 `options`；套图默认 9 张。
- `image-batch` 六种 `mode`：`批量生图`/`批量改图`/`批量替换`/`主图复刻`/`姿势套图`/`批量译图`（单批 ≤ 10 张，前四种及姿势套图必传 `modelLabel`）。

### `video` — AI 生视频（详见 `references/media-commands.md`）

```bash
qhkit video options  '{"queryParams":["modelLabel","models"]}'
qhkit video estimate '{"modelLabel":"Seedance2.5","duration":10,"uploadedImages":["./商品图.jpg"]}'
qhkit video generate '{"modelLabel":"Seedance2.5","duration":10,"prompt":"户外工作灯带货广告","uploadedImages":["./商品图.jpg"]}'
qhkit video status   '{"videoTaskId":"task-123"}'
```

- 必传 `modelLabel` + `duration`（按秒自选，单时长模型除外）；生成视频自带声音。
- 未指定模型默认推荐顺序：`Seedance2.5` → `Seedance2.5 Flash` → `阿里wanx3.0` → `Seedance2.0` → `全能电商2.0`（条件不符或 `maintenance:true` 则顺延；预算紧/4 秒短片推 `Seedance2.5 Flash`）。参考图/视频/音频限制与提示词要求按 `options` 的 `models` 逐条校验。

### 视频工具、分镜、广告素材与 POD（详见 `references/media-commands.md`）

```bash
# 一键成片 / 换脸 / 视频翻译 / 视频编辑
qhkit video-quick generate     '{"prompt":"产品广告","duration":8,"creative":"1","orientation":"landscape","language":"zh","uploadedImages":["./1.jpg"]}'
qhkit video-replace generate   '{"originalVideoUrl":"./原视频.mp4","uploadedImages":["./人物.jpg"],"duration":12}'
qhkit video-translate generate '{"videoUrl":"./视频.mp4","sourceLanguage":"zh","targetLanguage":"en","package":"全部"}'
qhkit video-edit generate      '{"action":"remove_watermark","urls":["./视频.mp4"]}'   # remove_watermark|remove_subtitle|video_super_resolve(含resolution+fps)
# 爆款脚本 / 转图文 / 分镜
qhkit video-inspire generate   '{"resourceUrl":"https://v.douyin.com/xxxx/"}'          # status 拿 videoScript
qhkit video-to-text generate   '{"id":276,"playVideo":"https://x/v.mp4"}'
qhkit storyboard script        '{"uploadedImages":["./商品图.jpg"],"productName":"保温杯","pointDescription":"316不锈钢"}'
qhkit storyboard generate      '{"prompt":"<脚本全文>","uploadedImages":["./商品图.jpg"],"viewDirection":"landscape"}'
# 广告模板 / POD 印花
qhkit ad templates && qhkit ad estimate '{"templateId":3}' && qhkit ad generate '{"templateId":3,"prompt":"促销广告","uploadedImages":["./商品图.jpg"]}'
qhkit pod options '{"queryParams":["mode","quality","imageCount"]}'
qhkit pod generate '{"mode":"STAMP_APPLY","prompt":"贴合自然","images":["./印花.png"],"productImages":["./底图.jpg"],"positions":["胸前居中"]}'
```

### `workflow` — AI 工作流应用（详见 `references/workflow-and-mcp.md`）

```bash
qhkit workflow list
qhkit workflow options  '{"workflow":"电影质感TVC广告大片"}'
qhkit workflow estimate @params.json && qhkit workflow generate @params.json
qhkit workflow status   '{"logId":"75141"}'
```

- 先 `options` 查中文字段名 `label`（不传 `workflow` 会回目录），`fields` 逐字照抄，严格校验不静默截断；图/视频/音频均可填本地路径；产物含 `videos`/`images`/`files`/`texts`（别漏 `texts`）；出现 `logIdUncertain:true` 须核对 `createTime`。

### `mcp` — 青虎电商数据工具（详见 `references/workflow-and-mcp.md`）

```bash
qhkit mcp search   '{"query":"Shopee 热销商品榜"}'
qhkit mcp describe '{"names":["<tool_name>"]}'
qhkit mcp estimate '{"names":["<tool_name>"]}'
qhkit mcp call     '{"name":"<tool_name>","params":{}}'
qhkit mcp list     '{"platform":"shopee","category":"店铺"}'
```

- 200+ 工具覆盖抖音/TikTok/亚马逊/Shopee/Ozon/小红书/B站/视频号/1688/淘京等，**直接在 CLI 调，不要找外部 MCP server，不要凭记忆编工具名**。
- 付费工具首次调用前一次性列出全部工具名、用途与 `estimate` 基价征得用户同意；大结果返回 `large:true` + `file` 时基于文件分析，不凭预览推断全量；ERP 工具本技能不调用。

### `material` / `graphic` — 爆款素材库与爆款图文复刻（需 qhkit 0.19.0+，详见 `references/workflow-and-mcp.md`）

```bash
qhkit material industries && qhkit material items '{"contentType":"VIDEO","platform":"douyin","page":1,"size":20}'
qhkit material detail '{"materialId":101}' && qhkit material draft '{"mode":"graphic","materialIds":[101]}'
qhkit material tasks '{"recordType":"ALL","pageNum":1,"pageSize":20}'      # 创意/深度复刻成片（task-detail/task-delete）
qhkit graphic list-drafts && qhkit graphic acquire-draft '{"draftId":"<id>"}' && qhkit graphic update-draft @draft.json
qhkit graphic quote '{"draftId":"<id>"}'                                   # 先报价确认，再 submit / batch-submit / retry
qhkit graphic get-record '{"recordId":"<rid>"}'                            # 查成片；update-copy 免费改文案
```

- `material` 全量动作免费（`industries`/`counts`/`items`/`detail`/`favorites`/`favorite`/`unfavorite`/`draft`/`tasks`/`task-detail`/`task-delete`）；视频仅展示封面与 `source_url` 引导原平台观看；单条视频直拆脚本走 `qhkit video-inspire`（无事前报价，先确认再调）。
- `graphic` 的 `update-draft` 支持本地商品图自动上传；扣积分动作（`submit`/`batch-submit`/`retry`）须先 `quote` 并获用户明确同意。遇 `stage:"scope"` 时告知 OAuth 暂未放行、可改用 API Key，不重试。
