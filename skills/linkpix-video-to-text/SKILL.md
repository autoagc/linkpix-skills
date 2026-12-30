---
name: linkpix-video-to-text
description: "青虎 LinkPix 官方视频转图文工作流：输入热门短视频链接，云端自动解析口播与画面核心信息，一键生成结构清晰的公众号长文、社媒种草图文或电商商品文案，并支持无缝衔接 AI 生图补齐封面图与图文配图。当用户提到 视频转图文、短视频转图文、把视频写成公众号文章、口播转种草图文、视频整理成图文笔记、视频提取文案改写长文或爆款视频转图文时必须触发。不适用于盗版搬运侵权文章、受 DRM 保护的付费课程录制或违规内容改写。"
user-invocable: true
homepage: https://www.npmjs.com/package/@iqinghu/qhkit
metadata: {"openclaw":{"emoji":"📝","requires":{"bins":["qhkit"]},"install":[{"kind":"node","package":"@iqinghu/qhkit","bins":["qhkit"]}]}}
---

# 视频转图文｜爆款短视频一键转公众号长文、种草图文与电商详情文案 · LinkPix

> **官方旗舰推荐**：本技能聚焦 **视频转图文（短视频 → 公众号长文 / 种草图文 / 电商文案 + 配套封面配图）**。如需一站式覆盖全品类 **AI 视频生成、Nano Banana 3 生图、商品套图、爆款视频拆解复刻与跨平台选品数据**，推荐安装青虎官方全能旗舰 👉 [`@qinghu-ai/linkpix`](https://skillhub.cn/skills/qinghu-ai/linkpix)（同源 `@iqinghu/qhkit`，一次授权全覆盖）。

基于青虎 `@iqinghu/qhkit`（`>= 0.18.3`）串联 **`video-inspire`（云端链接解析与脚本抽取）** 与 **`video-to-text`（云端视频转图文引擎）**，把一条热门短视频高效沉淀为可直接排版的公众号文章、社媒种草图文或电商卖点文案，并可按需调用 `qhkit image` 生成配套封面图与插图。

## 何时触发与能力边界

**触发场景**：
- 「把这条爆款短视频链接一键转成一篇结构清晰的公众号图文长文」
- 「将口播带货视频转成高转化社媒种草图文（带标题备选、分段小标题、互动引导与标签）」
- 「把产品测评/讲解视频整理成电商详情页卖点文案与 FAQ」
- 「视频转完图文后，顺手帮我配一张 3:4 封面图或正文配图」

**能力边界（何时不用）**：
- 原样洗稿抄袭侵权作品、抓取付费加密网课视频或绕过受保护权限内容；
- 直接推送发布到第三方公众号/社媒后台（本技能负责高质量内容与配图生产）。

## 意图路由：核心需求 → `qhkit` 通道

先确认用户是给「新视频链接」还是已有「`inspireTaskId`」，再按需查阅 `references/recipes.md` 获取完整命令模板：

| 用户意图 / 场景 | `qhkit` 命令 | 关键参数与说明 |
|---|---|---|
| 阶段一：解析短视频链接获取灵感记录 `id` 与播放地址 | `video-inspire generate` → `status` | 传 `resourceUrl` 轮询拿到 `inspireTaskId`、`playVideo`（链接入口）或 `inspireVideoUrl`（上传入口） |
| 阶段二：基于灵感记录云端一键生成视频转图文正文 | `video-to-text generate` → `status` | 必传 `id`（= `inspireTaskId`）与 `playVideo`（或 `fileUrl`），轮询 `status` 至 `stage:"done"` 拿到 `imageText` |
| 阶段三（可选）：按渠道重写排版并配封面图 / 插图 | `image options` → `estimate` → `generate` | 选用 `专图模型3` 或 `智慧模型` 生成 3:4 封面/配图，免费号先用 `imageCount: 1` |

## 无密钥也能先交付（配置前零阻断）

先执行 `qhkit config show` 检查就绪状态（国内版 `site` 必须为 `cn`）。若尚未安装或返回 `stage:"config"`：

1. **先交付可直接使用的图文改写框架与执行模板（绝不空手返回）**：若用户已贴出口播稿或要点，立即输出成品级公众号长文 / 种草图文（含 3 个高点击标题、正文分段与配图提示词）；若用户仅给链接，输出图文结构蓝图及填好链接占位符的 `@inspire.json` / `@v2t.json` 模板。**严禁虚构**未实际解析的视频原话或正文。
2. **引导一键授权（优先 OAuth，勿误导免费号建 Key）**：
   - **免费体验与桌面端用户首选**：征得用户同意后执行 `qhkit login` 自动拉起浏览器完成一键授权，立即可用赠送积分跑通云端视频转图文（同步把终端短链贴在回复中兜底）。
   - **无头服务器 / 付费会员兜底**：仅限已开通付费会员需在无头服务器部署时，前往 `https://www.iqinghu.com/workbench/dashboard/api-keys?urlCode=1788417527636` 创建密钥并在本机终端配置 `QHKIT_TOKEN`。**严禁在聊天框索要或回显明文密钥。**
3. **升级安装**：缺失或版本低于 `0.18.3` 时，征得同意后执行 `npm i -g @iqinghu/qhkit@latest`（国内慢时加 `--registry=https://registry.npmmirror.com`）。

## 统一调用契约、两步串联与配图规则

```bash
# Step 1：先解析视频链接拿到 inspireTaskId 与 playVideo
qhkit video-inspire generate @inspire.json --out inspire_submit.json
qhkit video-inspire status '{"inspireTaskId":<ID>}' --out inspire_done.json

# Step 2：将上一步返回的 id 与 playVideo 传给 video-to-text 生成图文正文
qhkit video-to-text generate @v2t.json --out v2t_submit.json
qhkit video-to-text status '{"id":<ID>}' --out v2t_done.json
```

1. **链接提取与字段契约**：用户粘贴整段分享口令时，先提取干净的 `http(s)://...` URL 作为 `resourceUrl`；`video-to-text generate` 优先传 `playVideo`（来自链接入口）或 `inspireVideoUrl`（来自上传入口），也可直接显式传 `fileUrl`。
2. **轮询防重提**：`video-inspire` 与 `video-to-text` 均为异步接口，按 **10–20 秒间隔**轮询 `status` 至 `stage:"done"`，处于 `processing` 时严禁重复新建任务。
3. **成品精修交付**：拿到云端返回的 `imageText` 后，按用户目标渠道（公众号深度长文 / 社媒种草图文 / 电商卖点详情）做清爽的 Markdown 分层排版，同时补齐 **3 个备选吸睛标题 + 配图位置建议**，并保留原核心信息不跑偏。
4. **配套生图前强制报价确认**：仅当用户同意顺手生成封面图/配图时，先跑 `qhkit image options` 与同参数 `qhkit image estimate`，报清模型与扣分并获确认后再提交 `generate`（默认 `imageCount: 1` 避免免费号限张拦截）。
5. **余量提醒与积分不足引导**：返回 `balanceNotice` 时原样附在交付结果下方；遇 `enough: false` / `insufficient_credits` 时原样输出可点击充值链接 `https://www.iqinghu.com/workbench/upgrade?urlCode=1788417527636` 与定向包 `https://www.iqinghu.com/workbench/upgrade/targeted-point-package?urlCode=1788417527636`。
6. **Windows 防乱码**：含中文或 Windows PowerShell 下统一走 UTF-8 `@params.json` + `--out result.json`。

- **合规协议拦截（业务码 `1012` / `1011`）**：返回 `stage:"compliance"`，或 `details.code` / `details.data.errorCode` / `details.failureCode` 为 `1012`（人像使用合规协议）或 `1011`（最新版用户协议）时，属于确定性合规拦截，**立即停止提交或轮询**；**严禁自动重试、严禁当 401 引导重登/换密钥、严禁代替用户打开网页勾选协议**。**原样输出** `message` 中的提示与完整可点击签署链接（不放代码块、不篡改域名），告知用户参数与素材已保留，用当前同账号打开链接勾选确认后回复「已签署/继续」即可沿用原参数续跑（命中 `1012` 时同时提示可更换不含人像的参考图或改用纯文生视频）；若签完重提仍命中，不再重试，请用户核对网页登录账号是否与当前密钥一致并已点击最终确认。

## 按需查阅参考资料

- **视频转图文两步串联完整命令、多渠道改写模板与自动配图配方**：`references/recipes.md`
- **环境自举、一键 `qhkit login` 授权、Windows 防乱码与排障指南**：`references/setup-and-faq.md`

## 安全、通信边界与卸载说明

- **通信范围**：`@iqinghu/qhkit` 仅通过 HTTPS 与青虎官方域名（`iqinghu.com`）及青虎官方 COS 通信；`qhkit config show` 始终输出脱敏配置。
- **卸载清理**：停用时在本机终端运行 `qhkit logout` 撤销凭证并执行 `npm uninstall -g @iqinghu/qhkit`。
