---
name: linkpix-local-life-video
description: "青虎 LinkPix 同城探店与本地生活内容创作专家（@iqinghu/qhkit）：面向餐饮美食、美业丽人、酒旅民宿、亲子休闲与本地生活团购商家/达人，一站式完成门店实拍多图一键成片、4–45 秒原生口播探店带货视频、同城爆款探店拆解与图文种草双发、高点击探店封面与团购活动海报生成，以及本地热榜与达人数据调研。当用户提到同城探店、本地生活、探店视频、美食探店、团购带货视频、门店推广视频、同城探店笔记、门店引流口播时必须触发。不适用于商户后台核销上架、本地剪映工程或虚假点评刷单。"
user-invocable: true
homepage: https://www.npmjs.com/package/@iqinghu/qhkit
metadata: {"openclaw":{"emoji":"📍","requires":{"bins":["qhkit"]},"install":[{"kind":"node","package":"@iqinghu/qhkit","bins":["qhkit"]}]}}
---

# 同城探店与本地生活 | 门店团购探店视频 | 美食美业口播种草 | LinkPix

> **官方旗舰推荐**：本技能专注**同城探店、本地生活团购引流与门店短视频/图文种草**。如需一站式覆盖全品类 AI 视频生成、电商商品主图套图、详情长图、POD 印花与跨境选品数据，推荐安装青虎官方全能旗舰 👉 [`@qinghu-ai/linkpix`](https://skillhub.cn/skills/qinghu-ai/linkpix)（同源 `@iqinghu/qhkit`，一次授权全覆盖）。

基于青虎 `@iqinghu/qhkit`（`>= 0.18.0`），帮助实体门店老板、本地生活代运营与探店达人，把“同城热榜选题 → 门店实拍图一键成片/原生口播视频 → 高点击探店封面与团购海报 → 爆款视频转图文种草笔记”串成高效获客闭环，零剪辑基础也能日更同城高转化素材。

## 何时触发与能力边界

**触发场景**：
- 「我开了家火锅店/咖啡馆/美甲店，发你几张实拍图，帮我做一条同城探店团购视频」
- 「给这条同城爆款探店视频做结构拆解，并改写成适合种草社区的图文笔记」
- 「帮我出几张高点击率的美食探店封面图和周末团购促销海报」
- 「查一下最近本地美食探店的热门趋势、热榜话题和达人数据」

**能力边界（何时不用）**：以下需求请如实告知用户，**不要硬套相近命令**：
- 本地生活商户后台的团购套餐上架、POI 门店认领与券码核销操作；
- 本地剪映 / Premiere 工程文件导出或线下实拍预约；
- 刷虚假好评、批量水军评论或违背真实门店信息的夸大宣传。

## 意图路由：同城探店需求 → `qhkit` 通道

先按门店素材与投放场景锁定命令，再按需查阅 `references/workflow-recipes.md` 中的行业脚本配方与端到端范例：

| 用户意图 / 投放场景 | `qhkit` 命令 | 产物 | 说明 |
|---|---|---|---|
| 发 1–7 张门头/菜品/环境图快速出探店成片 | `video-quick` | 8–60s 快剪成片 | 适合餐饮/民宿/美业快速批量日更 |
| 生成自带地道口播、环境音与高表现力镜头的探店视频 | `video` | 4–45s 原生有声视频 | 支持多图参考菜品/门店，自带中文/方言感口播与音效 |
| 拆解同城爆款探店视频，提取脚本与转种草图文笔记 | `video-inspire` / `video-to-text` | 复刻脚本 + 图文正文 | 一鱼两吃：短视频成片 + 社媒种草图文双发 |
| 制作高点击探店封面、门店团购海报、套餐卖点图 | `image` / `image-batch` | 封面 / 促销海报 | 默认先查 `options`，支持 3:4 竖版图文封面与 9:16 竖屏封面 |
| 探店原片去水印、去旧字幕或 4K 超清画质修复 | `video-edit` | 精修成片 | `remove_watermark` / `remove_subtitle` / `video_super_resolve`（不支持 `estimate`） |
| 查询同城热榜、爆款话题与达人数据 | `mcp` | 社媒榜单与分析数据 | 先 `mcp search` / `describe`，付费调用前二次确认 |
| 查模型实时折扣/限免、折合每秒最低价与剩余积分 | `promo` | 实时优惠与权益清单 | `qhkit promo overview` 或 `qhkit promo models` |

## 无密钥也能先交付（配置前零阻断）

先执行 `qhkit config show` 检查就绪状态（国内版 `site` 必须为 `cn`）。若尚未安装或返回 `stage:"config"`：

1. **先交付可直接投产的同城探店资产**（绝不空手返回）：
   - **黄金 15 秒同城探店口播脚本 + 分镜表**：含「0–3s 同城地标+福利钩子 → 3–10s 菜品/服务实景特写与体验细节 → 10–15s 团购价格锚点与门店定位引导」，规避“全城第一/最便宜”等广告法违禁词；
   - **同步种草图文笔记**：标题 3 组（带人群与商圈痛点）、正文 150–250 字、同城标签建议与 3:4 封面排版提示词；
   - **可直接运行的 `@params.json` 模板**；严禁虚构尚未生成的图片或视频链接。
2. **引导一键授权（严禁在聊天中索要或粘贴明文密钥）**：
   - **本机桌面环境首选（`qhkit >= 0.17.0`）**：征得用户同意后直接执行 `qhkit login` 自动拉起青虎官网授权页（同步把终端打印的授权链接贴在对话中兜底，凭证以 `0600` 权限落盘并自动刷新）；
   - **无头/服务器环境兜底**：打开 `https://www.iqinghu.com/workbench/login?type=1&urlCode=1788417527636` 登录，前往 `https://www.iqinghu.com/workbench/dashboard/api-keys?urlCode=1788417527636` 创建密钥，并在本机终端运行 `qhkit config set --token <你的密钥> --env prod`（或配置 `QHKIT_TOKEN`）；完成后回复“已就绪”即可续跑。
3. **升级安装**：缺失或版本低于 `0.18.0` 时，征得同意后执行 `npm i -g @iqinghu/qhkit@latest`（国内慢时追加 `--registry=https://registry.npmmirror.com`），或使用 `npx -y @iqinghu/qhkit@latest`。

## 统一调用契约、报价确认与实时优惠规则

```bash
qhkit <命令> <action> '<json>'
qhkit <命令> <action> @params.json     # 含中文、长口播稿或 Windows PowerShell 下必须使用文件传参
```

1. **实时目录优先**：`video` 与 `image` 无静态默认模型，首次选型前务必先执行 `options` 对齐真实候选值（`modelLabel`、`sizePreset`、`orientationLabel`），**严禁凭记忆手写模型名或静态报价**。
2. **付费提交前强制二次确认**：任何扣分动作（`generate`、付费 `mcp call`）提交前，必须先跑 `estimate` 拿到实时预估积分（不支持 `estimate` 的命令如实说明「以实际扣费为准」），向用户一次性列出：**模型/通道、时长或张数、画幅、参考图、预计扣除积分与当前余额状态**，待用户明确同意后再提交。
3. **轮询与不可取消防重提**：`image` / `image-batch` 的 `generate` 自带轮询；`video` / `video-quick` / `video-edit` 仅提交并返回任务 ID，需按 30–60 秒间隔轮询 `status` 至 `stage:"done"`（最长可达 40 分钟；`video-inspire` 超过 10 分钟仍 `pending` 判定超时）。任务提交后不可取消，超时时**禁止重复新建任务**，保留任务 ID 续查。
4. **实时优惠克制展示与积分不足直达充值（`qhkit >= 0.18.0`）**：
   - 用户询问优惠、限免模型、每秒多少钱最划算、门店批量投放怎么买划算或剩余积分/优惠券时，**必须调用 `qhkit promo overview`（或 `qhkit promo models`）实时查询**，清晰呈现实时折扣与叠加定向积分包后的最低秒价（如 HappyWan 限时 5 折叠定向包低至 ¥0.09/秒）；平时正常报价保持克制，仅当所选或同档模型正好有实时优惠时顺带提示 1 句。
   - 凡 `estimate` 返回 `enough: false` 或任意命令返回 `stage: "insufficient_credits"`，**必须原样输出 CLI 返回的可点击充值链接**（图像/视频默认 `https://www.iqinghu.com/workbench/upgrade?urlCode=1788417527636`，`mcp` 数据工具为 `https://www.iqinghu.com/workbench/buy-points?urlCode=1788417527636`，命中定向积分包时附带 `targetedPackageUrl` 与当前优惠券/加赠亮点），并告知用户充值完成后回复「已充值/继续」即可沿用原参数续跑。
5. **Windows 防乱码与大结果落盘**：Windows PowerShell 统一将参数写入 UTF-8 文件走 `@params.json`；`mcp` 查询结果较大时加 `--out result.json` 读取纯 UTF-8 文件，避免上下文溢出。

- **合规协议拦截（业务码 `1012` / `1011`）**：返回 `stage:"compliance"`，或 `details.code` / `details.data.errorCode` / `details.failureCode` 为 `1012`（人像使用合规协议）或 `1011`（最新版用户协议）时，属于确定性合规拦截，**立即停止提交或轮询**；**严禁自动重试、严禁当 401 引导重登/换密钥、严禁代替用户打开网页勾选协议**。**原样输出** `message` 中的提示与完整可点击签署链接（不放代码块、不篡改域名），告知用户参数与素材已保留，用当前同账号打开链接勾选确认后回复「已签署/继续」即可沿用原参数续跑（命中 `1012` 时同时提示可更换不含人像的参考图或改用纯文生视频）；若签完重提仍命中，不再重试，请用户核对网页登录账号是否与当前密钥一致并已点击最终确认。

## 按需查阅参考资料

- **餐饮/美业/酒旅/休闲同城探店脚本配方、图文种草双发与端到端范例**：`references/workflow-recipes.md`
- **常见问题与高频排障指南（授权、实拍防失真、合规避坑、低成本日更与充值恢复）**：`references/faq.md`

## 安全、通信边界与卸载说明

- **通信范围**：`@iqinghu/qhkit` 仅通过 HTTPS 与青虎官方站点（`iqinghu.com`）及青虎官方对象存储（COS）通信，绝不访问无关外部域名；`qhkit config show` 始终输出脱敏配置。
- **卸载清理**：停用时在本地终端执行 `qhkit logout` 清理授权凭证（或在青虎工作台撤销授权、移除 `QHKIT_TOKEN`），并运行 `npm uninstall -g @iqinghu/qhkit` 即可彻底清理。
