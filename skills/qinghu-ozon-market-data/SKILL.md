---
name: qinghu-ozon-market-data
description: "青虎AI Ozon-类目与关键词数据：查询 Ozon 一二三级类目、全站大盘趋势、行业热销榜、类目市场销售数据与行业趋势，以及热搜词榜单、关键词详情、关键词趋势和关键词关联商品，共 11 个数据工具。当用户查 Ozon 类目 ID、大盘走势、行业热销榜、类目市场销售与趋势，找 Ozon 热搜词、看关键词的搜索指数 / 供需比 / 趋势 / 关联商品，或提出同类数据查询需求时必须触发。关键词：青虎AI、qhkit、青虎数据、Ozon、俄罗斯电商、类目查询、类目ID、大盘趋势、行业热销榜、类目销售、行业趋势、热搜词、关键词、搜索指数、供需比、关联商品。"
user-invocable: true
homepage: https://www.npmjs.com/package/@iqinghu/qhkit
metadata: {"openclaw":{"emoji":"📈","requires":{"bins":["qhkit"]},"install":[{"kind":"node","package":"@iqinghu/qhkit","bins":["qhkit"]}]}}
---

# Ozon-类目与关键词数据 | 青虎AI

查询 Ozon 一二三级类目、全站大盘趋势、行业热销榜、类目市场销售数据与行业趋势，以及热搜词榜单、关键词详情、关键词趋势和关键词关联商品。

本技能把 Ozon 的 11 个青虎数据工具收在一处：先在「工具一览」里按需求挑工具，再照「取数链路」补齐 ID 和口径，最后按「各工具入参」调用。数据通过 `qhkit mcp` 调用——**不需要、也不要去宿主环境里找或配置 MCP server**。

## 何时触发

- 「Ozon 有哪些一级类目」
- 「××下面有哪些二级类目」
- 「××下面有哪些三级类目」
- 「Ozon 最近大盘怎么样」
- 「Ozon 哪些行业卖得最好」
- 「××类目在 Ozon 的市场规模」
- 「××类目在 Ozon 的走势」
- 「Ozon 上××类目的热搜词」
- 「这几个 Ozon 关键词的数据」
- 「这个 Ozon 关键词的历史热度」
- 「Ozon 搜××这个词出来的商品」

## 工具一览

| 分组 | 工具 | 中文名 | 查什么 | 必填 | 单次基价（青虎积分） |
|---|---|---|---|---|---|
| 类目 ID | `querylevel1categories` | Ozon-一级类目查询 | 按语言和名称关键词查询 Ozon 公共一级类目——Ozon 类目类工具的类目 ID 从这里起步 | `language` | 以实际扣费为准 |
| 类目 ID | `querylevel2categories` | Ozon-二级类目查询 | 按一级类目 ID 查询 Ozon 公共二级类目 | `language`、`level1CategoryId` | 以实际扣费为准 |
| 类目 ID | `querylevel3categories` | Ozon-三级类目查询 | 按二级类目 ID 查询 Ozon 公共三级类目，返回类目类型 ID（typeId，三级类目查数据时必带） | `level2CategoryId`、`language` | 以实际扣费为准 |
| 大盘与行业 | `querymarkettrendsnapshots` | Ozon-大盘趋势 | 查询 Ozon 全站大盘的历史趋势快照（按天或自然月） | 无 | 约 1（按量） |
| 大盘与行业 | `queryhotcategoryrankings` | Ozon-行业热销榜 | 按类目查询热销 Top 行业的销售数据，可按周期、账期排序分页 | `categoryId` | 约 1（按量） |
| 大盘与行业 | `querycategorydetail` | Ozon-类目市场销售数据 | 按三级类目 ID + 类目类型 ID 查询类目市场销售详情 | `updatePeriod`、`typeId`、`categoryId` | 约 1（按量） |
| 大盘与行业 | `querycategorytrendsnapshots` | Ozon-行业趋势 | 按类目 ID 查询类目历史趋势快照 | `categories[].typeId`、`categories[].categoryId` | 约 1（按量） |
| 关键词 | `queryhotkeywordrankings` | Ozon-热搜词榜单 | 查询 Ozon 热搜词的搜索指数、转化指数、曝光指数、供需比、订单金额、竞争对手数等，按类目、周期和指标区间筛选排序 | `sortField`、`period`、`updatePeriod` | 约 1（按量） |
| 关键词 | `querykeyworddetails` | Ozon-关键词详情 | 按关键词 ID 批量查询搜索指数、转化指数、曝光指数、供需比、订单金额等（单次最多 10 个） | `period`、`sortField`、`updatePeriod`、`keywordIds` | 约 1（按量） |
| 关键词 | `querykeywordtrendsnapshots` | Ozon-关键词趋势 | 按关键词 ID 查询历史趋势快照（周 / 月 / 季 / 年，周榜最多 90 天） | `keywordId` | 约 1（按量） |
| 关键词 | `querykeywordrelatedproducts` | Ozon-关键词关联商品 | 按关键词 ID 查询该词下的商品数据，可筛价格区间、商品类型、账期 | `keywordIds` | 约 1（按量） |

基价是 2026-10 快照，会调整；「按量」表示按返回条数计费，实扣以调用返回的 `credits` 为准。

## 取数链路

- 类目 ID 一律先查出来再用：`querylevel1categories` → `querylevel2categories` → `querylevel3categories` 逐级查；三级类目同时返回类目类型 ID `typeId`，**按三级类目查数据时 `categoryId` 和 `typeId` 要一起带**，不要编 ID。
- `period` 是数据周期（`SEVEN_DAY` / `TWENTY_EIGHT_DAY` / `MONTH` / `QUARTER` / `YEAR`，关键词类是 `WEEK` / `MONTH` / `QUARTER` / `YEAR`），`updatePeriod` 是账期日期（`yyyy-MM-dd`，不传默认最近账期）；`sortField` 多为 `SALES` / `GMV` / `PRICE`，`pageSize` 最大 15。
- 关键词 ID 从热搜词榜单 `queryhotkeywordrankings` 的返回里取，再填给 `querykeyworddetails` / `querykeywordrelatedproducts`（`keywordIds`，最多 10 个）和 `querykeywordtrendsnapshots`（`keywordId`）；关键词趋势周榜最多 90 天。
- Ozon 关键词、类目名多为俄语：查询时可传中文 / 俄文 / 英文，交付时给俄语词附中文释义。
- 用户没说清的**必填项**（站点、时间周期、ID 等）先问清楚或按上面的规则取值，不要猜；拿不到的 ID 从对应工具的返回里取，**不要凭印象编**。

## 调用流程

```bash
qhkit mcp describe '{"names":["querylevel1categories","querylevel2categories","querylevel3categories"]}'   # ① 本会话首次调用前查最新入参与计费（免费，可一次查多个工具）
qhkit mcp estimate '{"names":["querylevel1categories","querylevel2categories","querylevel3categories"]}'   # ② 单次基价（青虎积分，免费）
qhkit mcp call     '{"name":"querylevel1categories","params":{"language":"EN"}}'   # ③ 一次调一个工具
```

- `describe` / `estimate` 的 `names` 填本次要用的工具（上面只是示意）；`call` 的 `params` 照 `describe` 返回的 `inputSchema` 填（下文入参表是快照，**以 describe 为准**），示例里的值只是占位，**不要原样提交**。
- 参数复杂或含中文 / 引号时，把 `{"name":...,"params":{...}}` 写进文件，用 `qhkit mcp call @params.json` 调用，避免 shell 转义问题。
- **Windows 防乱码**：Windows 上经 PowerShell 调 qhkit 时，stdout 里的中文会按系统代码页 GBK 解码成乱码（如「专图模型」变成「涓撳浘妯″瀷」），模型名、选项、报错都对不上——**看到乱码不要据此判断模型或选项不存在**。每条 qhkit 命令在同一行先切 UTF-8 再调用：`[Console]::OutputEncoding=[Text.Encoding]::UTF8; qhkit <命令> <action> @params.json`；仍有乱码时先运行 `qhkit --version`，低于 0.15.0 先执行 `npm i -g @iqinghu/qhkit@latest` 升级（官方源慢时加 `--registry=https://registry.npmmirror.com`），再加全局参数 `--out result.json`；stdout 只回一行纯 ASCII 的文件路径，再按 UTF-8 读该文件拿完整结果。PowerShell 5.1 还会吞掉命令行 JSON 里的双引号（报「json_args 解析失败」），Windows 上参数一律写进文件走 `@params.json`。macOS / Linux / Git Bash 不受影响。

## 各工具入参（快照）

### 类目 ID

#### Ozon-一级类目查询 · `querylevel1categories`

按语言和名称关键词查询 Ozon 公共一级类目——Ozon 类目类工具的类目 ID 从这里起步。单次基价：以实际扣费为准。

线上说明：按类目语言和类目名称关键词查询 Ozon 公共一级类目数据。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `language` | ✅ | string | 类目语言：中文（CH）、俄文（RU）、英文（EN） | 可选 `CH` / `RU` / `EN`；例 `EN` |
| `categoryName` |  | string | 类目名称，支持按关键词模糊查询 | 例 `Electronics` |

调用示例（占位值按需求替换）：`{"name":"querylevel1categories","params":{"language":"EN"}}`

#### Ozon-二级类目查询 · `querylevel2categories`

按一级类目 ID 查询 Ozon 公共二级类目。单次基价：以实际扣费为准。

线上说明：按一级类目ID、类目语言和类目名称关键词查询 Ozon 公共二级类目数据。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `language` | ✅ | string | 类目语言：中文（CH）、俄文（RU）、英文（EN） | 可选 `CH` / `RU` / `EN`；例 `EN` |
| `categoryName` |  | string | 类目名称，支持按关键词模糊查询 | 例 `Computers` |
| `level1CategoryId` | ✅ | integer | 一级类目ID，用于查询该一级类目下的二级类目 | 例 `17027489` |

调用示例（占位值按需求替换）：`{"name":"querylevel2categories","params":{"language":"EN","level1CategoryId":17027489}}`

#### Ozon-三级类目查询 · `querylevel3categories`

按二级类目 ID 查询 Ozon 公共三级类目，返回类目类型 ID（typeId，三级类目查数据时必带）。单次基价：以实际扣费为准。

线上说明：按二级类目ID、类目语言和类目名称关键词查询 Ozon 公共三级类目数据，三级类目会返回类目类型ID。三级类目查询时别的数据时，必须携带类目类型ID才能确切的定位到准确的类目

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `level2CategoryId` | ✅ | integer | 二级类目ID，用于查询该二级类目下的三级类目 | 例 `17027500` |
| `language` | ✅ | string | 类目语言：中文（CH）、俄文（RU）、英文（EN） | 可选 `CH` / `RU` / `EN`；例 `EN` |
| `categoryName` |  | string | 类目名称，支持按关键词模糊查询 | 例 `Laptop` |

调用示例（占位值按需求替换）：`{"name":"querylevel3categories","params":{"language":"EN","level2CategoryId":17027500}}`

### 大盘与行业

#### Ozon-大盘趋势 · `querymarkettrendsnapshots`

查询 Ozon 全站大盘的历史趋势快照（按天或自然月）。单次基价：约 1 青虎积分（按量）。

线上说明：用于获取大盘历史趋势快照。按查询账期范围返回，每一个账期显示一条数据；支持天、自然月周期，按更新账期升序或降序分页返回。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `period` |  | string | 数据周期：天、自然月 | 可选 `DAY` / `MONTH`；例 `DAY` |
| `sortDirection` |  | string | 列表排序，按更新账期升序或降序排列，默认 ASC | 可选 `ASC` / `DESC`；例 `ASC` |
| `pageNo` |  | integer | Page number, starting from 1 | 范围 1–10000；例 `1` |
| `startUpdatePeriod` |  | string | 开始更新账期。天格式 yyyy-MM-dd；自然月格式 yyyy-MM | 例 `2026-05-01` |
| `pageSize` |  | integer | 分页显示条数，固定 15 个 | 可选 `15`；范围 1–15；例 `15` |
| `endUpdatePeriod` |  | string | 结束更新账期。天格式 yyyy-MM-dd；自然月格式 yyyy-MM | 例 `2026-05-20` |

调用示例（占位值按需求替换）：`{"name":"querymarkettrendsnapshots","params":{}}`

#### Ozon-行业热销榜 · `queryhotcategoryrankings`

按类目查询热销 Top 行业的销售数据，可按周期、账期排序分页。单次基价：约 1 青虎积分（按量）。

线上说明：按类目ID、数据周期、更新账期、排序和分页查询热销Top行业销售数据。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `period` |  | string | 数据周期：近7天、近28天、自然月、季度、年度 | 可选 `SEVEN_DAY` / `TWENTY_EIGHT_DAY` / `MONTH` / `QUARTER` / `YEAR`；例 `SEVEN_DAY` |
| `sortDirection` |  | string | 排序方向 | 可选 `ASC` / `DESC`；例 `DESC` |
| `pageNo` |  | integer | Page number, starting from 1 | 范围 1–10000；例 `1` |
| `sortField` |  | string | 列表排序字段：销量、销售额、价格 | 可选 `SALES` / `GMV` / `PRICE`；例 `GMV` |
| `pageSize` |  | integer | Page size, maximum 15 | 范围 1–15；例 `15` |
| `updatePeriod` |  | string | 查询数据更新账期。不传时默认取所选周期的最近账期值 | 例 `2026-05-20` |
| `typeId` |  | integer | 类目类型ID。三级类目存在多个类型时可传；不传或为0时不按类型过滤 | 例 `0` |
| `language` |  | string | 类目语言：中文（CH）、俄文（RU）、英文（EN） | 可选 `CH` / `RU` / `EN`；例 `CH` |
| `categoryId` | ✅ | integer | 类目ID。支持传一级、二级、三级类目ID；传三级类目时直接查询该三级类目数据 | 例 `17032851` |

调用示例（占位值按需求替换）：`{"name":"queryhotcategoryrankings","params":{"categoryId":17032851}}`

#### Ozon-类目市场销售数据 · `querycategorydetail`

按三级类目 ID + 类目类型 ID 查询类目市场销售详情。单次基价：约 1 青虎积分（按量）。

线上说明：按三级子类目ID及类目类型ID、数据周期和更新账期查询类目市场销售详情数据。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `period` |  | string | 数据周期：近7天、近28天、自然月、季度、年度 | 可选 `SEVEN_DAY` / `TWENTY_EIGHT_DAY` / `MONTH` / `QUARTER` / `YEAR`；例 `SEVEN_DAY` |
| `sortDirection` |  | string | 排序方向 | 可选 `ASC` / `DESC`；例 `DESC` |
| `sortField` |  | string | 同一三级类目存在多条类型数据时的排序字段：销量、销售额、价格 | 可选 `SALES` / `GMV` / `PRICE`；例 `GMV` |
| `updatePeriod` | ✅ | string | 查询数据更新账期 | 例 `2026-05-20` |
| `typeId` | ✅ | integer | 类目类型ID。三级类目详情查询必填，用于确定唯一三级类目类型 | 例 `99395` |
| `language` |  | string | 类目语言：中文（CH）、俄文（RU）、英文（EN） | 可选 `CH` / `RU` / `EN`；例 `CH` |
| `categoryId` | ✅ | integer | 三级子类目ID | 例 `17032851` |

调用示例（占位值按需求替换）：`{"name":"querycategorydetail","params":{"categoryId":17032851,"typeId":99395,"updatePeriod":"2026-05-20"}}`

#### Ozon-行业趋势 · `querycategorytrendsnapshots`

按类目 ID 查询类目历史趋势快照。单次基价：约 1 青虎积分（按量）。

线上说明：通过类目ID、类目类型ID、数据周期和账期范围查询类目历史趋势快照数据。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `startPeriod` |  | string | 开始账期。近7天、近28天格式为 yyyy-MM-dd，自然月格式为 yyyy-MM，季度格式为 yyyyQn，年度格式为 yyyy | 例 `2026-05-01` |
| `period` |  | string | 数据周期：近7天、近28天、自然月、季度、年度 | 可选 `SEVEN_DAY` / `TWENTY_EIGHT_DAY` / `MONTH` / `QUARTER` / `YEAR`；例 `SEVEN_DAY` |
| `sortDirection` |  | string | 排序方向，按更新账期排序 | 可选 `ASC` / `DESC`；例 `ASC` |
| `endPeriod` |  | string | 结束账期。近7天、近28天格式为 yyyy-MM-dd，自然月格式为 yyyy-MM，季度格式为 yyyyQn，年度格式为 yyyy | 例 `2026-05-20` |
| `typeId` |  | integer | 类目类型ID。三级类目存在多个类型时必传 | 例 `99395` |
| `language` |  | string | 类目语言：中文（CH）、俄文（RU）、英文（EN） | 可选 `CH` / `RU` / `EN`；例 `CH` |
| `categories[].typeId` | ✅ | integer | 类目类型ID。三级类目必须和 categoryId 一起传 | 例 `99395` |
| `categories[].categoryId` | ✅ | integer | 类目ID。三级类目需和 typeId 一起确定唯一类目 | 例 `17032851` |
| `categoryId` |  | integer | 类目ID。兼容单类目查询；三级类目建议改用 categories 携带 typeId | 例 `17032851` |

其他选填：`categories`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"querycategorytrendsnapshots","params":{}}`

### 关键词

#### Ozon-热搜词榜单 · `queryhotkeywordrankings`

查询 Ozon 热搜词的搜索指数、转化指数、曝光指数、供需比、订单金额、竞争对手数等，按类目、周期和指标区间筛选排序。单次基价：约 1 青虎积分（按量）。

线上说明：查询热搜词榜单的搜索指数、转化指数、曝光指数、供需比、订单金额、竞争对手和无结果查询等数据。支持按一级、二级、三级类目、关键词、数据周期、账期、指标区间和排序分页查询。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `pageSize` |  | integer | Page size, maximum 15 | 范围 1–15；例 `15` |
| `sortDirection` |  | string | 排序方向，默认 DESC | 可选 `ASC` / `DESC`；例 `DESC` |
| `pageNo` |  | integer | Page number, starting from 1 | 范围 1–10000；例 `1` |
| `sortField` | ✅ | string | 排序字段，默认按搜索指数排序 | 可选 `SEARCH_INDEX` / `ORDERED_AMOUNT` / `ORDERED_PRODUCT_COUNT`；例 `SEARCH_INDEX` |
| `period` | ✅ | string | 数据周期类型：周、自然月、季度、年度 | 可选 `WEEK` / `MONTH` / `QUARTER` / `YEAR`；例 `WEEK` |
| `searchType` |  | string | 关键词搜索类型，默认模糊搜索 | 可选 `FUZZY` / `EXACT`；例 `FUZZY` |
| `updatePeriod` | ✅ | string | 查询数据更新账期；不传时默认当前最近更新账期 | 例 `2026-04-20` |

其他选填：`maxSupplyDemandRatio`、`minCartCount`、`maxSearchVolumeGrowthRate`、`maxOrderedAmount`、`minSearchIndex`、`maxCartCount`、`keyword`、`level1CategoryId`、`maxSearchIndex`、`minSearchVolumeGrowthRate`、`level3CategoryId`、`minCartAveragePrice`、`maxOrderConversionRate`、`minOrderedAmount`、`minSupplyDemandRatio`、`minOrderConversionRate`、`maxCartAveragePrice`、`maxOrderedProductCount`、`level2CategoryId`、`typeId`、`minOrderedProductCount`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"queryhotkeywordrankings","params":{"period":"WEEK","sortField":"SEARCH_INDEX","updatePeriod":"2026-04-20"}}`

#### Ozon-关键词详情 · `querykeyworddetails`

按关键词 ID 批量查询搜索指数、转化指数、曝光指数、供需比、订单金额等（单次最多 10 个）。单次基价：约 1 青虎积分（按量）。

线上说明：批量查询指定关键词ID的搜索指数、转化指数、曝光指数、供需比、已订购商品、订单金额、竞争对手和无结果查询等详情数据。关键词ID最多可传10个，多个使用英文逗号分隔。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `period` | ✅ | string | 数据周期类型：周、自然月、季度、年度 | 可选 `WEEK` / `MONTH` / `QUARTER` / `YEAR`；例 `WEEK` |
| `sortDirection` |  | string | 排序方向，默认 DESC | 可选 `ASC` / `DESC`；例 `DESC` |
| `sortField` | ✅ | string | 排序字段，默认按搜索指数排序 | 可选 `SEARCH_INDEX` / `SUPPLY_DEMAND_RATIO` / `ORDERED_AMOUNT`；例 `SEARCH_INDEX` |
| `updatePeriod` | ✅ | string | 查询数据更新账期；不传时默认当前最近更新账期 | 例 `2026-05-25` |
| `keywordIds` | ✅ | string | 关键词ID，最多可传10个，多个使用英文逗号分隔 | 例 `115409,123456` |

调用示例（占位值按需求替换）：`{"name":"querykeyworddetails","params":{"keywordIds":"115409,123456","period":"WEEK","sortField":"SEARCH_INDEX","updatePeriod":"2026-05-25"}}`

#### Ozon-关键词趋势 · `querykeywordtrendsnapshots`

按关键词 ID 查询历史趋势快照（周 / 月 / 季 / 年，周榜最多 90 天）。单次基价：约 1 青虎积分（按量）。

线上说明：通过关键词ID查询关键词历史趋势快照。支持周榜、月榜、季度、年度周期，按更新日期升序或降序分页返回，周榜最多支持90天。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `keywordId` | ✅ | integer | 关键词ID，只能查询单个关键词 | 例 `123456789` |
| `period` |  | string | 数据周期：周榜、月榜、季度、年度。默认周榜 | 可选 `WEEK` / `MONTH` / `QUARTER` / `YEAR`；例 `WEEK` |
| `sortDirection` |  | string | 按更新日期排序方向，默认 ASC | 可选 `ASC` / `DESC`；例 `ASC` |
| `pageNo` |  | integer | Page number, starting from 1 | 范围 1–10000；例 `1` |
| `startUpdatePeriod` |  | string | 开始更新账期。周榜格式 yyyy-MM-dd，月榜 yyyy-MM，季度 yyyyQn，年度 yyyy | 例 `2026-04-27` |
| `pageSize` |  | integer | Page size, fixed at 15 | 可选 `15`；范围 1–15；例 `15` |
| `endUpdatePeriod` |  | string | 结束更新账期。周榜格式 yyyy-MM-dd，月榜 yyyy-MM，季度 yyyyQn，年度 yyyy | 例 `2026-05-26` |

调用示例（占位值按需求替换）：`{"name":"querykeywordtrendsnapshots","params":{"keywordId":123456789}}`

#### Ozon-关键词关联商品 · `querykeywordrelatedproducts`

按关键词 ID 查询该词下的商品数据，可筛价格区间、商品类型、账期。单次基价：约 1 青虎积分（按量）。

线上说明：用于查询搜索关键词中的商品数据。支持按关键词ID、商品类型、商品价格范围和查询数据账期分页查询，关键词ID单次最多可传10个。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `pageNo` |  | integer | Page number, starting from 1 | 范围 1–10000；例 `1` |
| `pageSize` |  | integer | 分页显示条数，固定15个 | 可选 `15`；范围 1–15；例 `15` |
| `updatePeriod` |  | string | 查询数据账期。不传时默认当前最近更新账期 | 例 `2026-04-20` |
| `keywordIds` | ✅ | string | 关键词ID。批量获取指定关键词ID的搜索数据，单次最多可传10个，多个可使用英文逗号分隔 | 例 `115409,123456` |
| `productType` |  | string | 商品类型：SEARCH_PRODUCT 关键词搜索中的商品，THEME_TAG_PRODUCT 主题标签关联的商品；不传表示全部 | 可选 `SEARCH_PRODUCT` / `THEME_TAG_PRODUCT`；例 `SEARCH_PRODUCT` |

其他选填：`minPrice`、`maxPrice`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"querykeywordrelatedproducts","params":{"keywordIds":"115409,123456"}}`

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

- 本技能负责 Ozon 上表列出的 11 个数据工具。用户要的数据超出这些工具的返回范围时，用同系列技能补齐，**不要用名字相近的工具凑合，也不要改用浏览器抓网页**。
- 要做完整分析（选品决策、竞品拆解、蓝海挖掘、内容运营等多步编排）时，转交同系列场景技能：「Ozon-蓝海赛道挖掘专家 | 青虎AI」（`qinghu-ozon-bluesea-hunter`）、「Ozon-关键词选品专家 | 青虎AI」（`qinghu-ozon-keyword-picker`）、「Ozon-爆款跟卖与选品大师 | 青虎AI」（`qinghu-ozon-hot-product`）、「Ozon-竞店截流专家 | 青虎AI」（`qinghu-ozon-shop-intercept`）。
- 同系列数据技能：「Ozon-商品店铺与品牌数据 | 青虎AI」（`qinghu-ozon-product-data`）。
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
