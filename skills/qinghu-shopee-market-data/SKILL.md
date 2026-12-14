---
name: qinghu-shopee-market-data
description: "青虎AI Shopee-类目与热搜词数据：查询 Shopee 站点大盘、一二三级类目、站点类目与子类目数据、类目榜单、类目每日与长期趋势、类目价格分布，以及热搜词库、热搜词榜单、详情、趋势、热销商品和商品引流词，共 16 个数据工具。当用户查 Shopee 站点大盘、类目 ID 或类目数据，看类目榜单、类目趋势、类目价格带，找热搜词、看热搜词榜单 / 趋势 / 热销商品，分析商品靠哪些词引流，或提出同类数据查询需求时必须触发。关键词：青虎AI、qhkit、青虎数据、Shopee、虾皮、站点大盘、类目查询、类目ID、子类目、类目榜单、类目趋势、价格分布、价格带、热搜词、关键词、搜索指数、引流词。"
user-invocable: true
homepage: https://www.npmjs.com/package/@iqinghu/qhkit
metadata: {"openclaw":{"emoji":"📊","requires":{"bins":["qhkit"]},"install":[{"kind":"node","package":"@iqinghu/qhkit","bins":["qhkit"]}]}}
---

# Shopee-类目与热搜词数据 | 青虎AI

查询 Shopee 站点大盘、一二三级类目、站点类目与子类目数据、类目榜单、类目每日与长期趋势、类目价格分布，以及热搜词库、热搜词榜单、详情、趋势、热销商品和商品引流词。

本技能把 Shopee 的 16 个青虎数据工具收在一处：先在「工具一览」里按需求挑工具，再照「取数链路」补齐 ID 和口径，最后按「各工具入参」调用。数据通过 `qhkit mcp` 调用——**不需要、也不要去宿主环境里找或配置 MCP server**。

## 何时触发

- 「Shopee 有哪些一级类目」
- 「××一级类目下有哪些二级类目」
- 「××二级类目下有哪些三级类目」
- 「Shopee 越南站整体大盘怎么样」
- 「Shopee 台湾站哪些一级类目最大」
- 「看看××类目下面的子类目」
- 「Shopee 哪些子类目在飙升」
- 「××类目最近每天卖多少」
- 「××类目这两年在 Shopee 的走势」
- 「××类目在 Shopee 主流卖多少钱」
- 「Shopee 台湾站有哪些热搜词」
- 「Shopee 泰国站××类目的飙升词」
- 「这几个词在 Shopee 的搜索量」
- 「这个 Shopee 热词最近热度怎么样」
- 「搜××这个词的热销商品有哪些」
- 「这个 Shopee 商品靠哪些词引流」

## 工具一览

| 分组 | 工具 | 中文名 | 查什么 | 必填 | 单次基价（青虎积分） |
|---|---|---|---|---|---|
| 类目 ID | `queryshopeelevel1categories` | Shopee-一级类目查询 | 按站点和语言查询 Shopee 一级类目 ID 与名称——各类榜单 / 列表工具的 categoryId 都从这里起步 | `site`、`language` | 以实际扣费为准 |
| 类目 ID | `queryshopeelevel2categories` | Shopee-二级类目查询 | 按一级类目 ID 查询 Shopee 二级类目 ID 与名称 | `site`、`language`、`level1CategoryId` | 以实际扣费为准 |
| 类目 ID | `queryshopeelevel3categories` | Shopee-三级类目查询 | 按二级类目 ID 查询 Shopee 三级（最细）类目 ID 与名称 | `site`、`language`、`level2CategoryId` | 以实际扣费为准 |
| 大盘与类目 | `queryshopeesitedate` | Shopee-站点大盘数据 | 查询 Shopee 站点的整体销量、销售额、在线商品数、客单价等大盘指标（最长 720 天） | `site`、`endDate`、`pageNo`、`pageSize`、`startDate` | 约 1 |
| 大盘与类目 | `queryshopeecatdata` | Shopee-站点类目数据 | 查询某站点同一级别下所有类目的销量、销售额、商品数等汇总指标 | `site`、`timest` | 以实际扣费为准 |
| 大盘与类目 | `queryshopeesubcatdata` | Shopee-子类目数据 | 查询某类目下全部子类目的基础数据，用于逐级下钻 | `site`、`timest`、`level`、`categoryId` | 以实际扣费为准 |
| 大盘与类目 | `queryshopeecatranking` | Shopee-类目榜单 | 按类目查询子行业的热销榜 / 飙升榜（日 / 周 / 月榜），看哪些子行业表现最好或增长最快 | `date`、`site`、`period`、`level`、`sortField`、`categoryId` | 约 1 |
| 大盘与类目 | `queryshopeecattrend` | Shopee-类目每日趋势 | 按类目 ID 查询每天的销量、销售额等指标（最长 720 天） | `site`、`level`、`categoryId`、`startDate` | 以实际扣费为准 |
| 大盘与类目 | `queryshopeecategorytrendoverview` | Shopee-类目长期趋势 | 按月 / 季 / 年颗粒度查询类目长期趋势，支持多站点对比、产品类型与所在地筛选 | `catId`、`level`、`endDate`、`granularity`、`sites`、`startDate` | 约 1 |
| 大盘与类目 | `queryshopeecatpricedistribute` | Shopee-类目价格分布 | 查询二 / 三级类目在各价格区间的销量、销售额、商品数及占比，找主流价格带 | `site`、`timest`、`level`、`categoryId` | 约 1 |
| 热搜词 | `queryshopeeworddata` | Shopee-热搜词库筛选 | 从 Shopee 热搜词库（T+1）按类目、商品所在地、30 天销量、推荐出价等条件筛选关键词 | `timest`、`site` | 约 1 |
| 热搜词 | `queryshopeewordranking` | Shopee-热搜词榜单 | 按类目查询 Shopee 热搜词热销榜 / 飙升榜（日 / 周 / 月榜） | `date`、`site`、`period`、`level`、`sortField`、`categoryId` | 约 1 |
| 热搜词 | `queryshopeeworddetailbatch` | Shopee-热搜词详情 | 按关键词批量查询 Shopee 热搜词的销量、销售额、搜索指数、所属类目等（单次最多 10 个） | `site`、`timest`、`words` | 约 1 |
| 热搜词 | `queryshopeewordtrend` | Shopee-热搜词趋势 | 按热搜词 ID 查询近 30 天每天的销量、销售额、搜索指数趋势，支持模糊与精准搜索 | `site`、`endDate`、`hotWordId`、`startDate` | 以实际扣费为准 |
| 热搜词 | `queryshopeeworditemlist` | Shopee-热搜词热销商品 | 按热搜词 ID 查询该词下的热销商品列表 | `site`、`timest`、`hotWordId` | 约 1 |
| 热搜词 | `queryshopeeitemhotword` | Shopee-商品引流词分析 | 按商品 ID 查询近 30 天的引流词（搜什么词进来的），或推荐同类目热词 | `site`、`timest`、`itemIds`、`type` | 约 1 |

基价是 2026-10 快照，会调整；「按量」表示按返回条数计费，实扣以调用返回的 `credits` 为准。

## 取数链路

- `site` 必填，只认 `tw`(台湾) `my`(马来西亚) `id`(印尼) `th`(泰国) `ph`(菲律宾) `sg`(新加坡) `vn`(越南) `br`(巴西)；用户没说站点就问，不要默认。
- 账期 `timest` / `date` 是 `yyyy-MM-dd`：日榜取昨天、周榜取周一、月榜取当月 1 号；趋势类用 `startDate` / `endDate`，最长回溯 720 天。
- 类目 ID 一律先查出来再用：`queryshopeelevel1categories` → `queryshopeelevel2categories` → `queryshopeelevel3categories` 逐级查（或用 `queryshopeecatdata` 按 `level` 列出全站类目、`queryshopeesubcatdata` 往下钻），拿到 `categoryId` + `level` 再填，**不要编 ID**。
- 类目价格分布 `queryshopeecatpricedistribute` 只支持 `level` 2 / 3；类目趋势按天看用 `queryshopeecattrend`，按月 / 季 / 年看或多站点对比用 `queryshopeecategorytrendoverview`（参数名是 `catId`、`sites`）。
- 热搜词库 `queryshopeeworddata` / 热搜词榜单 `queryshopeewordranking` 返回 `word_id` 和 `keyword`：`word_id` 填给 `queryshopeewordtrend`、`queryshopeeworditemlist`（参数名 `hotWordId`），关键词文本填给 `queryshopeeworddetailbatch` 的 `words`。
- 商品引流词 `queryshopeeitemhotword` 的 `itemIds` 来自商品榜单 / 店铺热销商品（在「Shopee-商品与店铺数据」里），`type=1` 看该商品的引流词，`type=2` 看同类目热词。
- 用户没说清的**必填项**（站点、时间周期、ID 等）先问清楚或按上面的规则取值，不要猜；拿不到的 ID 从对应工具的返回里取，**不要凭印象编**。

## 调用流程

```bash
qhkit mcp describe '{"names":["queryshopeelevel1categories","queryshopeelevel2categories","queryshopeelevel3categories"]}'   # ① 本会话首次调用前查最新入参与计费（免费，可一次查多个工具）
qhkit mcp estimate '{"names":["queryshopeelevel1categories","queryshopeelevel2categories","queryshopeelevel3categories"]}'   # ② 单次基价（青虎积分，免费）
qhkit mcp call     '{"name":"queryshopeelevel1categories","params":{"language":"zh-CN","site":"tw"}}'   # ③ 一次调一个工具
```

- `describe` / `estimate` 的 `names` 填本次要用的工具（上面只是示意）；`call` 的 `params` 照 `describe` 返回的 `inputSchema` 填（下文入参表是快照，**以 describe 为准**），示例里的值只是占位，**不要原样提交**。
- 参数复杂或含中文 / 引号时，把 `{"name":...,"params":{...}}` 写进文件，用 `qhkit mcp call @params.json` 调用，避免 shell 转义问题。
- **Windows 防乱码**：Windows 上经 PowerShell 调 qhkit 时，stdout 里的中文会按系统代码页 GBK 解码成乱码（如「专图模型」变成「涓撳浘妯″瀷」），模型名、选项、报错都对不上——**看到乱码不要据此判断模型或选项不存在**。每条 qhkit 命令在同一行先切 UTF-8 再调用：`[Console]::OutputEncoding=[Text.Encoding]::UTF8; qhkit <命令> <action> @params.json`；仍有乱码时先运行 `qhkit --version`，低于 0.15.0 先执行 `npm i -g @iqinghu/qhkit@latest` 升级（官方源慢时加 `--registry=https://registry.npmmirror.com`），再加全局参数 `--out result.json`；stdout 只回一行纯 ASCII 的文件路径，再按 UTF-8 读该文件拿完整结果。PowerShell 5.1 还会吞掉命令行 JSON 里的双引号（报「json_args 解析失败」），Windows 上参数一律写进文件走 `@params.json`。macOS / Linux / Git Bash 不受影响。

## 各工具入参（快照）

### 类目 ID

#### Shopee-一级类目查询 · `queryshopeelevel1categories`

按站点和语言查询 Shopee 一级类目 ID 与名称——各类榜单 / 列表工具的 categoryId 都从这里起步。单次基价：以实际扣费为准。

线上说明：按站点和语言查询 Shopee 一级类目数据，返回该类目ID和名称。返回的类目ID可作为入参传递给 `queryshopeelevel2categories` 的 level1CategoryId 字段。所有商品/店铺/品牌/热搜词的榜单和列表查询（如 `queryshopeeitemranking`、`queryshopeebrandranking`、`queryshopeewordranking`、`queryshopeeshopranking`、`queryshopeecatranking`）都依赖此接口获取类目ID。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `language` | ✅ | string | 类目语言 | 可选 `th-TH` / `en-US` / `id-ID` / `zh-CN` / `zh-TW` / `pt-BR` / `vi-VN`；例 `zh-CN` |

调用示例（占位值按需求替换）：`{"name":"queryshopeelevel1categories","params":{"language":"zh-CN","site":"tw"}}`

#### Shopee-二级类目查询 · `queryshopeelevel2categories`

按一级类目 ID 查询 Shopee 二级类目 ID 与名称。单次基价：以实际扣费为准。

线上说明：按站点、语言和一级类目ID查询 Shopee 二级类目数据。入参 level1CategoryId 由 `queryshopeelevel1categories` 返回。返回的类目ID可作为入参传递给 `queryshopeelevel3categories` 的 level2CategoryId 字段。也可作为 `queryshopeebranddata` 等列表查询的类目筛选条件。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `language` | ✅ | string | 类目语言 | 可选 `th-TH` / `en-US` / `id-ID` / `zh-CN` / `zh-TW` / `pt-BR` / `vi-VN`；例 `zh-CN` |
| `level1CategoryId` | ✅ | integer | 一级类目ID，用于查询该一级类目下的二级类目 | 例 `100001` |

调用示例（占位值按需求替换）：`{"name":"queryshopeelevel2categories","params":{"language":"zh-CN","level1CategoryId":100001,"site":"tw"}}`

#### Shopee-三级类目查询 · `queryshopeelevel3categories`

按二级类目 ID 查询 Shopee 三级（最细）类目 ID 与名称。单次基价：以实际扣费为准。

线上说明：按站点、语言和二级类目ID查询 Shopee 三级类目数据。入参 level2CategoryId 由 `queryshopeelevel2categories` 返回。三级类目是最细粒度的类目划分，可作为 `queryshopeebranddata`、`queryshopeecatpricedistribute` 等精细筛选的类目条件。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `language` | ✅ | string | 类目语言 | 可选 `th-TH` / `en-US` / `id-ID` / `zh-CN` / `zh-TW` / `pt-BR` / `vi-VN`；例 `zh-CN` |
| `level2CategoryId` | ✅ | integer | 二级类目ID，用于查询该二级类目下的三级类目 | 例 `100002` |

调用示例（占位值按需求替换）：`{"name":"queryshopeelevel3categories","params":{"language":"zh-CN","level2CategoryId":100002,"site":"tw"}}`

### 大盘与类目

#### Shopee-站点大盘数据 · `queryshopeesitedate`

查询 Shopee 站点的整体销量、销售额、在线商品数、客单价等大盘指标（最长 720 天）。单次基价：约 1 青虎积分。

线上说明：查询某个站点的基础大盘数据，提供 Shopee 离线（T+1更新）库的站点数据。返回该站点的销量、销售额、在线商品数、客单价等宏观指标。该接口是站点级分析的入口，获取大盘概览后可： - 通过 `queryshopeecatdata` 下钻到类目级别分析 - 通过 `queryshopeecattrend` 查看具体类目的历史趋势 最长支持过去720天。 必填参数：site（站点）、startDate（开始日期）、endDate（结束日期）。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `endDate` | ✅ | string | 结束日期，yyyy-MM-dd 格式 | 例 `2026-05-26` |
| `pageNo` | ✅ | integer | 分页页码，从1开始 | 范围 1–100000；例 `1` |
| `pageSize` | ✅ | integer | 分页页数，最大10 | 范围 1–10；例 `10` |
| `startDate` | ✅ | string | 开始日期，yyyy-MM-dd 格式 | 例 `2026-05-01` |

调用示例（占位值按需求替换）：`{"name":"queryshopeesitedate","params":{"endDate":"2026-05-26","pageNo":1,"pageSize":10,"site":"tw","startDate":"2026-05-01"}}`

#### Shopee-站点类目数据 · `queryshopeecatdata`

查询某站点同一级别下所有类目的销量、销售额、商品数等汇总指标。单次基价：以实际扣费为准。

线上说明：查询某个站点的同一个级别下多个类目的基础数据。返回该类目级别下所有类目的销量、销售额、商品数等汇总指标。入参 level=1 查询一级类目，level=2 查询二级类目，level=3 查询三级类目。如果 level 不传则默认查一级类目。获取到类目ID后，可进一步调用： - `queryshopeesubcatdata`：查看某个类目的子类目列表 - `queryshopeecattrend`：查看该类目历史趋势 - `queryshopeecatranking`：查看该类目榜单 - `queryshopeecatpricedistribute`：查看该类目价格分布 - `queryshopeebranddata`：查看该类目下品牌列表

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `timest` | ✅ | string | 查询账期，yyyy-MM-dd 格式，只能选某一天 | 例 `2026-05-26` |
| `level` |  | integer | 类目级别：1、2、3，不传默认查一级类目 | 范围 1–3；例 `1` |
| `pageNo` |  | integer | Page number, starting from 1 | 范围 1–10000；例 `1` |
| `pageSize` |  | integer | Page size | 范围 1–200；例 `20` |

调用示例（占位值按需求替换）：`{"name":"queryshopeecatdata","params":{"site":"tw","timest":"2026-05-26"}}`

#### Shopee-子类目数据 · `queryshopeesubcatdata`

查询某类目下全部子类目的基础数据，用于逐级下钻。单次基价：以实际扣费为准。

线上说明：查询某个类目级别下的子类目的基础数据。入参 level 为当前类目级别，categoryId 为当前类目ID。例如：level=1, categoryId=100001 表示查一级类目100001下的所有二级类目。该接口的入参 categoryId 由 `queryshopeecatdata` 或 queryshopeelevel1/2/3categories 返回。获取到子类目ID后可继续下钻，最终可用于 `queryshopeeitemranking` 查询具体类目下的商品列表。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `timest` | ✅ | string | 查询账期，yyyy-MM-dd 格式，只能选某一天 | 例 `2026-05-26` |
| `level` | ✅ | integer | 类目级别：1、2、3 | 范围 1–3；例 `1` |
| `pageNo` |  | integer | Page number, starting from 1 | 范围 1–10000；例 `1` |
| `pageSize` |  | integer | Page size | 范围 1–200；例 `20` |
| `categoryId` | ✅ | integer | 类目ID | 例 `100001` |

调用示例（占位值按需求替换）：`{"name":"queryshopeesubcatdata","params":{"categoryId":100001,"level":1,"site":"tw","timest":"2026-05-26"}}`

#### Shopee-类目榜单 · `queryshopeecatranking`

按类目查询子行业的热销榜 / 飙升榜（日 / 周 / 月榜），看哪些子行业表现最好或增长最快。单次基价：约 1 青虎积分。

线上说明：通过类目ID查询类目榜单数据。支持热销榜（sortField=1，按周期销量降序）和飙升榜（sortField=2，按周期销量增长率降序）。支持天榜（period=1）、周榜（period=2）、月榜（period=3）三种周期切换。入参 categoryId 和 level 由 `queryshopeecatdata` 或类目查询接口返回。类目榜单可从类目维度了解哪些子行业表现最好或增长最快。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `date` | ✅ | string | 榜单日期，yyyy-MM-dd 格式 | 例 `2026-05-26` |
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `period` | ✅ | integer | 榜单周期：1=天榜，2=周榜，3=月榜 | 范围 1–3；例 `1` |
| `level` | ✅ | integer | 类目级别：1、2、3 | 范围 1–3；例 `1` |
| `pageNo` |  | integer | Page number, starting from 1 | 范围 1–10000；例 `1` |
| `sortField` | ✅ | integer | 榜单排序字段：1=热销榜，2=飙升榜 | 范围 1–2；例 `1` |
| `pageSize` |  | integer | Page size | 范围 1–200；例 `20` |
| `categoryId` | ✅ | integer | 类目ID | 例 `100001` |

调用示例（占位值按需求替换）：`{"name":"queryshopeecatranking","params":{"categoryId":100001,"date":"2026-05-26","level":1,"period":1,"site":"tw","sortField":1}}`

#### Shopee-类目每日趋势 · `queryshopeecattrend`

按类目 ID 查询每天的销量、销售额等指标（最长 720 天）。单次基价：以实际扣费为准。

线上说明：通过类目ID查询类目历史趋势快照，按天返回该类目每天的销量、销售额等指标。入参 categoryId 由 `queryshopeecatdata` 或 `queryshopeesubcatdata` 返回。支持指定时间范围，最长支持过去720天。获取类目趋势后，可进一步使用 `queryshopeecatranking` 分析类目榜单。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `level` | ✅ | integer | 类目级别：1、2、3 | 范围 1–3；例 `1` |
| `endDate` |  | string | 结束日期，yyyy-MM-dd 格式，默认与开始日期相同 | 例 `2026-05-27` |
| `pageNo` |  | integer | Page number, starting from 1 | 范围 1–10000；例 `1` |
| `pageSize` |  | integer | Page size | 范围 1–200；例 `20` |
| `categoryId` | ✅ | integer | 类目ID | 例 `100001` |
| `startDate` | ✅ | string | 开始日期，yyyy-MM-dd 格式 | 例 `2025-05-27` |

调用示例（占位值按需求替换）：`{"name":"queryshopeecattrend","params":{"categoryId":100001,"level":1,"site":"tw","startDate":"2025-05-27"}}`

#### Shopee-类目长期趋势 · `queryshopeecategorytrendoverview`

按月 / 季 / 年颗粒度查询类目长期趋势，支持多站点对比、产品类型与所在地筛选。单次基价：约 1 青虎积分。

线上说明：通过类目ID查询该类目的历史趋势概览数据。入参 categoryId 和 level 由类目查询接口（`queryshopeecatdata` 或 queryshopeelevel1/2/3categories）返回。支持按月（granularity=month）、季度（granularity=quarter）、年（granularity=year）颗粒度统计。支持多站点同时查询（sites 参数传入多个站点编码）。支持产品类型筛选（productType）和商品所在地筛选（borderType）。相比 `queryshopeecattrend`（按天返回），该接口数据经过聚合，更适合长期趋势分析。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `catId` | ✅ | integer | 类目ID | 例 `100001` |
| `level` | ✅ | integer | 类目级别：1、2、3 | 例 `1` |
| `endDate` | ✅ | string | 查看数据范围结束时间，yyyy-MM-dd 格式 | 例 `2026-06-26` |
| `granularity` | ✅ | integer | 数据统计颗粒度：1=自然月 2=自然季度 3=年 | 例 `1` |
| `sites` | ✅ | string[] | 站点列表（支持多选） | 例 `['tw', 'my']` |
| `location` |  | integer | 商品所在地：0=全部 1=本地 2=跨境，不传默认查全部 | 例 `0` |
| `startDate` | ✅ | string | 查看数据范围开始时间，yyyy-MM-dd 格式 | 例 `2026-01-01` |
| `productType` |  | integer | 产品类型：0=全部 1=虾皮优选 2=虾皮商城 3=其他，不传默认查全部 | 例 `0` |

调用示例（占位值按需求替换）：`{"name":"queryshopeecategorytrendoverview","params":{"catId":100001,"endDate":"2026-06-26","granularity":1,"level":1,"sites":["tw","my"],"startDate":"2026-01-01"}}`

#### Shopee-类目价格分布 · `queryshopeecatpricedistribute`

查询二 / 三级类目在各价格区间的销量、销售额、商品数及占比，找主流价格带。单次基价：约 1 青虎积分。

线上说明：通过类目ID查询某个站点下的最小类目的价格分布区间数据。入参 categoryId 由 `queryshopeecatdata` 或 `queryshopeesubcatdata` 返回。level 必须为 2 或 3（仅支持二级和三级类目）。返回不同价格区间的销量、销售额、商品数及占比，适用于分析类目主流价格带。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `timest` | ✅ | string | 查询账期，yyyy-MM-dd 格式，只能选某一天 | 例 `2026-05-26` |
| `level` | ✅ | integer | 类目级别：2、3 | 范围 2–3；例 `2` |
| `categoryId` | ✅ | integer | 类目ID | 例 `100001` |

调用示例（占位值按需求替换）：`{"name":"queryshopeecatpricedistribute","params":{"categoryId":100001,"level":2,"site":"tw","timest":"2026-05-26"}}`

### 热搜词

#### Shopee-热搜词库筛选 · `queryshopeeworddata`

从 Shopee 热搜词库（T+1）按类目、商品所在地、30 天销量、推荐出价等条件筛选关键词。单次基价：约 1 青虎积分。

线上说明：提供 Shopee 离线（T+1更新）库的热搜词数据。支持按类目（categoryId+level）、商品所在地（borderType）、销量范围（sales30dayMin/Max）、推荐出价范围（bidMin/Max）等条件筛选。入参 categoryId 和 level 由类目查询接口返回。返回的热搜词ID（word_id）可作为入参传递给 `queryshopeewordtrend`、`queryshopeeworditemlist`。返回的关键词名称（keyword）可作为入参传递给 `queryshopeeworddetailbatch`。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `timest` | ✅ | string | 查询账期，yyyy-MM-dd 格式，只能选某一天 | 例 `2026-05-26` |
| `level` |  | integer | 类目级别：1=一级类目, 2=二级类目, 3=三级类目 | 范围 1–3；例 `1` |
| `categoryLocation` |  | integer | 产品地址：1=本土, 2=跨境, 0=全部 | 例 `0` |
| `pageSize` |  | integer | 每页条数 | 范围 1–100；例 `10` |
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `sortType` |  | integer | 列表排序：1=近30天销量, 2=推荐出价, 3=搜索指数, 4=产品总数 | 例 `1` |
| `pageNo` |  | integer | 当前页码 | 最小 1；例 `1` |
| `categoryId` |  | integer | 类目ID | 例 `2932` |

其他选填：`itemCountMax`、`recPriceMin`、`sales30dayMin`、`sales30dayMax`、`recPriceMax`、`itemCountMin`（含义以 `describe` 返回为准）。

调用示例（占位值按需求替换）：`{"name":"queryshopeeworddata","params":{"site":"tw","timest":"2026-05-26"}}`

#### Shopee-热搜词榜单 · `queryshopeewordranking`

按类目查询 Shopee 热搜词热销榜 / 飙升榜（日 / 周 / 月榜）。单次基价：约 1 青虎积分。

线上说明：通过类目ID查询热搜词榜单数据。支持热销榜（sortField=1，按周期销量降序）和飙升榜（sortField=2，按周期销量增长率降序）。支持天榜（period=1）、周榜（period=2）、月榜（period=3）三种周期。入参 categoryId 和 level 由类目查询接口返回。返回的热搜词ID（word_id）可作为入参传递给 `queryshopeewordtrend`、`queryshopeeworditemlist`。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `date` | ✅ | string | 榜单日期，yyyy-MM-dd 格式 | 例 `2026-05-26` |
| `borderType` |  | integer | 榜单类型：0=总榜单, 1=跨境榜单, 2=本土榜单 | 范围 0–2；例 `0` |
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `period` | ✅ | integer | 榜单周期：1=天榜, 2=周榜, 3=月榜 | 范围 1–3；例 `3` |
| `level` | ✅ | integer | 类目级别：1=一级类目, 2=二级类目, 3=三级类目 | 范围 1–3；例 `1` |
| `pageNo` |  | integer | 当前页码，从1开始，最大100000 | 范围 1–100000；例 `1` |
| `sortField` | ✅ | integer | 榜单排序字段：1=热销榜, 2=飙升榜 | 范围 1–2；例 `1` |
| `pageSize` |  | integer | 每页条数，最大10 | 范围 1–10；例 `10` |
| `categoryId` | ✅ | integer | 类目ID | 例 `2932` |

调用示例（占位值按需求替换）：`{"name":"queryshopeewordranking","params":{"categoryId":2932,"date":"2026-05-26","level":1,"period":3,"site":"tw","sortField":1}}`

#### Shopee-热搜词详情 · `queryshopeeworddetailbatch`

按关键词批量查询 Shopee 热搜词的销量、销售额、搜索指数、所属类目等（单次最多 10 个）。单次基价：约 1 青虎积分。

线上说明：通过关键词名称批量获取热搜词详情数据。入参 keywords 由 `queryshopeeworddata`、`queryshopeewordranking` 等接口返回。单次最多可传10个关键词，多个使用英文逗号分隔。返回每个关键词的销量、销售额、搜索指数、类目信息等完整统计数据。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `site` | ✅ | string | 站点名称，如 tw（台湾）、id（印度尼西亚）等 | 例 `tw` |
| `timest` | ✅ | string | 查询账期，yyyy-MM-dd 格式 | 例 `2026-05-26` |
| `words` | ✅ | string | 关键词名称，多个用英文逗号分隔，最多10个 | 例 `连衣裙,短裤,T恤` |
| `siteEnum` |  | string | Shopee 站点：台湾(tw)、印尼(id)、马来(my)、泰国(th)、新加坡(sg)、越南(vn)、巴西(br)、菲律宾(ph) | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br` |

调用示例（占位值按需求替换）：`{"name":"queryshopeeworddetailbatch","params":{"site":"tw","timest":"2026-05-26","words":"连衣裙,短裤,T恤"}}`

#### Shopee-热搜词趋势 · `queryshopeewordtrend`

按热搜词 ID 查询近 30 天每天的销量、销售额、搜索指数趋势，支持模糊与精准搜索。单次基价：以实际扣费为准。

线上说明：通过热搜词ID查询热搜词历史趋势快照，最多支持过去30天。入参 wordId 由 `queryshopeeworddata`、`queryshopeewordranking` 等接口返回。支持模糊搜索（isFuzzy=true：查找相似词名的聚合趋势）和精准搜索（isFuzzy=false：单个词的精确趋势）。返回该热搜词每天的销量、销售额、搜索指数等指标。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `endDate` | ✅ | string | 结束日期，yyyy-MM-dd 格式 | 例 `2026-05-26` |
| `pageNo` |  | integer | 当前页码，从1开始，最大100000 | 范围 1–100000；例 `1` |
| `pageSize` |  | integer | 每页条数，最大10 | 范围 1–10；例 `10` |
| `hotWordId` | ✅ | integer | 关键词ID | 例 `123456` |
| `startDate` | ✅ | string | 开始日期，yyyy-MM-dd 格式 | 例 `2026-04-26` |

调用示例（占位值按需求替换）：`{"name":"queryshopeewordtrend","params":{"endDate":"2026-05-26","hotWordId":123456,"site":"tw","startDate":"2026-04-26"}}`

#### Shopee-热搜词热销商品 · `queryshopeeworditemlist`

按热搜词 ID 查询该词下的热销商品列表。单次基价：约 1 青虎积分。

线上说明：通过热搜词ID查询已收录该热搜词下的热销商品列表。入参 wordId 由 `queryshopeeworddata`、`queryshopeewordranking` 等接口返回。返回的商品ID（item_id）可作为入参传递给 `queryshopeeitemtrend`、`queryshopeeitemdetailbatch`、`queryshopeeitemhotword`。注：该接口并非实时接口，可能和实际热搜词的商品数有差距。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `site` | ✅ | string | 站点名称，如 tw（台湾）、id（印度尼西亚）等 | 例 `tw` |
| `timest` | ✅ | string | 查询账期，yyyy-MM-dd 格式 | 例 `2026-05-26` |
| `hotWordId` | ✅ | integer | 热搜词ID | 最小 1；例 `12345` |
| `siteEnum` |  | string | Shopee 站点：台湾(tw)、印尼(id)、马来(my)、泰国(th)、新加坡(sg)、越南(vn)、巴西(br)、菲律宾(ph) | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br` |

调用示例（占位值按需求替换）：`{"name":"queryshopeeworditemlist","params":{"hotWordId":12345,"site":"tw","timest":"2026-05-26"}}`

#### Shopee-商品引流词分析 · `queryshopeeitemhotword`

按商品 ID 查询近 30 天的引流词（搜什么词进来的），或推荐同类目热词。单次基价：约 1 青虎积分。

线上说明：通过商品ID获取商品最近30天的引流词数据以及推荐同类目热词。入参 itemIds 由 `queryshopeeitemranking`、`queryshopeeshopitemlist` 等接口返回。type=1：查询该商品关联的引流词（搜索该词进入商品页面的关键词）。type=2：推荐同类目热词（该商品最小子类目下近30天销量TOP100商品的引流词）。单次最多可传10个商品ID，多个使用英文逗号分隔。

| 参数 | 必填 | 类型 | 说明 | 取值 |
|---|---|---|---|---|
| `site` | ✅ | string | 站点名称 | 可选 `tw` / `my` / `id` / `th` / `ph` / `sg` / `vn` / `br`；例 `tw` |
| `timest` | ✅ | string | 查询账期，yyyy-MM-dd 格式，只能选某一天 | 例 `2026-05-26` |
| `itemIds` | ✅ | string | 商品ID，多个使用英文逗号分隔，最多10个 | 例 `1234567890,1234567891` |
| `type` | ✅ | integer | 榜单类型：1=引流词、2=同类目热词 | 范围 1–2；例 `1` |

调用示例（占位值按需求替换）：`{"name":"queryshopeeitemhotword","params":{"itemIds":"1234567890,1234567891","site":"tw","timest":"2026-05-26","type":1}}`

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

- 本技能负责 Shopee 上表列出的 16 个数据工具。用户要的数据超出这些工具的返回范围时，用同系列技能补齐，**不要用名字相近的工具凑合，也不要改用浏览器抓网页**。
- 要做完整分析（选品决策、竞品拆解、蓝海挖掘、内容运营等多步编排）时，转交同系列场景技能：「Shopee-选品决策专家 | 青虎AI」（`qinghu-shopee-decision`）、「Shopee-类目蓝海挖掘专家 | 青虎AI」（`qinghu-shopee-category-bluesea`）、「Shopee-爆款截流跟卖大师 | 青虎AI」（`qinghu-shopee-hot-intercept`）、「Shopee-跨站点拓客专家 | 青虎AI」（`qinghu-shopee-cross-site`）。
- 同系列数据技能：「Shopee-商品与店铺数据 | 青虎AI」（`qinghu-shopee-product-data`）、「Shopee-品牌数据 | 青虎AI」（`qinghu-shopee-brand-data`）。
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
