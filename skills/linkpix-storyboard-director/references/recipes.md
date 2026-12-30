# 专业分镜故事板 → 动态成片端到端配方

## 配方一：两段式分镜剧本 + 故事板出图（`storyboard`）

```bash
# Step 1：查询分镜选项并估价（先出剧本，确认后再出分镜图）
qhkit storyboard options '{"queryParams":["aspectRatio","style"]}'
qhkit storyboard estimate '{"prompt":"30秒新中式茶饮品牌治愈短片：雨后竹林茶室，年轻茶艺师温杯冲泡，热气升腾，都市白领推门卸下疲惫露出微笑","duration":30}'

# Step 2：经用户确认后先生成分镜剧本，展示逐镜文案供用户微调
qhkit storyboard script @sb_script.json --out sb_script_out.json

# Step 3：剧本确认后再生成连贯故事板分镜图
qhkit storyboard generate @sb_gen.json --out sb_imgs.json
```

## 配方二：故事板分镜图直通 HappyWan 45 秒有声成片

```json
{
  "modelLabel": "HappyWan",
  "duration": 30,
  "orientationLabel": "横屏 16:9",
  "uploadedImages": ["./分镜1.png", "./分镜2.png", "./分镜3.png"],
  "prompt": "严格延续分镜参考图中的新中式青绿暖光色调与人物服饰一致性。[0-10秒] 雨滴轻叩窗棂，特写紫砂壶注入清亮茶汤，真实水流与雨声；[10-20秒] 镜头缓推至茶艺师微笑奉茶；[20-30秒] 顾客轻啜一口舒展眉头，轻柔古筝收尾，画外音「一盏清茶，安放都市喧嚣」。"
}
```
