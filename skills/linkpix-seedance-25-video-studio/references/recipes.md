# Seedance 2.5 / 2.5 Flash 线上规格、优惠与实战配方

## 一、实测线上规格与当前优惠（以 `qhkit promo` 实时返回为准）
- **Seedance 2.5**：时长 `5–30 秒`（默认 30s），标价 `3.6 积分/秒`（**限时 8 折**），叠加定向旗舰囤货包（加赠 80%）低至 **¥0.40/秒**；最多支持 **30 图 + 10 视频 + 10 音频**（**必传至少 1 张参考图**）；
- **Seedance 2.5 Flash**：时长 `4–30 秒`（默认 30s），标价 `3.0 积分/秒`（**限时 6 折**），叠加定向旗舰囤货包（加赠约 66.7%）低至 **¥0.36/秒**；最多支持 **10 图 + 5 视频 + 5 音频**（**必传至少 1 张参考图**）；
- **支持画幅**：`横屏 16:9`、`竖屏 9:16`。

## 二、高写实多镜头短片示例（`seedance25.json`）

```json
{
  "modelLabel": "Seedance2.5 Flash",
  "duration": 15,
  "orientationLabel": "横屏 16:9",
  "uploadedImages": ["./商品高清图.jpg", "./使用场景图.jpg"],
  "prompt": "电影感写实商业短片，自然窗光，细腻物理光影。0-5秒：缓推镜头聚焦参考图中的不锈钢保温杯置于山顶露营木桌，拧开杯盖瞬间温暖白雾袅袅升起；5-10秒：清澈琥珀茶汤稳稳倒入玻璃杯，真实液体折射与轻柔倒水声；10-15秒：远景拉开展现晨雾山谷与露营帐篷，温暖旁白收束：「把山野的温度，随时带在身边。」"
}
```

```bash
qhkit video options '{"queryParams":["modelLabel","models"]}'
qhkit promo models '{"category":"video"}'
qhkit video estimate @seedance25.json
qhkit video generate @seedance25.json --out sd25_result.json
qhkit video status '{"videoTaskId":"<返回的任务ID>"}'
```
