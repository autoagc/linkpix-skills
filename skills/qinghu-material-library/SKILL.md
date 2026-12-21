---
name: qinghu-material-library
description: 青虎AI 爆款素材库：覆盖抖音、小红书、视频号电商爆款图文与带货视频，支持按两级行业、来源平台、内容类型与关键词筛选，查看作品详情与互动数据、管理账号收藏，并一键创建视频/图文复刻草稿、在对话内完成图文复刻闭环、衔接爆款视频拆脚本及查看深度复刻成片。当用户要找爆款素材、行业爆款案例、抖音/小红书/视频号带货参考、查看爆款详情文案与互动数据、收藏或取消收藏爆款、把爆款加入视频复刻/图文复刻草稿、按爆款视频拆脚本或查询复刻任务成片时触发。关键词：青虎AI、爆款素材库、爆款案例、行业爆款、抖音爆款、小红书爆款、视频号爆款、带货视频、爆款图文、找带货参考、收藏爆款、素材复刻、图文复刻、视频复刻、深度复刻、视频二创。
user-invocable: true
metadata: {"openclaw":{"emoji":"🔥"}}
---

# 爆款素材库 | 青虎AI

面向电商运营、短视频创作者与投放团队，通过青虎 MCP 完成：**按两级行业与来源平台筛选爆款素材 → 查看图文/视频完整详情与原平台链接 → 管理账号收藏 → 一键创建视频/图文复刻草稿 → 对话内完成图文复刻生成、爆款视频拆脚本与深度复刻成片查询**。

## 何时触发

- 「帮我找美妆个护 / 服饰穿搭的抖音爆款带货视频」
- 「看看爆款素材库里小红书热门图文参考」
- 「打开这条爆款素材的详情 / 正文 / 互动数据」
- 「帮我收藏 / 取消收藏这条爆款素材」「看看我收藏的爆款素材」
- 「把这几条爆款素材加入视频复刻 / 图文复刻草稿」「直接帮我复刻这条图文」
- 「按这条爆款视频拆脚本」「看看我的视频复刻 / 深度复刻任务出片没」

## 依赖工具清单（青虎 MCP）

本技能直接调用当前环境已接入的**青虎 MCP** 工具，无需本地 CLI：

| 工具名 | 作用 | 是否扣积分 |
| --- | --- | --- |
| `browse_material_library` | 查两级行业目录（`industries`）、筛选列表（`items`）、我的收藏（`favorites`）、总数与分类计数（`counts`） | 免费（只读，免确认） |
| `get_material_detail` | 按 `material_id` 查完整标题、正文、作者、多图/封面、点赞/评论/收藏/分享互动数据、原平台链接 `source_url` 与收藏状态 | 免费（只读，免确认） |
| `manage_material_favorite` | `action="favorite" \| "unfavorite"` 幂等收藏或取消收藏单条素材，随时可撤销 | 免费（免确认） |
| `create_material_replication_draft` | `mode="video" \| "graphic"` 将 1~20 条选中素材加入复刻草稿箱并返回工作台链接 | 免费（建草稿不扣分，免确认） |
| `manage_graphic_replication` | 图文复刻草稿与记录管理：`list_drafts` / `update_draft` / `delete_draft` / `acquire_draft` / `quote_draft` / `list_records` / `get_record` / `update_copy` | 免费（不扣积分） |
| `submit_graphic_replication` | 提交图文复刻生成：`submit` / `batch_submit` / `retry`（支持按 `image_index` 重绘单张） | **扣积分（需先报价并经用户确认后传 `confirmed=true`）** |
| `replicate_hot_video` | 对单条视频素材的 `source_url` 直接解析并提取爆款视频脚本 | **扣积分（无事前报价，需先经用户确认）** |
| `list_deep_replication_tasks` | 查看或删除创意复刻与深度复刻（Video Agent）任务：`mixed`（混排列表）、`detail`（含主成片 `main_video` 与无字幕洁净版 `clean_video`）、`delete` | 免费 |

## 标准工作流

### Step 1：确认行业与筛选条件
- 不确定精确行业名称时，先调用 `browse_material_library(action="industries")` 获取线上真实两级行业树（`groups[].name` 为一级行业大类，`groups[].industries[]` 为二级行业子类），**不要编造行业名称**。
- 需要先看全库规模或各行业素材量分布时，可调用 `browse_material_library(action="counts", content_type="VIDEO"|"IMAGE")`（`content_type` 可省略查全量）。

### Step 2：检索与筛选素材
- 调用 `browse_material_library(action="items", ...)`，支持组合参数：
  - `content_type`：`"VIDEO"` 或 `"IMAGE"`（缺省为全部）
  - `platform`：`"douyin"`（抖音）、`"xiaohongshu"`（小红书）、`"weixin"`（视频号），缺省为全部
  - `industry_group`：一级行业大类
  - `industry`：二级行业子类
  - `keyword`：搜索关键词（最长 100 字符）
  - `sort_by`：`"like"`（按点赞数，默认）或 `"published"`（按发布时间）
  - `page`（正整数，默认 1）、`size`（1~50，默认 20）
- 根据返回里的 `total` 与 `has_more` 判断是否还有下一页；结果较多时先展示精选 Top 条目并注明总数与筛选条件。

### Step 3：查看完整详情
- 用户点选某条素材，或需要查看完整正文文案、多图列表、评论/分享/收藏互动数及原平台链接时，调用 `get_material_detail(material_id=<正整数>)`。

### Step 4：管理账号收藏
- 收藏或取消收藏：调用 `manage_material_favorite(action="favorite"|"unfavorite", material_id=<正整数>)`。
- 查看我的收藏夹：调用 `browse_material_library(action="favorites", ...)`，支持 `content_type`、`keyword`、`sort_by`（`"like"` 默认 / `"recent_favorite"` 最近收藏）、`page`、`size`。

### Step 5：发起复刻（草稿 / 图文复刻闭环 / 视频拆脚本与成片查询）

#### A. 创建复刻草稿（视频 / 图文通用）
- 调用 `create_material_replication_draft(mode="video"|"graphic", material_ids=[...])`（每次 1~20 个正整数 ID），不扣积分，返回草稿列表与工作台入口 `workbench_url`（图文模式自动附带 `?tab=graphic`）。

#### B. 图文复刻对话内完整闭环（可选，也可独立使用「AI爆款图文复刻」技能）
1. **查/配草稿**：用 `manage_graphic_replication(action="list_drafts")` 查看草稿 ID；需要抓取原帖图文时调 `action="acquire_draft"`；需要配置商品与生成参数时调 `action="update_draft"`（支持 `scene`、`product`、`benefit`、`tone`、`product_photos`、`merchant_copy_title`、`merchant_copy_body`、`model_sku_id`、`model`、`resolution`、`ratio`）。
2. **精准报价与确认**：调用 `manage_graphic_replication(action="quote_draft", draft_id=...)` 获取实时报价，把商品名、画质/画幅、草稿数与预计积分列清给用户，**必须等用户明确确认**。
3. **提交生成**：用户同意后调用 `submit_graphic_replication(action="submit", draft_id=..., confirmed=true)`（批量提交用 `action="batch_submit", draft_ids=[...], confirmed=true`）。提交后不可取消，立即返回 `record_id`。
4. **查进度、重试与改文案**：
   - 查单条进度与成品图：`manage_graphic_replication(action="get_record", record_id=...)`；查历史记录列表：`action="list_records"`（支持 `status`、`platform`、`days`、`page`、`page_size`）。
   - 局部重绘失败图：经用户确认后调 `submit_graphic_replication(action="retry", record_id=..., image_index=<1-based>, confirmed=true)`（省略 `image_index` 重试全部失败图）。
   - 修改成片标题/正文：`manage_graphic_replication(action="update_copy", record_id=..., copy_title=..., copy_body=...)`。

#### C. 视频复刻（拆脚本与查成片）
- **单条视频拆脚本**：先从 `get_material_detail` 读取 `source_url`，向用户明确说明「爆款拆脚本无事前精准报价接口，以实际扣费为准」并取得用户确认后，再调用 `replicate_hot_video`。
- **查询创意复刻 / 深度复刻任务与成片**：
  - 列表查询：`list_deep_replication_tasks(action="mixed", record_type="ALL"|"CREATIVE"|"DEEP", status="PROCESSING"|"SUCCESS"|"FAILED", title=..., page_num=1, page_size=20)`（`page_size` 最大 100）。
  - 查看详情与双版本成片：`list_deep_replication_tasks(action="detail", task_id=...)`，返回状态、阶段以及 `deliveries`（含主成片 `main_video` 与无字幕洁净版 `clean_video`）。
  - 清理任务：`list_deep_replication_tasks(action="delete", task_id=...)`（删除已完成/失败/待确认任务，删除前建议先与用户确认）。

## 输出与合规约束

- **视频不本地播放**：展示视频素材时仅呈现封面图（`cover_url`）、标题、行业/平台标签、时长、互动数据与原平台链接（`source_url`），引导用户跳转原平台观看，不伪造或承诺提供本地视频直链。
- **不编造价格与数据**：查询、收藏、建草稿、改草稿与查任务均免费；触发 `submit_graphic_replication` 前必须先走 `quote_draft` 报价并获用户同意；触发 `replicate_hot_video` 前必须如实说明「以实际扣费为准」并获用户同意。
- **错误兜底**：
  - 返回 `stage="scope"`（OAuth 授权范围未放行对应接口）：如实告知当前 OAuth 连接暂不支持该能力，可改用 API Key 方式连接或联系开通，不要重复重试。
  - 返回 `stage="config"`（凭据缺失或失效）：提示检查青虎 API Key 或重新授权登录。
  - `get_material_detail` 返回 `stage="params"` 且为 404（素材不存在或已下架）：明确告知用户该素材已下架或 ID 无效，并建议重新筛选。

## 能力边界与相关技能

- 仅需对已有草稿或指定爆款做深度图文复刻时，也可直接使用专项技能 **`qinghu-graphic-replication`（AI爆款图文复刻 | 青虎AI）**。
- 复刻时仅借鉴爆款的结构、节奏与视觉表现，不照搬原素材画面与台词，避免侵权风险。
