# MiniMax H3 实测规格与高稳成片配方

## 一、MiniMax H3 线上核心规格（以 `qhkit video options` 实时返回为准）
- **时长范围**：`5–30 秒` 按秒自选（默认 `10` 秒），标价 `1.0 积分/秒`（768p 清晰画质，稳定性极高）；
- **输入模式**：支持纯文生视频（无需必传参考图）及多模态参考（最多 **9 张图** + **3 个参考视频** + **3 段参考音频**，视频/音频单段与总时长 ≤15s）；
- **支持画幅**：`竖屏 9:16`、`横屏 16:9`、`超宽屏 21:9`、`方屏 1:1`、`4:3`、`3:4`。

## 二、标准有声短片生成示例（`minimax_h3.json`）

```json
{
  "modelLabel": "MiniMax H3",
  "duration": 10,
  "orientationLabel": "竖屏 9:16",
  "uploadedImages": ["./主角或产品图.jpg"],
  "prompt": "写实商业短片，柔和自然室内光，平稳推镜。0-4秒：主角自然拿起桌上的无线降噪耳机微笑靠近镜头，清晰女声口播「地铁通勤吵到头疼？戴上它世界瞬间安静。」；4-10秒：镜头缓推至耳机金属质感特写，环境喧嚣瞬间减弱转为轻柔舒缓钢琴背景音，自然收尾。"
}
```

```bash
qhkit video options '{"queryParams":["modelLabel","models"]}'
qhkit promo models '{"category":"video"}'
qhkit video estimate @minimax_h3.json
# 经用户明确同意后提交并每 30–60 秒轮询
qhkit video generate @minimax_h3.json --out h3_result.json
qhkit video status '{"videoTaskId":"<返回的任务ID>"}'
```

> **性价比提示**：若单条时长需超过 30 秒（最高 45 秒）或大批量投放追求极限秒价，可运行 `qhkit promo models '{"category":"video"}'` 实时对比 **HappyWan**（限时 5 折 + 旗舰定向包低至 ¥0.09/秒）。
