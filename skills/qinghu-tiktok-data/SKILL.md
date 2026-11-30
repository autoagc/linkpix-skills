---
name: qinghu-tiktok-data
description: "青虎AI TikTok-数据查询：一站查询 TikTok Shop 的站内搜索、商品与视频榜单、商品详情与评论、商品带货达人 / 视频 / 直播、达人筛选与详情、达人带货商品与视频、店铺商品与带货达人、视频详情与评论，共 16 个数据工具。当用户查 TikTok 商品榜、视频榜，搜 TikTok 达人、商品、小店或视频，查某个商品的详情、评论、带货达人、带货视频或直播，筛达人、看达人详情或带过的货，查店铺商品与带货达人，查视频详情与评论，或提出同类数据查询需求时必须触发。关键词：青虎AI、qhkit、青虎数据、TikTok、TikTok Shop、商品榜、视频榜、热销榜、站内搜索、商品详情、商品评论、带货达人、带货视频、带货直播、达人筛选、达人详情、店铺商品、视频详情、视频评论。"
user-invocable: true
homepage: https://www.npmjs.com/package/@iqinghu/qhkit
metadata: {"openclaw":{"emoji":"🎵","requires":{"bins":["qhkit"]},"install":[{"kind":"node","package":"@iqinghu/qhkit","bins":["qhkit"]}]}}
---

# TikTok-数据查询 | 青虎AI

一站查询 TikTok Shop 的站内搜索、商品与视频榜单、商品详情与评论、商品带货达人 / 视频 / 直播、达人筛选与详情、达人带货商品与视频、店铺商品与带货达人、视频详情与评论。

本技能把 TikTok 的 16 个青虎数据工具收在一处：先在「工具一览」里按需求挑工具，再照「取数链路」补齐 ID 和口径，最后按「各工具入参」调用。数据通过 `qhkit mcp` 调用——**不需要、也不要去宿主环境里找或配置 MCP server**。

## 何时触发

- 「在 TikTok 上搜一下××」
- 「TikTok 美国站这周卖得最好的商品」
- 「TikTok 这周最火的带货视频」
- 「查一下这个 TikTok 商品的数据」
- 「看看这个 TikTok 商品的评论」
- 「这个商品是哪些达人在带」
- 「这个商品有哪些带货视频」
- 「这个商品有哪些直播在卖」
- 「找美国站粉丝 1 万以上的美妆达人」
- 「查一下这个 TikTok 达人的数据」
- 「这个达人带过哪些货」
- 「这个达人最近发了什么视频」
- 「这个 TikTok 店铺都卖什么」
- 「这家店找了哪些达人带货」
- 「查一下这条 TikTok 视频的数据」
- 「看看这条 TikTok 视频的评论」

## 工具一览

| 分组 | 工具 | 中文名 | 查什么 | 必填 | 单次基价（青虎积分） |
|---|---|---|---|---|---|
| 搜索与榜单 | `tiktok_search_items` | TikTok-站内搜索 | 模拟 TikTok 搜索框搜索达人、商品、小店、视频、直播（最多 30 条），同时是 TikTok 类目 ID 的唯一来源 | `size`、`sk`、`type` | 约 2（按量） |
| 搜索与榜单 | `tiktok_product_ranklist` | TikTok-商品榜单 | 按站点、类目查询 TikTok Shop 商品热销榜 / 热推榜（日 / 周 / 月榜，返回周期增量） | `date`、`page_num`、`region`、`product_rank_field`、`rank_type`、`page_size` | 约 2（按量） |
| 搜索与榜单 | `tiktok_video_ranklist` | TikTok-视频榜单 | 按站点、类目查询 TikTok 热门视频榜 / 带货视频榜（日 / 周 / 月榜，返回周期增量） | `date`、`video_rank_field`、`page_num`、`region`、`rank_type`、`page_size` | 约 2（按量） |
| 商品 | `tiktok_product_detail` | TikTok-商品详情查询 | 按 product_id 批量查询 TikTok Shop 商品详情（单次最多 10 个） | `product_ids` | 约 2（按量） |
| 商品 | `tiktok_product_comment` | TikTok-商品评论 | 按 product_id 获取 TikTok Shop 已采集的商品评论列表 | `product_id`、`page_num`、`page_size` | 约 2（按量） |
| 商品 | `tiktok_product_influencer_list` | TikTok-商品带货达人 | 按 product_id 查询带过这个商品的达人列表（达人明细需再查达人详情） | `product_id`、`page_num`、`page_size` | 约 2（按量） |
| 商品 | `tiktok_product_video_list` | TikTok-商品带货视频 | 按 product_id 查询该商品关联的带货视频列表 | `product_id`、`page_num`、`page_size` | 约 2（按量） |
| 商品 | `tiktok_product_live_list` | TikTok-商品带货直播 | 按 product_id 查询该商品关联的带货直播列表 | `product_id`、`page_num`、`page_size` | 约 2（按量） |
| 达人 | `tiktok_influencer_list` | TikTok-达人筛选库 | 从 TikTok 达人库（T+1 更新）按站点、粉丝数、互动率、带货类目、性别、语言等条件批量筛选达人 | `page_size`、`page_num`、`region` | 约 2（按量） |
| 达人 | `tiktok_influencer_detail` | TikTok-达人详情查询 | 按 user_id 或 unique_id（@用户名）批量查询达人详情（单次最多 10 个） | 无 | 约 2（按量） |
| 达人 | `tiktok_influencer_product_list` | TikTok-达人带货商品 | 按 user_id 查询达人带过的商品（直播、视频、橱窗来源） | `user_id`、`page_num`、`page_size` | 约 2（按量） |
| 达人 | `tiktok_influencer_video_list` | TikTok-达人视频列表 | 按 user_id 或 unique_id 查询达人发布的视频列表 | `page_num`、`page_size` | 约 2（按量） |
| 店铺与视频 | `tiktok_seller_product_list` | TikTok-店铺商品列表 | 按 seller_id 查询 TikTok 小店已收录的全部商品 | `page_num`、`seller_id`、`page_size` | 约 2（按量） |
| 店铺与视频 | `tiktok_seller_influencer_list` | TikTok-店铺带货达人 | 按 seller_id 查询为该店铺带货的达人列表 | `page_num`、`seller_id`、`page_size` | 约 2（按量） |
| 店铺与视频 | `tiktok_video_detail` | TikTok-视频详情查询 | 按 video_id 批量查询 TikTok 视频详情（单次最多 10 个） | `video_ids` | 约 2（按量） |
| 店铺与视频 | `tiktok_realtime_video_comments` | TikTok-视频评论 | 按 video_id 实时获取 TikTok 视频评论列表 | `video_id` | 约 2（按量） |

基价是 2026-10 快照，会调整；「按量」表示按返回条数计费，实扣以调用返回的 `credits` 为准。

## 取数链路

- `region` 是站点代码（如 `US`）；必填时用户没说就问。
- 类目 ID（`category_id` / `category_l2_id` / `category_l3_id` / `product_category_id`）只能从 `tiktok_search_items` 的返回里取：关键词先翻成目标站点语言再搜，**不要编 ID**。
- 找 ID 的起点是 `tiktok_search_items`（`type`：1 达人、2 商品、3 小店、4 视频、5 直播，最多返回 30 条）或两个榜单；列表类工具只给 ID 和简要指标，明细回到详情工具批量查（`product_ids` / `video_ids` / `user_ids`，单次最多 10 个，英文逗号分隔）。视频链接 `/video/` 后的数字就是 `video_id`。
- 榜单 `date`：天榜取昨天、周榜取上周一、月榜取上月 1 号；用户问「今天 / 本周 / 最新」时直接换成最新已生成的周期，不用提示日期不可用。榜单里的数值是该周期的增量。
- 分页 `page_num` 从 1 开始，`page_size` 最大 10。
- 用户没说清的**必填项**（站点、时间周期、ID 等）先问清楚或按上面的规则取值，不要猜；拿不到的 ID 从对应工具的返回里取，**不要凭印象编**。

## 调用流程

```bash
qhkit mcp describe '{"names":["tiktok_search_items","tiktok_product_ranklist","tiktok_video_ranklist"]}'   # ① 本会话首次调用前查最新入参与计费（免费，可一次查多个工具）
qhkit mcp estimate '{"names":["tiktok_search_items","tiktok_product_ranklist","tiktok_video_ranklist"]}'   # ② 单次基价（青虎积分，免费）
qhkit mcp call     '{"name":"tiktok_search_items","params":{"sk":"<搜索词>","type":1,"size":1}}'   # ③ 一次调一个工具
```

- `describe` / `estimate` 的 `names` 填本次要用的工具（上面只是示意）；`call` 的 `params` 照 `describe` 返回的 `inputSchema` 填（下文入参表是快照，**以 describe 为准**），示例里的值只是占位，**不要原样提交**。
- 参数复杂或含中文 / 引号时，把 `{"name":...,"params":{...}}` 写进文件，用 `qhkit mcp call @params.json` 调用，避免 shell 转义问题。
- **Windows 防乱码**：Windows 上经 PowerShell 调 qhkit 时，stdout 里的中文会按系统代码页 GBK 解码成乱码（如「专图模型」变成「涓撳浘妯″瀷」），模型名、选项、报错都对不上——**看到乱码不要据此判断模型或选项不存在**。每条 qhkit 命令在同一行先切 UTF-8 再调用：`[Console]::OutputEncoding=[Text.Encoding]::UTF8; qhkit <命令> <action> @params.json`；仍有乱码时先运行 `qhkit --version`，低于 0.15.0 先执行 `npm i -g @iqinghu/qhkit@latest` 升级（官方源慢时加 `--registry=https://registry.npmmirror.com`），再加全局参数 `--out result.json`；stdout 只回一行纯 ASCII 的文件路径，再按 UTF-8 读该文件拿完整结果。PowerShell 5.1 还会吞掉命令行 JSON 里的双引号（报「json_args 解析失败」），Windows 上参数一律写进文件走 `@params.json`。macOS / Linux / Git Bash 不受影响。

## 各工具入参（快照）

### 搜索与榜单

#### TikTok-站内搜索 · `tiktok_search_items`

模拟 TikTok 搜索框搜索达人、商品、小店、视频、直播（最多 30 条），同时是 TikTok 类目 ID 的唯一来源。单次基价：约 2 青虎积分（按量）。

线上说明：提供Tiktok搜索框的搜索功能，包含达人、商品、小店、视频、直播等搜索，接口支持分词、模糊以及精准搜索等特性。 注：该接口最多只会返回30条数据，并且该接口不会像列表接口一样返回很多指标、字段等， 如需等多数据请再调用相关的详情接口。 模糊搜索：需要2个及以上的词进行匹配 精准搜索：需要全部词进行匹配

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `size` | ✅ | integer | 最多返回30条数据 |  |
| `sk` | ✅ | string | 搜索词 |  |
| `type` | ✅ | integer | 搜索类型。1=influencer 2=product 3=seller 4=video 5=live |  |

其他选填：`searchType`、`sortType`、`region`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"tiktok_search_items","params":{"sk":"<搜索词>","type":1,"size":1}}`

#### TikTok-商品榜单 · `tiktok_product_ranklist`

按站点、类目查询 TikTok Shop 商品热销榜 / 热推榜（日 / 周 / 月榜，返回周期增量）。单次基价：约 2 青虎积分（按量）。

线上说明：1. 榜单中返回的值是当前周期中的增量数据 2. date字段是yyyy-MM-dd格式， 榜单分为天/周/月 三个榜单， 周榜：每周周一， 月榜：每月一号。 3. product_rank_field=1代表热销榜，product_rank_field=2代表热推榜

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `date` | ✅ | string | 榜单日期，yyyy-MM-dd格式 |  |
| `page_num` | ✅ | integer | 分页页码，从1开始，最大100000 |  |
| `region` | ✅ | string | 区域代码，地区，例如US |  |
| `product_rank_field` | ✅ | integer | 榜单排序字段，1=total_sale_cnt 2=total_ifl_cnt |  |
| `rank_type` | ✅ | integer | 榜单周期，1=天榜 2=周榜 3=月榜 |  |
| `page_size` | ✅ | integer | 分页页数，最大等于10 |  |

其他选填：`category_id`、`category_l2_id`、`category_l3_id`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"tiktok_product_ranklist","params":{"date":"<榜单日期>","region":"<区域代码>","product_rank_field":1,"rank_type":1,"page_num":1,"page_size":1}}`

#### TikTok-视频榜单 · `tiktok_video_ranklist`

按站点、类目查询 TikTok 热门视频榜 / 带货视频榜（日 / 周 / 月榜，返回周期增量）。单次基价：约 2 青虎积分（按量）。

线上说明：1. 榜单中返回的值是当前周期中的增量数据 2.date字段是yyyy-MM-dd格式， 榜单分为天/周/月 三个榜单， 周榜：每周周一， 月榜：每月一号。 3.video_rank_field说明： video_rank_field=1代表热门榜， video_rank_field=2代表带货榜

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `date` | ✅ | string | yyyy-MM-dd格式 榜单具体时间 |  |
| `video_rank_field` | ✅ | integer | 榜单排序字段 1=total_views_cnt 2=total_video_sale_cnt |  |
| `page_num` | ✅ | integer | 分页页码，从1开始，最大100000 |  |
| `region` | ✅ | string | 区域代码，地区，例如US |  |
| `rank_type` | ✅ | integer | 榜单类型 1=day 2=week 3=month |  |
| `page_size` | ✅ | integer | 分页页数，最大等于10 |  |

其他选填：`created_by_ai`、`product_category_id`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"tiktok_video_ranklist","params":{"date":"<yyyy-MM-dd格式 榜单具体时间>","region":"<区域代码>","video_rank_field":1,"rank_type":1,"page_num":1,"page_size":1}}`

### 商品

#### TikTok-商品详情查询 · `tiktok_product_detail`

按 product_id 批量查询 TikTok Shop 商品详情（单次最多 10 个）。单次基价：约 2 青虎积分（按量）。

线上说明：通过product_id，批量获取商品详情数据，单次最多可传10个，多个可使用英文逗号进行分隔。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `product_ids` | ✅ | string | 多个商品ID使用英文逗号分隔 |  |

调用示例（占位值按需求替换）：`{"name":"tiktok_product_detail","params":{"product_ids":"<多个商品ID使用英文逗号分隔>"}}`

#### TikTok-商品评论 · `tiktok_product_comment`

按 product_id 获取 TikTok Shop 已采集的商品评论列表。单次基价：约 2 青虎积分（按量）。

线上说明：通过商品product_id获取Tiktok已采集到的评论列表.

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `product_id` | ✅ | string | 商品ID |  |
| `page_num` | ✅ | integer | 分页页码，从1开始，最大100000 |  |
| `page_size` | ✅ | integer | 分页页数，最大等于10 |  |

调用示例（占位值按需求替换）：`{"name":"tiktok_product_comment","params":{"product_id":"<商品ID>","page_num":1,"page_size":1}}`

#### TikTok-商品带货达人 · `tiktok_product_influencer_list`

按 product_id 查询带过这个商品的达人列表（达人明细需再查达人详情）。单次基价：约 2 青虎积分（按量）。

线上说明：通过product_id获取该商品关联的带货达人列表数据，该接口不会返回达人具体的明细数据，如需更多达人详情数据可以在达人详情中获取。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `product_id` | ✅ | string | 商品ID |  |
| `page_num` | ✅ | integer | 分页页码，从1开始，最大100000 |  |
| `page_size` | ✅ | integer | 分页页数，最大等于10 |  |

其他选填：`sort_type`、`product_influencer_sort_field`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"tiktok_product_influencer_list","params":{"product_id":"<商品ID>","page_num":1,"page_size":1}}`

#### TikTok-商品带货视频 · `tiktok_product_video_list`

按 product_id 查询该商品关联的带货视频列表。单次基价：约 2 青虎积分（按量）。

线上说明：通过商品product_id获取该商品关联的带货视频列表数据。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `product_id` | ✅ | string | 商品ID |  |
| `page_num` | ✅ | integer | 分页页码，从1开始，最大100000 |  |
| `page_size` | ✅ | integer | 分页页数，最大等于10 |  |

其他选填：`sort_type`、`min_create_time`、`max_create_time`、`product_video_sort_field`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"tiktok_product_video_list","params":{"product_id":"<商品ID>","page_num":1,"page_size":1}}`

#### TikTok-商品带货直播 · `tiktok_product_live_list`

按 product_id 查询该商品关联的带货直播列表。单次基价：约 2 青虎积分（按量）。

线上说明：通过商品product_id获取该商品关联的带货直播列表数据。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `product_id` | ✅ | string | 商品ID |  |
| `page_num` | ✅ | integer | 分页页码，从1开始，最大100000 |  |
| `page_size` | ✅ | integer | 分页页数，最大等于10 |  |

其他选填：`product_live_sort_field`、`sort_type`、`min_create_time`、`max_create_time`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"tiktok_product_live_list","params":{"product_id":"<商品ID>","page_num":1,"page_size":1}}`

### 达人

#### TikTok-达人筛选库 · `tiktok_influencer_list`

从 TikTok 达人库（T+1 更新）按站点、粉丝数、互动率、带货类目、性别、语言等条件批量筛选达人。单次基价：约 2 青虎积分（按量）。

线上说明：提供Tiktok（T+1更新）库的达人数据，适用于需要大批量获取达人数据的场景。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `page_size` | ✅ | string | 分页页数，最大等于10 |  |
| `page_num` | ✅ | string | 分页页码，从1开始，最大10000 |  |
| `region` | ✅ | string | 区域代码，地区，例如US |  |

其他选填：`gender`、`max_interaction_rate`、`max_per_video_product_views_avg_cnt`、`influencer_language`、`product_category_id`、`min_total_digg_cnt`、`sales_flag`、`influencer_category_name`、`min_per_video_product_views_avg_7d_cnt`、`seller_id`、`max_total_views_cnt`、`min_total_views_7d_cnt`、`influencer_sort_field_v2`、`min_interaction_rate`、`min_per_video_product_views_avg_cnt`、`min_total_followers_cnt`、`max_total_followers_cnt`、`sort_type`、`show_case_flag`、`max_total_digg_cnt`、`max_total_views_7d_cnt`、`max_per_video_product_views_avg_7d_cnt`、`min_total_views_cnt`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"tiktok_influencer_list","params":{"region":"<区域代码>","page_num":"<分页页码>","page_size":"<分页页数>"}}`

#### TikTok-达人详情查询 · `tiktok_influencer_detail`

按 user_id 或 unique_id（@用户名）批量查询达人详情（单次最多 10 个）。单次基价：约 2 青虎积分（按量）。

线上说明：通过user_id或者unique_id，批量获取达人详情数据，单次最多可传10个，多个可使用英文逗号进行分割。 user_ids 或 unique_ids 必填一个

其他选填：`user_ids`、`unique_ids`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"tiktok_influencer_detail","params":{}}`

#### TikTok-达人带货商品 · `tiktok_influencer_product_list`

按 user_id 查询达人带过的商品（直播、视频、橱窗来源）。单次基价：约 2 青虎积分（按量）。

线上说明：通过user_id获取达人带过的商品信息，获取数据来源：直播带货 或 视频带货 或 橱窗带货。 该接口不会返回商品的详细数据，如需更多商品的数据，可通过product_id在商品详情中批量查询。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `user_id` | ✅ | string |  |  |
| `page_num` | ✅ | integer | 分页页码，从1开始，最大100000 |  |
| `page_size` | ✅ | integer | 分页页数，最大等于10 |  |

其他选填：`sort_type`、`category_id`、`influencer_product_sort_field`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"tiktok_influencer_product_list","params":{"user_id":"<user_id>","page_num":1,"page_size":1}}`

#### TikTok-达人视频列表 · `tiktok_influencer_video_list`

按 user_id 或 unique_id 查询达人发布的视频列表。单次基价：约 2 青虎积分（按量）。

线上说明：通过user_id 或unique_id获取达人的视频列表， user_id和unique_id必填一个。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `page_num` | ✅ | integer | 分页页码，从1开始，最大100000 |  |
| `page_size` | ✅ | integer | 分页页数，最大等于10 |  |

其他选填：`sort_type`、`unique_id`、`user_id`、`influencer_video_sort_field`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"tiktok_influencer_video_list","params":{"page_num":1,"page_size":1}}`

### 店铺与视频

#### TikTok-店铺商品列表 · `tiktok_seller_product_list`

按 seller_id 查询 TikTok 小店已收录的全部商品。单次基价：约 2 青虎积分（按量）。

线上说明：通过店铺seller_id获取Tiktok已收录该店铺的所有商品列表。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `page_num` | ✅ | integer | 分页页码，从1开始，最大100000 |  |
| `seller_id` | ✅ | string | 店铺ID |  |
| `page_size` | ✅ | string | 分页页数，最大等于10 |  |

其他选填：`sort_type`、`seller_product_sort_field`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"tiktok_seller_product_list","params":{"seller_id":"<店铺ID>","page_num":1,"page_size":"<分页页数>"}}`

#### TikTok-店铺带货达人 · `tiktok_seller_influencer_list`

按 seller_id 查询为该店铺带货的达人列表。单次基价：约 2 青虎积分（按量）。

线上说明：通过seller_id获取该店铺关联的带货达人列表数据，该接口不会返回达人具体的明细数据，如需更多达人详情数据可以在达人详情中获取。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `page_num` | ✅ | integer | 分页页码，从1开始，最大100000 |  |
| `seller_id` | ✅ | string | 店铺ID |  |
| `page_size` | ✅ | integer | 分页页数，最大等于10 |  |

其他选填：`sort_type`、`seller_influencer_sort_field`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"tiktok_seller_influencer_list","params":{"seller_id":"<店铺ID>","page_num":1,"page_size":1}}`

#### TikTok-视频详情查询 · `tiktok_video_detail`

按 video_id 批量查询 TikTok 视频详情（单次最多 10 个）。单次基价：约 2 青虎积分（按量）。

线上说明：通过视频video_id批量获取视频详情数据，单次最多可传10个，多个可使用英文逗号进行分割。

- 用户给的是视频链接时，从链接 /video/ 后取数字作为 video_id。
- **本工具失败兜底**：未配置密钥或调用失败时不要空手结束：先一句话说明数据没拿到及原因（附密钥获取方式），再把用户给的链接逐条解析成 video_id 列出来（单次最多 10 个，超出就分批），说明拿到数据后怎么判断视频表现——播放量与互动率（点赞 / 评论 / 分享占播放比）、挂车商品与成交、发布时间与热度走势；**不要编造播放、互动或带货数字**，配置好密钥后一条命令即可拿到数据。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `video_ids` | ✅ | string | 可批量传入video_id，使用英文逗号分隔，最多传入10个 |  |

调用示例（占位值按需求替换）：`{"name":"tiktok_video_detail","params":{"video_ids":"<可批量传入video_id>"}}`

#### TikTok-视频评论 · `tiktok_realtime_video_comments`

按 video_id 实时获取 TikTok 视频评论列表。单次基价：约 2 青虎积分（按量）。

线上说明：通过视频video_id获取该视频的评论列表信息 注：实时接口随时可能会遇到风控检测，如返回code=500请进行重试

- 这是实时接口，偶发风控会返回失败，可原样重试一次。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `video_id` | ✅ | string |  |  |

其他选填：`offset`、`count`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"tiktok_realtime_video_comments","params":{"video_id":"<video_id>"}}`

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

- 本技能负责 TikTok 上表列出的 16 个数据工具。用户要的数据超出这些工具的返回范围时，用同系列技能补齐，**不要用名字相近的工具凑合，也不要改用浏览器抓网页**。
- 要做完整分析（选品决策、竞品拆解、蓝海挖掘、内容运营等多步编排）时，转交同系列场景技能：「TikTok-选品决策专家 | 青虎AI」（`qinghu-tiktok-decision`）、「TikTok-蓝海爆品采集师 | 青虎AI」（`qinghu-tiktok-bluesea-collector`）、「TikTok-单品分析师 | 青虎AI」（`qinghu-tiktok-product-analyst`）、「TikTok-达人带货选品建联专家 | 青虎AI」（`qinghu-tiktok-influencer`）、「TikTok-社媒运营专家 | 青虎AI」（`qinghu-tiktok-social`）、「TikTok-视频复刻专家 | 青虎AI」（`qinghu-tiktok-video-clone`）。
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
