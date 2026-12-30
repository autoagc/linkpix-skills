# Veo 风格好莱坞电影摄影语法与 45 秒一镜到底配方

## 一、电影感 5 要素提示词公式
`[画幅与胶片质感] + [机位与连续运镜轨迹] + [主体动作与物理细节] + [电影布光与色温层次] + [空间声景 Foley 与配乐情绪]`

## 二、21:9 超宽银幕 30 秒商业大片示例（HappyWan 限时 5 折低至 ¥0.09/秒）

```json
{
  "modelLabel": "HappyWan",
  "duration": 30,
  "orientationLabel": "超宽屏 21:9",
  "uploadedImages": ["./概念关键帧.jpg"],
  "prompt": "21:9 好莱坞变形宽银幕电影质感，ARRI Alexa 65 摄影机实拍感，极致细腻胶片颗粒。低空无人机平滑向前推进一镜到底：0-10秒 拂晓海滨盘山公路，晨雾贴海面翻涌，一辆银灰流线型电动轿跑无声疾驰穿过弯道，车身金属漆面反射金色破晓微光；10-20秒 镜头无缝绕至车侧跟拍，车轮飞驰卷起细微薄雾与水珠物理飞溅；20-30秒 镜头拔高拉升展现壮阔海岸线全景，低沉震撼的大提琴与海浪风声渐强收束。"
}
```

```bash
qhkit video options '{"queryParams":["modelLabel","models"]}'
qhkit promo models '{"category":"video"}'
qhkit video estimate @cinema.json
qhkit video generate @cinema.json --out cinema_out.json
qhkit video status '{"videoTaskId":"<任务ID>"}'
```
