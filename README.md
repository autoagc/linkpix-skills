# LinkPix Agent Skills

电商 AI 素材生成与选品分析技能集 —— 由[青虎 AI](https://www.iqinghu.com) 出品，共 **200 个技能**。

覆盖商品主图 / 详情图 / 广告素材 / 带货短视频 / 爆款复刻 / 视频翻译 / POD 印花，
以及 TikTok、Shopee、Ozon、Amazon、1688、抖音、小红书、B站、视频号等平台的选品、达人与社媒数据查询。

> **English** — 200 Agent Skills for e-commerce content generation and product research
> by LinkPix (青虎AI): product images, sales videos, viral video cloning, POD patterns,
> and cross-border market analysis for TikTok, Shopee, Ozon, Amazon and 1688.
> Install with `npx skills add autoagc/linkpix-skills`.
> **Skill content is written in Chinese** and targets China cross-border e-commerce sellers.

## 安装

```bash
npx skills add autoagc/linkpix-skills
```

装单个：

```bash
npx skills add autoagc/linkpix-skills --skill linkpix-ad-film
```

先看有哪些、不安装：

```bash
npx skills add autoagc/linkpix-skills --list
```

兼容 Claude Code、Cursor、Codex、GitHub Copilot、Cline、OpenClaw 等 18+ 客户端。

> `skills` CLI 的 package.json 声明 `engines: node >= 22.20.0`，低版本 npm 会打
> `EBADENGINE` 警告。实测 Node 20 下安装与使用均正常（它只依赖 `tar` 与 `yaml`），
> 这个警告可以忽略。

## 前置依赖

按技能正文实际调用的工具统计（有 4 个技能同时需要两种，故合计大于 200）：

| 依赖 | 技能数 | 准备方式 |
|---|---|---|
| `qhkit` CLI | 152 | `npm i -g @iqinghu/qhkit`，并配置青虎账号凭据 |
| 青虎 MCP | 29 | 在客户端接入青虎 MCP Server |
| `qhkit mcp`（青虎数据工具） | 15 | 同 `qhkit` CLI（需 0.14.0+），无需另配 MCP Server |
| ImageMagick / ffmpeg | 8 | 本地安装，纯本地处理不联网 |

每个技能的依赖在下方清单的「依赖」列逐条标注。

## 能做什么

- **图片素材** —— 主图套图、详情图、白底图、场景图、背景替换、元素消除、文字编辑、多语言翻译
- **视频素材** —— 带货短视频、广告大片、TVC 品牌片、分镜脚本、口播脚本
- **爆款复刻** —— 视频仿拍、角色替换、模特换装、脚本拆解、视频转图文
- **视频处理** —— 去水印、去字幕、画质超清、智能补帧、视频翻译配音、音频提取
- **POD 印花** —— 印花提取、智能贴合、图案裂变、产品图库
- **热门模型截流** —— Seedream / Qwen-Image / GPT Image 2 / GPT Image 2.6 / Nano Banana、可灵 Kling / Seedance / Vidu / 阿里 Wanx / MiniMax / HappyHorse / Grok
- **平台专项素材** —— 淘宝天猫、抖音小店、拼多多、京东、1688、Amazon、Shopee、TikTok Shop、Lazada、Temu、Ozon、Wildberries、SHEIN 的商品图，以及抖音 / 小红书 / 视频号 / TikTok / YouTube 爆款视频
- **选品分析** —— TikTok / Shopee / Ozon / Amazon / 1688 / 抖音的类目蓝海、爆款跟卖、关键词、竞店截流、达人建联
- **社媒运营与工具专家** —— 抖音 / 小红书 / B站 / 视频号 / TikTok 的账号诊断与爆款拆解、AI 生成内容检测、蜂鸟跨境云号管理
- **平台数据查询技能** —— 按平台把青虎数据工具收进一个技能（Shopee、Ozon 按维度再拆）：榜单、商品 / 店铺 / 品牌 / 达人详情、关键词挖掘与反查、类目价格分布、趋势快照、评论采集、热搜榜、AI 生成内容检测等

## 技能清单

<details>
<summary><b>LinkPix 素材生成（43 个）</b></summary>

| 技能 | 名称 | 依赖 | 说明 |
|---|---|---|---|
| `linkpix-ad-film` | AI商品广告大片生成器 &#124; LinkPix | `qhkit` | 快速生成电影级商品广告视频。 |
| `linkpix-background-swap` | 电商商品背景替换器 &#124; LinkPix | `qhkit` | 智能识别商品主体，一键替换图片背景，快速生成不同风格的营销场景图，无需PS即可完成专业级商品图片制作。 |
| `linkpix-clothing-recolor` | AI电商服装换色工具 &#124; LinkPix | `qhkit` | 一键生成服装不同颜色版本，保持版型、材质及光影一致，无需重新拍摄即可完成SKU图片制作。 |
| `linkpix-detail-page` | 电商商品详情图生成器 &#124; LinkPix | `qhkit` | 自动生成商品详情页图片，整合卖点、场景、参数及营销内容，帮助卖家快速制作高转化详情页。 |
| `linkpix-detail-page-clone` | 电商商品详情页复刻助手 &#124; LinkPix | `qhkit` | 智能分析优秀商品详情页设计，快速生成同类型布局及视觉风格，提高详情页制作效率。 |
| `linkpix-ecom-image` | AI生成电商图 &#124; LinkPix | `qhkit` | 专为电商卖家打造的 AI 图像创作工具。只需一张产品图，即可一键完成商品主图+轮播图+商品详情图制作。帮助卖家快速制作适用于抖音、淘宝天猫、拼多多、京东、1688、Amazon、TikTok、Shopee、Ozon 等平台的商品图。 |
| `linkpix-ecom-video` | AI生成电商视频 &#124; LinkPix | `qhkit` | 专为电商卖家打造的 AI 视频创作工具，一键生成商品展示视频、带货短视频、品牌宣传片和广告素材，支持 AI 脚本、分镜、配音、字幕及视频优化，适用于 TikTok、抖音、Amazon、Shopee 等平台。 |
| `linkpix-image-ad-assets` | AI电商图文广告素材生成器 &#124; LinkPix | `qhkit` | 自动生成适用于电商推广及广告投放的图文营销素材，提高内容创作效率。 |
| `linkpix-image-compress` | AI图片压缩工具 &#124; LinkPix | `本地` | 智能压缩图片体积，在保证画质的同时减少文件大小，提高网页加载及上传效率。 |
| `linkpix-image-eraser` | 商品图片元素智能消除工具 &#124; LinkPix | `qhkit` | 智能擦除图片中的人物、水印、文字及杂物，并自动补全背景，轻松完成商品修图与素材优化。 |
| `linkpix-image-generate` | AI电商图像生成 &#124; LinkPix | `qhkit` | 按文字描述直出商业级电商图片，支持参考图（图生图），多个画质取向不同的模型可选（含智慧模型2.6 / GPT Image 2.6），覆盖从快速出图到极致效果的全部场景。 |
| `linkpix-image-text-edit` | 电商商品图文字修改器 &#124; LinkPix | `qhkit` | 自动识别并修改图片中的文字内容，无需重新设计图片，快速替换标题、价格、卖点及促销信息。 |
| `linkpix-image-translate` | 电商商品图片翻译器 &#124; LinkPix | `qhkit` | 批量翻译商品图片中的文字内容，自动保持原有版式与设计风格，帮助跨境卖家快速完成多语言商品本地化。 |
| `linkpix-image-variations` | 电商商品图裂变器 &#124; LinkPix | `qhkit` | 基于一张商品图快速生成多种营销版本，支持不同背景、布局和设计风格，轻松制作丰富的广告素材。 |
| `linkpix-image-watermark-add` | AI图片水印添加工具 &#124; LinkPix | `本地` | 为商品图片批量添加品牌Logo或版权水印，保护原创素材，提升品牌辨识度。 |
| `linkpix-main-image-clone` | 电商爆款主图复刻助手 &#124; LinkPix | `qhkit` | 参考爆款商品图片，智能分析设计风格并生成相似视觉效果，帮助卖家快速打造高点击率主图。 |
| `linkpix-main-image-optimize` | AI电商主图优化助手 &#124; LinkPix | `qhkit` | AI自动优化商品主图构图、光影、质感及细节，提升商品吸引力，提高点击率与转化率。 |
| `linkpix-main-image-set` | AI生成电商主图轮播图、主图套图 &#124; LinkPix | `qhkit` | 智能识别商品主体，根据产品图一键快速生成不同图片类型，不同电商平台风格的主图+轮播图。无需写提示词，即刻完成专业级商品图片制作。 |
| `linkpix-marketing-assets` | AI生成电商营销素材 &#124; LinkPix | `qhkit` | 一站式 AI 电商营销素材生成工具，支持商品主图、场景图、详情页、促销海报、广告图片等多种素材创作，帮助卖家快速完成商品包装、活动推广和品牌营销，提升内容制作效率。 |
| `linkpix-media-tools` | AI视频处理工具、图像处理工具 &#124; LinkPix | `qhkit` | 提供视频和图片智能处理能力，支持去水印、去字幕、超清修复、抠图、换背景、图片压缩、文字修改等多项功能，帮助电商卖家快速完成素材优化与二次创作。 |
| `linkpix-model-face-swap` | AI电商模特换脸工具 &#124; LinkPix | `qhkit` | 在保持服装、姿势不变的前提下，一键替换模特形象，支持不同国家、肤色及年龄，满足跨境电商本地化展示需求。 |
| `linkpix-model-outfit-swap` | AI电商模特换装工具 &#124; LinkPix | `qhkit` | 上传服装即可生成真人试穿效果，支持不同模特、体型和国家风格，帮助服装卖家快速制作商品展示图。 |
| `linkpix-model-pose-set` | 电商服装模特多姿势套图生成器 &#124; LinkPix | `qhkit` | 自动生成多种模特姿势及展示角度，丰富商品展示效果，适用于服装详情页及社交媒体营销。 |
| `linkpix-pod-assets` | AI生成电商pod素材 &#124; LinkPix | `qhkit` | 面向 POD（Print on Demand）卖家的 AI 设计工具，支持印花提取、印花贴合、印花裂变、商品效果图生成等功能，帮助快速完成服饰、家居、饰品等 POD 商品设计与上架。 |
| `linkpix-pod-pattern-apply` | 电商pod印花智能贴合工具 &#124; LinkPix | `qhkit` | 自动将印花精准贴合到服装、帽子、杯子等商品，快速生成真实展示效果图。 |
| `linkpix-pod-pattern-extract` | 电商pod印花图案提取工具 &#124; LinkPix | `qhkit` | 一键提取图片中的印花图案，生成高清可编辑素材，适用于POD定制及服装设计。 |
| `linkpix-pod-pattern-variations` | 电商pod印花裂变设计生成器 &#124; LinkPix | `qhkit` | 基于一个印花快速生成多个设计版本，支持不同风格、颜色及元素组合，提高设计效率。 |
| `linkpix-product-swap` | 电商商品图智能替换产品工具 &#124; LinkPix | `qhkit` | 一键替换图片中的商品主体，自动保留场景、构图及光影效果，大幅提升商品素材复用效率。 |
| `linkpix-promo-poster` | 电商促销海报生成器 &#124; LinkPix | `qhkit` | 快速生成双11、黑五、圣诞节等营销活动海报，适用于新品发布、促销活动及品牌宣传。 |
| `linkpix-sales-script` | AI电商带货脚本生成器 &#124; LinkPix | `qhkit` | 根据商品卖点自动生成带货文案，支持口播、种草、测评、剧情等多种视频脚本风格。 |
| `linkpix-sales-video` | AI电商带货视频生成器 &#124; LinkPix | `qhkit` | 上传商品素材即可自动生成带货短视频，支持AI脚本、配音、字幕及转场，适用于TikTok、抖音等平台。 |
| `linkpix-scene-image` | 电商商品场景图生成器 &#124; LinkPix | `qhkit` | 根据商品自动生成真实、高质感的商品场景图，适用于家居、美妆、服饰、数码等行业，提高商品点击率和转化率。 |
| `linkpix-storyboard` | AI视频分镜生成器 &#124; LinkPix | `qhkit` | 自动生成完整视频分镜方案，包含镜头设计、运镜建议及文案脚本，提升视频制作效率。 |
| `linkpix-video-ad-assets` | AI电商视频广告素材生成器 &#124; LinkPix | `qhkit` | 根据商品信息快速生成广告视频素材，适用于信息流广告、品牌推广及社交媒体营销。 |
| `linkpix-video-audio-extract` | AI爆款视频音频提取 &#124; LinkPix | `qhkit` + `本地` | 快速提取视频中的背景音乐、人声及音频内容，方便二次编辑和内容创作。 |
| `linkpix-video-role-swap` | AI视频角色替换工具 &#124; LinkPix | `qhkit` | 上传原视频及新角色图，一键替换原视频中的人物角色。 |
| `linkpix-video-subtitle-remove` | AI视频字幕消除工具 &#124; LinkPix | `qhkit` | 自动识别并去除视频字幕，智能修复画面，生成无字幕视频素材。 |
| `linkpix-video-translate` | AI视频翻译 &#124; LinkPix | `qhkit` | 自动识别视频语音并翻译为多国语言，支持AI配音，帮助视频快速面向全球市场。 |
| `linkpix-video-upscale` | AI视频超清修复工具 &#124; LinkPix | `qhkit` | AI提升视频分辨率与画质，修复模糊、噪点及压缩痕迹，让视频更加清晰细腻。 |
| `linkpix-video-watermark-remove` | AI视频去水印工具 &#124; LinkPix | `qhkit` | 一键去除视频水印，保持视频画质清晰，适用于素材整理及二次创作。 |
| `linkpix-viral-video-clone` | AI爆款视频复刻 &#124; LinkPix | `qhkit` | 智能分析热门短视频内容，一键复刻视频风格、节奏及镜头语言，快速打造同类型营销视频。 |
| `linkpix-viral-video-toolkit` | AI爆款视频复刻、音频提取 &#124; LinkPix | `qhkit` + `本地` | 智能分析热门短视频内容，一键复刻视频风格、镜头节奏和创意表现，同时支持视频音频提取，帮助卖家快速打造爆款营销内容，提高短视频创作效率。 |
| `linkpix-white-background` | 电商商品白底图生成，批量抠图工具 &#124; LinkPix | `qhkit` | 支持批量上传商品图片，一键完成高精度抠图，自动生成白底图，大幅提升商品图片处理效率。 |

</details>

<details>
<summary><b>LinkPix 热门模型与平台（42 个）</b></summary>

| 技能 | 名称 | 依赖 | 说明 |
|---|---|---|---|
| `linkpix-seedream-5-pro` | Seedream 5.0 Pro 爆款电商图 &#124; LinkPix | `qhkit` | Seedream 5.0 / 图片 5.0 Pro 电商全场景生图，文生图与图生图，适配淘宝天猫京东及跨境平台。 |
| `linkpix-seedream-5-lite` | Seedream 5.0 Flash 快速生成电商图 &#124; LinkPix | `qhkit` | 图片 5.0 Flash 快速电商生图，真实质感、出图快、积分低（原图片 5.0 Lite 已下架，改走 Flash）。 |
| `linkpix-gpt-image-2` | GPT Image 2 爆款电商主图 &#124; LinkPix | `qhkit` | GPT Image 2 / 智慧模型跨境多平台主图精修，支持参考图控制主体与风格。 |
| `linkpix-nano-banana-2` | Nano Banana 2 电商爆款素材生成 &#124; LinkPix | `qhkit` | Nano Banana 2 / 专图模型高质量图生图与可控编辑，适合直通车钻展等高频素材。 |
| `linkpix-kling-3-sales` | 可灵 Kling 3.0 电商带货视频 &#124; LinkPix | `qhkit` | 可灵 3.0 长镜头、多图参考与商品一致性带货视频。 |
| `linkpix-kling-3-clone` | 可灵 Kling 3.0 爆款视频复刻 &#124; LinkPix | `qhkit` | 拆解爆款镜头语言后用可灵 3.0 重演结构。 |
| `linkpix-seedance-2-sales` | Seedance 2.0 电商带货视频 &#124; LinkPix | `qhkit` | Seedance 2.0 多参考图与首尾帧控制的动态商品展示。 |
| `linkpix-seedance-2-clone` | Seedance 2.0 爆款视频复刻 &#124; LinkPix | `qhkit` | 用 Seedance 2.0 复刻热门构图与运动节奏。 |
| `linkpix-seedance-25-sales` | Seedance 2.5 电商带货视频 &#124; LinkPix | `qhkit` | Seedance 2.5 更高真实感与电影感的产品宣传片。 |
| `linkpix-seedance-25-clone` | Seedance 2.5 爆款视频复刻 &#124; LinkPix | `qhkit` | 提取爆款情感节奏与画面质感，平移到自家商品。 |
| `linkpix-seedance-25-flash-sales` | Seedance 2.5 Flash 电商带货视频 &#124; LinkPix | `qhkit` | Seedance 2.5 Flash 带货视频，按秒单价更低、4 秒起，适合批量试素材与主图视频。 |
| `linkpix-seedance-25-flash-clone` | Seedance 2.5 Flash 爆款视频复刻 &#124; LinkPix | `qhkit` | 拆解爆款链接脚本并改写成自家商品，用 Seedance 2.5 Flash 低成本批量试对标方向。 |
| `linkpix-vidu-q3-sales` | Vidu Q3 电商带货视频 &#124; LinkPix | `qhkit` | Vidu Q3 材质与包装细节高置信还原，适合珠宝服装家具。 |
| `linkpix-vidu-q3-clone` | Vidu Q3 爆款视频复刻 &#124; LinkPix | `qhkit` | 还原机位、转场与定格动画感的时尚开箱二创。 |
| `linkpix-vidu-q2-sales` | Vidu Q2 电商带货视频 &#124; LinkPix | `qhkit` | Vidu Q2 参考图一致性带货视频，适合精细类目展示。 |
| `linkpix-vidu-q2-clone` | Vidu Q2 爆款视频复刻 &#124; LinkPix | `qhkit` | Vidu Q2 复刻快节奏穿搭、开箱与特效类爆款。 |
| `linkpix-wanx-3-sales` | 阿里Wanx 3.0 电商带货视频 &#124; LinkPix | `qhkit` | 通义万相 / 阿里 wanx3.0 适配淘系主图视频与阿里妈妈投放。 |
| `linkpix-wanx-3-clone` | 阿里Wanx 3.0 爆款视频复刻 &#124; LinkPix | `qhkit` | 淘宝逛逛 / 点淘向的爆款结构复刻，也支持外站转淘系。 |
| `linkpix-minimax-h3-sales` | MiniMax H3 电商带货视频 &#124; LinkPix | `qhkit` | MiniMax H3 多模态口播与音画同步带货视频。 |
| `linkpix-minimax-h3-clone` | MiniMax H3 爆款视频复刻 &#124; LinkPix | `qhkit` | 提取爆款话术音色情绪，批量素人种草与多语言复刻。 |
| `linkpix-happyhorse-sales` | HappyHorse 1.1 电商带货视频 &#124; LinkPix | `qhkit` | Happy Horse 1.1 文/图/音视频可控的产品展示与种草片。 |
| `linkpix-happyhorse-clone` | HappyHorse 1.1 爆款视频复刻 &#124; LinkPix | `qhkit` | 强运镜转场控制，复刻抖音 TikTok 投放向爆款。 |
| `linkpix-grok-sales` | Grok 电商带货视频 &#124; LinkPix | `qhkit` | 网感话题向商品介绍视频，适合小红书抖音 TikTok Reels。 |
| `linkpix-grok-clone` | Grok 爆款视频复刻 &#124; LinkPix | `qhkit` | 挖爆款情绪爆点做老梗新拍，套用到自家商品。 |
| `linkpix-taobao-tmall-image` | 淘宝天猫 商品图、主图套图、详情图、活动图生成 &#124; LinkPix | `qhkit` | 淘系白底图、主图套图、详情页、直通车与钻展活动图。 |
| `linkpix-douyin-shop-image` | 抖音小店 商品图、主图套图、详情图、活动图生成 &#124; LinkPix | `qhkit` | 抖音主图、短视频封面、直播贴片与高饱和吸睛图。 |
| `linkpix-pinduoduo-image` | 拼多多 商品图、主图套图、详情图、活动图生成 &#124; LinkPix | `qhkit` | 拼多多白底图、满减海报与下沉市场强对比活动图。 |
| `linkpix-1688-image` | 1688 商品图、主图套图、详情图、活动图生成 &#124; LinkPix | `qhkit` | 1688 工厂风主图、参数图、细节拆解与多 SKU 组合图。 |
| `linkpix-jd-image` | 京东 商品图、主图套图、详情图、活动图生成 &#124; LinkPix | `qhkit` | 京东高质感主图、白底图、3C 参数图与营销 KV。 |
| `linkpix-amazon-image` | 亚马逊 商品图、主图套图、详情图、活动图生成 &#124; LinkPix | `qhkit` | Amazon 合规白底主图、主副图、A+ 与多语言卖点图。 |
| `linkpix-shopee-image` | Shopee 商品图、主图套图、详情图、活动图生成 &#124; LinkPix | `qhkit` | Shopee 方形主图、促销贴纸与东南亚多语言营销图。 |
| `linkpix-tiktok-shop-image` | TikTok Shop 商品图、主图套图、详情图、活动图生成 &#124; LinkPix | `qhkit` | TikTok Shop 封面、高点击主图与种草投流图。 |
| `linkpix-lazada-image` | Lazada 商品图、主图套图、详情图、活动图生成 &#124; LinkPix | `qhkit` | Lazada / LazMall 方图、节日大促与东南亚本地化海报。 |
| `linkpix-temu-image` | Temu 商品图、主图套图、详情图、活动图生成 &#124; LinkPix | `qhkit` | Temu 低价感主图、满减活动图与多 SKU 组合图。 |
| `linkpix-ozon-image` | Ozon 商品图、主图套图、详情图、活动图生成 &#124; LinkPix | `qhkit` | Ozon 合规白底图、俄文卖点图与实用场景图。 |
| `linkpix-wildberries-image` | Wildberries 商品图、主图套图、详情图、活动图生成 &#124; LinkPix | `qhkit` | Wildberries 俄语排版主图、白底图与街拍穿搭图。 |
| `linkpix-shein-image` | SHEIN 商品图、主图套图、详情图、活动图生成 &#124; LinkPix | `qhkit` | SHEIN 快时尚模特穿搭、平铺图与欧美风场景图。 |
| `linkpix-douyin-viral-video` | 抖音 爆款视频生成 &#124; LinkPix | `qhkit` | 抖音前 3 秒抓人的口播、切片、反转与测评带货视频。 |
| `linkpix-xiaohongshu-viral-video` | 小红书 爆款视频生成 &#124; LinkPix | `qhkit` | 小红书 Vlog 种草、开箱测评与氛围感短片。 |
| `linkpix-shipinhao-viral-video` | 视频号 爆款视频生成 &#124; LinkPix | `qhkit` | 视频号情感故事、好物分享与私域引流视频。 |
| `linkpix-tiktok-viral-video` | TikTok 爆款视频生成 &#124; LinkPix | `qhkit` | TikTok Shop / Ads 多语言口播、卡点变装与跨境种草。 |
| `linkpix-youtube-viral-video` | YouTube 爆款视频生成 &#124; LinkPix | `qhkit` | YouTube 开箱测评、品牌 TVC 与横屏深度种草。 |

</details>

<details>
<summary><b>GPT Image 2.6（11 个）</b></summary>

| 技能 | 名称 | 依赖 | 说明 |
|---|---|---|---|
| `linkpix-gpt-image-2-6-generate` | GPT Image 2.6 AI 图像生成 &#124; 文生图 图生图 智能修图 创意图片制作 | `qhkit` | 面向电商、设计、营销与办公场景，支持文字生图、参考图创作、背景替换、细节优化和创意修图，可制作商品图、海报、插画及场景效果图。 |
| `linkpix-gpt-image-2-6-ecom-main-image` | GPT Image 2.6 电商主图生成 &#124; 商品主图套图 &#124; 高点击率首图 &#124; SKU 图制作 | `qhkit` | 面向淘宝、天猫、拼多多、京东等渠道，制作商品首图、轮播套图和 SKU 图，可按商品参考图保留主体、材质与规格特征。 |
| `linkpix-gpt-image-2-6-amazon-image` | GPT Image 2.6 亚马逊主图生成 &#124; Listing 主副图 &#124; A + 页面图 &#124; 纯白底图 | `qhkit` | 面向亚马逊跨境卖家，按 Listing 主图、副图与 A+ 模块分别制作纯白背景商品图、场景图与卖点图。 |
| `linkpix-gpt-image-2-6-white-background` | GPT Image 2.6 电商白底图生成 &#124; 批量抠图去背景 &#124; 透明底图 &#124; 商品抠图 | `qhkit` | 按商品参考图制作纯白背景素材，支持多件商品逐件处理。透明底交付需验证实际 Alpha 通道，必要时对商品做独立分割。 |
| `linkpix-gpt-image-2-6-scene-image` | GPT Image 2.6 电商场景图生成 &#124; 背景替换 &#124; 场景合成 &#124; 营销场景图 | `qhkit` | 面向家居、美妆、数码、服饰等商品，基于参考图生成生活方式场景、替换背景并制作营销场景图。 |
| `linkpix-gpt-image-2-6-douyin-shop-image` | GPT Image 2.6 抖音小店主图生成 &#124; 短视频封面 &#124; 商城主图 &#124; 直播间贴片 | `qhkit` | 面向抖音电商制作商城商品主图、短视频带货封面和直播间贴片，按实际素材位调整商品构图和文案位置。 |
| `linkpix-gpt-image-2-6-ad-assets` | GPT Image 2.6 千川投流图生成 &#124; 直通车广告图 &#124; 信息流素材 &#124; 钻展图 | `qhkit` | 面向千川、直通车、信息流与钻展等版位，生成电商投放素材并制作可用于测试的创意变体。 |
| `linkpix-gpt-image-2-6-detail-image` | GPT Image 2.6 电商详情图生成 &#124; 卖点图 &#124; 详情页长图 &#124; 参数信息图 | `qhkit` | 将商品卖点、参数和使用场景拆成详情页首屏、卖点图、参数信息图与长图分段。 |
| `linkpix-gpt-image-2-6-crossborder-image` | GPT Image 2.6 跨境电商主图生成 &#124; Temu Shopee TikTok Ozon 多平台素材 | `qhkit` | 面向 Temu、Shopee、TikTok Shop、Ozon 等渠道生成商品首图和营销图，按站点拆分画幅、文案与语言版本。 |
| `linkpix-gpt-image-2-6-fashion-model` | GPT Image 2.6 电商模特图生成 &#124; 模特换装换脸 &#124; 服装试穿 &#124; 穿搭效果图 | `qhkit` | 面向服饰类目制作 AI 模特试穿与穿搭图，支持以服装和模特参考图组织换装、换脸或多风格模特生成。 |
| `linkpix-gpt-image-2-6-promo-poster` | GPT Image 2.6 电商促销海报生成 &#124; 大促活动图 &#124; 节日营销图 &#124; 折扣海报 | `qhkit` | 为双 11、618、黑五、圣诞等活动制作电商促销海报、折扣视觉与多版位营销素材。 |

</details>

<details>
<summary><b>青虎 AI 电商运营（44 个）</b></summary>

| 技能 | 名称 | 依赖 | 说明 |
|---|---|---|---|
| `qinghu-1688-sourcing` | 1688选品专家 &#124; 青虎AI | `MCP` | 支持1688平台，以图搜款、商品关键词搜索、商品详情查询 |
| `qinghu-ai-detector` | AI检测专家 &#124; 青虎AI | `MCP` | 实现文本、图片全方位 AI 生成内容的精准识别与真伪判定。 |
| `qinghu-amazon-asin-analyst` | 亚马逊-ASIN解析专家 &#124; 青虎AI | `MCP` | 查询商品 ASIN 详情，价格趋势等 |
| `qinghu-amazon-keyword-picker` | 亚马逊-关键词选品专家 &#124; 青虎AI | `MCP` | 摆脱传统的「以货找人」，转为「以词定款」。从买家的高频搜索词出发，锁定未被满足的蓝海需求，再反向溯源这些流量流向了哪些商品，打造纯粹依靠自然搜索驱动的单品。 |
| `qinghu-amazon-market-assessor` | 亚马逊-细分市场评估师 &#124; 青虎AI | `MCP` | 在决定进入某个品类前，调用市场大盘数据，分析该市场的容量、垄断程度、新品活跃度，出具市场准入可行性分析。 |
| `qinghu-amazon-trend-hunter` | 亚马逊-爆款趋势挖掘师 &#124; 青虎AI | `MCP` | 帮助选品开发人员在亚马逊海量商品中，基于特定条件过滤并挖掘出当前的爆款和潜力热卖单品。 |
| `qinghu-bilibili-social` | B站-社媒运营专家 &#124; 青虎AI | `MCP` | 实现「中长视频爆款脚本拆解 -> 弹幕舆情精准把控 -> 高黏性 UP 主投放匹配」的 B 站深度硬核种草。 |
| `qinghu-creator-data-engine` | 达人数据引擎 &#124; 青虎AI | `qhkit` | 输入博主主页链接，自动抓取抖音、小红书、B 站达人账号每日数据，实现达人账号全维度数据自动统计，涵盖账号基础数据与播放量核心指标，支持每日数据定时更新、标准化 Excel 导出，可完全替代人工手动统计工作，助力团队高效完成竞品账号与合作达人的日常监控管理 |
| `qinghu-door-outfit-change` | 女装开门换装爆款仿拍 &#124; 青虎AI | `qhkit` | 上传女装素材，快速生成开门换装变装视频。支持水印涂抹，成本低、出片快，适配女装带货与穿搭创作。 |
| `qinghu-douyin-bluesea-collector` | 抖音-蓝海爆品采集师 &#124; 青虎AI | `MCP` | 规避红海大词竞争，从小众高需求的细分场景切入选品。 |
| `qinghu-douyin-quick-listing` | 抖音-极速上货助手 &#124; 青虎AI | `MCP` | 自动采集1688热卖商品，一键上架到抖店 |
| `qinghu-douyin-social` | 抖音-社媒运营专家 &#124; 青虎AI | `MCP` | 实现「热点选题 -> 脚本卖点挖掘 -> 粉丝人群画像匹配」的抖音社媒内容引流与种草闭环。 |
| `qinghu-douyin-video-distribute` | 抖音-爆款视频跟卖与铺货专家 &#124; 青虎AI | `MCP` | 实现「爆款发现-链接采集-极速上架」链路打通，大幅缩短新品上架测试周期。 |
| `qinghu-duo-viral-video` | 双人爆款视频模仿 &#124; 青虎AI | `qhkit` | 完成双人带货视频制作，精准同步人物动作神态，优化画面画质，适配童装直播带货各类创作场景。 |
| `qinghu-ecom-sourcing` | AI电商选品上货 &#124; 青虎AI | `MCP` | 基于 AI 的智能选品与上货助手，覆盖 Amazon、TikTok Shop、Shopee、Ozon、1688 等多个电商平台，提供爆款挖掘、竞品分析、关键词选品、商品采集及智能上架等能力，帮助卖家提升运营效率。 |
| `qinghu-fengniao-cloud-number` | 蜂鸟云号管理专家 &#124; 青虎AI | `MCP` | 电商专用手机云号，即开即用、号码统一管理、安全稳定长期有效。 |
| `qinghu-image-deai-hd` | 图片高清写实去AI感 &#124; 青虎AI | `qhkit` | 极速出图，增强画面细节，去除图片AI油腻失真感，提升画面统一度，减少图像偏移，轻松打造写实高清图像 |
| `qinghu-image-upscale-detail` | 超清修复强化细节质感 &#124; 青虎AI | `qhkit` | 采用分块放大算法对各类图片超清修复放大，完整留存原图原有细节不篡改，适配商品、人像、景物等全品类图像优化 |
| `qinghu-image-watermark-remove` | 图片去水印 &#124; 青虎AI | `qhkit` | 极速版AI图片去水印工具，自动清除满屏和局部图片Logo、文字、图形水印，智能还原背景纹理，运行成功率100%，适配电商素材、自媒体配图处理 |
| `qinghu-model-outfit-restore` | 模特换装高一致性还原 &#124; 青虎AI | `qhkit` | 上传模特图与衣物图，一键完成精准换装。保持人物姿态、光影高度一致，细节还原到位，适配电商穿搭快速出图 |
| `qinghu-model-photo-realistic` | 模特图去AI感超写实 &#124; 青虎AI | `qhkit` | 高定版模特图洗图工具，去除AI感、提亮肤色、修复细节，还原真实皮肤质感，高清超分，适配电商模特图优化需求 |
| `qinghu-ozon-bluesea-hunter` | Ozon-蓝海赛道挖掘专家 &#124; 青虎AI | `MCP` | 卖家准备入局新品类或新开店铺时，避免盲目入局饱和红海，精准锁定增速最快的细分二级/三级类目。 |
| `qinghu-ozon-hot-product` | Ozon-爆款跟卖与选品大师 &#124; 青虎AI | `MCP` | 日常选品排查，快速定位当前市场上的爆款、飙升款产品，分析其价格带与销量，寻求同款跟卖或差异化改良机会。 |
| `qinghu-ozon-keyword-picker` | Ozon-关键词选品专家 &#124; 青虎AI | `MCP` | 从真实买家搜索需求出发选品，解决「做出来的产品没人搜」的痛点。 |
| `qinghu-ozon-shop-intercept` | Ozon-竞店截流专家 &#124; 青虎AI | `MCP` | 复刻对标店铺的选品逻辑与出单矩阵，实时截流对标店铺的潜力新品。 |
| `qinghu-rednote-social` | 小红书-社媒运营专家 &#124; 青虎AI | `MCP` | 构建「爆款笔记拆解 -> 种草痛点提取 -> 优质 KOC/KOL 筛选」的小红书高效种草与社媒矩阵搭建方案。 |
| `qinghu-shipinhao-social` | 视频号-社媒运营专家 &#124; 青虎AI | `MCP` | 基于视频号账号信息、视频合集及直播数据，实现「全景诊断、爆款拆解、互动分析、直播复盘」的视频号全链路运营优化。 |
| `qinghu-shopee-category-bluesea` | Shopee-类目蓝海挖掘专家 &#124; 青虎AI | `MCP` | 卖家准备进入新站点或新开店铺时，需要评估各大类目的市场容量和竞争激烈程度，寻找高增长、低竞争的蓝海细分类目。 |
| `qinghu-shopee-cross-site` | Shopee-跨站点拓客专家 &#124; 青虎AI | `MCP` | 一店多开（如台湾站卖家想拓展马来、泰国站），需要调研该品牌或同类商品在其他站点的分布与存活情况。 |
| `qinghu-shopee-decision` | Shopee-选品决策专家 &#124; 青虎AI | `MCP` | 针对重大项目立项，进行「大盘+竞店+爆款+搜词」的全景选品报告输出，一键完成多维度分析。 |
| `qinghu-shopee-hot-intercept` | Shopee-爆款截流跟卖大师 &#124; 青虎AI | `MCP` | 日常选品排查，快速定位当前东南亚各站点的爆款、飙升款产品，进行同款跟卖或差异化截流，并快速一键采集。 |
| `qinghu-shortvideo-data-engine` | 短视频数据引擎 &#124; 青虎AI | `qhkit` | 自动抓取抖音、小红书、B 站视频每日数据，实现短视频数据自动统计，覆盖视频播放、点赞、分享、收藏、评论全维度相关数据，支持定时更新并导出 Excel，全面替代手动统计，高效监测自有及竞品带货视频热度转化表现 |
| `qinghu-tiktok-bluesea-collector` | TikTok-蓝海爆品采集师 &#124; 青虎AI | `MCP` | 打通「选品-分析-采集」全链路，大幅缩短从看盘到上架刊登的工作流程。 |
| `qinghu-tiktok-decision` | TikTok-选品决策专家 &#124; 青虎AI | `MCP` | 跨多维度联动数据，提供最具可行性的 TikTok 选品报告与一键上架支持。 |
| `qinghu-tiktok-influencer` | TikTok-达人带货选品建联专家 &#124; 青虎AI | `MCP` | 精准匹配高 ROI 达人，避免盲目寄样，提高达人带货履约率与跑通率。 |
| `qinghu-tiktok-product-analyst` | TikTok-单品分析师 &#124; 青虎AI | `MCP` | 量化单品的全网爆发力与渠道依赖度，为货源采购与推广预算提供数据支撑。 |
| `qinghu-tiktok-social` | TikTok-社媒运营专家 &#124; 青虎AI | `MCP` | 监控TikTok行业热门话题与话题下的高赞爆款视频，拆解脚本结构、播放爆发力与互动亮点，为短视频创作提供选题与拍摄灵感。 |
| `qinghu-tiktok-video-clone` | TikTok-视频复刻专家 &#124; 青虎AI | `MCP` | 降低短视频脚本原创成本，快速复制经过市场验证的内容起量模板。 |
| `qinghu-tvc-ad-film` | 电影质感TVC广告大片 &#124; 青虎AI | `qhkit` | 面向电商商家、电商运营、社媒创作与广告创意者，上传产品图AI全自动生成 TVC 广告，支持多参数自定义，流程稳定成品率高，大幅缩减AI视频广告制作成本 |
| `qinghu-video-upscale-hd` | 商品视频画质超清提升 &#124; 青虎AI | `qhkit` | 一键实现视频高清放大与智能补帧，兼顾画质提升与音画同步，操作便捷高效 |
| `qinghu-viral-video-kids` | 爆款视频模仿(童装) &#124; 青虎AI | `qhkit` | 精准完成儿童模特动作迁移，适配各类孩童形象，细腻还原可爱灵动动作，快速制作优质童装带货短视频。 |
| `qinghu-viral-video-mens` | 爆款视频模仿(男装) &#124; 青虎AI | `qhkit` | 精准完成男装模特动作迁移，适配真人 / 虚拟形象，高效还原动作细节，快速制作优质男装带货短视频。 |
| `qinghu-viral-video-womens` | 爆款视频模仿(女装) &#124; 青虎AI | `qhkit` | 精准完成女装模特动作迁移，适配真人 / 虚拟形象，高效还原动作细节，快速制作优质女装带货短视频。 |
| `qinghu-workflow-apps` | AI电商工作流应用 &#124; 青虎AI | `qhkit` | 集成电商 AI 工作流应用，覆盖商品图片制作、视频生成、爆款仿拍、达人分析、数据洞察、商品优化等多个业务场景，通过标准化 AI 工作流帮助卖家自动完成复杂运营任务，全面提升内容生产与店铺运营效率。 |

</details>

<details>
<summary><b>青虎AI 数据工具（15 个，按平台合并，每个技能收齐该平台全部数据工具）</b></summary>

| 技能 | 名称 | 依赖 | 说明 |
|---|---|---|---|
| `qinghu-amazon-data` | 亚马逊-数据查询 &#124; 青虎AI | `qhkit mcp` | 一站查询亚马逊 ASIN 详情与历史趋势、评论、类目节点、类目市场与价格分布、卖家所属地、热卖产品与同行竞品、关键词挖掘与搜索趋势、ASIN 流量词与出单词反查，以及 Google Trends 关键词热度。 |
| `qinghu-tiktok-data` | TikTok-数据查询 &#124; 青虎AI | `qhkit mcp` | 一站查询 TikTok Shop 的站内搜索、商品与视频榜单、商品详情与评论、商品带货达人 / 视频 / 直播、达人筛选与详情、达人带货商品与视频、店铺商品与带货达人、视频详情与评论。 |
| `qinghu-shopee-market-data` | Shopee-类目与热搜词数据 &#124; 青虎AI | `qhkit mcp` | 查询 Shopee 站点大盘、一二三级类目、站点类目与子类目数据、类目榜单、类目每日与长期趋势、类目价格分布，以及热搜词库、热搜词榜单、详情、趋势、热销商品和商品引流词。 |
| `qinghu-shopee-brand-data` | Shopee-品牌数据 &#124; 青虎AI | `qhkit mcp` | 查询 Shopee 品牌库与品牌榜单、品牌详情、品牌站点 / 类目 / 价格分布、品牌每日与长期趋势、品牌热销商品与店铺。 |
| `qinghu-shopee-product-data` | Shopee-商品与店铺数据 &#124; 青虎AI | `qhkit mcp` | 查询 Shopee 商品榜单、商品详情、商品每日与长期趋势，以及店铺库与店铺榜单、店铺详情、热销商品、类目 / 品牌 / 价格分布、店铺每日与长期趋势。 |
| `qinghu-ozon-market-data` | Ozon-类目与关键词数据 &#124; 青虎AI | `qhkit mcp` | 查询 Ozon 一二三级类目、全站大盘趋势、行业热销榜、类目市场销售数据与行业趋势，以及热搜词榜单、关键词详情、关键词趋势和关键词关联商品。 |
| `qinghu-ozon-product-data` | Ozon-商品店铺与品牌数据 &#124; 青虎AI | `qhkit mcp` | 查询 Ozon 热销产品榜与中国专区产品榜、商品详情、销售趋势、信息追踪与流量词，店铺热销榜、店铺详情、商品列表与趋势，以及品牌 Top 榜、品牌详情与品牌商品销售。 |
| `qinghu-douyin-data` | 抖音-数据查询 &#124; 青虎AI | `qhkit mcp` | 一站查询抖音关键词搜视频、视频数据与播放量、视频评论，达人主页数据、主页视频与粉丝画像，话题详情与话题下视频、实时热搜榜，以及分享短链转换。 |
| `qinghu-rednote-data` | 小红书-数据查询 &#124; 青虎AI | `qhkit mcp` | 一站查询小红书关键词搜笔记、笔记数据与评论，博主数据与主页笔记，以及实时热搜榜。 |
| `qinghu-bilibili-data` | B站-数据查询 &#124; 青虎AI | `qhkit mcp` | 一站查询 B 站关键词搜视频、视频数据与评论，UP 主数据与投稿视频，以及实时热搜榜。 |
| `qinghu-shipinhao-data` | 视频号-数据查询 &#124; 青虎AI | `qhkit mcp` | 一站查询微信视频号账号主页资料与认证信息、账号作品列表与账号内搜索、作品详情与评论、作品分享链接、合集与合集内视频、直播回放与直播间详情，以及视频号 ID 转 username。 |
| `qinghu-hot-search` | 全网热榜 &#124; 青虎AI | `qhkit mcp` | 一次拉取百度热榜、微博热搜、抖音热搜、小红书热搜、B 站热搜的实时榜单，用于追热点、找选题和跨平台对比热度。 |
| `qinghu-rednote-publish-code` | 小红书-种草码生成 &#124; 青虎AI | `qhkit mcp` | 把标题、正文、图片或视频生成小红书种草码，浏览器扫码一键跳转小红书并自动加载笔记内容。 |
| `qinghu-ai-image-detect` | AI生成图片检测 &#124; 青虎AI | `qhkit mcp` | 检测图片是否由 AI 生成，返回 AI 生成置信度（0–1，越接近 1 越可能是 AI 图）。 |
| `qinghu-ai-text-detect` | AI生成文本检测 &#124; 青虎AI | `qhkit mcp` | 检测文本的 AI / 人工占比，返回整体 AI 置信度、疑似 AI 占比、各类型占比和分段明细。 |

</details>

<details>
<summary><b>全能入口（1 个）</b></summary>

| 技能 | 名称 | 依赖 | 说明 |
|---|---|---|---|
| `linkpix` | LinkPix：电商 AI 爆款素材生成 | `qhkit` | 5分钟量产高转化爆款素材。通过 AI 快速生成商品主图、详情图、广告素材和带货短视频，并支持图生视频、爆款视频复刻、角色替换、跨境视频翻译、视频转图文、分镜生成及视频画质处理，并可调用青虎工作台的 AI 工作流应用（爆款视频模仿、TVC 广告大片、模特换装、超清修复、去水印、短视频与达人数据引擎）。 |

</details>

<details>
<summary><b>青虎AI 素材与全能入口（44 个）</b></summary>

| 技能 | 名称 | 依赖 | 说明 |
|---|---|---|---|
| `qinghu-ad-film` | AI商品广告大片 &#124; TVC生成 &#124; 电影级广告 &#124; 品牌宣传片 &#124; 青虎AI | `qhkit` | 快速生成电影级商品广告视频。 |
| `qinghu-ai` | 青虎AI | `qhkit` | 5分钟量产高转化爆款素材。通过 AI 快速生成商品主图、详情图、广告素材和带货短视频，并支持图生视频、爆款视频复刻、角色替换、跨境视频翻译、视频转图文、分镜生成及视频画质处理，并可调用青虎工作台的 AI 工作流应用（爆款视频模仿、TVC 广告大片、模特换装、超清修复、去水印、短视频与达人数据引擎）。 |
| `qinghu-background-swap` | 电商背景替换 &#124; 换背景 &#124; 一键替换背景 &#124; 场景合成 &#124; 青虎AI | `qhkit` | 智能识别商品主体，一键替换图片背景，快速生成不同风格的营销场景图，无需PS即可完成专业级商品图片制作。 |
| `qinghu-clothing-recolor` | AI电商服装换色 &#124; 服装换色 &#124; 换颜色 &#124; SKU换色 &#124; 青虎AI | `qhkit` | 一键生成服装不同颜色版本，保持版型、材质及光影一致，无需重新拍摄即可完成SKU图片制作。 |
| `qinghu-detail-page` | 电商详情图生成 &#124; 详情页长图 &#124; 卖点图 &#124; 高转化详情 &#124; 青虎AI | `qhkit` | 自动生成商品详情页图片，整合卖点、场景、参数及营销内容，帮助卖家快速制作高转化详情页。 |
| `qinghu-detail-page-clone` | 电商详情页复刻 &#124; 详情页模仿 &#124; 高转化设计 &#124; 竞品详情 &#124; 青虎AI | `qhkit` | 智能分析优秀商品详情页设计，快速生成同类型布局及视觉风格，提高详情页制作效率。 |
| `qinghu-ecom-image` | AI生成电商图 &#124; 电商主图 &#124; 电商详情图 &#124; 电商白底图 &#124; 电商活动图 &#124; 青虎AI | `qhkit` | 专为电商卖家打造的 AI 图像创作工具。只需一张产品图，即可一键完成商品主图+轮播图+商品详情图制作。帮助卖家快速制作适用于抖音、淘宝天猫、拼多多、京东、1688、Amazon、TikTok、Shopee、Ozon 等平台的商品图。 |
| `qinghu-ecom-video` | AI电商带货视频 &#124; 口播视频 &#124; 商品促销视频 &#124; 商品测评视频 &#124; 青虎AI | `qhkit` | 专为电商卖家打造的 AI 视频创作工具，一键生成商品展示视频、带货短视频、品牌宣传片和广告素材，支持 AI 脚本、分镜、配音、字幕及视频优化，适用于 TikTok、抖音、Amazon、Shopee 等平台。 |
| `qinghu-image-ad-assets` | AI电商图文广告 &#124; 图文广告 &#124; 营销图文 &#124; 广告海报生成 &#124; 青虎AI | `qhkit` | 自动生成适用于电商推广及广告投放的图文营销素材，提高内容创作效率。 |
| `qinghu-image-compress` | AI图片压缩 &#124; 批量压缩 &#124; 减小体积 &#124; 优化加载 &#124; 青虎AI | `本地` | 智能压缩图片体积，在保证画质的同时减少文件大小，提高网页加载及上传效率。 |
| `qinghu-image-eraser` | 商品图消除 &#124; 去水印 &#124; 去除杂物 &#124; 智能擦除 &#124; 青虎AI | `qhkit` | 智能擦除图片中的人物、水印、文字及杂物，并自动补全背景，轻松完成商品修图与素材优化。 |
| `qinghu-image-generate` | AI电商图像生成 &#124; 商品图生成 &#124; 产品图 &#124; 素材生成 &#124; 青虎AI | `qhkit` | 按文字描述直出商业级电商图片，支持参考图（图生图），多个画质取向不同的模型可选（含智慧模型2.6 / GPT Image 2.6），覆盖从快速出图到极致效果的全部场景。 |
| `qinghu-image-text-edit` | 电商图文字修改 &#124; 图片改字 &#124; 替换文字 &#124; 修改价格文字 &#124; 青虎AI | `qhkit` | 自动识别并修改图片中的文字内容，无需重新设计图片，快速替换标题、价格、卖点及促销信息。 |
| `qinghu-image-translate` | 电商图片翻译 &#124; 图片文字翻译 &#124; 多语言本地化 &#124; 跨境翻译 &#124; 青虎AI | `qhkit` | 批量翻译商品图片中的文字内容，自动保持原有版式与设计风格，帮助跨境卖家快速完成多语言商品本地化。 |
| `qinghu-image-variations` | 电商图裂变 &#124; 图片裂变 &#124; 多版本生成 &#124; 广告素材裂变 &#124; 青虎AI | `qhkit` | 基于一张商品图快速生成多种营销版本，支持不同背景、布局和设计风格，轻松制作丰富的广告素材。 |
| `qinghu-image-watermark-add` | AI图片加水印 &#124; 批量水印 &#124; 版权水印 &#124; 品牌水印 &#124; 青虎AI | `本地` | 为商品图片批量添加品牌Logo或版权水印，保护原创素材，提升品牌辨识度。 |
| `qinghu-main-image-clone` | 电商爆款主图复刻 &#124; 主图模仿 &#124; 高点击主图 &#124; 竞品图复刻 &#124; 青虎AI | `qhkit` | 参考爆款商品图片，智能分析设计风格并生成相似视觉效果，帮助卖家快速打造高点击率主图。 |
| `qinghu-main-image-optimize` | AI电商主图优化 &#124; 主图美化 &#124; 点击率提升 &#124; 图片增强 &#124; 青虎AI | `qhkit` | AI自动优化商品主图构图、光影、质感及细节，提升商品吸引力，提高点击率与转化率。 |
| `qinghu-main-image-set` | AI电商主图轮播图 &#124; 主图套图 &#124; 商品首图 &#124; SKU图生成 &#124; 青虎AI | `qhkit` | 智能识别商品主体，根据产品图一键快速生成不同图片类型，不同电商平台风格的主图+轮播图。无需写提示词，即刻完成专业级商品图片制作。 |
| `qinghu-marketing-assets` | AI生成电商营销素材 &#124; 千川投流素材 &#124; 直通车图 &#124; 节日活动图 &#124; 青虎AI | `qhkit` | 一站式 AI 电商营销素材生成工具，支持商品主图、场景图、详情页、促销海报、广告图片等多种素材创作，帮助卖家快速完成商品包装、活动推广和品牌营销，提升内容制作效率。 |
| `qinghu-media-tools` | AI视频处理工具、图像处理工具 &#124; 青虎AI | `qhkit` | 提供视频和图片智能处理能力，支持去水印、去字幕、超清修复、抠图、换背景、图片压缩、文字修改等多项功能，帮助电商卖家快速完成素材优化与二次创作。 |
| `qinghu-model-face-swap` | AI电商模特换脸 &#124; AI换脸 &#124; 替换模特 &#124; 换脸工具 &#124; 青虎AI | `qhkit` | 在保持服装、姿势不变的前提下，一键替换模特形象，支持不同国家、肤色及年龄，满足跨境电商本地化展示需求。 |
| `qinghu-model-outfit-swap` | AI电商模特换装 &#124; AI换装 &#124; 服装试穿 &#124; 换装工具 &#124; 青虎AI | `qhkit` | 上传服装即可生成真人试穿效果，支持不同模特、体型和国家风格，帮助服装卖家快速制作商品展示图。 |
| `qinghu-model-pose-set` | 电商服装多姿势套图 &#124; 模特姿势生成 &#124; 多角度展示 &#124; 服装套图 &#124; 青虎AI | `qhkit` | 自动生成多种模特姿势及展示角度，丰富商品展示效果，适用于服装详情页及社交媒体营销。 |
| `qinghu-pod-assets` | AI生成电商pod素材 &#124; 印花提取 &#124; 印花贴合 &#124; 印花裂变 &#124; 青虎AI | `qhkit` | 面向 POD（Print on Demand）卖家的 AI 设计工具，支持印花提取、印花贴合、印花裂变、商品效果图生成等功能，帮助快速完成服饰、家居、饰品等 POD 商品设计与上架。 |
| `qinghu-pod-pattern-apply` | 电商印花贴合 &#124; 智能贴合 &#124; 服装印花合成 &#124; 商品效果图 &#124; 青虎AI | `qhkit` | 自动将印花精准贴合到服装、帽子、杯子等商品，快速生成真实展示效果图。 |
| `qinghu-pod-pattern-extract` | 电商印花提取 &#124; 图案提取 &#124; POD印花 &#124; 高清印花 &#124; 青虎AI | `qhkit` | 一键提取图片中的印花图案，生成高清可编辑素材，适用于POD定制及服装设计。 |
| `qinghu-pod-pattern-variations` | 电商印花裂变 &#124; 印花多版本 &#124; 图案裂变 &#124; POD设计 &#124; 青虎AI | `qhkit` | 基于一个印花快速生成多个设计版本，支持不同风格、颜色及元素组合，提高设计效率。 |
| `qinghu-product-swap` | 电商商品替换 &#124; 替换产品 &#124; 保留场景换品 &#124; 素材复用 &#124; 青虎AI | `qhkit` | 一键替换图片中的商品主体，自动保留场景、构图及光影效果，大幅提升商品素材复用效率。 |
| `qinghu-promo-poster` | 电商促销海报 &#124; 营销海报 &#124; 大促海报 &#124; 活动图生成 &#124; 青虎AI | `qhkit` | 快速生成双11、黑五、圣诞节等营销活动海报，适用于新品发布、促销活动及品牌宣传。 |
| `qinghu-sales-script` | AI电商带货脚本 &#124; 脚本生成 &#124; 口播文案 &#124; 种草脚本 &#124; 青虎AI | `qhkit` | 根据商品卖点自动生成带货文案，支持口播、种草、测评、剧情等多种视频脚本风格。 |
| `qinghu-sales-video` | AI电商带货视频 &#124; 带货视频生成 &#124; 商品展示视频 &#124; 短视频带货 &#124; 青虎AI | `qhkit` | 上传商品素材即可自动生成带货短视频，支持AI脚本、配音、字幕及转场，适用于TikTok、抖音等平台。 |
| `qinghu-scene-image` | 电商场景图生成 &#124; 场景合成 &#124; 商品场景 &#124; 营销场景图 &#124; 青虎AI | `qhkit` | 根据商品自动生成真实、高质感的商品场景图，适用于家居、美妆、服饰、数码等行业，提高商品点击率和转化率。 |
| `qinghu-storyboard` | AI视频分镜 &#124; 分镜图生成 &#124; 镜头设计 &#124; 运镜方案 &#124; 青虎AI | `qhkit` | 自动生成完整视频分镜方案，包含镜头设计、运镜建议及文案脚本，提升视频制作效率。 |
| `qinghu-video-ad-assets` | AI电商视频广告 &#124; 视频广告素材 &#124; 信息流广告 &#124; 广告视频生成 &#124; 青虎AI | `qhkit` | 根据商品信息快速生成广告视频素材，适用于信息流广告、品牌推广及社交媒体营销。 |
| `qinghu-video-audio-extract` | AI视频音频提取 &#124; 提取背景音乐 &#124; 人声提取 &#124; 视频转音频 &#124; 青虎AI | `qhkit` + `本地` | 快速提取视频中的背景音乐、人声及音频内容，方便二次编辑和内容创作。 |
| `qinghu-video-role-swap` | AI视频角色替换 &#124; 换人 &#124; 人物替换 &#124; 角色换脸 &#124; 模特换脸 &#124; 青虎AI | `qhkit` | 上传原视频及新角色图，一键替换原视频中的人物角色。 |
| `qinghu-video-subtitle-remove` | AI视频去字幕 &#124; 消除字幕 &#124; 去除字幕 &#124; 视频无字幕 &#124; 青虎AI | `qhkit` | 自动识别并去除视频字幕，智能修复画面，生成无字幕视频素材。 |
| `qinghu-video-translate` | AI视频翻译 &#124; 视频字幕翻译 &#124; 视频语音翻译 &#124; 视频本地化 &#124; 青虎AI | `qhkit` | 自动识别视频语音并翻译为多国语言，支持AI配音，帮助视频快速面向全球市场。 |
| `qinghu-video-upscale` | AI视频超清修复 &#124; 画质提升 &#124; 超分辨率 &#124; 视频增强 &#124; 青虎AI | `qhkit` | AI提升视频分辨率与画质，修复模糊、噪点及压缩痕迹，让视频更加清晰细腻。 |
| `qinghu-video-watermark-remove` | AI视频去水印 &#124; 去水印 &#124; 去除水印 &#124; 视频水印移除 &#124; 青虎AI | `qhkit` | 一键去除视频水印，保持视频画质清晰，适用于素材整理及二次创作。 |
| `qinghu-viral-video-clone` | AI爆款视频复刻 &#124; 爆款模仿 &#124; 热门视频复刻 &#124; 视频二创 &#124; 青虎AI | `qhkit` | 智能分析热门短视频内容，一键复刻视频风格、节奏及镜头语言，快速打造同类型营销视频。 |
| `qinghu-viral-video-toolkit` | AI爆款视频复刻、音频提取 &#124; 青虎AI | `qhkit` + `本地` | 智能分析热门短视频内容，一键复刻视频风格、镜头节奏和创意表现，同时支持视频音频提取，帮助卖家快速打造爆款营销内容，提高短视频创作效率。 |
| `qinghu-white-background` | 电商白底图生成 &#124; 批量抠图 &#124; 去背景 &#124; 透明底图 &#124; 青虎AI | `qhkit` | 支持批量上传商品图片，一键完成高精度抠图，自动生成白底图，大幅提升商品图片处理效率。 |

</details>

## 其他分发渠道

同一批技能也发布在：

- [腾讯 SkillHub](https://www.skillhub.cn)
- [1688 AlphaClaw Hub](https://skill.alphashop.cn)
- [ClawHub](https://clawhub.ai) —— `@autoagc`

## 技能格式

遵循 Agent Skills 通用规范：每个技能是一个目录，含 `SKILL.md`（必需）及可选的
`references/`、`scripts/`、`assets/`。目录名与 frontmatter `name` 保持一致。

## 维护技能清单

新增或删除技能后运行 `node scripts/sync_catalog.mjs`，同步 README 与两个完整 slug 索引。
运行 `node scripts/sync_catalog.mjs --check` 检查清单是否遗漏。
使用 `--out` 前要求 qhkit 0.15.0 或更高版本；出现版本门禁时按技能正文升级 CLI。

## 许可

[MIT](LICENSE) © 青虎AI
