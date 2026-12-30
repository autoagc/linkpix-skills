# 即梦（Seedream 5.0）东方美学摄影与图生图配方

## 配方一：自然胶片感东方人像 / 生活方式大片

```json
{
  "modelLabel": "图片 5.0 Flash",
  "prompt": "中画幅胶片人像摄影，秋日午后暖阳穿过老洋房百叶窗，身着米白羊绒针织衫的年轻女性在书桌旁手捧陶瓷茶杯自然微笑，细腻通透肤质与真实发丝光，富士胶片柔和色调，85mm f/1.8 浅景深虚化，无过度磨皮与塑料 AI 感",
  "sizePreset": "3:4",
  "quality": "2K",
  "imageCount": 2
}
```

## 配方二：低成本多案探索 → 高精定稿流程

```bash
# Step 1：先查询实时目录中 Seedream 5.0 对应完整 modelLabel（逐字传参）
qhkit image options '{"queryParams":["modelLabel","sizePreset","imageCount"]}'
qhkit promo models '{"category":"image"}'

# Step 2：同参数精准报价并确认
qhkit image estimate @jimeng.json

# Step 3：提交生成并直接获取成图直链
qhkit image generate @jimeng.json --out jimeng_result.json
```
