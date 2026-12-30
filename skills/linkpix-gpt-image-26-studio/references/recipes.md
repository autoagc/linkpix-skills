# GPT Image 2.6（智慧模型 2.6）高质感生图与图生图配方

## 配方一：4K 商业摄影与精准中文文字渲染

```json
{
  "modelLabel": "智慧模型2.6",
  "prompt": "商业静物摄影，磨砂黑陶瓷手冲咖啡壶置于胡桃木桌面上，清晨斜射自然窗光勾勒蒸汽轮廓，右上角极简无衬线中文字体「慢享此刻」，副标题「手冲精品风味」，浅景深电影色调，85mm 镜头质感，画面干净无多余水印",
  "sizePreset": "3:4",
  "quality": "2K",
  "imageCount": 2
}
```

```bash
# Step 1：核对实时模型清单与支持尺寸
qhkit image options '{"queryParams":["modelLabel","sizePreset","imageCount"]}'
qhkit promo models '{"category":"image"}'

# Step 2：同参数精准报价（不扣分）并征得用户确认
qhkit image estimate @gpt26.json

# Step 3：提交生成（image generate 自带轮询，直接返回公网成图 URL）
qhkit image generate @gpt26.json --out result.json
```

## 配方二：多参考图图生图（锁定主体外观 + 换场景/光影）

```json
{
  "modelLabel": "智慧模型2.6",
  "uploadedImages": ["./主体图.jpg", "./目标场景氛围图.jpg"],
  "prompt": "严格保留图1主体的外轮廓、材质细节与标志结构，将其自然融入图2的极简北欧晨光室内场景，地面呈现真实柔和接触投影与环境反光，商业棚拍级清晰度",
  "sizePreset": "1:1",
  "quality": "2K",
  "imageCount": 2
}
```

## 质量自检清单
- [ ] 中文标题尽量控制在 **4–12 字**并用中文引号「」包裹，大幅提升文字渲染准确率；
- [ ] 先用 `1K` 快速验构图（低成本试稿），定稿后再切 `2K`/`4K` 出终图；
- [ ] 同一轮回复附上真实成图 URL、分辨率与实扣 `credits`。
