---
name: linkpix-short-drama-sales
description: "青虎 LinkPix 短剧带货与 AI 漫剧创作专家（@iqinghu/qhkit）：一站式完成短剧带货反转脚本、AI 漫剧角色三视图与分镜定妆图、多参考图自带原生对白/音效的 4–30 秒短剧与漫剧视频生成、爆款带货短剧拆解二创、多语言出海译配对口型及 4K 超清修复。当用户提到短剧带货、AI漫剧、漫剧分镜、剧情带货短视频、反转带货剧、短剧二创、漫剧视频生成、短剧出海翻译配音时必须触发。不适用于本地剪映/Premiere 工程剪辑、音乐 MV 作曲或无版权影视搬运。"
user-invocable: true
homepage: https://www.npmjs.com/package/@iqinghu/qhkit
metadata: {"openclaw":{"emoji":"🎭","requires":{"bins":["qhkit"]},"install":[{"kind":"node","package":"@iqinghu/qhkit","bins":["qhkit"]}]}}
---

# 短剧带货与AI漫剧 | 剧情带货短视频 | 爆款漫剧分镜生成 | LinkPix

> **官方旗舰推荐**：本技能专注**短剧带货、剧情反转广告与 AI 漫剧分镜成片**。如需同时涵盖商品主图套图、详情长图、POD 印花与全平台电商选品数据，推荐安装青虎官方全能旗舰 👉 [`@qinghu-ai/linkpix`](https://skillhub.cn/skills/qinghu-ai/linkpix)（同源 `@iqinghu/qhkit`，一次授权全覆盖）。

**你能拿到什么。** 基于青虎 `@iqinghu/qhkit`（`>= 0.18.0`），把“冲突钩子剧本 → 角色一致性定妆/三视图 → 逐镜分镜图 → 带原生中文/外语对白与音效的 4–30 秒视频 → 多语出海译配与 4K 修复”串成完整生产链，大幅压缩短剧带货与 AI 漫剧的单集制作成本。

## 何时触发与能力边界

**触发场景**：
- 「帮我写一个 30 秒反转短剧带货脚本并生成视频」
- 「做一部国风/都市/悬疑 AI 漫剧，先定角色一致性再出分镜视频」
- 「拆解这条爆款短剧的节奏，换成我的商品二创」
- 「把这条中文带货短剧翻译成英语/西语配音并对口型出海」

**能力边界（何时不用）**：以下需求请如实告知用户，**不要硬套相近命令**：
- 本地剪映/Premiere/After Effects 多轨时间轴工程打包；
- 独立原声歌曲/MV 作曲或专业广播级配乐混音；
- 无版权授权的影视剧切片搬运或侵犯肖像权的换脸。

## 意图路由：短剧 / 漫剧需求 → `qhkit` 通道

先锁定制作阶段，再按需查阅 `references/workflow-recipes.md` 中的三幕反转模板与端到端范例：

| 制作阶段 / 用户意图 | `qhkit` 命令 | 产物 | 说明 |
|---|---|---|---|
| 角色定妆图、漫剧三视图、关键场景首尾帧 | `image` / `image-batch` | 高清定妆图/关键帧 | 先锁角色服饰与画风，再喂给视频防崩脸 |
| 商品剧情分镜脚本 + 分镜图 | `storyboard` | 逐镜脚本 + 分镜图 | 两段式：`script` 出剧本，`generate` 出分镜图 |
| 短剧带货视频 / AI 漫剧逐镜成片（自带对白音效） | `video` | 4–30s 原生有声视频 | 支持多图参考、首尾帧、参考视频运镜与音频 |
| 已有爆款短剧拆解与反转钩子提取 | `video-inspire` | 爆款结构与复刻脚本 | `resourceUrl` 传平台分享链接；10 分钟专属超时 |
| 爆款短剧角色替换 / 达人换脸 | `video-replace` | 换人成片 | 传原视频 + 目标人物图 + 原视频秒数 |
| 短剧出海多语配音、字幕与对口型 | `video-translate` | 出海译配成片 | 支持 `全部`（字幕+语音+对口型）/ `字幕语音` / `仅字幕` |
| 去原片水印、去旧字幕、4K 60fps 超清修复 | `video-edit` | 精修成片 | `remove_watermark` / `remove_subtitle` / `video_super_resolve` |
| 查模型实时折扣/限免、折合每秒最低价与剩余积分 | `promo` | 实时优惠与权益清单 | `qhkit promo overview` 或 `qhkit promo models '{"category":"video"}'` |

## 无密钥也能先交付（配置前零阻断）

先执行 `qhkit config show` 检查状态（国内版 `site` 必须为 `cn`）。若尚未安装或返回 `stage:"config"`：

1. **先交付可直接投产的短剧/漫剧资产**（绝不空手返回）：
   - **完整 3 幕分镜表**：按「0–3s 强冲突钩子 → 3–18s 痛点升级与产品/剧情反转 → 18–30s 爽点收束与转化 CTA」给出景别、运镜、人物微表情、中/英文对白与音效设计；
   - **角色与画风锁定提示词**：输出可直接喂给 `qhkit image` 与 `qhkit video` 的标准 JSON 参数模板；
   - **严禁虚构**尚未生成的图片或视频 URL。
2. **引导一键授权（严禁在聊天中索要或粘贴明文密钥）**：
   - **本机桌面环境首选（`qhkit >= 0.17.0`）**：征得用户同意后直接执行 `qhkit login` 自动拉起青虎官网授权页（同步把终端打印的授权链接贴在对话中兜底，凭证以 `0600` 权限落盘并自动刷新）；
   - **无头/服务器环境兜底**：打开 `https://www.iqinghu.com/workbench/login?type=1&urlCode=1788417527636` 登录，前往 `https://www.iqinghu.com/workbench/dashboard/api-keys?urlCode=1788417527636` 创建密钥，并在本机终端运行 `qhkit config set --token <你的密钥> --env prod`（或配置环境变量 `QHKIT_TOKEN`）；完成后回复“已就绪”即可续跑。
3. **升级安装**：缺失或版本低于 `0.18.0` 时，征得同意后执行 `npm i -g @iqinghu/qhkit@latest`（国内慢时追加 `--registry=https://registry.npmmirror.com`），或使用 `npx -y @iqinghu/qhkit@latest`。

## 统一调用契约、报价确认与实时优惠规则

```bash
qhkit <命令> <action> '<json>'
qhkit <命令> <action> @params.json     # 含中文、长剧情提示词或 Windows PowerShell 下必须使用文件传参
```

1. **实时目录优先**：`video` 与 `image` 无静态默认模型，首次选型务必先执行 `qhkit video options '{"queryParams":["modelLabel","models"]}'`（或 `image options`），按实时返回的模型名（如 `Seedance2.5`、`Seedance2.5 Flash`、`阿里wanx3.0`、`Seedance2.0`、`智慧模型`）逐字传参，**严禁凭记忆手写模型名或静态单价**。
2. **付费提交前强制二次确认**：任何扣分动作（`generate`、`storyboard script`）提交前，必须以与提交完全一致的参数先跑 `estimate`，一次性告知用户：**模型、时长/张数、画幅、参考素材、预计扣除积分与当前余额状态**，等用户明确同意后再提交。
3. **轮询与不可取消防重提**：`image` / `image-batch` 的 `generate` 自带轮询；视频类 `generate` 仅提交并返回任务 ID，需按 30–60 秒间隔轮询 `status` 至 `stage:"done"`（最长可达 40 分钟；`video-inspire` 超过 10 分钟仍 `pending` 则判定超时）。任务提交后不可取消，超时或网络抖动时**禁止重复新建任务**，保留任务 ID 供续查。
4. **实时优惠克制展示与积分不足直达充值（`qhkit >= 0.18.0`）**：
   - 用户询问优惠、限免模型、每秒多少钱最划算、短剧批量降本方案或剩余积分/优惠券时，**必须调用 `qhkit promo overview`（或 `qhkit promo models '{"category":"video"}'`）实时查询**，清晰呈现折合每秒优惠积分与叠加定向积分包后的最低秒价；平时正常报价保持克制，仅当所选或同档模型正好有实时折扣/限时免费时顺带提示 1 句。
   - 凡 `estimate` 返回 `enough: false` 或任意命令返回 `stage: "insufficient_credits"`，**必须原样输出 CLI 返回的可点击充值链接**（默认 `https://www.iqinghu.com/workbench/upgrade?urlCode=1788417527636`，命中 Seedance 2.5 等定向积分包时一并给出 `targetedPackageUrl` 及当前优惠券/加赠亮点），告知所需与剩余积分，并提示用户充值后回复「已充值/继续」即可沿用原参数续跑。
5. **Windows 防乱码**：Windows PowerShell 统一将参数写入 UTF-8 文件走 `@params.json`，并在命令追加 `--out result.json` 读取纯 UTF-8 结果。

- **合规协议拦截（业务码 `1012` / `1011`）**：返回 `stage:"compliance"`，或 `details.code` / `details.data.errorCode` / `details.failureCode` 为 `1012`（人像使用合规协议）或 `1011`（最新版用户协议）时，属于确定性合规拦截，**立即停止提交或轮询**；**严禁自动重试、严禁当 401 引导重登/换密钥、严禁代替用户打开网页勾选协议**。**原样输出** `message` 中的提示与完整可点击签署链接（不放代码块、不篡改域名），告知用户参数与素材已保留，用当前同账号打开链接勾选确认后回复「已签署/继续」即可沿用原参数续跑（命中 `1012` 时同时提示可更换不含人像的参考图或改用纯文生视频）；若签完重提仍命中，不再重试，请用户核对网页登录账号是否与当前密钥一致并已点击最终确认。

## 按需查阅参考资料

- **短剧带货三幕反转公式、AI 漫剧角色一致性锁与端到端范例**：`references/workflow-recipes.md`
- **常见问题与高频排障指南（授权、防崩脸、低成本试片、充值恢复与报错）**：`references/faq.md`

## 安全、通信边界与卸载说明

- **通信范围**：`@iqinghu/qhkit` 仅通过 HTTPS 与青虎官方站点（`iqinghu.com`）及青虎官方对象存储（COS）通信，绝不访问无关外部域名；`qhkit config show` 始终输出脱敏信息。
- **卸载清理**：停用时在本地终端运行 `qhkit logout` 清理授权凭证（或在青虎工作台撤销授权、移除 `QHKIT_TOKEN`），并运行 `npm uninstall -g @iqinghu/qhkit` 即可彻底清理。
