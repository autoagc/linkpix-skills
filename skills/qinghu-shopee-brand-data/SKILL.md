---
name: qinghu-shopee-brand-data
description: "青虎AI Shopee-品牌数据：查询 Shopee 品牌库与品牌榜单、品牌详情、品牌站点 / 类目 / 价格分布、品牌每日与长期趋势、品牌热销商品与店铺，共 10 个数据工具。当用户查 Shopee 有哪些品牌、品牌榜，看某几个品牌的销量销售额、在各站点 / 类目 / 价格带的分布、品牌趋势，看品牌下的热销商品或卖这个品牌的店铺，或提出同类数据查询需求时必须触发。关键词：青虎AI、qhkit、青虎数据、Shopee、虾皮、品牌、品牌库、品牌榜单、品牌详情、品牌对比、站点分布、类目分布、价格分布、品牌趋势、品牌商品、品牌店铺。"
user-invocable: true
homepage: https://www.npmjs.com/package/@iqinghu/qhkit
metadata: {"openclaw":{"emoji":"🏷️","requires":{"bins":["qhkit"]},"install":[{"kind":"node","package":"@iqinghu/qhkit","bins":["qhkit"]}]}}
---

# Shopee-品牌数据 | 青虎AI

查询 Shopee 品牌库与品牌榜单、品牌详情、品牌站点 / 类目 / 价格分布、品牌每日与长期趋势、品牌热销商品与店铺。

本技能把 Shopee 的 10 个青虎数据工具收在一处：先在「工具一览」里按需求挑工具，再照「取数链路」补齐 ID 和口径，最后按「各工具入参」调用。数据通过 `qhkit mcp` 调用——**不需要、也不要去宿主环境里找或配置 MCP server**。

## 何时触发

- 「Shopee 上××类目有哪些品牌」
- 「Shopee 越南站美妆品牌月榜」
- 「这几个品牌在 Shopee 卖得怎么样」
- 「这个品牌在 Shopee 哪个国家卖得最好」
- 「这个品牌主要做哪些品类」
- 「这个品牌在 Shopee 主要卖什么价位」
- 「这个品牌最近每天卖多少」
- 「这个品牌这两年在 Shopee 的增长」
- 「这个品牌在 Shopee 卖得最好的是哪几款」
- 「哪些店铺在卖这个品牌」

## 工具一览

| 分组 | 工具 | 中文名 | 查什么 | 必填 | 单次基价（青虎积分） |
|---|---|---|---|---|---|
| 找品牌 | `queryshopeebranddata` | Shopee-品牌库筛选 | 从 Shopee 品牌库（T+1）按类目、品牌名模糊搜索，并按商品数、销量、销售额、店铺数排序 | `site`、`timest` | 约 1 |
| 找品牌 | `queryshopeebrandranking` | Shopee-品牌榜单 | 按类目查询 Shopee 品牌热销榜 / 飙升榜（日 / 周 / 月榜） | `date`、`site`、`period`、`level`、`categoryId` | 约 1 |
| 品牌画像 | `queryshopeebranddetailbatch` | Shopee-品牌详情 | 按品牌名批量查询 Shopee 品牌的产品数、销量、销售额、店铺数（单次最多 10 个） | `site`、`brandNames`、`timest` | 约 1 |
| 品牌画像 | `queryshopeebrandsitedistribute` | Shopee-品牌站点分布 | 查询品牌在 Shopee 各站点的近 30 天销量、销售额及占比（无需指定站点） | `brandName`、`timest` | 约 1 |
| 品牌画像 | `queryshopeebrandcategorydistribute` | Shopee-品牌类目分布 | 按品牌名查询该品牌热销商品在各子类目的分布（近 30 天销量降序） | `site`、`brandName`、`timest`、`level`、`categoryId` | 约 1 |
| 品牌画像 | `queryshopeebrandpricedistribute` | Shopee-品牌价格分布 | 按品牌名查询该品牌商品在各价格区间的商品数、店铺数、近 30 天销量及占比 | `site`、`brandName`、`timest` | 约 1 |
| 品牌趋势与货盘 | `queryshopeebrandtrend` | Shopee-品牌每日趋势 | 按品牌名查询品牌每天的产品数、销量、销售额、店铺数（最长 720 天） | `site`、`brandName`、`endDate`、`startDate` | 以实际扣费为准 |
| 品牌趋势与货盘 | `queryshopeebrandtrenddetail` | Shopee-品牌长期趋势 | 按月 / 季 / 年颗粒度查询品牌的长期趋势，支持多站点同时对比（最长 720 天） | `brandName`、`endDate`、`granularity`、`pageNo`、`pageSize`、`sites`、`startDate` | 约 1 |
| 品牌趋势与货盘 | `queryshopeebranditemlist` | Shopee-品牌热销商品 | 按品牌名查询该品牌下的热销商品列表（日 / 周 / 月榜） | `site`、`brandName`、`period`、`timest` | 约 1 |
| 品牌趋势与货盘 | `queryshopeebrandshoplist` | Shopee-品牌店铺列表 | 按品牌名查询售卖该品牌的热销店铺列表 | `site`、`brandName`、`period`、`timest` | 约 1 |

基价是 2026-10 快照，会调整；「按量」表示按返回条数计费，实扣以调用返回的 `credits` 为准。

## 取数链路

- `site` 必填，只认 `tw`(台湾) `my`(马来西亚) `id`(印尼) `th`(泰国) `ph`(菲律宾) `sg`(新加坡) `vn`(越南) `br`(巴西)；用户没说站点就问，不要默认。例外：品牌站点分布 `queryshopeebrandsitedistribute` 不需要 `site`。
- 账期 `timest` / `date` 是 `yyyy-MM-dd`：日榜取昨天、周榜取周一、月榜取当月 1 号；趋势类用 `startDate` / `endDate`，最长回溯 720 天。
- 品牌名用精准名称：从品牌库 `queryshopeebranddata`、品牌榜单 `queryshopeebrandranking` 或店铺品牌分析 `queryshopeeshopbrandanalysis`（在「Shopee-商品与店铺数据」里）的返回里取；批量查询时英文逗号分隔，最多 10 个。
- 按类目筛品牌时，类目 ID 用「Shopee-类目与热搜词数据」里的类目工具查，**不要编 ID**。
- 品牌趋势按天看用 `queryshopeebrandtrend`，按月 / 季 / 年看或多站点对比用 `queryshopeebrandtrenddetail`。
- 用户没说清的**必填项**（站点、时间周期、ID 等）先问清楚或按上面的规则取值，不要猜；拿不到的 ID 从对应工具的返回里取，**不要凭印象编**。

## 调用流程

```bash
qhkit mcp describe '{"names":["queryshopeebranddata","queryshopeebrandranking","queryshopeebranddetailbatch"]}'   # ① 本会话首次调用前查最新入参与计费（免费，可一次查多个工具）
qhkit mcp estimate '{"names":["queryshopeebranddata","queryshopeebrandranking","queryshopeebranddetailbatch"]}'   # ② 单次基价（青虎积分，免费）
qhkit mcp call     '{"name":"queryshopeebranddata","params":{"site":"tw","timest":"2026-05-26"}}'   # ③ 一次调一个工具
```

- `describe` / `estimate` 的 `names` 填本次要用的工具（上面只是示意）；`call` 的 `params` 照 `describe` 返回的 `inputSchema` 填（下文入参表是快照，**以 describe 为准**），示例里的值只是占位，**不要原样提交**。
- 参数复杂或含中文 / 引号时，把 `{"name":...,"params":{...}}` 写进文件，用 `qhkit mcp call @params.json` 调用，避免 shell 转义问题。
- **Windows 防乱码**：Windows 上经 PowerShell 调 qhkit 时，stdout 里的中文会按系统代码页 GBK 解码成乱码（如「专图模型」变成「涓撳浘妯″瀷」），模型名、选项、报错都对不上——**看到乱码不要据此判断模型或选项不存在**。每条 qhkit 命令在同一行先切 UTF-8 再调用：`[Console]::OutputEncoding=[Text.Encoding]::UTF8; qhkit <命令> <action> @params.json`；仍有乱码时先运行 `qhkit --version`，低于 0.15.0 先执行 `npm i -g @iqinghu/qhkit@latest` 升级（官方源慢时加 `--registry=https://registry.npmmirror.com`），再加全局参数 `--out result.json`；stdout 只回一行纯 ASCII 的文件路径，再按 UTF-8 读该文件拿完整结果。PowerShell 5.1 还会吞掉命令行 JSON 里的双引号（报「json_args 解析失败」），Windows 上参数一律写进文件走 `@params.json`。macOS / Linux / Git Bash 不受影响。

## 各工具入参（快照）

### 找品牌

#### Shopee-品牌库筛选 · `queryshopeebranddata`

从 Shopee 品牌库（T+1）按类目、品牌名模糊搜索，并按商品数、销量、销售额、店铺数排序。单次基价：约 1 青虎积分。

线上说明：提供 Shopee 离线（T+1更新）库的品牌数据。支持按类目（categoryId+level）、品牌名称模糊搜索（brandName）筛选。支持按相关产品数（sortType=1）、近30天销量（sortType=2）、近30天销售额（sortType=3）、相关店铺数（sortType=4）排序。入参 categoryId 和 level 由类目查询接口返回。返回的品牌名称（brandName）可作为入参传递给： - `queryshopeebrandtrend`：查看品牌历史趋势 - `queryshopeebranddetailbatch`：批量获取品牌详情 - `queryshopeebrandshoplist`：查看品牌下的店铺列表 - `queryshopeebrandpricedistribute`：查看品牌价格分布 - `queryshopeebrandsitedistribute`：查看品牌站点分布

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `brandName` |  | string | 品牌名称，支持模糊查询 | 例 `Nike` |
| `timest` | ✅ | string | 查询账期，yyyy-MM-dd 格式，只能选某一天 | 例 `2026-05-26` |
| `level` |  | integer | 类目级别：1=一级类目, 2=二级类目, 3=三级类目 | 范围 1–3；例 `1` |
| `sortType` |  | integer | 列表排序：1=相关产品数, 2=近30天销量, 3=近30天销售额, 4=相关店铺数 | 范围 1–4；例 `2` |
| `pageNo` |  | integer | 当前页码，从1开始，最大100000 | 范围 1–100000；例 `1` |
| `pageSize` |  | integer | 每页条数，最大10 | 范围 1–10；例 `10` |
| `categoryId` |  | integer | 类目ID | 例 `2932` |

调用示例（占位值按需求替换）：`{"name":"queryshopeebranddata","params":{"site":"tw","timest":"2026-05-26"}}`

#### Shopee-品牌榜单 · `queryshopeebrandranking`

按类目查询 Shopee 品牌热销榜 / 飙升榜（日 / 周 / 月榜）。单次基价：约 1 青虎积分。

线上说明：通过类目ID查询品牌榜单数据。支持热销榜（sortField=1，按周期销量降序）和飙升榜（sortField=2，按周期销量增长率降序）。支持天榜（period=1）、周榜（period=2）、月榜（period=3）三种周期。入参 categoryId 和 level 由类目查询接口返回。返回的品牌名称（brandName）可作为入参传递给品牌详情、趋势、分布等接口。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `date` | ✅ | string | 榜单日期，yyyy-MM-dd 格式 | 例 `2026-05-26` |
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `period` | ✅ | integer | 榜单周期：1=天榜, 2=周榜, 3=月榜 | 范围 1–3；例 `3` |
| `level` | ✅ | integer | 类目级别：1=一级类目, 2=二级类目, 3=三级类目 | 范围 1–3；例 `1` |
| `pageNo` |  | integer | 当前页码，从1开始，最大100000 | 范围 1–100000；例 `1` |
| `sortField` |  | integer | 榜单排序字段：1=热销榜, 2=飙升榜 | 范围 1–2；例 `1` |
| `pageSize` |  | integer | 每页条数，最大10 | 范围 1–10；例 `10` |
| `categoryId` | ✅ | integer | 类目ID | 例 `2932` |

调用示例（占位值按需求替换）：`{"name":"queryshopeebrandranking","params":{"categoryId":2932,"date":"2026-05-26","level":1,"period":3,"site":"tw"}}`

### 品牌画像

#### Shopee-品牌详情 · `queryshopeebranddetailbatch`

按品牌名批量查询 Shopee 品牌的产品数、销量、销售额、店铺数（单次最多 10 个）。单次基价：约 1 青虎积分。

线上说明：通过品牌名称批量获取品牌详情数据。入参 brandNames 由 `queryshopeebranddata`、`queryshopeebrandranking`、`queryshopeeshopbrandanalysis` 等接口返回。单次最多可传10个品牌，多个使用英文逗号分隔。返回每个品牌的产品数、销量、销售额、店铺数等完整统计数据。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `brandNames` | ✅ | string | 品牌名称（精准搜索），多个使用英文逗号分隔，最多10个 | 例 `Nike,Adidas,Puma` |
| `timest` | ✅ | string | 查询账期，yyyy-MM-dd 格式，只能选某一天 | 例 `2026-05-26` |

调用示例（占位值按需求替换）：`{"name":"queryshopeebranddetailbatch","params":{"brandNames":"Nike,Adidas,Puma","site":"tw","timest":"2026-05-26"}}`

#### Shopee-品牌站点分布 · `queryshopeebrandsitedistribute`

查询品牌在 Shopee 各站点的近 30 天销量、销售额及占比（无需指定站点）。单次基价：约 1 青虎积分。

线上说明：通过品牌名称获取已收录该品牌在各站点的分布数据。入参 brandName 由 `queryshopeebranddata`、`queryshopeebrandranking` 等接口返回。该接口不需要传站点参数，默认查询该品牌在全部站点的分布。按站点分组聚合，返回各站点的近30天销量、销售额及占比。适用于分析品牌在哪些站点表现更好。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `brandName` | ✅ | string | 品牌名称（精准搜索） | 例 `Nike` |
| `timest` | ✅ | string | 查询账期，yyyy-MM-dd 格式 | 例 `2026-05-26` |

调用示例（占位值按需求替换）：`{"name":"queryshopeebrandsitedistribute","params":{"brandName":"Nike","timest":"2026-05-26"}}`

#### Shopee-品牌类目分布 · `queryshopeebrandcategorydistribute`

按品牌名查询该品牌热销商品在各子类目的分布（近 30 天销量降序）。单次基价：约 1 青虎积分。

线上说明：通过品牌名称获取已收录该品牌下的热销商品的类目分布。若选择一级类目则分析该一级类目下面的全部二级类目的数据，若选择二级类目则分析该二级类目下面的全部三级类目的数据，若选择三级类目则分析该三级类目的数据。默认按照近30天销量降序排列。入参 brandName 由 `queryshopeebranddata`、`queryshopeebrandranking` 等接口返回。返回的子类目名称、父级类目名称通过缓存匹配。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `brandName` | ✅ | string | 品牌名称，精准搜索 | 例 `Nike` |
| `timest` | ✅ | string | 查询账期，yyyy-MM-dd 格式，只能选某一天 | 例 `2026-05-26` |
| `level` | ✅ | integer | 类目级别：1=一级类目, 2=二级类目, 3=三级类目 | 范围 1–3；例 `1` |
| `categoryId` | ✅ | integer | 类目ID | 例 `2932` |

调用示例（占位值按需求替换）：`{"name":"queryshopeebrandcategorydistribute","params":{"brandName":"Nike","categoryId":2932,"level":1,"site":"tw","timest":"2026-05-26"}}`

#### Shopee-品牌价格分布 · `queryshopeebrandpricedistribute`

按品牌名查询该品牌商品在各价格区间的商品数、店铺数、近 30 天销量及占比。单次基价：约 1 青虎积分。

线上说明：通过品牌名称获取已收录该品牌下商品的价格区间分布数据。入参 brandName 由 `queryshopeebranddata`、`queryshopeebrandranking` 等接口返回。反映不同价格区间的商品数、店铺数、近30天销量及占比。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `brandName` | ✅ | string | 品牌名称（精准搜索） | 例 `Nike` |
| `timest` | ✅ | string | 查询账期，yyyy-MM-dd 格式 | 例 `2026-05-26` |

调用示例（占位值按需求替换）：`{"name":"queryshopeebrandpricedistribute","params":{"brandName":"Nike","site":"tw","timest":"2026-05-26"}}`

### 品牌趋势与货盘

#### Shopee-品牌每日趋势 · `queryshopeebrandtrend`

按品牌名查询品牌每天的产品数、销量、销售额、店铺数（最长 720 天）。单次基价：以实际扣费为准。

线上说明：通过品牌名称（精准搜索）获取品牌历史趋势快照，最多支持过去720天。入参 brandName 由 `queryshopeebranddata`、`queryshopeebrandranking`、`queryshopeeshopbrandanalysis` 等接口返回。按天返回品牌的产品数、销量、销售额、店铺数等指标。如需更精细的颗粒度趋势分析（按月/季度/年聚合），可改用 `queryshopeebrandtrenddetail`。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `brandName` | ✅ | string | 品牌名称（精准搜索） | 例 `Nike` |
| `endDate` | ✅ | string | 结束日期，yyyy-MM-dd 格式 | 例 `2026-05-28` |
| `pageNo` |  | integer | 当前页码，从1开始，最大100000 | 范围 1–100000；例 `1` |
| `pageSize` |  | integer | 每页条数，最大10 | 范围 1–10；例 `10` |
| `startDate` | ✅ | string | 开始日期，yyyy-MM-dd 格式 | 例 `2025-05-28` |

调用示例（占位值按需求替换）：`{"name":"queryshopeebrandtrend","params":{"brandName":"Nike","endDate":"2026-05-28","site":"tw","startDate":"2025-05-28"}}`

#### Shopee-品牌长期趋势 · `queryshopeebrandtrenddetail`

按月 / 季 / 年颗粒度查询品牌的长期趋势，支持多站点同时对比（最长 720 天）。单次基价：约 1 青虎积分。

线上说明：通过品牌名称查询热销品牌的历史趋势数据。入参 brandName 由 `queryshopeebranddata`、`queryshopeebrandranking`、`queryshopeeshopbrandanalysis` 等接口返回。支持按月（granularity=month）、季度（granularity=quarter）、年（granularity=year）颗粒度统计。支持多站点同时查询（sites 参数传入多个站点编码）。最长可支持查看过去720天。相比 `queryshopeebrandtrend`（按天返回），该接口支持聚合颗粒度和多站点查询，更适合跨站点长期趋势分析。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `catId` |  | integer | 类目ID（可选） | 例 `100001` |
| `brandName` | ✅ | string | 品牌名称 | 例 `Nike` |
| `level` |  | integer | 类目级别：1、2、3（可选） | 范围 1–3；例 `1` |
| `endDate` | ✅ | string | 查看数据范围结束时间，yyyy-MM-dd 格式 | 例 `2026-05-27` |
| `granularity` | ✅ | integer | 数据统计颗粒度：1=自然月 2=自然季度 3=年 | 范围 1–3；例 `1` |
| `pageNo` | ✅ | integer | 分页页码，从1开始，最大100000 | 范围 1–100000；例 `1` |
| `pageSize` | ✅ | integer | 分页页数，最大等于10 | 范围 1–10；例 `10` |
| `sites` | ✅ | string[] | 站点名称列表，可多选 | 例 `['tw', 'th']` |
| `startDate` | ✅ | string | 查看数据范围开始时间，yyyy-MM-dd 格式 | 例 `2025-05-27` |

调用示例（占位值按需求替换）：`{"name":"queryshopeebrandtrenddetail","params":{"brandName":"Nike","endDate":"2026-05-27","granularity":1,"pageNo":1,"pageSize":10,"sites":["tw","th"],"startDate":"2025-05-27"}}`

#### Shopee-品牌热销商品 · `queryshopeebranditemlist`

按品牌名查询该品牌下的热销商品列表（日 / 周 / 月榜）。单次基价：约 1 青虎积分。

线上说明：通过品牌名称获取已收录该品牌下的热销商品列表。入参 brandName 由 `queryshopeebranddata`、`queryshopeebrandranking` 等接口返回。支持天榜（period=1）、周榜（period=2）、月榜（period=3）三种周期。返回的商品ID（item_id）可作为入参传递给 `queryshopeeitemtrend`、`queryshopeeitemdetailbatch`、`queryshopeeitemhotword`。注：该接口并非实时接口，可能和实际品牌的商品数有差距。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `brandName` | ✅ | string | 品牌名称（精准搜索） | 例 `Nike` |
| `period` | ✅ | integer | 榜单周期：1=天榜, 2=周榜, 3=月榜 | 范围 1–3；例 `3` |
| `timest` | ✅ | string | 查询账期，yyyy-MM-dd 格式 | 例 `2026-05-26` |
| `pageNo` |  | integer | 当前页码，从1开始，最大100000 | 范围 1–100000；例 `1` |
| `pageSize` |  | integer | 每页条数，最大10 | 范围 1–10；例 `10` |

调用示例（占位值按需求替换）：`{"name":"queryshopeebranditemlist","params":{"brandName":"Nike","period":3,"site":"tw","timest":"2026-05-26"}}`

#### Shopee-品牌店铺列表 · `queryshopeebrandshoplist`

按品牌名查询售卖该品牌的热销店铺列表。单次基价：约 1 青虎积分。

线上说明：通过品牌名称获取已收录该品牌下的热销店铺列表。入参 brandName 由 `queryshopeebranddata`、`queryshopeebrandranking` 等接口返回。支持天榜（period=1）、周榜（period=2）、月榜（period=3）三种周期。返回的店铺ID（shop_id）可作为入参传递给店铺分析接口（如 `queryshopeeshoptrend`、`queryshopeeshopcatdistribute` 等）。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `brandName` | ✅ | string | 品牌名称（精准搜索） | 例 `Nike` |
| `period` | ✅ | integer | 榜单周期：1=天榜, 2=周榜, 3=月榜 | 范围 1–3；例 `3` |
| `timest` | ✅ | string | 查询账期，yyyy-MM-dd 格式 | 例 `2026-05-26` |
| `pageNo` |  | integer | 当前页码，从1开始，最大100000 | 范围 1–100000；例 `1` |
| `pageSize` |  | integer | 每页条数，最大10 | 范围 1–10；例 `10` |

调用示例（占位值按需求替换）：`{"name":"queryshopeebrandshoplist","params":{"brandName":"Nike","period":3,"site":"tw","timest":"2026-05-26"}}`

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

- 本技能负责 Shopee 上表列出的 10 个数据工具。用户要的数据超出这些工具的返回范围时，用同系列技能补齐，**不要用名字相近的工具凑合，也不要改用浏览器抓网页**。
- 要做完整分析（选品决策、竞品拆解、蓝海挖掘、内容运营等多步编排）时，转交同系列场景技能：「Shopee-跨站点拓客专家 | 青虎AI」（`qinghu-shopee-cross-site`）、「Shopee-选品决策专家 | 青虎AI」（`qinghu-shopee-decision`）、「Shopee-爆款截流跟卖大师 | 青虎AI」（`qinghu-shopee-hot-intercept`）、「Shopee-类目蓝海挖掘专家 | 青虎AI」（`qinghu-shopee-category-bluesea`）。
- 同系列数据技能：「Shopee-类目与热搜词数据 | 青虎AI」（`qinghu-shopee-market-data`）、「Shopee-商品与店铺数据 | 青虎AI」（`qinghu-shopee-product-data`）。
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
