---
name: qinghu-graphic-replication
description: 青虎AI 爆款图文复刻：支持从爆款素材库导入草稿、抓取原帖图文、配置商品图与核心卖点、精准报价、单条或批量提交生成、失败配图局部重试与修改成片文案，一站式复刻抖音/小红书/视频号电商爆款图文。当用户要做图文复刻、复刻小红书/抖音爆款图文、编辑图文复刻草稿、查图文复刻报价、批量提交图文复刻、重试失败配图或修改图文复刻成片文案时触发。关键词：青虎AI、图文复刻、爆款图文复刻、小红书图文复刻、抖音图文复刻、图文二创、图文草稿、配图重绘、种草图文复刻。
user-invocable: true
metadata: {"openclaw":{"emoji":"🖼️"}}
---

# AI爆款图文复刻 | 青虎AI

面向电商运营、小红书/抖音种草团队与投放人员，通过青虎 MCP 完成爆款图文全链路复刻：**导入草稿 → 抓取原帖与配置商品卖点 → 精准报价 → 确认提交生成 → 查进度、局部重绘与文案精修**。

## 何时触发

- 「帮我把这条小红书/抖音爆款图文复刻成我们自己商品的版本」
- 「看看我的图文复刻草稿箱」「帮我改一下这条图文复刻草稿的商品名、卖点和画幅」
- 「算一下这条图文复刻草稿要多少积分」「确认提交这条/这批图文复刻草稿」
- 「查一下我的图文复刻记录出图没」「第 2 张配图生成失败了帮我重试一下」
- 「帮我把这条图文复刻成片的标题和正文改一下」

## 依赖工具清单（青虎 MCP）

本技能直接调用当前环境已接入的**青虎 MCP** 工具，无需本地 CLI：

| 工具名 | 作用 | 是否扣积分 |
| --- | --- | --- |
| `manage_graphic_replication` | 草稿与记录管理：`list_drafts` / `update_draft` / `delete_draft` / `acquire_draft`（抓取原帖）/ `quote_draft`（精准报价）/ `list_records` / `get_record` / `update_copy` | 免费（不扣积分） |
| `submit_graphic_replication` | 提交生成与重试：`submit`（单条）/ `batch_submit`（批量）/ `retry`（重绘单张或全部失败图） | **扣积分（需先报价并经用户确认后传 `confirmed=true`）** |
| `create_material_replication_draft`（可选前置） | 当用户从爆款素材库选定了 `material_ids`（1~20 条）时，以 `mode="graphic"` 创建图文复刻草稿 | 免费（建草稿不扣分） |
| `browse_material_library` / `get_material_detail`（可选前置） | 用户还没有指定爆款草稿时，先按行业/平台筛选爆款图文素材并查看详情 | 免费（只读） |

## 标准工作流

### Step 1：定位或创建图文复刻草稿
- 用户已有草稿时，调用 `manage_graphic_replication(action="list_drafts")` 获取草稿列表与 `draft_id`。
- 用户给了爆款素材库 ID（`material_ids`）但尚未建草稿时，先调用 `create_material_replication_draft(mode="graphic", material_ids=[...])` 创建草稿；若还没选素材，可先用 `browse_material_library(action="items", content_type="IMAGE", ...)` 协助挑选。
- 需要拉取原帖图文内容作为复刻基准时，调用 `manage_graphic_replication(action="acquire_draft", draft_id=...)`。

### Step 2：配置商品信息与生成参数
调用 `manage_graphic_replication(action="update_draft", draft_id=..., ...)` 更新草稿，按用户需求填写以下可选字段：
- **商品与文案**：`scene`（复刻场景）、`product`（商品名）、`benefit`（核心卖点）、`tone`（文案风格/语气）、`product_photos`（商品图对象列表）、`merchant_copy_title`（商家自定义标题）、`merchant_copy_body`（商家自定义正文）。
- **生图规格**：`model_sku_id`（模型 SKU ID）、`model`（生图模型名）、`resolution`（画质/分辨率，如 `1K`/`2K`/`4K`）、`ratio`（画幅比例，如 `3:4`）。
- 废弃不需要的草稿时，经用户确认后调用 `manage_graphic_replication(action="delete_draft", draft_id=...)`。

### Step 3：精准报价并征求用户确认（硬门禁）
- 调用 `manage_graphic_replication(action="quote_draft", draft_id=...)` 获取实时精准报价。
- 一次性向用户列清：**草稿 ID / 数量、目标商品、模型与画质/画幅、预计消耗积分**，明确提示「提交后立即扣费且不可取消」，**结束本轮等待用户明确同意**（严禁未获同意直接传 `confirmed=true`）。

### Step 4：提交图文复刻生成
用户明确同意后调用 `submit_graphic_replication`：
- **单条提交**：`action="submit"`、`draft_id`、`confirmed=true`（可选 `request_id` 幂等键）。
- **批量提交**：`action="batch_submit"`、`draft_ids=[...]`、`confirmed=true`。
- 提交后立即返回生成记录 ID（`record_id`），告知用户记录 ID 供后续追踪。

### Step 5：查进度、局部重试与精修文案
- **查单条进度与交付物**：调用 `manage_graphic_replication(action="get_record", record_id=...)` 查看生成状态、配图结果与文案。
- **查历史记录列表**：调用 `manage_graphic_replication(action="list_records", ...)`，支持按 `status`、`platform`、`days`（默认 `7`）、`page`、`page_size`（1~50）筛选。
- **失败配图重试**：若部分配图失败或需重绘，先向用户说明重试可能扣费并获确认后，调用 `submit_graphic_replication(action="retry", record_id=..., image_index=<1-based>, confirmed=true)`（不传 `image_index` 则重试全部失败图）。
- **修改成片文案**：调用 `manage_graphic_replication(action="update_copy", record_id=..., copy_title=..., copy_body=...)` 更新记录标题与正文（免费）。

## 输出与合规约束

- **先报价后提交**：所有扣积分提交（`submit`、`batch_submit`、`retry`）必须经用户明确确认后再传 `confirmed=true`，绝不绕过门禁或编造积分数字。
- **完整交付**：生成完成后清晰呈现成片标题、正文文案与各张配图（按当前环境的媒体交付约定展示，不只甩裸链接），并注明记录 ID。
- **错误兜底**：
  - `stage="scope"`：当前 OAuth 连接未放行图文复刻接口，提示改用 API Key 方式连接或联系开通，不重复重试。
  - `stage="config"`：提示检查青虎 API Key 或重新授权登录。
  - `stage="params"`：按报错提示核对 `draft_id`、`record_id`、`image_index`（从 1 开始）等参数。
  - `stage="submit"`（积分不足/内容审核未通过等）：如实转述报错，不重试轰炸。

## 能力边界与相关技能

- 需要先按行业/平台逛爆款素材、管理收藏或建视频复刻草稿，请使用 **`qinghu-material-library`（爆款素材库 | 青虎AI）**。
- 复刻时仅借鉴爆款排版、结构与创意表现，不照搬原帖素材与文字，避免侵权风险。
