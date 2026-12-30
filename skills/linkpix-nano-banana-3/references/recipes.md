# Nano Banana 3（专图模型3）高质感生图与图生图实操配方

> 生产模型映射：`modelLabel: "专图模型3"`（底层引擎 `nano-banana-3` / Gemini 3，支持 1K/2K/4K 与全电商平台画幅；单条提示词上限 5,000 字节；实时活动折扣与精确积分以 `qhkit promo models '{"category":"image"}'` 与 `qhkit image estimate` 返回为准）。

## 配方一：商业摄影级文生图 + 精准中文标题（免费号 100% 一次跑通）

```json
{
  "modelLabel": "专图模型3",
  "prompt": "高端商业棚拍静物摄影，冰蓝磨砂玻璃精华瓶斜倚在白色大理石纹理石块上，四周点缀清透水珠与柔和折射光斑，上方留白区域排布精致衬线中文主标题「净澈焕光」，副标题「28天修护肌底」，极简留白高级感，85mm微距镜头，真实接触阴影，无多余杂物与乱码",
  "sizePreset": "3:4",
  "quality": "2K",
  "imageCount": 1
}
```

```bash
# Step 1：核对实时模型清单、优惠活动与可用尺寸
qhkit image options '{"queryParams":["modelLabel","sizePreset","imageCount"]}'
qhkit promo models '{"category":"image"}'

# Step 2：同参数精准报价（不扣分），展示预计扣分并征得用户确认
qhkit image estimate @nb3.json

# Step 3：用户确认后提交生成（image generate 自带轮询，完成后返回真实成图 URL）
qhkit image generate @nb3.json --out result.json
```

## 配方二：多参考图图生图（严锁商品外观 + 换场景/光影）

```json
{
  "modelLabel": "专图模型3",
  "uploadedImages": ["./商品白底图.jpg", "./目标场景氛围参考.jpg"],
  "prompt": "严格保持图1商品的轮廓比例、品牌标识、包装文字与材质反光完全不变，将其自然置入图2的清晨木质吧台自然光场景中，补充真实的桌面接触投影与柔和环境反射光，电商详情主图级清晰度",
  "sizePreset": "1:1",
  "quality": "2K",
  "imageCount": 1
}
```

## 配方三：4K 超清大片 / 电商全平台精准尺寸出图

`专图模型3` 原生内置 1K / 2K / 4K 全档位及主流电商平台预设尺寸（包括 `1:1` 淘宝/天猫/京东/拼多多/抖音/Amazon/Shopee/TikTok Shop/Temu/Ozon/Wildberries，以及 `2:3`、`3:2`、`3:4`、`4:3`、`4:5`、`9:16`、`16:9`、`21:9`）：

```json
{
  "modelLabel": "专图模型3",
  "prompt": "电影级广角商业海报，哑光黑钛合金无线降噪耳机悬浮于深邃石墨灰光影空间中，细腻金属拉丝与皮革纹理纤毫毕现，冷暖双色轮廓光勾勒立体质感，超精细8K级纹理细节",
  "sizePreset": "16:9",
  "quality": "4K",
  "imageCount": 1
}
```

## 配方四：搭配 `image-batch` 做批量替换 / 主图复刻 / 服装姿势套图

`专图模型3` 支持 `image-batch` 全系批量玩法（免费体验账号先逐条单张验证；开通会员后可多张并发）：

```bash
# 先查批量玩法枚举与参数说明
qhkit image-batch options

# 示例：批量替换（把新商品替换到参考主图构图中）
qhkit image-batch estimate '{"mode":"批量替换","modelLabel":"专图模型3","uploadedImages":["./参考构图.jpg","./我的商品.jpg"]}'
```

## 质量自检清单

- [ ] `modelLabel` 已核对 `options` 实时返回（当前为 `专图模型3`），未凭记忆手写错误型号；
- [ ] 需要画中文文案时，将文字控制在 **4–12 字**并用中文引号「」包裹，明确位置与字体风格；
- [ ] 首次试稿默认 `imageCount: 1`（确认满意后再切 4K 或开通会员批量多张并发）；
- [ ] 回复交付时附真实成图公网 URL、实际尺寸、实扣 `credits`，并原样透传 `balanceNotice`（如有）。
