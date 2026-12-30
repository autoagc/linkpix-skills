# 同城探店与本地生活实操配方与端到端范例

本手册覆盖餐饮美食、美业丽人、酒旅民宿与休闲娱乐四大本地生活高频场景，所有命令均基于 `@iqinghu/qhkit >= 0.18.0` 实测契约。

## 配方一：门店实拍多图 → 一键快剪 / 原生口播探店视频

### 1. 四大行业 15 秒黄金同城脚本结构
- **餐饮美食（火锅/烧烤/咖啡/烘焙）**：`0–3s` 商圈地标 + 视觉暴击特写（拉丝/冒热气/切面）→ `3–10s` 招牌菜分量与环境氛围展示 → `10–15s` 双人/四人团购价锚点 + “就在 XX 商圈，点左下角团购囤券”。
- **美业丽人（美甲/皮肤管理/剪发）**：`0–3s` 素颜/旧造型痛点对比 → `3–10s` 护理细节、环境私密感与变美成果 → `10–15s` 新客体验福利 + 预约提示。
- **酒旅民宿 / 亲子乐园**：`0–3s` 周末遛娃/逃离城市痛点切入 → `3–10s` 窗景、设施与沉浸体验镜头 → `10–15s` 套餐包含权益 + 周末通用提醒。

### 2. 端到端标准命令示例（有密钥生产态）
```bash
# 路线 A：门店发来 3–7 张实拍图，最快日更一键成片（video-quick）
qhkit video-quick estimate '{"prompt":"成都春熙路炭火鲜牛肉火锅同城探店，热气腾腾的雪花牛肉下锅特写，明亮烟火气，活力中文口播推荐双人团购套餐","duration":12,"creative":"1","orientation":"portrait","language":"zh","uploadedImages":["./门头.jpg","./牛肉特写.jpg","./锅底.jpg","./店内环境.jpg"]}'
# 征得用户确认后提交并轮询
qhkit video-quick generate @local_quick.json
qhkit video-quick status '{"videoTaskId":"<返回的任务ID>"}'

# 路线 B：电影感原生口播探店短视频（video，自带逼真口播人声与滋滋食材音效）
qhkit video options '{"queryParams":["modelLabel","models"]}'
qhkit promo models '{"category":"video"}'
qhkit video estimate '{"modelLabel":"HappyWan","duration":15,"orientationLabel":"竖屏 9:16","uploadedImages":["./招牌菜.jpg","./门头.jpg"],"prompt":"第一人称同城探店实拍，手持跟拍，暖色食欲光。0-4秒：镜头推近冒热气的炭火铜锅，爽朗女声口播「天河打工人的下班宝藏火锅终于被我找到了！」；4-10秒：筷子夹起纹理清晰的鲜切牛肉涮煮特写，汤底翻滚滋滋作响；10-15秒：镜头带到温馨门店环境，口播「双人餐人均不到六十，左下角定位直接冲」。真实环境白噪音，无多余字幕乱码。"}'
# 征得用户确认后提交并轮询
qhkit video generate @local_oral.json
qhkit video status '{"videoTaskId":"<返回的任务ID>"}'
```

> **无密钥规划态兜底**：未登录时直接交付完整 15 秒分镜口播稿、3 组种草图文标题+正文及可直接执行的 `@local_oral.json` 模板，随后引导用户在本机桌面运行 `qhkit login` 一键授权即可出片。

---

## 配方二：一鱼两吃 — 探店封面 + 团购海报 + 种草图文双发

```bash
# 1. 先查图片模型支持尺寸，生成 3:4 竖版高点击封面与团购活动海报
qhkit image options '{"queryParams":["sizePreset","imageCount"],"modelLabel":"智慧模型"}'
qhkit image estimate '{"modelLabel":"智慧模型","uploadedImages":["./招牌菜.jpg"],"prompt":"同城美食探店种草封面，3:4 竖版，参考图中的招牌鲜牛肉火锅居中放大突出食欲质感，顶部粗体醒目大字「天河下班必冲！」，副标题「人均58吃鲜切牛肉」，右下角圆角贴纸「周末通用」，高饱和暖色食欲光，干净排版无杂乱水印","sizePreset":"3:4","imageCount":2}'
qhkit image generate @local_cover.json

# 2. 拆解同城爆款探店视频并反推种草图文笔记正文
qhkit video-inspire generate '{"resourceUrl":"<公网视频分享链接>"}'
qhkit video-inspire status '{"inspireTaskId":276}'
# 拿到 id 和 playVideo 后直接转图文笔记
qhkit video-to-text generate '{"id":276,"playVideo":"https://..."}'
qhkit video-to-text status '{"id":276}'
```

---

## 配方三：同城热榜与探店话题调研（`qhkit mcp`）

```bash
# 1. 搜索可用的本地生活与社媒热榜工具（免费只读）
qhkit mcp search '{"query":"热榜"}'
qhkit mcp search '{"query":"同城"}'

# 2. 查清工具入参后再估价与调用（结果较大时用 --out 落盘）
qhkit mcp describe '{"name":"<上一步查到的工具名>"}'
qhkit mcp estimate '{"name":"<工具名>","arguments":{}}'
# 经用户确认后执行
qhkit mcp call @mcp_local.json --out local_trend.json
```

## 质量与合规自检清单
- [ ] 所有价格、折扣与套餐内容均以用户提供的真实门店信息为准，**绝不编造虚构低价**；
- [ ] 避开“全城第一”“最正宗”“国家级”等广告法违禁绝对化用语；
- [ ] 生成封面/海报中的中文标题逐字核对，发现错字立即微调提示词重出；
- [ ] 同一轮交付真实图片/视频链接、文案正文及 `credits` 实扣积分。
