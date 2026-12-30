# 1 张实拍图 → 全套电商上架套图标准流水线

## 一、高转化 5 张主图黄金排布
1. **图1（点击首图）**：商品居中放大占画幅 65%，强对比高级场景 + ≤8 字核心痛点利益大字；
2. **图2（核心场景图）**：真实使用场景代入（桌面/户外/居家），自然生活光；
3. **图3（材质细节图）**：微距特写放大工艺、接口、纹理与用料，建立信任感；
4. **图4（参数对比/尺寸图）**：清晰标注尺寸规格或使用前后效果对比；
5. **图5（礼盒/规格全家福）**：完整配件与包装展示，提升价值感。

## 二、标准执行命令

```json
{
  "modelLabel": "智慧模型2.6",
  "uploadedImages": ["./商品原图.jpg"],
  "prompt": "电商高点击商业首图，1:1 构图。将参考图中的便携榨汁杯置于清晨阳光大理石料理台中央，周围点缀新鲜切开草莓与冰块水珠，严格保持杯身外观、材质与配色不变；顶部简洁无衬线中文大字「40秒鲜榨随行」，小字「无线续航 · 一键自清洁」，商业棚拍级锐利光影",
  "sizePreset": "1:1",
  "quality": "2K",
  "imageCount": 2
}
```

```bash
qhkit image options '{"queryParams":["modelLabel","sizePreset","imageCount"]}'
qhkit promo models '{"category":"image"}'
qhkit image estimate @listing_set.json
qhkit image generate @listing_set.json --out listing_result.json
```
