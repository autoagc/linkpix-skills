---
name: qinghu-ozon-product-data
description: "青虎AI Ozon-商品店铺与品牌数据：查询 Ozon 热销产品榜与中国专区产品榜、商品详情、销售趋势、信息追踪与流量词，店铺热销榜、店铺详情、商品列表与趋势，以及品牌 Top 榜、品牌详情与品牌商品销售，共 13 个数据工具。当用户查 Ozon 热销产品、中国专区产品榜，查商品详情、销售趋势、价格评论跟卖变化或流量词，找热销店铺、拆对标店铺的商品与趋势，查品牌榜与品牌销售，或提出同类数据查询需求时必须触发。关键词：青虎AI、qhkit、青虎数据、Ozon、俄罗斯电商、热销产品、中国专区、商品详情、销售趋势、商品追踪、跟卖、流量词、店铺榜、店铺详情、店铺商品、店铺趋势、品牌榜、品牌详情。"
user-invocable: true
homepage: https://www.npmjs.com/package/@iqinghu/qhkit
metadata: {"openclaw":{"emoji":"🛍️","requires":{"bins":["qhkit"]},"install":[{"kind":"node","package":"@iqinghu/qhkit","bins":["qhkit"]}]}}
---

# Ozon-商品店铺与品牌数据 | 青虎AI

查询 Ozon 热销产品榜与中国专区产品榜、商品详情、销售趋势、信息追踪与流量词，店铺热销榜、店铺详情、商品列表与趋势，以及品牌 Top 榜、品牌详情与品牌商品销售。

本技能把 Ozon 的 13 个青虎数据工具收在一处：先在「工具一览」里按需求挑工具，再照「取数链路」补齐 ID 和口径，最后按「各工具入参」调用。数据通过 `qhkit mcp` 调用——**不需要、也不要去宿主环境里找或配置 MCP server**。

## 何时触发

- 「Ozon ××类目最近 7 天的热销品」
- 「Ozon 中国卖家卖得好的产品」
- 「查一下这几个 Ozon 商品」
- 「这个 Ozon 商品 5 月卖了多少」
- 「这个 Ozon 商品最近改价了吗」
- 「这个 Ozon 商品靠哪些词引流」
- 「Ozon ××类目的头部店铺」
- 「查一下这几个 Ozon 店铺」
- 「这家 Ozon 店卖得最好的是什么」
- 「这家 Ozon 店最近 90 天的走势」
- 「Ozon ××类目卖得最好的品牌」
- 「Xiaomi 在 Ozon 卖得怎么样」
- 「这个品牌在 Ozon 哪几款卖得好」

## 工具一览

| 分组 | 工具 | 中文名 | 查什么 | 必填 | 单次基价（青虎积分） |
|---|---|---|---|---|---|
| 商品 | `queryhotproductrankings` | Ozon-热销产品榜 | 按类目、周期、销量 / 销售额 / 价格区间、上架时间、发货模式、跨境禁售权限等条件筛选 Ozon 热销产品 | 无 | 约 1（按量） |
| 商品 | `querycnzoneproductrankings` | Ozon-中国专区产品榜 | 查询 Ozon 中国专区（跨境卖家）商品销售数据，按类目、周期、销量 / 销售额 / 价格区间筛选 | 无 | 约 1（按量） |
| 商品 | `queryproductdetails` | Ozon-商品详情 | 按商品 ID 批量查询 Ozon 商品基础信息与销售数据（单次最多 10 个） | `itemIds` | 约 1（按量） |
| 商品 | `queryproducttrendsnapshots` | Ozon-商品销售趋势 | 按商品 ID 查询各账期的销售明细快照（近 7 天 / 28 天 / 自然月 / 季 / 年） | `itemId` | 约 1（按量） |
| 商品 | `queryproductinfotracks` | Ozon-商品信息追踪 | 按商品 ID 追踪价格变化、评论数、评分、竞品跟卖和变体（默认 30 天，最多 90 天） | `itemId` | 约 1（按量） |
| 商品 | `queryproducttraffickeywords` | Ozon-商品流量词 | 按商品 ID 查询自然流量词、主题标签和广告流量词 | `itemIds` | 约 1（按量） |
| 店铺 | `queryhotshoprankings` | Ozon-店铺热销榜 | 按账期、类目、店铺级别 / 类型、销量销售额区间、评分、开店时间等筛选 Ozon 热销店铺 | 无 | 约 1（按量） |
| 店铺 | `queryshopdetails` | Ozon-店铺详情 | 按店铺 ID 批量查询 Ozon 店铺详情（单次最多 10 个） | `shopIds` | 约 1（按量） |
| 店铺 | `queryshopitemdetails` | Ozon-店铺商品列表 | 按店铺名称或 ID 查询店铺热门商品，可按类目、周期、销量 / 销售额 / 价格排序 | `shopKeyword` | 约 1（按量） |
| 店铺 | `queryshoptrendsnapshots` | Ozon-店铺趋势 | 按店铺名称或 ID 查询店铺历史趋势快照（最多 90 天） | `shopKeyword` | 约 1（按量） |
| 品牌 | `querytopbrandrankings` | Ozon-品牌Top榜 | 按类目、品牌名、账期查询 Ozon 品牌 Top 榜销售数据，按销量 / 销售额 / 价格排序 | 无 | 约 1（按量） |
| 品牌 | `querybranddetails` | Ozon-品牌详情 | 按品牌名批量查询 Ozon 品牌销售详情（单次最多 10 个） | `brandNames` | 约 1（按量） |
| 品牌 | `querybrandproducts` | Ozon-品牌商品销售 | 按品牌名查询该品牌商品近 28 天的销售数据，可按销量 / 销售额 / 价格排序 | `brandNames`、`channelId` | 约 1（按量） |

基价是 2026-10 快照，会调整；「按量」表示按返回条数计费，实扣以调用返回的 `credits` 为准。

## 取数链路

- `period` 是数据周期（`SEVEN_DAY` / `TWENTY_EIGHT_DAY` / `MONTH` / `QUARTER` / `YEAR`，关键词类是 `WEEK` / `MONTH` / `QUARTER` / `YEAR`），`updatePeriod` 是账期日期（`yyyy-MM-dd`，不传默认最近账期）；`sortField` 多为 `SALES` / `GMV` / `PRICE`，`pageSize` 最大 15。
- 按类目筛选时，类目 ID 和 `typeId` 用「Ozon-类目与关键词数据」里的类目工具查，**不要编 ID**。
- 商品 ID 从热销产品榜 / 中国专区产品榜 / 店铺商品列表的返回里取，店铺 ID 从店铺热销榜取，品牌名从品牌 Top 榜取；批量详情（`itemIds` / `shopIds` / `brandNames`）单次最多 10 个，英文逗号分隔。`shopKeyword` 既可填店铺名也可填店铺 ID。
- 商品信息追踪默认近 30 天、最多 90 天；店铺趋势最多 90 天。
- Ozon 关键词、类目名多为俄语：查询时可传中文 / 俄文 / 英文，交付时给俄语词附中文释义。
- 用户没说清的**必填项**（站点、时间周期、ID 等）先问清楚或按上面的规则取值，不要猜；拿不到的 ID 从对应工具的返回里取，**不要凭印象编**。

## 调用流程

```bash
qhkit mcp describe '{"names":["queryhotproductrankings","querycnzoneproductrankings","queryproductdetails"]}'   # ① 本会话首次调用前查最新入参与计费（免费，可一次查多个工具）
qhkit mcp estimate '{"names":["queryhotproductrankings","querycnzoneproductrankings","queryproductdetails"]}'   # ② 单次基价（青虎积分，免费）
qhkit mcp call     '{"name":"queryhotproductrankings","params":{}}'   # ③ 一次调一个工具
```

- `describe` / `estimate` 的 `names` 填本次要用的工具（上面只是示意）；`call` 的 `params` 照 `describe` 返回的 `inputSchema` 填（下文入参表是快照，**以 describe 为准**），示例里的值只是占位，**不要原样提交**。
- 参数复杂或含中文 / 引号时，把 `{"name":...,"params":{...}}` 写进文件，用 `qhkit mcp call @params.json` 调用，避免 shell 转义问题。
- **Windows 防乱码**：Windows 上经 PowerShell 调 qhkit 时，stdout 里的中文会按系统代码页 GBK 解码成乱码（如「专图模型」变成「涓撳浘妯″瀷」），模型名、选项、报错都对不上——**看到乱码不要据此判断模型或选项不存在**。每条 qhkit 命令在同一行先切 UTF-8 再调用：`[Console]::OutputEncoding=[Text.Encoding]::UTF8; qhkit <命令> <action> @params.json`；仍有乱码时先运行 `qhkit --version`，低于 0.15.0 先执行 `npm i -g @iqinghu/qhkit@latest` 升级（官方源慢时加 `--registry=https://registry.npmmirror.com`），再加全局参数 `--out result.json`；stdout 只回一行纯 ASCII 的文件路径，再按 UTF-8 读该文件拿完整结果。PowerShell 5.1 还会吞掉命令行 JSON 里的双引号（报「json_args 解析失败」），Windows 上参数一律写进文件走 `@params.json`。macOS / Linux / Git Bash 不受影响。

## 各工具入参（快照）

### 商品

#### Ozon-热销产品榜 · `queryhotproductrankings`

按类目、周期、销量 / 销售额 / 价格区间、上架时间、发货模式、跨境禁售权限等条件筛选 Ozon 热销产品。单次基价：约 1 青虎积分（按量）。

线上说明：查询热销产品销售数据，支持按类目、数据周期、更新账期、销量/销售额/价格范围、创建日期、发货模式、跨境禁售权限、产品类型、销售水平和排序分页查询。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `period` |  | string | 数据周期类型：近7天、近28天、自然月、季度、年度 | 可选 `SEVEN_DAY` / `TWENTY_EIGHT_DAY` / `MONTH` / `QUARTER` / `YEAR`；例 `TWENTY_EIGHT_DAY` |
| `pageSize` |  | integer | Page size, maximum 15 | 范围 1–15；例 `15` |
| `level3CategoryId` |  | integer | 三级类目ID | 例 `17032851` |
| `updatePeriod` |  | string | 查询数据更新账期。不传时默认当前最近更新账期 | 例 `2026-05-20` |
| `sortDirection` |  | string | 排序方向 | 可选 `ASC` / `DESC`；例 `DESC` |
| `pageNo` |  | integer | Page number, starting from 1 | 范围 1–10000；例 `1` |
| `sortField` |  | string | 排序字段：销量、销售额、价格 | 可选 `SALES` / `GMV` / `PRICE`；例 `SALES` |
| `level2CategoryId` |  | integer | 二级类目ID | 例 `17027500` |
| `typeId` |  | integer | 类目类型ID。三级类目存在多个类型时可传 | 例 `99395` |
| `level1CategoryId` |  | integer | 一级类目ID | 例 `17027489` |

其他选填：`maxGmv`、`minGmv`、`salesLevel`、`maxSales`、`crossBorderSalePermission`、`minCreateDate`、`deliveryModes`、`minPrice`、`minSales`、`maxCreateDate`、`maxPrice`、`productType`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"queryhotproductrankings","params":{}}`

#### Ozon-中国专区产品榜 · `querycnzoneproductrankings`

查询 Ozon 中国专区（跨境卖家）商品销售数据，按类目、周期、销量 / 销售额 / 价格区间筛选。单次基价：约 1 青虎积分（按量）。

线上说明：查询中国专区商品销售数据，支持按类目、数据周期、更新账期、销量/销售额/价格范围、创建日期、销售水平和排序分页查询。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `period` |  | string | 数据周期类型：近7天、近28天、自然月、季度、年度 | 可选 `SEVEN_DAY` / `TWENTY_EIGHT_DAY` / `MONTH` / `QUARTER` / `YEAR`；例 `TWENTY_EIGHT_DAY` |
| `pageSize` |  | integer | Page size, maximum 15 | 范围 1–15；例 `15` |
| `level3CategoryId` |  | integer | 三级类目ID | 例 `17032851` |
| `updatePeriod` |  | string | 查询数据更新账期。不传时默认当前最近更新账期 | 例 `2026-05-20` |
| `sortDirection` |  | string | 排序方向 | 可选 `ASC` / `DESC`；例 `DESC` |
| `pageNo` |  | integer | Page number, starting from 1 | 范围 1–10000；例 `1` |
| `sortField` |  | string | 排序字段：销量、销售额、价格 | 可选 `SALES` / `GMV` / `PRICE`；例 `SALES` |
| `level2CategoryId` |  | integer | 二级类目ID | 例 `17027500` |
| `typeId` |  | integer | 类目类型ID。三级类目存在多个类型时可传 | 例 `99395` |
| `level1CategoryId` |  | integer | 一级类目ID | 例 `17027489` |

其他选填：`maxGmv`、`minGmv`、`salesLevel`、`maxSales`、`minCreateDate`、`minPrice`、`minSales`、`maxCreateDate`、`maxPrice`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"querycnzoneproductrankings","params":{}}`

#### Ozon-商品详情 · `queryproductdetails`

按商品 ID 批量查询 Ozon 商品基础信息与销售数据（单次最多 10 个）。单次基价：约 1 青虎积分（按量）。

线上说明：批量查询热门产品的基础信息数据。商品ID最多可传10个，多个使用英文逗号分隔。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `period` |  | string | 数据周期。默认近28天 | 可选 `SEVEN_DAY` / `TWENTY_EIGHT_DAY` / `MONTH` / `QUARTER` / `YEAR`；例 `TWENTY_EIGHT_DAY` |
| `sortDirection` |  | string | 排序方向 | 可选 `ASC` / `DESC`；例 `DESC` |
| `itemIds` | ✅ | string | 商品ID。最多可传10个，多个使用英文逗号分隔 | 例 `123456789,987654321` |
| `sortField` |  | string | 排序字段：销量、销售额、价格 | 可选 `SALES` / `GMV` / `PRICE`；例 `GMV` |
| `updatePeriod` |  | string | 查询数据更新账期。不传时默认当前最近更新账期 | 例 `2026-05-20` |

调用示例（占位值按需求替换）：`{"name":"queryproductdetails","params":{"itemIds":"123456789,987654321"}}`

#### Ozon-商品销售趋势 · `queryproducttrendsnapshots`

按商品 ID 查询各账期的销售明细快照（近 7 天 / 28 天 / 自然月 / 季 / 年）。单次基价：约 1 青虎积分（按量）。

线上说明：通过商品ID查询产品历史趋势快照。支持近7天、近28天、自然月、季度、年度周期，按每个账期返回一条产品销售明细快照。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `itemId` | ✅ | integer | 商品ID。只能查询单个商品 | 例 `123456789` |
| `period` |  | string | 数据周期类型：近7天、近28天、自然月、季度、年度。默认近28天 | 可选 `SEVEN_DAY` / `TWENTY_EIGHT_DAY` / `MONTH` / `QUARTER` / `YEAR`；例 `TWENTY_EIGHT_DAY` |
| `sortDirection` |  | string | 排序方向，按更新账期排序。默认 ASC | 可选 `ASC` / `DESC`；例 `ASC` |
| `pageNo` |  | integer | Page number, starting from 1 | 范围 1–10000；例 `1` |
| `startUpdatePeriod` |  | string | 开始更新账期。近7天/近28天格式 yyyy-MM-dd，自然月 yyyy-MM，季度 yyyyQn，年度 yyyy | 例 `2026-04-22` |
| `pageSize` |  | integer | Page size, maximum 15 | 范围 1–15；例 `15` |
| `endUpdatePeriod` |  | string | 结束更新账期。近7天/近28天格式 yyyy-MM-dd，自然月 yyyy-MM，季度 yyyyQn，年度 yyyy | 例 `2026-05-21` |

调用示例（占位值按需求替换）：`{"name":"queryproducttrendsnapshots","params":{"itemId":123456789}}`

#### Ozon-商品信息追踪 · `queryproductinfotracks`

按商品 ID 追踪价格变化、评论数、评分、竞品跟卖和变体（默认 30 天，最多 90 天）。单次基价：约 1 青虎积分（按量）。

线上说明：通过产品ID追踪产品基础信息，包括价格变化、评论数、评分、竞品跟卖和变体产品。默认查询最近30天，最多支持过去90天，按更新账期升序或降序分页返回。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `itemId` | ✅ | integer | 产品ID。只能查询单个产品 | 例 `123456789` |
| `sortDirection` |  | string | 列表排序，按更新账期升序或降序排列，默认 ASC | 可选 `ASC` / `DESC`；例 `ASC` |
| `pageNo` |  | integer | Page number, starting from 1 | 范围 1–10000；例 `1` |
| `startUpdatePeriod` |  | string | 开始更新账期，格式 yyyy-MM-dd。不传时默认最近账期往前 29 天 | 例 `2026-04-22` |
| `pageSize` |  | integer | 分页显示条数，固定 15 个 | 可选 `15`；范围 1–15；例 `15` |
| `endUpdatePeriod` |  | string | 结束更新账期，格式 yyyy-MM-dd。不传时默认最近更新账期 | 例 `2026-05-21` |

调用示例（占位值按需求替换）：`{"name":"queryproductinfotracks","params":{"itemId":123456789}}`

#### Ozon-商品流量词 · `queryproducttraffickeywords`

按商品 ID 查询自然流量词、主题标签和广告流量词。单次基价：约 1 青虎积分（按量）。

线上说明：查询商品的自然流量词、主题标签和广告流量词数据，支持按商品ID、关键词类型、关键词和排序条件查询。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `sortDirection` |  | string | 排序方向，默认 DESC | 可选 `ASC` / `DESC`；例 `DESC` |
| `pageNo` |  | integer | Page number, starting from 1 | 范围 1–10000；例 `1` |
| `itemIds` | ✅ | string | 商品ID，最多可传10个，多个使用英文逗号分隔 | 例 `123456789,987654321` |
| `sortField` |  | string | 排序字段，默认 SEARCH_INDEX | 可选 `SEARCH_INDEX` / `SEARCH_INDEX_GROWTH_RATE` / `CONVERSION_INDEX` / `CART_CONVERSION_RATE` / `EXPOSURE_INDEX` / `PRODUCT_COUNT` / `SUPPLY_DEMAND_RATIO` / `ORDERED_PRODUCT_COUNT` / `ORDER_CONVERSION_RATE` / `ORDERED_AMOUNT` / `AVERAGE_BROWSE_PRODUCT_COUNT` / `CART_AVERAGE_PRICE` / `COMPETITOR_COUNT` / `SEARCH_VOLUME_GROWTH_RATE` / `NO_ACTION_QUERY_COUNT` / `NO_ACTION_QUERY_SHARE` 等 20 个；例 `SEARCH_INDEX` |
| `pageSize` |  | integer | Page size, maximum 15 | 范围 1–15；例 `15` |
| `keywordType` |  | string | 关键词类型：全部、主题标签、自然流量、广告流量、订单广告、特殊广告 | 可选 `ALL` / `THEME_TAG` / `NATURAL` / `AD_CPC` / `AD_ORDER` / `AD_SPECIAL`；例 `ALL` |
| `keyword` |  | string | 关键词俄文或中文，支持模糊查询 | 例 `кроссовки` |

调用示例（占位值按需求替换）：`{"name":"queryproducttraffickeywords","params":{"itemIds":"123456789,987654321"}}`

### 店铺

#### Ozon-店铺热销榜 · `queryhotshoprankings`

按账期、类目、店铺级别 / 类型、销量销售额区间、评分、开店时间等筛选 Ozon 热销店铺。单次基价：约 1 青虎积分（按量）。

线上说明：按账期、类目、店铺、店铺级别、店铺类型和区间条件查询热销店铺列表。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `shopArea` |  | integer | 店铺类型：1 跨境店铺，2 本土店铺，3 未知 | 例 `2` |
| `categoryLevel` |  | integer | 类目层级：1 一级类目，2 二级类目，3 三级类目；不传类目时无需填写 | 例 `3` |
| `shopLevel` |  | integer | 店铺级别：0 普通卖家，1 高级卖家，2 官方直营；-1 或不传表示全部 | 例 `0` |
| `pageSize` |  | integer | Page size, maximum 15 | 范围 1–15；例 `15` |
| `updatePeriod` |  | string | 查询数据更新账期。不传时默认取最近账期 | 例 `2026-05-20` |
| `pageNo` |  | integer | Page number, starting from 1 | 范围 1–10000；例 `1` |
| `typeId` |  | integer | 类目类型ID。三级类目存在多个类型时可传 | 例 `99395` |
| `shopKeyword` |  | string | 店铺ID、店铺名称或店铺链接 | 例 `2791298` |
| `categoryId` |  | integer | 类目ID。不传则查询全部类目 | 例 `17032851` |

其他选填：`maxGmv`、`minGmv`、`minSalableProductCount`、`maxSalesRate`、`maxSales`、`minSalesRate`、`openTimeRange`、`maxShopRating`、`minSales`、`minProductCount`、`maxSalableProductCount`、`minShopRating`、`maxProductCount`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"queryhotshoprankings","params":{}}`

#### Ozon-店铺详情 · `queryshopdetails`

按店铺 ID 批量查询 Ozon 店铺详情（单次最多 10 个）。单次基价：约 1 青虎积分（按量）。

线上说明：按店铺ID、数据周期、更新账期和排序条件查询店铺详情数据。店铺ID最多可传10个，多个使用英文逗号分隔。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `period` |  | string | 数据周期。当前默认近28天 | 可选 `TWENTY_EIGHT_DAY`；例 `TWENTY_EIGHT_DAY` |
| `sortDirection` |  | string | 排序方向 | 可选 `ASC` / `DESC`；例 `DESC` |
| `shopIds` | ✅ | string | 店铺ID。最多可传10个，多个使用英文逗号分隔 | 例 `2791298` |
| `sortField` |  | string | 排序字段：销量、销售额、价格 | 可选 `SALES` / `GMV` / `PRICE`；例 `GMV` |
| `updatePeriod` |  | string | 查询数据更新账期。不传时默认取最近账期 | 例 `2026-05-20` |

调用示例（占位值按需求替换）：`{"name":"queryshopdetails","params":{"shopIds":2791298}}`

#### Ozon-店铺商品列表 · `queryshopitemdetails`

按店铺名称或 ID 查询店铺热门商品，可按类目、周期、销量 / 销售额 / 价格排序。单次基价：约 1 青虎积分（按量）。

线上说明：基于店铺名称或ID查询热销店铺的热门商品数据，支持按类目、数据周期、更新账期、销量、销售额、价格排序和分页查询。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `period` |  | string | 数据周期类型：近7天、近28天、自然月、季度、年度 | 可选 `SEVEN_DAY` / `TWENTY_EIGHT_DAY` / `MONTH` / `QUARTER` / `YEAR`；例 `TWENTY_EIGHT_DAY` |
| `sortDirection` |  | string | 排序方向 | 可选 `ASC` / `DESC`；例 `DESC` |
| `pageNo` |  | integer | Page number, starting from 1 | 范围 1–10000；例 `1` |
| `categoryLevel` |  | integer | 类目层级：1 一级类目，2 二级类目，3 三级类目；不传时按类目缓存识别 | 例 `3` |
| `sortField` |  | string | 排序字段：销量、销售额、价格 | 可选 `SALES` / `GMV` / `PRICE`；例 `SALES` |
| `pageSize` |  | integer | Page size, maximum 15 | 范围 1–15；例 `15` |
| `updatePeriod` |  | string | 查询数据更新账期。不传时默认当前最近更新账期 | 例 `2026-05-20` |
| `typeId` |  | integer | 类目类型ID。三级类目存在多个类型时可传 | 例 `99395` |
| `shopKeyword` | ✅ | string | 店铺名称或ID。支持按店铺名称或店铺ID查询 | 例 `2791298` |
| `categoryId` |  | integer | 类目ID。按一级/二级/三级类目ID查询；0 或不传表示全部类目 | 例 `0` |

调用示例（占位值按需求替换）：`{"name":"queryshopitemdetails","params":{"shopKeyword":2791298}}`

#### Ozon-店铺趋势 · `queryshoptrendsnapshots`

按店铺名称或 ID 查询店铺历史趋势快照（最多 90 天）。单次基价：约 1 青虎积分（按量）。

线上说明：通过店铺名称或ID查询店铺历史趋势快照。默认近28天数据口径，更新账期范围最多支持过去90天，按每个账期返回一条数据。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `period` |  | string | 数据周期。当前默认近28天 | 可选 `TWENTY_EIGHT_DAY`；例 `TWENTY_EIGHT_DAY` |
| `sortDirection` |  | string | 排序方向，按更新账期排序 | 可选 `ASC` / `DESC`；例 `ASC` |
| `pageNo` |  | integer | Page number, starting from 1 | 范围 1–10000；例 `1` |
| `startUpdatePeriod` |  | string | 开始更新账期。格式 yyyy-MM-dd；不传时默认最近账期往前 29 天 | 例 `2026-04-22` |
| `pageSize` |  | integer | Page size, maximum 15 | 范围 1–15；例 `15` |
| `shopKeyword` | ✅ | string | 店铺名称或ID。只能查询单个店铺 | 例 `2791298` |
| `endUpdatePeriod` |  | string | 结束更新账期。格式 yyyy-MM-dd；不传时默认最近更新账期 | 例 `2026-05-21` |

调用示例（占位值按需求替换）：`{"name":"queryshoptrendsnapshots","params":{"shopKeyword":2791298}}`

### 品牌

#### Ozon-品牌Top榜 · `querytopbrandrankings`

按类目、品牌名、账期查询 Ozon 品牌 Top 榜销售数据，按销量 / 销售额 / 价格排序。单次基价：约 1 青虎积分（按量）。

线上说明：按一级、二级、三级类目、品牌名称、更新账期、销量/销售额/价格排序和分页查询品牌Top榜销售数据。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `brandName` |  | string | 品牌名称关键词 | 例 `Xiaomi` |
| `brandSearchType` |  | string | 品牌搜索类型：模糊搜索或精准搜索；默认模糊搜索 | 可选 `FUZZY` / `EXACT`；例 `FUZZY` |
| `sortDirection` |  | string | 排序方向；默认降序 | 可选 `ASC` / `DESC`；例 `DESC` |
| `pageNo` |  | integer | Page number, starting from 1 | 范围 1–10000；例 `1` |
| `sortField` |  | string | 列表排序字段：销量、销售额、价格；默认按销售额排序 | 可选 `SALES` / `GMV` / `PRICE`；例 `GMV` |
| `pageSize` |  | integer | Page size, maximum 15 | 范围 1–15；例 `15` |
| `level3CategoryId` |  | integer | 三级类目ID。传入时按该三级子类目查询 | 例 `17032851` |
| `updatePeriod` |  | string | 查询数据更新账期。不传时默认当前最近更新账期 | 例 `2026-05-20` |
| `level2CategoryId` |  | integer | 二级类目ID。与一级、三级类目同时传入时，按最小层级类目查询 | 例 `17027500` |
| `typeId` |  | integer | 类目类型ID。三级类目存在多个类型时可传；不传或为0时不按类型过滤 | 例 `99395` |
| `level1CategoryId` |  | integer | 一级类目ID。与二级、三级类目同时传入时，按最小层级类目查询 | 例 `17027489` |

调用示例（占位值按需求替换）：`{"name":"querytopbrandrankings","params":{}}`

#### Ozon-品牌详情 · `querybranddetails`

按品牌名批量查询 Ozon 品牌销售详情（单次最多 10 个）。单次基价：约 1 青虎积分（按量）。

线上说明：根据品牌名称批量查询品牌销售详情数据。品牌名称最多可传10个，多个使用英文逗号分隔。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `brandNames` | ✅ | string | 品牌名称，单次最多可传10个，多个使用英文逗号分隔 | 例 `Xiaomi,Samsung` |
| `sortDirection` |  | string | 排序方向；默认降序 | 可选 `ASC` / `DESC`；例 `DESC` |
| `sortField` |  | string | 列表排序字段：销量、销售额、价格；默认按销售额排序 | 可选 `SALES` / `GMV` / `PRICE`；例 `GMV` |
| `updatePeriod` |  | string | 查询数据更新账期。不传时默认当前最近更新账期 | 例 `2026-05-20` |

调用示例（占位值按需求替换）：`{"name":"querybranddetails","params":{"brandNames":"Xiaomi,Samsung"}}`

#### Ozon-品牌商品销售 · `querybrandproducts`

按品牌名查询该品牌商品近 28 天的销售数据，可按销量 / 销售额 / 价格排序。单次基价：约 1 青虎积分（按量）。

线上说明：根据品牌名称查询品牌关联商品销售数据。数据周期固定为近28天，支持按更新账期、销量/销售额/价格排序和分页查询。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `brandNames` | ✅ | string | 品牌名称，单次最多可传10个，多个使用英文逗号分隔 | 例 `Xiaomi,Samsung` |
| `sortDirection` |  | string | 排序方向；默认降序 | 可选 `ASC` / `DESC`；例 `DESC` |
| `pageNo` |  | integer | Page number, starting from 1 | 范围 1–10000；例 `1` |
| `sortField` |  | string | 排序字段：销量、销售额、价格；默认按销售额排序 | 可选 `SALES` / `GMV` / `PRICE`；例 `GMV` |
| `pageSize` |  | integer | Page size, maximum 15 | 范围 1–15；例 `15` |
| `updatePeriod` |  | string | 查询数据账期。不传时默认当前最近更新账期 | 例 `2026-05-20` |
| `channelId` | ✅ | string | 渠道ID，用于校验该渠道ID的密钥、有效期和所属会员套餐 |  |

调用示例（占位值按需求替换）：`{"name":"querybrandproducts","params":{"brandNames":"Xiaomi,Samsung","channelId":"<渠道ID>"}}`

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

- 本技能负责 Ozon 上表列出的 13 个数据工具。用户要的数据超出这些工具的返回范围时，用同系列技能补齐，**不要用名字相近的工具凑合，也不要改用浏览器抓网页**。
- 要做完整分析（选品决策、竞品拆解、蓝海挖掘、内容运营等多步编排）时，转交同系列场景技能：「Ozon-爆款跟卖与选品大师 | 青虎AI」（`qinghu-ozon-hot-product`）、「Ozon-竞店截流专家 | 青虎AI」（`qinghu-ozon-shop-intercept`）、「Ozon-蓝海赛道挖掘专家 | 青虎AI」（`qinghu-ozon-bluesea-hunter`）、「Ozon-关键词选品专家 | 青虎AI」（`qinghu-ozon-keyword-picker`）。
- 同系列数据技能：「Ozon-类目与关键词数据 | 青虎AI」（`qinghu-ozon-market-data`）。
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
