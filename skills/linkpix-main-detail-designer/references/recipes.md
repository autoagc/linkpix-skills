# 高转化 6 屏详情页 FABE 视觉骨架与实操配方

## 一、6 屏标准转化结构
- **第 1 屏（首屏定调）**：一句话核心差异化利益 + 氛围主视觉大片；
- **第 2 屏（痛点共鸣）**：传统方案痛点 vs 本品解决效果直观左右/上下对比；
- **第 3–4 屏（核心工艺与实证）**：核心卖点特写放大 + 结构拆解/数据图标可视化；
- **第 5 屏（多场景应用）**：覆盖 2–3 个高频人群与使用场景；
- **第 6 屏（规格参数与信任收束）**：清晰尺码/配置清单 + 极简品质承诺。

## 二、单屏详情视觉生成示例（`detail_p1.json`）

```json
{
  "modelLabel": "智慧模型2.6",
  "uploadedImages": ["./商品原图.jpg"],
  "prompt": "高端电商详情页首屏设计，2:3 竖版长图，暖灰极简家居调性。画面中下方大特写展示参考图中的静音加湿器，细腻微米水雾在柔光下缓缓升起，严格保留机身造型与材质细节；顶部居中精致宋体中文大字「整夜润泽 无声好眠」，副标题「28dB 轻音运行 · 纳米细腻不打湿桌面」，排版克制干净无错字",
  "sizePreset": "2:3",
  "quality": "2K",
  "imageCount": 2
}
```

```bash
qhkit image options '{"queryParams":["modelLabel","sizePreset","imageCount"]}'
qhkit image estimate @detail_p1.json
qhkit image generate @detail_p1.json --out detail_result.json
```
