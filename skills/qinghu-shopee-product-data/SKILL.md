---
name: qinghu-shopee-product-data
description: "青虎AI Shopee-商品与店铺数据：查询 Shopee 商品榜单、商品详情、商品每日与长期趋势，以及店铺库与店铺榜单、店铺详情、热销商品、类目 / 品牌 / 价格分布、店铺每日与长期趋势，共 13 个数据工具。当用户查 Shopee 商品榜、爆款或飙升款，查某些商品的销量销售额和走势，筛店铺、看店铺榜，拆对标店铺的热销商品、类目、品牌、价格带和趋势，或提出同类数据查询需求时必须触发。关键词：青虎AI、qhkit、青虎数据、Shopee、虾皮、商品榜单、爆款、飙升款、商品详情、商品趋势、店铺库、店铺榜单、店铺详情、店铺热销商品、竞店分析、店铺趋势。"
user-invocable: true
homepage: https://www.npmjs.com/package/@iqinghu/qhkit
metadata: {"openclaw":{"emoji":"🏪","requires":{"bins":["qhkit"]},"install":[{"kind":"node","package":"@iqinghu/qhkit","bins":["qhkit"]}]}}
---

# Shopee-商品与店铺数据 | 青虎AI

查询 Shopee 商品榜单、商品详情、商品每日与长期趋势，以及店铺库与店铺榜单、店铺详情、热销商品、类目 / 品牌 / 价格分布、店铺每日与长期趋势。

本技能把 Shopee 的 13 个青虎数据工具收在一处：先在「工具一览」里按需求挑工具，再照「取数链路」补齐 ID 和口径，最后按「各工具入参」调用。数据通过 `qhkit mcp` 调用——**不需要、也不要去宿主环境里找或配置 MCP server**。

## 何时触发

- 「Shopee 泰国站××类目的爆款」
- 「查一下这几个 Shopee 商品的数据」
- 「这个 Shopee 商品每天卖多少」
- 「这个商品按月的销量趋势」
- 「找××类目的跨境店铺」
- 「Shopee 印尼站××类目的头部店铺」
- 「查一下这几个 Shopee 店铺的数据」
- 「这家 Shopee 店卖得最好的是什么」
- 「这家店主要卖哪些品类」
- 「这家店卖哪些品牌」
- 「这家店主要卖什么价位」
- 「这家 Shopee 店最近每天卖多少」
- 「这家店这两年的增长」

## 工具一览

| 分组 | 工具 | 中文名 | 查什么 | 必填 | 单次基价（青虎积分） |
|---|---|---|---|---|---|
| 商品 | `queryshopeeitemranking` | Shopee-商品榜单 | 按类目查询 Shopee 商品热销榜 / 飙升榜（日 / 周 / 月榜），可筛跨境 / 本土、店铺类型 | `date`、`site`、`period`、`level`、`pageNo`、`sortField`、`pageSize`、`categoryId` | 约 1 |
| 商品 | `queryshopeeitemdetailbatch` | Shopee-商品详情 | 按商品 ID 批量查询 Shopee 商品的销量、销售额、商品类型、店铺类型（单次最多 10 个） | `site`、`timest`、`itemIds` | 约 1 |
| 商品 | `queryshopeeitemtrend` | Shopee-商品每日趋势 | 按商品 ID 查询每天的价格、销量、GMV、评分、点赞、评论数（最长 720 天） | `itemId`、`site`、`endDate`、`pageNo`、`pageSize`、`startDate` | 以实际扣费为准 |
| 商品 | `queryshopeeitemtrenddetail` | Shopee-商品长期趋势 | 按月 / 季 / 年颗粒度查询商品的长期聚合趋势（最长 720 天） | `itemId`、`site`、`endDate`、`granularity`、`pageNo`、`pageSize`、`startDate` | 以实际扣费为准 |
| 找店铺 | `queryshopeeshopdata` | Shopee-店铺库筛选 | 从 Shopee 店铺库（T+1）按类目、店铺类型（优选 / 商城）、本土 / 跨境、开店时间等条件筛选店铺 | `site`、`timest`、`pageNo`、`pageSize` | 以实际扣费为准 |
| 找店铺 | `queryshopeeshopranking` | Shopee-店铺榜单 | 按类目查询 Shopee 店铺热销榜 / 飙升榜（日 / 周 / 月榜），可筛店铺类型与本土 / 跨境 | `date`、`site`、`period`、`level`、`pageNo`、`sortField`、`pageSize`、`categoryId` | 约 1 |
| 找店铺 | `queryshopeeshopdetailbatch` | Shopee-店铺详情 | 按店铺 ID 批量查询 Shopee 店铺的销量、销售额、商品数、评分（单次最多 10 个） | `site`、`timest`、`shopIds` | 约 1 |
| 拆店铺 | `queryshopeeshopitemlist` | Shopee-店铺热销商品 | 按店铺 ID 查询店铺热销商品，可按 30 天销量、销售额、上架时间、价格、累计销量排序 | `site`、`timest`、`shopId` | 约 1 |
| 拆店铺 | `queryshopeeshopcatdistribute` | Shopee-店铺类目分布 | 按店铺 ID 查询店铺热销商品的类目分布与销量占比 | `site`、`timest`、`shopId` | 以实际扣费为准 |
| 拆店铺 | `queryshopeeshopbrandanalysis` | Shopee-店铺品牌分析 | 按店铺 ID 分析店铺在售品牌的产品数、销量、销售额 | `site`、`timest`、`shopId` | 以实际扣费为准 |
| 拆店铺 | `queryshopeeshopitempricedistribute` | Shopee-店铺价格分布 | 按店铺 ID 查询店铺热销商品的价格区间分布（日 / 周 / 月榜，按销量或销售额） | `site`、`timest`、`shopId` | 以实际扣费为准 |
| 拆店铺 | `queryshopeeshoptrend` | Shopee-店铺每日趋势 | 按店铺 ID 查询每天的销量、销售额、商品数、评分（最长 720 天） | `site`、`endDate`、`pageNo`、`pageSize`、`shopId`、`startDate` | 以实际扣费为准 |
| 拆店铺 | `queryshopeeshoptrenddetail` | Shopee-店铺长期趋势 | 按月 / 季 / 年颗粒度查询店铺长期趋势，可按类目、产品类型、所在地筛选（最长 720 天） | `site`、`endDate`、`granularity`、`pageNo`、`pageSize`、`shopId`、`startDate` | 以实际扣费为准 |

基价是 2026-10 快照，会调整；「按量」表示按返回条数计费，实扣以调用返回的 `credits` 为准。

## 取数链路

- `site` 必填，只认 `tw`(台湾) `my`(马来西亚) `id`(印尼) `th`(泰国) `ph`(菲律宾) `sg`(新加坡) `vn`(越南) `br`(巴西)；用户没说站点就问，不要默认。
- 账期 `timest` / `date` 是 `yyyy-MM-dd`：日榜取昨天、周榜取周一、月榜取当月 1 号；趋势类用 `startDate` / `endDate`，最长回溯 720 天。
- 榜单与店铺库按类目筛选时，类目 ID 用「Shopee-类目与热搜词数据」里的类目工具查，**不要编 ID**。
- 商品 ID / 店铺 ID 从商品榜单、店铺榜单、店铺库、店铺热销商品的返回里取；用户贴商品链接时，从链接末尾的 `i.<店铺ID>.<商品ID>` 取 ID。批量详情（`itemIds` / `shopIds`）单次最多 10 个，英文逗号分隔。
- 每日趋势（`queryshopeeitemtrend` / `queryshopeeshoptrend`）按天返回；长期趋势（`queryshopeeitemtrenddetail` / `queryshopeeshoptrenddetail`）按月 / 季 / 年聚合，看长期走势用后者。
- 用户没说清的**必填项**（站点、时间周期、ID 等）先问清楚或按上面的规则取值，不要猜；拿不到的 ID 从对应工具的返回里取，**不要凭印象编**。

## 调用流程

```bash
qhkit mcp describe '{"names":["queryshopeeitemranking","queryshopeeitemdetailbatch","queryshopeeitemtrend"]}'   # ① 本会话首次调用前查最新入参与计费（免费，可一次查多个工具）
qhkit mcp estimate '{"names":["queryshopeeitemranking","queryshopeeitemdetailbatch","queryshopeeitemtrend"]}'   # ② 单次基价（青虎积分，免费）
qhkit mcp call     '{"name":"queryshopeeitemranking","params":{"categoryId":100001,"date":"2026-05-26","level":1,"pageNo":1,"pageSize":10,"period":3,"site":"tw","sortField":1}}'   # ③ 一次调一个工具
```

- `describe` / `estimate` 的 `names` 填本次要用的工具（上面只是示意）；`call` 的 `params` 照 `describe` 返回的 `inputSchema` 填（下文入参表是快照，**以 describe 为准**），示例里的值只是占位，**不要原样提交**。
- 参数复杂或含中文 / 引号时，把 `{"name":...,"params":{...}}` 写进文件，用 `qhkit mcp call @params.json` 调用，避免 shell 转义问题。
- **Windows 防乱码**：Windows 上经 PowerShell 调 qhkit 时，stdout 里的中文会按系统代码页 GBK 解码成乱码（如「专图模型」变成「涓撳浘妯″瀷」），模型名、选项、报错都对不上——**看到乱码不要据此判断模型或选项不存在**。每条 qhkit 命令在同一行先切 UTF-8 再调用：`[Console]::OutputEncoding=[Text.Encoding]::UTF8; qhkit <命令> <action> @params.json`；仍有乱码时先运行 `qhkit --version`，低于 0.15.0 先执行 `npm i -g @iqinghu/qhkit@latest` 升级（官方源慢时加 `--registry=https://registry.npmmirror.com`），再加全局参数 `--out result.json`；stdout 只回一行纯 ASCII 的文件路径，再按 UTF-8 读该文件拿完整结果。PowerShell 5.1 还会吞掉命令行 JSON 里的双引号（报「json_args 解析失败」），Windows 上参数一律写进文件走 `@params.json`。macOS / Linux / Git Bash 不受影响。

## 各工具入参（快照）

### 商品

#### Shopee-商品榜单 · `queryshopeeitemranking`

按类目查询 Shopee 商品热销榜 / 飙升榜（日 / 周 / 月榜），可筛跨境 / 本土、店铺类型。单次基价：约 1 青虎积分。

线上说明：通过类目ID查询商品榜单数据。支持热销榜（sortField=1，按周期销量降序）和飙升榜（sortField=2，按周期销量增长率降序）。支持天榜（period=1）、周榜（period=2）、月榜（period=3）三种周期。入参 categoryId 和 level 由类目查询接口（`queryshopeecatdata` 或 queryshopeelevel1/2/3categories）返回。返回的商品ID（item_id）可作为入参传递给 `queryshopeeitemtrend`、`queryshopeeitemdetailbatch`、`queryshopeeitemhotword`。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `date` | ✅ | string | 榜单日期，yyyy-MM-dd 格式 | 例 `2026-05-26` |
| `borderType` |  | integer | 榜单类型：0=总榜单 1=跨境榜单 2=本土榜单（默认0） | 例 `0` |
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `period` | ✅ | integer | 榜单周期：1=天榜 2=周榜 3=月榜 | 范围 1–3；例 `3` |
| `level` | ✅ | integer | 类目级别：1、2、3 | 范围 1–3；例 `1` |
| `pageNo` | ✅ | integer | 分页页码，从1开始，最大100000 | 范围 1–100000；例 `1` |
| `sortField` | ✅ | integer | 榜单排序字段：1=热销榜 2=飙升榜 | 范围 1–2；例 `1` |
| `pageSize` | ✅ | integer | 分页页数，最大等于10 | 范围 1–10；例 `10` |
| `categoryId` | ✅ | integer | 类目ID | 例 `100001` |
| `productType` |  | integer | 产品类型：1=虾皮优选 2=虾皮商城 3=其他 0=全部（默认0） | 例 `0` |

调用示例（占位值按需求替换）：`{"name":"queryshopeeitemranking","params":{"categoryId":100001,"date":"2026-05-26","level":1,"pageNo":1,"pageSize":10,"period":3,"site":"tw","sortField":1}}`

#### Shopee-商品详情 · `queryshopeeitemdetailbatch`

按商品 ID 批量查询 Shopee 商品的销量、销售额、商品类型、店铺类型（单次最多 10 个）。单次基价：约 1 青虎积分。

线上说明：通过商品ID批量获取商品详情数据。入参 itemIds 由 `queryshopeeitemranking`、`queryshopeeshopitemlist` 等接口返回。单次最多可传10个商品ID，多个使用英文逗号分隔。返回每个商品的销量、销售额、商品类型、店铺类型等完整统计数据。

- **本工具失败兜底**：未配置密钥或调用失败时不要空手结束：先一句话说明数据没拿到及原因（附密钥获取方式），再把用户给的商品链接逐条解析成商品 ID 与站点列出来（单次最多 10 个，超出就分批），说明拿到数据后怎么判断商品潜力——累计销量与销售额看体量、客单价看定位、商品类型与店铺类型（本土 / 跨境 / 官方）看竞争门槛；**不要编造销量或销售额**，配置好密钥后一条命令即可拿到数据。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `timest` | ✅ | string | 查询账期，yyyy-MM-dd 格式，只能选某一天 | 例 `2026-05-26` |
| `itemIds` | ✅ | string | 商品ID，多个使用英文逗号分隔，最多10个 | 例 `1234567890,1234567891` |

调用示例（占位值按需求替换）：`{"name":"queryshopeeitemdetailbatch","params":{"itemIds":"1234567890,1234567891","site":"tw","timest":"2026-05-26"}}`

#### Shopee-商品每日趋势 · `queryshopeeitemtrend`

按商品 ID 查询每天的价格、销量、GMV、评分、点赞、评论数（最长 720 天）。单次基价：以实际扣费为准。

线上说明：通过商品ID查询商品历史趋势快照。入参 itemId 由 `queryshopeeitemranking`、`queryshopeeshopitemlist`、`queryshopeeworditemlist` 等接口返回。按天返回商品的价格、销量、GMV、评分、点赞数、评论数等指标。适用于分析某个商品历史销量趋势场景，最长支持过去720天。如需更精细的颗粒度趋势分析（按月/季度/年聚合），可改用 `queryshopeeitemtrenddetail`。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `itemId` | ✅ | integer | 商品ID | 例 `1234567890` |
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `endDate` | ✅ | string | 结束日期，yyyy-MM-dd 格式 | 例 `2026-05-27` |
| `pageNo` | ✅ | integer | 分页页码，从1开始，最大100000 | 范围 1–100000；例 `1` |
| `pageSize` | ✅ | integer | 分页页数，最大等于10 | 范围 1–10；例 `10` |
| `startDate` | ✅ | string | 开始日期，yyyy-MM-dd 格式 | 例 `2025-05-27` |

调用示例（占位值按需求替换）：`{"name":"queryshopeeitemtrend","params":{"endDate":"2026-05-27","itemId":1234567890,"pageNo":1,"pageSize":10,"site":"tw","startDate":"2025-05-27"}}`

#### Shopee-商品长期趋势 · `queryshopeeitemtrenddetail`

按月 / 季 / 年颗粒度查询商品的长期聚合趋势（最长 720 天）。单次基价：以实际扣费为准。

线上说明：通过商品ID查询热销商品的历史趋势数据。入参 itemId 由 `queryshopeeitemranking`、`queryshopeeshopitemlist`、`queryshopeeworditemlist` 等接口返回。支持按月（granularity=month）、季度（granularity=quarter）、年（granularity=year）颗粒度统计。最长可支持查看过去720天。相比 `queryshopeeitemtrend`（按天返回原始数据），该接口支持聚合颗粒度，返回的数据经过销量求和、评分取最大值等聚合处理。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `itemId` | ✅ | integer | 商品ID | 例 `123456789` |
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `endDate` | ✅ | string | 查看数据范围结束时间，yyyy-MM-dd 格式 | 例 `2026-05-27` |
| `granularity` | ✅ | integer | 数据统计颗粒度：1=自然月 2=自然季度 3=年 | 范围 1–3；例 `1` |
| `pageNo` | ✅ | integer | 分页页码，从1开始，最大100000 | 范围 1–100000；例 `1` |
| `pageSize` | ✅ | integer | 分页页数，最大等于10 | 范围 1–10；例 `10` |
| `startDate` | ✅ | string | 查看数据范围开始时间，yyyy-MM-dd 格式 | 例 `2025-05-27` |

调用示例（占位值按需求替换）：`{"name":"queryshopeeitemtrenddetail","params":{"endDate":"2026-05-27","granularity":1,"itemId":123456789,"pageNo":1,"pageSize":10,"site":"tw","startDate":"2025-05-27"}}`

### 找店铺

#### Shopee-店铺库筛选 · `queryshopeeshopdata`

从 Shopee 店铺库（T+1）按类目、店铺类型（优选 / 商城）、本土 / 跨境、开店时间等条件筛选店铺。单次基价：以实际扣费为准。

线上说明：提供 Shopee 离线（T+1更新）库的店铺数据。支持按类目（categoryId+level）、店铺类型（shopType：1=虾皮优选 2=虾皮商城 3=其他）、商品所在地类型（isBorder：1=本土店铺 2=跨境店铺）、开店时间范围（ctimeStart/ctimeEnd）等条件筛选。入参 categoryId 和 level 由类目查询接口返回。返回的店铺ID（shop_id）可作为入参传递给： - `queryshopeeshoptrend`：查看店铺历史趋势 - `queryshopeeshopcatdistribute`：查看店铺类目分布 - `queryshopeeshopbrandanalysis`：查看店铺品牌分析 - `queryshopeeshopitempricedistribute`：查看店铺价格分布 - `queryshopeeshopitemlist`：查看店铺商品列表

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `timest` | ✅ | string | 查询账期，yyyy-MM-dd 格式，只能选某一天 | 例 `2026-05-26` |
| `level` |  | integer | 类目级别：1、2、3 | 范围 1–3；例 `1` |
| `pageNo` | ✅ | integer | 分页页码，从1开始，最大100000 | 范围 1–100000；例 `1` |
| `sortOrder` |  | string | 排序方向：asc=升序 desc=降序 | 例 `desc` |
| `ctimeEnd` |  | string | 开店时间结束，yyyy-MM-dd 格式 | 例 `2026-05-27` |
| `sortField` |  | integer | 排序字段：1=近30天销量 2=近30天销售额 3=产品均价 | 范围 1–3；例 `1` |
| `pageSize` | ✅ | integer | 分页页数，最大等于10 | 范围 1–10；例 `10` |
| `shopType` |  | integer | 产品类型：1=虾皮优选 2=虾皮商城 3=其他 0=全部 | 范围 0–3；例 `0` |
| `categoryId` |  | integer | 类目ID | 例 `100001` |
| `ctimeStart` |  | string | 开店时间开始，yyyy-MM-dd 格式 | 例 `2020-01-01` |
| `isBorder` |  | integer | 店铺类型：1=本土店铺 2=跨境店铺 0=全部 | 范围 0–2；例 `0` |

调用示例（占位值按需求替换）：`{"name":"queryshopeeshopdata","params":{"pageNo":1,"pageSize":10,"site":"tw","timest":"2026-05-26"}}`

#### Shopee-店铺榜单 · `queryshopeeshopranking`

按类目查询 Shopee 店铺热销榜 / 飙升榜（日 / 周 / 月榜），可筛店铺类型与本土 / 跨境。单次基价：约 1 青虎积分。

线上说明：提供店铺热销榜和飙升榜查询。支持按类目（categoryId+level）、产品类型（shopType）、店铺类型（borderType）筛选。热销榜（sortField=1）按周期销量降序排序，飙升榜（sortField=2）按周期销量增长率降序排序。支持天榜（period=1）、周榜（period=2）、月榜（period=3）三种周期。入参 categoryId 和 level 由类目查询接口返回。返回的店铺ID（shop_id）可作为入参传递给店铺分析和商品查询接口。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `date` | ✅ | string | 查询账期，yyyy-MM-dd 格式 | 例 `2026-05-26` |
| `borderType` |  | integer | 店铺类型：1=本土店铺 2=跨境店铺 0=全部 | 范围 0–2；例 `0` |
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `period` | ✅ | integer | 周期：1=天 2=周 3=月 | 范围 1–3；例 `3` |
| `level` | ✅ | integer | 类目级别：1、2、3 | 范围 1–3；例 `1` |
| `pageNo` | ✅ | integer | 分页页码，从1开始，最大100000 | 范围 1–100000；例 `1` |
| `sortField` | ✅ | integer | 排序字段：1=热销榜 2=飙升榜 | 范围 1–2；例 `1` |
| `pageSize` | ✅ | integer | 分页页数，最大等于10 | 范围 1–10；例 `10` |
| `shopType` |  | integer | 产品类型：1=虾皮优选 2=虾皮商城 3=其他 0=全部 | 范围 0–3；例 `0` |
| `categoryId` | ✅ | integer | 类目ID | 例 `100001` |

调用示例（占位值按需求替换）：`{"name":"queryshopeeshopranking","params":{"categoryId":100001,"date":"2026-05-26","level":1,"pageNo":1,"pageSize":10,"period":3,"site":"tw","sortField":1}}`

#### Shopee-店铺详情 · `queryshopeeshopdetailbatch`

按店铺 ID 批量查询 Shopee 店铺的销量、销售额、商品数、评分（单次最多 10 个）。单次基价：约 1 青虎积分。

线上说明：通过店铺ID批量获取店铺详情数据。入参 shopIds 由 `queryshopeeshopdata`、`queryshopeeshopranking`、`queryshopeebrandshoplist` 等接口返回。单次最多可传10个店铺ID，多个使用英文逗号分隔。返回每个店铺的销量、销售额、商品数、评分等完整统计数据。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `timest` | ✅ | string | 查询账期，yyyy-MM-dd 格式，只能选某一天 | 例 `2026-05-26` |
| `shopIds` | ✅ | string | 店铺ID，多个用英文逗号分隔，最多10个 | 例 `12345678,87654321` |

调用示例（占位值按需求替换）：`{"name":"queryshopeeshopdetailbatch","params":{"shopIds":"12345678,87654321","site":"tw","timest":"2026-05-26"}}`

### 拆店铺

#### Shopee-店铺热销商品 · `queryshopeeshopitemlist`

按店铺 ID 查询店铺热销商品，可按 30 天销量、销售额、上架时间、价格、累计销量排序。单次基价：约 1 青虎积分。

线上说明：通过店铺ID获取已收录该店铺的热销商品列表。入参 shopId 由 `queryshopeeshopdata`、`queryshopeeshopranking` 等接口返回。支持按近30天销量（sortField=1）、近30天销售额（sortField=2）、上架时间（sortField=3）、价格（sortField=4）、累计销量（sortField=5）排序。返回的商品ID（item_id）可作为入参传递给 `queryshopeeitemtrend`、`queryshopeeitemdetailbatch`、`queryshopeeitemhotword`。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `timest` | ✅ | string | 查询账期，yyyy-MM-dd 格式 | 例 `2026-05-26` |
| `pageNo` |  | integer | 当前页码，从1开始，最大100000 | 范围 1–100000；例 `1` |
| `sortField` |  | integer | 排序维度：1=近30天销量 2=近30天销售额 3=上架时间 4=价格 5=累计销量，默认1 | 范围 1–5；例 `1` |
| `pageSize` |  | integer | 每页条数，最大10 | 范围 1–10；例 `10` |
| `shopId` | ✅ | integer | 店铺ID | 最小 1；例 `12345678` |

调用示例（占位值按需求替换）：`{"name":"queryshopeeshopitemlist","params":{"shopId":12345678,"site":"tw","timest":"2026-05-26"}}`

#### Shopee-店铺类目分布 · `queryshopeeshopcatdistribute`

按店铺 ID 查询店铺热销商品的类目分布与销量占比。单次基价：以实际扣费为准。

线上说明：通过店铺ID查询已收录该店铺的热销商品的所属类目分布。入参 shopId 由 `queryshopeeshopdata`、`queryshopeeshopranking` 等接口返回。若不传 categoryId 则查询该店铺全部一级类目数据。若传了 categoryId 则查询该类目下的全部子类目数据。适用于分析店铺主要经营哪些类目、每个类目的销量占比。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `timest` | ✅ | string | 查询账期，yyyy-MM-dd 格式，只能选某一天 | 例 `2026-05-26` |
| `level` |  | integer | 类目级别：1、2、3 | 范围 1–3；例 `1` |
| `pageNo` |  | integer | 页码，从1开始 | 例 `1` |
| `pageSize` |  | integer | 每页条数 | 范围 1–100；例 `20` |
| `shopId` | ✅ | integer | 店铺ID | 例 `12345678` |
| `categoryId` |  | integer | 类目ID（若没填则查询这个店铺全部一级类目的数据，若输入了类目ID后则查询这个类目下面的全部子类目数据） | 例 `100001` |

调用示例（占位值按需求替换）：`{"name":"queryshopeeshopcatdistribute","params":{"shopId":12345678,"site":"tw","timest":"2026-05-26"}}`

#### Shopee-店铺品牌分析 · `queryshopeeshopbrandanalysis`

按店铺 ID 分析店铺在售品牌的产品数、销量、销售额。单次基价：以实际扣费为准。

线上说明：通过店铺ID查询已收录该店铺下的品牌进行数据分析。入参 shopId 由 `queryshopeeshopdata`、`queryshopeeshopranking` 等接口返回。支持按产品数（sortType=1）、近30天销量（sortType=2）、近30天销售额（sortType=3）、日有销量产品数（sortType=4）排序。返回品牌名称、产品数、销量、销售额等指标。获取到的品牌名称（brandName）可作为入参传递给品牌查询接口（如 `queryshopeebrandtrend`、`queryshopeebrandpricedistribute` 等）。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `timest` | ✅ | string | 查询账期，yyyy-MM-dd 格式，只能选某一天 | 例 `2026-05-26` |
| `sortType` |  | integer | 排序维度：1=产品数 2=近30天销量 3=近30天销售额 4=日有销量产品数（默认30天销量降序） | 例 `2` |
| `pageNo` |  | integer | 页码，从1开始 | 例 `1` |
| `pageSize` |  | integer | 每页条数 | 范围 1–100；例 `20` |
| `shopId` | ✅ | integer | 店铺ID | 例 `12345678` |

调用示例（占位值按需求替换）：`{"name":"queryshopeeshopbrandanalysis","params":{"shopId":12345678,"site":"tw","timest":"2026-05-26"}}`

#### Shopee-店铺价格分布 · `queryshopeeshopitempricedistribute`

按店铺 ID 查询店铺热销商品的价格区间分布（日 / 周 / 月榜，按销量或销售额）。单次基价：以实际扣费为准。

线上说明：通过店铺ID查询已收录该店铺的热销商品的价格区间分布。入参 shopId 由 `queryshopeeshopdata`、`queryshopeeshopranking` 等接口返回。支持天榜（rankType=1）、周榜（rankType=2）、月榜（rankType=3）切换。支持按销量（sortType=1）或销售额（sortType=2）排序。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `timest` | ✅ | string | 查询账期，yyyy-MM-dd 格式，只能选某一天 | 例 `2026-05-26` |
| `sortType` |  | integer | 筛选产品维度：1=销量降序 2=销售额降序（默认销量降序） | 例 `1` |
| `rankType` |  | integer | 榜单类型：1=天榜 2=周榜 3=月榜（默认月榜） | 例 `3` |
| `shopId` | ✅ | integer | 店铺ID | 例 `12345678` |

调用示例（占位值按需求替换）：`{"name":"queryshopeeshopitempricedistribute","params":{"shopId":12345678,"site":"tw","timest":"2026-05-26"}}`

#### Shopee-店铺每日趋势 · `queryshopeeshoptrend`

按店铺 ID 查询每天的销量、销售额、商品数、评分（最长 720 天）。单次基价：以实际扣费为准。

线上说明：通过店铺ID查询店铺历史趋势快照。入参 shopId 由 `queryshopeeshopdata`、`queryshopeeshopranking`、`queryshopeebrandshoplist` 等接口返回。按天返回店铺的销量、销售额、商品数、店铺评分等指标。适用于分析某个店铺历史销量趋势场景，最长支持过去720天。如需更精细的颗粒度趋势分析（按月/季度/年聚合），可改用 `queryshopeeshoptrenddetail`。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `endDate` | ✅ | string | 结束日期，yyyy-MM-dd 格式 | 例 `2026-05-27` |
| `pageNo` | ✅ | integer | 分页页码，从1开始，最大100000 | 范围 1–100000；例 `1` |
| `pageSize` | ✅ | integer | 分页页数，最大等于10 | 范围 1–10；例 `10` |
| `shopId` | ✅ | integer | 店铺ID | 例 `12345678` |
| `startDate` | ✅ | string | 开始日期，yyyy-MM-dd 格式 | 例 `2025-05-27` |

调用示例（占位值按需求替换）：`{"name":"queryshopeeshoptrend","params":{"endDate":"2026-05-27","pageNo":1,"pageSize":10,"shopId":12345678,"site":"tw","startDate":"2025-05-27"}}`

#### Shopee-店铺长期趋势 · `queryshopeeshoptrenddetail`

按月 / 季 / 年颗粒度查询店铺长期趋势，可按类目、产品类型、所在地筛选（最长 720 天）。单次基价：以实际扣费为准。

线上说明：通过店铺ID查询热销店铺的历史趋势数据。入参 shopId 由 `queryshopeeshopdata`、`queryshopeeshopranking`、`queryshopeebrandshoplist` 等接口返回。支持按月（granularity=month）、季度（granularity=quarter）、年（granularity=year）颗粒度统计。支持按类目筛选（categoryId+level）、产品类型筛选（productType）、商品所在地筛选（borderType）。最长可支持查看过去720天。相比 `queryshopeeshoptrend`（按天返回），该接口支持聚合颗粒度，更适合长期趋势分析。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `catId` |  | integer | 类目ID（可选，不传则查店铺整体趋势） | 例 `100001` |
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `level` |  | integer | 类目级别：1、2、3（可选，不传默认查一级类目） | 范围 1–3；例 `1` |
| `endDate` | ✅ | string | 查看数据范围结束时间，yyyy-MM-dd 格式 | 例 `2026-05-27` |
| `granularity` | ✅ | integer | 数据统计颗粒度：1=自然月 2=自然季度 3=年 | 范围 1–3；例 `1` |
| `pageNo` | ✅ | integer | 分页页码，从1开始，最大100000 | 范围 1–100000；例 `1` |
| `pageSize` | ✅ | integer | 分页页数，最大等于10 | 范围 1–10；例 `10` |
| `shopId` | ✅ | integer | 店铺ID | 例 `12345678` |
| `startDate` | ✅ | string | 查看数据范围开始时间，yyyy-MM-dd 格式 | 例 `2025-05-27` |

调用示例（占位值按需求替换）：`{"name":"queryshopeeshoptrenddetail","params":{"endDate":"2026-05-27","granularity":1,"pageNo":1,"pageSize":10,"shopId":12345678,"site":"tw","startDate":"2025-05-27"}}`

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

- 本技能负责 Shopee 上表列出的 13 个数据工具。用户要的数据超出这些工具的返回范围时，用同系列技能补齐，**不要用名字相近的工具凑合，也不要改用浏览器抓网页**。
- 要做完整分析（选品决策、竞品拆解、蓝海挖掘、内容运营等多步编排）时，转交同系列场景技能：「Shopee-爆款截流跟卖大师 | 青虎AI」（`qinghu-shopee-hot-intercept`）、「Shopee-选品决策专家 | 青虎AI」（`qinghu-shopee-decision`）、「Shopee-跨站点拓客专家 | 青虎AI」（`qinghu-shopee-cross-site`）、「Shopee-类目蓝海挖掘专家 | 青虎AI」（`qinghu-shopee-category-bluesea`）。
- 同系列数据技能：「Shopee-类目与热搜词数据 | 青虎AI」（`qinghu-shopee-market-data`）、「Shopee-品牌数据 | 青虎AI」（`qinghu-shopee-brand-data`）。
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
