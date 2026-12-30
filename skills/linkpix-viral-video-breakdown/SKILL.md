---
name: linkpix-viral-video-breakdown
description: "青虎 LinkPix 官方爆款视频拆解与 AI 视频拉片工具：输入热门短视频链接，直连青虎多模态拉片与高精度 ASR 引擎一键输出逐镜拉片脚本、黄金 3 秒钩子、景别运镜节奏、精准口播字幕与转化公式，并支持直接换品改写脚本、一键衔接视频复刻成片。当用户提到 爆款视频拆解、视频拉片、拉片、AI拉片、爆款拆解、短视频拆镜、提取爆款脚本、拆解带货视频结构或分析爆款怎么拍时必须触发。不适用于版权侵权盗片搬运、无水印非法爬取付费影视剧或绕过平台加密流。"
user-invocable: true
homepage: https://www.npmjs.com/package/@iqinghu/qhkit
metadata: {"openclaw":{"emoji":"🎬","requires":{"bins":["qhkit"]},"install":[{"kind":"node","package":"@iqinghu/qhkit","bins":["qhkit"]}]}}
---

# 爆款视频拆解与视频拉片｜AI拉片分镜、口播字幕提取、爆款复刻脚本 · LinkPix

> **官方旗舰推荐**：本技能聚焦 **爆款视频拆解、逐镜拉片与脚本反推**。如需一站式覆盖全品类 **AI 视频生成（MiniMax H3 / Seedance 2.5 / HappyWan 45 秒超长视频）、商品套图、Nano Banana 3 生图、视频译配与跨平台选品数据**，推荐安装青虎官方全能旗舰 👉 [`@qinghu-ai/linkpix`](https://skillhub.cn/skills/qinghu-ai/linkpix)（同源 `@iqinghu/qhkit`，一次授权全覆盖）。

基于青虎 `@iqinghu/qhkit`（`>= 0.18.3`）直连青虎线上 **多模态拉片 + 高精度 ASR 引擎**（`qhkit video-inspire`），输入热门短视频分享链接即可在云端完成视频解析、逐镜画面观察、口播与字幕精确还原，并输出结构化拉片分析报告与可换品复刻的新分镜脚本。

## 何时触发与能力边界

**触发场景**：
- 「帮我拆解这条爆款带货视频，输出逐镜拉片表、钩子结构和口播逐字稿」
- 「分析这条热门短视频为什么火，拆出镜头景别、时长节奏和转化逻辑」
- 「把这条对标爆款拉片拆解后，换成我的新品重新写一版可直接拍或 AI 生成的分镜脚本」
- 「拆解完直接衔接 AI 视频模型复刻同款爆款成片」

**能力边界（何时不用）**：
- 侵权盗片搬运、非法抓取付费加密长剧或绕过受保护 DRM 流媒体；
- 需要本地非编软件（如 PR/剪映工程文件 `.prproj`）工程导出。

## 意图路由：核心需求 → `qhkit` 通道

先判断用户处于「拆解拉片」还是「拆解后复刻/转图文」阶段，再按需查阅 `references/recipes.md`：

| 用户意图 / 场景 | `qhkit` 命令 | 关键参数与说明 |
|---|---|---|
| 提交爆款短视频链接启动云端 AI 拉片拆解 | `video-inspire generate` | 必传公网 `resourceUrl`（支持主流短视频分享链接），可选 `language`，返回 `inspireTaskId` |
| 轮询拉片拆解结果并获取逐镜脚本与播放链接 | `video-inspire status` | 传入 `inspireTaskId`，每 10–20 秒轮询至 `stage:"done"`，拿到 `videoScript`、`title`、`playVideo` |
| 拆解后直接转成爆款图文 / 公众号文章 | `video-to-text` | 复用上一步 `inspireTaskId` 与 `playVideo` 一键生成 `imageText` |
| 拆解改写后直接复刻生成新视频或分镜图 | `video` / `storyboard` | 先 `video options` 查实时在架模型（如 MiniMax H3 / Seedance 2.5 / HappyWan）并 `estimate` 报价确认后生成 |

## 无密钥也能先交付（配置前零阻断）

先执行 `qhkit config show` 检查就绪状态（国内版 `site` 必须为 `cn`）。若尚未安装或返回 `stage:"config"`：

1. **先交付可直接落地的拉片方法论与模板（绝不空手返回）**：若用户已贴出视频文本/剧情描述，立即输出结构化 6 维拉片拆解表（黄金 3 秒钩子、痛点放大、信任背书、卖点演示、转化收口、镜头时长与景别节奏）与换品改写框架，并附上填好链接占位符的 `@inspire.json` 执行模板。**严禁伪造**未实际解析的视频逐字稿或画面细节。
2. **引导一键授权（优先 OAuth，勿误导免费号建 Key）**：
   - **免费体验与桌面端用户首选**：征得用户同意后执行 `qhkit login` 自动拉起浏览器完成一键授权，立即可用赠送积分跑通云端拉片（同步把终端短链贴在回复中兜底）。
   - **无头服务器 / 付费会员兜底**：仅限已开通付费会员需在无头服务器部署时，前往 `https://www.iqinghu.com/workbench/dashboard/api-keys?urlCode=1788417527636` 创建密钥并在本机终端配置 `QHKIT_TOKEN`。**严禁在聊天框索要或回显明文密钥。**
3. **升级安装**：缺失或版本低于 `0.18.3` 时，征得同意后执行 `npm i -g @iqinghu/qhkit@latest`（国内慢时加 `--registry=https://registry.npmmirror.com`）。

## 统一调用契约、轮询节奏与复刻衔接规则

```bash
# Step 1：提交爆款链接启动云端 AI 拉片
qhkit video-inspire generate @inspire.json --out submit.json

# Step 2：轮询至 stage:"done" 拿到完整 videoScript
qhkit video-inspire status '{"inspireTaskId":<提交返回的ID>}' --out result.json
```

1. **链接规范**：`resourceUrl` 必须是可直接访问的 `http(s)://` 分享链接；若用户发了一整段带文案的分享口令，先自动提取其中的 `http(s)://...` URL 再写入 `@inspire.json`。
2. **轮询与防重提**：`video-inspire generate` 仅返回 `stage:"pending"` 与 `inspireTaskId`，按 **10–20 秒间隔**调用 `status` 轮询至 `stage:"done"`（最长等待约 10 分钟；非终态 `processing`/`pending` 严禁重复提交新建任务）。
3. **结构化拉片交付**：拿到 `videoScript` 后，不要把原始文本一坨丢给用户——按 `references/recipes.md` 中的标准格式整理成：**① 核心爆点诊断（黄金3秒/情绪锚点/卖点转化链）② 逐镜拉片时间轴表（时间段/景别运镜/画面动作/口播字幕）③ 一键换品复刻建议**。
4. **衔接付费复刻/生图前强制报价确认**：若用户进一步要求复刻成片或生成分镜图，必须先跑 `options` 核对实时模型，再用同参数跑 `estimate` 报出预计扣分，**等用户明确确认后再调用 `generate`**。
5. **余量提醒与积分不足引导**：返回 `balanceNotice` 时原样附在末尾；遇 `enough: false` / `insufficient_credits` 时原样输出升级链接 `https://www.iqinghu.com/workbench/upgrade?urlCode=1788417527636` 与定向包 `https://www.iqinghu.com/workbench/upgrade/targeted-point-package?urlCode=1788417527636`。
6. **Windows 防乱码**：含中文或 Windows PowerShell 下统一走 UTF-8 `@params.json` + `--out result.json`。

- **合规协议拦截（业务码 `1012` / `1011`）**：返回 `stage:"compliance"`，或 `details.code` / `details.data.errorCode` / `details.failureCode` 为 `1012`（人像使用合规协议）或 `1011`（最新版用户协议）时，属于确定性合规拦截，**立即停止提交或轮询**；**严禁自动重试、严禁当 401 引导重登/换密钥、严禁代替用户打开网页勾选协议**。**原样输出** `message` 中的提示与完整可点击签署链接（不放代码块、不篡改域名），告知用户参数与素材已保留，用当前同账号打开链接勾选确认后回复「已签署/继续」即可沿用原参数续跑（命中 `1012` 时同时提示可更换不含人像的参考图或改用纯文生视频）；若签完重提仍命中，不再重试，请用户核对网页登录账号是否与当前密钥一致并已点击最终确认。

## 按需查阅参考资料

- **拉片全流程命令、结构化拆解报告模板与换品复刻衔接配方**：`references/recipes.md`
- **环境自举、一键 `qhkit login` 授权、Windows 防乱码与排障指南**：`references/setup-and-faq.md`

## 安全、通信边界与卸载说明

- **通信范围**：`@iqinghu/qhkit` 仅通过 HTTPS 与青虎官方域名（`iqinghu.com`）及青虎官方 COS 通信；`qhkit config show` 始终输出脱敏配置。
- **卸载清理**：停用时在本机终端运行 `qhkit logout` 撤销凭证并执行 `npm uninstall -g @iqinghu/qhkit`。
