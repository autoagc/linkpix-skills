---
name: qinghu-amazon-data
description: "青虎AI 亚马逊-数据查询：一站查询亚马逊 ASIN 详情与历史趋势、评论、类目节点、类目市场与价格分布、卖家所属地、热卖产品与同行竞品、关键词挖掘与搜索趋势、ASIN 流量词与出单词反查，以及 Google Trends 关键词热度，共 16 个数据工具。当用户查亚马逊某个 ASIN 的详情、价格或 BSR 走势、评论，查类目节点、评估类目市场与价格带，筛热卖产品或同行竞品，挖关键词、看关键词搜索趋势或 Google 趋势，反查 ASIN 流量词 / 出单词，或提出同类数据查询需求时必须触发。关键词：青虎AI、qhkit、青虎数据、亚马逊、Amazon、ASIN、BSR、Keepa、价格趋势、评论、类目节点、类目市场、价格分布、卖家所属地、热卖产品、竞品、关键词挖掘、搜索趋势、流量词、出单词、Google Trends。"
user-invocable: true
homepage: https://www.npmjs.com/package/@iqinghu/qhkit
metadata: {"openclaw":{"emoji":"📦","requires":{"bins":["qhkit"]},"install":[{"kind":"node","package":"@iqinghu/qhkit","bins":["qhkit"]}]}}
---

# 亚马逊-数据查询 | 青虎AI

一站查询亚马逊 ASIN 详情与历史趋势、评论、类目节点、类目市场与价格分布、卖家所属地、热卖产品与同行竞品、关键词挖掘与搜索趋势、ASIN 流量词与出单词反查，以及 Google Trends 关键词热度。

本技能把 亚马逊 的 16 个青虎数据工具收在一处：先在「工具一览」里按需求挑工具，再照「取数链路」补齐 ID 和口径，最后按「各工具入参」调用。数据通过 `qhkit mcp` 调用——**不需要、也不要去宿主环境里找或配置 MCP server**。

## 何时触发

- 「查一下这个 ASIN」
- 「这个 ASIN 的价格走势」
- 「看看这个 ASIN 的差评」
- 「帮我在美国站选品」
- 「看看这个品牌/卖家还卖什么」
- 「××在亚马逊属于哪个类目」
- 「找卖家不多、均价 20-80 美元的类目」
- 「这个类目还能不能进」
- 「这个类目需求在涨还是在跌」
- 「这个类目主流卖多少钱」
- 「这个类目中国卖家多吗」
- 「帮我挖一下 water bottle 的关键词」
- 「这个词最近搜索量涨了吗」
- 「这个 ASIN 靠哪些词拿流量」
- 「这个 ASIN 的出单词」
- 「看看这个词在 Google 上的热度」

## 工具一览

| 分组 | 工具 | 中文名 | 查什么 | 必填 | 单次基价（青虎积分） |
|---|---|---|---|---|---|
| 商品与竞品 | `asin_detail` | 亚马逊-ASIN详情查询 | 查询单个 ASIN 的基础信息、类目与 BSR、价格、评论、卖家、变体和运营标识 | `marketplace`、`asin` | 约 2（按量） |
| 商品与竞品 | `keepa_info` | 亚马逊-商品历史趋势 | 查询单个 ASIN 的价格、成交价、BSR、评论数、评分、卖家数、Buy Box 等历史趋势，以及 FBA 费用、尺寸重量（不含销量） | `marketplace`、`asin` | 约 2（按量） |
| 商品与竞品 | `review` | 亚马逊-商品评论查询 | 按星级、评论类型拉取指定 ASIN 的评论标题、内容、评分、评论时间 | `marketplace`、`asin` | 约 2（按量） |
| 商品与竞品 | `product_research` | 亚马逊-热卖产品筛选 | 按关键词、类目、价格、销量、销售额、BSR 及增长、评分、利润率、配送方式等多维条件筛选亚马逊商品 | `request.marketplace` | 约 2 |
| 商品与竞品 | `competitor_lookup` | 亚马逊-同行竞品查询 | 按市场、月份、品牌、卖家、ASIN、类目、关键词筛选商品列表，返回销量、销售额、BSR、价格、评分等运营指标 | `request.marketplace` | 约 2 |
| 类目与市场 | `product_node` | 亚马逊-类目节点查询 | 通过关键词、类目名称、节点路径或节点 ID 查亚马逊类目，返回层级路径、名称和商品数量；也是其他亚马逊工具 nodeIdPath 的来源 | `request.marketplace` | 约 2 |
| 类目与市场 | `market_research` | 亚马逊-类目市场筛选 | 从类目维度评估市场规模、竞争强度、垄断程度、利润空间与新品机会，按条件筛选可进入的类目 | `request.marketplace` | 约 2（按量） |
| 类目与市场 | `market_research_statistics` | 亚马逊-类目市场统计 | 对已选定的类目节点做深度统计：市场规模与成熟度、头部垄断程度、新品存活与成长、价格利润销量差距 | `request.marketplace`、`request.nodeIdPath` | 约 2（按量） |
| 类目与市场 | `market_product_demand_trend` | 亚马逊-类目需求趋势 | 分析指定类目节点的页面浏览量、商品总数、退货率、搜索购买比等需求趋势指标 | `request.marketplace`、`request.nodeIdPath` | 约 2（按量） |
| 类目与市场 | `market_price_distribution` | 亚马逊-类目价格分布 | 分析指定类目节点下商品的价格区间分布、销量占比、销售效率和评分表现，找可切入价格带 | `request.marketplace`、`request.nodeIdPath` | 约 2（按量） |
| 类目与市场 | `market_seller_country_distribution` | 亚马逊-卖家所属地分布 | 统计指定类目节点下卖家所属国家/地区的商品数量与销量、销售额占比，判断是否中国卖家主导 | `request.marketplace`、`request.nodeIdPath` | 约 2 |
| 关键词与流量 | `keyword_miner` | 亚马逊-关键词挖掘 | 围绕种子词系统挖掘亚马逊关键词，评估搜索量、购买量、购买率、商品数、广告竞品、PPC 竞价、点击集中度、SPR | `request.keyword`、`request.marketplace` | 约 2（按量） |
| 关键词与流量 | `keyword_research_trends` | 亚马逊-关键词搜索趋势 | 查询关键词的搜索量、购买量、购买率及同比、环比、近三个月增长率 | `marketplace`、`keyword` | 约 2（按量） |
| 关键词与流量 | `traffic_keyword` | 亚马逊-ASIN流量词反查 | 反查指定 ASIN 实际获得曝光的关键词，含搜索量、自然排名、广告排名、流量占比和 PPC 竞价参考 | `request.marketplace`、`request.asin` | 约 2 |
| 关键词与流量 | `keyword_order` | 亚马逊-ASIN出单词反查 | 反查一个或多个 ASIN 在指定周期内真正带来曝光与转化的关键词，判断转化结构在改善还是恶化 | `request.asins`、`request.date`、`request.reverseType`、`request.marketplace` | 约 2（按量） |
| 关键词与流量 | `google_trend` | Google-关键词趋势 | 查询 Google Trends 中关键词在指定市场的搜索热度变化，判断是上升期、稳定期、衰退期还是周期性波动 | `request.marketplace` | 约 2（按量） |

基价是 2026-10 快照，会调整；「按量」表示按返回条数计费，实扣以调用返回的 `credits` 为准。

## 取数链路

- 站点 `marketplace` 只认 `US` `JP` `UK` `DE` `FR` `IT` `ES` `CA` `IN` `MX` `BR` `AU` `AE`；用户没说就问。用户贴亚马逊链接时，按域名定站点（amazon.com→US、amazon.co.jp→JP…），从链接取 ASIN（B0 开头 10 位）。
- 类目 ID（`nodeIdPath`）一律先用 `product_node` 查：中文类目名先翻成站点语言再搜，只用它返回的类目数据，**不要编 ID**。
- 多数工具的参数包在 `request` 对象里（`{"request":{"marketplace":"US",...}}`）；`asin_detail`、`keepa_info`、`review`、`keyword_research_trends` 是平铺参数——以 `describe` 返回的 `inputSchema` 为准。
- `keyword_order` 的 `date` 跟着 `reverseType` 走：`W` 填当周周六（`yyyyMMdd`），`M` 填月份（`yyyyMM`）。
- 常见串法：评估类目 `product_node` → `market_research` 筛类目 → `market_research_statistics` / `market_price_distribution` / `market_seller_country_distribution` 深挖 → `product_research` 找款；看单品 `asin_detail` + `keepa_info` + `review`；以词定款 `keyword_miner` → `keyword_research_trends` + `google_trend` 验证趋势 → `traffic_keyword` / `keyword_order` 反查竞品的流量词与出单词。
- 用户没说清的**必填项**（站点、时间周期、ID 等）先问清楚或按上面的规则取值，不要猜；拿不到的 ID 从对应工具的返回里取，**不要凭印象编**。

## 调用流程

```bash
qhkit mcp describe '{"names":["asin_detail","keepa_info","review"]}'   # ① 本会话首次调用前查最新入参与计费（免费，可一次查多个工具）
qhkit mcp estimate '{"names":["asin_detail","keepa_info","review"]}'   # ② 单次基价（青虎积分，免费）
qhkit mcp call     '{"name":"asin_detail","params":{"asin":"<Amazon ASIN>","marketplace":"US"}}'   # ③ 一次调一个工具
```

- `describe` / `estimate` 的 `names` 填本次要用的工具（上面只是示意）；`call` 的 `params` 照 `describe` 返回的 `inputSchema` 填（下文入参表是快照，**以 describe 为准**），示例里的值只是占位，**不要原样提交**。
- 参数复杂或含中文 / 引号时，把 `{"name":...,"params":{...}}` 写进文件，用 `qhkit mcp call @params.json` 调用，避免 shell 转义问题。
- **Windows 防乱码**：Windows 上经 PowerShell 调 qhkit 时，stdout 里的中文会按系统代码页 GBK 解码成乱码（如「专图模型」变成「涓撳浘妯″瀷」），模型名、选项、报错都对不上——**看到乱码不要据此判断模型或选项不存在**。每条 qhkit 命令在同一行先切 UTF-8 再调用：`[Console]::OutputEncoding=[Text.Encoding]::UTF8; qhkit <命令> <action> @params.json`；仍有乱码时先运行 `qhkit --version`，低于 0.15.0 先执行 `npm i -g @iqinghu/qhkit@latest` 升级（官方源慢时加 `--registry=https://registry.npmmirror.com`），再加全局参数 `--out result.json`；stdout 只回一行纯 ASCII 的文件路径，再按 UTF-8 读该文件拿完整结果。PowerShell 5.1 还会吞掉命令行 JSON 里的双引号（报「json_args 解析失败」），Windows 上参数一律写进文件走 `@params.json`。macOS / Linux / Git Bash 不受影响。

## 各工具入参（快照）

### 商品与竞品

#### 亚马逊-ASIN详情查询 · `asin_detail`

查询单个 ASIN 的基础信息、类目与 BSR、价格、评论、卖家、变体和运营标识。单次基价：约 2 青虎积分（按量）。

线上说明：查询单个Amazon ASIN的基础信息、类目、价格、评论、卖家、变体和运营标识。

- 用户贴亚马逊链接时，从链接取 ASIN（B0 开头 10 位）与站点（amazon.com→US、amazon.co.jp→JP…）。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `marketplace` | ✅ | string | Amazon站点代码 | 可选 `US` / `JP` / `UK` / `DE` / `FR` / `IT` / `ES` / `CA` / `IN` / `MX` / `BR` / `AU` / `AE` |
| `asin` | ✅ | string | Amazon ASIN |  |

其他选填：`returnFields`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"asin_detail","params":{"asin":"<Amazon ASIN>","marketplace":"US"}}`

#### 亚马逊-商品历史趋势 · `keepa_info`

查询单个 ASIN 的价格、成交价、BSR、评论数、评分、卖家数、Buy Box 等历史趋势，以及 FBA 费用、尺寸重量（不含销量）。单次基价：约 2 青虎积分（按量）。

线上说明：获取指定 Amazon ASIN 的完整商品画像及多维度历史趋势数据(不含有销量数据)。 本工具用于对单个 ASIN 进行深度分析，同时返回商品的静态基础信息 与随时间变化的核心经营指标趋势数据，适用于选品评估、竞品分析、 定价与跟卖监控、Listing 健康度分析等专业卖家场景。 返回内容包括但不限于： - 商品基础信息：标题、品牌、图片、ASIN 链接、商品状态、是否可售 - 类目与排名信息：大类 / 小类 BSR、类目节点路径及其历史变化 - 价格相关趋势：售价、成交价、划线价、黄金购物车价格历史 - 竞争环境指标：卖家数量变化、Buy Box 卖家 ID 历史 - 用户反馈指标：评论数、评分值的历史趋势 - 变体与父子体关系：父 ASIN、变体 ASIN 列表 - 物流与成本信息：FBA 费用、商品尺寸、重量、包装信息 所有趋势字段均以标准时间序列结构返回（如 timePoint: 时间戳, value: 为对应的值）， 可直接用于趋势分析、图表展示或 AI 自动解读。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `marketplace` | ✅ | string | Amazon 站点 | 可选 `US` / `JP` / `UK` / `DE` / `FR` / `IT` / `ES` / `CA` / `IN` / `MX` / `BR` / `AU` / `AE` |
| `asin` | ✅ | string |  |  |

其他选填：`returnFields`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"keepa_info","params":{"marketplace":"US","asin":"<asin>"}}`

#### 亚马逊-商品评论查询 · `review`

按星级、评论类型拉取指定 ASIN 的评论标题、内容、评分、评论时间。单次基价：约 2 青虎积分（按量）。

线上说明：查询指定ASIN评论标题、内容、评分、评论人、评论时间等用户反馈数据。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `marketplace` | ✅ | string | Amazon站点代码 | 可选 `US` / `JP` / `UK` / `DE` / `FR` / `IT` / `ES` / `CA` / `IN` / `MX` / `BR` / `AU` / `AE` |
| `asin` | ✅ | string | Amazon ASIN |  |

其他选填：`size`、`typeList`、`starList`、`page`、`returnFields`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"review","params":{"asin":"<Amazon ASIN>","marketplace":"US"}}`

#### 亚马逊-热卖产品筛选 · `product_research`

按关键词、类目、价格、销量、销售额、BSR 及增长、评分、利润率、配送方式等多维条件筛选亚马逊商品。单次基价：约 2 青虎积分。

线上说明：高级商品筛选工具，用于在 Amazon 指定市场中， 根据关键词、品牌、卖家、类目、价格区间、销量、销售额、 BSR 排名及增长、评分、评论数、利润率、配送方式等多维条件， 精准筛选符合特定商业条件的商品列表。 适用于以下场景： - 爆品 / 潜力品筛选 - 蓝海机会挖掘 - 条件化选品（价格、利润、销量、竞争度） - 按规则扫描整个类目或关键词市场

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `request` | ✅ | object | 对象，字段见下 |  |
| `request.marketplace` | ✅ | string | Amazon 站点代码（枚举值）：US, JP, UK, DE, FR, IT, ES, CA, IN, MX, BR, AU, AE |  |

其他选填：`request.maxLqs`、`request.minBsrCr`、`request.matchType`、`request.minRevenueCr`、`request.minFba`、`request.returnFields`、`request.variation`、`request.maxProfit`、`request.minSellers`、`request.keyword`、`request.maxRevenue`、`request.maxRevenueCr`、`request.order`、`request.order.field`、`request.order.desc`、`request.availableMonth`、`request.minSubBsrRank`、`request.minLqs`、`request.maxUnits`、`request.maxBsrCv`、`request.minAmzUnit`、`request.minRatingsCv`、`request.maxSubBsrRank`、`request.maxFba`、`request.minUnitsCr`、`request.includeBrands`、`request.maxRatingsCv`、`request.maxBsr`、`request.maxSellers`、`request.includeSellers`、`request.minRevenue`、`request.month`、`request.size`、`request.minRatings`、`request.maxBsrCr`、`request.minPrice`、`request.maxWeights`、`request.minBsrCv`、`request.maxPrice`、`request.page`、`request.nodeIdPath`、`request.nodeIdPaths`、`request.weightUnit`、`request.sellerNation`、`request.dimensionType`、`request.excludeSellers`、`request.excludeKeywords`、`request.nodeIdPathEqual`、`request.excludeBrands`、`request.minUnits`、`request.minProfit`、`request.badgeAC`、`request.filterSub`、`request.maxUnitsCr`、`request.minVariations`、`request.minRating`、`request.maxRatings`、`request.badgeBS`、`request.minWeights`、`request.maxVariations`、`request.minBsr`、`request.maxRating`、`request.fulfillment`、`request.maxAmzUnit`、`request.badgeNR`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"product_research","params":{"request":{"marketplace":"<Amazon 站点代码>"}}}`

#### 亚马逊-同行竞品查询 · `competitor_lookup`

按市场、月份、品牌、卖家、ASIN、类目、关键词筛选商品列表，返回销量、销售额、BSR、价格、评分等运营指标。单次基价：约 2 青虎积分。

线上说明：查询 Amazon 商品列表数据，支持按市场、月份、品牌、卖家、ASIN、类目、关键词等条件筛选， 并返回商品的销量、销售额、BSR、价格、评分、卖家、类目、变体等核心运营指标。 适用于以下场景： - 选品分析（找高销量 / 高增长商品） - 类目或关键词下的商品调研 - 竞品监控（品牌 / 卖家 / ASIN 对比） - 市场趋势与榜单分析

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `request` | ✅ | object | 对象，字段见下 |  |
| `request.marketplace` | ✅ | string | Amazon 站点代码（枚举值）：US, JP, UK, DE, FR, IT, ES, CA, IN, MX, BR, AU, AE |  |

其他选填：`request.keywordEqual`、`request.matchType`、`request.sellerName`、`request.returnFields`、`request.nodeIdPathEqual`、`request.variation`、`request.asins`、`request.month`、`request.size`、`request.page`、`request.keyword`、`request.nodeIdPath`、`request.brand`、`request.order`、`request.order.field`、`request.order.desc`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"competitor_lookup","params":{"request":{"marketplace":"<Amazon 站点代码>"}}}`

### 类目与市场

#### 亚马逊-类目节点查询 · `product_node`

通过关键词、类目名称、节点路径或节点 ID 查亚马逊类目，返回层级路径、名称和商品数量；也是其他亚马逊工具 nodeIdPath 的来源。单次基价：约 2 青虎积分。

线上说明：查询 Amazon 产品类目信息的工具。 支持通过类目节点路径、类目名称、关键词或节点 ID 搜索类目， 并返回类目的层级路径、名称以及该类目下的商品数量。 适用于以下场景： - 根据关键词查找对应的 Amazon 类目 - 获取类目的完整层级结构 - 选品前评估类目规模（商品数量） - 为后续商品搜索或筛选提供类目参数

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `request` | ✅ | object | 对象，字段见下 |  |
| `request.marketplace` | ✅ | string | Amazon 站点代码（枚举值）：US, JP, UK, DE, FR, IT, ES, CA, IN, MX, BR, AU, AE |  |

其他选填：`request.keyword`、`request.nodeIdPath`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"product_node","params":{"request":{"marketplace":"<Amazon 站点代码>"}}}`

#### 亚马逊-类目市场筛选 · `market_research`

从类目维度评估市场规模、竞争强度、垄断程度、利润空间与新品机会，按条件筛选可进入的类目。单次基价：约 2 青虎积分（按量）。

线上说明：Amazon 类目市场分析工具，用于从“类目维度”评估市场规模、 竞争强度、盈利空间以及新品进入可行性。 该工具回答的核心问题包括： - 这个类目整体有多大？是否有足够销量与销售额？ - 类目是否被头部商品或头部品牌高度垄断？ - 平均价格、利润率是否具备盈利空间？ - FBA / FBM / Amazon 自营结构是否健康？ - 新品在该类目中是否仍有成长机会？ 适用于以下场景： - 选品前的类目筛选与市场可行性判断 - 新品是否适合进入该类目 - 类目竞争激烈程度评估 - 对比多个类目，寻找更优的切入市场

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `request` | ✅ | object | 对象，字段见下 |  |
| `request.marketplace` | ✅ | string | Amazon 站点代码（枚举值）：US, JP, UK, DE, FR, IT, ES, CA, IN, MX, BR, AU, AE |  |

其他选填：`request.minNewAvgPrice`、`request.maxGoodsCrn`、`request.minAvgBsr`、`request.departmentKeyword`、`request.minNewAvgRatings`、`request.sellerLocation`、`request.returnFields`、`request.minNewCount`、`request.maxAmazonSelfProportion`、`request.minSellerCrn`、`request.minSellers`、`request.minAvgPrice`、`request.minAvgRating`、`request.maxAvgSellers`、`request.order`、`request.order.field`、`request.order.desc`、`request.minAvgRevenue`、`request.minNewAvgUnits`、`request.maxBrands`、`request.maxNewAvgRatings`、`request.maxNewAvgPrice`、`request.newProduct`、`request.maxAvgRevenue`、`request.minNewAvgRevenue`、`request.maxAvgProfit`、`request.maxNewAvgRevenue`、`request.minFbmProportion`、`request.maxSellerCrn`、`request.maxSellers`、`request.maxTopAvgUnits`、`request.topNum`、`request.maxEbcProportion`、`request.month`、`request.size`、`request.minEbcProportion`、`request.minNewAvgRating`、`request.maxAvgRatings`、`request.maxNewAvgUnits`、`request.minAvgRatings`、`request.page`、`request.nodeIdPath`、`request.maxFbmProportion`、`request.minBrands`、`request.maxBrandCrn`、`request.maxTopAvgRevenue`、`request.minTopAvgUnits`、`request.minWeight`、`request.minAvgSellers`、`request.minAvgProfit`、`request.minNewProportion`、`request.minGoodsCrn`、`request.maxGoodsCount`、`request.maxNewProportion`、`request.maxTopAvgBsr`、`request.minGoodsCount`、`request.minTopAvgRevenue`、`request.maxAvgPrice`、`request.maxAvgBsr`、`request.maxWeight`、`request.minAmazonSelfProportion`、`request.maxVolume`、`request.maxAvgRating`、`request.maxNewAvgRating`、`request.minBrandCrn`、`request.minVolume`、`request.minAvgUnits`、`request.maxAvgUnits`、`request.maxFbaProportion`、`request.minTopAvgBsr`、`request.maxNewCount`、`request.minFbaProportion`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"market_research","params":{"request":{"marketplace":"<Amazon 站点代码>"}}}`

#### 亚马逊-类目市场统计 · `market_research_statistics`

对已选定的类目节点做深度统计：市场规模与成熟度、头部垄断程度、新品存活与成长、价格利润销量差距。单次基价：约 2 青虎积分（按量）。

线上说明：Amazon 类目结构与机会分析工具（节点级）。 用于在“已明确类目节点”的前提下，系统分析该类目的： - 市场规模与成熟度 - 头部 Listing 的竞争强度与垄断程度 - 新品在该类目中的生存与成长能力 - 平均价格、利润率、销量是否具备商业价值 与“全类目筛选工具”不同， 本工具更适合在 【已选定类目】后，做深入可行性验证。 该工具重点回答的问题包括： - 这个具体类目现在是否已经过于成熟？ - 头部 Listing 是否形成强垄断？ - 新品是否还能在该类目中跑出来？ - 新品与头部商品在价格、销量、评价上的差距有多大？ 典型使用场景： - 选品前，对目标类目做深度市场验证 - 判断是否值得进入某一个细分节点 - 分析“做头部款”还是“做新品切入”

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `request` | ✅ | object | 对象，字段见下 |  |
| `request.marketplace` | ✅ | string | Amazon 站点代码（枚举值）：US, JP, UK, DE, FR, IT, ES, CA, IN, MX, BR, AU, AE |  |
| `request.nodeIdPath` | ✅ | string | 产品所属的类目节点 ID, 例如： 2619525011:3741271， 通常通过查询【产品类目信息】获取，或由用户直接指定类目路径 |  |

其他选填：`request.month`、`request.returnFields`、`request.newProduct`、`request.topN`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"market_research_statistics","params":{"request":{"marketplace":"<Amazon 站点代码>","nodeIdPath":"<产品所属的类目节点 ID>"}}}`

#### 亚马逊-类目需求趋势 · `market_product_demand_trend`

分析指定类目节点的页面浏览量、商品总数、退货率、搜索购买比等需求趋势指标。单次基价：约 2 青虎积分（按量）。

线上说明：分析指定Amazon类目节点的页面浏览量、商品总数、退货率、搜索购买比等商品需求趋势指标。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `request` | ✅ | object | 对象，字段见下 |  |
| `request.marketplace` | ✅ | string | Amazon站点代码 | 可选 `US` / `JP` / `UK` / `DE` / `FR` / `IT` / `ES` / `CA` / `IN` / `MX` / `BR` / `AU` / `AE` |
| `request.nodeIdPath` | ✅ | string | 产品所属的类目节点ID |  |

其他选填：`request.month`、`request.returnFields`、`request.newProduct`、`request.topN`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"market_product_demand_trend","params":{"request":{"marketplace":"US","nodeIdPath":"<产品所属的类目节点ID>"}}}`

#### 亚马逊-类目价格分布 · `market_price_distribution`

分析指定类目节点下商品的价格区间分布、销量占比、销售效率和评分表现，找可切入价格带。单次基价：约 2 青虎积分（按量）。

线上说明：分析指定Amazon类目节点下商品价格区间分布、销量占比、销售效率和评分表现，用于识别可切入价格带。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `request` | ✅ | object | 对象，字段见下 |  |
| `request.marketplace` | ✅ | string | Amazon站点代码 | 可选 `US` / `JP` / `UK` / `DE` / `FR` / `IT` / `ES` / `CA` / `IN` / `MX` / `BR` / `AU` / `AE` |
| `request.nodeIdPath` | ✅ | string | 产品所属的类目节点ID |  |

其他选填：`request.month`、`request.returnFields`、`request.newProduct`、`request.topN`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"market_price_distribution","params":{"request":{"marketplace":"US","nodeIdPath":"<产品所属的类目节点ID>"}}}`

#### 亚马逊-卖家所属地分布 · `market_seller_country_distribution`

统计指定类目节点下卖家所属国家/地区的商品数量与销量、销售额占比，判断是否中国卖家主导。单次基价：约 2 青虎积分。

线上说明：用于分析指定 Amazon 市场类目节点下的卖家所属地分布情况。 在指定样本商品范围内，按照卖家所属国家或地区进行分组， 统计各地区卖家的商品数量及其销量/销售额占比。 常用于判断市场是否由本土卖家或中国卖家占据主导地位， 或呈现多国卖家均衡竞争格局， 从而辅助评估市场竞争激烈程度、卖家集中度及潜在市场风险。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `request` | ✅ | object | 对象，字段见下 |  |
| `request.marketplace` | ✅ | string | Amazon 站点代码（枚举值）：US, JP, UK, DE, FR, IT, ES, CA, IN, MX, BR, AU, AE |  |
| `request.nodeIdPath` | ✅ | string | 产品所属的类目节点 ID, 例如： 2619525011:3741271， 通常通过查询【产品类目信息】获取，或由用户直接指定类目路径 |  |

其他选填：`request.month`、`request.returnFields`、`request.newProduct`、`request.topN`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"market_seller_country_distribution","params":{"request":{"marketplace":"<Amazon 站点代码>","nodeIdPath":"<产品所属的类目节点 ID>"}}}`

### 关键词与流量

#### 亚马逊-关键词挖掘 · `keyword_miner`

围绕种子词系统挖掘亚马逊关键词，评估搜索量、购买量、购买率、商品数、广告竞品、PPC 竞价、点击集中度、SPR。单次基价：约 2 青虎积分（按量）。

线上说明：系统性挖掘和评估Amazon关键词的搜索量、购买量、购买率、商品数、广告竞品、PPC竞价、点击集中度、SPR等指标。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `request` | ✅ | object | 对象，字段见下 |  |
| `request.keyword` | ✅ | string | 关键词 |  |
| `request.order.field` |  | string | 排序字段 | 可选 `searches` / `keywordsIsHide` / `searches_growth` / `yearly_growth_rate` / `growth_rate_trend_min` / `monopoly_click_rate` / `goods_value` |
| `request.marketplace` | ✅ | string | Amazon站点代码 | 可选 `US` / `JP` / `UK` / `DE` / `FR` / `IT` / `ES` / `CA` / `IN` / `MX` / `BR` / `AU` / `AE` |
| `request.filterRootWord` |  | integer | 过滤词根，0=包含所有 1=只包含词根 | 可选 `0` / `1` |

其他选填：`request.maxSupplyDemandRatio`、`request.minWordCount`、`request.excludeKeywords`、`request.minPurchasesRate`、`request.minPurchases`、`request.maxWordCount`、`request.minAdProducts`、`request.returnFields`、`request.maxTitleDensity`、`request.historyDate`、`request.minSearch`、`request.includeKeywords`、`request.maxAdProducts`、`request.order`、`request.order.desc`、`request.maxProducts`、`request.minTitleDensity`、`request.maxMonopolyClickRate`、`request.maxSearch`、`request.maxPurchases`、`request.keywordList`、`request.minBid`、`request.minSupplyDemandRatio`、`request.size`、`request.amazonChoice`、`request.maxBid`、`request.minPrice`、`request.maxPurchasesRate`、`request.minSPR`、`request.minMonopolyClickRate`、`request.minProducts`、`request.maxPrice`、`request.page`、`request.maxSPR`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"keyword_miner","params":{"request":{"keyword":"<关键词>","marketplace":"US"}}}`

#### 亚马逊-关键词搜索趋势 · `keyword_research_trends`

查询关键词的搜索量、购买量、购买率及同比、环比、近三个月增长率。单次基价：约 2 青虎积分（按量）。

线上说明：查询关键词搜索量、购买量、购买率及同比、环比、三个月增长率。

- **本工具失败兜底**：未配置密钥或调用失败时不要空手结束：先一句话说明数据没拿到及原因（附密钥获取方式），再把用户的需求整理成可直接查询的参数（站点代码、关键词的站点语言写法、月份），并给出判断框架——同比看是否真增长、环比看短期波动、近三月增长率看起势、购买率看转化，季节性需求要对比去年同月；**不要编造搜索量、购买率或增长率数字**，配置好密钥后一条命令即可拿到数据。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `marketplace` | ✅ | string | Amazon站点代码 | 可选 `US` / `JP` / `UK` / `DE` / `FR` / `IT` / `ES` / `CA` / `IN` / `MX` / `BR` / `AU` / `AE` |
| `keyword` | ✅ | string | 关键词 |  |

其他选填：`month`、`returnFields`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"keyword_research_trends","params":{"keyword":"<关键词>","marketplace":"US"}}`

#### 亚马逊-ASIN流量词反查 · `traffic_keyword`

反查指定 ASIN 实际获得曝光的关键词，含搜索量、自然排名、广告排名、流量占比和 PPC 竞价参考。单次基价：约 2 青虎积分。

线上说明：查询指定 ASIN 在 Amazon 指定市场下的搜索关键词表现数据， 支持近 30 天或指定历史月份， 返回 ASIN 实际获得曝光和流量的关键词列表， 包含搜索量、自然排名、广告排名、流量占比、转化表现及 PPC 竞价参考， 用于关键词挖掘、Listing 优化和广告投放分析。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `request` | ✅ | object | 对象，字段见下 |  |
| `request.marketplace` | ✅ | string | Amazon 站点代码（枚举值）：US, JP, UK, DE, FR, IT, ES, CA, IN, MX, BR, AU, AE |  |
| `request.asin` | ✅ | string | asin |  |

其他选填：`request.badges`、`request.month`、`request.size`、`request.conversionKeywordTypes`、`request.trafficKeywordTypes`、`request.page`、`request.returnFields`、`request.keyword`、`request.order`、`request.order.field`、`request.order.desc`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"traffic_keyword","params":{"request":{"asin":"<asin>","marketplace":"<Amazon 站点代码>"}}}`

#### 亚马逊-ASIN出单词反查 · `keyword_order`

反查一个或多个 ASIN 在指定周期内真正带来曝光与转化的关键词，判断转化结构在改善还是恶化。单次基价：约 2 青虎积分（按量）。

线上说明：基于 ASIN 的关键词反查工具，用于分析某个或多个 ASIN 在指定时间周期内，实际参与曝光与转化的关键词表现。 该工具从“结果倒推原因”，回答以下关键问题： - 一个 ASIN 是通过哪些关键词获得曝光和转化的？ - 哪些关键词是真正带来转化的优质词？ - 哪些关键词正在流失转化，或只是无效曝光？ - 转化结构在最近一周 / 一个月是改善还是恶化？ 适用于： - 广告投放关键词优化（扩词 / 否词 / 降价） - Listing 优化关键词取舍 - 竞品 ASIN 转化词拆解 - 判断某个 ASIN 的真实流量来源质量

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `request` | ✅ | object | 对象，字段见下 |  |
| `request.asins` | ✅ | string[] | asin list |  |
| `request.date` | ✅ | string | 回溯类型. 可选值: W/M. 当 reverseType = 'W' 时, date 必须为 yyyyMMdd 格式, 且表示当周的周六. 当 reverseType = 'M' 时, date 必须为 yyyyMM 格式. |  |
| `request.reverseType` | ✅ | string | 反查模式 可选值(仅填写字段名): - W: 周 - M: 月 |  |
| `request.marketplace` | ✅ | string | Amazon 站点代码（枚举值）：US, JP, UK, DE, FR, IT, ES, CA, IN, MX, BR, AU, AE |  |

其他选填：`request.size`、`request.page`、`request.returnFields`、`request.conversionType`、`request.variation`、`request.order`、`request.order.field`、`request.order.desc`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"keyword_order","params":{"request":{"asins":["<asin list>"],"date":"<回溯类型. 可选值: W/M. 当 revers>","marketplace":"<Amazon 站点代码>","reverseType":"<反查模式\n可选值>"}}}`

#### Google-关键词趋势 · `google_trend`

查询 Google Trends 中关键词在指定市场的搜索热度变化，判断是上升期、稳定期、衰退期还是周期性波动。单次基价：约 2 青虎积分（按量）。

线上说明：用于查询 Google Trends 中指定关键词在特定市场的搜索热度变化趋势。 该工具基于 Google 搜索行为（非 Amazon 站内）， 反映真实用户在搜索引擎层面的需求变化， 可用于验证某个关键词或产品概念是否处于： - 上升期 - 稳定期 - 衰退期 - 周期性波动 适合与 Amazon 关键词数据结合使用，用于： - 新品立项前的需求趋势验证 - 判断关键词是否为“短期热词”还是“长期需求” - 对比不同平台（Google vs Amazon）的需求变化节奏

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `request` | ✅ | object | 对象，字段见下 |  |
| `request.marketplace` | ✅ | string | Amazon 站点代码（枚举值）：US, JP, UK, DE, FR, IT, ES, CA, IN, MX, BR, AU, AE |  |

其他选填：`request.googleProp`、`request.monthly`、`request.returnFields`、`request.keyword`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"google_trend","params":{"request":{"marketplace":"<Amazon 站点代码>"}}}`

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

- 本技能负责 亚马逊 上表列出的 16 个数据工具。用户要的数据超出这些工具的返回范围时，用同系列技能补齐，**不要用名字相近的工具凑合，也不要改用浏览器抓网页**。
- 要做完整分析（选品决策、竞品拆解、蓝海挖掘、内容运营等多步编排）时，转交同系列场景技能：「亚马逊-爆款趋势挖掘师 | 青虎AI」（`qinghu-amazon-trend-hunter`）、「亚马逊-细分市场评估师 | 青虎AI」（`qinghu-amazon-market-assessor`）、「亚马逊-关键词选品专家 | 青虎AI」（`qinghu-amazon-keyword-picker`）、「亚马逊-ASIN解析专家 | 青虎AI」（`qinghu-amazon-asin-analyst`）。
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
