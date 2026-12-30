# AI 漫剧「三视图锁脸 + 45秒有声连载」工业化配方

## Step 1：先出主角三视图资产板（杜绝跨镜头崩脸）

```json
{
  "modelLabel": "智慧模型2.6",
  "prompt": "国风厚涂赛璐璐角色设定三视图（正面、侧面、背面），玄衣银纹剑客少年，高马尾黑发、锐利剑眉、腰佩青玉长剑，统一平光纯浅灰背景，精细服饰纹样与配色完全一致，动画电影级美术设定",
  "sizePreset": "16:9",
  "quality": "2K",
  "imageCount": 1
}
```

## Step 2：用角色设定图 + 场景图直出 30–45 秒有声漫剧（HappyWan 低至 ¥0.09/秒）

```json
{
  "modelLabel": "HappyWan",
  "duration": 30,
  "orientationLabel": "竖屏 9:16",
  "uploadedImages": ["./主角三视图.png", "./雨夜客栈场景.png"],
  "prompt": "国风厚涂动画电影质感，严格锁定参考图中玄衣银纹剑客的面容、高马尾与服饰细节。[0-8秒] 暴雨竹林客栈檐下，特写少年冷峻侧脸，雷声轰鸣，低沉磁性男声台词「这把剑，今日必分高下」；[8-20秒] 镜头极速环绕，少年拔剑出鞘，清越剑鸣划破雨幕，青色剑气震散雨滴慢动作；[20-30秒] 镜头拉远定格屋脊背影，激昂古风弦乐与风声收束悬念。"
}
```

```bash
qhkit promo models '{"category":"video"}'
qhkit video estimate @comic_drama.json
qhkit video generate @comic_drama.json --out comic_out.json
qhkit video status '{"videoTaskId":"<任务ID>"}'
```
