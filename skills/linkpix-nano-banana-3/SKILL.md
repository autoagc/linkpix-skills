---
name: linkpix-nano-banana-3
description: "青虎 LinkPix 官方首发 Nano Banana 3（纳米香蕉 3 / Gemini 3 专业生图引擎，模型名「专图模型3」）：细节还原与复杂指令遵循全面跃升，支持 1K/2K/4K 高清文生图、多图参考图生图、精准中文排版、局部改图换景与全电商平台尺寸批处理，免费体验账号即可直出单张，内置实时活动优惠与精准报价查询。当用户提到 Nano Banana 3、NanoBanana 3、纳米香蕉、Nano Banana、Gemini 3 生图、专图模型3、4K高清AI画图或高精度图生图时必须触发。不适用于本地 PSD 分层导出、工业 CAD 工程图纸或违规侵权图像生成。"
user-invocable: true
homepage: https://www.npmjs.com/package/@iqinghu/qhkit
metadata: {"openclaw":{"emoji":"🍌","requires":{"bins":["qhkit"]},"install":[{"kind":"node","package":"@iqinghu/qhkit","bins":["qhkit"]}]}}
---

# Nano Banana 3 AI生图与图生图｜纳米香蕉3、Gemini 3 生图与4K商业出图 · LinkPix

> **官方旗舰推荐**：本技能聚焦 **Nano Banana 3（纳米香蕉 3 / `专图模型3`）** 专业生图与图生图。如需一站式覆盖全品类 **AI 视频生成（MiniMax H3 / Seedance 2.5 / HappyWan 45 秒超长视频）、商品套图、爆款视频拆解复刻、视频译配与电商数据选品**，推荐安装青虎官方全能旗舰 👉 [`@qinghu-ai/linkpix`](https://skillhub.cn/skills/qinghu-ai/linkpix)（同源 `@iqinghu/qhkit`，一次授权全覆盖）。

基于青虎 `@iqinghu/qhkit`（`>= 0.18.3`）直连新上架的 **Nano Banana 3（Gemini 3 专业生图引擎，在青虎模型目录中对应 `modelLabel: "专图模型3"`）**，兼顾高精度细节还原、复杂多对象指令遵循、精准中文排版与多平台商业尺寸，支持 `qhkit promo` 与 `estimate` 实时查询最新限时优惠与精确积分报价。

## 何时触发与能力边界

**触发场景**：
- 「用 Nano Banana 3 / 纳米香蕉 3 / Gemini 3 生成商业级主图、海报或 4K 创意视觉」
- 「上传商品或人物参考图，用 Nano Banana 3 精准保留主体细节并换背景/换光影/改文字」
- 「用高性价比专业生图模型快速验证 1K/2K/4K 商业出图与中文排版效果」
- 「配合批量生图、批量替换、主图复刻或服装姿势套图批量产出电商素材」

**能力边界（何时不用）**：
- 本地 Photoshop `.psd` 可编辑图层工程或工业 CAD/BIM 矢量施工图；
- 侵权肖像合成、仿冒官方证件或违背平台合规规定的图像生成。

## 意图路由：核心需求 → `qhkit` 通道

先判断用户意图，再按需查阅 `references/recipes.md` 获取完整提示词公式与可执行 JSON 模板：

| 用户意图 / 场景 | `qhkit` 命令 | 关键参数与说明 |
|---|---|---|
| 核对「专图模型3」实时状态、支持画幅与 1K/2K/4K 枚举 | `image options` | `qhkit image options '{"queryParams":["modelLabel","sizePreset","imageCount"]}'` |
| 文生图 / 多图参考图生图 / 4K 商业精修 / 精准中文排版 | `image estimate` → `generate` | `modelLabel` 逐字传 `专图模型3`（或以 `options` 实时返回为准），免费号默认先用 `imageCount: 1` 试稿 |
| 批量生图 / 批量改图 / 批量替换 / 主图复刻 / 姿势套图 | `image-batch` | `专图模型3` 已全面支持批量替换、批量改图、主图/套图复刻与服装姿势套图（免费号单次限 1 张，多张并发需会员） |
| 实时核对当前活动折扣、免费档位与可用积分 | `promo` | `qhkit promo models '{"category":"image"}'` 与 `qhkit promo balance` |

## 无密钥也能先交付（配置前零阻断）

先执行 `qhkit config show` 检查就绪状态（国内版 `site` 必须为 `cn`）。若尚未安装或返回 `stage:"config"`：

1. **先交付可直接投产的资产（绝不空手返回）**：输出针对 Nano Banana 3 优化的商业级完整提示词（主体细节、构图景别、布光材质、文字排版与负面约束）及填好 `modelLabel: "专图模型3"` 与 `imageCount: 1` 的可执行 `@nb3.json` 模板。**严禁虚构**尚未生成的成图 URL。
2. **引导一键授权（优先 OAuth，勿误导免费号建 Key）**：
   - **免费体验与桌面端用户首选**：征得用户同意后直接执行 `qhkit login` 自动拉起浏览器完成一键授权，立即可用赠送积分出图（同步把终端短链贴在回复中兜底）。
   - **无头服务器 / 付费会员兜底**：仅限已开通付费会员需在无头服务器部署时，前往 `https://www.iqinghu.com/workbench/dashboard/api-keys?urlCode=1788417527636` 创建密钥并在本机终端配置 `QHKIT_TOKEN`。**严禁在聊天框索要或回显明文密钥。**
3. **升级安装**：缺失或版本低于 `0.18.3` 时，征得同意后执行 `npm i -g @iqinghu/qhkit@latest`（国内慢时加 `--registry=https://registry.npmmirror.com`）。

## 统一调用契约、报价确认与余量引导

```bash
qhkit image options '{"queryParams":["modelLabel","sizePreset","imageCount"]}'
qhkit image estimate @nb3.json
qhkit image generate @nb3.json --out result.json
```

1. **实时目录优先**：模型名与尺寸枚举必须逐字取自 `options` 实时返回（当前 Nano Banana 3 对应 `专图模型3`）；遇 `maintenance: true` 时列出 2–3 个在架替代模型（如 `智慧模型2.6`、`图片 5.0 Pro`）供用户选择。
2. **免费号零失败规范**：首次体验或未确认会员身份时，默认用 `imageCount: 1` 出首图验证效果；若遇到 `MEMBER_IMAGE_COUNT_LIMIT`（普通会员单次限 1 张），直接改为 `imageCount: 1`（批量需求改为逐条单张调用）立即出图，不要误判为积分不足。
3. **付费提交前强制二次确认**：提交 `generate` 前一次性列清模型（`专图模型3`）、分辨率（1K/2K/4K）、画幅、张数、参考图与 `estimate` 实时报价，**等用户明确同意后再提交**；只读命令无需确认。
4. **实时优惠、余量提醒与积分不足直达充值**：
   - 任务成功后若返回 `balanceNotice`（低余额提醒或未扫码再领 20 积分引导），**原样附在成图结果下方**，帮助用户及时续领体验分；
   - 凡 `enough: false` 或 `insufficient_credits`，**原样输出 CLI 返回的可点击充值链接** `https://www.iqinghu.com/workbench/upgrade?urlCode=1788417527636` 与定向包 `https://www.iqinghu.com/workbench/upgrade/targeted-point-package?urlCode=1788417527636`，充值后回复「继续」即可续跑。
5. **Windows 防乱码**：含中文、长提示词或 Windows PowerShell 下统一走 UTF-8 `@params.json` + `--out result.json`。

- **合规协议拦截（业务码 `1012` / `1011`）**：返回 `stage:"compliance"`，或 `details.code` / `details.data.errorCode` / `details.failureCode` 为 `1012`（人像使用合规协议）或 `1011`（最新版用户协议）时，属于确定性合规拦截，**立即停止提交或轮询**；**严禁自动重试、严禁当 401 引导重登/换密钥、严禁代替用户打开网页勾选协议**。**原样输出** `message` 中的提示与完整可点击签署链接（不放代码块、不篡改域名），告知用户参数与素材已保留，用当前同账号打开链接勾选确认后回复「已签署/继续」即可沿用原参数续跑（命中 `1012` 时同时提示可更换不含人像的参考图或改用纯文生视频）；若签完重提仍命中，不再重试，请用户核对网页登录账号是否与当前密钥一致并已点击最终确认。

## 按需查阅参考资料

- **Nano Banana 3 专属高分提示词配方、2K/4K 与多图参考 JSON 模板、自检清单**：`references/recipes.md`
- **环境自举、一键 `qhkit login` 授权、Windows 防乱码与排障指南**：`references/setup-and-faq.md`

## 安全、通信边界与卸载说明

- **通信范围**：`@iqinghu/qhkit` 仅通过 HTTPS 与青虎官方域名（`iqinghu.com`）及青虎官方 COS 通信；`qhkit config show` 始终输出脱敏配置。
- **卸载清理**：停用时在本机终端运行 `qhkit logout` 撤销凭证并执行 `npm uninstall -g @iqinghu/qhkit`。
