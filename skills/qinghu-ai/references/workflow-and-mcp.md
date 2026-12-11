# AI 工作流（workflow）与电商数据工具（mcp）详细参考

## 1. `workflow` — 青虎工作台「AI 应用」

```bash
qhkit workflow list                                  # 线上目录：名称/code/id/目录价/计费方式
qhkit workflow options  '{"workflow":"电影质感TVC广告大片"}'  # 该应用表单字段（中文字段名、必填、可选项）
qhkit workflow benefit  '{"workflow":"wf_001"}'       # 订阅与免费次数
qhkit workflow estimate @params.json
qhkit workflow generate @params.json
qhkit workflow status   '{"logId":"75141"}'
qhkit workflow stop     '{"logId":"75141"}'
```

- **应用定位**：`workflow` 接收应用名 / `code` / `id`（容忍全半角括号与首尾空格）；对不上用 `list` 返回的 `code`。
- **定时任务提示**：`supportsSchedule: true` 表示应用支持工作台定时/周期执行，CLI 仅支持一次性提交，需定时时引导至工作台配置。
- **漏传检查**：`options` 不传 `workflow` 会返回 `stage:"list"` 全量目录而不报错，看到 `stage:"list"` 需补传 `workflow` 重查。
- **字段填充**：`fields` 的键必须与 `options` 返回的中文字段名 `label` 逐字一致，建议用 `@params.json` 传参防转义。
- **媒体与音频字段**：图片、视频及**音频字段**（如仿拍类「声音」，实测 `.mp3` 通过）均可直接传本地路径自动上传；若真报不支持的文件类型，请用户改用已上传链接，不要反复重试。选择类字段填中文选项名。
- **严格校验**：单值字段传多个值、数组超 `maxCount`、文本超 `maxlength`、不匹配 `pattern` 都会在提交前报错，不会静默截断——先看 `options` 的 `isArray` / `maxCount`。
- **轮询与 `logIdUncertain`**：只提交不阻塞，返回 `logId`，每 15 秒轮询一次（最长约 40 分钟）。若返回 `logIdUncertain: true`，说明兜底取了最新一条任务，查 `status` 时须核对 `createTime` 是否吻合本次提交，对不上则去工作台「AI 应用 - 任务」确认，避免错交旧产物。
- **产物与扣费**：`videos`/`primaryVideo`（视频）、`images`（图片）、`files`（xlsx 等数据表）、`texts`（分析结论/文案，**勿漏看**）；`credits` 为实扣，`refundedCredits` 为多退部分。
- **订阅拦截**：多为订阅制应用，未订阅且免费次数用完会被拦下，如实转告开通入口，不重试。

## 2. `mcp` — 青虎电商数据工具（200+ 工具，持续新增）

用户说的「青虎 MCP 工具 / 青虎数据工具 / 青虎数据接口」即本命令——**不要在宿主环境寻找或配置 MCP server**，直接用 CLI，且**绝不凭记忆编工具名**，一律现查。

### 平台与能力覆盖（以 `search` / `list` 实时结果为准）

| 平台 | 主要功能类型 |
|---|---|
| 抖音 | 达人账号与粉丝画像、视频/话题内容、评论、热搜榜、千川广告 |
| TikTok | 商品榜单与详情、达人、店铺、视频榜、评论 |
| 小红书 / B站 / 视频号 | 达人账号、笔记/视频/直播内容、评论、热搜榜 |
| 亚马逊 | 选品、ASIN 详情与价格趋势、关键词挖掘与反查、竞品、评论、市场类目 |
| Shopee / Ozon | 商品/店铺/品牌榜单、热搜词、类目与价格分布、站点数据 |
| 1688 | 以图搜货、关键词找货、商品详情 |
| 淘宝 / 京东 | 广告投放（万相台/京准通）、经营数据 |
| 通用 | 微博/百度热搜、Google 关键词趋势、AI 生成内容检测 |

### 四步调用契约

```bash
qhkit mcp search   '{"query":"<用户原话或需求>"}'              # ① 3~5 候选：name/中文名/平台/简介
qhkit mcp describe '{"names":["<name1>","<name2>"]}'          # ② 完整说明 + inputSchema + 计费（≤8个，免费）
qhkit mcp estimate '{"names":["<name>"]}'                     # ③ 单次基价（青虎积分）
qhkit mcp call     '{"name":"<name>","params":{}}'            # ④ 用户同意后调用，credits 为实扣积分
qhkit mcp list     '{"platform":"shopee","category":"店铺"}'  # 兜底：按平台/类别看全量
```

- **找工具**：`search` 直接传用户原话（CLI 自动剥离「青虎/MCP/工具」套话）。返回 `stage:"menu"` 表示需求不明确，把菜单列给用户问清再调。未指明平台且候选跨平台混排时先问清平台。候选不符时换「平台 + 对象」重搜一次 → `list` 查全量 → 仍无则如实告知暂不支持，**不用相近工具凑合，也不改用浏览器抓网页**。
- **填参数**：严格按 `describe` 的 `inputSchema` 填；本地校验失败返回 `stage:"validate"`（未扣费），按 `details.inputSchema` 修正。类目 ID 等需先用对应工具查，勿自编；`related` 列出同类后续工具。
- **计费与授权**：`billing.free:true` 免费。付费工具首次调用前，把本次要用的**全部**工具（中文名 + 用途）和 `estimate` 基价一次性列给用户，同意后本会话不再重复问；只同意部分则仅调同意的。按结果量计费工具报价说「约 X 积分起，以实际扣费为准」。实扣以 `call` 返回的 `credits` 为准，**勿引用业务数据内自带的积分字段**。单轮付费调用 ≤ 10 次；参数报错先分析再重试，勿连环试错。
- **结果处理**：小结果在 `data`；大结果返回 `large:true` + `file`（完整 JSON 路径）+ 预览——后续筛选、统计、导出均基于 `file`，**不逐行抄写、不凭预览推断全量**。记录多时整理成表格交付，回复结论先行，数字标明平台、站点与周期。
- **ERP 边界**：角色为 `ERP` 的工具（妙手/晓风/蜂鸟及 ERP 授权）需专用技能，**本技能不调用**，引导用户使用对应 ERP 技能。
- **失败处理**：转述 `message`；401 CLI 已自动重试过，先 `qhkit config show` 确认密钥再请用户检查。
