# 图生图核心控制公式（锁主体、换风格/换场景零崩坏）

## 配方一：风格迁移 / 商业氛围重绘

```json
{
  "modelLabel": "智慧模型2.6",
  "uploadedImages": ["./原图.jpg"],
  "prompt": "严格保持参考图中的主体姿势、构图比例与核心轮廓不变，将画面整体转为电影级新海诚风格清新光影插画，通透蓝天白云与细腻体积光，边缘干净自然，高细节 2K 画质",
  "sizePreset": "3:4",
  "quality": "2K",
  "imageCount": 2
}
```

## 配方二：双图融合（图1主体 + 图2场景构图）

```json
{
  "modelLabel": "智慧模型2.6",
  "uploadedImages": ["./我的主体图.jpg", "./参考场景图.jpg"],
  "prompt": "将图1中的主体自然替换置入图2的场景中心位置，严格保持图1外观细节、配色与材质比例，完全匹配图2的暖色斜射光方向、阴影软硬度与景深虚化，无抠图白边与违和感",
  "sizePreset": "1:1",
  "quality": "2K",
  "imageCount": 2
}
```

```bash
qhkit image options '{"queryParams":["modelLabel","sizePreset","imageCount"]}'
qhkit image estimate @i2i.json
qhkit image generate @i2i.json --out i2i_result.json
```
