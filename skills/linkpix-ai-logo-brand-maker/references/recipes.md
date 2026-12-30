# 高辨识度 Logo、App 图标与 VI 样机设计配方

## 配方一：现代极简几何品牌 Logo（易缩放、无杂讯）

```json
{
  "modelLabel": "智慧模型2.6",
  "prompt": "极简现代品牌 Logo 设计，纯白干净背景，居中放置一枚由锐利几何折线与海浪曲线融合而成的抽象字母标志，深海蓝与电光青渐变配色，扁平矢量美学、对称平衡、留白充足，无多余阴影、无杂乱装饰、无多余文字",
  "sizePreset": "1:1",
  "quality": "2K",
  "imageCount": 4
}
```

## 配方二：定稿 Logo 一键延展商业 VI 样机图

```json
{
  "modelLabel": "智慧模型2.6",
  "uploadedImages": ["./定稿Logo.png"],
  "prompt": "高端品牌 VI 视觉样机摄影，浅灰极简大理石桌面俯拍，摆放印有参考图 Logo 的哑光白精品包装盒、烫银名片与磨砂帆布手提袋，严格保持参考图 Logo 形状与配色准确无变形，柔和商业棚拍光",
  "sizePreset": "16:9",
  "quality": "2K",
  "imageCount": 2
}
```

```bash
qhkit image options '{"queryParams":["modelLabel","sizePreset","imageCount"]}'
qhkit image estimate @logo.json
qhkit image generate @logo.json --out logo_result.json
```
