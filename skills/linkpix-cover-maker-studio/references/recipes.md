# 多平台爆款封面构图法则与实操配方

## 配方一：公众号文章高级感头图（兼顾 2.35:1 居中安全区与 1:1 次条裁切）

```json
{
  "modelLabel": "智慧模型2.6",
  "prompt": "科技商业深度文章封面图，16:9 横版，核心主体严格集中在画面中央 1:1 安全区内。深邃午夜蓝背景搭配发光极光数据网格与悬浮玻璃质感立体几何核心，画面干净留白充裕，无杂乱小字，苹果发布会级精致质感",
  "sizePreset": "16:9",
  "quality": "2K",
  "imageCount": 2
}
```

## 配方二：3:4 竖版高点击图文/视频封面（清晰中文大字）

```json
{
  "modelLabel": "智慧模型2.6",
  "uploadedImages": ["./主体实拍图.jpg"],
  "prompt": "3:4 竖版高点击种草封面，干净奶油白微暖光影，参考图主体清晰居中放大突出质感；顶部醒目粗体黑字「打工人必看效率神器」，下方亮橙色胶囊标签「亲测省一半时间」，字体笔画锐利无乱码，高级杂志排版感",
  "sizePreset": "3:4",
  "quality": "2K",
  "imageCount": 2
}
```

```bash
qhkit image options '{"queryParams":["modelLabel","sizePreset","imageCount"]}'
qhkit image estimate @cover.json
qhkit image generate @cover.json --out cover_result.json
```
