# AI 视频后期精修串联顺序与实操配方

> **黄金串联顺序**：先「去水印 / 去字幕」→ 再「多语译配 / 二创」→ 最后一步做「4K 60fps 超清修复」，避免反复编解码损画质。

## 配方一：无痕去水印 + 去硬字幕 + 4K 60fps 超清增强（`video-edit`）

> 注意：`video-edit` 通道不支持 `estimate`，发起 `generate` 前向用户明确说明操作类型、输入素材与「以实际扣费为准」，获同意后提交。

```bash
# 1. 去水印
qhkit video-edit generate '{"action":"remove_watermark","urls":["./原片.mp4"]}'
qhkit video-edit status   '{"videoTaskId":"<任务ID>"}'

# 2. 去旧字幕
qhkit video-edit generate '{"action":"remove_subtitle","urls":["./去水印成片.mp4"]}'

# 3. 4K 60fps 超清画质修复
qhkit video-edit generate '{"action":"video_super_resolve","urls":["./去字幕成片.mp4"],"resolution":"4k","fps":60}'
```

## 配方二：多图智能快剪成片（`video-quick`）

```json
{
  "prompt": "极简科技数码新品开箱快剪，动感卡点节奏，活力中文旁白介绍外观与续航亮点",
  "duration": 15,
  "creative": "1",
  "orientation": "portrait",
  "language": "zh",
  "uploadedImages": ["./图1.jpg", "./图2.jpg", "./图3.jpg", "./图4.jpg"]
}
```

```bash
qhkit video-quick estimate @quick.json
qhkit video-quick generate @quick.json --out quick_out.json
qhkit video-quick status   '{"videoTaskId":"<任务ID>"}'
```
