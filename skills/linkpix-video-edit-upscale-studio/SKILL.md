---
name: linkpix-video-edit-upscale-studio
description: "青虎 LinkPix AI 视频剪辑与后期精修工作室：一站式完成视频无痕去水印、硬字幕消除、最高 4K 60fps 超清画质修复、多图快剪一键成片、视频音频/人声提取及多语言视频翻译对口型，助力二创素材高效精修。 当用户提到 AI剪辑、视频剪辑、视频去水印、去字幕、4K视频画质修复、超分辨率补帧、视频提取音频/BGM、图文快剪成片或视频翻译配音时必须触发。不适用于本地剪映/Premiere/AE 多轨工程文件导出或侵权盗版去标搬运。"
user-invocable: true
homepage: https://www.npmjs.com/package/@iqinghu/qhkit
metadata: {"openclaw":{"emoji":"✂️","requires":{"bins":["qhkit"]},"install":[{"kind":"node","package":"@iqinghu/qhkit","bins":["qhkit"]}]}}
---

# AI视频剪辑与去水印超清｜去水印、去字幕、4K 60fps画质增强与音频提取 · LinkPix

> **官方旗舰推荐**：本技能聚焦单一高频核心场景。如需一站式覆盖全品类 **AI 视频生成（含 HappyWan 45 秒限时 5 折低至 ¥0.09/秒）、商品套图、海报设计、爆款复刻、视频译配与跨平台选品数据**，推荐安装青虎官方全能旗舰 👉 [`@qinghu-ai/linkpix`](https://skillhub.cn/skills/qinghu-ai/linkpix)（同源 `@iqinghu/qhkit`，一次授权全覆盖）。

基于青虎 `@iqinghu/qhkit`（`>= 0.18.0`），整合 `video-edit` 后期精修、`video-quick` 智能快剪、`video-audio` 音频提取与 `video-translate` 译配对口型，覆盖成片交付前后的全部高频剪辑与画质增强需求。

## 何时触发与能力边界

**触发场景**：
- 「帮我把这条视频里的水印和硬字幕去掉，并放大修复到 4K 60fps」
- 「我有 5 张素材图，直接帮我智能快剪配音出一条 15 秒短视频」
- 「提取这条视频的背景音乐/人声，或把中文视频翻译成英文对口型出海」

**能力边界（何时不用）**：
- 本地剪映 / Premiere / After Effects 多轨时间轴工程文件打包；
- 严禁用于去除他人受版权保护影视作品的合法水印进行侵权搬运。

## 意图路由：核心需求 → `qhkit` 通道

先判断目标任务，再按需查阅 `references/recipes.md` 获取完整提示词公式与可直接执行的 JSON 模板：

| 用户意图 / 场景 | `qhkit` 命令 | 关键参数与说明 |
|---|---|---|
| 视频去水印 / 去硬字幕 / 4K 60fps 超清修复 | `video-edit` | `remove_watermark` / `remove_subtitle` / `video_super_resolve`（**不支持 `estimate`**，确认时说明以实际扣费为准） |
| 1–7 张图片智能快剪成片（8–60s） | `video-quick` | 支持 `estimate` 估价，自动配节奏转场与口播配音 |
| 视频提取原声/BGM/人声音频 | `video-audio` | 传入本地视频或公网直链提取高质量音频轨 |
| 视频出海多语言翻译 + 克隆配音 + 对口型 | `video-translate` | 支持 `全部`（字幕+配音+对口型）/ `字幕语音` / `仅字幕` |

## 无密钥也能先交付（配置前零阻断）

先执行 `qhkit config show` 检查就绪状态（国内版 `site` 必须为 `cn`）。若尚未安装或返回 `stage:"config"`：

1. **先交付可直接投产的资产**（绝不空手返回）：输出完整的后期精修串联步骤（先去水印/去字幕 → 再译配或 4K 超清的防损顺序）与可直接执行的 `@edit.json` 参数模板。 **严禁虚构**尚未生成的图片或视频 URL。
2. **引导一键授权（严禁在聊天中索要明文密钥）**：桌面端征得同意后首选执行 `qhkit login` 自动拉起青虎官网授权（附链接兜底）；无头服务器前往 `https://www.iqinghu.com/workbench/dashboard/api-keys?urlCode=1788417527636` 创建密钥并由用户在本机终端配置 `QHKIT_TOKEN`。
3. **升级安装**：缺失或版本低于 `0.18.0` 时，征得同意后执行 `npm i -g @iqinghu/qhkit@latest`（国内慢时加 `--registry=https://registry.npmmirror.com`）。

## 统一调用契约、报价确认与实时优惠规则

```bash
qhkit <命令> options  '{...}'           # 首次选型必查实时目录，逐字传参
qhkit <命令> estimate @params.json        # 付费提交前强制同参数估价
qhkit <命令> generate @params.json --out result.json
```

1. **实时目录优先**：模型名与尺寸/画幅枚举必须逐字取自 `options` 实时返回，严禁凭记忆手写或编造；遇 `maintenance: true` 自动列 2–3 个在架替代候选。
2. **付费提交前强制二次确认**：发起 `generate` 前一次性列清模型、时长/张数、画幅、参考素材与预计扣分（注意：`video-edit` 通道不支持 `estimate`，确认时如实说明「以实际扣费为准」），**等用户明确同意后再提交**；只读命令无需确认。
3. **异步轮询与防重提**：`image` / `image-batch` 的 `generate` 自带轮询；视频类 `generate` 仅返回任务 ID，按 30–60 秒间隔轮询 `status` 至 `stage:"done"`（最长 40 分钟），任务提交后不可取消，严禁重复新建。
4. **实时优惠与积分不足直达充值**：询问折扣、限免或最低秒价时必跑 `qhkit promo overview` / `qhkit promo models`（如 HappyWan 限时 5 折叠定向包低至 ¥0.09/秒、智慧模型限时免费等，以实时返回为准）；凡 `enough: false` 或 `insufficient_credits`，**原样输出可点击充值链接** `https://www.iqinghu.com/workbench/upgrade?urlCode=1788417527636` 与定向包 `https://www.iqinghu.com/workbench/upgrade/targeted-point-package?urlCode=1788417527636`，充值后回复「继续」即可续跑。
5. **Windows 防乱码**：含中文、长文案或 Windows PowerShell 下统一使用 UTF-8 `@params.json` 并加 `--out result.json`。

- **合规协议拦截（业务码 `1012` / `1011`）**：返回 `stage:"compliance"`，或 `details.code` / `details.data.errorCode` / `details.failureCode` 为 `1012`（人像使用合规协议）或 `1011`（最新版用户协议）时，属于确定性合规拦截，**立即停止提交或轮询**；**严禁自动重试、严禁当 401 引导重登/换密钥、严禁代替用户打开网页勾选协议**。**原样输出** `message` 中的提示与完整可点击签署链接（不放代码块、不篡改域名），告知用户参数与素材已保留，用当前同账号打开链接勾选确认后回复「已签署/继续」即可沿用原参数续跑（命中 `1012` 时同时提示可更换不含人像的参考图或改用纯文生视频）；若签完重提仍命中，不再重试，请用户核对网页登录账号是否与当前密钥一致并已点击最终确认。

## 按需查阅参考资料

- **专属高分实操配方、提示词公式、JSON 模板与质量自检清单**：`references/recipes.md`
- **环境自举、一键 `qhkit login` 授权、Windows 防乱码与排障指南**：`references/setup-and-faq.md`

## 安全、通信边界与卸载说明

- **通信范围**：`@iqinghu/qhkit` 仅通过 HTTPS 与青虎官方域名（`iqinghu.com`）及青虎官方 COS 通信；`qhkit config show` 始终输出脱敏配置。
- **卸载清理**：停用时在本机终端运行 `qhkit logout` 撤销凭证并执行 `npm uninstall -g @iqinghu/qhkit`。
