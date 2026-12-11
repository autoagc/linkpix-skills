# 媒体与创意命令详细参考（image / image-batch / video / 视频工具 / ad / pod）

所有模型清单均以实时 `options` 返回为准，标签类参数（`modelLabel` / `sizePreset` / `themeLabel` / `orientationLabel`）必须与候选值**逐字一致**。

## 1. `image` — AI 生图

固定模式：`套图模式`、`电商详情图`；自定义生图模型来自线上实时目录（`qhkit image options '{"queryParams":["models"]}'`）。

| 用户需求 | 模式 | 输入 |
|---|---|---|
| 用 GPT Image 2.6 做文生图/修图/主图/详情图/海报 | 自定义生图，国内站标签为 `智慧模型2.6` | `prompt` 必填，有参考图传 `uploadedImages` |
| 一组风格统一的商品主图 | `套图模式` | 参考图与 `customCopy` 至少一个 |
| 系统模板制作电商详情页长图 | `电商详情图` | 参考图必填，可选 `themeLabel` |
| 其他自定义模型 | 从 `models` 候选选择 | `prompt` 必填，有参考图传 `uploadedImages` |

- 用户点名 GPT Image 2.6 / 智慧模型2.6 时以模型版本为先；若目录缺失或维护中，告知用户决定是否改选。未指定时列候选供用户选。
- **全部模式都接受参考图**：给了商品图务必传 `uploadedImages`，不要只转写成文字丢细节。参考图超 3 张每张有小额加价，`estimate` 会自动计入。
- **`sizePreset` 逐模型不同**：必须带 `modelLabel` 查 `options`（如 `qhkit image options '{"queryParams":["sizePreset","imageCount"],"modelLabel":"图片 5.0 Pro"}'`）。
- **画质 1K / 2K**：默认 1K；要 2K 选带「2K」的 `sizePreset`，或平台主图尺寸（如 `1:1 商品主图 · Amazon（1600×1600）`）另传 `"quality":"2K"`；默认 1K 尺寸只传 `quality:"2K"` 会报错。
- **套图**：默认 9 张（可选 1/6/7/8/9/10）；支持 `platform`（淘宝/抖音/拼多多/1688/京东/Amazon/Shopee/TikTok Shop/Lazada/Temu/Ozon/Wildberries/SHEIN），影响构图与排版策略。
- **提示词润色**（不建任务、不扣生图积分）：`qhkit image polish '{"uploadedImages":["./图.jpg"],"productName":"保温杯","pointDescription":"钛合金内胆"}'`。

## 2. `image-batch` — 批量生图玩法（自带轮询，单批上限 10）

无数量参数，出图数由 prompts / 图片 / 动作条数决定。先查 `qhkit image-batch options '{}'`。

| mode | 用途 | 关键入参 | 张数 |
|---|---|---|---|
| `批量生图` | 单产品 × 多条提示词 | `prompts[]` + `uploadedImages`（1–10 张必填） | = prompts 数 |
| `批量改图` | 多图共用一条改图指令（如批量白底图） | `prompt` + `uploadedImages`（1–10 张） | = 图片数 |
| `批量替换` | 产品换进每张参考图 | `referenceImages` + `productImage`（1 张）+ `productName` | = 参考图数 |
| `主图复刻` | 复刻参考图风格出新主图（当前仅 1:1） | `referenceImages` + `productImages`（1–6 张） | = 参考图数 |
| `姿势套图` | 服装专用：1 张图 × 多组动作 | `uploadedImages`（仅 1 张）+ `poseActions[]`（每条 ≤300 字） | = 动作数 |
| `批量译图` | 翻译图上文字 | `prompt`（**须写明目标语言**）+ `uploadedImages`（1–10 张） | = 图片数 |

- 批量生图/改图/替换/姿势套图**必须传 `modelLabel`**（实时清单，无默认，先 `image options` 查）与可选 `sizePreset`/`quality`；主图复刻与批量译图模型固定。
- 批量替换的 `referenceImages` 元素可写 `{"url":"...","replaceText":"替换到花瓶位置"}`；主图复刻可带 `hint` 或整体传 `"removeText":true` 去文字。
- 批量译图按张计费；姿势套图每张 +0.5 积分且不走免费额度。

## 3. `video` — AI 生视频（实时模型清单，自带声音）

- **新写法优先**：`modelLabel` 写模型名 + `duration` 按秒自选（单时长模型如 `Viduq2-turbo` 可省略；区间型如 5–30 秒，档位型如 10/15 秒）。积分按「每秒单价 × 时长」计，报价与提交务必带 `duration`。
- **第一步永远查目录**：`qhkit video options '{"queryParams":["modelLabel","models"]}'`。关注 `durationMode` / `durationRange` / `durationOptions` / `defaultDuration`、`creditsPerSecond`、`propertyTags`、`activityBadge`、`maintenance`、`notice`、`supportsBatch` 及素材规则。
- **默认推荐顺序**（用户未点名时）：`Seedance2.5` → `Seedance2.5 Flash` → `阿里wanx3.0` → `Seedance2.0` → `全能电商2.0`。不满足条件（缺必填参考图、时长超限、不支持参考视频/音频、维护中）则顺延并说明原因。
  - 预算更紧、批量试素材或要 4 秒短版位时推荐 `Seedance2.5 Flash`（与 `Seedance2.5` 是两个模型，勿互相顶替）。
  - `maintenance: true` 不可提交；`notice` 含「即将下线」不再推荐。
- **提示词要求**：`propertyTags` 为「简单/简洁」一句话卖点即可；「精准」类模型（如 `Viduq3-turbo`、`阿里wanx3.0`）需先补全镜头、光影、材质再提交。
- **参考素材规则**（逐模型查 `models`）：
  - 参考图：`multi_reference` 多张（7–30 张，可带 `imageUsage`）；`first_frame` 1 张；`first_last_frame` 2 张（首帧在前、尾帧在后，不收用途文案）。`referenceImageRequired: true` 强制要图。
  - 参考视频：`uploadedVideo` 支持数组（仅 `supportsReferenceVideo: true` 模型）；注意单条/总时长及 `inputOutputDurationLimit`（参考视频总时长 + 生成时长上限）。
  - 参考音频：`uploadedAudio`（仅 `supportsReferenceAudio: true` 模型，多为 wav/mp3）。
- **画幅/语言/条数**：`orientationLabel` 常见 `竖屏 9:16`（默认）/ `横屏 16:9` / `方屏 1:1` / `3:4` / `4:3` / `超宽屏 21:9`（按模型为准）；`languageLabel` 可选（17 种语言）；`count` 1–8（`supportsBatch:false` 仅 1）。
- **时点参考快照**（2026-11-19 国内版，仅供建立直觉，**切勿拿快照报价，必须以实时 `options` + `estimate` 为准**）：
  `Seedance2.5`（5–30s，图必填≤30、视频≤10、音频≤3）、`Seedance2.5 Flash`（4–30s，图必填≤10、视频≤5、音频≤5）、`阿里wanx3.0`（5–30s，视频≤5 且输入输出总长≤30s）、`Seedance2.0`/`全能电商2.0`（5–15s，视频≤3）、`全能电商3.0`/`MiniMax H3`（5–30s，768p，支持 21:9，视频≤3）、`Happy Horse 1.1`（5–15s，不收视频/音频）、`可灵3.0 Omni`（5–15s，图必填仅 jpg/png，视频≤1）、`Viduq3-turbo`（5–16s，图必填，精准提示词）、`Viduq2-turbo`（仅 5s 首尾帧，1 条）。

## 4. 其他视频与营销工具细则

- **`video-quick`**：`uploadedImages` 1–7 张；`duration` 8–60；`creative` `2`=创意成片、其余=真实成片；`orientation` `landscape|portrait|square`；`language` `zh|en`。
- **`video-replace`**：必填原视频 + 1 张人物图 + `duration`（原视频秒数）。可先查角色库 `qhkit video-replace options '{"queryParams":["characters"],"personal":false,"characterType":"REALITY"}'` 取 `icon` 当人物图。
- **`video-translate`**：`sourceLanguage` `zh|en`；目标语言 14 种（无 ru，可 `options` 查），允许同语言重配音/压字幕；`package`：`全部`（字幕+语音+对口型）/`字幕语音`/`仅字幕`。
- **`video-edit`**：`action` 三选一 `remove_watermark` / `remove_subtitle` / `video_super_resolve`；超分必填 `resolution`（`1080p|2k|4k`）+ `fps`（`30|60`）；`urls` 1–10 个。
- **`video-inspire`**：`resourceUrl` 只收 http(s) 分享链接；产物是 `videoScript` 脚本文本；通常 1 分钟内出，轮询 20–30 秒一次，**超过 10 分钟仍 pending 说明已超时，重提即可**。
- **`video-to-text`**：`id` 与 `playVideo` 通常取自 `video-inspire status`，返回 `data` 非空即图文正文。
- **`storyboard`**：先 `script`（同步返回脚本全文），再把全文作为 `prompt` 交 `generate`（商品图 1–5 张，`viewDirection` 如 `landscape`），再查 `status`。
- **`ad`**：先 `templates` 拿 `templateId`、`materialType`（`AD_VIDEO`/`AD_IMAGE`）及数量/时长/画幅约束（越界会本地拦截）。视频线异步轮询 `videoTaskId`；图片线自带轮询返回 `batchTaskId` 与图片 URL。
- **`pod`**：`mode` 三选一 `STAMP_EXTRACT`（提取）/ `STAMP_APPLY`（贴合，须传 `productImages`，可用 `pod products '{}'` 查产品分类与底图）/ `STAMP_FISSION`（裂变，`imageCount` 1/2/4/6/8/10）；中英文别名也认。自带轮询；`images` 1–10 张；提取/贴合仅提交 1 张时可传 `"freeTask":true` 用单张免费额度。
